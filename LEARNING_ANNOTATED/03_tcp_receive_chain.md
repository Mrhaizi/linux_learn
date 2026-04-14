# 03. 一个 TCP 包什么时候真的进了 socket 的收件箱

这一份只想帮你看明白一个核心问题：

> 一个 TCP 包，到底在什么时候，才算正式进了这个 socket 的接收队列？

先把结论压成几句：
- 入口通常从 `tcp_v4_rcv()` 开始。
- 常见已建立连接会很快走到 `tcp_rcv_established()`。
- 真正把数据挂进接收队列的最直接动作，是 `tcp_add_receive_queue()`。
- 数据进队列后，再通过 `tcp_data_ready()` 把“可读”这盏灯点亮。

---

## 0. 先把几个名字讲成人话

### `seq` / `end_seq`

它们是 TCP 的序号。

你先别把它想成“第几个包”，而要把它想成：
- 这条字节流里的字节编号

### `rcv_nxt`

这个值表示：
- 接收端下一个正等着的字节序号

你可以把它想成：
- “我现在按顺序已经收到哪了，下一段该从哪里接上”

### fast path

快路径不是另一种功能，它只是：
- 最常见、最顺的情况走一条更短的路

这里通常指：
- 已建立连接
- 包按顺序到达
- 头部也没什么幺蛾子

### backlog

这是个临时挂起区。

你可以把它想成：
- 收件箱管理员正在忙
- 新快递先放门口缓冲区
- 等管理员腾出手，再把它们拿进来处理

### `out_of_order_queue`

这是乱序队列。

你可以把它想成：
- 包已经到了
- 但它前面还缺一截
- 所以暂时不能交给应用，只能先放旁边等前面的缺口补上

---

## 1. `tcp_v4_rcv()`：TCP 在 IPv4 下接手这个包的第一站

你可以把这里理解成：

> IP 层已经认出来“这是个 TCP 包”了。  
> 那 TCP 接下来第一件事，就是确认包头没问题，再把它找到正确的 socket。

源码入口：[tcp_ipv4.c:2202](/net/ipv4/tcp_ipv4.c#L2202)。

```c
// 2202: IPv4 下，TCP 收包从这里开始。
int tcp_v4_rcv(struct sk_buff *skb)
{
// 2204: net 是当前网络命名空间。
	struct net *net = dev_net_rcu(skb->dev);
// 2205: drop_reason 只是拿来记“如果丢包，是因为什么”。
	enum skb_drop_reason drop_reason;
	const struct iphdr *iph;
	const struct tcphdr *th;
// 2211: sk 稍后会指向“这个包到底属于哪个 socket”。
	struct sock *sk = NULL;
	bool refcounted;
	int ret;

// 2216: 先给丢包原因一个默认值。
	drop_reason = SKB_DROP_REASON_NOT_SPECIFIED;
// 2217: 如果这个包压根不是发给本机主机栈的，就不走今天这条主线了。
	if (skb->pkt_type != PACKET_HOST)
		goto discard_it;

// 2221: 先做统计，这里表示“收到了一个 TCP 段”。
	__TCP_INC_STATS(net, TCP_MIB_INSEGS);

// 2223: 先确认最小 TCP 头能不能安全读出来。
	if (!pskb_may_pull(skb, sizeof(struct tcphdr)))
		goto discard_it;
// 2226: 把 skb 当前数据位置解释成 TCP 头。
	th = (const struct tcphdr *)skb->data;

// 2228: TCP 头长度字段太小，说明这个包连最基本格式都不对。
	if (unlikely(th->doff < sizeof(struct tcphdr) / 4)) {
		drop_reason = SKB_DROP_REASON_PKT_TOO_SMALL;
		goto bad_packet;
	}
// 2232: 再确认完整 TCP 头都能安全读。
	if (!pskb_may_pull(skb, th->doff * 4))
		goto discard_it;

// 2240: 校验和这一步也先做掉，避免后面白忙活。
	if (skb_checksum_init(skb, IPPROTO_TCP, inet_compute_pseudo))
		goto csum_error;
```

```c
// 2243: 前面可能拉过 skb，这里重新拿一次 TCP 头指针。
	th = (const struct tcphdr *)skb->data;
// 2244: IP 头也拿出来。
	iph = ip_hdr(skb);
// 2245: 从这里开始，真正回答“这个包到底属于哪个 socket”。
lookup:
// 2246: 按四元组查 socket：源 IP、目的 IP、源端口、目的端口。
	sk = __inet_lookup_skb(skb, __tcp_hdrlen(th), th->source,
// 2247: 上一行没写完，这里只是把参数写全。
			       th->dest, sdif, &refcounted);
// 2248: 如果找不到，那说明本机现在没有这个连接。
	if (!sk)
		goto no_tcp_socket;

// 2251: TIME_WAIT 是条特殊支线，交给专门逻辑。
	if (sk->sk_state == TCP_TIME_WAIT)
		goto do_time_wait;
```

```c
// 2357: 走到这里，说明前面的检查和过滤都过了。
	th = (const struct tcphdr *)skb->data;
	iph = ip_hdr(skb);
// 2359: 把 IP/TCP 头的一些关键信息记到 skb 控制块里，给后面 TCP 代码用。
	tcp_v4_fill_cb(skb, iph, th);

// 2361: 后面进入协议栈更深层之后，不再需要依赖网卡设备对象。
	skb->dev = NULL;

// 2363: 监听 socket 有它自己的处理方式。
	if (sk->sk_state == TCP_LISTEN) {
		ret = tcp_v4_do_rcv(sk, skb);
		goto put_and_return;
	}

// 2368: 顺手记一下这次包是从哪个 CPU 进来的。
	sk_incoming_cpu_update(sk);
// 2370: 给 socket 上锁，保护接收路径并发。
	bh_lock_sock_nested(sk);
// 2371: 统计“这个 socket 又收到了一个段”。
	tcp_segs_in(tcp_sk(sk), skb);
	ret = 0;
// 2373: 如果当前没有用户线程正拿着这个 socket，就直接继续往下处理。
	if (!sock_owned_by_user(sk)) {
// 2374: 真正继续深入 TCP 接收逻辑，是这一步。
		ret = tcp_v4_do_rcv(sk, skb);
	} else {
// 2376: 如果用户线程正拿着它，就先别硬闯，先挂到 backlog 门口缓冲区。
		if (tcp_add_backlog(sk, skb, &drop_reason))
			goto discard_and_relse;
	}
```

你脑子里应该有的画面：
- `tcp_v4_rcv()` 先查验包，再找 socket。
- 找到 socket 以后，不一定立刻深处理；如果这个 socket 正在被用户线程拿着，包会先放进 backlog。

---

## 2. `tcp_v4_do_rcv()`：已建立连接的常见路径会直接转给 `tcp_rcv_established()`

你可以把这里理解成：

> 现在 socket 已经找到了。  
> 下一步要看它当前是什么状态。  
> 如果是最常见的“已建立连接”，那就直接走收数据的主干道。

源码入口：[tcp_ipv4.c:1906](/net/ipv4/tcp_ipv4.c#L1906)。

```c
// 1906: 已经找到 socket 之后，TCP 继续往下走的入口。
int tcp_v4_do_rcv(struct sock *sk, struct sk_buff *skb)
{
	enum skb_drop_reason reason;
	struct sock *rsk;

// 1911: 先做策略检查，不符合规则的包先拦下。
	reason = psp_sk_rx_policy_check(sk, skb);
	if (reason)
		goto err_discard;

// 1915: 如果这个 socket 正处于 ESTABLISHED，也就是最常见的已连接状态，
// 那就走最快、最常用的那条接收路径。
	if (sk->sk_state == TCP_ESTABLISHED) {
		struct dst_entry *dst;

// 1918: 先拿一下接收侧缓存的路由信息。
		dst = rcu_dereference_protected(sk->sk_rx_dst,
						lockdep_sock_is_held(sk));

// 1921: 这两步更多是配套优化信息，你现在先把它们看成“顺手更新一些接收上下文”。
		sock_rps_save_rxhash(sk, skb);
		sk_mark_napi_id(sk, skb);
// 1923: 如果旧路由缓存失效了，就把它清掉。
		if (dst) {
			if (sk->sk_rx_dst_ifindex != skb->skb_iif ||
			    !INDIRECT_CALL_1(dst->ops->check, ipv4_dst_check,
					     dst, 0)) {
				RCU_INIT_POINTER(sk->sk_rx_dst, NULL);
				dst_release(dst);
			}
		}
// 1931: 这行最重要。
// 真正处理“一个正常已连接 TCP socket 收到包”这件事，直接交给 tcp_rcv_established()。
		tcp_rcv_established(sk, skb);
		return 0;
	}
```

你脑子里应该有的画面：
- `tcp_v4_do_rcv()` 更像一个分流点。
- 已建立连接这条最常见的路，很快就会被送进 `tcp_rcv_established()`。

---

## 3. `tcp_rcv_established()`：正常已连接 TCP 收包的主干道

你可以把这里理解成：

> 这是 TCP 收数据时最常走的一条大路。  
> 包如果按顺序、格式也正常，常常就在这里一路很顺地走下去。

源码入口：[tcp_input.c:6259](/net/ipv4/tcp_input.c#L6259)。

```c
// 6259: 已建立连接的常见接收路径。
void tcp_rcv_established(struct sock *sk, struct sk_buff *skb)
{
	const struct tcphdr *th = (const struct tcphdr *)skb->data;
	struct tcp_sock *tp = tcp_sk(sk);
	unsigned int len = skb->len;

// 6289: 这里是在判断“这次能不能命中快路径”。
// 条件大意是：头部符合预期、包正好接在 rcv_nxt 后面、ACK 也没乱来。
	if ((tcp_flag_word(th) & TCP_HP_BITS) == tp->pred_flags &&
	    TCP_SKB_CB(skb)->seq == tp->rcv_nxt &&
	    !after(TCP_SKB_CB(skb)->ack_seq, tp->snd_nxt)) {
		int tcp_header_len = tp->tcp_header_len;
		s32 delta = 0;
		int flag = 0;
```

```c
// 6320: 如果整个包长度只到 TCP 头，那它其实只是 ACK，不带用户数据。
		if (len <= tcp_header_len) {
// 6322: 最常见的纯 ACK 情况就在这里处理掉。
			if (len == tcp_header_len) {
				tcp_ack(sk, skb, flag);
				__kfree_skb(skb);
				tcp_data_snd_check(sk);
				return;
			}
		} else {
// 6349: 走到这里就说明：这个包里带了真正的数据。
			int eaten = 0;
			bool fragstolen = false;

// 6352: 校验和不对，不能往下走。
			if (tcp_checksum_complete(skb))
				goto csum_error;

// 6368: 先把 TCP 头收拾干净，把 skb 变成“更像纯 payload”的样子。
			tcp_cleanup_skb(skb);
			__skb_pull(skb, tcp_header_len);
```

```c
// 6395: 真正把这段数据往“这个 socket 的正式接收队列”推进，是这里。
			eaten = tcp_queue_rcv(sk, skb, &fragstolen);

// 6398: 这一步可以理解成：告诉 TCP “这次确实收到了用户数据”。
			tcp_event_data_recv(sk, skb);

// 6400: 如果 ACK 这边也有事要处理，就顺手处理 ACK。
			if (TCP_SKB_CB(skb)->ack_seq != tp->snd_una) {
				tcp_ack(sk, skb, flag | FLAG_DATA);
				tcp_data_snd_check(sk);
			} else {
				tcp_update_wl(tp, TCP_SKB_CB(skb)->seq);
			}

// 6412: 该回 ACK 的条件再检查一下。
			__tcp_ack_snd_check(sk, 0);
// 6413: 这一行也非常关键。
// 数据一旦进了接收路径，就在这里点亮“这个 socket 现在可读”的灯。
			tcp_data_ready(sk);
			return;
		}
	}
```

你脑子里应该有的画面：
- 纯 ACK 和带数据的包，在这里分开。
- 真带数据的包，会在这里继续往 `tcp_queue_rcv()` 走。
- 然后再调用 `tcp_data_ready()`，告诉后面“这个连接现在有东西可以读了”。

---

## 4. `tcp_queue_rcv()`：把数据推进正式接收队列

你可以把这里理解成：

> 这是“把数据塞进这个连接收件箱”之前的最后一道小门。  
> 它先看看能不能跟队尾并一下，不能并就老老实实入队。

源码入口：[tcp_input.c:5283](/net/ipv4/tcp_input.c#L5283)。

```c
// 5283: 把 skb 往接收队列推进。
static int __must_check tcp_queue_rcv(struct sock *sk, struct sk_buff *skb,
				      bool *fragstolen)
{
	int eaten;
// 5286: 先看看接收队列尾巴是谁，等会有机会就和它拼一下。
	struct sk_buff *tail = skb_peek_tail(&sk->sk_receive_queue);

// 5288: 如果能和队尾 coalesce，就不用再单独挂一个 skb 了。
	eaten = (tail &&
		 tcp_try_coalesce(sk, tail,
				  skb, fragstolen)) ? 1 : 0;
// 5291: 不管是并了还是准备单独入队，都先把 rcv_nxt 往后推。
	tcp_rcv_nxt_update(tcp_sk(sk), TCP_SKB_CB(skb)->end_seq);
// 5292: 如果没被并掉，那就正式放进接收队列。
	if (!eaten) {
// 5294: 真正的入队动作又往下交给 tcp_add_receive_queue()。
		tcp_add_receive_queue(sk, skb);
// 5295: 顺手把这个 skb 的 owner 记成当前 socket。
		skb_set_owner_r(skb, sk);
	}
	return eaten;
}
```

你脑子里应该有的画面：
- `tcp_queue_rcv()` 像个小分拣口。
- 能跟队尾拼起来就拼，不能拼就交给下一步正式入队。

---

## 5. `tcp_add_receive_queue()`：最直接的入队动作就在这里

你可以把这里理解成：

> 如果你只想抓住“数据到底是哪一行正式进了接收队列”，那就记这一行。

源码入口：[tcp.h:758](/include/net/tcp.h#L758)。

```c
// 758: 这是个很薄的内联函数。
static inline void tcp_add_receive_queue(struct sock *sk, struct sk_buff *skb)
{
// 760: 先做队列级别的统计更新。
	skb_condense(skb);
// 761: 真正最该记住的是下一行。
// 它的意思就是：把这个 skb 挂到 sk_receive_queue 尾部。
	__skb_queue_tail(&sk->sk_receive_queue, skb);
}
```

你脑子里应该有的画面：
- `sk_receive_queue` 就是“这个 TCP 连接的收件箱”。
- `__skb_queue_tail()` 就是“把这份数据放进收件箱里”。

---

## 6. `tcp_data_ready()`：数据进箱后，顺手把“可读”这盏灯点亮

你可以把这里理解成：

> 数据都已经进接收队列了，总得有人去说一句：“现在能读了。”

源码入口：[tcp_input.c:5352](/net/ipv4/tcp_input.c#L5352)。

```c
// 5352: 数据入队后，用这个函数决定要不要发“可读通知”。
void tcp_data_ready(struct sock *sk)
{
// 5353: 只要已经达到可读条件，或者这个 socket 已经结束，就调 sk_data_ready。
	if (tcp_epollin_ready(sk, sk->sk_rcvlowat) || sock_flag(sk, SOCK_DONE))
// 5354: 默认情况下，这里会走到 sock_def_readable()。
		sk->sk_data_ready(sk);
}
```

你脑子里应该有的画面：
- 入队是“数据真的来了”。
- `tcp_data_ready()` 是“顺手把通知灯点亮”。
- 这就是为什么 TCP 入队之后，后面的 `epoll` 很快就能知道这个 socket 可读了。

---

## 7. `tcp_data_queue()`：没命中快路径时，慢路径在这里继续干活

你可以把这里理解成：

> 不是所有包都能一路丝滑地走快路径。  
> 慢一点、复杂一点的情况，会落到 `tcp_data_queue()` 里继续处理。

源码入口：[tcp_input.c:5358](/net/ipv4/tcp_input.c#L5358)。

```c
// 5358: 慢路径的数据排队逻辑。
static void tcp_data_queue(struct sock *sk, struct sk_buff *skb)
{
	struct tcp_sock *tp = tcp_sk(sk);
	enum skb_drop_reason reason;
	bool fragstolen;
	int eaten;

// 5370: 空数据包就别继续折腾了。
	if (TCP_SKB_CB(skb)->seq == TCP_SKB_CB(skb)->end_seq) {
		__kfree_skb(skb);
		return;
	}
// 5374: 先把 TCP 头清理掉，再把数据部分往前推。
	tcp_cleanup_skb(skb);
	__skb_pull(skb, tcp_hdr(skb)->doff * 4);

// 5380: 这几行注释说得很直接：
// 按序到达的数据进正式接收队列；
// 不按序的数据进乱序队列。
	/*  Queue data for delivery to the user.
	 *  Packets in sequence go to the receive queue.
	 *  Out of sequence packets to the out_of_order_queue.
	 */
// 5384: 如果这个包正好就是 rcv_nxt，也就是“正好接在当前已收数据后面”，
// 那它就是按序数据。
	if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt) {
```

```c
// 5402: 如果内存预算够，就继续把它往正式接收队列里推进。
queue_and_out:
		if (tcp_try_rmem_schedule(sk, skb, skb->truesize)) {
// 5408: 预算不够时，要赶紧安排 ACK/窗口相关处理，并且可能丢包。
			inet_csk(sk)->icsk_ack.pending |=
					(ICSK_ACK_NOMEM | ICSK_ACK_NOW);
			inet_csk_schedule_ack(sk);
			sk->sk_data_ready(sk);
			if (skb_queue_len(&sk->sk_receive_queue) && skb->len) {
				reason = SKB_DROP_REASON_PROTO_MEM;
				goto drop;
			}
			sk_forced_mem_schedule(sk, skb->truesize);
		}

// 5421: 内存没问题以后，最终还是会回到 tcp_queue_rcv()。
		eaten = tcp_queue_rcv(sk, skb, &fragstolen);
		if (skb->len)
			tcp_event_data_recv(sk, skb);
		if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
			tcp_fin(sk);
```

```c
// 5428: 如果前面还堆着乱序数据，就试着补一轮。
		if (!RB_EMPTY_ROOT(&tp->out_of_order_queue)) {
			tcp_ofo_queue(sk);

// 5433: 如果这一轮把缺口补齐了，就尽快安排 ACK。
			if (RB_EMPTY_ROOT(&tp->out_of_order_queue))
				inet_csk(sk)->icsk_ack.pending |= ICSK_ACK_NOW;
		}
```

你脑子里应该有的画面：
- `tcp_data_queue()` 就是在处理“情况没那么完美”的那堆包。
- 按序的，还是尽量推进正式接收队列。
- 乱序的，先放旁边，等能接上了再搬进来。

---

## 8. `tcp_ofo_queue()`：乱序数据什么时候能搬回正式队列

你可以把这里理解成：

> 乱序队列不是终点站。  
> 一旦前面的缺口被补上了，这些“先到一步的包”会被搬回正式接收队列。

源码入口：[tcp_input.c:5043](/net/ipv4/tcp_input.c#L5043)。

```c
// 5043: 处理 out_of_order_queue，把现在终于能接上的乱序包搬回来。
static void tcp_ofo_queue(struct sock *sk)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct sk_buff *skb, *tail;
	struct rb_node *p;

// 5050: 从乱序红黑树里拿最靠前的一个开始看。
	p = rb_first(&tp->out_of_order_queue);
	while (p) {
		skb = rb_to_skb(p);
// 5053: 如果这个 skb 还是排在 rcv_nxt 之后，说明缺口还没补上，先停。
		if (after(TCP_SKB_CB(skb)->seq, tp->rcv_nxt))
			break;

		p = rb_next(p);
// 5063: 先把它从乱序队列摘掉。
		rb_erase(&skb->rbnode, &tp->out_of_order_queue);

// 5070: 如果它其实已经完全落后了，就直接丢掉。
		if (unlikely(!after(TCP_SKB_CB(skb)->end_seq, tp->rcv_nxt))) {
			tcp_drop_reason(sk, skb, SKB_DROP_REASON_TCP_OFO_DROP);
			continue;
		}

// 5075: 看看能不能和正式接收队列尾巴拼一下。
		tail = skb_peek_tail(&sk->sk_receive_queue);
		eaten = tail && tcp_try_coalesce(sk, tail, skb, &fragstolen);
// 5077: 现在既然能接上了，就把 rcv_nxt 往后推。
		tcp_rcv_nxt_update(tp, TCP_SKB_CB(skb)->end_seq);
// 5079: 如果没被拼掉，就正式挂进接收队列。
		if (!eaten)
			tcp_add_receive_queue(sk, skb);
		else
			kfree_skb_partial(skb, fragstolen);
	}
}
```

你脑子里应该有的画面：
- 乱序队列像“旁边先堆着的一摞包”。
- 一旦前面那截补上了，这些包就会被顺次搬进正式接收队列。

---

## 9. 这一轮你至少要能自己讲出来的 5 句话

1. TCP 在 IPv4 下接手一个包，是从 `tcp_v4_rcv()` 开始的；它先查验包，再找到目标 socket。
2. 已建立连接的常见路径会很快走到 `tcp_rcv_established()`。
3. `tcp_queue_rcv()` 是把数据推进接收队列前的最后一道小门，真正最直接的入队动作在 `tcp_add_receive_queue()`。
4. `sk_receive_queue` 就是这个连接正式给应用准备的收件箱；数据一旦挂进去，应用后面就能通过 `recv()` 来拿。
5. `backlog` 是门口暂存区，`out_of_order_queue` 是乱序暂存区，它们都不是最终交给应用读的数据队列。
