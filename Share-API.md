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
| time | Integer | 分享时间戳 |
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

## 获取分享信息
### 接口描述
接口 URL: `/api/share/getInfo`

请求方法： `GET`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| link | 是 | String | 分享链接后缀 |
| password | 否 | String | 分享密码，公开分享不需要该参数 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| UUID | String | 分享 UUID |
| username | String | 分享者用户名 |
| name | String | 文件名 |
| size | Integer | 文件大小 |
| time | Integer | 分享时间戳 |

## 下载分享文件
### 接口描述
接口 URL: `/api/share/download`

请求方法： `GET`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| UUID | 是 | String | 分享 UUID |
| password | 否 | String | 分享密码，公开分享不需要该参数 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| url | String | 临时下载 URL，有效期 5 分钟 |
