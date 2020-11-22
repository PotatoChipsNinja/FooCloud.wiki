# 错误代码
错误信息、错误码以及响应的 HTTP 状态码如下表：
| 错误码 | 错误信息 | 适用范围 | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: | :--: |
| 101 | Authentication Failure | 除 `/login` 和 `/register` 外所有 | 鉴权失败，携带错误 token 或 token 过期 | `401 Unauthorized` |
| 102 | Wrong API URL | 全局 | 没有找到该 API | `404 Not Found` |
| 103 | Parameter Error | 全局 | 缺少必要参数 | `400 Bad Request` |
| 104 | Internal Error | 全局 | 内部错误 | `500 Internal Server Error` |
| 201 | Username Not Exist | `/login` | 不存在该用户 | `403 Forbidden` |
| 202 | Wrong Password | `/login` | 密码错误 | `403 Forbidden` |
| 301 | Illegal Username | `/register` | 非法用户名，用户名须在 5-20 个字符之间 | `403 Forbidden` |
| 302 | Illegal Password | `/register` | 非法密码，密码须在 8-32 个字符之间 | `403 Forbidden` |
| 303 | Occupied Username | `/register` | 用户名已被占用 | `403 Forbidden` |
| 401 | Directory Not Exist | `/directory`, `/createDir` | 不存在该目录 | `403 Forbidden` |
