# 错误代码
## 通用错误 (1XX)
| 错误码 | 错误信息 | 适用 API | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: | :--: |
| 101 | Authentication Failure | 除 `/login` 和 `/register` 外所有 | 鉴权失败，携带错误 token 或 token 过期 | `401 Unauthorized` |
| 102 | Wrong API URL | 全局 | 没有找到该 API | `404 Not Found` |
| 103 | Parameter Error | 全局 | 缺少必要参数 | `400 Bad Request` |
| 104 | Internal Error | 全局 | 内部错误 | `500 Internal Server Error` |

## 用户服务接口错误 (2XX)
| 错误码 | 错误信息 | 适用 API | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: | :--: |
| 201 | Username Not Exist | `/login` | 不存在该用户 | `403 Forbidden` |
| 202 | Wrong Password | `/login` | 密码错误 | `403 Forbidden` |
| 203 | Illegal Username | `/register` | 非法用户名，用户名须在 5-20 个字符之间 | `403 Forbidden` |
| 204 | Illegal Password | `/register` | 非法密码，密码须在 8-32 个字符之间 | `403 Forbidden` |
| 205 | Occupied Username | `/register` | 用户名已被占用 | `403 Forbidden` |

## 文件服务接口错误 (3XX)
| 错误码 | 错误信息 | 适用 API | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: | :--: |
| 301 | Directory Not Exist | `/directory`, `/createDir`, `/upload`, `/download` | 目录不存在 | `403 Forbidden` |
| 302 | Directory Already Exist | `/createDir` | 目录已经存在 | `403 Forbidden` |
| 303 | File Already Exist | `/upload` | 文件已经存在 | `403 Forbidden` |
| 304 | File Not Exist | `/download` | 文件不存在 | `403 Forbidden` |

## 备忘录服务接口错误 (4XX)
| 错误码 | 错误信息 | 适用 API | 说明 | HTTP 状态码 |
| :--: | :--: | :--: | :--: | :--: |
| 401 | Note Not Exist | `/getNotes`, `/editNote`, `/deleteNote` | 便签不存在 | `403 Forbidden` |