# 分享服务
## 创建分享
### 接口描述
接口 URL: `/api/share/create`

请求方法： `POST`

编码方式： `application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| name | 是 | String | 文件名 |
| path | 是 | String | 文件所在目录 |
| password | 否 | String | 分享密码，不含该参数为公开分享 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| shareURL | String | 分享链接 |

## 获取分享列表
### 接口描述
接口 URL: `/api/share/list`

请求方法： `GET`

### 请求参数
无

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| count | Integer | 分享总数 |
| shares | [[ShareObj]](#ShareObj) | 分享列表 |

#### ShareObj
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| UUID | String | 分享 UUID |
| name | String | 文件名 |
| time | String | 分享时间戳 |
| password | String | 分享密码 |
| link | String | 分享链接后缀 |

## 取消分享
### 接口描述
接口 URL: `/api/share/cancel`

请求方法： `POST`

编码方式： `application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| UUID | 是 | String | 分享 UUID |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 恒为 `true` |
