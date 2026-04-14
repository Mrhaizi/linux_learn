# 03. TCP 收包到 `sk_receive_queue` 的逐行注释

这一份只回答一个问题：

> 一个 TCP 包，什么时候正式进入 socket 的接收队列？

先记住结论：
- 真正入队的位置是 `tcp_add_receive_queue()`
- 常见主线入口是 `tcp_v4_rcv()`
- 已建立连接的快路径会走 `tcp_rcv_established()`
- 入队后再通过 `tcp_data_ready()` 触发“socket 可读”通知

---

## 0. 先解释几个术语

### `seq` / `end_seq`

它们是 TCP 序号。

你可以把 TCP 序号理解成：
- 整条字节流里的“字节编号”

不是“第几个包”，而是“第几个字节”。

### `rcv_nxt`

它表示：
- TCP 接收端下一个期望收到的序号

你可以把它理解成：
- “我现在按顺序已经收到了哪里，接下来应该等哪个字节编号”

### fast path

快路径。

意思不是“另一个功能”，而是：
- 对最常见、最规则的情况走一条更短的代码路径

在这里就是：
- 已建立连接
- 包按顺序到达
- 头部格式符合预期

### backlog

它是：
- socket 被用户线程持锁时，网络包暂时不能立刻深入处理，就先挂起来的临时队列

你可以把它理解成：
- “收件箱管理员正在操作这个箱子，新的货先放门口缓冲区”

### `out_of_order_queue`

乱序队列。

意思是：
- 包已经到了，但它前面还有缺口
- 不能立刻交给应用
- 先放这里，等缺口补齐后再搬进正式接收队列

---

## 1. `tcp_v4_rcv()`：IPv4 TCP 收包入口

这个函数解决的问题：
- 一个 IPv4 包已经被 IP 层认定为 TCP 之后，TCP 从哪里开始接管它，并把它找到对应的 socket。

源码入口：[tcp_ipv4.c](/net/ipv4/tcp_ipv4.c#L2202)，定位到第 2202 行。

### 1.1 先做最基本的包头检查

```c
// 2202: tcp_v4_rcv() 是 IPv4 下 TCP 收包入口。
int tcp_v4_rcv(struct sk_buff *skb)
{
// 2204: 拿当前网络命名空间。
	struct net *net = dev_net_rcu(skb->dev);
// 2205: drop_reason 用来记“为什么丢包”。
	enum skb_drop_reason drop_reason;
// 2209: 准备读取 IPv4 头。
	const struct iphdr *iph;
// 2210: 准备读取 TCP 头。
	const struct tcphdr *th;
// 2211: sk 稍后会指向目标 socket。
	struct sock *sk = NULL;
// 2212: refcounted 表示这次查找到的 socket 是否带额外引用。
	bool refcounted;
// 2213: ret 保存后续返回值。
	int ret;

// 2216: 先初始化丢包原因。
	drop_reason = SKB_DROP_REASON_NOT_SPECIFIED;
// 2217: 如果这个包不是发给本机主机栈的，就不走当前主线。
	if (skb->pkt_type != PACKET_HOST)
// 2218: 直接进入丢弃逻辑。
		goto discard_it;

// 2221: 统计 TCP 入段计数。
	__TCP_INC_STATS(net, TCP_MIB_INSEGS);

// 2223: 确认当前 skb 至少能安全读出最小 TCP 头。
	if (!pskb_may_pull(skb, sizeof(struct tcphdr)))
		goto discard_it;
// 2226: 把当前 skb->data 解释成 TCP 头。
	th = (const struct tcphdr *)skb->data;

// 2228: 检查 TCP 头长度字段是否合法。
	if (unlikely(th->doff < sizeof(struct tcphdr) / 4)) {
// 2229: 头太小，说明不是合法 TCP 包。
		drop_reason = SKB_DROP_REASON_PKT_TOO_SMALL;
		goto bad_packet;
	}
// 2232: 再确认整个 TCP 头都能安全读取。
	if (!pskb_may_pull(skb, th->doff * 4))
		goto discard_it;

// 2240: 初始化 TCP 校验和检查。
	if (skb_checksum_init(skb, IPPROTO_TCP, inet_compute_pseudo))
		goto csum_error;
```

这一段的抽象理解：
- TCP 接管包之前，先确认“这东西至少是个合法的 TCP 包头”。

### 1.2 按四元组找到目标 socket

```c
// 2243: 重新取 TCP 头指针，确保前面可能拉伸过 skb 后仍然正确。
	th = (const struct tcphdr *)skb->data;
// 2244: 拿到 IP 头。
	iph = ip_hdr(skb);
// 2245: 从这里开始查“这个包属于哪个 socket”。
lookup:
// 2246: 根据源地址、目的地址、源端口、目的端口去查 socket。
	sk = __inet_lookup_skb(skb, __tcp_hdrlen(th), th->source,
// 2247: 续行，补全查找参数。
			       th->dest, sdif, &refcounted);
// 2248: 如果根本找不到对应 socket，说明这个连接在本机不存在。
	if (!sk)
		goto no_tcp_socket;

// 2251: 如果命中的是 TIME_WAIT socket，也走专门分支。
	if (sk->sk_state == TCP_TIME_WAIT)
		goto do_time_wait;
```

这一段的抽象理解：
- `tcp_v4_rcv()` 最重要的一件事之一，就是先把这个包找到它真正属于的那个 socket。

### 1.3 找到 socket 后，要么直接处理，要么先挂 backlog

```c
// 2357: 经过前面的过滤和策略检查后，再次确认 TCP/IP 头。
	th = (const struct tcphdr *)skb->data;
	iph = ip_hdr(skb);
// 2359: 把头部信息填到 skb 控制块里，供后续 TCP 代码使用。
	tcp_v4_fill_cb(skb, iph, th);

// 2361: 进入更高层协议处理后，不再依赖具体网卡设备对象。
	skb->dev = NULL;

// 2363: 监听 socket 走监听态逻辑。
	if (sk->sk_state == TCP_LISTEN) {
		ret = tcp_v4_do_rcv(sk, skb);
		goto put_and_return;
	}

// 2368: 更新这个 socket 最近一次收包关联的 CPU。
	sk_incoming_cpu_update(sk);
// 2370: 给 socket 加 BH 锁，保护接收路径并发。
	bh_lock_sock_nested(sk);
// 2371: 统计“这个 socket 收到了一个段”。
	tcp_segs_in(tcp_sk(sk), skb);
	ret = 0;
// 2373: 如果当前没有用户线程持有这个 socket，就可以继续深入处理。
	if (!sock_owned_by_user(sk)) {
// 2374: 进入下一层接收逻辑。
		ret = tcp_v4_do_rcv(sk, skb);
	} else {
// 2376: 否则不能立刻深入处理，先把包挂到 backlog 临时队列里。
		if (tcp_add_backlog(sk, skb, &drop_reason))
			goto discard_and_relse;
	}
```

这一段的抽象理解：
- 找到 socket 后，不代表立刻就能深入处理；如果用户线程正拿着它，包可能会先挂 backlog。

---

## 2. `tcp_v4_do_rcv()`：已建立连接常见路径往 `tcp_rcv_established()` 走

这个函数解决的问题：
- 已经找到目标 socket 之后，按 TCP 状态继续往下走，常见的已建立连接路径会在哪里分叉出来。

源码入口：[tcp_ipv4.c](/net/ipv4/tcp_ipv4.c#L1906)，定位到第 1906 行。

```c
// 1906: 这是“已经找到目标 socket 后，再根据 TCP 状态继续处理”的入口。
int tcp_v4_do_rcv(struct sock *sk, struct sk_buff *skb)
{
// 1908: reason 用来记录丢包/复位原因。
	enum skb_drop_reason reason;
// 1909: rsk 用于后续 reset 分支。
	struct sock *rsk;

// 1911: 先做策略检查。
	reason = psp_sk_rx_policy_check(sk, skb);
// 1912: 如果策略检查不通过，直接丢掉。
	if (reason)
		goto err_discard;

// 1915: 关键点。已建立连接走最常见的快路径。
	if (sk->sk_state == TCP_ESTABLISHED) {
// 1916: dst 是接收侧缓存的路由信息。
		struct dst_entry *dst;

// 1918: 取出现有路由缓存。
		dst = rcu_dereference_protected(sk->sk_rx_dst,
						lockdep_sock_is_held(sk));

// 1921: 记录接收哈希和 CPU 相关信息。对主线先当作附加优化。
		sock_rps_save_rxhash(sk, skb);
// 1922: 记录这次包关联的 NAPI id。
		sk_mark_napi_id(sk, skb);
// 1923: 如果已有路由缓存，还要顺手校验它是否仍然有效。
		if (dst) {
			if (sk->sk_rx_dst_ifindex != skb->skb_iif ||
			    !INDIRECT_CALL_1(dst->ops->check, ipv4_dst_check,
					     dst, 0)) {
				RCU_INIT_POINTER(sk->sk_rx_dst, NULL);
				dst_release(dst);
			}
		}
// 1931: 关键点。已建立连接的常见路径直接交给 tcp_rcv_established()。
		tcp_rcv_established(sk, skb);
		return 0;
	}

// 1935: 如果不是快路径，就走更通用的状态机处理。
	if (tcp_checksum_complete(skb))
		goto csum_err;

// 1954: 非已建立连接等其他状态，走更通用的 TCP 状态机逻辑。
	reason = tcp_rcv_state_process(sk, skb);
	if (reason) {
		rsk = sk;
		goto reset;
	}
	return 0;
}
```

这一段的抽象理解：
- 对你这条主线来说，最常走的就是：
  `tcp_v4_rcv -> tcp_v4_do_rcv -> tcp_rcv_established`

---

## 3. `tcp_rcv_established()`：已建立连接的快路径

这个函数解决的问题：
- 在最常见的已建立连接场景里，带数据的包如何直接被推进到 socket 接收路径。

源码入口：[tcp_input.c](/net/ipv4/tcp_input.c#L6259)，定位到第 6259 行。

### 3.1 快路径命中条件

```c
// 6259: 这是已建立连接下的主要接收处理函数。
void tcp_rcv_established(struct sock *sk, struct sk_buff *skb)
{
// 6261: reason 用来记录丢包原因。
	enum skb_drop_reason reason = SKB_DROP_REASON_NOT_SPECIFIED;
// 6262: 拿当前包的 TCP 头。
	const struct tcphdr *th = (const struct tcphdr *)skb->data;
// 6263: 拿这个 socket 的 TCP 专属状态。
	struct tcp_sock *tp = tcp_sk(sk);
// 6264: len 是当前包长度。
	unsigned int len = skb->len;

// 6299: 这里开始判断快路径是否命中。头部模式必须符合预测。
	if ((tcp_flag_word(th) & TCP_HP_BITS) == tp->pred_flags &&
// 6300: 而且这个包必须按序到达，起始序号正好等于 rcv_nxt。
	    TCP_SKB_CB(skb)->seq == tp->rcv_nxt &&
// 6301: ACK 一侧也不能表现异常。
	    !after(TCP_SKB_CB(skb)->ack_seq, tp->snd_nxt)) {
```

这一段的抽象理解：
- 快路径只处理“最常见、最规整”的已建立连接收包场景。

### 3.2 纯 ACK 和带数据包在这里分叉

```c
// 6330: 如果整个包长度还不超过 TCP 头长度，说明它可能只是纯 ACK。
		if (len <= tcp_header_len) {
// 6348: 纯 ACK 只处理 ACK 逻辑。
			tcp_ack(sk, skb, flag);
// 6349: 处理完就释放 skb，不进入接收队列。
			__kfree_skb(skb);
// 6351: 纯 ACK 到此结束。
			return;
		} else {
// 6362: 否则说明这是带 payload 的包，进入你最关心的数据接收路径。
			int eaten = 0;
			bool fragstolen = false;

// 6366: 先补做完整校验和检查。
			if (tcp_checksum_complete(skb))
				goto csum_error;
// 6369: 还要确认它没有超出当前接收窗口。
			if (after(TCP_SKB_CB(skb)->end_seq,
				  tp->rcv_nxt + tcp_receive_window(tp)))
				goto validate;
// 6373: 还要确认当前接收内存预算大致够用。
			if ((int)skb->truesize > sk->sk_forward_alloc)
				goto step5;
```

### 3.3 带数据包怎么进入接收路径

```c
// 6390: 清理 skb 上不再需要的状态。
			tcp_cleanup_skb(skb);
// 6391: 把 TCP 头从 skb 前面拨掉，让后面看到的就是 payload。
			__skb_pull(skb, tcp_header_len);
// 6392: 更新 ECN 相关统计。对主线先把它当作附加状态维护。
			tcp_ecn_received_counters(sk, skb,
						  len - tcp_header_len);
// 6395: 关键点。真正把这段数据往 socket 接收队列推进的是 tcp_queue_rcv()。
			eaten = tcp_queue_rcv(sk, skb, &fragstolen);

// 6397: 更新“收到数据”相关的 TCP 状态。
			tcp_event_data_recv(sk, skb);

// 6399: 如果 ACK 一侧也发生推进，就顺手处理 ACK 逻辑。
			if (TCP_SKB_CB(skb)->ack_seq != tp->snd_una) {
				tcp_ack(sk, skb, flag | FLAG_DATA);
				tcp_data_snd_check(sk);
				if (!inet_csk_ack_scheduled(sk))
					goto no_ack;
			} else {
				tcp_update_wl(tp, TCP_SKB_CB(skb)->seq);
			}

// 6409: 检查是否需要发 ACK。
			__tcp_ack_snd_check(sk, 0);
no_ack:
// 6411: 如果这个 skb 已经被前一个 skb 吃掉合并了，就释放残余部分。
			if (eaten)
				kfree_skb_partial(skb, fragstolen);
// 6413: 关键点。数据进了接收路径后，调用 tcp_data_ready() 点亮“socket 可读”。
			tcp_data_ready(sk);
			return;
		}
	}
```

### 3.4 没命中快路径，就走 `tcp_data_queue()`

```c
// 6418: 没命中快路径，就进入慢路径。
slow_path:
// 6430: 慢路径下先做更完整的输入校验。
validate:
	if (!tcp_validate_incoming(sk, skb, th, 1))
		return;

// 6444: 先处理紧急数据等特殊语义。
	tcp_urg(sk, skb, th);

// 6448: 慢路径里，真正的数据主体处理交给 tcp_data_queue()。
	tcp_data_queue(sk, skb);

// 6450-6451: 顺手维护发送侧检查和 ACK 检查。
	tcp_data_snd_check(sk);
	tcp_ack_snd_check(sk);
	return;
}
```

这一段的抽象理解：
- 快路径下最重要的主线是：
  `tcp_rcv_established -> tcp_queue_rcv -> tcp_data_ready`
- 没命中快路径时，则是：
  `tcp_rcv_established -> tcp_data_queue -> ...`

---

## 4. `tcp_queue_rcv()`：真正把 `skb` 往接收队列塞

这个函数解决的问题：
- 当前这段 TCP 数据，是直接新建一个接收队列节点，还是和队尾已有 `skb` 合并。

源码入口：[tcp_input.c](/net/ipv4/tcp_input.c#5283)，定位到第 5283 行。

```c
// 5283: 这是一个很关键的小函数，它决定当前 skb 是直接入队还是先尝试和队尾合并。
static int __must_check tcp_queue_rcv(struct sock *sk, struct sk_buff *skb,
				      bool *fragstolen)
{
// 5286: eaten 表示当前 skb 是否被前一个 skb 吃掉合并了。
	int eaten;
// 5287: 先看当前接收队列尾部有没有已有 skb。
	struct sk_buff *tail = skb_peek_tail(&sk->sk_receive_queue);

// 5289: 如果队尾存在，优先尝试和队尾合并。
	eaten = (tail &&
		 tcp_try_coalesce(sk, tail,
				  skb, fragstolen)) ? 1 : 0;
// 5292: 不管是合并还是新入队，按序收到的数据范围都推进了，所以 rcv_nxt 也要更新。
	tcp_rcv_nxt_update(tcp_sk(sk), TCP_SKB_CB(skb)->end_seq);
// 5293: 如果没有被合并吃掉，就真的要新入队。
	if (!eaten) {
// 5294: 关键点，把 skb 正式挂到 sk_receive_queue 尾部。
		tcp_add_receive_queue(sk, skb);
// 5295: 把这个 skb 的接收侧所有权记到当前 socket 上。
		skb_set_owner_r(skb, sk);
	}
// 5297: 返回是否被合并吃掉。
	return eaten;
}
```

这一段的抽象理解：
- TCP 不一定每来一个包都新建一个接收队列节点，它会尽量和队尾 `skb` 合并。

---

## 5. `tcp_add_receive_queue()`：最直接的入队动作

这个函数解决的问题：
- 当前 `skb` 真正被挂到 `sk_receive_queue` 的那一行到底在哪里。

源码入口：[tcp.h](/include/net/tcp.h#L758)，定位到第 758 行。

```c
// 758: 这是 TCP 接收队列最直接的入队 helper。
static inline void tcp_add_receive_queue(struct sock *sk, struct sk_buff *skb)
{
// 760: 调试断言，确认这个 skb 上不该残留某些路由状态。
	DEBUG_NET_WARN_ON_ONCE(skb_dst(skb));
// 761: 调试断言，确认不该残留某些安全路径状态。
	DEBUG_NET_WARN_ON_ONCE(secpath_exists(skb));
// 762: 关键点。这一行就是“把当前 skb 挂到这个 socket 的接收队列尾部”。
	__skb_queue_tail(&sk->sk_receive_queue, skb);
}
```

这一段的抽象理解：
- “一个包什么时候正式进入 socket 接收队列”最值得记住的直接答案就是这一行。

---

## 6. `tcp_data_ready()`：数据入队后，点亮“可读”灯

这个函数解决的问题：
- 数据已经进了接收队列后，谁来负责告诉 socket：“你现在可以让上层读了。”

源码入口：[tcp_input.c](/net/ipv4/tcp_input.c#5352)，定位到第 5352 行。

```c
// 5352: 这是 TCP 层对“这个 socket 现在可读了”的统一通知点。
void tcp_data_ready(struct sock *sk)
{
// 5354: 如果已经达到可读条件，比如排队字节数达到低水位，或者连接已经结束，就继续通知。
	if (tcp_epollin_ready(sk, sk->sk_rcvlowat) || sock_flag(sk, SOCK_DONE))
// 5355: 调用 socket 的“数据已就绪”回调。默认情况下它指向 sock_def_readable()。
		sk->sk_data_ready(sk);
}
```

这一段的抽象理解：
- TCP 这边已经确认：“这个 socket 现在该算可读了。”
- 接下来它通过 `sk->sk_data_ready()` 把通知抛给 socket 层。

---

## 7. `tcp_data_queue()`：慢路径和乱序补齐时的主体逻辑

这个函数解决的问题：
- 没命中快路径时，怎样处理按序数据、内存预算、FIN 和乱序补齐，再把数据推进接收队列。

源码入口：[tcp_input.c](/net/ipv4/tcp_input.c#5358)，定位到第 5358 行。

### 7.1 先把头部剥掉，判断是不是按序数据

```c
// 5358: 这是慢路径里处理数据主体的核心函数。
static void tcp_data_queue(struct sock *sk, struct sk_buff *skb)
{
// 5360: tp 是这个 socket 的 TCP 专属状态。
	struct tcp_sock *tp = tcp_sk(sk);
// 5361-5363: 这些变量分别保存丢包原因、是否偷走 frag、以及是否被合并吃掉。
	enum skb_drop_reason reason;
	bool fragstolen;
	int eaten;

// 5377: 先清理 skb 上不再需要的状态。
	tcp_cleanup_skb(skb);
// 5378: 把 TCP 头从 skb 前面拨掉，后面看到的就主要是 payload 了。
	__skb_pull(skb, tcp_hdr(skb)->doff * 4);

// 5380: 初始化丢包原因。
	reason = SKB_DROP_REASON_NOT_SPECIFIED;
// 5381: 清理一轮新的 DSACK 相关状态。
	tp->rx_opt.dsack = 0;

// 5387: 如果这个包的起始序号正好等于 rcv_nxt，说明它按序到达，可以直接往正式交付路径走。
	if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt) {
// 5388: 但还要先确认接收窗口是不是关着。
		if (tcp_receive_window(tp) == 0) {
// 5395-5397: 某些特殊 FIN 包仍然允许进入后续路径。
			if (!skb->len &&
			    (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN))
				goto queue_and_out;
// 5399: 否则窗口关闭下收到普通数据，就准备丢弃。
			reason = SKB_DROP_REASON_TCP_ZEROWINDOW;
			goto out_of_window;
		}
```

### 7.2 先过内存预算，再入队

```c
queue_and_out:
// 5406: 先检查接收内存预算够不够。
		if (tcp_try_rmem_schedule(sk, skb, skb->truesize)) {
// 5408-5410: 如果内存紧张，至少先安排 ACK 等补救动作。
			inet_csk(sk)->icsk_ack.pending |=
					(ICSK_ACK_NOMEM | ICSK_ACK_NOW);
			inet_csk_schedule_ack(sk);
// 5411: 还会尽早通知一次“这个 socket 有数据可读了”，避免读者一直睡死。
			sk->sk_data_ready(sk);

// 5413: 如果接收队列里已经有数据且当前包也有长度，就按内存不足处理。
			if (skb_queue_len(&sk->sk_receive_queue) && skb->len) {
				reason = SKB_DROP_REASON_PROTO_MEM;
				goto drop;
			}
// 5418: 必要时强行记账这部分内存。
			sk_forced_mem_schedule(sk, skb->truesize);
		}

// 5421: 关键点。最终还是通过 tcp_queue_rcv() 把数据推进正式接收队列。
		eaten = tcp_queue_rcv(sk, skb, &fragstolen);
// 5422: 如果这包里确实有数据，就更新“收到数据”的状态。
		if (skb->len)
			tcp_event_data_recv(sk, skb);
// 5424: 如果还带 FIN，要顺手处理连接结束语义。
		if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
			tcp_fin(sk);
```

### 7.3 如果之前有乱序数据，试着把它们补回正式队列

```c
// 5427: 如果之前已经积累了乱序队列，现在要试试看缺口是不是补上了。
		if (!RB_EMPTY_ROOT(&tp->out_of_order_queue)) {
// 5428: 把能按序衔接上的乱序数据搬回正式接收队列。
			tcp_ofo_queue(sk);

// 5433: 如果搬完之后乱序队列空了，说明缺口已经补齐。
			if (RB_EMPTY_ROOT(&tp->out_of_order_queue))
// 5434: 这时通常应该尽快发 ACK。
				inet_csk(sk)->icsk_ack.pending |= ICSK_ACK_NOW;
		}

// 5437-5438: 如果有 SACK 信息，也顺手整理。
		if (tp->rx_opt.num_sacks)
			tcp_sack_remove(tp);

// 5440: 重新检查这个连接是否还能回到快路径。
		tcp_fast_path_check(sk);

// 5442: 如果当前 skb 被合并吃掉，就释放残余部分。
		if (eaten > 0)
			kfree_skb_partial(skb, fragstolen);
// 5444: 只要 socket 还活着，就继续发“可读”通知。
		if (!sock_flag(sk, SOCK_DEAD))
// 5445: 入队完成后，点亮“可读”灯。
			tcp_data_ready(sk);
		return;
	}
```

这一段的抽象理解：
- 慢路径下，按序数据最终还是会走到 `tcp_queue_rcv()`
- 如果乱序队列里的缺口补齐了，也会被重新搬回正式接收队列

---

## 8. `tcp_ofo_queue()`：乱序数据什么时候搬回正式接收队列

这个函数解决的问题：
- 乱序到达的那批数据，什么时候才能正式算“已经能交给应用读了”。

源码入口：[tcp_input.c](/net/ipv4/tcp_input.c#5043)，定位到第 5043 行。

```c
// 5043: ofo 是 out-of-order 的缩写，这个函数专门处理乱序队列。
static void tcp_ofo_queue(struct sock *sk)
{
// 5045: tp 是这个 socket 的 TCP 专属状态。
	struct tcp_sock *tp = tcp_sk(sk);
// 5048-5049: skb/tail/p 用来遍历和重新搬运乱序数据。
	struct sk_buff *skb, *tail;
	struct rb_node *p;

// 5051: 从乱序队列里最靠前的那一段开始看。
	p = rb_first(&tp->out_of_order_queue);
// 5052: 只要树里还有节点就继续。
	while (p) {
// 5053: 把当前树节点转回 skb。
		skb = rb_to_skb(p);
// 5054: 如果这段数据的起点仍然在当前缺口后面，说明缺口还没补上，先停。
		if (after(TCP_SKB_CB(skb)->seq, tp->rcv_nxt))
			break;

// 5065: 先把它从乱序树里摘掉。
		rb_erase(&skb->rbnode, &tp->out_of_order_queue);

// 5072: 看正式接收队列当前尾部是谁。
		tail = skb_peek_tail(&sk->sk_receive_queue);
// 5073: 如果能和正式接收队列尾部拼起来，就优先合并。
		eaten = tail && tcp_try_coalesce(sk, tail, skb, &fragstolen);
// 5074: 既然现在已经能按序衔接，就推进 rcv_nxt。
		tcp_rcv_nxt_update(tp, TCP_SKB_CB(skb)->end_seq);
// 5076: 如果没被合并吃掉，就需要正式入队。
		if (!eaten)
// 5077: 把这段原本乱序的数据搬进正式接收队列。
			tcp_add_receive_queue(sk, skb);
		else
			kfree_skb_partial(skb, fragstolen);
	}
}
```

这一段的抽象理解：
- `out_of_order_queue` 是“先到但还不能交付的货”
- 一旦前面的缺口补齐，它们就会被搬回正式接收队列

---

## 9. 这一轮学完后，你必须能复述的 5 句话

1. `tcp_v4_rcv()` 的关键工作之一是按四元组找到目标 socket。
2. 如果 socket 正被用户线程持有，包可能先挂 backlog。
3. 已建立连接的常见路径会走 `tcp_v4_do_rcv() -> tcp_rcv_established()`。
4. 真正把 `skb` 放进 `sk_receive_queue` 的直接动作是 `tcp_add_receive_queue()`。
5. 入队完成后，TCP 通过 `tcp_data_ready()` 去触发 socket 可读通知。
