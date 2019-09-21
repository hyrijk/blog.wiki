# 跨域
[跨域资源详解](http://www.ruanyifeng.com/blog/2016/04/cors.html)

可通过 headers 里面的 `Origin` 字段判断跨域请求来自哪个源（协议 + 域名 + 端口）

## OPTIONS 请求
非简单请求才会发起 `OPTIONS` 请求

### 简单请求（simple request）

> 1. 请求方法是以下三种方法之一： 
> - HEAD
> - GET
> - POST 
> 2. HTTP的头信息不超出以下几种字段：
> - Accept
> - Accept-Language
> - Content-Language
> - Last-Event-ID
> - Content-Type：只限于三个值application/x-www-form-urlencoded、multipart/form-data、text/plain

### 非简单请求（not-so-simple request）
比如请求方法是`PUT`或`DELETE`，或者`Content-Type`字段的类型是`application/json`

# HTTPS
## CA证书
CA 是 Certificate Authority的缩写，也叫“证书授权中心”

服务器发送证书（包含了公钥） --》客户端用CA公钥验证校验签名，防止公钥中途被替换（签名是CA私钥加密的，不能伪造，CA 公钥已内置在浏览器中）

先用非对称加密协商对话密钥，然后使用对称加密加密会话：
- 服务端非对称秘钥只有一对，服务端下发的消息可能被拥有公钥的人窃听
- 非对称秘钥运算量大，消耗服务端和客户端资源