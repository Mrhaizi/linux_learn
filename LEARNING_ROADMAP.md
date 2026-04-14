# Linux 收包到 `epoll/recv` 学习路线

适用范围：
- 本仓库 `Linux 6.18.0`
- 默认架构 `x86_64`
- 学习目标只收敛到这一条主线：
  `网卡 DMA/Ring -> 中断/NAPI -> skb -> IP/TCP -> socket 接收队列 -> epoll 就绪队列 -> recv`

这份路线不按天数安排，只按学习流程安排。

这份路线故意不扩散到这些支线：
- XDP
- bridge
- netfilter
- kTLS
- 其他网卡驱动

驱动侧只拿 `e1000e` 当样板。后半段 `IP/TCP/socket/epoll/recv` 走的是通用主线。

如果你想直接看“逐行注释学习副本”，从这里进：
- [LEARNING_ANNOTATED/README.md](LEARNING_ANNOTATED/README.md)
- [LEARNING_ANNOTATED/01_epoll_ready_chain.md](LEARNING_ANNOTATED/01_epoll_ready_chain.md)
- [LEARNING_ANNOTATED/02_socket_recv_chain.md](LEARNING_ANNOTATED/02_socket_recv_chain.md)
- [LEARNING_ANNOTATED/03_tcp_receive_chain.md](LEARNING_ANNOTATED/03_tcp_receive_chain.md)
- [LEARNING_ANNOTATED/04_ip_napi_driver_chain.md](LEARNING_ANNOTATED/04_ip_napi_driver_chain.md)

---

## 0. 先把环境变成“能补全、能跳转、能看生成头文件”

先看构建入口说明：
- [Documentation/translations/zh_CN/admin-guide/README.rst:154](Documentation/translations/zh_CN/admin-guide/README.rst#L154)

默认配置入口：
- [arch/x86/configs/x86_64_defconfig:1](arch/x86/configs/x86_64_defconfig#L1)

推荐固定流程：

```bash
mkdir -p ./out
make O=./out ARCH=x86_64 x86_64_defconfig
make O=./out ARCH=x86_64 -j"$(nproc)" vmlinux
python3 scripts/clang-tools/gen_compile_commands.py -d ./out -o ./out/compile_commands.json
```

`compile_commands.json` 的生成工具在：
- [scripts/clang-tools/gen_compile_commands.py:41](scripts/clang-tools/gen_compile_commands.py#L41)

你至少要确认这两个产物存在：
- `./out/vmlinux`
- `./out/compile_commands.json`

如果你的 IDE 默认只认仓库根目录下的 `compile_commands.json`，可以额外放一个软链：

```bash
ln -sf ./out/compile_commands.json ./compile_commands.json
```

完成这一步后，先确保 IDE 能稳定跳转这批文件：
- [fs/eventpoll.c](fs/eventpoll.c)
- [net/socket.c](net/socket.c)
- [net/core/sock.c](net/core/sock.c)
- [net/ipv4/af_inet.c](net/ipv4/af_inet.c)
- [net/ipv4/tcp.c](net/ipv4/tcp.c)
- [net/ipv4/tcp_input.c](net/ipv4/tcp_input.c)
- [net/ipv4/tcp_ipv4.c](net/ipv4/tcp_ipv4.c)
- [net/ipv4/ip_input.c](net/ipv4/ip_input.c)
- [net/core/dev.c](net/core/dev.c)
- [drivers/net/ethernet/intel/e1000e/netdev.c](drivers/net/ethernet/intel/e1000e/netdev.c)

你以后阅读时经常会用到生成目录里的头文件和配置：
- `./out/include/generated/`
- `./out/.config`

---

## 1. 先记住 3 个最容易混淆的“队列”

### 1.1 网卡 `RX Ring`

代表入口：
- [drivers/net/ethernet/intel/e1000e/netdev.c:646](drivers/net/ethernet/intel/e1000e/netdev.c#L646)

抽象理解：
- 它像“卸货月台上的一圈编号货位”
- 里面放的不是应用数据，而是“网卡该把包写到哪块内存”的说明卡

### 1.2 `socket` 接收队列

代表入口：
- [include/net/tcp.h:758](include/net/tcp.h#L758)

抽象理解：
- 它像“某个连接自己的收件箱”
- 已经进入这个 socket、还没被应用读走的数据都在这里

### 1.3 `epoll` 就绪队列

代表入口：
- [fs/eventpoll.c:195](fs/eventpoll.c#L195)

抽象理解：
- 它像“前台叫号屏”
- 它不保存数据，只记录“哪个 fd 现在亮灯了”

先把这 3 个概念分开，再开始看代码。

---

## 2. 固定阅读方法

每次只盯一个函数，最多看前后 `60-120` 行。

每次最多只做这 3 次跳转：
1. 谁调用它
2. 它把数据交给谁
3. 它操作了哪个队列或等待队列

每看完一个点，只记 5 个问题：
1. 输入对象是什么
2. 输出对象是什么
3. 它改了哪个队列
4. 它有没有触发唤醒或通知
5. 它的一条关键支线是什么

建议固定用这几条命令：

```bash
rg -n "do_epoll_wait|ep_send_events|ep_poll_callback|sock_def_readable|tcp_recvmsg|tcp_data_ready|tcp_data_queue|tcp_v4_rcv|ip_rcv|__netif_receive_skb_core|net_rx_action|e1000e_poll|e1000_clean_rx_irq" fs net drivers include
```

```bash
rg -n "函数名|结构体名" 路径
```

```bash
nl -ba 路径 | sed -n '起始行,结束行p'
```

每轮学习结束后，强制自己用 5 句话复述：
- 这一轮的入口是什么
- 数据从哪里来，到哪里去
- 改了哪个队列
- 谁唤醒了谁
- 这一轮最关键的一条支线是什么

---

## 3. 整体顺序

不要从网卡驱动开始。

对现在这个主题，最适合的顺序是：
1. 先从右边开始：`epoll_wait -> epoll ready -> socket 可读 -> recv`
2. 再往左追：`TCP 入队 -> IP 分发 -> 二层/NAPI/GRO -> 驱动 ring/DMA`
3. 最后把整条链倒着和正着都讲一遍

原因很简单：
- 对新手来说，右边离用户态最近，最容易建立直觉
- 左边驱动和 NAPI 太偏实现细节，先看很容易迷路

总链路图：

```text
epoll_wait 醒来
<- epoll ready list 里有这个 fd
<- socket wait queue 被唤醒
<- socket 变成可读
<- TCP 把数据放进 sk_receive_queue
<- IP/TCP 把 skb 分发到这个 socket
<- L2/GRO/NAPI 把包送进协议栈
<- 驱动从 RX ring 回收 DMA 完成的包
```

---

## 4. 第一轮：先搞懂“为什么 `epoll_wait()` 会醒”

这一轮不要碰网卡驱动，只看通知链。

阅读顺序：
1. [fs/eventpoll.c:2451](fs/eventpoll.c#L2451) `do_epoll_wait()`
2. [fs/eventpoll.c:1936](fs/eventpoll.c#L1936) `ep_poll()`
3. [fs/eventpoll.c:1763](fs/eventpoll.c#L1763) `ep_send_events()`
4. [fs/eventpoll.c:1247](fs/eventpoll.c#L1247) `ep_poll_callback()`

顺手补看的点：
- [fs/eventpoll.c:733](fs/eventpoll.c#L733) `ep_start_scan()`
- [fs/eventpoll.c:1831](fs/eventpoll.c#L1831) LT/ET/ONESHOT 分支

这一轮你只回答两个问题：
1. 为什么 `epoll_wait()` 不需要轮询所有 fd
2. 为什么 `epoll_wait()` 返回的是“可读事件”，而不是 TCP 数据

这一轮的抽象理解：
- `epoll` 不是仓库，它只是“叫号屏”
- `rdllist` 是“已经亮灯的 fd 列表”
- `ovflist` 是“正在往用户态拷事件时，新来的亮灯项暂存区”

这一轮读完后，你要能说出：

> `epoll_wait()` 醒来，不是因为它自己去扫描了所有 socket，
> 而是因为别处已经把某个 fd 放进了 `epoll` 的就绪队列。

---

## 5. 第二轮：看 socket 为什么会变成“可读”

这一轮把 `epoll` 和 socket 连起来。

阅读顺序：
1. [net/ipv4/tcp.c:536](net/ipv4/tcp.c#L536) `tcp_poll()`
2. [include/net/sock.h:2383](include/net/sock.h#L2383) `sock_poll_wait()`
3. [net/core/sock.c:3542](net/core/sock.c#L3542) `sock_def_readable()`

补看的点：
- [net/ipv4/af_inet.c:1054](net/ipv4/af_inet.c#L1054) `inet_stream_ops`
- [net/socket.c:1425](net/socket.c#L1425) `sock_poll()`

这一轮的抽象理解：
- `socket` 像“个人收件箱”
- `sock->wq.wait` 像“谁在等这个收件箱有新邮件”
- `epoll_ctl(ADD)` 做的事，本质上是“把 epoll 的回调挂到这个收件箱的提醒系统上”

这一轮要讲清楚的支线：
- 普通 `poll/epoll` 和 socket waitqueue 的关系
- 为什么 `sock_def_readable()` 一唤醒，`epoll` 就能知道

这一轮读完后，你要能口头讲出：

> `epoll` 不是自己知道 socket 可读，
> 而是 socket 在变可读时，主动唤醒了挂在自己 waitqueue 上的 epoll 回调。

---

## 6. 第三轮：看 `recv()` 真正从哪里拿数据

这一轮只盯“用户把数据读走”这一半。

阅读顺序：
1. [net/socket.c:2316](net/socket.c#L2316) `recv`
2. [net/socket.c:2269](net/socket.c#L2269) `__sys_recvfrom()`
3. [net/socket.c:1096](net/socket.c#L1096) `sock_recvmsg()`
4. [net/ipv4/af_inet.c:875](net/ipv4/af_inet.c#L875) `inet_recvmsg()`
5. [net/ipv4/tcp.c:2913](net/ipv4/tcp.c#L2913) `tcp_recvmsg()`
6. [net/ipv4/tcp.c:2633](net/ipv4/tcp.c#L2633) `tcp_recvmsg_locked()`

重点盯住这 3 个点：
- 遍历 `sk->sk_receive_queue`：
  [net/ipv4/tcp.c:2703](net/ipv4/tcp.c#L2703)
- 真正拷贝到用户态：
  [net/ipv4/tcp.c:2823](net/ipv4/tcp.c#L2823)
- 读完后消费接收队列：
  [net/ipv4/tcp.c:2882](net/ipv4/tcp.c#L2882)

这一轮的抽象理解：
- `epoll_wait()` 是“通知你收件箱里有货了”
- `recv()` 才是“你真的把货从收件箱拿到手”
- `sk_receive_queue` 里放的是内核里的 `skb`
- `recv()` 不是按“包”读，而是按“TCP 字节流”读

这一轮读完后，你要能说出：

> `epoll_wait()` 只告诉我“这个 fd 可以读了”，
> 真正的 copy-to-user 发生在 `tcp_recvmsg()` 里面。

---

## 7. 第四轮：看 TCP 怎么把数据放进 socket 接收队列

这一轮是整条主线的中枢。

固定阅读顺序：
1. [net/ipv4/tcp_ipv4.c:2202](net/ipv4/tcp_ipv4.c#L2202) `tcp_v4_rcv()`
2. [net/ipv4/tcp_ipv4.c:1906](net/ipv4/tcp_ipv4.c#L1906) `tcp_v4_do_rcv()`
3. [net/ipv4/tcp_input.c:6259](net/ipv4/tcp_input.c#L6259) `tcp_rcv_established()`
4. [net/ipv4/tcp_input.c:5358](net/ipv4/tcp_input.c#L5358) `tcp_data_queue()`
5. [net/ipv4/tcp_input.c:5283](net/ipv4/tcp_input.c#L5283) `tcp_queue_rcv()`
6. [include/net/tcp.h:758](include/net/tcp.h#L758) `tcp_add_receive_queue()`
7. [net/ipv4/tcp_input.c:5352](net/ipv4/tcp_input.c#L5352) `tcp_data_ready()`

这一轮的抽象理解：
- TCP 像“分拣中心”
- `sk_receive_queue` 是“这个连接的收件箱”
- `tcp_data_ready()` 是“收件箱亮灯”

这一轮必须一起看的 3 条支线：
- 快路径，直接命中 `tcp_rcv_established()` 的收包路径：
  [net/ipv4/tcp_input.c:6395](net/ipv4/tcp_input.c#L6395)
- 乱序包先放 `out_of_order_queue`，再补进接收队列：
  [net/ipv4/tcp_input.c:5043](net/ipv4/tcp_input.c#L5043)
- socket 正被用户线程占着时，先挂 backlog：
  [net/ipv4/tcp_ipv4.c:2370](net/ipv4/tcp_ipv4.c#L2370)

这一轮结束时，你必须能清楚区分：
- `sk_receive_queue` 是数据队列
- backlog 是临时挂起区
- `epoll` ready list 只是通知队列

---

## 8. 第五轮：看 IP 和二层是怎么把包送到 TCP 的

这一轮开始继续往左追。

先看 IP 这一段：
1. [net/ipv4/ip_input.c:564](net/ipv4/ip_input.c#L564) `ip_rcv()`
2. [net/ipv4/ip_input.c:227](net/ipv4/ip_input.c#L227) `ip_local_deliver_finish()`
3. [net/ipv4/ip_input.c:187](net/ipv4/ip_input.c#L187) `ip_protocol_deliver_rcu()`
4. [net/ipv4/af_inet.c:1936](net/ipv4/af_inet.c#L1936) TCP 注册点

再看二层到三层这一段：
1. [net/core/dev.c:5849](net/core/dev.c#L5849) `__netif_receive_skb_core()`
2. [net/ipv4/af_inet.c:1879](net/ipv4/af_inet.c#L1879) IPv4 的 `packet_type` 注册

这一轮的抽象理解：
- 以太网层负责“这是什么类型的货”
- IP 层负责“这个货是不是发给本机”
- TCP 层负责“这是哪个连接的货”

这一轮你要重点建立的感觉是：

> 一个包不是直接从驱动跳进 TCP，
> 中间至少还隔着“按以太网类型分发”和“按 IP 协议号分发”两层。

---

## 9. 第六轮：最后再碰驱动、DMA、Ring、NAPI

这一轮才看最左边，因为这是最容易把新手带偏的一段。

固定阅读顺序：
1. [drivers/net/ethernet/intel/e1000e/netdev.c:646](drivers/net/ethernet/intel/e1000e/netdev.c#L646) `e1000_alloc_rx_buffers()`
2. [drivers/net/ethernet/intel/e1000e/netdev.c:1750](drivers/net/ethernet/intel/e1000e/netdev.c#L1750) `e1000_intr_msi()`
3. [net/core/dev.c:7745](net/core/dev.c#L7745) `net_rx_action()`
4. [drivers/net/ethernet/intel/e1000e/netdev.c:2658](drivers/net/ethernet/intel/e1000e/netdev.c#L2658) `e1000e_poll()`
5. [drivers/net/ethernet/intel/e1000e/netdev.c:914](drivers/net/ethernet/intel/e1000e/netdev.c#L914) `e1000_clean_rx_irq()`
6. [drivers/net/ethernet/intel/e1000e/netdev.c:552](drivers/net/ethernet/intel/e1000e/netdev.c#L552) `e1000_receive_skb()`
7. [include/net/gro.h:520](include/net/gro.h#L520) `gro_normal_list()`

这一轮的抽象理解：
- `DMA`：快递车自己把货放进仓库格子，不用人手搬
- `RX Ring`：一圈编号格子，格子里不是货，而是“货该写到哪块内存”的说明卡
- 硬中断：按门铃
- NAPI：管理员不是每按一次门铃就处理一个货，而是一次进仓库批量处理一批
- `skb`：仓库内部给每件货建的“流转单”

这一轮一起补 2 条支线：
- 中断只是负责调度，真正批量收包在 NAPI
- GRO 可能先合并小包，再往上送，不是每个网卡包都原样进入 TCP

这一轮结束后，你要能回答：

> 网卡“收到包”以后，CPU 是不是立刻在硬中断里把整个 TCP/IP 协议栈都跑完了？

标准答案应该是：

> 不是。常见路径是中断负责通知，NAPI 负责批量处理。

---

## 10. 固定比喻：整条链路只用这一套

整条学习路线里，统一只用这套抽象，不要换：

- `DMA/Ring`：卸货月台和编号货位
- `NAPI`：仓库管理员批量收货
- `skb`：货物流转单
- `IP/TCP`：分拣中心和地址匹配系统
- `socket 接收队列`：某个收件人的专属收件箱
- `epoll 就绪队列`：前台叫号屏
- `recv`：收件人真正把货拿走

每学完一轮，都强制自己用这套比喻复述一次代码。

如果复述不出来，说明还没有吃透。

---

## 11. 每轮的最小产出

每轮只要求你写一个极短笔记，格式固定如下：

```text
这一轮入口：
输入对象：
输出对象：
改动的队列：
谁唤醒了谁：
一条关键支线：
我的一句话总结：
```

不要写大而空的总结，必须贴着这轮的具体函数来写。

---

## 12. 学完后的验收标准

### 12.1 从 `epoll` 一路讲到 copy-to-user

你能从：
- [fs/eventpoll.c:2451](fs/eventpoll.c#L2451)

一路跳到：
- [net/ipv4/tcp.c:2823](net/ipv4/tcp.c#L2823)

并讲清楚：
- 为什么 `epoll_wait()` 醒了
- 为什么数据不是 `epoll_wait()` 拷的
- 真正的 copy-to-user 在哪里

### 12.2 从驱动一路讲到 socket 接收队列

你能从：
- [drivers/net/ethernet/intel/e1000e/netdev.c:914](drivers/net/ethernet/intel/e1000e/netdev.c#L914)

一路跳到：
- [net/ipv4/tcp_input.c:5283](net/ipv4/tcp_input.c#L5283)

并讲清楚：
- 一个包什么时候正式进了 socket 接收队列

### 12.3 你能明确区分 3 个队列

你能清楚区分：
- [drivers/net/ethernet/intel/e1000e/netdev.c:646](drivers/net/ethernet/intel/e1000e/netdev.c#L646) 的 `RX Ring`
- [include/net/tcp.h:758](include/net/tcp.h#L758) 的 `sk_receive_queue`
- [fs/eventpoll.c:195](fs/eventpoll.c#L195) 的 `rdllist`

### 12.4 你能说出 4 条关键支线的作用

这 4 条支线必须讲明白：
- `ovflist`
- GRO
- 乱序队列 `out_of_order_queue`
- backlog

---

## 13. 默认假设

- 默认使用 `x86_64` 主机和 `x86_64_defconfig`
- 默认 IDE 支持 `clangd` 或兼容 `compile_commands.json`
- 驱动侧只拿 `e1000e` 当样板
- 这一版流程不包含 QEMU 启动、trace、perf、BPF、改代码实验
- 先把“能跳、能讲、能串起来”做扎实，再上运行验证

---

## 14. 你真正要追求的学习结果

学完这条路线后，你不需要变成 Linux 内核开发者。

你只需要达到这个目标：

> 看到一个“用户态 `epoll_wait + recv` 收数据”的现象时，
> 你能准确地把它拆成：
> “通知链”和“数据链”两条线，
> 并且知道它们分别落在哪些源码函数里。

如果你能做到这一点，这条学习路线就算达标了。
