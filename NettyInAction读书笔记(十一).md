---
- UDP概念
- ChannelHandler, Decoder and Encoder
- 实例

---

## UDP
- UDP是无连接的,不存在TCP连接建立的三次握手
- UDP网络传输是不可靠的(*fire and forget*)
- 由于上述原因, UDP传输比TCP快很多

UDP通信方式更多的是像订阅/发布(*pub/sub*)模式. 由于对注册者没有限制, 因此要求UDP通信一般用于安全的网络环境中
![panel](attachment/img/11/udp-application-layout.png)
