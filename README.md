# muduo

大二暑假照着 muduo 的思路手写的 C++ 网络库，从 socket、epoll 的封装一层层往上搭到 Reactor、多线程 TCP 服务器，最后在上面跑了个 HTTP 服务，没依赖任何现成网络库。一共两个头文件，框架约 1200 行，HTTP 约 500 行。

## 介绍
仿muduo的Reactor高并发网络框架，采取 one-loop-per-thread 架构，每个线程负责一个 EventLoop，一个 EventLoop 负责一个 epoll 实例，一个 epoll 实例负责监听多个 socket。
主线程负责接受新连接并分配到子线程，连接分配到子线程后除了连接关闭时最后需会调到主线程处理删除_conns，其他时间都在所属线程上运行。
Buffer类和时间轮为自实现，Socket和Poller分别为系统调用socket和epoll的封装（话说我封装用的太多原函数都快忘了）。
TcpServer负责管理所有连接。
Connection负责管理单条连接。
Acceptor负责接受新连接。
EventLoop负责运行事件循环，处理事件。
Channel负责管理fd和事件回调。

## 运行与测试

只要 g++。`source/echo`、`source/http` 各自 make 后跑 `main`：Echo 用 `nc localhost 8500` 测，HTTP 浏览器开 8085。

阿里云服务器Ubantu22.04.05二核四G并发100 QPS2670