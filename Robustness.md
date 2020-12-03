# 健壮性
## 服务端异常处理
对于可能出现错误的操作（如文件读写、数据库操作等），若为同步操作，则使用 `try` `catch` 语句捕捉异常，若为异步操作，则在回调函数中判断是否出现错误。

当出现异常后，若为致命错误，则在调用日志产生器时传入回调函数，函数内容为退出程序，目的是确保错误日志写入日志文件后再退出程序。

例如，在入口程序 `app.js` 中的连接数据库部分代码如下：
``` js
db.connect((err) => {
  if (err) {
    // 数据库连接失败
    logger('Failed to connect to datebase!', true, () => {
      process.exit(1)
    })
  }

  // 继续执行后续代码...
})
```
主程序通过回调函数监听连接错误，若连接失败则调用 `logger` 并传入退出的回调函数。

<img src="assets/connectErr.png" width="60%" alt="数据库连接错误" align=center />

## API 错误处理
对于处理 API 请求中可能出现的错误，FooCloud 设计了一套完整的 API 错误编码，以确保所有 API 都能正常得到响应。

一个请求是否成功是由 HTTP 状态码标明的。一个 `200` 的状态码表示成功，而 `4XX` 或 `500` 表示请求失败。当一个请求失败时响应的主体仍然是一个 JSON 对象，包含 `code`（错误码） 和 `error`（错误信息） 这两个字段。例如，若尝试登录一个不存在的账号将会得到一个 `403` 响应，内容如下：
``` json
{
  "error": "Username Not Exist",
  "code": 201
}
```

错误代码详解请见 [错误代码](https://github.com/PotatoChipsNinja/FooCloud/wiki/Error-Code) 章节。

## 前端请求错误处理
由于程序采用前后端分离的架构，因此前端需要通过 AJAX 异步从 API 获取数据，当 API 请求返回错误响应时，需要做出恰当的处理并以可视化的方式反馈给用户。

例如，当登陆时输入了不存在的用户名时，页面会给出错误提示：
![用户名不存在](assets/loginErr.png)