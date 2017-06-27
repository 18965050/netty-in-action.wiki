---
- 启动client和server
- 从channel启动client
- 添加ChannelHandler
- 使用ChannelOption和属性

---

## 不同类型的Bootstrap
Netty提供了两种BootStrap,
- ServerBootstrap: server端使用
- Bootstrap: client和无连接(connectless)使用

### Bootstrap层次结构见下:
![panel](attachment/img/9/bootstrap-class.png)

注意: Netty的clone操作对应EventLoopGroup是浅拷贝,保证所有channel公用同一个EventLoopGroup

## Bootstrap
### Bootstrap主要方法
![panel](attachment/img/9/bootstrap-method-1.png)
![panel](attachment/img/9/bootstrap-method-2.png)

### bootstrap client
![panel](attachment/img/9/bootstrap-client.png)


### 使用合适的Channel实现
Channel,EventLoop,EventLoopGroup必须配对使用. 比如 NioServerSocketChannel配对使用 NioEventLoop,NioEventLoopGroup

> EventLoop对应Channel事件流.当Channel方法返回ChannelFuture时,其对应的事件都会在Channel对应的EventLoop中执行. 
> EventLoopGroup是EventLoop的容器,其用于给注册的Channel分配EventLoop

## ServerBootstrap
### ServerBootstrap主要方法
![panel](attachment/img/9/serverbootstrap-method-1.png)
![panel](attachment/img/9/serverbootstrap-method-2.png)

### bootstrap server
![panel](attachment/img/9/bootstrap-server.png)

## 从Channel中bootstrap另一个client
有时候, 我们需要从一个channel中bootstrap另一个client,这通常应用在channel代理(*proxy*)或从另一个系统接收数据的情况. 

我们同样可以内嵌bootstrap创建client的流程, **但可以共享channel和创建出来client的channel同一个EventLoop**,这样可避免EventLoop上下文及对应线程的切换

![panel](attachment/img/9/channel-eventloop-share.png)

## 给Bootstrap添加多个ChannelHandler
通过使用一个特殊的ChanelHandler(*ChannelInitializer*),可一次往ChannelPipeline中添加多个ChannelHandler,并删除自身

## 使用Netty ChannelOptions和attributes
channel.attr()方法可用来存储一些用于自定义的属性

ChannelOption用于配置Channel属性
