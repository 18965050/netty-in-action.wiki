---
- Securing Netty applications with SSL/TLS
- Building Netty HTTP/HTTPS applications
- Handling idle connections and timeouts
- Decoding delimiter- and length-based protocols
- Writing big data
- Serializing data

---

## 使用Netty SSL/TLS
- SSLHandler


![panel](attachment/img/8/sslhandler.png)

一般情况下, SSLHandler放在ChannelPipeLine的第一个, 这是由于其承担编码(*encode encrypt*)加密和解码解密(*decode decrpyt*)的工作

SSLHandler的一些方法介绍:
![panel](attachment/img/8/sslhandler-method.png)

## Netty HTTP/HTTPS

### FullHTTpRequest
![panel](attachment/img/8/FullHTTPRequest.png)

### FullHTTPResponse
![panel](attachment/img/8/FullHTTPResponse.png)

### Encoder和Decoder
![panel](attachment/img/8/http-encoder-decoder.png)

### 消息分片合并
从上图可以看出, Http Request和Http Response由多个内容(*content*)组成, 因此对于请求和响应的处理涉及到内容分片合并的问题.这可以通过HttpObjectAggregator轻松解决

### 压缩
HttpContentCompressor 和 HttpContentDeCompressor

### HTTPS
借由SSLHandler和HTTPServerCodec或HTTPClientCodec相结合,实现HTTPS

### WebSocket
WebSocket可实现HTTP的双向通信. 这部分略

## SPDY
SPDY作为HTTP协议的下一个版本, 目前还没有完全实现规范. 这部分内容略

## 空闲连接(*idle connect*)和超时(*timeout*)处理
空闲连接是一个非常重要的概念, 一般用来做"心跳"(*heartbeat*)检测

Netty中提供的空闲连接和超时处理有:
![panel](attachment/img/8/idle-connect-timeout-channelhandler.png)

## 基于分隔符(*delimiter*)或长度(*length*)的协议处理器
有时候我们处理的协议会通过某种分隔符来分隔协议内容. Netty针对这种情况提供了基于分隔符或长度的协议处理器, 方便我们的处理.
基于分隔符的处理器有:
![panel](attachment/img/8/delimiter-channelhandler.png)

基于长度的处理器有:
![panel](attachment/img/8/length-channelhandler.png)

## 大数据写
大数据写对于异步通信框架是一个处理难点, 问题在于
- 网络阻塞时需要停止写
- 数据缓冲可能大量占用内存,导致内存溢出(*OutofMemoryError*)

Netty中提供了零拷贝(*zero-memory-copy*)技术,将数据从网络直接拷贝至内核中, 不通过用户空间中转. 当然, 底层需要操作系统支持

如果是直接传送整个文件, 可使用FileRegion
如果是大块数据, 而并非整个文件, 可使用ChunkedWriteHandler结合ChunkedInput的各种实现:
![panel](attachment/img/8/chuckedinput-implement.png)


## 数据序列化
Netty中提供了几种不同的序列化编解码器. 包括:
![panel](attachment/img/8/jdk-serializer.png)
[JDK序列化/反序列化器]

![panel](attachment/img/8/jboss-serializer.png)
[JBoss序列化/反序列化器. 速度大概是JDK序列化/反序列化器的3倍, 且压缩率更高]

![panel](attachment/img/8/proobut-serializer.png)
[Protobuf序列化/反序列化器. 可使用不同语言]


