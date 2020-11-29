# 备忘录服务
## 创建便签
### 接口描述
接口 URL：`/api/memo/createNote`

请求方法：`POST`

编码方式：`application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| title | 是 | String | 便签标题 |
| content | 否 | String | 便签内容 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 获取备忘录信息
### 接口描述
接口 URL：`/api/memo/getNotes`

请求方法：`GET`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| sort | 否 | Integer | 排序方式，`0` 为按时间降序，`1` 为按时间升序，默认值为 `0` |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| noteNum | Integer | 便签数量 |
| notes | [[NoteObj]](#NoteObj) | 便签列表 |

#### NoteObj
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| title | String | 便签标题 |
| content | String | 便签内容 |
| time | Integer | 修改时间，为 Unix 时间戳（自 1970 年 1 月 1 日以来的毫秒数） |
| uuid | String | 通用唯一识别码，标识每一条便签 |

## 修改便签
### 接口描述
接口 URL：`/api/memo/editNote`

请求方法：`POST`

编码方式：`application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| uuid | 是 | String | 通用唯一识别码，标识每一条便签 |
| title | 是 | String | 修改后的便签标题 |
| content | 是 | String | 修改后的便签内容 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 删除便签
### 接口描述
接口 URL：`/api/memo/deleteNote`

请求方法：`POST`

编码方式：`application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| uuid | 是 | String | 通用唯一识别码，标识每一条便签 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |