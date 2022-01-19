> Homeland 仓库：https://github.com/ruby-china/homeland
> 参考工程内文档 CONTRIBUTE.md

## 环境要求

* Ruby 2.4.0 +
* PostgreSQL 9.4 +
* Redis 2.8 +

## 开发环境安装

### Mac OS X, use Homebrew

```bash
$ brew install redis postgresql imagemagick gs
```
温馨提示：如果由于依赖安装导致失败，可以单独安装子依赖

### Ubuntu

```bash
$ sudo apt-get install postgresql postgresql-contrib redis-server imagemagick ghostscript libpq-dev
```

## 配置数据库 PostgreSQL
### 安装及初始化
前一步做过了，就不需要了
```
brew install postgresql
```
初始化
```
initdb /usr/local/var/postgres
```
启动服务
```
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```
设置开机启动
```
ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```
### 创建数据库和账户
mac安装postgresql后不会创建用户名数据库，执行命令：
```
createdb
```
然后登录PostgreSQL控制台：
```
psql
```
使用\l命令列出所有的数据库，看到已存在用户同名数据库、postgres数据库，但是postgres数据库的所有者是当前用户，没有postgres用户。按:q退出查看

之后需要做以下几件事：

创建postgres用户
```
 CREATE USER postgres WITH PASSWORD 'password';
```
删除默认生成的postgres数据库
```
 DROP DATABASE postgres;
```
创建属于postgres用户的postgres数据库
```
 CREATE DATABASE postgres OWNER postgres;
```
将数据库所有权限赋予postgres用户
```
 GRANT ALL PRIVILEGES ON DATABASE postgres to postgres;
```
给postgres用户添加创建数据库的属性
```
 ALTER ROLE postgres CREATEDB;
```
这样就可以使用postgres作为数据库的登录用户了，并可以使用该用户管理数据库

### 登录控制台指令
```
psql -U [user] -d [database] -h [host] -p [post]

说明：
-U指定用户，-d指定数据库，-h指定服务器，-p指定端口
user：当前mac用户
database：用户同名数据库
主机：localhost
端口号：5432，postgresql的默认端口是5432
```
完整的登录命令，比如使用postgres用户登录
```
psql -U postgres -d postgres
```
### 常用控制台命令
```
\password：设置当前登录用户的密码
\h：查看SQL命令的解释，比如\h select。
\?：查看psql命令列表。
\l：列出所有数据库。
\c [database_name]：连接其他数据库。
\d：列出当前数据库的所有表格。
\d [table_name]：列出某一张表格的结构。
\du：列出所有用户。
\e：打开文本编辑器。
\conninfo：列出当前数据库和连接的信息。
\password [user]: 修改用户密码
\q：退出
```

## 拉仓库，执行脚本

```bash
$ git clone https://github.com/ruby-china/homeland.git
$ cd homeland
$ ./bin/setup
Checking Package Dependencies...
--------------------------------------------------------------------------------
Redis 2.0+                                                                 [Yes]
Memcached 1.4+                                                             [Yes]
ImageMagick 6.5+                                                           [Yes]
--------------------------------------------------------------------------------

Installing dependencies
--------------------------------------------------------------------------------
The Gemfile's dependencies are satisfied
--------------------------------------------------------------------------------

Installing NPM packages
--------------------------------------------------------------------------------
yarn install v1.22.4
[1/4] 🔍  Resolving packages...
[2/4] 🚚  Fetching packages...
[3/4] 🔗  Linking dependencies...
[4/4] 🔨  Building fresh packages...
✨  Done in 32.20s.
--------------------------------------------------------------------------------

Configure
--------------------------------------------------------------------------------
Your Redis host (default: 127.0.0.1:6379):
--------------------------------------------------------------------------------

Seed default data...                                                      [Done]

== Removing old logs and tempfiles ==

Homeland Successfully Installed.
```

## 创建数据库，数据迁移
```
rails db:create
rails db:migrate
```

## 起一个终端窗口
```
# Session 1:
$ yarn start
```

## 起另一个终端窗口
```
# Session 2:
$ rails s
```

## Testing

```bash
bundle exec rake
```