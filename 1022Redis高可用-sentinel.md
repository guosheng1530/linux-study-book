# Redis高可用-sentinel

## 什么是Sentinel

Redis-Sentinel是Redis官方推荐的高可用性(HA)解决方案，当用Redis做Master-slave的高可用方案时，假如master 宕机了，Redis本身(包括它的很多客户端)都没有实现自动进行主备切换，而Redis-sentinel本身也是一个独立运行的 进程，它能监控多个master-slave集群，发现master宕机后能进行自动切换。

## Sentinel架构

Sentinel 是一个监视器，它可以根据被监视实例的身份和状态来判断应该执行何种动作。

<img src="https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022211406384-1304957463.png" alt="image-20211022211337493" style="zoom:200%;" />

## Sentinel功能

1）监控（Monitoring）： Sentinel会不断地检查你的主服务器和从服务器是否运作正常。

2）提醒（Notification）： 当被监控的某个Redis服务器出现问题时，Sentinel可以通过API向管理员或者其他应用程 序发送通知。 

3）自动故障迁移（Automatic failover）： 当一个主服务器不能正常工作时，Sentinel会开始一次自动故障迁移操 作，它会将失效主服务器的其中一个从服务器升级为新的主服务器，并让失效主服务器的其他从服务器改为复制新的 主服务器；当客户端试图连接失效的主服务器时，集群也会向客户端返回新主服务器的地址，使得集群可以使用新主 服务器代替失效服务器。

## 哨兵发现主服务器和其它哨兵

Sentinel通过用户给定的配置文件来发现主服务器。

![image-20211022211531984](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022211534822-1397981426.png)

1.哨兵先通过配置文件，和主库创建命令连接 

2.哨兵，通过和主库创建订阅连接，来发现其它哨兵的存在

```bash
Sentinel会与被监视的主服务器创建两个网络连接：
命令连接:用于向主服务器发送命令。
订阅连接:用于订阅指定的频道，从而发现监视同一主服务器的其他Sentinel。
```

## 发现从服务器

Sentinel通过向主服务器发送INFO命令来自动获得所有从服务器的地址。

![image-20211022211651309](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022211654241-1820494883.png)

跟主服务器一样，Sentinel 会与每个被发现的从服务器**创建命令连接**和**订阅连接**。

## 发现其它Sentinel

### 订阅发布：多对多

Sentinel 会通过命令连接向被监视的主从服务器发送 “HELLO” 信息，该消息包含 Sentinel 的 IP、端口号、ID 等内 容，以此来向其他 Sentinel 宣告自己的存在。与此同时Sentinel 会通过订阅连接接收其他 Sentinel 的“HELLO” 信 息，以此来发现监视同一个主服务器的其他 Sentinel 。

![image-20211022211755236](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022211757930-1939955761.png)

## 多个哨兵之间如何建立连接

![image-20211022211836292](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022211838725-1683880647.png)

Sentinel之间只会互相创建命令连接，用于进行通信。因为已经有主从服务器作为发送和接收HELLO信息的中介，所 以Sentinel之间不会创建订阅连接。

## 哨兵如何检测实例状态

Sentinel使用PING命令来检测实例的状态：如果实例在指定的时间内没有返回回复，或者返回错误的回复，那么该实 例会被 Sentinel 判断为下线。 

Redis的Sentinel中关于下线（down）有两个不同的概念： 

- 1）主观下线（Subjectively Down， 简称 SDOWN）指的是单个 Sentinel 实例对服务器做出的下线判断。 
- 2）客观下线（Objectively Down，简称 ODOWN）指的是多个Sentinel实例在对同一个服务器做出SDOWN判断， 并且通过SENTINEL is-master-down-by-addr命令互相交流之后，得出的服务器下线判断。（一个 Sentinel可以通过 向另一个Sentinel发送SENTINEL is-master-down-by-addr命令来询问对方是否认为给定的服务器已下线。）

![image-20211022213149101](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022213152308-1745971560.png)

如果一个服务器没有在 master-down-after-milliseconds 选项所指定的时间内，对向它送PING命令的Sentinel返回 一个有效回复（valid reply），那么Sentinel就会将这个服务器标记为主观下线。 服务器对PING命令的有效回复可以是以下三种回复的其中一种: 

1)返回 +PONG 。

2)返回 -LOADING 错误。 

3)返回 -MASTERDOWN 错误。 

如果服务器返回除以上三种回复之外的其他回复，又或者在指定时间内没有回复Ping命令，那么Sentinel认为服务器 返回的回复无效（non-valid）。

## 哨兵故障转移流程

**一次故障转移操作由以下步骤组成：** 

1）发现主服务器已经进入客观下线状态。 

2）基于Raft leader election协议 ，进行投票选举 

3）如果当选失败，那么在设定的故障迁移超时时间的两倍之后，重新尝试当选。如果当选成功，那么执行以下步 骤。 

4）选出一个从服务器，并将它升级为主服务器。 

5）向被选中的从服务器发送 SLAVEOF NO ONE 命令，让它转变为主服务器。 

6）通过发布与订阅功能，将更新后的配置传播给所有其他Sentinel，其他Sentinel对它们自己的配置进行更新。 

7）向已下线主服务器的从服务器发送SLAVEOF命令，让它们去复制新的主服务器。 

8）当所有从服务器都已经开始复制新的主服务器时， leader Sentinel 终止这次故障迁移操作。

![image-20211022213424398](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022213427092-220813539.png)

每当一个Redis实例被重新配置（reconfigured）—— 无论是被设置成主服务器、从服务器、又或者被设置成其他主 服务器的从服务器 —— Sentinel 都会向被重新配置的实例发送一个CONFIG REWRITE命令，从而确保这些配置会持 久化在硬盘里。

## Sentinel选举规则

Sentinel使用以下规则来选择新的主服务器： 

1）在失效主服务器属下的从服务器当中，那些被标记为主观下线、已 断线、或者最后一次回复PING命令的时间大于五秒钟的从服务器都会被淘汰。 

2）在失效主服务器属下的从服务器 当中，那些与失效主服务器连接断开的时长超过down-after选项指定的时长十倍的从服务器都会被淘汰。 

3）在经历 了以上两轮淘汰之后剩下来的从服务器中，我们选出复制偏移量（replication offset）最大的那个从服务器作为新的主服务器；如果复制偏移量不可用，或者从服务器的复制偏移量相同，那么带有最小运行ID的那个从服务器成为新的 主服务器。

## sentinel多实例实战

| 角色         | 主机 | IP        | 端口 |
| ------------ | ---- | --------- | ---- |
| 主库 master  | db01 | 10.0.0.51 | 6379 |
| 从库 slave01 | db01 | 10.0.0.51 | 6380 |
| 从库 slave02 | db01 | 10.0.0.51 | 6381 |

```bash
## 配置文件
vim /etc/redis/6379.conf

daemonize yes
port 6379
logfile /etc/redis/redis.log
pidfile /etc/redis/6379.pid
protected-mode no
bind 127.0.0.1
dir /etc/redis/
dbfilename dump.rdb

vim /etc/redis/6380.conf
daemonize yes
port 6380
logfile /etc/redis/redis.log
pidfile /etc/redis/6380.pid
protected-mode no
bind 127.0.0.1
dir /etc/redis/
dbfilename dump.rdb

vim /etc/redis/6381.conf
daemonize yes
port 6381
logfile /etc/redis/redis.log
pidfile /etc/redis/6381.pid
protected-mode no
bind 127.0.0.1
dir /etc/redis/
dbfilename dump.rdb


###加入systemctl 启动
[root@db01 system]# cat 6379.service 
[Unit]
Description=Redis Server
[Install]
WantedBy=multi-user.target
[Service]
Type=forking
ExecStart=/app/redis/src/redis-server /etc/redis/6379.conf
ExecStop=/app/redis/src/redis-cli -p 6379 shutdown
PrivateTmp=true


[root@db01 system]# cat 6380.service 
[Unit]
Description=Redis Server
[Install]
WantedBy=multi-user.target
[Service]
Type=forking
ExecStart=/app/redis/src/redis-server /etc/redis/6380.conf
ExecStop=/app/redis/src/redis-cli -p 6380 shutdown
PrivateTmp=true


[root@db01 system]# cat 6381.service 
[Unit]
Description=Redis Server
[Install]
WantedBy=multi-user.target
[Service]
Type=forking
ExecStart=/app/redis/src/redis-server /etc/redis/6381.conf
ExecStop=/app/redis/src/redis-cli -p 6381 shutdown
PrivateTmp=true


## 启动
[root@db01 system]# systemctl start 6379
[root@db01 system]# systemctl start 6380
[root@db01 system]# systemctl start 6381

################################################################ 先做主从复制
#查看主从状态
127.0.0.1:6379> INFO replication
# Replication
role:master
connected_slaves:0

#开启主从1
127.0.0.1:6380> SLAVEOF 127.0.0.1 6379
127.0.0.1:6380> INFO replication
# Replication
role:slave
master_host:127.0.0.1
master_port:6379
master_link_status:up

#开启主从2
127.0.0.1:6381> SLAVEOF 127.0.0.1 6379
127.0.0.1:6381> INFO replication
# Replication
role:slave
master_host:127.0.0.1
master_port:6379
master_link_status:up

## 主库查看主从info
127.0.0.1:6379> INFO replication
# Replication
role:master
connected_slaves:2
slave0:ip=127.0.0.1,port=6380,state=online,offset=98,lag=0
slave1:ip=127.0.0.1,port=6381,state=online,offset=98,lag=1

## 主库查看连接的客户端
127.0.0.1:6379> CLIENT LIST
## 从库1
id=4 addr=127.0.0.1:34209 laddr=127.0.0.1:6379 fd=7 name= age=107 idle=1 flags=S db=0
sub=0 psub=0 multi=-1 qbuf=0 qbuf-free=0 argv-mem=0 obl=0 oll=0 omem=0 tot-mem=20512
events=r cmd=replconf user=default redir=-1
## 从库2
id=5 addr=127.0.0.1:38441 laddr=127.0.0.1:6379 fd=8 name= age=67 idle=1 flags=S db=0
sub=0 psub=0 multi=-1 qbuf=0 qbuf-free=0 argv-mem=0 obl=0 oll=0 omem=0 tot-mem=20512
events=r cmd=replconf user=default redir=-1
## 客户端连接
id=6 addr=127.0.0.1:39432 laddr=127.0.0.1:6379 fd=9 name= age=39 idle=1 flags=N db=0
sub=0 psub=0 multi=-1 qbuf=26 qbuf-free=40928 argv-mem=10 obl=0 oll=0 omem=0 totmem=61466
events=r cmd=client user=default redir=-1

## 创建sentinel工作目录
[root@db01 ~]# mkdir /etc/redis_sentinel

## 配置sentinel
[root@db01 ~]# vim /etc/redis_sentinel/26380.conf
daemonize yes
port 26380
dir /etc/redis_sentinel
sentinel monitor class 127.0.0.1 6379 1
sentinel down-after-milliseconds class 5000

## 启动sentinel
[root@db01 ~]# redis-sentinel /etc/redis_sentinel/26380.conf

## 检查启动端口
[root@db01 ~]# netstat -lntup|grep 26380
tcp 0 0 0.0.0.0:26380 0.0.0.0:* LISTEN
129611/redis-sentin
tcp6 0 0 :::26380 :::* LISTEN
129611/redis-sentin
```

## Sentinel 管理命令

```bash
127.0.0.1:26380> PING
PONG

## 查看主库信息
127.0.0.1:26381> SENTINEL masters

## 查看所有从库信息
127.0.0.1:26381> SENTINEL slaves class
class 指 sentinel配置文件中的集群名

## 查看指定集群名称的主库 ip 和 端口
127.0.0.1:26381> SENTINEL get-master-addr-by-name class
1) "127.0.0.1"
2) "6381"

## sentinel重置指定集群名
127.0.0.1:26381> SENTINEL reset class

## 强制故障转移
127.0.0.1:26381> SENTINEL failover class
```

#Redis高可用集群-Cluster

![image-20211024214625680](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211024214628987-105656040.png)

将多套主从复制集群，通过slots平均分配建立关联 

槽位（哈希槽）

总共：16384个（0-16383） 

作用：存储数据 

如何存取？

```bash
set name zls
# 1.通过CRC16算法跟key（name）计算出一个数值
# 2.将该数据，和16383进行取模
# 3.取模之后，得到一个槽位值 2222
# 4.将数据存放到2222的槽位中
# 5.请求发送到C上，C发现没有2222槽位，将请求转发给A集群

get name
# 1.通过CRC16算法跟key（name）计算出一个数值
# 2.将该数据，和16383进行取模
# 3.取模之后，得到一个槽位值 2222
# 4.连接到任意一个节点，读取槽位中的数据，如果该节点没有指定槽位，则转发请求
```

## Redis高可用集群Cluster部署

```bash
## 创建redis的工作目录及配置文件存放目录
[root@db01 ~]# mkdir -p /etc/redis/{6379,6380}
[root@db02 ~]# mkdir -p /etc/redis/{6379,6380}
[root@db03 ~]# mkdir -p /etc/redis/{6379,6380}

## 编辑redis配置文件
[root@db01 ~]# vim /etc/redis/6379/redis.conf
port 6379
daemonize yes
dir /etc/redis/6379/
dbfilename dump.rdb
bind 172.16.1.51 127.0.0.1
pidfile /etc/redis/6379/redis.pid
logfile /etc/redis/6379/redis.log
protected-mode no

[root@db01 ~]# vim /etc/redis/6380/redis.conf
port 6380
daemonize yes
dir /etc/redis/6380/
dbfilename dump.rdb
bind 172.16.1.51 127.0.0.1
pidfile /etc/redis/6380/redis.pid
logfile /etc/redis/6380/redis.log
protected-mode no

[root@db02 ~]# cat /etc/redis/6380/redis.conf
port 6380
daemonize yes
dir /etc/redis/6380/
dbfilename dump.rdb
bind 172.16.1.52 127.0.0.1
pidfile /etc/redis/6380/redis.pid
logfile /etc/redis/6380/redis.log
protected-mode no

[root@db02 ~]# cat /etc/redis/6379/redis.conf
port 6379
daemonize yes
dir /etc/redis/6379/
dbfilename dump.rdb
bind 172.16.1.52 127.0.0.1
pidfile /etc/redis/6379/redis.pid
logfile /etc/redis/6379/redis.log
protected-mode no

[root@db03 ~]# cat /etc/redis/6380/redis.conf
port 6380
daemonize yes
dir /etc/redis/6380/
dbfilename dump.rdb
bind 172.16.1.53 127.0.0.1
pidfile /etc/redis/6380/redis.pid
logfile /etc/redis/6380/redis.log
protected-mode no

[root@db03 ~]# cat /etc/redis/6379/redis.conf
port 6379
daemonize yes
dir /etc/redis/6379/
dbfilename dump.rdb
bind 172.16.1.53 127.0.0.1
pidfile /etc/redis/6379/redis.pid
logfile /etc/redis/6379/redis.log
protected-mode no

## 启动redis
[root@db01 ~]# redis-server /etc/redis/6379/redis.conf
[root@db01 ~]# redis-server /etc/redis/6380/redis.conf
[root@db02 ~]# redis-server /etc/redis/6379/redis.conf
[root@db02 ~]# redis-server /etc/redis/6380/redis.conf
[root@db03 ~]# redis-server /etc/redis/6379/redis.conf
[root@db03 ~]# redis-server /etc/redis/6380/redis.conf

## 做Cluster集群
# 1.修改配置文件（所有节点）
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000

# 2.重启
[root@db01 ~]# redis-cli -p 6379 shutdown
[root@db01 ~]# redis-cli -p 6380 shutdown
[root@db02 ~]# redis-cli -p 6379 shutdown
[root@db02 ~]# redis-cli -p 6380 shutdown
[root@db03 ~]# redis-cli -p 6379 shutdown
[root@db03 ~]# redis-cli -p 6380 shutdown

# 3.创建集群
## 老版本
redis-trib.rb create --replicas 1 172.16.1.51:6379 172.16.1.52:6379 172.16.1.53:6379 172.16.1.51:6380 172.16.1.52:6380 172.16.1.53:6380

## 新版本
redis-cli --cluster create 172.16.1.51:6379 172.16.1.52:6379 172.16.1.53:6379 172.16.1.51:6380 172.16.1.52:6380 172.16.1.53:6380 --cluster-replicas 1

# 4.连接集群做测试
[root@db01 ~]# redis-cli -c
127.0.0.1:6379> KEYS *
(empty array)
127.0.0.1:6379> set age 18
OK
127.0.0.1:6379> set name zls
-> Redirected to slot [5798] located at 172.16.1.52:6379
OK
172.16.1.52:6379> KEYS *
1) "name"
172.16.1.52:6379> get age
-> Redirected to slot [741] located at 172.16.1.51:6379
"18"
172.16.1.51:6379> KEYS *
1) "age"

# 5.查看集群信息
[root@db01 ~]# redis-cli -p 6379 cluster nodes |grep master
88b78aadd1086cba9c3a4470cd5d229fa876831f 172.16.1.51:6379@16379 myself,master - 01634982038000 1 connected 0-5460
026857716b61a220ca7ad7229739a031840c89d6 172.16.1.52:6379@16379 master - 01634982040585 2 connected 5461-10922
aff47c84f5b209a76281edb773a8bdeb2dcaa71c 172.16.1.53:6379@16379 master - 01634982039577 3 connected 10923-16383

[root@db01 ~]# redis-cli -p 6379 cluster nodes |grep slave
63c8334e0edc79c7809f2024e1becb661a8df9f4 172.16.1.52:6380@16380 slave 88b78aadd1086cba9c3a4470cd5d229fa876831f 0 1634982044000 1 connected
5dc37ce19b291dad13d1e7019cf10cd51e529e19 172.16.1.53:6380@16380 slave 026857716b61a220ca7ad7229739a031840c89d6 0 1634982044622 2 connected
1b10887f579eb8d26489ee718e8c8eb7f30044ce 172.16.1.51:6380@16380 slave aff47c84f5b209a76281edb773a8bdeb2dcaa71c 0 1634982044000 3 connected
```

## 添加Cluster节点

```bash
## 先添加主节点（在主节点上执行）
## 老版本
[root@db01 ~]# redis-trib.rb add-node 172.16.1.52:7006 172.16.1.51:7000

## 新版本
[root@db04 ~]# redis-cli --cluster add-node 172.16.1.54:6379 172.16.1.51:6379
>>> Adding node 172.16.1.54:6379 to cluster 172.16.1.51:6379
>>> Performing Cluster Check (using node 172.16.1.51:6379)
M: 88b78aadd1086cba9c3a4470cd5d229fa876831f 172.16.1.51:6379
slots:[0-5460] (5461 slots) master
1 additional replica(s)
M: 026857716b61a220ca7ad7229739a031840c89d6 172.16.1.52:6379
slots:[5461-10922] (5462 slots) master
1 additional replica(s)
M: aff47c84f5b209a76281edb773a8bdeb2dcaa71c 172.16.1.53:6379
slots:[10923-16383] (5461 slots) master
1 additional replica(s)
S: 63c8334e0edc79c7809f2024e1becb661a8df9f4 172.16.1.52:6380
slots: (0 slots) slave
replicates 88b78aadd1086cba9c3a4470cd5d229fa876831f
S: 5dc37ce19b291dad13d1e7019cf10cd51e529e19 172.16.1.53:6380
slots: (0 slots) slave
replicates 026857716b61a220ca7ad7229739a031840c89d6
S: 1b10887f579eb8d26489ee718e8c8eb7f30044ce 172.16.1.51:6380
slots: (0 slots) slave
replicates aff47c84f5b209a76281edb773a8bdeb2dcaa71c
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
>>> Send CLUSTER MEET to node 172.16.1.54:6379 to make it join the cluster.
[OK] New node added correctly.

[root@db04 ~]# redis-cli cluster nodes|grep master
026857716b61a220ca7ad7229739a031840c89d6 172.16.1.52:6379@16379 master - 01634983160000 2 connected 5461-10922
c8845ee6e862e29274940d371f4009f983582e35 172.16.1.54:6379@16379 myself,master - 01634983162000 0 connected
88b78aadd1086cba9c3a4470cd5d229fa876831f 172.16.1.51:6379@16379 master - 01634983162000 1 connected 0-5460
aff47c84f5b209a76281edb773a8bdeb2dcaa71c 172.16.1.53:6379@16379 master - 01634983162000 3 connected 10923-16383
## 注意：需要保存54的master id，发现54的主节点上，没有槽位
```

## 重新分配槽位

```bash
## 老版本
[root@db01 ~]# redis-trib.rb reshard 127.0.0.1:7000
## 新版本
[root@db04 ~]# redis-cli --cluster reshard 172.16.1.51:6379
>>> Performing Cluster Check (using node 172.16.1.51:6379)
M: 88b78aadd1086cba9c3a4470cd5d229fa876831f 172.16.1.51:6379
slots:[0-5460] (5461 slots) master
1 additional replica(s)
M: 026857716b61a220ca7ad7229739a031840c89d6 172.16.1.52:6379
slots:[5461-10922] (5462 slots) master
1 additional replica(s)
M: aff47c84f5b209a76281edb773a8bdeb2dcaa71c 172.16.1.53:6379
slots:[10923-16383] (5461 slots) master
1 additional replica(s)
S: 63c8334e0edc79c7809f2024e1becb661a8df9f4 172.16.1.52:6380
slots: (0 slots) slave
replicates 88b78aadd1086cba9c3a4470cd5d229fa876831f
S: 5dc37ce19b291dad13d1e7019cf10cd51e529e19 172.16.1.53:6380
slots: (0 slots) slave
replicates 026857716b61a220ca7ad7229739a031840c89d6
M: c8845ee6e862e29274940d371f4009f983582e35 172.16.1.54:6379
slots: (0 slots) master
S: 1b10887f579eb8d26489ee718e8c8eb7f30044ce 172.16.1.51:6380
slots: (0 slots) slave
replicates aff47c84f5b209a76281edb773a8bdeb2dcaa71c
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.

## 你想要移出多少个槽位 5000个
How many slots do you want to move (from 1 to 16384)? 5000

## 想要给哪个节点分配槽位 （新master的ID 54）
What is the receiving node ID? c8845ee6e862e29274940d371f4009f983582e35

## 下面两个选项
all: 从所有节点中取出，槽位
done：从单个节点中，取出槽位
Please enter all the source node IDs.
Type 'all' to use all the nodes as source nodes for the hash slots.
Type 'done' once you entered all the source nodes IDs.
Source node #1: all

## 准备移动5000个槽位
Ready to move 5000 slots.

## 是否按照上面的5000个计划分配
Do you want to proceed with the proposed reshard plan (yes/no)? yes

## 查看分配状态
[root@db04 ~]# redis-cli cluster nodes|grep master
026857716b61a220ca7ad7229739a031840c89d6 172.16.1.52:6379@16379 master - 01634984011576 2 connected 7128-10922
c8845ee6e862e29274940d371f4009f983582e35 172.16.1.54:6379@16379 myself,master - 01634984010000 7 connected 0-1665 5461-7127 10923-12588
88b78aadd1086cba9c3a4470cd5d229fa876831f 172.16.1.51:6379@16379 master - 01634984011576 1 connected 1666-5460
aff47c84f5b209a76281edb773a8bdeb2dcaa71c 172.16.1.53:6379@16379 master - 01634984011000 3 connected 12589-16383
```

## 添加从节点

```bash
## 老版本
[root@db01 ~]# redis-trib.rb add-node --slave --master-id f4e3ce12a9aa1fe741634e74b88bb8b70b414f51 172.16.1.52:7007 172.16.1.51:7000

## 新版本
[root@db04 ~]# redis-cli --cluster add-node --cluster-slave --cluster-master-id c8845ee6e862e29274940d371f4009f983582e35 172.16.1.54:6380 172.16.1.51:6379
>>> Adding node 172.16.1.54:6380 to cluster 172.16.1.51:6379
>>> Performing Cluster Check (using node 172.16.1.51:6379)
M: 88b78aadd1086cba9c3a4470cd5d229fa876831f 172.16.1.51:6379
slots:[1666-5460] (3795 slots) master
1 additional replica(s)
M: 026857716b61a220ca7ad7229739a031840c89d6 172.16.1.52:6379
slots:[7128-10922] (3795 slots) master
1 additional replica(s)
M: aff47c84f5b209a76281edb773a8bdeb2dcaa71c 172.16.1.53:6379
slots:[12589-16383] (3795 slots) master
1 additional replica(s)
S: 63c8334e0edc79c7809f2024e1becb661a8df9f4 172.16.1.52:6380
slots: (0 slots) slave
replicates 88b78aadd1086cba9c3a4470cd5d229fa876831f
S: 5dc37ce19b291dad13d1e7019cf10cd51e529e19 172.16.1.53:6380
slots: (0 slots) slave
replicates 026857716b61a220ca7ad7229739a031840c89d6
M: c8845ee6e862e29274940d371f4009f983582e35 172.16.1.54:6379
slots:[0-1665],[5461-7127],[10923-12588] (4999 slots) master
S: 1b10887f579eb8d26489ee718e8c8eb7f30044ce 172.16.1.51:6380
slots: (0 slots) slave
replicates aff47c84f5b209a76281edb773a8bdeb2dcaa71c
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
>>> Send CLUSTER MEET to node 172.16.1.54:6380 to make it join the cluster.
Waiting for the cluster to join

>>> Configure node as replica of 172.16.1.54:6379.
[OK] New node added correctly.
```

