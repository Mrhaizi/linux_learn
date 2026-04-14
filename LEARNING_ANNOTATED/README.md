# Linux 收包到 `epoll/recv` 的白话注释学习副本

说明：
- 这一组文件是学习用副本，不参与内核编译。
- Linux 真源码保持不动，解释只写在这里。
- 这 4 份文档只覆盖你现在这条主线，不扩散到无关子系统。
- 每篇文档都尽量用白话来讲，让你先把流程感建立起来，再回头啃真源码。
- 源码入口统一使用“相对于工作区根目录的文件链接 + `#L行号`”。

建议阅读顺序：
1. [01_epoll_ready_chain.md](/LEARNING_ANNOTATED/01_epoll_ready_chain.md)
2. [02_socket_recv_chain.md](/LEARNING_ANNOTATED/02_socket_recv_chain.md)
3. [03_tcp_receive_chain.md](/LEARNING_ANNOTATED/03_tcp_receive_chain.md)
4. [04_ip_napi_driver_chain.md](/LEARNING_ANNOTATED/04_ip_napi_driver_chain.md)

这 4 份文件分别回答：
- `epoll` 为什么会醒
- socket 为什么会变可读，`recv()` 从哪里拿数据
- TCP 怎么把数据送进 `sk_receive_queue`
- IP / NAPI / 驱动怎么把包一路送到 TCP

建议你这样看：
- 先读注释副本，把脑子里的整条链串起来
- 再点回真实源码，对照函数和行号看细节

你读的时候别追求一次把每个术语都背下来，先抓住两件事：
- 这一段代码在整条主线里到底负责哪一步
- 它是“在搬数据”，还是“只是在报信”
