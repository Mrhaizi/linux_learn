# 02. socket 为什么会变可读，`recv()` 又是怎么拿到数据的

这一份只想帮你抓住两件事：

1. 为什么 `epoll_wait()` 会告诉你“这个 socket 可读了”？
2. 你真正调用 `recv()` 时，数据到底是从哪里拿出来的？

先把答案压成最短版本：
- `epoll` 负责报信，不负责搬数据。
- 数据真正待的地方，是 `sk->sk_receive_queue`。
- 真正把数据拷到用户态的地方，是 `tcp_recvmsg_locked()`。

---

## 0. 先把几个名字讲成人话

### `socket_wq`

这是 socket 自己带的一套“提醒系统”。

你可以先把它想成：
- 这个 socket 门口的一块通知牌
- 谁想等它有动静，就把名字挂在这里

最关键的是：
- `sock->wq.wait`

它就是：
- “谁在等这个 socket 有变化”的名单

### `poll_table`

这个名字看着抽象，其实你先把它想成：
- `poll/epoll` 递下来的一张“登记表”

目标对象会在自己的 `poll()` 里用这张表说：
- “如果我以后状态变了，就按这张表里留下的联系方式去通知等待者”

### `sk_receive_queue`

这是 TCP socket 已经收到、但应用还没拿走的数据队列。

你可以把它想成：
- 这个连接自己的收件箱

### copy-to-user

这个词的意思很朴素：
- 把内核里的数据，拷到用户程序给的缓冲区里

这条主线里你只要记住：
- `epoll_wait()` 不做这件事
- `tcp_recvmsg_locked()` 才做这件事

---

## 1. `sock_poll_wait()`：先把“以后有动静叫我”这件事登记好

你可以把这里理解成：

> `poll/epoll` 想盯住一个 socket，第一步不是去读数据，而是先把自己登记到 socket 的提醒系统上。

源码入口：[sock.h:2383](/include/net/sock.h#L2383)。

```c
// 2383: 这是 socket 给 poll/epoll 用的一层小包装。
static inline void sock_poll_wait(struct file *filp, struct socket *sock,
// 2384: p 就是上层传下来的“登记表”。
				  poll_table *p)
{
// 2386: 这段内核注释主要在讲并发细节。
// 你现在先不用抠这部分，只要记住：
// 等待的人和发通知的人，看到的状态不能打架。
	/* Provides a barrier we need to be sure we are in sync
	 * with the socket flags modification.
	 *
	 * This memory barrier is paired in the wq_has_sleeper.
	 */
// 2391: 真正重要的就是这行。
// 它的意思很直白：把 poll/epoll 留到 sock->wq.wait 上。
// 以后这个 socket 有动静时，就能顺着这里把等待者叫醒。
	poll_wait(filp, &sock->wq.wait, p);
}
```

你脑子里应该有的画面：
- `epoll` 不是隔几毫秒主动去问 socket 一次。
- 它更像先留了个联系方式：“你一旦可读了，记得喊我。”

---

## 2. `tcp_poll()`：TCP 回答“这个 socket 现在值不值得报可读”

你可以把这里理解成：

> 上层来问 TCP：“这个 socket 现在能读了吗？”  
> TCP 在这里给出答案。

源码入口：[tcp.c:536](/net/ipv4/tcp.c#L536)。

```c
// 536: TCP socket 的 poll 实现从这里开始。
__poll_t tcp_poll(struct file *file, struct socket *sock, poll_table *wait)
{
// 538: mask 里会装最后的判断结果，比如可读、可写、挂断、出错。
	__poll_t mask;
// 539: sk 是更底层的 socket 核心对象。
	struct sock *sk = sock->sk;
// 540: tp 是 TCP 自己那部分状态。
	const struct tcp_sock *tp = tcp_sk(sk);
	u8 shutdown;
	int state;

// 544: 第一件事不是“判断可读”，而是先登记等待关系。
// 也就是先说好：以后这个 socket 有变化时，记得通知 poll/epoll。
	sock_poll_wait(file, sock, wait);

// 546: 看看这个 TCP 连接现在处于什么状态。
	state = inet_sk_state_load(sk);
// 547: 如果它其实是监听 socket，就走监听 socket 自己那套逻辑。
	if (state == TCP_LISTEN)
		return inet_csk_listen_poll(sk);

// 555: 先把结果清空，后面一点点往 mask 里加标记。
	mask = 0;

// 584: 读一下这个 socket 有没有被关闭一部分。
	shutdown = READ_ONCE(sk->sk_shutdown);
// 585: 如果它已经彻底关了，或者状态就是 CLOSE，那就要告诉上层“挂了”。
	if (shutdown == SHUTDOWN_MASK || state == TCP_CLOSE)
		mask |= EPOLLHUP;
// 587: 如果读方向已经关了，也要立刻告诉上层。
	if (shutdown & RCV_SHUTDOWN)
		mask |= EPOLLIN | EPOLLRDNORM | EPOLLRDHUP;

// 591: 正常已连接的 TCP socket，下面才开始认真判断“现在可不可读”。
	if (state != TCP_SYN_SENT &&
	    (state != TCP_SYN_RECV || rcu_access_pointer(tp->fastopen_rsk))) {
// 593: target 可以先理解成“至少攒到多少字节，才算真有得读”。
		int target = sock_rcvlowat(sk, 0, INT_MAX);
		u16 urg_data = READ_ONCE(tp->urg_data);

// 596: 如果这里夹着紧急数据，阈值会临时调整一下。
		if (unlikely(urg_data) &&
		    READ_ONCE(tp->urg_seq) == READ_ONCE(tp->copied_seq) &&
		    !sock_flag(sk, SOCK_URGINLINE))
			target++;

// 601: 这一行就是“现在到底值不值得报可读”的正式判断。
		if (tcp_stream_is_readable(sk, target))
// 602: 如果答案是“值得”，就把可读标记加进 mask。
			mask |= EPOLLIN | EPOLLRDNORM;

// 623: 有合法紧急数据的话，还要额外补一个优先事件。
		if (urg_data & TCP_URG_VALID)
			mask |= EPOLLPRI;
	}

// 634: 除了可读，可轮询接口还要顺手告诉上层有没有错误。
	if (READ_ONCE(sk->sk_err) ||
	    !skb_queue_empty_lockless(&sk->sk_error_queue))
		mask |= EPOLLERR;

// 639: 最后把这次判断结果整包返回。
	return mask;
}
```

你脑子里应该有的画面：
- `tcp_poll()` 不搬数据。
- 它只是在做“值不值得亮灯”的判断。
- 亮灯以后，`epoll` 才会把这个 fd 报给用户。

---

## 3. `sock_def_readable()`：socket 真的可读了，谁去发通知

你可以把这里理解成：

> TCP 这边一旦确认“这个 socket 现在可读了”，总得有人把消息发出去。  
> 默认负责发这个通知的，就是 `sock_def_readable()`。

源码入口：[sock.c:3542](/net/core/sock.c#L3542)。  
默认安装点：[sock.c:3662](/net/core/sock.c#L3662)。

```c
// 3542: 这是 socket 默认的“读就绪通知函数”。
void sock_def_readable(struct sock *sk)
{
// 3544: wq 就是这个 socket 自己那套提醒系统。
	struct socket_wq *wq;

// 3548: 进入只读临界区，安全地去拿等待队列对象。
	rcu_read_lock();
// 3549: 把这个 socket 挂着的等待队列取出来。
	wq = rcu_dereference(sk->sk_wq);
// 3550: 如果门口真的有人在等，就准备发通知。
	if (skwq_has_sleeper(wq))
// 3551: 这一行就是“发通知”的关键。
// 它会把睡在 wq->wait 上的人叫醒，并告诉他们：这是读相关事件。
		wake_up_interruptible_sync_poll(&wq->wait, EPOLLIN | EPOLLPRI |
// 3552: 上一行没写完，这一行只是把这次要带上的事件位继续写全。
						EPOLLRDNORM | EPOLLRDBAND);
// 3553: 另外还顺手兼容异步通知那条路，比如 SIGIO。
	sk_wake_async_rcu(sk, SOCK_WAKE_WAITD, POLL_IN);
// 3554: 退出只读临界区。
	rcu_read_unlock();
}

// 3661: 新 socket 初始化时，会安装默认的状态变化通知函数。
	sk->sk_state_change	=	sock_def_wakeup;
// 3662: 这一行很重要。
// 默认情况下，“这个 socket 有新数据可读了”这件事，就是交给 sock_def_readable 处理。
	sk->sk_data_ready	=	sock_def_readable;
// 3663: 写空间相关通知是另一套函数。
	sk->sk_write_space	=	sock_def_write_space;
```

你脑子里应该有的画面：
- `sock_def_readable()` 就像 socket 自己的播报员。
- 数据一进来、TCP 觉得现在能读了，它就沿着 `sock->wq.wait` 把消息发出去。
- 因为 epoll 之前已经把自己挂在这条线上了，所以它也会被顺手叫醒。

---

## 4. `recv()` / `__sys_recvfrom()`：用户说“我现在真要读数据了”

你可以把这里理解成：

> `epoll_wait()` 只是告诉你“这个 fd 值得去读”。  
> 真到你程序调用 `recv()` 时，系统调用才正式开始干“取数据”这件事。

源码入口：[socket.c:2316](/net/socket.c#L2316)（`recv`），[socket.c:2269](/net/socket.c#L2269)（`__sys_recvfrom`）。

```c
// 2269: 绝大多数接收系统调用最后都会走到这个公共入口。
int __sys_recvfrom(int fd, void __user *ubuf, size_t size, unsigned int flags,
		   struct sockaddr __user *addr, int __user *addr_len)
{
// 2271: address 用来暂存对端地址；对 TCP 来说通常不是重点。
	struct sockaddr_storage address;
// 2272: msg 是后面一路往下传的“接收请求”对象。
	struct msghdr msg = {
// 2274: 如果用户根本不关心对端地址，这里就别白做拷贝。
		.msg_name = addr ? (struct sockaddr *)&address : NULL,
	};
	struct socket *sock;
	int err, err2;

// 2280: 先把用户给的缓冲区包装进 msg 里，后面协议栈会往这里写数据。
	err = import_ubuf(ITER_DEST, ubuf, size, &msg.msg_iter);
	if (unlikely(err))
		return err;

// 2284: 再把数字 fd 变成内核里能安全使用的形式。
	CLASS(fd, f)(fd);
// 2286: fd 不对，直接报错。
	if (fd_empty(f))
		return -EBADF;
// 2288: 从 file 找到真正的 socket 对象。
	sock = sock_from_file(fd_file(f));
// 2289: 如果这根本不是 socket，也直接报错。
	if (unlikely(!sock))
		return -ENOTSOCK;

// 2292: 如果文件本身带着非阻塞标记，就把 MSG_DONTWAIT 一起带上。
	if (sock->file->f_flags & O_NONBLOCK)
		flags |= MSG_DONTWAIT;
// 2294: 真正把“接收请求”交给 socket 子系统，是这一步。
	err = sock_recvmsg(sock, &msg, flags);
```

```c
// 2316: recv() 本身非常薄。
SYSCALL_DEFINE4(recv, int, fd, void __user *, ubuf, size_t, size,
		unsigned int, flags)
{
// 2319: 它其实只是调 __sys_recvfrom()，并且把地址参数都置空。
	return __sys_recvfrom(fd, ubuf, size, flags, NULL, NULL);
}
```

你脑子里应该有的画面：
- `recv()` 不是直接对着 TCP 队列下手。
- 它先把“我要读多少、把数据放哪儿”这件事包装好。
- 然后把请求交给 socket 层往下分发。

---

## 5. `sock_recvmsg()` / `inet_recvmsg()`：把请求一路分发到 TCP

你可以把这里理解成：

> 到了这里，内核已经知道“用户要从一个 socket 读数据”。  
> 接下来要继续回答：这是哪类 socket？最后该交给 TCP 还是 UDP？

源码入口：[socket.c:1096](/net/socket.c#L1096)（`sock_recvmsg`），[af_inet.c:875](/net/ipv4/af_inet.c#L875)（`inet_recvmsg`），[af_inet.c:1054](/net/ipv4/af_inet.c#L1054)（`inet_stream_ops`）。

```c
// 1096: 这是 socket 层通用的接收入口。
int sock_recvmsg(struct socket *sock, struct msghdr *msg, int flags)
{
// 1098: 先过一遍安全检查，比如 LSM。
	int err = security_socket_recvmsg(sock, msg, msg_data_left(msg), flags);

// 1100: 安全检查没问题，再继续走真正的接收逻辑。
	return err ?: sock_recvmsg_nosec(sock, msg, flags);
}
```

```c
// 875: 对 IPv4/IPv6 这类 inet socket 来说，继续往下走这里。
int inet_recvmsg(struct socket *sock, struct msghdr *msg, size_t size,
		 int flags)
{
// 877: sk 是这个 socket 对应的内核核心对象。
	struct sock *sk = sock->sk;
	int addr_len = 0;
	int err;

// 881: 普通情况先记录一下流量方向相关信息。
	if (likely(!(flags & MSG_ERRQUEUE)))
		sock_rps_record_flow(sk);

// 884: 真正关键的是这一步。
// 它不是写死“直接去调 TCP”，而是看这个 socket 当前绑定的协议实现是谁。
	err = INDIRECT_CALL_2(sk->sk_prot->recvmsg, tcp_recvmsg, udp_recvmsg,
			      sk, msg, size, flags, &addr_len);
```

```c
// 1054: 这是普通 TCP/流式 socket 的操作表。
const struct proto_ops inet_stream_ops = {
// 1071: 你可以把这行理解成：
// “用户在流式 inet socket 上做 recvmsg，先落到 inet_recvmsg。”
	.recvmsg	   = inet_recvmsg,
};
```

你脑子里应该有的画面：
- `recv()` 不是一下就跳到 TCP。
- 它会先走 socket 通用层，再走 inet 这一层。
- 到了 `inet_recvmsg()`，才根据这个 socket 绑定的协议，把请求真正发给 TCP。

---

## 6. `tcp_recvmsg()`：正式进入 TCP 接收逻辑

你可以把这里理解成：

> 到了这里，内核已经确定：  
> “好，这次用户要读的是一个 TCP 连接。”

源码入口：[tcp.c:2913](/net/ipv4/tcp.c#L2913)。

```c
// 2913: TCP 的 recvmsg 从这里开始。
int tcp_recvmsg(struct sock *sk, struct msghdr *msg, size_t len, int flags,
		int *addr_len)
{
	int cmsg_flags = 0, ret;
	struct scm_timestamping_internal tss;

// 2918: 如果用户读的是错误队列，那走另一条支线，不走今天这条主线。
	if (unlikely(flags & MSG_ERRQUEUE))
		return inet_recv_error(sk, msg, len, addr_len);

// 2921: 如果条件合适，会先忙轮询一下，看看能不能更快等到数据。
	if (sk_can_busy_loop(sk) &&
	    skb_queue_empty_lockless(&sk->sk_receive_queue) &&
	    sk->sk_state == TCP_ESTABLISHED)
		sk_busy_loop(sk, flags & MSG_DONTWAIT);

// 2926: 先把这个 socket 锁住，避免接收路径和别的并发操作打架。
	lock_sock(sk);
// 2927: 真正的“从接收队列里找数据并拷给用户”的重活在 locked 版本里。
	ret = tcp_recvmsg_locked(sk, msg, len, flags, &tss, &cmsg_flags);
// 2928: 干完活再把锁放开。
	release_sock(sk);

// 2930: 后面这段主要是一些附加控制信息，不是今天主线的重点。
	if ((cmsg_flags || msg->msg_get_inq) && ret >= 0) {
```

你脑子里应该有的画面：
- `tcp_recvmsg()` 像个门面。
- 它先把场子管住，再把真正的读取工作交给 `tcp_recvmsg_locked()`。

---

## 7. `tcp_recvmsg_locked()`：真正把数据从 `sk_receive_queue` 拿给用户

你可以把这里理解成：

> 这就是今天右半边主线里最重要的函数。  
> 它会在 `sk_receive_queue` 里找当前该读的那一段数据，然后把字节拷到用户缓冲区。

源码入口：[tcp.c:2633](/net/ipv4/tcp.c#L2633)。

### 7.1 先决定“这次应该从哪儿开始读”

```c
// 2633: 真正干活的 TCP 接收函数。
static int tcp_recvmsg_locked(struct sock *sk, struct msghdr *msg, size_t len,
			      int flags, struct scm_timestamping_internal *tss,
			      int *cmsg_flags)
{
// 2636: tp 是 TCP 这边的专属状态。
	struct tcp_sock *tp = tcp_sk(sk);
	int copied = 0;
	u32 peek_seq;
	u32 *seq;
	int err;
	int target;
	long timeo;
	struct sk_buff *skb, *last;
	u32 peek_offset = 0;

// 2647: 如果这是个监听 socket，那本来就不能这样读数据。
	err = -ENOTCONN;
	if (sk->sk_state == TCP_LISTEN)
		goto out;

// 2655: timeo 表示这次最多愿意等多久。
	timeo = sock_rcvtimeo(sk, flags & MSG_DONTWAIT);

// 2672: 正常读取时，seq 指向 copied_seq。
// 你可以把 copied_seq 想成：“这个连接已经被用户读到哪里了”。
	seq = &tp->copied_seq;
// 2673: 如果这次是 MSG_PEEK，就只是偷看，不推进正式读指针。
	if (flags & MSG_PEEK) {
		peek_offset = max(sk_peek_offset(sk, flags), 0);
		peek_seq = tp->copied_seq + peek_offset;
		seq = &peek_seq;
	}

// 2679: target 表示这次至少想读到多少字节。
	target = sock_rcvlowat(sk, flags & MSG_WAITALL, len);
```

### 7.2 然后去 `sk_receive_queue` 里找当前该读的那块 `skb`

```c
// 2681: 下面开始一轮轮在接收队列里找数据。
	do {
		u32 offset;

// 2698: 先记住当前接收队列尾巴是谁，后面等数据时会用到。
		last = skb_peek_tail(&sk->sk_receive_queue);
// 2699: 这是今天最关键的遍历之一。
// 它会顺着 sk_receive_queue 一个 skb 一个 skb 往下找。
		skb_queue_walk(&sk->sk_receive_queue, skb) {
			last = skb;
// 2706: 用当前 seq 和这个 skb 的起始序号，算出应该从 skb 的哪个偏移开始读。
			offset = *seq - TCP_SKB_CB(skb)->seq;
// 2712: 如果 offset 还落在这个 skb 里面，说明“找到了，这块就是当前该读的 skb”。
			if (offset < skb->len)
				goto found_ok_skb;
// 2714: 如果这个 skb 只剩一个 FIN，也走专门分支。
			if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
				goto found_fin_ok;
		}
```

### 7.3 队列里还不够读时，要么等，要么直接返回

```c
// 2727: 如果已经读够目标字节，而且 backlog 也空了，那可以先停。
		if (copied >= target && !READ_ONCE(sk->sk_backlog.tail))
			break;

// 2730: 如果已经读到一点数据了，就开始看有没有必要继续等。
		if (copied) {
			if (!timeo ||
			    sk->sk_err ||
			    sk->sk_state == TCP_CLOSE ||
			    (sk->sk_shutdown & RCV_SHUTDOWN) ||
			    signal_pending(current))
				break;
		} else {
// 2747: 如果压根一字节都没拿到，又是非阻塞读，那就直接告诉用户现在没有。
			if (!timeo) {
				copied = -EAGAIN;
				break;
			}
// 2752: 如果等的过程中被信号打断了，也得停。
			if (signal_pending(current)) {
				copied = sock_intr_errno(timeo);
				break;
			}
		}

// 2760: 如果已经差不多读够了，就先处理 backlog，不急着睡。
		if (copied >= target) {
			__sk_flush_backlog(sk);
		} else {
// 2763: 否则先做接收窗口清理，再真的去等新数据。
			tcp_cleanup_rbuf(sk, copied);
			err = sk_wait_data(sk, &timeo, last);
			if (err < 0) {
				err = copied ? : err;
				goto out;
			}
		}
```

### 7.4 真正的 copy-to-user 就是这里

```c
found_ok_skb:
// 2787: 到这里说明：当前该读的 skb 已经找到了。
// 先算这次最多能从它身上拿多少字节。
		used = skb->len - offset;
		if (len < used)
			used = len;

// 2823: 这一行就是今天你最该记住的地方。
// 真正把内核里的数据拷进用户缓冲区，就是这里。
				err = skb_copy_datagram_msg(skb, offset, msg,
							    used);
				if (err) {
// 2826: 如果拷贝失败，通常意味着用户给的缓冲区有问题之类的错误。
					if (!copied)
						copied = -EFAULT;
					break;
				}
```

### 7.5 拷完以后，把“我已经读到哪里了”往前推

```c
// 2853: 这一步是把读指针往前推进 used 个字节。
		WRITE_ONCE(*seq, *seq + used);
// 2854: copied 记录这次总共已经拷了多少字节给用户。
		copied += used;
// 2855: len 记录还剩多少字节没满足用户。
		len -= used;

// 2869: 如果这次只读了这个 skb 的一部分，那它还留在队列里，下一轮接着读。
		if (used + offset < skb->len)
			continue;

// 2872: 如果这个 skb 里带着 FIN，就去处理连接结束那条线。
		if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
			goto found_fin_ok;
// 2874: 普通情况下，如果不是 PEEK，就把这个已经吃完的 skb 从接收队列摘掉。
		if (!(flags & MSG_PEEK))
			tcp_eat_recv_skb(sk, skb);
		continue;
```

你脑子里应该有的画面：
- `sk_receive_queue` 里放着一串 `skb`。
- `tcp_recvmsg_locked()` 会根据当前读到哪里了，找到应该从哪个 `skb`、哪个偏移开始读。
- 真正的 copy-to-user 就是 `skb_copy_datagram_msg()`。
- 读完一段以后，再推进读指针；某个 `skb` 如果被吃完了，就从接收队列里摘掉。

---

## 8. 这一轮你至少要能自己讲出来的 4 句话

1. `epoll` 之所以能知道 socket 可读，是因为它早就通过 `sock_poll_wait()` 把自己挂到了 socket 的等待队列上。
2. socket 真正发“可读通知”的默认函数是 `sock_def_readable()`。
3. `recv()` 只是系统调用入口，真正的 TCP 接收主体是 `tcp_recvmsg_locked()`。
4. 真正把数据从内核拷到用户缓冲区的地方，是 `skb_copy_datagram_msg()`，而不是 `epoll_wait()`。
