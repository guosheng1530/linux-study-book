# Redis基础入门及持久化

## Redis简介

Redis是一款开源的，ANSI C语言编写的，高级键值(key-value)缓存和支持永久存储NoSQL数据库产品。 
Redis采用 内存(In-Memory)数据集(DataSet) 。 支持多种数据类型。 运行于大多数POSIX系统，如Linux、*BSD、OS X等。 
作 者： Salvatore Sanfilippo

## Redis特性

1）透明性：分布式系统对用户来说是透明的，一个分布式系统在用户面前的表现就像一个传统的单处理机分时系 统，可让用户不必了解内部结构就可以使用。 2）扩展性：分布式系统的最大特点就是可扩展性，他可以根据需求的 增加而扩展，可以通过横向扩展使集群的整体性能得到线性提升，也可以通过纵向扩展单台服务器的性能使服务器集 群的性能得到提升。 
3）可靠性：分布式系统不允许单点失效的问题存在，它的基本思想是：如果一台服务器坏了， 其他服务器接替它的工作，具有持续服务的特性。 
4）高性能：高性能是人们设计分布式系统的一个初衷，如果建立 了一个透明，灵活，可靠的分布式系统，但他运行起来像蜗牛一样慢，那这个系统就是失败的。

**Redis相关网站**

官方网站：https://redis.io/ 

下载网站：http://download.redis.io/releases/ 

帮助网站：http://redisdoc.com/

## Redis软件功能

1）高速读写 

2）数据类型丰富 

3）支持持久化 

4）多种内存分配及回收策略 

5）支持事物 

6）消息队列、消息订阅 

7）支持高可用 

8）支持分布式分片集群

### 部署redis

```bash
# 1.下载软件
[root@db01 ~]# wget https://download.redis.io/releases/redis-6.2.6.tar.gz
# 2.解压
[root@db01 ~]# tar xf redis-6.2.6.tar.gz
# 3.移动到安装目录
[root@db01 ~]# mv redis-6.2.6 /app/
# 4.进入目录
[root@db01 ~]# cd redis-6.2.6
# 5.安装
[root@db01 redis-stable]# make
# 6.做软链接
[root@db01 ~]# ln -s /app/redis-6.2.6 /app/redis
# 7.添加环境变量
[root@db01 ~]# echo 'export PATH="/app/redis/src:$PATH"' > /etc/profile.d/redis.sh
# 8.加载环境变量
[root@db01 ~]# source /etc/profile
# 9.redis启动服务
[root@db01 ~]# redis-server &
# 10.连接redis
[root@db01 ~]# redis-cli
127.0.0.1:6379>
# 11.创建redis配置文件目录
[root@db01 ~]# mkdir /etc/redis/ -p
# 12.添加配置文件
[root@db01 ~]# vim /etc/redis/6379.conf
daemonize yes //守护进程模式启动
port 6379 //端口
logfile /etc/redis/6379/redis.log //日志文件位置
# 13.添加配置文件后启动redis
[root@db01 ~]# redis-server /etc/redis/6379.conf
# 14.停止redis
[root@db01 ~]# redis-cli shutdown
# 15.配置pid文件
daemonize yes
port 6379
logfile /etc/redis/redis.log
pidfile /etc/redis/6379.pid
# 16.systemd管理redis
vim /usr/lib/systemd/system/redis.service

[Unit]
Description=Redis Server
[Install]
WantedBy=multi-user.target
[Service]
Type=forking
ExecStart=/app/redis/src/redis-server /etc/redis/6379.conf
ExecStop=/app/redis/src/redis-cli shutdown
PrivateTmp=true

#使文件生效
systemctl daemon-reload

# 17.配置文件
daemonize yes
port 6379
logfile /etc/redis/redis.log
pidfile /etc/redis/6379.pid
protected-mode no
bind 172.16.1.51 127.0.0.1
requirepass 123
[root@db01 ~]# redis-cli -a 123
[root@db01 ~]# redis-cli
127.0.0.1:6379> AUTH 123
OK
## 查看所有配置
172.16.1.51:6379> CONFIG GET *
## 查看指定配置
172.16.1.51:6379> CONFIG GET bind
1) "bind"
2) "172.16.1.51 127.0.0.1"
## PHP连接redis配置
session.save_path = "tcp://172.16.1.51:6379"
;session.save_path = "tcp://172.16.1.51:6379?auth=123" #如果redis存在密码，则使用该方式
```

## redis持久化

### - RDB

- 快照持久化
  - 优点：速度快，适合于用作备份，主从复制也是基于RDB持久化功能实现的。
  - 缺点：会有数据丢失、导致服务停止几秒

- 核心配置

  ```bash
  #编辑配置文件
  [root@db01 redis]# vim /etc/redis/6379/redis.conf
  #持久化数据文件存储位置
  dir /etc/redis/6379
  #rdb持久化数据文件名
  dbfilename dump.rdb
  #900秒（15分钟）内有1个更改
  save 900 1
  #300秒（5分钟）内有10个更改
  save 300 10
  #60秒（1分钟）内有10000个更改
  save 60 10000
  ```

### - AOF

- AOF（append only file）只追加文件，记录服务器执行的所有写操作命令，并在服务器启动时，通过重新 执行这些命令来还原数据集。 AOF 文件中的命令全部以 Redis 协议的格式来保存，新命令会被追加到文件 的末尾。(类似于MySQL的binlog日志)

  - 优点：可以最大程度保证数据不丢失，严谨
  - 缺点：日志记录量级比较大，恢复速度慢，不支持 主从复制

- 核心配置

  ```bash
  #修改配置文件
  [root@db01 redis]# vim /etc/redis/6379/redis.conf
  #是否打开AOF日志功能
  appendonly yes/no
  #每一条命令都立即同步到AOF
  appendfsync always
  #每秒写一次
  appendfsync everysec
  #写入工作交给操作系统,由操作系统判断缓冲区大小,统一写入到AOF
  appendfsync no
  ```

  