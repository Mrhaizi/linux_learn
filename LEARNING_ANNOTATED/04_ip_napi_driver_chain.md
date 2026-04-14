# 04. 从网卡到 TCP：左半边主线的白话逐行注释

这一份回答的问题是：

> 一个网卡包，到底是怎么从硬件那边，一步步走到 TCP，再走进 socket 的？

先记住主线：
- 网卡先把数据 DMA 到内存。
- 驱动和 NAPI 把它整理成 `skb`。
- 二层分发看它是什么协议。
- IP 再把它交给 TCP。
- TCP 最后把它送进目标 socket。

---

## 0. 先把几个名字讲成人话

### DMA

你可以把 DMA 想成：
- 网卡自己把数据写进内存
- 不需要 CPU 一字节一字节搬

### RX Ring

它不是数据本身，而是一圈槽位。

你可以把它想成：
- 卸货口旁边一圈编号货位
- 每个货位都写着“收到包以后请往哪块内存写”

### descriptor

描述符可以理解成：
- 说明卡
- 不是货本身，而是“货要放哪、现在状态怎样”的记录

### NAPI

NAPI 你先别背定义，先记直觉：
- 网卡先按一下门铃
- 内核知道“有货来了”
- 然后不在硬中断里把一切做完，而是改成批量去收

### softirq

对你这条主线来说，先把它想成：
- 一种适合批量收包的内核执行环境

### GRO

你可以把它想成：
- 如果几个小包本来在上层看起来就能连起来
- 那就先在内核里并一并，少走几次后面的流程

### `packet_type`

这个名字本质上就是：
- 二层分发的“注册表项”

意思是：
- 以太网头里如果看到某种协议类型，就把包交给对应的函数

---

## 1. `e1000_alloc_rx_buffers()`：先把空“收货格子”准备好

你可以把这里理解成：

> 在真正收包之前，驱动得先跟网卡说清楚：  
> “你以后收到包，可以直接把数据写到这些内存里。”

源码入口：[netdev.c:646](/drivers/net/ethernet/intel/e1000e/netdev.c#L646)。

```c
// 646: 给 RX ring 继续补空 buffer，供网卡后面 DMA 收包。
static void e1000_alloc_rx_buffers(struct e1000_ring *rx_ring,
				   int cleaned_count, gfp_t gfp)
{
// 649-656: 先把这次要用到的驱动状态、网卡对象、描述符、buffer 信息准备好。
	struct e1000_adapter *adapter = rx_ring->adapter;
	struct net_device *netdev = adapter->netdev;
	struct pci_dev *pdev = adapter->pdev;
	union e1000_rx_desc_extended *rx_desc;
	struct e1000_buffer *buffer_info;
	struct sk_buff *skb;
	unsigned int i;
	unsigned int bufsz = adapter->rx_buffer_len;

// 658: 从 ring 当前“下一个可用槽位”开始补。
	i = rx_ring->next_to_use;
	buffer_info = &rx_ring->buffer_info[i];

// 661: 一次补多个槽位。
	while (cleaned_count--) {
// 662: 如果这个槽位原来就挂着 skb，尽量复用它。
		skb = buffer_info->skb;
		if (skb) {
			skb_trim(skb, 0);
			goto map_skb;
		}

// 668: 否则新分配一个 skb，当成这次收包用的内存容器。
		skb = __netdev_alloc_skb_ip_align(netdev, bufsz, gfp);
		if (!skb) {
// 670: 分配失败就先退出，等下一轮再补。
			adapter->alloc_rx_buff_failed++;
			break;
		}

// 675: 把这个 skb 记到当前槽位的附加信息里。
		buffer_info->skb = skb;
map_skb:
// 677: 把 skb->data 映射成设备能理解的 DMA 地址。
// 你可以把这一步想成：把“这块内存的门牌号”翻译给网卡。
		buffer_info->dma = dma_map_single(&pdev->dev, skb->data,
						  adapter->rx_buffer_len,
						  DMA_FROM_DEVICE);
		if (dma_mapping_error(&pdev->dev, buffer_info->dma)) {
			adapter->rx_dma_failed++;
			break;
		}

// 686: 找到这个槽位对应的硬件描述符。
		rx_desc = E1000_RX_DESC_EXT(*rx_ring, i);
// 687: 把 DMA 地址写进描述符。
// 这句话翻成人话就是：“以后你收到包，就往这里写。”
		rx_desc->read.buffer_addr = cpu_to_le64(buffer_info->dma);

// 689: 槽位凑够一批后，再统一告诉硬件“这些位置都可以用了”。
		if (unlikely(!(i & (E1000_RX_BUFFER_WRITE - 1)))) {
// 695: 先确保前面的描述符内容已经写完，再通知硬件。
			wmb();
			if (adapter->flags2 & FLAG2_PCIM2PCI_ARBITER_WA)
				e1000e_update_rdt_wa(rx_ring, i);
			else
// 699: 写 tail，相当于告诉网卡：你可以来这些槽位里卸货了。
				writel(i, rx_ring->tail);
		}
// 701-704: ring 是环形的，走到末尾就从 0 重新开始。
		i++;
		if (i == rx_ring->count)
			i = 0;
		buffer_info = &rx_ring->buffer_info[i];
	}
}
```

你脑子里应该有的画面：
- 驱动先准备一圈空货位。
- 每个货位都写好：“数据请 DMA 到这块内存。”

---

## 2. `e1000_intr_msi()`：硬中断主要负责“按门铃”

你可以把这里理解成：

> 很多人一开始会误以为“包一来，硬中断里就把整条协议栈跑完”。  
> 现在这套常见做法不是这样。  
> 硬中断更像是先提醒一句：“来活了，安排 NAPI 去批量处理。”

源码入口：[netdev.c:1750](/drivers/net/ethernet/intel/e1000e/netdev.c#L1750)。

```c
// 1750: 这是 e1000e 的 MSI 中断处理函数。
static irqreturn_t e1000_intr_msi(int __always_unused irq, void *data)
{
	struct net_device *netdev = data;
	struct e1000_adapter *adapter = netdev_priv(netdev);
	u32 icr = er32(ICR);

// 前面有不少链路状态、错误处理之类的分支。
// 对你今天这条主线来说，真正最重要的是下面这一段。

// 1800: 如果当前这个 NAPI 实例可以被调度，就准备把它挂起来。
	if (napi_schedule_prep(&adapter->napi)) {
// 1801-1804: 这些统计先清一下，为这一轮收发做准备。
		adapter->total_tx_bytes = 0;
		adapter->total_tx_packets = 0;
		adapter->total_rx_bytes = 0;
		adapter->total_rx_packets = 0;
// 1805: 真正关键的一步在这里。
// 它不是“在硬中断里把包全处理完”，而是把 adapter->napi 安排起来。
		__napi_schedule(&adapter->napi);
	}

// 1807: 告诉中断子系统：这次中断我处理过了。
	return IRQ_HANDLED;
}
```

你脑子里应该有的画面：
- 硬中断像门铃。
- NAPI 才像真正去仓库批量收货的人。

---

## 3. `net_rx_action()`：softirq 里批量跑 NAPI

你可以把这里理解成：

> 硬中断只是把 NAPI 挂起来了。  
> 真正批量去执行这些 NAPI poll 的，是 `net_rx_action()`。

源码入口：[dev.c:7745](/net/core/dev.c#L7745)。

```c
// 7745: 网络接收 softirq 的主循环。
static __latent_entropy void net_rx_action(void)
{
// 7747: 每个 CPU 都有一份自己的 softnet_data，这里拿当前 CPU 那份。
	struct softnet_data *sd = this_cpu_ptr(&softnet_data);
	unsigned long time_limit = jiffies +
		usecs_to_jiffies(READ_ONCE(net_hotdata.netdev_budget_usecs));
	int budget = READ_ONCE(net_hotdata.netdev_budget);
	LIST_HEAD(list);
	LIST_HEAD(repoll);

start:
// 7755: 标记“我现在正在跑 net_rx_action 了”。
	sd->in_net_rx_action = true;
// 7756-7758: 把当前 CPU 上挂着的 poll_list 整个搬到私有 list，后面就专心处理这份快照。
	local_irq_disable();
	list_splice_init(&sd->poll_list, &list);
	local_irq_enable();

// 7760: 下面开始一个个跑 NAPI poll。
	for (;;) {
		struct napi_struct *n;

// 7764: 如果这轮 list 已经空了，就看 repoll 里还有没有需要继续轮的。
		if (list_empty(&list)) {
			if (list_empty(&repoll)) {
				sd->in_net_rx_action = false;
				barrier();
				if (!list_empty(&sd->poll_list))
					goto start;
				if (!sd_has_rps_ipi_waiting(sd))
					goto end;
			}
			break;
		}

// 7777: 取出一个 NAPI 实例。
		n = list_first_entry(&list, struct napi_struct, poll_list);
// 7778: 真正调用它的 poll 函数。
		budget -= napi_poll(n, &repoll);

// 7783: 时间片或预算不够了，就别贪，先结束这一轮。
		if (unlikely(budget <= 0 ||
			     time_after_eq(jiffies, time_limit))) {
			WRITE_ONCE(sd->time_squeeze, sd->time_squeeze + 1);
			break;
		}
	}
```

你脑子里应该有的画面：
- `net_rx_action()` 是批处理总调度。
- 它把挂起来的 NAPI 一个个拿出来跑。
- 每个 NAPI poll 里，驱动才会真正去 ring 上收包。

---

## 4. `e1000e_poll()`：驱动侧的 NAPI poll 入口

你可以把这里理解成：

> 轮到具体网卡驱动自己上场了。  
> 对 `e1000e` 来说，NAPI 真正跑到它这里，就是 `e1000e_poll()`。

源码入口：[netdev.c:2658](/drivers/net/ethernet/intel/e1000e/netdev.c#L2658)。

```c
// 2658: e1000e 的 NAPI poll 入口。
static int e1000e_poll(struct napi_struct *napi, int budget)
{
	struct e1000_adapter *adapter = container_of(napi, struct e1000_adapter,
						     napi);
	struct net_device *poll_dev = adapter->netdev;
	int tx_cleaned = 1, work_done = 0;

	adapter = netdev_priv(poll_dev);

// 2666: 先看要不要顺手清一下发送队列。
	if (!adapter->msix_entries ||
	    (adapter->rx_ring->ims_val & adapter->tx_ring->ims_val))
		tx_cleaned = e1000_clean_tx_irq(adapter->tx_ring);

// 2670: 真正的收包清理工作，是这里。
// 它会去 RX ring 里把“硬件已经写完”的包一个个收上来。
	adapter->clean_rx(adapter->rx_ring, &work_done, budget);

// 2672: 如果预算打满了，或者 TX 还没清干净，这轮就先到这。
	if (!tx_cleaned || work_done == budget)
		return budget;

// 2677: 这一轮干完以后，NAPI 可以退出 polling 模式。
	if (likely(napi_complete_done(napi, work_done))) {
		if (adapter->itr_setting & 3)
			e1000_set_itr(adapter);
// 2680: 退出 poll 之后，重新把中断打开。
		if (!test_bit(__E1000_DOWN, &adapter->state)) {
			if (adapter->msix_entries)
				ew32(IMS, adapter->rx_ring->ims_val);
			else
				e1000_irq_enable(adapter);
		}
	}
```

你脑子里应该有的画面：
- `e1000e_poll()` 像仓库管理员这轮开始干活。
- 真正去 ring 上把包捞出来的，是下一步 `clean_rx()`。

---

## 5. `e1000_clean_rx_irq()`：把“硬件刚写好的数据”收回来，整理成 `skb`

你可以把这里理解成：

> 这是驱动左半边最关键的函数之一。  
> 它会沿着 RX ring 看哪些槽位已经被硬件写完了，然后把那里的数据收回来，整理成协议栈后面能继续吃的 `skb`。

源码入口：[netdev.c:914](/drivers/net/ethernet/intel/e1000e/netdev.c#L914)。

```c
// 914: 从 RX ring 回收已经 DMA 完成的包。
static bool e1000_clean_rx_irq(struct e1000_ring *rx_ring, int *work_done,
			       int work_to_do)
{
	struct e1000_adapter *adapter = rx_ring->adapter;
	struct net_device *netdev = adapter->netdev;
	struct pci_dev *pdev = adapter->pdev;
	union e1000_rx_desc_extended *rx_desc, *next_rxd;
	struct e1000_buffer *buffer_info, *next_buffer;
	u32 length, staterr;
	unsigned int i;
	int cleaned_count = 0;
	bool cleaned = false;

// 926: 从“下一个待清理槽位”开始看。
	i = rx_ring->next_to_clean;
	rx_desc = E1000_RX_DESC_EXT(*rx_ring, i);
// 928: 先看硬件有没有把这个描述符标成 DD，也就是“写完了”。
	staterr = le32_to_cpu(rx_desc->wb.upper.status_error);
	buffer_info = &rx_ring->buffer_info[i];

// 931: 只要 DD 还在，就说明这个槽位已经可以收回来处理。
	while (staterr & E1000_RXD_STAT_DD) {
		struct sk_buff *skb;

// 934-936: 预算用完了就先停，别一口气吃太多。
		if (*work_done >= work_to_do)
			break;
		(*work_done)++;

// 939: 把这个槽位原来挂着的 skb 拿回来。
		skb = buffer_info->skb;
		buffer_info->skb = NULL;
```

```c
// 944-950: ring 指针往下走，提前把下一个描述符也准备好。
		i++;
		if (i == rx_ring->count)
			i = 0;
		next_rxd = E1000_RX_DESC_EXT(*rx_ring, i);
		next_buffer = &rx_ring->buffer_info[i];

// 954-958: 先把这块 DMA 映射解除掉。
// 你可以把它理解成：硬件写完了，这块内存现在重新交还给 CPU/内核来处理。
		cleaned = true;
		cleaned_count++;
		dma_unmap_single(&pdev->dev, buffer_info->dma,
				 adapter->rx_buffer_len, DMA_FROM_DEVICE);
		buffer_info->dma = 0;

// 960: 从描述符里读出这次实际收到多少字节。
		length = le16_to_cpu(rx_desc->wb.upper.length);

// 967: 如果一个包跨了多个描述符，这个驱动这里直接选择丢弃，主线里先别走这条岔路。
		if (unlikely(!(staterr & E1000_RXD_STAT_EOP)))
			adapter->flags2 |= FLAG2_IS_DISCARDING;
```

```c
// 998: 这块在做长度和统计调整。
		total_rx_bytes += length;
		total_rx_packets++;

// 1003: 小包时，可能会重新分一个更合适的新 skb，把数据拷过去。
		if (length < copybreak) {
			struct sk_buff *new_skb =
				napi_alloc_skb(&adapter->napi, length);
			if (new_skb) {
				skb_copy_to_linear_data_offset(new_skb,
							       -NET_IP_ALIGN,
							       (skb->data -
								NET_IP_ALIGN),
							       (length +
								NET_IP_ALIGN));
// 1014: 老 skb 还给 ring 复用，后面协议栈往上走的是 new_skb。
				buffer_info->skb = skb;
				skb = new_skb;
			}
		}
```

```c
// 1020: 把刚收到的 length 字节正式记进 skb 长度里。
		skb_put(skb, length);

// 1023: 顺手处理网卡帮忙做过的校验和信息。
		e1000_rx_checksum(adapter, staterr, skb);
// 1025: 顺手把 RSS hash 记到 skb 上。
		e1000_rx_hash(netdev, rx_desc->wb.lower.hi_dword.rss, skb);

// 1027: 到这里，这个包已经从“DMA 写好的 buffer”变成了网络栈能继续往上送的 skb。
// 接下来把它交给更高层。
		e1000_receive_skb(adapter, netdev, skb, staterr,
				  rx_desc->wb.upper.vlan);
```

你脑子里应该有的画面：
- 这一步完成了一个很重要的转换：
- 从“网卡刚写完的一块内存”，变成“Linux 网络栈里的一个 skb”。

---

## 6. `e1000_receive_skb()`：把驱动包交给 GRO / 协议栈

你可以把这里理解成：

> 驱动已经把包收成 `skb` 了。  
> 接下来就别在驱动里待着了，把它交给通用网络栈。

源码入口：[netdev.c:552](/drivers/net/ethernet/intel/e1000e/netdev.c#L552)。

```c
// 552: 驱动把整理好的 skb 交给上层。
static void e1000_receive_skb(struct e1000_adapter *adapter,
			      struct net_device *netdev, struct sk_buff *skb,
			      u32 staterr, __le16 vlan)
{
	u16 tag = le16_to_cpu(vlan);

// 558: 如果有硬件时间戳，先记到 skb 里。
	e1000e_rx_hwtstamp(adapter, staterr, skb);

// 560: 这一行很重要。
// 它会根据以太网头判断这包是 IPv4、IPv6、ARP 还是别的协议。
	skb->protocol = eth_type_trans(skb, netdev);

// 562: 如果硬件已经识别出 VLAN，这里顺手把 VLAN tag 补进 skb。
	if (staterr & E1000_RXD_STAT_VP)
		__vlan_hwaccel_put_tag(skb, htons(ETH_P_8021Q), tag);

// 565: 最后把 skb 交给 NAPI + GRO 这一侧。
	napi_gro_receive(&adapter->napi, skb);
}
```

你脑子里应该有的画面：
- `eth_type_trans()` 决定“这包下一站去哪一层”。
- `napi_gro_receive()` 决定“先不先做一轮 GRO 合并，再往上送”。

---

## 7. `gro_normal_list()`：GRO 最后把包推回通用收包路径

你可以把这里理解成：

> GRO 并不是终点。  
> 它只是中途看一眼：能不能先合并几个小包。  
> 最后还是要把包送回通用收包主线。

源码入口：[gro.h:520](/include/net/gro.h#L520)。

```c
// 520: 把 GRO 阶段攒下来的包整体交回通用收包路径。
static inline void gro_normal_list(struct gro_node *gro)
{
// 522: 如果压根没攒到包，就直接返回。
	if (!gro->rx_count)
		return;
// 524: 真正的动作在这里：把 rx_list 整体交给通用网络接收函数。
	netif_receive_skb_list_internal(&gro->rx_list);
// 525-526: 交出去以后，把本地列表清空，为下一轮做准备。
	INIT_LIST_HEAD(&gro->rx_list);
	gro->rx_count = 0;
}
```

你脑子里应该有的画面：
- GRO 像中途整理一下包裹。
- 整理完以后，还是会回到统一的收包主线。

---

## 8. `__netif_receive_skb_core()`：按二层协议类型分发

你可以把这里理解成：

> 包现在已经进了通用网络栈。  
> 下一步要先回答：这到底是什么协议的包？  
> IPv4、IPv6、ARP，还是别的？

源码入口：[dev.c:5849](/net/core/dev.c#L5849)。

```c
// 5849: 通用收包核心路径。
static int __netif_receive_skb_core(struct sk_buff **pskb, bool pfmemalloc,
				    struct packet_type **ppt_prev)
{
	struct sk_buff *skb = *pskb;
	struct net_device *orig_dev;
	__be16 type;

// 5860: 先把网络层、传输层这些头指针准备好。
	orig_dev = skb->dev;
	skb_reset_network_header(skb);
	if (!skb_transport_header_was_set(skb))
		skb_reset_transport_header(skb);
	skb_reset_mac_len(skb);

another_round:
// 5874: 记一下入接口索引。
	skb->skb_iif = skb->dev->ifindex;

// 这一大函数很长。
// 对你今天的主线，只要抓住一点：
// 它会按 skb->protocol 去找注册好的 packet_type，把包交给对应处理函数。
```

源码入口：[af_inet.c:1879](/net/ipv4/af_inet.c#L1879)。

```c
// 1879: IPv4 在二层分发表里的注册项。
static struct packet_type ip_packet_type __read_mostly = {
// 1880: 以太网协议类型是 ETH_P_IP，也就是 IPv4。
	.type = cpu_to_be16(ETH_P_IP),
// 1881: 命中 IPv4 时，交给 ip_rcv。
	.func = ip_rcv,
// 1882: list 版本也指向 IPv4 的那套接收函数。
	.list_func = ip_list_rcv,
};
```

你脑子里应该有的画面：
- 这一步像“看包裹标签，决定送到哪个分拣口”。
- 如果标签是 IPv4，那下一站就是 `ip_rcv()`。

---

## 9. `ip_rcv()` / `ip_local_deliver_finish()` / `ip_protocol_deliver_rcu()`：从 IP 再交给 TCP

你可以把这里理解成：

> 现在包已经确定是 IPv4 了。  
> IP 层会先做自己的检查，然后再按 IP 头里的协议号，决定交给 TCP 还是 UDP。

源码入口：[ip_input.c:564](/net/ipv4/ip_input.c#L564)（`ip_rcv`），[ip_input.c:227](/net/ipv4/ip_input.c#L227)（`ip_local_deliver_finish`），[ip_input.c:187](/net/ipv4/ip_input.c#L187)（`ip_protocol_deliver_rcu`）。

```c
// 564: IPv4 收包入口。
int ip_rcv(struct sk_buff *skb, struct net_device *dev, struct packet_type *pt,
	   struct net_device *orig_dev)
{
	struct net *net = dev_net(dev);

// 568: 先做 IP 层自己的基础检查。
	skb = ip_rcv_core(skb, net);
	if (skb == NULL)
		return NET_RX_DROP;

// 572: 检查过后，把包继续交给 IP 层后续流程。
	return NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING,
		       net, NULL, skb, dev, NULL,
		       ip_rcv_finish);
}
```

```c
// 227: 如果这个 IPv4 包最终是交给本机本地 socket 的，会走到这里。
static int ip_local_deliver_finish(struct net *net, struct sock *sk, struct sk_buff *skb)
{
// 234: 把 IP 头从 skb 前面“拨掉”。
// 拨掉以后，后面的更高层协议看到的就更像纯 TCP/UDP 负载了。
	__skb_pull(skb, skb_network_header_len(skb));

// 236-238: 然后按 IP 头里的 protocol 字段，把包继续交给更高层协议。
	rcu_read_lock();
	ip_protocol_deliver_rcu(net, skb, ip_hdr(skb)->protocol);
	rcu_read_unlock();

	return 0;
}
```

```c
// 187: 这里按 IP 协议号继续分发给 TCP、UDP 等更高层。
void ip_protocol_deliver_rcu(struct net *net, struct sk_buff *skb, int protocol)
{
	const struct net_protocol *ipprot;
	int raw, ret;

// 193: 从协议表里取出对应处理函数。
	ipprot = rcu_dereference(inet_protos[protocol]);
	if (ipprot) {
// 204: 真正关键的是这一行。
// 对 TCP 来说，这里最后会把包交给 tcp_v4_rcv(skb)。
		ret = INDIRECT_CALL_2(ipprot->handler, tcp_v4_rcv, udp_rcv,
				      skb);
```

源码入口：[af_inet.c:1936](/net/ipv4/af_inet.c#L1936)。

```c
// 1936: 这里把 TCP 注册进 IPv4 的协议表。
	net_hotdata.tcp_protocol = (struct net_protocol) {
// 1937: handler 指向 tcp_v4_rcv。
// 翻成人话就是：IP 层一旦发现 protocol = TCP，就把包交给 tcp_v4_rcv。
		.handler	=	tcp_v4_rcv,
		.err_handler	=	tcp_v4_err,
		.no_policy	=	1,
		.icmp_strict_tag_validation = 1,
	};
// 1942: 再把这项注册正式加进表里。
	if (inet_add_protocol(&net_hotdata.tcp_protocol, IPPROTO_TCP) < 0)
		pr_crit("%s: Cannot add TCP protocol\n", __func__);
```

你脑子里应该有的画面：
- 二层先决定“这是 IPv4”。
- IP 再决定“这是 TCP”。
- 然后这包就正式被送进我们上一份文档里的 `tcp_v4_rcv()` 了。

---

## 10. 这一轮你至少要能自己讲出来的 6 句话

1. 驱动会先准备 RX ring 和 DMA buffer，让网卡知道“以后把包往哪块内存写”。
2. 硬中断主要负责把 NAPI 挂起来，真正批量收包通常在 `net_rx_action()` 和驱动的 `poll()` 里发生。
3. `e1000_clean_rx_irq()` 完成了很关键的一步：把“网卡刚 DMA 写好的数据”整理成内核网络栈能继续用的 `skb`。
4. `e1000_receive_skb()` 会先通过 `eth_type_trans()` 识别二层协议，再把包交给 GRO / 通用收包路径。
5. `__netif_receive_skb_core()` 这一层按以太网协议类型分发；IPv4 注册的是 `ip_rcv()`。
6. `ip_rcv()` 再按 IP 协议号把包交给 TCP，对 TCP 来说，最后就会调到 `tcp_v4_rcv()`。
