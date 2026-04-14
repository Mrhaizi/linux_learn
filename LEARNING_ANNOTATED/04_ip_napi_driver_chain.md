# 04. IP / NAPI / 驱动左半边主线的逐行注释

这一份回答的问题是：

> 一个网卡包，是怎么一步步被送到 TCP，再送进 socket 的？

先记住大方向：
- 网卡先把数据 DMA 到内存
- 驱动/NAPI 把它包装成 `skb`
- 二层分发把它交给 IPv4
- IP 再按协议号交给 TCP
- TCP 再把它交给目标 socket

---

## 0. 先解释几个术语

### DMA

Direct Memory Access。

你可以把它理解成：
- 设备自己直接向内存搬数据
- 不用 CPU 一字节一字节参与搬运

### RX Ring

它是：
- 网卡接收方向的环形描述符队列

你可以把它理解成：
- 一圈编号货位
- 每个货位里写着“数据该放到哪块内存”

### descriptor

描述符。

你可以把它理解成：
- 一张说明卡
- 不是数据本身，而是“数据在哪里、状态如何”的元信息

### NAPI

Linux 网络接收机制。

你可以把它理解成：
- 网卡先按一次门铃提醒内核
- 然后内核改成“批量去仓库收货”

### softirq

对你当前主线来说，你可以把它理解成：
- 比硬中断轻一点的内核执行环境
- 网络接收批处理常在这里跑

### GRO

Generic Receive Offload。

你可以把它理解成：
- 如果几个小包在高层看来本来就能连起来
- 那就先在内核里做一轮合并

### `packet_type`

它是二层分发的注册项。

你可以把它理解成：
- “如果以太网类型是某某，就把包交给哪个协议函数”

---

## 1. `e1000_alloc_rx_buffers()`：先准备好 DMA 接收缓冲区

这个函数解决的问题：
- 在真正收包之前，驱动要先告诉网卡：“你收到包以后可以把数据 DMA 到这些地方。”

源码入口：[netdev.c:646](/drivers/net/ethernet/intel/e1000e/netdev.c#L646)。

```c
// 646: 给 RX ring 补上可供网卡 DMA 写入的数据缓冲区。
static void e1000_alloc_rx_buffers(struct e1000_ring *rx_ring,
				   int cleaned_count, gfp_t gfp)
{
// 649: adapter 是这块网卡驱动的总状态对象。
	struct e1000_adapter *adapter = rx_ring->adapter;
// 650: netdev 是 Linux 通用网卡对象。
	struct net_device *netdev = adapter->netdev;
// 651: pdev 是 PCI 设备对象。
	struct pci_dev *pdev = adapter->pdev;
// 652: rx_desc 是 ring 里某个接收描述符。
	union e1000_rx_desc_extended *rx_desc;
// 653: buffer_info 是驱动给每个 ring 槽位挂的附加状态。
	struct e1000_buffer *buffer_info;
// 654: skb 先拿来当“带数据缓冲区的容器”。
	struct sk_buff *skb;
// 655-656: i 是当前槽位索引，bufsz 是接收 buffer 大小。
	unsigned int i;
	unsigned int bufsz = adapter->rx_buffer_len;

// 658: 从 ring 下一个可用槽位开始填。
	i = rx_ring->next_to_use;
// 659: 找到这个槽位对应的附加信息。
	buffer_info = &rx_ring->buffer_info[i];

// 661: 循环给多个槽位补 buffer。
	while (cleaned_count--) {
// 662: 如果这个槽位已经挂着旧 skb，就尽量复用。
		skb = buffer_info->skb;
		if (skb) {
			skb_trim(skb, 0);
			goto map_skb;
		}

// 668: 否则新分配一个 skb。
		skb = __netdev_alloc_skb_ip_align(netdev, bufsz, gfp);
		if (!skb) {
// 670: 分配失败就先记统计并退出。
			adapter->alloc_rx_buff_failed++;
			break;
		}

// 675: 把这个 skb 记到当前槽位的附加信息里。
		buffer_info->skb = skb;
map_skb:
// 677: 把 skb->data 映射成设备可用的 DMA 地址。
		buffer_info->dma = dma_map_single(&pdev->dev, skb->data,
						  adapter->rx_buffer_len,
// 679: 方向是“设备写到内存”。
						  DMA_FROM_DEVICE);
		if (dma_mapping_error(&pdev->dev, buffer_info->dma)) {
// 681-682: DMA 映射失败就记错误并退出。
			dev_err(&pdev->dev, "Rx DMA map failed\n");
			adapter->rx_dma_failed++;
			break;
		}

// 686: 找到当前 ring 槽位对应的描述符。
		rx_desc = E1000_RX_DESC_EXT(*rx_ring, i);
// 687: 把 DMA 地址写进描述符，告诉网卡“收到包请写到这里”。
		rx_desc->read.buffer_addr = cpu_to_le64(buffer_info->dma);

// 689: 不是每填一个槽位都立刻通知硬件，而是按批次更新 tail。
		if (unlikely(!(i & (E1000_RX_BUFFER_WRITE - 1)))) {
// 695: 写内存屏障，保证先把描述符内容写完整，再告诉硬件可以用了。
			wmb();
			if (adapter->flags2 & FLAG2_PCIM2PCI_ARBITER_WA)
				e1000e_update_rdt_wa(rx_ring, i);
			else
// 699: 更新 ring tail，通知硬件这些槽位可以拿去 DMA 收包了。
				writel(i, rx_ring->tail);
		}
// 701-704: ring 是环形结构，走到尾部要回绕到 0。
		i++;
		if (i == rx_ring->count)
			i = 0;
		buffer_info = &rx_ring->buffer_info[i];
	}
}
```

这一段的抽象理解：
- 驱动先把一圈空货位准备好，每个货位都写明“收到包后请 DMA 到这块内存”。

---

## 2. `e1000_intr_msi()`：硬中断主要负责拉起 NAPI

这个函数解决的问题：
- 网卡按门铃后，CPU 先做什么。

源码入口：[netdev.c:1750](/drivers/net/ethernet/intel/e1000e/netdev.c#L1750)。

```c
// 1750: 这是网卡 MSI 中断处理函数。
static irqreturn_t e1000_intr_msi(int __always_unused irq, void *data)
{
// 1752-1753: 拿到这次中断对应的网卡和驱动状态。
	struct net_device *netdev = data;
	struct e1000_adapter *adapter = netdev_priv(netdev);
// 1755: 读中断原因寄存器。
	u32 icr = er32(ICR);

// 1800: 判断当前 NAPI 是否可以被调度。
	if (napi_schedule_prep(&adapter->napi)) {
// 1801-1804: 清理本轮统计。
		adapter->total_tx_bytes = 0;
		adapter->total_tx_packets = 0;
		adapter->total_rx_bytes = 0;
		adapter->total_rx_packets = 0;
// 1805: 关键点。真正重要的动作不是“在硬中断里把所有包处理完”，
// 而是把这个网卡的 NAPI 任务挂起来。
		__napi_schedule(&adapter->napi);
	}

// 1807: 返回“这次中断已经处理过了”。
	return IRQ_HANDLED;
}
```

这一段的抽象理解：
- 硬中断更像“提醒”
- 真正批量收包一般在后面的 NAPI / softirq 环节里做

---

## 3. `net_rx_action()`：softirq 里批量跑 NAPI

这个函数解决的问题：
- 硬中断把 NAPI 挂起来之后，谁负责真正批量把这些 NAPI poll 跑起来。

源码入口：[dev.c:7745](/net/core/dev.c#L7745)。

```c
// 7745: 这是网络接收 softirq 的主循环。
static __latent_entropy void net_rx_action(void)
{
// 7747: 每个 CPU 都有一份自己的网络接收状态，这里拿当前 CPU 那份。
	struct softnet_data *sd = this_cpu_ptr(&softnet_data);
// 7748-7749: 计算这轮 softirq 最多能跑多久。
	unsigned long time_limit = jiffies +
		usecs_to_jiffies(READ_ONCE(net_hotdata.netdev_budget_usecs));
// 7751: budget 表示这轮最多允许处理多少工作量。
	int budget = READ_ONCE(net_hotdata.netdev_budget);
// 7752-7753: list 是当前这轮待处理的 NAPI 列表，repoll 是下一轮还要继续跑的列表。
	LIST_HEAD(list);
	LIST_HEAD(repoll);

start:
// 7757: 标记“当前正在 net_rx_action() 里”。
	sd->in_net_rx_action = true;
// 7758-7759: 把当前 CPU 上待处理的 NAPI 列表摘到私有链表里。
	local_irq_disable();
	list_splice_init(&sd->poll_list, &list);
	local_irq_enable();

// 7762: 开始批量处理本轮 NAPI。
	for (;;) {
// 7767-7780: 如果 list 已空，就看是否还有 repoll 或其他待处理内容。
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

// 7783: 取出一个待处理的 NAPI 实例。
		n = list_first_entry(&list, struct napi_struct, poll_list);
// 7784: 真正执行它的 poll。对 e1000e 来说，这里最终会调到 e1000e_poll()。
		budget -= napi_poll(n, &repoll);

// 7790: 如果预算用完了，或者时间窗到了，就先停下来。
		if (unlikely(budget <= 0 ||
			     time_after_eq(jiffies, time_limit))) {
			WRITE_ONCE(sd->time_squeeze, sd->time_squeeze + 1);
			break;
		}
	}

// 7798-7802: 把还没做完的 NAPI 再挂回去。
	local_irq_disable();
	list_splice_tail_init(&sd->poll_list, &list);
	list_splice_tail(&repoll, &list);
	list_splice(&list, &sd->poll_list);
// 7803: 如果还有没处理完的 NAPI，就继续把 softirq 挂起来。
	if (!list_empty(&sd->poll_list))
		__raise_softirq_irqoff(NET_RX_SOFTIRQ);
	else
		sd->in_net_rx_action = false;
```

这一段的抽象理解：
- `net_rx_action()` 就像“仓库管理员批量处理待收货任务”的总循环。

---

## 4. `e1000e_poll()`：驱动的 NAPI poll 入口

这个函数解决的问题：
- 驱动侧真正的批量收包处理从哪开始。

源码入口：[netdev.c:2658](/drivers/net/ethernet/intel/e1000e/netdev.c#L2658)。

```c
// 2658: 这是 e1000e 驱动的 NAPI 轮询入口。
static int e1000e_poll(struct napi_struct *napi, int budget)
{
// 2660: 从 napi 反推出所属的驱动总状态对象。
	struct e1000_adapter *adapter = container_of(napi, struct e1000_adapter,
						     napi);
// 2663: poll_dev 是当前被轮询的网卡。
	struct net_device *poll_dev = adapter->netdev;
// 2664: work_done 记录这轮收了多少包。
	int tx_cleaned = 1, work_done = 0;

	adapter = netdev_priv(poll_dev);

// 2668-2670: 如果需要，也顺手清理发送完成队列。
	if (!adapter->msix_entries ||
	    (adapter->rx_ring->ims_val & adapter->tx_ring->ims_val))
		tx_cleaned = e1000_clean_tx_irq(adapter->tx_ring);

// 2672: 关键点。真正的接收清理工作交给 clean_rx，
// 在这个驱动配置下它就是 e1000_clean_rx_irq()。
	adapter->clean_rx(adapter->rx_ring, &work_done, budget);

// 2674: 如果这轮刚好把预算打满，说明还有很多活没干完。
	if (!tx_cleaned || work_done == budget)
// 2675: 返回 budget，表示 NAPI 需要继续保持调度状态。
		return budget;

// 2680: 如果预算没打满，说明这一轮差不多收完了，可以尝试结束轮询状态。
	if (likely(napi_complete_done(napi, work_done))) {
		if (adapter->itr_setting & 3)
			e1000_set_itr(adapter);
		if (!test_bit(__E1000_DOWN, &adapter->state)) {
// 2684-2687: 结束轮询后，重新打开硬件中断。
			if (adapter->msix_entries)
				ew32(IMS, adapter->rx_ring->ims_val);
			else
				e1000_irq_enable(adapter);
		}
	}
```

这一段的抽象理解：
- `e1000e_poll()` 是驱动侧批量收包处理的门面。

---

## 5. `e1000_clean_rx_irq()`：从 RX ring 回收 DMA 完成的包

这个函数解决的问题：
- 网卡已经通过 DMA 把包写进内存之后，CPU 怎么把这些描述符回收成真正的 `skb` 并交给上层网络栈。

源码入口：[netdev.c:914](/drivers/net/ethernet/intel/e1000e/netdev.c#L914)。

### 5.1 先从 ring 里拿到“硬件写完了”的槽位

```c
// 914: 这个函数负责“从 RX ring 回收已经 DMA 完成的包，并交给网络栈”。
static bool e1000_clean_rx_irq(struct e1000_ring *rx_ring, int *work_done,
			       int work_to_do)
{
// 917-923: 这些变量分别代表驱动状态、设备对象、描述符、buffer 信息和当前包长度/状态。
	struct e1000_adapter *adapter = rx_ring->adapter;
	struct net_device *netdev = adapter->netdev;
	struct pci_dev *pdev = adapter->pdev;
	union e1000_rx_desc_extended *rx_desc, *next_rxd;
	struct e1000_buffer *buffer_info, *next_buffer;
	u32 length, staterr;
	unsigned int i;

// 929: 从当前 ring 的 next_to_clean 槽位开始。
	i = rx_ring->next_to_clean;
// 930: 拿到当前槽位对应的接收描述符。
	rx_desc = E1000_RX_DESC_EXT(*rx_ring, i);
// 931: 读出硬件写回的状态位。
	staterr = le32_to_cpu(rx_desc->wb.upper.status_error);
// 932: 拿到这个槽位挂着的附加信息。
	buffer_info = &rx_ring->buffer_info[i];

// 934: 只要带 DD，就表示“硬件已经把这个槽位写完了”。
	while (staterr & E1000_RXD_STAT_DD) {
		struct sk_buff *skb;

// 937: 遵守 NAPI 预算，不能一轮无限处理。
		if (*work_done >= work_to_do)
			break;
		(*work_done)++;
// 940: DMA 读屏障，保证 CPU 看到的是设备已经完整写好的内容。
		dma_rmb();

// 942: 把这个槽位原来挂着的 skb 取出来，准备变成真正的接收包。
		skb = buffer_info->skb;
		buffer_info->skb = NULL;

// 957: DMA 已经完成了，所以把这块 DMA 映射解除。
		dma_unmap_single(&pdev->dev, buffer_info->dma,
				 adapter->rx_buffer_len, DMA_FROM_DEVICE);
		buffer_info->dma = 0;

// 961: 拿到当前包长度。
		length = le16_to_cpu(rx_desc->wb.upper.length);
```

### 5.2 调整 `skb`，再把它交给上层

```c
// 969: 如果一个包跨了多个描述符，而当前驱动不打算支持这种场景，就标记进入丢弃状态。
		if (unlikely(!(staterr & E1000_RXD_STAT_EOP)))
			adapter->flags2 |= FLAG2_IS_DISCARDING;

// 989: 根据是否剥掉 CRC，调整真正有效 payload 长度。
		if (!(adapter->flags2 & FLAG2_CRC_STRIPPING)) {
			if (netdev->features & NETIF_F_RXFCS)
				total_rx_bytes -= 4;
			else
				length -= 4;
		}

// 1008: 如果包很小，可能走 copybreak，重新分配一个更紧凑的新 skb。
		if (length < copybreak) {
			struct sk_buff *new_skb =
				napi_alloc_skb(&adapter->napi, length);
			if (new_skb) {
				buffer_info->skb = skb;
				skb = new_skb;
			}
		}
// 1025: 把 skb 的有效长度推进到真实 payload 长度。
		skb_put(skb, length);

// 1028: 设置接收校验相关状态。
		e1000_rx_checksum(adapter, staterr, skb);
// 1030: 记录 RSS hash。
		e1000_rx_hash(netdev, rx_desc->wb.lower.hi_dword.rss, skb);

// 1032: 关键点，把这个已经变成正式接收包的 skb 交给下一层。
		e1000_receive_skb(adapter, netdev, skb, staterr,
				  rx_desc->wb.upper.vlan);
```

这一段的抽象理解：
- 这是“DMA buffer -> 内核网络包 `skb` -> 上交协议栈”的关键转换点。

---

## 6. `e1000_receive_skb()`：把驱动包交给 GRO / 协议栈

这个函数解决的问题：
- 驱动已经把包收成 `skb` 了，接下来怎么正式交给网络栈更上层。

源码入口：[netdev.c:552](/drivers/net/ethernet/intel/e1000e/netdev.c#L552)。

```c
// 552: 这是驱动把已收到的 skb 往网络栈继续上交的 helper。
static void e1000_receive_skb(struct e1000_adapter *adapter,
			      struct net_device *netdev, struct sk_buff *skb,
			      u32 staterr, __le16 vlan)
{
// 556: 先把 VLAN 标签转成 CPU 字节序。
	u16 tag = le16_to_cpu(vlan);

// 558: 补上硬件时间戳等附加信息。
	e1000e_rx_hwtstamp(adapter, staterr, skb);

// 560: 关键点。根据以太网头判断这是 IPv4、IPv6、ARP 还是别的协议。
	skb->protocol = eth_type_trans(skb, netdev);

// 562: 如果硬件已经解析出 VLAN 标签，就把它挂到 skb 上。
	if (staterr & E1000_RXD_STAT_VP)
		__vlan_hwaccel_put_tag(skb, htons(ETH_P_8021Q), tag);

// 565: 把 skb 交给 napi_gro_receive()，先进入 GRO 接收流程。
	napi_gro_receive(&adapter->napi, skb);
}
```

这一段的抽象理解：
- 驱动做完自己的事后，不是直接调 `ip_rcv()`，而是先交给更通用的 GRO / 接收路径。

---

## 7. `gro_normal_list()`：GRO 最终把包推回通用收包路径

这个函数解决的问题：
- GRO 攒好一批“可以正常往上送”的包之后，怎么把它们交回通用收包路径。

源码入口：[gro.h:520](/include/net/gro.h#L520)。

```c
// 520: 这是 GRO 把当前攒好的一批包一次性交给后续网络栈的入口。
static inline void gro_normal_list(struct gro_node *gro)
{
// 522: 如果当前没有积攒的包，就直接返回。
	if (!gro->rx_count)
		return;
// 524: 关键点。把 gro->rx_list 整体交给通用收包路径。
	netif_receive_skb_list_internal(&gro->rx_list);
// 525: 清空当前 GRO 链表。
	INIT_LIST_HEAD(&gro->rx_list);
// 526: 清零计数。
	gro->rx_count = 0;
}
```

这一段的抽象理解：
- GRO 不是终点，它只是可能先合并一下包，最后还是会把 `skb` 交回通用收包路径。

---

## 8. `__netif_receive_skb_core()`：按二层协议类型分发

这个函数解决的问题：
- 以太网头已经告诉内核“这是什么协议类型”之后，谁负责按类型把包交给 IPv4。

源码入口：[dev.c:5849](/net/core/dev.c#L5849)（`__netif_receive_skb_core`）。  
IPv4 注册点：[af_inet.c:1879](/net/ipv4/af_inet.c#L1879)。

```c
// 6019: 读取 skb->protocol。这个值通常来自前面的 eth_type_trans()。
type = skb->protocol;

// 6022: 按二层协议类型去查对应的 packet_type 注册表。
deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type,
		       &ptype_base[ntohs(type) &
				   PTYPE_HASH_MASK]);

// 6044: 如果找到了对应处理者，就会在后续真正交给它。
if (pt_prev) {
	*ppt_prev = pt_prev;
} else {
// 6053: 如果最后压根没人接这种协议类型，就释放掉这个包。
	kfree_skb_reason(skb, drop_reason);
	ret = NET_RX_DROP;
}
```

```c
// 1879: 这是 IPv4 在二层分发里的注册项。
static struct packet_type ip_packet_type __read_mostly = {
// 1880: 只要以太网类型是 ETH_P_IP，就匹配它。
	.type = cpu_to_be16(ETH_P_IP),
// 1881: 匹配后，把包交给 ip_rcv()。
	.func = ip_rcv,
};
```

这一段的抽象理解：
- 前面 `eth_type_trans()` 说“这是 IPv4”
- 这里就根据 `ETH_P_IP` 找到处理函数 `ip_rcv`

---

## 9. `ip_rcv()` / `ip_local_deliver_finish()` / `ip_protocol_deliver_rcu()`

这个小节解决的问题：
- 包已经进入 IPv4 层后，怎么继续交给 TCP。

源码入口：[ip_input.c:564](/net/ipv4/ip_input.c#L564)（`ip_rcv`），[ip_input.c:227](/net/ipv4/ip_input.c#L227)（`ip_local_deliver_finish`），[ip_input.c:187](/net/ipv4/ip_input.c#L187)（`ip_protocol_deliver_rcu`）。  
TCP 注册点：[af_inet.c:1936](/net/ipv4/af_inet.c#L1936)。

### 9.1 `ip_rcv()`：IPv4 收包入口

```c
// 564: 这是 IPv4 收包入口。
int ip_rcv(struct sk_buff *skb, struct net_device *dev, struct packet_type *pt,
	   struct net_device *orig_dev)
{
// 567: 拿当前网络命名空间。
	struct net *net = dev_net(dev);

// 569: 先做 IPv4 头部校验、长度检查等基础工作。
	skb = ip_rcv_core(skb, net);
// 570: 如果基础检查失败，这个包就到此结束。
	if (skb == NULL)
		return NET_RX_DROP;

// 573: 通过 IPv4 的后续接收流程继续往下走。
	return NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING,
		       net, NULL, skb, dev, NULL,
		       ip_rcv_finish);
}
```

### 9.2 `ip_local_deliver_finish()`：把 IP 头剥掉，再按协议号分发

```c
// 227: 这是 IPv4 本地交付完成阶段。
static int ip_local_deliver_finish(struct net *net, struct sock *sk, struct sk_buff *skb)
{
// 235: 清理一些交付时间相关状态。
	skb_clear_delivery_time(skb);
// 236: 把 IP 头从 skb 前面拨掉。
	__skb_pull(skb, skb_network_header_len(skb));

// 238: 进入 RCU 只读区。
	rcu_read_lock();
// 239: 关键点。按 IP 头里的 protocol 字段，把包继续交给更高层协议，比如 TCP、UDP。
	ip_protocol_deliver_rcu(net, skb, ip_hdr(skb)->protocol);
// 240: 离开 RCU 只读区。
	rcu_read_unlock();
	return 0;
}
```

### 9.3 `ip_protocol_deliver_rcu()`：按 IP 协议号交给 TCP

```c
// 187: 这是 IPv4 里按协议号继续分发的入口。
void ip_protocol_deliver_rcu(struct net *net, struct sk_buff *skb, int protocol)
{
// 189: ipprot 稍后会指向“这个协议号对应的处理函数表项”。
	const struct net_protocol *ipprot;

// 195: 从 IP 协议处理表里查“这个协议号对应哪个处理函数”。
	ipprot = rcu_dereference(inet_protos[protocol]);
	if (ipprot) {
// 205: 关键点。对 TCP 来说，这里最终会调到 tcp_v4_rcv(skb)。
		ret = INDIRECT_CALL_2(ipprot->handler, tcp_v4_rcv, udp_rcv,
				      skb);
// 211: 统计“这个 IP 包已经成功交付给上层协议”。
		__IP_INC_STATS(net, IPSTATS_MIB_INDELIVERS);
	}
}
```

### 9.4 TCP 是怎么注册到这里的

```c
// 1936: 这是 TCP 在 IPv4 协议分发表里的注册项。
net_hotdata.tcp_protocol = (struct net_protocol) {
// 1937: 协议号是 TCP 时，真正处理函数就是 tcp_v4_rcv。
	.handler	=	tcp_v4_rcv,
};
```

这一段的抽象理解：
- 二层按 `ETH_P_IP` 把包交给 `ip_rcv`
- IP 再按 `protocol == TCP` 把包交给 `tcp_v4_rcv`

---

## 10. 这一轮学完后，你必须能复述的 6 句话

1. `e1000_alloc_rx_buffers()` 先给 RX ring 准备 DMA 可写的内存缓冲区。
2. 硬中断 `e1000_intr_msi()` 的关键工作是调度 NAPI，不是把整个协议栈直接跑完。
3. `net_rx_action()` 在 softirq 里批量跑 NAPI。
4. `e1000_clean_rx_irq()` 把 DMA 完成的描述符回收成 `skb`，再交给 `e1000_receive_skb()`。
5. `e1000_receive_skb()` 通过 `napi_gro_receive()` 把包送进 GRO 和后续通用收包路径。
6. `__netif_receive_skb_core()` 按二层协议类型分发给 `ip_rcv()`，`ip_protocol_deliver_rcu()` 再按 IP 协议号分发给 `tcp_v4_rcv()`。
