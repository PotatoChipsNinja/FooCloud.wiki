# API 文档
## 鉴权机制
- 服务端使用 JSON Web Token (JWT) 标准和 RSA with SHA-256 非对称加密算法对接收的 API 请求进行鉴权
- **登录**、**注册**、**分享服务** 相关 API 允许匿名请求
- 用户向服务端发送不可匿名请求的 API 请求时，均需在请求头的 `Authorization` 属性中加入登录时由服务端颁发的 `token`，携带格式为 `Authorization: Bearer <token>`
- `token` 的过期时间为 **30 分钟**
- 当收到过期的或伪造的 `token` 时，服务端将返回鉴权失败的错误信息，用户需重新登录

## 响应格式
对于所有的请求，响应格式都是一个 JSON 对象

一个请求是否成功是由 HTTP 状态码标明的。一个 `200` 的状态码表示成功，而 `4XX` 或 `500` 表示请求失败。当一个请求失败时响应的主体仍然是一个 JSON 对象，包含 `code`（错误码） 和 `error`（错误信息） 这两个字段。例如，若尝试登录一个不存在的账号将会得到一个 `403` 响应，内容如下：
``` json
{
  "error": "Username Not Exist",
  "code": 201
}
```

错误代码详解请见 [错误代码](https://github.com/PotatoChipsNinja/FooCloud/wiki/Error-Code) 章节
