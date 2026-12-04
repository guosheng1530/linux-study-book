# Redis事务

##事务介绍

1）redis中的事务跟关系型数据库中的事务是一个相似的概念，但是有不同之处。关系型数据库事务执行失败后面的 sql语句不在执行前面的操作都会回滚，而在redis中开启一个事务时会把所有命令都放在一个队列中，这些命令并没 有真正的执行，如果有一个命令报错，则取消这个队列，所有命令都不再执行。 

2）redis中开启一个事务是使用multi，相当于begin\start transaction，exec提交事务，discard取消队列命令（非 回滚操作）。

##Redis和MySQL事务操作语句

| 语句     | MySQL                     | Redis   |
| -------- | ------------------------- | ------- |
| 开启事务 | begin<br>start transation | multi   |
| 事务操作 | DML                       | 命令    |
| 成功事务 | commit                    | exec    |
| 失败事务 | rollback                  | discard |

```bash
1）DISCARD
取消事务，放弃执行事务块内的所有命令。
2）EXEC
执行所有事务块内的命令。
3）MULTI
标记一个事务块的开始。
4）UNWATCH
取消 WATCH 命令对所有 key 的监视。
5）WATCH key [key ...]
监视一个(或多
```

##事务操作

```bash
## 不开启事务
127.0.0.1:6379> set name zls
OK
127.0.0.1:6379> get name
"zls"
## 开启事务
127.0.0.1:6379> multi
OK
127.0.0.1:6379(TX)> set age 18
QUEUED
127.0.0.1:6379(TX)> get age
QUEUED
127.0.0.1:6379(TX)> exec
1) OK
2) "18"
```

##乐观锁机制

```bash
127.0.0.1:6379> watch ticket
OK
127.0.0.1:6379> multi
OK
127.0.0.1:6379(TX)> set ticket 1
QUEUED
127.0.0.1:6379(TX)> exec
127.0.0.1:6379> watch ticket
OK
127.0.0.1:6379> multi
OK
127.0.0.1:6379(TX)> set ticket 0
QUEUED
127.0.0.1:6379(TX)> exec
## 谁先提交，谁修改

```

## Redis相关管理命令

```bash
## 免交互查看info
[root@db01 ~]# redis-cli -a 123 info
127.0.0.1:6379> info

## 查看指定的info信息
[root@db01 ~]# redis-cli -a 123 info Replication
127.0.0.1:6379> info Replication

## 查看当前连接客户端列表
127.0.0.1:6379> CLIENT LIST

## 踢掉客户端
127.0.0.1:6379> CLIENT KILL 127.0.0.1:39370

## 配置查看，刷新统计状态
127.0.0.1:6379> CONFIG RESETSTAT
OK

## 查看所有配置
127.0.0.1:6379> CONFIG GET *

## 查看指定配置
127.0.0.1:6379> CONFIG GET bind
1) "bind"
2) "0.0.0.0"

## 修改配置
127.0.0.1:6379> CONFIG SET bind 0.0.0.0
OK

## 查看有多少个key
127.0.0.1:6379> KEYS *
1) "ticket"
2) "list"
3) "stu"
4) "name"
5) "price"
6) "age"
7) "preice"
127.0.0.1:6379> DBSIZE
(integer) 7

## 监控
#在第一个窗口开启监控
127.0.0.1:6379> MONITOR
OK
127.0.0.1:6379> select 1
OK
127.0.0.1:6379[1]> KEYS *
(empty array)
127.0.0.1:6379[1]> set name zls
OK

127.0.0.1:6379[1]> flushall
1634814897.897114 [1 127.0.0.1:39376] "select" "1"
1634814903.681064 [1 127.0.0.1:39376] "KEYS" "*"
1634814912.064522 [1 127.0.0.1:39376] "set" "name" "zls"
1634814918.194437 [1 127.0.0.1:39376] "flushall"

## 停服务
127.0.0.1:6379> SHUTDOWN
not connected>
```

# Redis消息队列

## 生产消费模型

![image-20211021194242546](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021194246419-1178704499.png)

## 消息队列的产品

1）rabbit-MQ（最初起源于金融系统，用于分布式系统中存储转发消息。OpenStack）

 2）Zero-MQ（SaltStack） 

3）Kafka（JAVA） 

4）redis（key:value数据库，缓存，消息队列）

## Redis发布消息的两种模式

- 任务队列模式

**任务队列：**顾名思义，就是“传递消息的队列”。与任务队列进行交互的实体有两类，一类是生产者（producer），另 一类则是消费者（consumer）。生产者将需要处理的任务放入任务队列中，而消费者则不断地从任务独立中读入任 务信息并执行。 

**任务队列的好处** 1）松耦合。 生产者和消费者只需按照约定的任务描述格式，进行编写代码。 2）易于扩展。 多消 费者模式下，消费者可以分布在多个不同的服务器中，由此降低单台服务器的负载。

- 发布-订阅模式

其实从Pub/Sub的机制来看，它更像是一个广播系统，多个订阅者（Subscriber）可以订阅多个频道（Channel）， 多个发布者（Publisher）可以往多个频道（Channel）中发布消息。 

可以这么简单的理解： 1）Subscriber：收音机，可以收到多个频道，并以队列方式显示 2）Publisher：电台，可以 往不同的FM频道中发消息 3）Channel：不同频率的FM频道

## 一个发布者多个订阅者

**主要应用：**通知、公告

![image-20211021194543234](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021194546799-1336331562.png)

## 多个发布者一个订阅者

可以将PubSub做成独立的HTTP接口，各应用程序作为Publisher向Channel中发送消息，Subscriber端收到消息后 执行相应的业务逻辑，比如写数据库，显示等等。 主要应用：排行榜、投票、计数。

![image-20211021194621968](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021194625419-2032635975.png)

## 多个发布者多个订阅者

故名思议，就是可以向不同的Channel中发送消息，由不同的Subscriber接收。 主要应用：群聊、聊天。

![image-20211021194655658](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021194659288-192536176.png)

## 消息队列实践

```bash
1）PUBLISH channel msg
将信息 message 发送到指定的频道 channel

2）SUBSCRIBE channel [channel ...]
订阅频道，可以同时订阅多个频道

3）UNSUBSCRIBE [channel ...]
取消订阅指定的频道, 如果不指定频道，则会取消订阅所有频道

4）PSUBSCRIBE pattern [pattern ...]
订阅一个或多个符合给定模式的频道，每个模式以 * 作为匹配符，比如 it* 匹配所 有以 it 开头的频道(
it.news 、 it.blog 、 it.tweets 等等)， news.* 匹配所有 以 news. 开头的频道( news.it 、
news.global.today 等等)，诸如此类

5）PUNSUBSCRIBE [pattern [pattern ...]]
退订指定的规则, 如果没有参数则会退订所有规则

6）PUBSUB subcommand [argument [argument ...]]
查看订阅与发布系统状态

```

<font color=yellow>注意：</font>使用发布订阅模式实现的消息队列，当有客户端订阅channel后只能收到后续发布到该频道的消息，之前发送 的不会缓存，必须Provider和Consumer同时在线。

## 订阅单个频道

```bash
[root@db01 ~]# redis-cli -a 123
## 订阅指定频道
127.0.0.1:6379> SUBSCRIBE zls
## 发布消息到指定频道
127.0.0.1:6379> PUBLISH zls 'today is good day
## 订阅多个频道
127.0.0.1:6379> SUBSCRIBE zls donggie QQ wechat
## 使用通配符来订阅频道
127.0.0.1:6379> PSUBSCRIBE t*
127.0.0.1:6379> PSUBSCRIBE *
```

# Redis主从复制

## Redis主从复制功能介绍

1）使用异步复制。 

2）一个主服务器可以有多个从服务器。 

3）从服务器也可以有自己的从服务器。 

4）复制功能不 会阻塞主服务器。 

5）可以通过复制功能来让主服务器免于执行持久化操作，由从服务器去执行持久化操作即可。

![image-20211021195410632](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021195413708-1014404849.png)

## Redis主从复制原理

![image-20211021195446329](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021195448833-1475371125.png)

1）从服务器向主服务器发送 SYNC 命令。 

2）接到 SYNC 命令的主服务器会调用BGSAVE 命令，创建一个 RDB 文件，并使用缓冲区记录接下来执行的所有写命 令。 

3）当主服务器执行完 BGSAVE 命令时，它会向从服务器发送 RDB 文件，而从服务器则会接收并载入这个文件。 

4）主服务器将缓冲区储存的所有写命令发送给从服务器执行。

## 开启主从复制

```bash
## 主库配置
[root@db01 ~]# vim /etc/redis/6379.conf
daemonize yes
port 6379
logfile /etc/redis/redis.log
pidfile /etc/redis/6379.pid
protected-mode no
bind 172.16.1.51 127.0.0.1
dir /etc/redis/
dbfilename dump.rdb
requirepass 123
## 从库配置
[root@db02 ~]# vim /etc/redis/6379.conf
daemonize yes
port 6379
logfile /etc/redis/redis.log
pidfile /etc/redis/6379.pid
protected-mode no
bind 172.16.1.52 127.0.0.1
masterauth 123
## 查看主从复制（主库）
[root@db01 ~]# redis-cli -a 123 info replication
# Replication
role:master
connected_slaves:1
slave0:ip=172.16.1.52,port=6379,state=online,offset=28,lag=1
master_failover_state:no-failover
master_replid:c7f5fbb028a3b1cc3ff1f76eea8a75ac0e6c6bcc
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:28
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:1
repl_backlog_histlen:28
## 查看主从复制（从库）
127.0.0.1:6379> INFO replication
# Replication
role:slave
master_host:172.16.1.51
master_port:6379
master_link_status:up
master_last_io_seconds_ago:5
master_sync_in_progress:0
slave_read_repl_offset:112
slave_repl_offset:112
slave_priority:100
slave_read_only:1
replica_announced:1
connected_slaves:0
master_failover_state:no-failover
master_replid:c7f5fbb028a3b1cc3ff1f76eea8a75ac0e6c6bcc
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:112
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:1
repl_backlog_histlen:112
```

## Redis主从复制工作机制

### SYNC命令执行示例

![image-20211021195708785](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021195711567-210035357.png)

### 命令传播过程

在主从服务器完成同步之后，主服务器每执行一个写命令，它都会将被执行的写命令发送给从服务器执行，这个操作 被称为“命令传播”（command propagate）。

![image-20211021195805538](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021195808200-1110523576.png)

## 主从复制SYNC和PSYNC断线重连机制

### SYNC

![image-20211021195842897](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021195845731-1707720318.png)

### PSYNC

![image-20211021195918953](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211021195921993-501800524.png)

## 主从复制安全性问题

1）主服务器只在有至少N个从服务器的情况下，才执行写操作 

2）从Redis 2.8开始，为了保证数据的安全性，可以通过配置，让主服务器只在有至少N个当前已连接从服务器的情 况下，才执行写命令。 

3）不过，因为 Redis 使用异步复制，所以主服务器发送的写数据并不一定会被从服务器接收到，因此， 数据丢失的 可能性仍然是存在的。 

4）通过以下两个参数保证数据的安全：

```bash
#执行写操作所需的至少从服务器数量
min-slaves-to-write <number of slaves>
#指定网络延迟的最大值
min-slaves-max-lag <number of seconds>
```

## Redis主从实践

**环境** 

| 角色 | 主库（master） | 从库（slave01） | 从库（slave02） |
| ---- | -------------- | --------------- | --------------- |
| 主机 | db01           | db01            | db01            |
| IP   | 10.0.0.51      | 10.0.0.51       | 10.0.0.51       |
| 端口 | 6379           | 6380            | 6381            |

**配置多实例**

```bash
#创建多实例目录
[root@db01 ~]# /etc/redis/{6379,6380,6381}

#编辑多实例配置文件
[root@db01 ~]# cat /etc/redis/6379/redis.conf /etc/redis/6380/redis.conf /etc/redis/6381/redis.conf

#redis 6379 配置文件
port 6379
daemonize yes
pidfile /etc/redis/6379/redis.pid
loglevel notice
logfile /etc/redis/6379/redis.log
dbfilename dump.rdb
dir /etc/redis/6379
bind 127.0.0.1 10.0.0.51
protected-mode no

#redis 6380 配置文件
port 6380
daemonize yes
pidfile /etc/redis/6380/redis.pid
loglevel notice
logfile /etc/redis/6380/redis.log
dbfilename dump.rdb
dir /etc/redis/6380
bind 127.0.0.1 10.0.0.51
protected-mode no

#redis 6381 配置文件
port 6381
daemonize yes
pidfile /etc/redis/6381/redis.pid
loglevel notice
logfile /etc/redis/6381/redis.log
dbfilename dump.rdb
dir /etc/redis/6381
bind 127.0.0.1 10.0.0.51
protected-mode no

#启动redis多实例
[root@db01 ~]# redis-server /etc/redis/6379/redis.conf
[root@db01 ~]# redis-server /etc/redis/6380/redis.conf
[root@db01 ~]# redis-server /etc/redis/6381/redis.conf

#查看进程
[root@db01 ~]# ps -ef|grep redis
root 3570 1 0 22:44 ? 00:00:00 redis-server 127.0.0.1:6379
root 3574 1 0 22:44 ? 00:00:00 redis-server 127.0.0.1:6380
root 3578 1 0 22:44 ? 00:00:00 redis-server 127.0.0.1:6381

--------------------------------------------------------开启主从 -----------------------------------------------------------------
#################################################### 连接从库slave01（6380）####################################################
[root@db01 ~]# redis-cli -p 6380

#开启主从
127.0.0.1:6380> SLAVEOF 127.0.0.1 6379
OK
#查从信息
127.0.0.1:6380> INFO replication
# Replication
role:slave //角色变成了从库
master_host:127.0.0.1 //主库的ip
master_port:6379 //主库的端口
master_link_status:up
master_last_io_seconds_ago:7
master_sync_in_progress:0
slave_repl_offset:15
slave_priority:100
slave_read_only:1
connected_slaves:0
master_repl_offset:0
repl_backlog_active:0
repl_backlog_size:1048576
repl_backlog_first_byte_offset:0
repl_backlog_histlen:0

####################################################### 连接从库slave02（6381）#####################################################
[root@db01 ~]# redis-cli -p 6381
#开启主从
127.0.0.1:6381> SLAVEOF 127.0.0.1 6379
OK
#查看主从信息
127.0.0.1:6381> INFO replication
# Replication
role:slave //角色变成了从库
master_host:127.0.0.1 //主库的ip
master_port:6379 //主库的端口
master_link_status:up
master_last_io_seconds_ago:9
master_sync_in_progress:0
slave_repl_offset:225
slave_priority:100
slave_read_only:1
connected_slaves:0
master_repl_offset:0
repl_backlog_active:0
repl_backlog_size:1048576
repl_backlog_first_byte_offset:0
repl_backlog_histlen:0

#################################################### 连接主库master（6379）##############################################################
[root@db01 ~]# redis-cli -p 6379
#在主库上查看主从复制信息
127.0.0.1:6379> INFO replication
# Replication
role:master //角色master
connected_slaves:2 //两台slave
slave0:ip=127.0.0.1,port=6380,state=online,offset=337,lag=1
slave1:ip=127.0.0.1,port=6381,state=online,offset=337,lag=1
master_repl_offset:337
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:2
repl_backlog_histlen:336

------------------------------------------------------主从切换 --------------------------------------------------------------------
#连接master（6379）
[root@db01 ~]# redis-cli -p 6379
#关闭主库
127.0.0.1:6379> shutdown
#连接从库slave01（6380）
[root@db01 ~]# redis-cli -p 6380
#查看主从信息
127.0.0.1:6380> INFO replication
# Replication
role:slave
master_host:127.0.0.1
master_port:6379
master_link_status:down //连接主库的状态是：down
master_last_io_seconds_ago:-1
master_sync_in_progress:0
slave_repl_offset:1877
master_link_down_since_seconds:58
slave_priority:100
slave_read_only:1
connected_slaves:0
master_repl_offset:0
repl_backlog_active:0
repl_backlog_size:1048576
repl_backlog_first_byte_offset:0
repl_backlog_histlen:0

#取消6380的主从关系
127.0.0.1:6380> SLAVEOF no one
OK
127.0.0.1:6380> info replication
# Replication
role:master //此时6380的角色就变成了master
connected_slaves:0
master_repl_offset:0
repl_backlog_active:0
repl_backlog_size:1048576
repl_backlog_first_byte_offset:0
repl_backlog_histlen:0

############################################### 将其他从库重新指向新主（6380）#########################################################
#连接6381从库
[root@db01 ~]# redis-cli -p 6381
#将6381从库变成6380的从库
127.0.0.1:6381> SLAVEOF 127.0.0.1 6380
OK
#查看主从信息
127.0.0.1:6381> INFO replication
# Replication
role:slave //角色还是slave
master_host:127.0.0.1
master_port:6380 //主库的端口已经变成了6380
master_link_status:up
master_last_io_seconds_ago:4
master_sync_in_progress:0
slave_repl_offset:1
slave_priority:100
slave_read_only:1
connected_slaves:0
master_repl_offset:0
repl_backlog_active:0
repl_backlog_size:1048576
repl_backlog_first_byte_offset:0
repl_backlog_histlen:0

```

