---
- Netty架构
- 为什么使用NIO
- Blocking vs Non-Blocking
- JDK NIO实现的问题和Netty的解决方案

---

## Netty架构

![panel](attachment/img/1/architecture.png)

## 异步设计
寻常异常设计的两种方式:
- Callback方式
- 使用*java.util.concurrent.Future*

## JVM中的Blocking和Non-Blocking IO
### Blocking-IO
**问题**
1. 创建的线程数受限
2. 使用使用线程池,复用线程等问题需要自己实现

![panel](attachment/img/1/blocking-io.png)

### Non-Blocking-IO
#### ByteBuffer
ByteBuffer是Java NIO的基础.ByteBuffer能在堆(*heap*)上分配,也可直接分配
对ByteBuffer的常用操作包括:
- Channel读取/写入ByteBuffer
- ByteBuffer.flip(): 读写转换
- ByteBuffer.clear():清空
- ByteBuffer.compact(): 只清空已读部分

#### 使用NIO Selector
NIO单个selector可对应多个连接, 有效缓解Blocking-IO一个连接一个线程的压力.使用步骤:
- 创建一个或多个可被channel(或socket)注册的selector
- 注册channel事件,包括
	1. OP_ACCEPT:socket accept操作
	2. OP_CONNECT: socket connect操作
	3. OP_READ: 读操作
	4. OP_WRITE: 写操作
-  调用Seletor.select(),阻塞直到注册事件发生
-  通过SelectionKey获取注册的事件和Channel, 进行后续操作

![panel](attachment/img/1/non-blocking-io.png)

#### NIO.2
NIO.2相比于NIO,提供了*CompletionHandler*处理器(和Netty处理方式比较接近).

## NIO的问题和Netty的解决方案
- 跨平台和兼容性问题
- NIO.2只能用于JDK7, 且目前只提供TCP的支持, 没有UDP支持
- JDK没有提供ByteBuffer数组包装的实例. 且ByteBuffer构造器是私有的,不支持继承扩展
- 从*ScatteringByteChannel*分散(*scatter*)读到ByteBuffer/从ByteBuffer集中(*gather*)写到*GatheringByteChannel*在JDK的早期版本可能存在内存泄露的问题
- 臭名昭著的epoll问题.由于可能会返回无效状态,从而导致代码可能会陷入无限死循环.比如如下的代码:
	```
	while (true) {
		int selected = selector.select(); #1
		Set<SelectedKeys> readyKeys = selector.selectedKeys();
		Iterator iterator = readyKeys.iterator(); #2
		while (iterator.hasNext()) { #3
		...
		... #4
		}
	}
	```

	`#1`和`#2`可能获取0和空迭代器,导致代码变为无限循环,空消耗CPU:

	```
	while (true) {
		...
	}
	``` 
	