---
- Bootstrap or ServerBootstrap
- EventLoop
- EventLoopGroup
- ChannelPipeline
- Channel
- Future or ChannelFuture
- ChannelInitializer
- ChannelHandler

---
## Netty整体说明
- Bootstrap, ServerBootstrap: Netty配置和启动
- ChannelHander: 事件处理
- ChannelInitializer: 将ChannelHandler添加到ChannelPipeline中.其本身也是一个ChannelHandler,但在ChannelPipeline中删除
- ChannelPipeline: ChannelHandler容器
- Channel: 代表socket连接
- EventLoop:负责触发Channel IO事件
- EventLoopGroup:EventLoop容器
- Future & ChannelFuture: Netty异步实现关键

## Channel,Event和IO
- EventLoop和Channel是绑定在一起的
- 每个EventLoop对应一个线程(*Thread*)

![panel](attachment/img/3/eventloop-eventloopgroup-channel.png)

- EventLoopGroup包含一个或多个EventLoop,但实际上EventLoopGroup是EventLoop的父接口

![panel](attachment/img/3/eventloop-eventloopgroup.png)

## BootStrap
BootStrap用于启动,配置Netty.client使用*io.netty.bootstrap.Bootstrap*, server端使用"io.netty.bootstrap.ServerBootstrap"

*Bootstrap*和*ServerBootstrap*区别在于:

|    &nbsp; |  Bootstrap    |  ServerBootstrap    |
| :---------- | :----------: | :----------: |
| 对谁负责 | client(连接远程server) | server(绑定本地IP,Port) |
| EventLoopGroup数量 | 1 | 2(一个负责*accept*连接建立,另一个负责IO事件处理)|

## ChannelHandler和数据流
- ChannelHandler有序的放在ChannelPipeline中,其有两个子类:*ChannelInboundHandler*和*ChannelOutboundHandler*
- ChannelOutboundHandler负责数据流从应用传向远端的IO事件流,ChannelInBoundHandler负责从远端到应用的IO事件流
- ChannelInboundHandler按在ChannelPipeline中的顺序触发, ChannelOutbound按在ChannelPipeline中的反向顺序触发

![panel](attachment/img/3/inboundchannelhandler-outboundchannelhandler.png)

## Encoder,Decoder
编码器(*Encoder*)和解码器(*Decoder*)实际上可看为ChannelOutboundHandler和ChannelInboundHandler.
Encoder负责将Java对象转换为字节流, 而Decoder负责将字节流转换为Java对象
