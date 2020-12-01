# 数据库模块
> modules/db/

数据库模块负责对 MongoDB 数据库进行操作。为了提高程序的 **扩展性** 和 **可维护性**，FooCloud 的每一项服务的数据库操作都作为一个独立的模块，例如数据库的连接和断开位于 **基础模块** `modules/db/base.js`，文件服务所需的相关数据库操作位于 **文件模块** `modules/db/disk.js`，备忘录服务所需的相关数据库操作位于 **备忘录模块** `modules/db/memo.js`，等等。

为了适应不同服务内容的需求，对于每一个数据库模块，可以使用一个或多个 **独立** 的集合（collection）对数据进行存储和管理。以文件模块为例，使用 `directory` 集合存储每个用户的文件信息：
  - 每条记录包含三个属性：用户名 `username`、目录 `directory`和目录包含的子项 `items`
  - `items` 为一个数组，每个元素包含项目名 `name`、类型（目录或文件）`type`、路径 `path`、存储文件名（仅类型为文件时有效）`realName`、文件大小（仅类型为文件时有效）`size` 和时间戳 `time`

例如，对于含有以下目录结构的用户 `admin`：
```
.
├── hello.txt
└── test
    └── world.txt
```

集合 `directory` 的内容如下：
``` json
{
  "_id" : ObjectId("5fc5b30d3421c2008050d81a"),
  "username" : "admin",
  "directory" : "/",
  "items" : [
    {
      "name" : "hello.txt",
      "type" : "file",
      "path" : "/",
      "realName" : "1b2147005a433c6add38e8e9aed616da",
      "size" : 5,
      "time" : 1606791964672
    },
    {
      "name" : "test",
      "type" : "dir",
      "path" : "/",
      "realName" : "",
      "size" : 0,
      "time" : 1606791970184
    }
  ]
}
{
  "_id" : ObjectId("5fc5b3223421c2008050d81b"),
  "username" : "admin",
  "directory" : "/test",
  "items" : [
    {
      "name" : "world.txt",
      "type" : "file",
      "path" : "/test",
      "realName" : "21ba92a48e7b7a12780b39fcfaaf7f25",
      "size" : 17,
      "time" : 1606791975165
    }
  ]
}
```

此外，为了提高程序的并发性能，数据库各模块均通过 **回调函数** 以 **异步** 方式对 MongoDB 数据库进行操作。以待办事项模块的“切换待办事项完成状态”操作为例，将错误信息作为回调函数的参数：
``` js
function switchStatus(username, UUID, callback) {
  let todo = db.gDb.collection('todo')
  todo.find({ username: username, UUID: UUID }).toArray((err, result) => {
    if (err) {
      callback({ error: 'Internal Error', code: 104 })
      return
    }

    if (result.length == 0) {
      // 不存在该待办事项
      callback({ error: 'TODO Not Exist', code: 501 })
      return
    }

    // 修改表项
    todo.updateOne({ username: username, UUID: UUID }, { $set: { finished: !result[0].finished } }, (err, result) => {
      if (err) {
        callback({ error: 'Internal Error', code: 104 })
      } else {
        callback()
      }
    })
  })
}
```