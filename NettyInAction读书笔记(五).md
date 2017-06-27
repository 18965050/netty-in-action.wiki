---
- ByteBuf
- ByteBufHolder
- ByteBufAllocator

---

## Buffer API
Netty Buffer API具有如下优点:
- 可定义自己的Buffer类型(JDK中的ByteBuffer构造器是包私有的)
- 内建的composite buffer 类型可实现零拷贝
- 可按需扩展
- 读写转换不需要调用flip()方法
- 隔离的读/写索引(*index*),这也是上个优点的原因
- 方法链式调用
- 引用计数
- Buffer池管理

## ByteBuf (byte数据的容器)
- ByteBuf有两个index: read index和write index.往ByteBuf写数据, write index位置往后增长
- 读数据时, read index位置往后增长, 直到write index位置. 此时再读会触发*IndexOutOfBoundsException*异常
- ByteBuf中某些以*set*或*get*开头的方法并不实际移动读写index,只操作byte数据的所在的位置
- ByteBuf有最大容量,默认为*Integer.MAX_VALUE*.超过会抛出异常

### ByteBuf的不同类型
- Heap Buffer(*PooledHeapByteBuf,UnpooledHeapByteBuf*): 通过*ByteBuf.hasArray()*方法来判断是否为堆Buffer
- Direct Buffer(*PooledDirectByteBuf,UnpooledDirectByteBuf*):直接内存访问, 并不访问内存堆.因此在内存分配方面需要特别注意(要保留足够大的内存供直接内存访问). 当*ByteBuf.hasArray()*为false时表示direct buffer. 
  direct buffer缺点在于内存分配和释放资源消耗高(这也是Netty提供Buffer池的原因).另一个缺点在于当和其他代码交互时,可能需要从direct buffer拷贝一份到heap buffer 
- Composite Buffer(*CompositeByteBuf*):组合buffer可被看做Buffer集合(*List*).里面既可能有Heap Buffer,也可能有Direct Buffer, 因此*hasArray()*方法在内部buffer数&gt;1情况下返回false
  Composite Buffer是Netty特有的Buffer,JDK只能通过ByteBuffer数组的方式来实现

## ByteBuf字节操作
- 随机访问index:ByteBuf.getByte(index)
- 顺序访问index
- Discardable bytes: 指的是已被读取过(*注意:只能是通过read开头的方法,get开头的不会修改read index *). 可通过*discardReadBytes()*方法回收(回收后, readIndex变为0, write index变小). 说明示意图如下:
  ![panel](attachment/img/5/discard-before.png)

  ![panel](attachment/img/5/discard-after.png)

### 可读判断
read index默认从0开始.如果读操作方法参数有ByteBuf且没有指明目标index,则write index也会变大.若read index没有可读的内容, 会抛出*IndexOutOfBoundException*异常
```
// Iterates the readable bytes of a buffer.
ByteBuf buffer = ...;
while (buffer.readable()) {
	System.out.println(buffer.readByte());
}
```

### 可写判断
read index默认从0开始.如果写操作方法参数有ByteBuf且没有指明源index,则read index也会变大.若write index超出buffer容量,会抛出*IndexOutOfBoundException*异常
```
// Fills the writable bytes of a buffer with random integers.
ByteBuf buffer = ...;
while (buffer.writableBytes() >= 4) {
	buffer.writeInt(random.nextInt());
}
```

### 清除index
调用 *ByteBuf.clear()* 方法会将read和write index都重置(变成0).注意:buffer内容并不会清除或修改.这点和JDK中的ByteBuffer.clear()实现不一样
调用*ByteBuf.discardReadBytes*会将可读内容从read index为0开始拷贝重置(见上图描述).因此*clear()*方法的成本很低

### Search操作
*ByteBuf.indexOf()*和*ByteBuf.bytesBefore()*

### 标记和重置
*ByteBuf.readerIndex(int)*和*ByteBuf.writerIndex(int)*. 注意: 无效位置会引发*IndexOutOfBoundException*异常

### 分流
*ByteBuf.duplicate(), slice(), slice(int, int),readOnly(),order(ByteOrder)*

### 读/写操作
注意 *get/set* 开头的方法和 *read/write* 开头方法的区别(*get/set* 并不修改index位置, 而 *read/write* 修改index位置)

## ByteBufHolder
ByteBufHolder用于持有(*hold*)其内部的ByteBuf实例

## 其他工具类
### ByteBufAllocator
用于ByteBuf分配,是其工厂类
ByteBufAllocator有两个子类: *PooledByteBufAllocator*(使用Buffer池, 可复用ByteBuf) 和 *UnpooledByteBufAllocator*(不使用Buffer池.每次都创建新的ByteBuf).
Netty内部默认使用*PooledByteBufAllocator*创建ByteBuf, 但可通过*ChannelConfig*来修改

### Unpooled
Unpooled内部都是静态方法,非常方便ByteBuf的创建(不像ByteBufAllocator,必须要获得其句柄,才能创建ByteBuf).

### ByteBufUtil
ByteBuf操作的工具类(上述两个都是ByteBuf的工厂类).
