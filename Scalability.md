# 扩展性
FooCloud 采用模块化设计，方便新增扩展应用。

<img src="assets/extend.png" width="30%" alt="扩展应用" align=center />

服务端项目结构大致如下：
```
.
├── app.js
├── modules
│   ├── auth.js
│   ├── db
│   │   ├── base.js
│   │   ├── disk.js
│   │   ├── memo.js
│   │   ├── share.js
│   │   ├── todo.js
│   │   └── user.js
│   ├── logger.js
│   └── removeFile.js
└── routes
    ├── api
    │   ├── disk.js
    │   ├── index.js
    │   ├── memo.js
    │   ├── share.js
    │   ├── todo.js
    │   └── user.js
    ├── dl.js
    ├── index.js
    └── statics.js
```

例如，欲增加“备忘录”功能，只需新增 `/routes/api/memo.js` 文件，编写该服务的 API Handler，并在 API 主路由 `/routes/api/index.js` 中加入该子路由；若需要数据库操作，则还需新增 `/modules/db/memo.js` 文件，编写响应的数据库操作函数。