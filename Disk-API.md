# 文件服务
## 获取目录信息
### 接口描述
接口 URL: `/api/disk/directory`

请求方法： `GET`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| path | 是 | String | 请求目录路径，根目录为 `/` |
| sort | 否 | Integer | 排序方式，`0` 为按名称升序，`1` 为按名称降序，`2` 为按时间升序，`3` 为按时间降序，默认值为 `0` |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| fileNum | Integer | 文件数量 |
| dirNum | Integer | 目录数量 |
| items | [[ItemObj]](#ItemObj) | 项目列表 |

#### ItemObj
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| name | String | 项目名 |
| type | String | 项目类型，值为 `"dir"` 或 `"file"` |
| path | String | 项目路径 |
| size | Integer | 文件大小，单位为字节。目录此属性值为 `0` |
| time | Integer | 修改时间，为 Unix 时间戳（自 1970 年 1 月 1 日以来的毫秒数） |

## 创建目录
### 接口描述
接口 URL: `/api/disk/createDir`

请求方法： `POST`

编码方式： `application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| name | 是 | String | 目录名 |
| path | 是 | String | 新目录的父级路径 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 上传文件
### 接口描述
接口 URL: `/api/disk/upload`

请求方法： `POST`

编码方式： `multipart/form-data`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| name | 是 | String | 文件名 |
| path | 是 | String | 文件目录 |
| file | 是 | File | 文件 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 下载文件
### 接口描述
接口 URL: `/api/disk/download`

请求方法： `GET`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| name | 是 | String | 文件名 |
| path | 是 | String | 文件目录 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 移动项目
### 接口描述
接口 URL: `/api/disk/move`

请求方法： `POST`

编码方式： `application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| name | 是 | String | 项目名 |
| type | 是 | String | 项目类型，值为 `"dir"` 或 `"file"` |
| path | 是 | String | 项目路径 |
| target | 是 | String | 目标路径 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |

## 删除项目
### 接口描述
接口 URL: `/api/disk/remove`

请求方法： `POST`

编码方式： `application/x-www-form-urlencoded`

### 请求参数
| 参数名称 | 必选 | 类型 | 说明 |
| :--: | :--: | :--: | :--: |
| name | 是 | String | 项目名 |
| type | 是 | String | 项目类型，值为 `"dir"` 或 `"file"` |
| path | 是 | String | 项目路径 |

### 正确情况返回
| 属性 | 类型 | 说明 |
| :--: | :--: | :--: |
| success | Boolean | 值恒为 `true` |
