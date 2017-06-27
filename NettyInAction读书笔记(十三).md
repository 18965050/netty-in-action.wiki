---
- EventLoop
- 从EventLoop中注册和取消注册
- Using old Socket and Channels with Netty

---

## Register和Deregister
- 通过EventLoopGroup.register()方法将channel注册到EventLoop中
- 通过Channel.deregister()将channel从EventLoop中解除
- 注意此两个方法返回的是ChannelFuture对象,也就是说是异步的. 如果需要同步阻塞. 可以:
	- 调用ChannelFuture.sync()方法使其变为同步
	- 调用ChannelFuture.addListener()添加ChannelFutureListener监听器,来处理register或deregister完成的情况

## 挂起IO操作
有时候,我们需要挂起某些channel为了资源释放, 网络稳定等.在这种情况下, 数据的完整性并不是考虑的重点. 这可以通过上述channel deregister和reregister来实现:
![suspend-io-process](attachment/img/13/suspend-io-process.png)

## 移植Channel到另一个EventLoop上
这种情况多发生于:
- 想将Channel从一个忙(*busy*)的EventLoop移植到闲(*idle*)的EventLoop
- 想结束某个EventLoop进行资源释放, 但又想保存Channel存活
- 将某个Channel移植到优先级低或高的EventLoop上
- 
![migrate-channel](attachment/img/13/migrate-channel.png)
