---
- ChannelPipeline
- ChannelHandlerContext
- ChannelHandler
- Inbound VS Outbound

---

## ChannelPipeline
- ChannelPipeline是ChannelHandler的容器.
- 当实例化一个Channel的时候,一个新的ChannelPipeline就会随之生成并绑定到此Channel上. 
- Channel再其生命周期内既不能绑定其他ChannelPipeline,也不能解绑定已绑定的ChannelPipeline
- 在ChannelPipeline内, Inbound Channel按从头到尾的顺序触发,Outbound Channel按从尾到头的顺序触发
- ChannelPipeline可动态的增/删/改其中的ChannelHandler
- ChannelPipeline很多操作ChannelHandler的方法存在重载(*overload*)方法:多了个参数*EventExecutorGroup*. 这是由于ChannelHandler业务处理不能太耗时或阻塞, 否则会影响整体IO流程. 但这种情况又是存在的, 这样通过*EventExecutorGroup* 可将ChannelHandler移至业务线程中处理

### 操作ChannelHandler的方法
![panel](attachment/img/6/channelpipeline-op-channelhandler.png)

### 获取对象操作
![panel](attachment/img/6/channelpipeline-op-get.png)

### 触发Inbound ChannelHandler的操作
![panel](attachment/img/6/channelpipeline-trigger-inboundchannelhandler-1.png)
![panel](attachment/img/6/channelpipeline-trigger-inboundchannelhandler-2.png)

### 触发Outbound ChannelHandler的操作
![panel](attachment/img/6/channelpipeline-trigger-outboundchannelhandler.png)

## ChannelHandlerContext
- 每当一个ChannelHandler添加进ChannelPipeline中, 一个新的ChannelHandlerContext就会被绑定到此ChannelHadler之中
- ChannelHandllerContext中有很多方法和Channel或ChannelPipeline是类似的.区别在于: **ChannelHandlerContext中的方法只会从当前ChannelHandler开始触发, 而Channel或ChannelPipeline则从头开发触发**
  图示如下:
  ![panel](attachment/img/6/event-from-channel-or-channelpipeline.png)

  ![panel](attachment/img/6/event-from-channelhandlercontext.png)

- Channel,ChannelPipeline,ChannelHandler,ChannelHandlerContext关系

![panel](attachment/img/6/channel-channepipeline-channelhandler-channelhandlercontext.png)

- ChannelHandler可被多个ChannelHandlerContext共享, 这通过添加@Sharable注解实现. 如果ChannelHandler没有添加@Sharable注解, 则不能被添加到多个ChannelPipeline中, 否则或抛出异常. **共享的ChannelHandler特别需要注意必须是无状态的(*stateless*)**

## Channel生命周期状态
![panel](attachment/img/6/channel-life-state.png)

## ChannelHandler
ChannelHandler的两种数据处理类型

|  类型      |  描述    |
| :---------- | :----------: |
| Inbound Handler | 处理入境(接收)的数据和状态变化 | 
| Outbound Handler | 处理出境(发送)的数据和状态变化 | 

ChannelHandler方法:
![panel](attachment/img/6/channelhandler-method.png)

### Inbound Handler
- Inbound Handler方法:
  ![panel](attachment/img/6/inbound-channelhandler-method.png)
- 使用Inbound Handler有一个地方需要注意: **channelRead()方法需负责资源的释放.尤其是Netty使用Buffer池来管理ByteBuf. 忘记了会造成内存泄露. 或可以考虑使用SimpleChannelInboundHandler,其内部已经包含了资源释放的代码 ** 
- *ChannelInitializer*是一个特殊的ChannelInboundHandler,其用于将ChannelHandler注册到ChannelPipeline中,并在ChannelPipeline删除自身

### Outbound Handler
- Outbound Handler方法:
  ![panel](attachment/img/6/outbound-channelhandler-method.png)
- 和Inbound Handler需要注意的地方一样,在调用*write()*方法时也别忘了手动资源释放
  

