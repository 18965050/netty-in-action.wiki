---
- Transports
- NIO, OIO, Local, Embedded

---

## Transport

Netty采用统一的写法使得Blocking,Non-Blocking方式的传输(*Transport*)代码改动量很小

![panel](attachment/img/4/channel-class.png)
[注:不同Netty版本类结构有细微差别]

- Channel引用ChannelConfig对象负责Channel的参数配置,包括动态的配置
- Channel引用ChannelPipeline,负责触发ChannelPipeline其中的ChannelHandler进行IO事件处理
- Channel运行在自己的线程中, 是线程安全(*ThreadSafe*)的

Channel主要方法:

|  方法名       |  说明    |
| :---------- | :----------: |
| eventLoop() | 获取分配给此Channel的EventLoop | 
| pipeline() | 获取分配给此Channel的ChannelPipeline | 
| isActive() | 是否存活 | 
| localAddress() | 绑定本地的Socket地址 | 
| remoteAddress() | 绑定远端(*peer*)的Socket地址 | 
| write() | 数据写到远端 | 
[channel主要方法]

Netty支持的transport:

|  名称       |   包    |  说明    |
| :---------- | :----------: | :----------: |
| NIO | io.netty.channel.socket.nio | 使用 java.nio.channels包 |
| OIO | io.netty.channel.socket.oio | 使用 java.net 包 |
| Local | io.netty.channel.local |JVM内通过pipe通信 |
| Embed | io.netty.channel.embedded | 不实际进过网络, 用于测试 |

### NIO
经典的NIO流程如下:

![panel](attachment/img/4/nio-flow.png)

NIO存在的问题有:
1. 由于selector状态改变存在有延时,因此可能会造成网络吞吐量(*throughput*)不高
2. 数据存在内核空间(*core space*)-->用户空间(*user space*)的过程. 虽然可通过零拷贝(*zero-file-copy*)技术避免这一情况, 但不是所有系统都支持

### OIO
经典的OIO流程如下:

![panel](attachment/img/4/oio-flow.png)

## Local
local transport可在JVM内使用. 也就是说使用local transport, server和client必须在同一应用中

## Embed
embed transport允许和ChannelHandler的实现进行交互, 主要用于ChannelHandler的测试

## 不同transport的使用说明

|  需求       |   推荐的transport    |
| :---------- | :----------: |
| 低并发 | OIO |
| 高并发 | NIO |
| 低延时(OIO存在状态转换的延时,ms级) | OIO |
| 阻塞 | OIO |
| JVM内 | Local |
| 测试ChannelHandler实现 | Embed |


