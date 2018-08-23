## 遇到的问题
在发送http请求之后，产生大量的连接，耗尽服务器句柄

## 可能原因
- 发送http请求之后没有 close body
- go http 在请求服务器不存在（404）时不会自动关闭连接

## 分析
1. HTTP body 在被正常读取完整之后会自动关闭，但是如果没有读取完就不会
https://www.jianshu.com/p/407fada3cc9d（[golang]为什么Response.Body需要被关闭）

## go http 读写过程实现学习
### http transfer chunked 问题go 1.8版本前
https://github.com/golang/go/issues/18257#event-887643239
http transfer 在get请求的body为空但是不是nil时，会设置Transfer-Encoding: chunked，造成服务器死等后续分片
解决方式是在transfer.go 中新增shouldSendChunkedRequestBody函数

### 

## 需要进一步研究的问题
- go http 在哪些时候会自动关闭连接、哪些时候不会

## 参考资料
http rfc 2616 ： https://tools.ietf.org/html/rfc2616#page-39
 section 4.4 ：

