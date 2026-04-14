# Linux 收包到 `epoll/recv` 注释学习副本

说明：
- 这一组文件是学习用副本，不参与内核编译。
- Linux 真源码保持不动，教学解释只写在这里。
- 这 4 份文档只覆盖你当前主线，不扩散到无关子系统。
- 源码入口统一使用“相对于工作区根目录的文件链接”，行号单独写成明文。

建议阅读顺序：
1. [01_epoll_ready_chain.md](/LEARNING_ANNOTATED/01_epoll_ready_chain.md)
2. [02_socket_recv_chain.md](/LEARNING_ANNOTATED/02_socket_recv_chain.md)
3. [03_tcp_receive_chain.md](/LEARNING_ANNOTATED/03_tcp_receive_chain.md)
4. [04_ip_napi_driver_chain.md](/LEARNING_ANNOTATED/04_ip_napi_driver_chain.md)

这 4 份文件分别回答：
- `epoll` 为什么会醒
- socket 为什么会变可读，`recv` 从哪里拿数据
- TCP 怎么把数据塞进 `sk_receive_queue`
- IP/NAPI/驱动怎么把包一路送到 TCP

你阅读时只做两件事：
- 先看注释副本，建立直觉
- 再点回真实源码，确认注释和源码是一一对应的

注意：
- VS Code 里 Markdown 到 `.c/.h` 的“链接直接带行号”不稳定
- 所以这里的源码入口只负责稳定打开文件
- 源码入口里的文件链接统一带 `#L行号`，尽量直接跳到定义行
