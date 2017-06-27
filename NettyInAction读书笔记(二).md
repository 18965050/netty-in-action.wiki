## Netty Server编写
- 创建 *ServerBootstrap* 来启动server并绑定IP
- 创建 *NioEventLoopGroup* 来处理事件流程, 比如 *accept,read,write* 等
- 实现 *ChannelHandler* 进行IO事件处理
- 调用 *ServerBootstrap.bind()* 

## Netty Client编写
- 创建 *Bootstrap* 来启动client并连接server
- 创建 *NioEventLoopGroup* 来处理事件流程
- 实现 *ChannelHandler* 进行IO事件处理
- 调用 *Bootstrap.connect()*
