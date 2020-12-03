# 并发性
## 事件驱动机制与异步回调

事件驱动模型是 Node.js 实现高并发的重要基础，在设计实现 FooCloud 的过程中，对所有的 I/O 操作（如文件读写、数据库操作等）均采取异步非阻塞的设计模式，通过回调函数实现事件驱动。

以分享服务中的取消分享 API 为例，在 `routes/api/share.js` 中，接口处理函数会调用数据库模块的 `db.cancel()` 函数进行数据库操作，调用方法如下：
``` js
router.post('/cancel', express.urlencoded({ extended: false }), (req, res) => {
  let UUID = req.body.UUID

  if (!UUID) {
    // 缺少必要参数
    res.status(400).send({ error: 'Parameter Error', code: 103 })
    return
  }

  // 调用数据库模块
  db.cancel(req.username, UUID, (err) => {
    if (err) {
      res.status(err.code == 104 ? 500 : 403).send(err)
    } else {
      res.send({ success: true })
    }
  })
})
```

代码第 11 行，在调用 `db.cancel()` 时，除了传入了数据库操作所需的 `username` 和 `UUID` 两个参数以外，还传递了一个回调函数作为第三个参数，这个函数的功能就是在 `db.cancel()` 函数执行产生结果时返回执行回调函数，从而实现异步非阻塞。

在 `modules/db/share.js` 中，`db.cancel()` 函数的实现如下：
``` js
function cancel(username, UUID, callback) {
  let share = db.gDb.collection('share')
  share.find({ username: username, UUID: UUID }).toArray((err, result) => {
    if (err) {
      callback({ error: 'Internal Error', code: 104 })
      return
    }

    if (result.length == 0) {
      // 不存在该分享
      callback({ error: 'Share Not Exist', code: 305 })
      return
    }

    // 删除表项
    share.deleteOne({ username: username, UUID: UUID }, (err, result) => {
      if (err) {
        callback({ error: 'Internal Error', code: 104 })
      } else {
        callback()
      }
    })
  })
}
```

可以看到，该函数接收三个参数，其中第三个 `callback` 参数就是上文提到的回调函数。在异步进行数据库操作过程中，一旦发生错误便调用回调函数并返回错误信息。

在 FooCloud 的实现中，普遍使用了如上所示的异步回调方法，极大地提高了服务端的并发性能。在 [压力测试](https://github.com/PotatoChipsNinja/FooCloud/wiki/Stress-Test) 章节，我们测试了使用异步方法和同步方法处理 API 请求时的并发性能，测得使用异步方法系统的并发性能比同步方法提升了约 4000%（如下图）。

<img src="assets/test/1200slow/response_times_(ms)_1606922952.png" width="60%" alt="" align=center />

<img src="assets/test/1200fast/response_times_(ms)_1606923740.png" width="60%" alt="" align=center />

## 多任务异步并行
在 FooCloud 的设计过程中，有时会遇到同时进行多个 I/O 操作的需求，为了不阻塞线程，需要采取异步回调的方式进行处理，并在回调函数中判断任务是否全部完成。

以删除文件功能为例，当 FooCloud 需要删除多个文件时，调用 `removeFile()` 函数，传入待删除文件列表 `fileList` 和回调函数 `callback` 两个参数。该函数实现如下：
``` js
function removeFile(fileList, callback) {
  logger(`Remove files: ${fileList.toString()}`)

  if (fileList.length == 0) {
    // 特判列表为空
    callback()
    return
  }

  let uploadsPath = path.join(__dirname, '../uploads')
  let works = fileList.length  // 并发任务数
  for (let i = 0; i < works; i++) {
    fs.unlink(path.join(uploadsPath, fileList[i]), (err) => {
      if (err) {
        callback(err)
        return
      }

      // 完成该文件的删除任务
      works--;
      if (works == 0) {
        // 所有删除任务均完成
        callback()
      }
    })
  }
}
```

可以看到，使用 `works` 变量存储未完成的任务数，然后通过 `for` 循环一次性提交全部任务请求。注意，在这些异步删除文件的请求的回调函数中，包含对任务是否全部完成的判断。每当一个操作成功完成后，将 `works` 变量自减 `1`，代表待完成任务数减一。此时，若 `works` 被减为 `0`，说明所有异步任务均执行完毕，则进行回调。