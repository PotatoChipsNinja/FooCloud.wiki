# API 单元测试
## 测试目的
本次测试对后端 API 的各种返回结果进行测试，保证每个模块都能正常、独立、准确执行。

## 测试方法
本次测试使用 Postman，Postman 可以直接对任意 API 进行测试，独立地得到对应 API 的返回结果。

## 测试结果
### 用户服务
#### 注册
<img src="assets/test/img/reg_fail.png" width="60%" alt="" align=center />

<img src="assets/test/img/reg_pass_fail.png" width="60%" alt="" align=center />

当用户名长度或密码长度不符合要求时，返回错误信息，HTTP 状态码为 403
<img src="assets/test/img/reg_success.png" width="60%" alt="" align=center />

注册成功返回 `{ success: true }`，HTTP 状态码为 200

#### 登录
<img src="assets/test/img/login_username_fail.png" width="60%" alt="" align=center />

<img src="assets/test/img/login_passwd_fail.png" width="60%" alt="" align=center />

当用户名不存在或密码错误时，返回错误信息，HTTP 状态码为 403

<img src="assets/test/img/login_success.png" width="60%" alt="" align=center />

登陆成功返回 `{ token: token_str }`，`token_str` 为服务端颁发的 `token`，在用户向服务端发送不可匿名请求的 API 请求时，均需要在请求头的 `Authorization` 属性中加入该 `token`

#### 鉴权失败的例子
<img src="assets/test/img/auth_fail.png" width="60%" alt="" align=center />

### 文件服务
#### 创建文件夹
<img src="assets/test/img/createdir_fail.png" width="60%" alt="" align=center />

当路径出错时，返回目录不存在的错误信息，HTTP 状态码为 403

<img src="assets/test/img/createdir_success.png" width="60%" alt="" align=center />

创建成功则返回 `{ success: true }`，HTTP 状态码为 200

#### 上传文件
<img src="assets/test/img/upload_fail.png" width="60%" alt="" align=center />

当路径出错时，返回目录不存在的错误信息，HTTP 状态码为 403

<img src="assets/test/img/upload_success.png" width="60%" alt="" align=center />

上传成功返回 `{ success: true }`，HTTP 状态码为 200

#### 下载文件
<img src="assets/test/img/download_file_error.png" width="60%" alt="" align=center />

当文件名出错时，返回文件不存在的错误信息，HTTP 状态码为 403

<img src="assets/test/img/download_success.png" width="60%" alt="" align=center />

下载成功返回一个临时的 url，可供下载文件，HTTP 状态码为 200

#### 获取目录信息
<img src="assets/test/img/dire_success.png" width="60%" alt="" align=center />

获取成功返回 `fileNum、dirNum、items`

#### 删除项目
<img src="assets/test/img/remove_success.png" width="60%" alt="" align=center />

删除成功返回 `{ success: true }`
