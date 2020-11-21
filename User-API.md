# 用户操作接口
## 注册
### 接口描述
接口 URL: `/api/user/register`

请求方法： `POST`

编码方式： `application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| username | 是 | String | 用户名，5-20 个字符之间 |
| password | 是 | String | 密码，8-32 个字符之间 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 登录
### 接口描述
接口 URL: `/api/user/login`

请求方法： `POST`

编码方式： `application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| username | 是 | String | 用户名 |
| password | 是 | String | 密码 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| token | String | 用户 token，后续请求 API 时携带 |
