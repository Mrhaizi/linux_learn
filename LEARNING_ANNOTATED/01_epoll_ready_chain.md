# 01. `epoll` 就绪链逐行注释

这一份只回答一个问题：

> 为什么 socket 一变可读，`epoll_wait()` 就会醒？

先记住结论：
- `epoll` 不保存 TCP 数据
- `epoll` 保存的是“哪个 fd 现在 ready 了”
- 真正的数据还在 socket 那边

---

## 0. 先解释几个术语

### `eventpoll`

epoll 在内核里的核心对象。

你可以把它理解成：
- 一个“叫号系统总控台”
- 里面维护“我关心哪些 fd”
- 以及“哪些 fd 现在 ready 了”

### `epitem`

它表示：
- “某一个被 epoll 监听的 fd”在 epoll 内部对应的一条记录

你可以把它理解成：
- 叫号系统里的一张记录卡

### `rdllist`

你可以把它理解成：
- epoll 的主 ready list
- 也就是“已经亮灯的 fd 列表”

### `ovflist`

你可以把它理解成：
- epoll 正在往用户态拷事件时
- 新来的 ready 项临时停放区

### wait queue

等待队列。

你可以把它理解成：
- “谁在等某件事发生”的登记表

这条主线里两个重点等待队列是：
- socket 自己的 `sock->wq.wait`
- epoll 自己的 `ep->wq`

---

## 1. `do_epoll_wait()`：`epoll_wait` 的入口包装

这个函数解决的问题：
- 用户给你一个 epoll fd，内核怎么找到对应 epoll 对象，并把真正工作交给下层。

源码入口：[eventpoll.c:2451](/fs/eventpoll.c#L2451)。

```c
// 2451: 这是 epoll_wait 在内核里的主要包装入口。
static int do_epoll_wait(int epfd, struct epoll_event __user *events,
// 2452: events 是用户态给的输出数组，内核稍后会把 ready 事件写到这里。
			 int maxevents, struct timespec64 *to)
// 2453: 函数体开始。
{
// 2454: ep 指向 epoll 在内核里的总控对象。
	struct eventpoll *ep;
// 2455: ret 用来保存中间返回值。
	int ret;

// 2457: 先把整数 fd 包装成内核安全可用的 fd 句柄。
	CLASS(fd, f)(epfd);
// 2459: 如果这个 fd 无效，直接返回 EBADF。
	if (fd_empty(f))
// 2460: EBADF 的意思是“文件描述符非法”。
		return -EBADF;

// 2462: 检查用户传进来的参数是否合理。
	ret = ep_check_params(fd_file(f), events, maxevents);
// 2463: 如果参数不合法，就直接返回错误。
	if (unlikely(ret))
		return ret;

// 2466: 到这里为止，可以认为 private_data 里放的就是 eventpoll。
	/*
	 * At this point it is safe to assume that the "private_data" contains
	 * our own data structure.
	 */
// 2470: 取出 epoll 对象。
	ep = fd_file(f)->private_data;

// 2472: 真正“去捞事件”的主逻辑在 ep_poll() 里。
	/* Time to fish for events ... */
	return ep_poll(ep, events, maxevents, to);
// 2474: 函数结束。
}
```

这一段的抽象理解：
- 用户拿着一个 epoll fd 来问：“现在有没有 ready 的 fd？”
- 内核先找到对应的 epoll 对象
- 然后把工作交给 `ep_poll()`

---

## 2. `ep_poll()`：要么捞事件，要么睡着等唤醒

这个函数解决的问题：
- epoll 等事件时，怎么在“有事件就返回”和“没事件就睡”之间切换。

源码入口：[eventpoll.c:1936](/fs/eventpoll.c#L1936)。

### 2.1 先判断当前有没有 ready 事件

```c
// 1936: ep_poll() 是 epoll_wait 的核心循环。
static int ep_poll(struct eventpoll *ep, struct epoll_event __user *events,
// 1937: maxevents 是用户数组最多能装多少条事件。
		   int maxevents, struct timespec64 *timeout)
{
// 1939: eavail 表示“当前看起来有没有 ready 事件”。
	int res, eavail, timed_out = 0;
// 1940: slack 是超时精度优化参数。
	u64 slack = 0;
// 1941: wait 是把当前线程挂进等待队列时用的等待节点。
	wait_queue_entry_t wait;
// 1942: expires/to 用来表示超时时间。
	ktime_t expires, *to = NULL;

// 1944: 调试约束，要求当前上下文允许中断。
	lockdep_assert_irqs_enabled();

// 1946: 如果用户给了非零超时，就先把它转换成内核内部时间格式。
	if (timeout && (timeout->tv_sec | timeout->tv_nsec)) {
// 1947: 估算超时精度。
		slack = select_estimate_accuracy(timeout);
// 1948: to 指向实际超时目标。
		to = &expires;
// 1949: 把 timespec64 转成 ktime。
		*to = timespec64_to_ktime(*timeout);
// 1950: 如果 timeout 存在但为 0，说明这是非阻塞 epoll_wait。
	} else if (timeout) {
// 1955: 标记“这次不能睡”。
		timed_out = 1;
	}

// 1958: 先看一眼现在有没有 ready 事件。
	eavail = ep_events_available(ep);
```

这一小段的抽象理解：
- 先准备好超时参数
- 再先看一眼当前 ready list 里有没有货

### 2.2 有事件就直接尝试交付给用户

```c
// 1968: 进入主循环。
	while (1) {
// 1969: 如果当前已经有事件，就优先尝试直接交付。
		if (eavail) {
// 1970: 试着把 ready 事件拷给用户。
			res = ep_try_send_events(ep, events, maxevents);
// 1971: 只要拿到了结果或者遇到错误，就直接返回。
			if (res)
				return res;
		}

// 1975: 如果本来就是非阻塞调用，而且当前没事件，那这次就结束。
		if (timed_out)
// 1976: 返回 0，表示“没拿到事件”。
			return 0;
```

这一小段的抽象理解：
- 先试着拿
- 能拿到就直接返回
- 非阻塞模式下拿不到也直接返回

### 2.3 没事件就把当前线程挂到 `ep->wq`

```c
// 1978: busy loop 是一个额外优化，这里你先把它当成“睡前再试一次”。
		eavail = ep_busy_loop(ep);
// 1979: 如果忙轮询阶段发现有事件，又回去走拿事件逻辑。
		if (eavail)
			continue;

// 1982: 如果线程被信号打断，就不能继续等。
		if (signal_pending(current))
// 1983: EINTR 的意思是“系统调用被信号中断”。
			return -EINTR;

// 2002: 初始化等待节点。
		init_wait(&wait);
// 2003: 指定唤醒函数。被唤醒后，这个等待节点会自动摘掉。
		wait.func = ep_autoremove_wake_function;

// 2005: 加锁，因为接下来要同时检查 ready 状态并可能挂到等待队列里。
		spin_lock_irq(&ep->lock);
// 2011: 把当前线程状态设成“可中断睡眠”。
		__set_current_state(TASK_INTERRUPTIBLE);

// 2020: 在锁内再检查一次有没有事件，避免错过并发插入。
		eavail = ep_events_available(ep);
// 2021: 如果锁内确认还是没事件，才真的把自己挂上去。
		if (!eavail)
// 2022: 当前线程睡到 epoll 自己的等待队列 ep->wq 上。
			__add_wait_queue_exclusive(&ep->wq, &wait);

// 2024: 解锁。
		spin_unlock_irq(&ep->lock);

// 2026: 如果确实没事件，就真正睡眠，直到超时或被唤醒。
		if (!eavail)
			timed_out = !ep_schedule_timeout(to) ||
// 2028: 执行实际睡眠。
				!schedule_hrtimeout_range(to, slack,
							  HRTIMER_MODE_ABS);
// 2029: 醒来后恢复运行态。
		__set_current_state(TASK_RUNNING);
	}
```

这一段的抽象理解：
- 没事件就把当前线程睡到 `ep->wq`
- 以后只要有人往 epoll ready list 里塞新项目，就会来叫醒它

---

## 3. `ep_start_scan()` / `ep_done_scan()`：为什么还要有 `ovflist`

这个函数解决的问题：
- epoll 正在往用户态拷 ready 事件时，新事件又来了，该怎么避免和主 ready list 打架。

源码入口：[eventpoll.c:733](/fs/eventpoll.c#L733)。

### 3.1 开始扫描时，把主 ready list 偷到私有链表

```c
// 733: 开始一轮“向用户态拷 ready 事件”的扫描。
static void ep_start_scan(struct eventpoll *ep, struct list_head *txlist)
{
// 744: 加锁，保护 rdllist 和 ovflist。
	spin_lock_irq(&ep->lock);
// 745: 把主 ready list 整个偷到 txlist。
	list_splice_init(&ep->rdllist, txlist);
// 746: 从现在开始，新来的事件先挂到 ovflist，不直接进 rdllist。
	WRITE_ONCE(ep->ovflist, NULL);
// 747: 解锁。
	spin_unlock_irq(&ep->lock);
}
```

### 3.2 扫描完后，把 `ovflist` 并回主 ready list

```c
// 750: 一轮扫描完成后，把扫描期间新来的 ready 项并回主 ready list。
static void ep_done_scan(struct eventpoll *ep, struct list_head *txlist)
{
// 753: epi/nepi 用来遍历 ovflist。
	struct epitem *epi, *nepi;

// 755: 再次加锁。
	spin_lock_irq(&ep->lock);
// 761: 遍历扫描期间暂存在 ovflist 的项目。
	for (nepi = READ_ONCE(ep->ovflist); (epi = nepi) != NULL;
// 762: 取下一个项目，并把当前项目的 next 恢复成未激活状态。
	     nepi = epi->next, epi->next = EP_UNACTIVE_PTR) {
// 769: 如果当前项目还没在主 ready list 里，就把它并回去。
		if (!ep_is_linked(epi)) {
// 774: 挂回 rdllist。
			list_add(&epi->rdllink, &ep->rdllist);
// 775: 保持唤醒源活跃状态。
			ep_pm_stay_awake(epi);
		}
	}
// 783: 退出特殊模式，以后新事件又可以直接进 rdllist。
	WRITE_ONCE(ep->ovflist, EP_UNACTIVE_PTR);

// 788: 把本轮还没处理完的 txlist 重新并回主 ready list。
	list_splice(txlist, &ep->rdllist);
}
```

这一段的抽象理解：
- `rdllist` 是主 ready list
- `txlist` 是当前线程手里的快照
- `ovflist` 是扫描期间新事件的暂存区

---

## 4. `ep_poll_callback()`：谁把 fd 放进 epoll ready list

这个函数解决的问题：
- socket 一旦变可读，epoll 是通过谁知道的，以及是谁把对应 fd 放进 epoll ready list 的。

源码入口：[eventpoll.c:1247](/fs/eventpoll.c#L1247)。

### 4.1 先判断这次回调是不是用户关心的事件

```c
// 1247: 这是 epoll 挂在“目标 fd 等待队列”上的回调函数。
static int ep_poll_callback(wait_queue_entry_t *wait, unsigned mode, int sync, void *key)
{
// 1250: 通过等待节点反推出这次对应的是哪个 epitem。
	struct epitem *epi = ep_item_from_wait(wait);
// 1251: 再拿到所属的 eventpoll。
	struct eventpoll *ep = epi->ep;
// 1252: 把本次事件转换成标准 poll 事件位。
	__poll_t pollflags = key_to_poll(key);
// 1253: 保存加锁用的 flags。
	unsigned long flags;

// 1256: 加 epoll 自己的锁，准备改 ready list。
	spin_lock_irqsave(&ep->lock, flags);

// 1266: 如果这个监听项当前被禁用了，比如 oneshot 触发后还没重新 armed，就退出。
	if (!(epi->event.events & ~EP_PRIVATE_BITS))
		goto out_unlock;

// 1275: 如果这次来的事件位和用户真正关心的事件位不匹配，也退出。
	if (pollflags && !(pollflags & epi->event.events))
		goto out_unlock;
```

### 4.2 关键动作：把 `epitem` 塞进 `rdllist` 或 `ovflist`

```c
// 1284: 如果当前正处于“扫描并向用户态拷事件”的特殊阶段，
// 新来的 ready 项不能直接进主 ready list。
	if (READ_ONCE(ep->ovflist) != EP_UNACTIVE_PTR) {
// 1285: 如果这个 epitem 还没挂到 ovflist 上，就把它挂进去。
		if (epi->next == EP_UNACTIVE_PTR) {
// 1286: 把它接到现有 ovflist 前面。
			epi->next = READ_ONCE(ep->ovflist);
// 1287: 更新 ovflist 头指针。
			WRITE_ONCE(ep->ovflist, epi);
// 1288: 保持唤醒源活跃状态。
			ep_pm_stay_awake_rcu(epi);
		}
// 1290: 如果当前不是特殊阶段，并且它还没在 ready list 里，就走常规路径。
	} else if (!ep_is_linked(epi)) {
// 1291: 关键点。把这个监听项放进 epoll 主 ready list。
		list_add_tail(&epi->rdllink, &ep->rdllist);
// 1292: 保持唤醒源活跃状态。
		ep_pm_stay_awake_rcu(epi);
	}

// 1300: 如果有人正睡在 ep->wq 上等事件，就继续唤醒他们。
	if (waitqueue_active(&ep->wq)) {
		/* ... */
	}
```

这一段的抽象理解：
- socket 并不会直接唤醒用户线程说“我可读了”
- 它先唤醒挂在自己 waitqueue 上的 epoll 回调
- epoll 回调再把对应 fd 塞进 `rdllist` 或 `ovflist`

---

## 5. `ep_send_events()`：把 ready 项交给用户，但不是交数据

这个函数解决的问题：
- 当 epoll ready list 已经有项目时，怎么把“事件描述”交给用户，而不是交 TCP 数据。

源码入口：[eventpoll.c:1763](/fs/eventpoll.c#L1763)。

### 5.1 扫描当前这轮 ready 快照

```c
// 1763: ep_send_events() 负责把 ready 事件交给用户态。
static int ep_send_events(struct eventpoll *ep,
			  struct epoll_event __user *events, int maxevents)
{
// 1766: epi/tmp 用来遍历当前 ready 快照。
	struct epitem *epi, *tmp;
// 1767: txlist 是这轮要处理的 ready 快照。
	LIST_HEAD(txlist);
// 1768: poll_table 用来重新确认当前对象还是否 ready。
	poll_table pt;
// 1769: res 是本轮成功交付的事件数量。
	int res = 0;

// 1781: 加 epoll 的大粒度互斥锁。
	mutex_lock(&ep->mtx);
// 1782: 开始扫描，把主 ready list 偷到 txlist。
	ep_start_scan(ep, &txlist);

// 1788: 遍历当前这轮 ready 快照。
	list_for_each_entry_safe(epi, tmp, &txlist, rdllink) {
// 1792: 如果用户数组已经装满，就停止。
		if (res >= maxevents)
			break;

// 1811: 先把当前 ready 项从 txlist 中摘掉。
		list_del_init(&epi->rdllink);

// 1818: 再查一遍现在是不是真的还 ready。
		revents = ep_item_poll(epi, &pt, 1);
// 1819: 如果现在已经不 ready 了，就跳过。
		if (!revents)
			continue;

// 1822: 把一个 epoll_event 写到用户态数组。
		events = epoll_put_uevent(revents, epi->event.data, events);
// 1830: 成功交付一条事件。
		res++;
```

### 5.2 `ONESHOT` 和 LT/ET 的分叉

```c
// 1831: 如果这个监听项是 ONESHOT，触发一次后就先关掉。
		if (epi->event.events & EPOLLONESHOT)
// 1832: 清掉普通事件位，等以后显式重新 armed。
			epi->event.events &= EP_PRIVATE_BITS;
// 1833: 如果不是 ET，那就是默认电平触发模式。
		else if (!(epi->event.events & EPOLLET)) {
// 1845: 只要对象仍然 ready，就把它重新放回主 ready list。
			list_add_tail(&epi->rdllink, &ep->rdllist);
			ep_pm_stay_awake(epi);
		}
	}
// 1849: 扫描结束，把 ovflist 和剩余 txlist 并回去。
	ep_done_scan(ep, &txlist);
// 1850: 解锁。
	mutex_unlock(&ep->mtx);

// 1852: 返回本轮交付的 ready 事件数量。
	return res;
}
```

这一段的抽象理解：
- `ep_send_events()` 交给用户的是 `epoll_event`
- `epoll_event` 只是“这个 fd 现在可读/可写/出错了”的通知
- 真正的 TCP 数据不在这里

---

## 6. 这一轮学完后，你必须能复述的 3 句话

1. `epoll_wait()` 真正睡的是 `ep->wq`，不是 socket 自己的等待队列。
2. 目标 fd 一发生事件，会先走 `ep_poll_callback()`，把 `epitem` 放进 `rdllist` 或 `ovflist`。
3. `ep_send_events()` 拷给用户的是 ready 事件，不是 TCP 数据。
