# 环境与部署
部署 FooCloud 需要以下环境：
- Node.js 14.15.1
- MongoDB 4.4.2

按以下步骤部署 FooCloud 服务端：
``` shell
# 克隆项目
git clone https://github.com/PotatoChipsNinja/FooCloud.git
cd FooCloud

# 安装所需模块
npm install

# 创建密钥对（用于 JWT 鉴权）
openssl genrsa -out private.key 1024
openssl rsa -in private.key -pubout -out public.pem

# 启动 MongoDB 服务
mkdir db
mongod --dbpath=./db

# 启动 FooCloud 服务
npm start
```