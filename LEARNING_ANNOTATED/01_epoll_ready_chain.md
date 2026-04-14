# 01. `epoll` 为什么会醒：白话逐行注释

这一份只想帮你看明白一件事：

> 一个 socket 明明只是“有数据了”，为什么 `epoll_wait()` 就会醒？

先把答案压成三句话：
- `epoll` 不保存 TCP 数据。
- `epoll` 保存的是“哪些 fd 现在值得你去看一眼”。
- 真正把数据拿给用户的，不是 `epoll_wait()`，而是后面的 `recv()`。

---

## 0. 先把几个名字讲成人话

### `eventpoll`

这是 epoll 在内核里的总控对象。

你先把它想成：
- 一个“叫号屏后台”
- 它记得“我盯着哪些 fd”
- 也记得“哪些 fd 现在已经亮灯了”

### `epitem`

它就是 epoll 里“某一个被监听 fd”的内部记录。

你可以把它想成：
- 后台里给某个 fd 建的一张小卡片

### `rdllist`

这是 epoll 的主就绪队列。

你可以把它想成：
- 叫号屏后台里“已经亮灯的名单”

### `ovflist`

这个名字别怕，它就是个临时停放区。

你可以把它想成：
- epoll 正在往用户态发结果
- 这时候又来了新的 ready fd
- 先别挤进主名单，先放旁边，等这一轮发完再并回去

### wait queue

等待队列。

你可以把它想成：
- “谁在等某件事”的登记簿

这条主线里你只要盯住两个：
- socket 自己的等待队列：`sock->wq.wait`
- epoll 自己睡觉的等待队列：`ep->wq`

---

## 1. `do_epoll_wait()`：用户一调用 `epoll_wait`，先到这里

你可以把这里理解成：

> 用户拿着一个 epoll fd 来敲门，内核先确认“你敲的是不是合法的那扇门”，然后把真正干活的部分交给下一层。

源码入口：[eventpoll.c:2451](/fs/eventpoll.c#L2451)。

```c
// 2451: 这是 epoll_wait 在内核里的入口包装。
static int do_epoll_wait(int epfd, struct epoll_event __user *events,
// 2452: events 是用户给的一块输出缓冲区，等会 ready 事件会写到这里。
			 int maxevents, struct timespec64 *to)
{
// 2454: ep 最后会指向 epoll 自己的内核对象。
	struct eventpoll *ep;
// 2455: ret 用来装检查结果。
	int ret;

// 2457: 先把用户给的数字 fd 包起来，方便后面安全使用。
	CLASS(fd, f)(epfd);
// 2459: 如果连这个 fd 都不合法，就没必要往下走了。
	if (fd_empty(f))
// 2460: -EBADF 就是“你给的 fd 不对”。
		return -EBADF;

// 2462: 再检查一下用户给的 events/maxevents 这些参数是不是合理。
	ret = ep_check_params(fd_file(f), events, maxevents);
// 2463: 参数不对就直接把错误返回给用户。
	if (unlikely(ret))
		return ret;

// 2466: 到这里为止，可以放心把 private_data 当成 eventpoll 来用。
	/*
	 * At this point it is safe to assume that the "private_data" contains
	 * our own data structure.
	 */
// 2470: 真正把 epoll 这个“后台总控对象”拿出来。
	ep = fd_file(f)->private_data;

// 2472: 真正负责“看看有没有 ready 事件、没有就睡一会”的，是 ep_poll()。
	return ep_poll(ep, events, maxevents, to);
}
```

你脑子里应该有的画面：
- 这里还没开始处理任何 socket。
- 它只是先找到“这次要操作的是哪一个 epoll 实例”。

---

## 2. `ep_poll()`：有 ready 就拿，没有就睡

你可以把这里理解成：

> `epoll_wait()` 真正干的事，就是反复做这两个选择：  
> 现在名单里已经有亮灯的 fd 吗？有就交给用户；没有就先睡下，等别人来叫醒我。

源码入口：[eventpoll.c:1936](/fs/eventpoll.c#L1936)。

### 2.1 先看看现在手上有没有 ready 事件

```c
// 1936: 这是 epoll_wait 的主循环。
static int ep_poll(struct eventpoll *ep, struct epoll_event __user *events,
// 1937: maxevents 表示这次最多往用户数组里塞多少条事件。
		   int maxevents, struct timespec64 *timeout)
{
// 1939: eavail 的意思很简单：现在看起来有没有现成可交付的事件。
	int res, eavail, timed_out = 0;
// 1940: slack 是超时精度的小优化，你先不用深究。
	u64 slack = 0;
// 1941: wait 是“把当前线程挂去睡觉”时要用的等待节点。
	wait_queue_entry_t wait;
// 1942: 这两个变量用来处理超时。
	ktime_t expires, *to = NULL;

// 1946: 如果用户给了超时值，就先转成内核内部时间格式。
	if (timeout && (timeout->tv_sec | timeout->tv_nsec)) {
// 1947: 这里是在估算超时误差。
		slack = select_estimate_accuracy(timeout);
// 1948: to 指向真正要使用的超时目标。
		to = &expires;
// 1949: 把 timespec64 转成 ktime。
		*to = timespec64_to_ktime(*timeout);
// 1950: 如果用户给的是“0 超时”，意思就是这次不许睡，立刻给结果。
	} else if (timeout) {
// 1955: 所以这里直接记成“这次已经超时”，后面就不会进入睡眠。
		timed_out = 1;
	}

// 1958: 先看一眼 epoll 的 ready 名单里现在有没有货。
	eavail = ep_events_available(ep);
```

### 2.2 已经有 ready 事件，就先直接交

```c
// 1968: 主循环开始。
	while (1) {
// 1969: 如果 ready 名单里已经有东西，就先尝试交给用户。
		if (eavail) {
// 1970: 真正把 ready 事件往用户数组里写，是这一步。
			res = ep_try_send_events(ep, events, maxevents);
// 1971: 只要成功拿到结果，或者遇到错误，就直接结束这次调用。
			if (res)
				return res;
		}

// 1975: 如果这是非阻塞 epoll_wait，而且刚才也没拿到事件，那就别等了。
		if (timed_out)
// 1976: 返回 0，意思就是“这次没等到任何 ready fd”。
			return 0;
```

### 2.3 真的没东西可交，才把自己挂到 `ep->wq` 上睡觉

```c
// 1978: 睡之前还会再试一次忙轮询优化。
		eavail = ep_busy_loop(ep);
// 1979: 如果这一下又发现有事件了，就回头继续走“直接交付”那条路。
		if (eavail)
			continue;

// 1982: 如果线程被信号打断了，也不能继续等。
		if (signal_pending(current))
// 1983: -EINTR 的意思是“等的过程中被信号打断”。
			return -EINTR;

// 2002: 初始化一个等待节点，准备把当前线程挂进 epoll 自己的等待队列。
		init_wait(&wait);
// 2003: 这里指定“醒来以后怎么把自己摘掉”。
		wait.func = ep_autoremove_wake_function;

// 2005: 加锁，因为接下来要一边检查 ready 状态，一边决定要不要睡。
		spin_lock_irq(&ep->lock);
// 2011: 先把当前线程状态改成“我可以被唤醒地睡下去”。
		__set_current_state(TASK_INTERRUPTIBLE);

// 2020: 在真正睡之前，再看一眼 ready 名单，避免刚好错过别人并发塞进来的事件。
		eavail = ep_events_available(ep);
// 2021: 只有这一刻确认还是空的，才把自己挂到 ep->wq 上。
		if (!eavail)
// 2022: 这一步可以直接理解成：“如果 epoll 以后有动静，记得把我叫醒”。
			__add_wait_queue_exclusive(&ep->wq, &wait);

// 2024: 锁先放开。
		spin_unlock_irq(&ep->lock);
```

你脑子里应该有的画面：
- `epoll_wait()` 不是傻等。
- 它总是先看 ready 名单。
- 只有名单确实空了，才把自己登记到 `ep->wq` 上去睡。

---

## 3. `ep_start_scan()` / `ep_done_scan()`：为什么还要有 `ovflist`

你可以把这里理解成：

> epoll 正在把 ready 名单发给用户时，新的 ready 事件还可能继续到来。  
> 为了不把正在扫描的主名单弄乱，它会临时开一个“旁边的小桶”来接新来的项目，这个小桶就是 `ovflist`。

源码入口：[eventpoll.c:733](/fs/eventpoll.c#L733)（`ep_start_scan`），[eventpoll.c:750](/fs/eventpoll.c#L750)（`ep_done_scan`）。

```c
// 733: 开始扫描 ready 名单前，先做准备工作。
static void ep_start_scan(struct eventpoll *ep, struct list_head *txlist)
{
// 737: 加锁，避免扫描和并发插入打架。
	write_lock_irq(&ep->lock);
// 739: 这里把 ovflist 设成 EP_UNACTIVE_PTR，意思是：
// “从现在开始，如果又来了新的 ready 项，先别碰主名单，先走溢出逻辑。”
	ep->ovflist = EP_UNACTIVE_PTR;
// 743: 把当前 rdllist 整个搬到 txlist，后面这轮就专心扫这个快照。
	list_splice_init(&ep->rdllist, txlist);
// 745: 解锁，后面可以慢慢扫描 txlist。
	write_unlock_irq(&ep->lock);
}

// 750: 这一轮扫描结束后，把溢出名单里的项目并回去。
static void ep_done_scan(struct eventpoll *ep,
			 struct list_head *txlist)
{
// 755: 重新加锁，准备把这轮扫描结果和新来的 ready 项合并。
	write_lock_irq(&ep->lock);
// 757: 从 ovflist 里一个个往回收。
	while (ep->ovflist != EP_UNACTIVE_PTR) {
// 758: 取出一个在扫描过程中“临时停放”的 epitem。
		struct epitem *epi = ep->ovflist;
// 759: ovflist 单链表往后走一步。
		ep->ovflist = epi->next;
// 763: 如果它还没在主 ready 名单里，就补回 rdllist。
		if (!ep_is_linked(&epi->rdllink))
			list_add_tail(&epi->rdllink, &ep->rdllist);
	}
// 766: 表示“溢出模式结束了”，后面的新 ready 项又可以直接进主名单。
	ep->ovflist = NULL;
// 769: 把这轮还没处理完、但仍应保留的项目并回 rdllist。
	list_splice(txlist, &ep->rdllist);
// 771: 解锁。
	write_unlock_irq(&ep->lock);
}
```

你脑子里应该有的画面：
- `rdllist` 是主名单。
- `ovflist` 是“扫描主名单时临时接新客”的小桶。
- 这样做不是因为 epoll 爱复杂，而是因为它一边发结果，另一边还可能不停有新事件进来。

---

## 4. `ep_poll_callback()`：是谁把 fd 放进 epoll ready 名单

你可以把这里理解成：

> 当 socket 自己发出“我可读了”的通知时，epoll 之前挂在它等待队列上的回调就会跑起来。  
> 真正把 fd 放进 epoll ready 名单的，就是这个回调。

源码入口：[eventpoll.c:1247](/fs/eventpoll.c#L1247)。

```c
// 1247: 这是 epoll 挂在目标 fd 等待队列上的回调。
static int ep_poll_callback(wait_queue_entry_t *wait, unsigned mode, int sync, void *key)
{
// 1251: pwq 是 epoll 之前登记等待关系时留下来的挂钩对象。
	struct eppoll_entry *pwq = container_of(wait, struct eppoll_entry, wait);
// 1252: epi 就是“这个被监听 fd”的内部记录卡。
	struct epitem *epi = pwq->base;
// 1253: ep 是所属的 epoll 实例。
	struct eventpoll *ep = epi->ep;

// 1273: 先判断：这次唤醒带来的事件类型，是不是用户关心的那几种。
	if (key && !((unsigned long)key & epi->event.events))
// 1274: 如果不是用户关心的事件，这次回调就不用往 ready 名单里塞。
		goto out;

// 1289: 加锁，准备改 ready 名单。
	write_lock_irq(&ep->lock);
// 1291: 如果当前没在“扫描中的溢出模式”，就直接进主 ready 名单 rdllist。
	if (ep->ovflist == NULL)
		list_add_tail_lockless(&epi->rdllink, &ep->rdllist);
// 1293: 如果正在扫描主名单，就别去打扰它，先挂到 ovflist。
	else if (epi->next == EP_UNACTIVE_PTR)
		chain_epi_lockless(epi);
// 1298: 解锁。
	write_unlock_irq(&ep->lock);

// 1310: 最后把睡在 epoll 自己等待队列上的线程叫醒。
	if (waitqueue_active(&ep->wq))
		wake_up(&ep->wq);
out:
	return 1;
}
```

你脑子里应该有的画面：
- socket 变可读时，不是 `epoll_wait()` 自己突然知道了。
- 而是 socket 的等待队列主动回调 epoll。
- epoll 回调里把这个 fd 的卡片塞进 ready 名单，然后把睡着的 `epoll_wait()` 叫醒。

---

## 5. `ep_send_events()`：交给用户的是“事件”，不是“数据”

你可以把这里理解成：

> `epoll_wait()` 最后交给用户的，只是一组 `epoll_event`。  
> 它会告诉你“哪个 fd 现在可读/可写了”，但不会把 TCP 数据本身一起搬给你。

源码入口：[eventpoll.c:1763](/fs/eventpoll.c#L1763)。

```c
// 1763: 真正往用户态数组里填 epoll_event 的地方。
static int ep_send_events(struct eventpoll *ep,
			  struct epoll_event __user *events, int maxevents)
{
// 1768: txlist 用来装这一轮准备发给用户的 ready 快照。
	LIST_HEAD(txlist);
// 1770: 结果条数从 0 开始算。
	int res = 0;

// 1772: 开始扫描，把当前 ready 主名单先搬成一个私有快照。
	ep_start_scan(ep, &txlist);

// 1778: 只要这轮快照里还有项目，而且用户数组还没满，就继续发。
	while (!list_empty(&txlist) && res < maxevents) {
// 1779: 拿出这轮要处理的一个 epitem。
		struct epitem *epi = list_first_entry(&txlist, struct epitem, rdllink);
// 1784: 再去 poll 一次目标 fd，确认它现在仍然真的是 ready。
		__poll_t revents = ep_item_poll(epi, NULL, 0);

// 1792: 如果它确实还 ready，就把事件信息写进用户提供的 events 数组。
		if (revents) {
			struct epoll_event __user *uevent = events + res;
			if (__put_user(revents, &uevent->events) ||
			    __put_user(epi->event.data, &uevent->data))
				break;
// 1797: 成功写出一条事件，计数加一。
			res++;
		}
	}

// 1830: 这轮发完后，把扫描期间新来的 ready 项和还需要保留的项目并回主名单。
	ep_done_scan(ep, &txlist);
// 1831: 返回这次一共交给用户多少条事件。
	return res;
}
```

你脑子里应该有的画面：
- `epoll_wait()` 给你的是“通知单”。
- 上面写的是“哪个 fd 亮灯了，亮的是哪种灯”。
- 真正的数据，还老老实实待在 socket 那边等 `recv()` 去拿。

---

## 6. 这一轮你至少要能自己讲出来的 3 句话

1. socket 变可读时，会沿着等待队列回调到 `ep_poll_callback()`，然后把对应 `epitem` 放进 epoll 的 ready 名单。
2. `epoll_wait()` 没事件时，会把自己挂到 `ep->wq` 上睡觉；有事件时醒来，把 ready 事件写进用户的 `epoll_event` 数组。
3. `epoll` 只负责“通知哪个 fd ready 了”，不负责把 TCP 数据直接交给用户。
