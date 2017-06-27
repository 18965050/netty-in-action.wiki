---
- Netty线程模型
- EventLoop
- Concurrency
- Task execution
- Task scheduler

---

## 线程模型(*Thread Model*)
- 单线程 Vs 多线程
- 线程池的使用
- 多线程的缺陷: 线程管理, 线程切换

## EventLoop
![Netty4 线程模型](attachment/img/12/netty4-thread-model.png)
[Netty4 线程模型]

- **判断任务调度线程是否为EventLoop分配给Channel的线程. 如果是, 直接执行,如果不是, 放入queue中, 等待执行**
- **不要阻塞IO线程(ChannelHandler中不要进行耗时处理).如果必须这样, 另用线程执行**

![Netty3 线程模型](attachment/img/12/netty3-thread-model-1.png)
![Netty3 线程模型](attachment/img/12/netty3-thread-model-2.png)
[Netty3 线程模型]

Netty3线程模型的缺陷:
- 由于处理Outbound事件可能并发在不同线程中进行, 因此Outbound ChannelHandler处理需要同步
- 由Outbound事件引发的Inbound事件由于在IO 线程中进行处理,因此可能会出现线程竞态(*race condition*)

## Scheduler
EventLoop提供了scheduler方法, 可用于定时任务执行. 其优点在于任务不在额外的线程中执行, 而在线程池分配的线程中执行
