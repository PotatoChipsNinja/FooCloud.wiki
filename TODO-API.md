# 待办事项服务
## 添加待办事项
### 接口描述
接口 URL：`/api/todo/add`

请求方法：`POST`

编码方式：`application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| content | 是 | String | 待办事项内容 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 获取待办事项列表
### 接口描述
接口 URL：`/api/todo/list`

请求方法：`GET`

### 请求参数
无

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| count | Integer | 待办事项数量 |
| items | [[TodoObj]](#TodoObj) | 待办事项列表 |

#### TodoObj
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| UUID | String | 待办事项 UUID |
| content | String | 待办事项内容 |
| time | Integer | 时间戳 |
| finished | Boolean | 完成状态 |

## 切换待办事项完成状态
### 接口描述
接口 URL：`/api/todo/switch`

请求方法：`POST`

编码方式：`application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| UUID | 是 | String | 待办事项 UUID |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 删除待办事项
### 接口描述
接口 URL：`/api/todo/delete`

请求方法：`POST`

编码方式：`application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| UUID | 是 | String | 待办事项 UUID |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |