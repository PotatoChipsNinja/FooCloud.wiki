# 日志模块
> modules/logger.js

## 功能
日志模块负责将其他各模块抛出的 **信息** 或 **错误** 格式化输出到控制台和日志文件中。

当 FooCloud 启动时会首先加载日志模块并创建日志目录 `/logs`，所有的日志信息都将按照如下格式 **异步输出** 到 **控制台** 和 **日志文件**：
```
[yyyy-MM-dd HH:mm:ss] [type] content
```

其中，`type` 为日志类型，包含 `INFO` 和 `FATAL` 两类，当有 `FATAL` 类型的日志产生后，日志模块将不再接受新的日志，并且在将其写入日志文件后异常退出程序。

日志文件以 **自然日** 为单位，每日的日志将被保存到 `/logs/yyyyMMdd.log` 文件中。

## 实现
日志模块的主体为日志产生器 `logger()`。该函数包含三个参数，分别为日志内容、是否为致命错误和回调函数，其中后两个参数为可选参数。

其他模块调用日志产生器后，首先判断此前是否已经发生致命错误而正在等待程序退出，用布尔型变量 `hasFatal` 保存程序是否遇到致命错误，若其值为真则驳回所有新日志。

为了保证日志模块的 I/O 操作阻塞进程导致影响其他模块的性能，日志将以 **异步** 的方式被输出到文件。当日志文件写入完毕后再调用回调函数实现异步事件驱动。

日志产生器主体实现如下：
``` js
var hasFatal = false

// 日志产生器
function logger(content, fatal, callback) {
  if (hasFatal) {
    return  // 已经出现致命错误，不再记录日志
  }
  if (fatal) {
    hasFatal = true
  }

  // 日志文件
  let logFile = path.join(__dirname, '../logs', `${dateFormat(new Date(), 'yyyyMMdd')}.log`)
  // 格式化日志内容
  let logStr = `[${dateFormat(new Date(), 'yyyy-MM-dd HH:mm:ss')}] [${fatal ? 'FATAL' : 'INFO'}] ${content}`

  console.log(logStr)
  fs.writeFile(logFile, logStr + '\n', { flag: 'a' }, (err) => {
    if (err) {
      // 日志文件写入错误
      console.log(`[${dateFormat(new Date(), 'yyyy-MM-dd HH:mm:ss')}] [FATAL] Failed to write log file!`)
      process.exit(1)
    }
    if (callback) {
      callback()  // 调用回调函数
    }
  })
}
```