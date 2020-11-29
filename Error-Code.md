# 错误代码
## 通用错误 (1XX)
| 错误码 | 错误信息 | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: |
| 101 | Authentication Failure | 鉴权失败，携带错误 token 或 token 过期 | `401 Unauthorized` |
| 102 | Wrong API URL | 没有找到该 API | `404 Not Found` |
| 103 | Parameter Error | 缺少必要参数 | `400 Bad Request` |
| 104 | Internal Error | 内部错误 | `500 Internal Server Error` |

## 用户服务接口错误 (2XX)
| 错误码 | 错误信息 | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: |
| 201 | Username Not Exist | 不存在该用户 | `403 Forbidden` |
| 202 | Wrong Password | 密码错误 | `403 Forbidden` |
| 203 | Illegal Username | 非法用户名，用户名须在 5-20 个字符之间 | `403 Forbidden` |
| 204 | Illegal Password | 非法密码，密码须在 8-32 个字符之间 | `403 Forbidden` |
| 205 | Occupied Username | 用户名已被占用 | `403 Forbidden` |

## 文件和分享服务接口错误 (3XX)
| 错误码 | 错误信息 | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: |
| 301 | Directory Not Exist | 目录不存在 | `403 Forbidden` |
| 302 | Directory Already Exist | 目录已经存在 | `403 Forbidden` |
| 303 | File Already Exist | 文件已经存在 | `403 Forbidden` |
| 304 | File Not Exist | 文件不存在 | `403 Forbidden` |
| 305 | Share Not Exist | 分享不存在 | `403 Forbidden` |
| 306 | Wrong Share Password | 分享密码错误 | `403 Forbidden` |

## 备忘录服务接口错误 (4XX)
| 错误码 | 错误信息 | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: |
| 401 | Note Not Exist | 便签不存在 | `403 Forbidden` |

## 待办事项服务接口错误 (5XX)
| 错误码 | 错误信息 | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: |
| 501 | TODO Not Exist | 待办事项不存在 | `403 Forbidden` |