# 压力测试
## 测试目的

本次测试是针对 FooCloud 系统进行的压力测试，只对后端部分接口进行压力测试，其中涵盖用户、文件、分享、备忘录、待办事项五部分的 API，同时对程序的并发性能进行测试。

## 测试方法

本次测试采用 Python 开源的性能测试框架 Locust。Locust 是一款易于使用的分布式负载测试工具，完全基于事件，即一个 locust 节点也可以在一个进程中支持数千并发用户，不使用回调，通过 gevent 使用轻量级过程（即在自己的进程内运行）。在测试中，使用 Locust 的 request 对后端 API 进行 GET、POST 请求。

## 测试环境
> CPU: AMD R7-4800U
>
> RAM: 16 GB

## 测试程序
```python
from locust import HttpUser, between, task
import json, random, string


class QuickstartUser(HttpUser):
  host = "http://127.0.0.1:3000"
  wait_time = between(1, 2)

  @task(10)
  def index_page(self):
    response = self.client.request(method='GET', url='/api/disk/directory?path=/&sort=0', headers=self.headers)
    if response.status_code != 200 and response.status_code != 304:
      print('Get Index Page Error')
  
  @task(10)
  def getNotes(self):
    response = self.client.request(method='GET', url='/api/memo/getNotes', headers=self.headers)
    if response.status_code != 200 and response.status_code != 304:
      print('Get Notes Error')

  @task(10)
  def getList(self):
    response = self.client.request(method='GET', url='/api/todo/list', headers=self.headers)
    if response.status_code != 200 and response.status_code != 304:
      print('Get Todo List Error')
  
  @task(10)
  def getShare(self):
    response = self.client.request(method='GET', url='/api/share/list', headers=self.headers)
    if response.status_code != 200 and response.status_code != 304:
      print('Get Share List Error')

  @task
  def addTodo(self):
    data = {
      'content': ''.join(random.sample(string.ascii_letters + string.digits, 8))
    }
    response = self.client.request(method='POST', url='/api/todo/add', headers=self.headers, data=data)
    if response.status_code != 200:
      print('Add Todo Error')

  @task
  def createDir(self):
    data = {
      'name': ''.join(random.sample(string.ascii_letters + string.digits, 8)),
      'path': '/',
    }
    response = self.client.request(method='POST', url='/api/disk/createDir', headers=self.headers, data=data)
    if response.status_code != 200:
      print('Create Dir Error')

  @task
  def createNote(self):
    data = {
      'title': ''.join(random.sample(string.ascii_letters + string.digits, 8)),
      'content': ''.join(random.sample(string.ascii_letters + string.digits, 8)),
    }
    response = self.client.request(method='POST', url='/api/memo/createNote', headers=self.headers, data=data)
    if response.status_code != 200:
      print('Create Note Error')

  def on_start(self):
    self.tokenInfo = None
    self.headers = {
      'Content-type': 'application/x-www-form-urlencoded; charset=UTF-8',
      'Accept-Encoding': 'gzip, deflate, br',
      'Accept-Language': 'zh-CN,zh;q=0.9,en;q=0.8,en-GB;q=0.7,en-US;q=0.6',
      'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.67 Safari/537.36 Edg/87.0.664.47'
    }
    data = {
      'username': ''.join(random.sample(string.ascii_letters + string.digits, 8)),
      'password': 'asdfghjkl'
    }

    response = self.client.request(method='POST', url='/api/user/register', data=data, headers=self.headers)
    if response.status_code != 200:
      print('{} Register Error'.format(data['username']))

    else:
      response = self.client.request(method='POST', url='/api/user/login', data=data, headers=self.headers)

      if response.status_code == 200:
        self.tokenInfo = json.loads(response.content)
        self.headers['Authorization'] = 'Bearer ' + self.tokenInfo['token']
      else:
        print('{} Login Error'.format(data['username']))

  def on_stop(self):
    print('stop')
```

共测试了 9 个 API，其中获取主页、分享主页、备忘录主页、待办事务主页的请求次数与添加待办事务、创建目录、创建便签的请求次数的比例为 10:1，而登录、注册 API 的请求次数则与虚拟用户 个数相同。启动该脚本后，Locust 会为每个虚拟用户随机生成一个用户名和密码进行注册，同时登陆，之后每个用户进行上述 7 种 API 的请求。

## 性能测试及结果分析

### 多用户并发请求

当总共 1500 个用户，每秒有 100 个用户加入时，测试结果如下
<img src="assets/test/1500/total_requests_per_second_1606913650.png" width="60%" alt="" align=center />

<img src="assets/test/1500/response_times_(ms)_1606913650.png" width="60%" alt="" align=center />

<img src="assets/test/1500/number_of_users_1606913650.png" width="60%" alt="" align=center />

可以看出，每秒对服务器的请求有将近 1000 个，服务器对请求的响应时间的中位数大部分时间低于 200 ms，除了网络波动，95% 的响应时间低于 600 ms，属于十分稳定的状态。在多次测试下，发现 1500 是能达到的最大用户数。

当有 3000 个用户，每秒有 100 个用户加入时，测试结果如下
<img src="assets/test/3000/total_requests_per_second_1606981642.png" width="60%" alt="" align=center />

<img src="assets/test/3000/response_times_(ms)_1606981643.png" width="60%" alt="" align=center />

<img src="assets/test/3000/number_of_users_1606981643.png" width="60%" alt="" align=center />

可以看出，当用户数达到 3000 以后，服务器对请求的响应时间的中位数已经超过了 2000 ms，甚至有不少响应时间可以达到 30000 ms

### 同步处理与异步处理性能比较
FooCloud 服务端对 API 请求均使用异步回调的方式处理，执行代码时没有阻塞，大大提高了性能，可以处理大量的并发请求。为了说明采用异步方法提高了程序的并发性能。我们对同步与异步处理程序进行对比测试，均以总用户数 1200 人，每秒增加 100 名用户的量级，对同步写法和异步写法进行测试，比较二者的响应时间。

以日志模块中的日志文件写入为例，其同步写法如下，使用 `try` `catch` 语句捕获异常：
``` js
function loggerSync(content, fatal) {
  // 产生日志字符串等assets/test.

  try {
    fs.writeFileSync(logFile, logStr + '\n', { flag: 'a' })
  }
  catch {
    // 日志文件写入错误
    console.log(`[${dateFormat(new Date(), 'yyyy-MM-dd HH:mm:ss')}] [FATAL] Failed to write log file!`)
    process.exit(1)
  }
}
```

而异步写法如下，通过回调函数检测异常，并需要 `callback` 参数以便为 `logger()` 的调用者提供事件驱动：
```javascript
function logger(content, fatal, callback) {
  // 产生日志字符串等assets/test.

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

压力测试结果如下：

<img src="assets/test/1200slow/response_times_(ms)_1606922952.png" width="60%" alt="" align=center />

<img src="assets/test/1200fast/response_times_(ms)_1606923740.png" width="60%" alt="" align=center />

上方图表为同步写法的响应时间，下方图表为异步写法的响应时间。从结果中可以看出，同步写法的响应时间的中位数大致为 2000 ms，异步写法的响应时间的中位数大致为 50 ms，性能提升了约 4000%，说明异步回调的处理方式大大提高了服务器的并发性能。