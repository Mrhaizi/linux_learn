# 02. socket 变可读到 `recv()` 取数据的逐行注释

这一份只回答两个问题：

1. socket 为什么会变成“可读”？
2. `recv()` 到底是从哪里把数据拷到用户态的？

先记住结论：
- `epoll` 负责通知你“这个 socket 可读了”
- 真正的数据读取发生在 `recv() -> tcp_recvmsg()`
- 数据来源是 `sk->sk_receive_queue`

---

## 0. 先解释几个术语

### `socket_wq`

它可以理解成：
- socket 自己挂着的等待/唤醒系统

这里最关键的是：
- `sock->wq.wait`

你可以把它理解成：
- “谁在等这个 socket 有变化”的排队名单

### `poll_table`

它可以理解成：
- `poll/epoll` 在登记等待关系时传下去的一张表

目标对象在自己的 `poll()` 实现里会用它登记：
- “如果以后我状态变化，请按这张表里的回调通知等待者”

### `sk_receive_queue`

它是：
- socket 已经收到、但应用还没读走的数据队列

你可以把它理解成：
- 这个 TCP 连接的“收件箱”

### copy-to-user

它的意思是：
- 把内核里的数据拷到用户态提供的缓冲区

对这条主线来说：
- 真正的 copy-to-user 发生在 `tcp_recvmsg_locked()`
- 不是发生在 `epoll_wait()`

---

## 1. `sock_poll_wait()`：把等待关系挂到 socket 上

这个函数解决的问题：
- 上层 `poll/epoll` 想等 socket 状态变化时，怎么把“以后有变化叫我”的关系登记到 socket 自己的等待队列上。

源码入口：[sock.h:2383](/include/net/sock.h#L2383)。

```c
// 2383: 这是 socket 对通用 poll_wait() 的一层包装。
static inline void sock_poll_wait(struct file *filp, struct socket *sock,
// 2384: p 是上层 poll/epoll 传下来的“登记等待关系用的表”。
				  poll_table *p)
{
// 2386: 这段注释强调的是并发可见性；你现在只要记住等待者和唤醒者必须看到一致状态。
	/* Provides a barrier we need to be sure we are in sync
	 * with the socket flags modification.
	 *
	 * This memory barrier is paired in the wq_has_sleeper.
	 */
// 2391: 核心动作，把“我以后要等这个 socket”登记到 sock->wq.wait 上。
	poll_wait(filp, &sock->wq.wait, p);
}
```

这一段的抽象理解：
- `epoll_ctl(ADD)` 之后，epoll 不是去轮询这个 socket，而是先把回调挂到 socket 自己的提醒系统上。

---

## 2. `tcp_poll()`：TCP socket 的可读判断入口

这个函数解决的问题：
- 上层来问“这个 TCP socket 现在是不是可读/可写/出错了”，答案从这里算出来。

源码入口：[tcp.c:536](/net/ipv4/tcp.c#L536)。

### 2.1 先登记等待关系

```c
// 536: tcp_poll() 是 TCP socket 的 poll 实现。
__poll_t tcp_poll(struct file *file, struct socket *sock, poll_table *wait)
{
// 538: mask 是这次返回给上层的 ready 位图。
	__poll_t mask;
// 539: sk 是更底层的 socket 核心对象。
	struct sock *sk = sock->sk;
// 540: tp 是 TCP 专属状态对象。
	const struct tcp_sock *tp = tcp_sk(sk);
// 541-542: 读关闭状态和 TCP 状态。
	u8 shutdown;
	int state;

// 544: 第一件事不是算结果，而是先把等待关系登记到 sock->wq.wait 上。
	sock_poll_wait(file, sock, wait);

// 546: 读取当前 TCP 状态。
	state = inet_sk_state_load(sk);
// 547: 监听 socket 走另一条逻辑。
	if (state == TCP_LISTEN)
// 548: 监听态直接交给监听 socket 的 poll 逻辑。
		return inet_csk_listen_poll(sk);
```

### 2.2 计算当前是否可读

```c
// 555: 先把 ready 位图清空。
	mask = 0;

// 584: 读 socket 的 shutdown 状态。
	shutdown = READ_ONCE(sk->sk_shutdown);
// 585: 如果双向都关了，或者 socket 已经关闭，就应该报告挂断。
	if (shutdown == SHUTDOWN_MASK || state == TCP_CLOSE)
// 586: 设置 EPOLLHUP，表示“挂断”。
		mask |= EPOLLHUP;
// 587: 如果读方向已经关闭，也要让上层马上知道。
	if (shutdown & RCV_SHUTDOWN)
// 588: 报告“可读/正常可读/读半关闭”。
		mask |= EPOLLIN | EPOLLRDNORM | EPOLLRDHUP;

// 591: 只要不是主动握手未完成等特殊状态，就进入已建立连接常见路径。
	if (state != TCP_SYN_SENT &&
// 592: 这里还兼顾被动 Fast Open 之类的情况。
	    (state != TCP_SYN_RECV || rcu_access_pointer(tp->fastopen_rsk))) {
// 593: target 表示“至少要有多少可读字节，才算 ready”。
		int target = sock_rcvlowat(sk, 0, INT_MAX);
// 594: 读取是否存在紧急数据。
		u16 urg_data = READ_ONCE(tp->urg_data);

// 596: 如果有紧急数据卡在当前读取位置附近，要临时调整阈值。
		if (unlikely(urg_data) &&
		    READ_ONCE(tp->urg_seq) == READ_ONCE(tp->copied_seq) &&
		    !sock_flag(sk, SOCK_URGINLINE))
// 599: 把最低可读阈值往后推一个字节。
			target++;

// 601: 真正判断这个 TCP 流当前是否已经达到可读条件。
		if (tcp_stream_is_readable(sk, target))
// 602: 如果可读，就设置读就绪位。
			mask |= EPOLLIN | EPOLLRDNORM;

// 623: 如果存在有效紧急数据，还要额外报告优先级事件。
		if (urg_data & TCP_URG_VALID)
// 624: EPOLLPRI 表示“带外/优先级事件”。
			mask |= EPOLLPRI;
	}

// 633: 读屏障，保证并发读状态时不会看见乱序结果。
	smp_rmb();
// 634: poll 还要考虑异步错误。
	if (READ_ONCE(sk->sk_err) ||
// 635: 如果错误队列不为空，也算有错误事件。
	    !skb_queue_empty_lockless(&sk->sk_error_queue))
// 636: 设置错误位。
		mask |= EPOLLERR;

// 639: 返回整个 ready 位图。
	return mask;
}
```

这一段的抽象理解：
- `tcp_poll()` 并不取数据，它只回答：“这个 TCP socket 现在是不是可读/可写/出错了？”

---

## 3. `sock_def_readable()`：谁在 socket 变可读时发通知

这个函数解决的问题：
- 当 TCP 决定“这个 socket 现在可读了”之后，具体由谁去唤醒等待这个 socket 的人。

源码入口：[sock.c:3542](/net/core/sock.c#L3542)。  
默认安装点：[sock.c:3662](/net/core/sock.c#L3662)。

### 3.1 默认可读通知函数

```c
// 3542: 这是 socket 默认的“读就绪通知函数”。
void sock_def_readable(struct sock *sk)
{
// 3544: socket_wq 就是 socket 自己挂着的等待/唤醒系统。
	struct socket_wq *wq;

// 3546: 打一个 trace 点，便于调试和追踪。
	trace_sk_data_ready(sk);

// 3548: 用 RCU 方式进入只读临界区。
	rcu_read_lock();
// 3549: 安全地取出这个 socket 挂着的等待队列对象。
	wq = rcu_dereference(sk->sk_wq);
// 3550: 先看这个 socket 的等待队列上是不是真的有人在睡着等它。
	if (skwq_has_sleeper(wq))
// 3551: 核心动作，唤醒睡在 wq->wait 上的等待者，并告诉他们“这是读类事件”。
		wake_up_interruptible_sync_poll(&wq->wait, EPOLLIN | EPOLLPRI |
// 3552: 续行，补全这次带上的事件位。
						EPOLLRDNORM | EPOLLRDBAND);
// 3553: 额外兼容异步通知路径，比如 SIGIO。
	sk_wake_async_rcu(sk, SOCK_WAKE_WAITD, POLL_IN);
// 3554: 离开 RCU 只读临界区。
	rcu_read_unlock();
}
```

### 3.2 它为什么会被 TCP 调到

```c
// 3661: socket 默认的“状态变化通知函数”。
sk->sk_state_change   =   sock_def_wakeup;
// 3662: 关键点，默认情况下 sk->sk_data_ready 就指向 sock_def_readable。
sk->sk_data_ready     =   sock_def_readable;
// 3663: 写空间可用时的默认通知函数。
sk->sk_write_space    =   sock_def_write_space;
// 3664: 错误上报时的默认通知函数。
sk->sk_error_report   =   sock_def_error_report;
```

这一段的抽象理解：
- TCP 不直接操作 epoll
- TCP 只会说：“这个 socket 现在有数据可读了”
- 默认通知函数 `sock_def_readable()` 再去唤醒挂在 socket waitqueue 上的等待者

---

## 4. `recv()` / `__sys_recvfrom()`：用户态读数据的系统调用入口

这个函数解决的问题：
- 用户在用户态调用 `recv()` 时，内核第一步具体走到哪里。

源码入口：[socket.c:2316](/net/socket.c#L2316)（`recv`），[socket.c:2269](/net/socket.c#L2269)（`__sys_recvfrom`）。

```c
// 2269: __sys_recvfrom() 是内核里的通用接收入口。
int __sys_recvfrom(int fd, void __user *ubuf, size_t size, unsigned int flags,
// 2270: 这里还可以顺手返回对端地址。
		   struct sockaddr __user *addr, int __user *addr_len)
{
// 2272: 临时保存对端地址；对 TCP 普通 recv() 来说通常不是重点。
	struct sockaddr_storage address;
// 2273: msghdr 是内核里统一的“收发消息描述结构”。
	struct msghdr msg = {
// 2274: 如果用户要地址，就写到这里；否则为 NULL。
		.msg_name = addr ? (struct sockaddr *)&address : NULL,
	};
// 2277: sock 是最终找到的 socket 对象。
	struct socket *sock;
// 2278: err/err2 用来接收错误码。
	int err, err2;

// 2280: 把用户缓冲区 ubuf 包装成内核可遍历的 iov_iter。
	err = import_ubuf(ITER_DEST, ubuf, size, &msg.msg_iter);
// 2281: 如果用户缓冲区本身就有问题，直接返回。
	if (unlikely(err))
		return err;

// 2284: 先把整数 fd 包装成内核安全可用的 fd 句柄。
	CLASS(fd, f)(fd);

// 2286: 如果 fd 无效，返回 EBADF。
	if (fd_empty(f))
		return -EBADF;
// 2288: 从文件对象里拿出底层 socket。
	sock = sock_from_file(fd_file(f));
// 2289: 如果这个 fd 根本不是 socket，返回 ENOTSOCK。
	if (unlikely(!sock))
		return -ENOTSOCK;

// 2292: 如果这个 fd 本来就是非阻塞的，要把这层语义继续带下去。
	if (sock->file->f_flags & O_NONBLOCK)
// 2293: 转成这次接收的标志位。
		flags |= MSG_DONTWAIT;
// 2294: 真正的接收工作交给下一层 sock_recvmsg()。
	err = sock_recvmsg(sock, &msg, flags);

// 2296: 如果读成功了而且用户还想拿地址，再把地址写回用户态。
	if (err >= 0 && addr != NULL) {
		err2 = move_addr_to_user(&address,
					 msg.msg_namelen, addr, addr_len);
		if (err2 < 0)
			err = err2;
	}
// 2302: 返回最终结果。
	return err;
}

// 2316: 这是用户态 recv() 对应的系统调用入口。
SYSCALL_DEFINE4(recv, int, fd, void __user *, ubuf, size_t, size,
// 2317: flags 是本次 recv 的标志位。
		unsigned int, flags)
{
// 2319: recv() 本身只是更薄的一层包装，它直接复用 __sys_recvfrom()。
	return __sys_recvfrom(fd, ubuf, size, flags, NULL, NULL);
}
```

这一段的抽象理解：
- `recv()` 不是 TCP 专属入口，它先走 socket 层统一接收路径。

---

## 5. `sock_recvmsg()` / `inet_recvmsg()`：把接收请求分发到 TCP

这个函数解决的问题：
- 通用 socket 接收入口拿到请求后，怎么把它继续分发到 IPv4/TCP。

源码入口：[socket.c:1096](/net/socket.c#L1096)（`sock_recvmsg`），[af_inet.c:875](/net/ipv4/af_inet.c#L875)（`inet_recvmsg`），[af_inet.c:1054](/net/ipv4/af_inet.c#L1054)（`inet_stream_ops`）。

```c
// 1096: 这是 socket 层统一的“收消息”入口。
int sock_recvmsg(struct socket *sock, struct msghdr *msg, int flags)
{
// 1098: 先走安全钩子，检查这次接收是否被安全策略允许。
	int err = security_socket_recvmsg(sock, msg, msg_data_left(msg), flags);

// 1100: 如果安全层没拦，就继续走真正的接收逻辑。
	return err ?: sock_recvmsg_nosec(sock, msg, flags);
}
```

```c
// 875: inet_recvmsg() 是 IPv4/IPv6 套接字族的统一接收入口。
int inet_recvmsg(struct socket *sock, struct msghdr *msg, size_t size,
		 int flags)
{
// 878: 拿到底层 struct sock。
	struct sock *sk = sock->sk;
// 879: addr_len 用来接收地址长度。
	int addr_len = 0;
// 880: err 保存返回值。
	int err;

// 882: 如果这次不是去读错误队列，就继续常见数据路径。
	if (likely(!(flags & MSG_ERRQUEUE)))
// 883: 记录流和 CPU 的相关信息。对主线可以先当作附加优化。
		sock_rps_record_flow(sk);

// 885: 关键点，不是写死直接调 TCP，而是看 sk->sk_prot->recvmsg 当前指向谁。
	err = INDIRECT_CALL_2(sk->sk_prot->recvmsg, tcp_recvmsg, udp_recvmsg,
// 886: 对 TCP socket，这里最终会落到 tcp_recvmsg()。
			      sk, msg, size, flags, &addr_len);
// 887: 如果成功拿到数据，还要把地址长度补回去。
	if (err >= 0)
		msg->msg_namelen = addr_len;
	return err;
}
```

```c
// 1054: 这是 IPv4 stream socket 的操作函数表。
const struct proto_ops inet_stream_ops = {
// 1063: 上层问 ready 状态时，会走到 tcp_poll()。
	.poll		   = tcp_poll,
// 1071: 上层收数据时，会先走到 inet_recvmsg()。
	.recvmsg	   = inet_recvmsg,
};
```

这一段的抽象理解：
- `recv()` 先走统一 socket 层
- 再进入 IPv4 套接字族
- 最后才分发到 TCP 自己的接收实现

---

## 6. `tcp_recvmsg()`：进入 TCP 接收队列

这个函数解决的问题：
- 当接收请求已经确定是 TCP 后，正式进入 TCP 协议层读取逻辑的入口在哪里。

源码入口：[tcp.c:2913](/net/ipv4/tcp.c#L2913)。

```c
// 2913: tcp_recvmsg() 是 TCP 协议层的接收入口。
int tcp_recvmsg(struct sock *sk, struct msghdr *msg, size_t len, int flags,
		int *addr_len)
{
// 2916: 控制消息标志和返回值。
	int cmsg_flags = 0, ret;
// 2917: tss 用来保存时间戳相关信息。
	struct scm_timestamping_internal tss;

// 2919: 如果用户读的不是普通数据，而是错误队列，就走另一条支线。
	if (unlikely(flags & MSG_ERRQUEUE))
// 2920: 错误队列直接交给专门逻辑处理。
		return inet_recv_error(sk, msg, len, addr_len);

// 2922: 如果这个 socket 支持 busy poll，并且当前接收队列是空的，
// 可以先试一次主动忙轮询。
	if (sk_can_busy_loop(sk) &&
	    skb_queue_empty_lockless(&sk->sk_receive_queue) &&
	    sk->sk_state == TCP_ESTABLISHED)
// 2925: 主动试着从下层很快捞一把数据。
		sk_busy_loop(sk, flags & MSG_DONTWAIT);

// 2927: 给 socket 加锁，准备安全地读 TCP 接收队列。
	lock_sock(sk);
// 2928: 真正的主体逻辑在 tcp_recvmsg_locked()。
	ret = tcp_recvmsg_locked(sk, msg, len, flags, &tss, &cmsg_flags);
// 2929: 读取结束后释放锁。
	release_sock(sk);

// 2931: 如果这次读取还伴随控制消息或 inq 信息，继续补回给用户。
	if ((cmsg_flags || msg->msg_get_inq) && ret >= 0) {
// 2932: 有时间戳就把时间戳作为控制消息放进去。
		if (cmsg_flags & TCP_CMSG_TS)
			tcp_recv_timestamp(msg, sk, &tss);
// 2934: 如果用户想知道队列里还剩多少字节，也在这里补回。
		if (msg->msg_get_inq) {
			msg->msg_inq = tcp_inq_hint(sk);
			if (cmsg_flags & TCP_CMSG_INQ)
				put_cmsg(msg, SOL_TCP, TCP_CM_INQ,
					 sizeof(msg->msg_inq), &msg->msg_inq);
		}
	}
// 2941: 返回本次读取结果。
	return ret;
}
```

这一段的抽象理解：
- `tcp_recvmsg()` 是“进 TCP 接收路径的门”
- 真正的 copy-to-user 还在下一层

---

## 7. `tcp_recvmsg_locked()`：真正的 copy-to-user 在这里

这个函数解决的问题：
- 怎样从 `sk_receive_queue` 里找出当前应该读的那一段 TCP 字节，并把它拷到用户态。

源码入口：[tcp.c:2633](/net/ipv4/tcp.c#L2633)。  
注意：这里说的是**函数定义**，不是前面的前向声明。

### 7.1 决定从哪个 TCP 序号开始读

```c
// 2679: copied_seq 可以理解成“应用已经读到 TCP 字节流的哪里了”。
seq = &tp->copied_seq;
// 2680: 如果这次是 MSG_PEEK，就只能看，不能真正推进读指针。
if (flags & MSG_PEEK) {
// 2681: 先算 peek 的偏移。
	peek_offset = max(sk_peek_offset(sk, flags), 0);
// 2682: 得到本次 peek 的临时起始序号。
	peek_seq = tp->copied_seq + peek_offset;
// 2683: 把后续读取使用的序号指针切到临时变量上。
	seq = &peek_seq;
}
// 2686: 算出“这次至少想读到多少字节才算满足条件”。
target = sock_rcvlowat(sk, flags & MSG_WAITALL, len);
```

### 7.2 在 `sk_receive_queue` 里找到当前该读的 `skb`

```c
// 2703: 先记住接收队列尾部，后面等待数据时会用到它。
last = skb_peek_tail(&sk->sk_receive_queue);
// 2704: 开始遍历 sk_receive_queue。
skb_queue_walk(&sk->sk_receive_queue, skb) {
// 2705: 顺手更新当前走到的最后一个 skb。
	last = skb;
// 2715: 根据当前读指针和这个 skb 的起始 TCP 序号，
// 算出应该从它的哪个偏移开始读。
	offset = *seq - TCP_SKB_CB(skb)->seq;
// 2720: 如果当前要读的数据落在这个 skb 里，就找到目标了。
	if (offset < skb->len)
// 2721: 跳到真正复制数据的分支。
		goto found_ok_skb;
// 2722: 如果遇到 FIN，也要单独处理。
	if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
// 2723: 进入 FIN 分支。
		goto found_fin_ok;
}
```

### 7.3 队列里还不够，就睡觉等数据

```c
// 2731: 如果已经读够目标字节，而且 backlog 里也没有临时数据，那这次可以结束。
if (copied >= target && !READ_ONCE(sk->sk_backlog.tail))
	break;

// 2776: 在准备睡眠前先做接收缓冲清理和 ACK/窗口更新。
tcp_cleanup_rbuf(sk, copied);
// 2777: 如果当前不够数据，就在这里睡着等。
err = sk_wait_data(sk, &timeo, last);
// 2778: 如果等待过程中出错，比如超时或被信号打断，就退出。
if (err < 0) {
// 2779: 如果已经读到一部分数据，就优先返回已读字节数；否则返回错误码。
	err = copied ? : err;
	goto out;
}
// 2791: 被唤醒后，重新回到循环开头再找一次数据。
continue;
```

### 7.4 真正的 copy-to-user

```c
// 2793: 已经找到当前应该读的 skb。
found_ok_skb:
// 2795: 先算从当前偏移开始，这个 skb 还剩多少字节可读。
used = skb->len - offset;
// 2796: 如果用户这次只想读更少的字节，就把本次可用长度截短。
if (len < used)
	used = len;

// 2817: 只要不是“只统计长度不拷贝”的特殊模式，就要真的复制数据。
if (!(flags & MSG_TRUNC)) {
// 2822: 如果这个 skb 的数据是普通可读布局，就走最常见的复制路径。
	if (skb_frags_readable(skb)) {
// 2823: 关键点。真正的 copy-to-user 就发生在这行。
		err = skb_copy_datagram_msg(skb, offset, msg, used);
// 2824: 如果用户缓冲区有问题，比如地址非法，就会出错。
		if (err) {
// 2827: 如果之前一字节都还没成功复制，错误码直接返回给用户。
			if (!copied)
// 2828: EFAULT 的意思是“用户地址非法或不可访问”。
				copied = -EFAULT;
			break;
		}
	}
}
```

### 7.5 推进读指针，并在必要时吃掉 `skb`

```c
// 2856: 推进当前读取位置，表示这些 TCP 字节已经被这次读取消费掉了。
WRITE_ONCE(*seq, *seq + used);
// 2857: 累计本次成功拷给用户多少字节。
copied += used;
// 2858: 本次调用还剩多少目标字节没满足。
len -= used;

// 2876: 如果当前 skb 还没读完，就继续在它里面读。
if (used + offset < skb->len)
	continue;
// 2879: 如果当前 skb 还带 FIN，交给 FIN 分支处理。
if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
	goto found_fin_ok;
// 2881: 只有不是 peek，才真的把已经读完的 skb 吃掉。
if (!(flags & MSG_PEEK))
// 2882: 把这个已经读完的 skb 从 sk_receive_queue 里正式移除。
	tcp_eat_recv_skb(sk, skb);
```

这一段的抽象理解：
- `tcp_recvmsg_locked()` 做的就是：
  先在 `sk_receive_queue` 里找到当前应该读的那一段，
  再把它 copy-to-user，
  最后推进读指针并回收已经读完的 `skb`

---

## 8. 这一轮学完后，你必须能复述的 4 句话

1. `tcp_poll()` 只判断 ready 状态，不取数据。
2. `sock_def_readable()` 是 socket 默认的“读就绪通知函数”。
3. `recv()` 先走统一 socket 层，再分发到 TCP 的 `tcp_recvmsg()`。
4. 真正的 copy-to-user 发生在 `tcp_recvmsg_locked()` 里的 `skb_copy_datagram_msg()`。
