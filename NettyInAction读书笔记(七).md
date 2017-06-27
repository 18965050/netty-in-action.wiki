---
- Codec
- Decoder
- Encoder

---

## Codec
codec有:
- Encoder: 编码器. 将数据从消息(*message*)转换为字节流(*bytes*).Encoder实现一般为Outbound ChannelHandler
- Decoder: 解码器. 将数据从字节流(*bytes*)转换为消息(*message*).Decoder实现一般为Inbound ChannelHandler

Encoder和Decoder也可放在一起, 形成Codec.Netty中提供的Codec有:
- byte-to-message decoding and encoding: 实际相当于ByteToMessageDecoder+MessageToByteEncoder
![panel](attachment/img/7/ByteToMessageCodec-method.png)

- message-to-message decoding and encoding: 实际相当于MessageToMessageDecoder+MessageToMessageEncoder
![panel](attachment/img/7/MessageToMessageCodec-method.png)

## Decoder
Netty提供的Decoder分为三类:
- bytes to message Decoder
- message to message Decoder
- message to bytes Decoder (<font color="red">这个实际存在吗? Netty源码中未找到</font>)

### ByteToMessageDecoder
ByteToMessageDecoder用于将bytes转换为message.
![panel](attachment/img/7/ByteToMessageDecoder-method.png)
[ByteToMessageDecoder方法]

### ReplayingDecoder
ReplayingDecoder是一种特殊的ByteToMessageDecoder,免去了数据解码过程中的ByteBuf可读数据判断.当可读数据不满足解码要求时,会抛出一个信号(*signal*), 框架捕获到此信号会终止解码
但其使用也有一些缺陷:
- 不是所有ByteBuf的操作都支持.不支持的操作会抛出*UnreplayableOperationException*异常
- 大多数情况下, ByteBuf.readableBytes()返回的不是实际期望的值

### MessageToMessageDecoder
MessageToMessageDecoder用于消息转换
![panel](attachment/img/7/MessageToMessageDecoder-method.png)
[ByteToMessageDecoder方法]

## Encoder
Netty提供的Encoder分为两类:
- message to message Encoder
- message to bytes Encoder

### MessageToByteEncoder
![panel](attachment/img/7/MessageToByteEecoder-method.png)

### MessageToMessageEncoder
![panel](attachment/img/7/MessageToMessageEecoder-method.png)

## CombinedChannelDuplexHandler
使用Codec会降低单独使用Encoder和Decoder的灵活性, 这可以通过使用*CombinedChannelDuplexHandler*来解决此问题
