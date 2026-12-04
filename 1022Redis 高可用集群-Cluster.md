# Redis 高可用集群-Cluster

## Redis Cluster

1.在多酚片节点中，将16384个槽位，均匀分布到多个分片节点中 

2.存数据时，将key做crc16（key），然后和 16384进行取模，得出槽位值（0-16384之间） 

3.根据计算得出的槽位值，找到相对应的分片节点的主节点，存储到 相应槽位上 

4.如果客户端当时连接的节点不是将来要存储的分片节点，分片集群会将客户端连接切换至真正存储节点 进行数据存储 

高可用 在搭建集群时，会为每一个分片的主节点，对应一个从节点，实现slaveof功能，同时当主节点down，实现类 似于sentinel的自动failover的功能。

![image-20211022220449570](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211022220452463-755878103.png)

## 运行机制

所有的redis节点彼此互联(PING-PONG机制),内部使用二进制协议优化传输速度和带宽. 节点的fail是通过集群中超过 半数的master节点检测失效时才生效. 客户端与redis节点直连,不需要中间proxy层.客户端不需要连接集群所有节点, 连接集群中任何一个可用节点即可 把所有的物理节点映射到[0-16383]slot上,cluster 负责维护node<->slot<->key

## Redis Cluster 多实例实战

| 角色          | 主机 | IP        | 端口 |
| ------------- | ---- | --------- | ---- |
| 主库 master01 | db01 | 10.0.0.51 | 6379 |
| 主库 master02 | db01 | 10.0.0.51 | 6380 |
| 主库 master03 | db01 | 10.0.0.51 | 6381 |
| 从库 slave01  | db01 | 10.0.0.51 | 7379 |
| 从库 slave02  | db01 | 10.0.0.51 | 7380 |
| 从库 slave013 | db01 | 10.0.0.51 | 7381 |

### 先做主从

```bash
# 创建配置目录
mkdir -p /etc/redis/{6379,6380,6381,7379,7380,7381}
# 编辑配置文件
## ------------------------- 6379 -------------------------
cat > /etc/redis/6379/redis.conf << "EOF"
daemonize yes
logfile /etc/redis/6379/redis.log
pidfile /etc/redis/6379/redis.pid
dbfilename dump.rdb
dir /etc/redis/6379

bind 172.16.1.51 127.0.0.1
port 6379
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
EOF

## ------------------------- 6380 -------------------------
cat > /etc/redis/6380/redis.conf << "EOF"
daemonize yes
logfile /etc/redis/6380/redis.log
pidfile /etc/redis/6380/redis.pid
dbfilename dump.rdb
dir /etc/redis/6380

bind 172.16.1.51 127.0.0.1
port 6380
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
EOF

## ------------------------- 6381 -------------------------
cat > /etc/redis/6381/redis.conf << "EOF"
daemonize yes
logfile /etc/redis/6381/redis.log
pidfile /etc/redis/6381/redis.pid
dbfilename dump.rdb
dir /etc/redis/6381

bind 172.16.1.51 127.0.0.1
port 6381
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
EOF

## ------------------------- 7379 -------------------------
cat > /etc/redis/7379/redis.conf << "EOF"
daemonize yes
logfile /etc/redis/7379/redis.log
pidfile /etc/redis/7379/redis.pid
dbfilename dump.rdb
dir /etc/redis/7379

bind 172.16.1.51 127.0.0.1
port 7379
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
EOF

## ------------------------- 7380 -------------------------
cat > /etc/redis/7380/redis.conf << "EOF"
daemonize yes
logfile /etc/redis/7380/redis.log
pidfile /etc/redis/7380/redis.pid
dbfilename dump.rdb
dir /etc/redis/7380

bind 172.16.1.51 127.0.0.1
port 7380
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
EOF

## ------------------------- 7381 -------------------------
cat > /etc/redis/7381/redis.conf << "EOF"
daemonize yes
logfile /etc/redis/7381/redis.log
pidfile /etc/redis/7381/redis.pid
dbfilename dump.rdb
dir /etc/redis/7381

bind 172.16.1.51 127.0.0.1
port 7381
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
EOF

# 启动 6379,6380,6381,7379,7380,7381
redis-server /etc/redis/6379/redis.conf
redis-server /etc/redis/6380/redis.conf
redis-server /etc/redis/6381/redis.conf
redis-server /etc/redis/7379/redis.conf
redis-server /etc/redis/7380/redis.conf
redis-server /etc/redis/7381/redis.conf

## 查看端口
[root@db01 system]# netstat -lntup|grep redis-server
tcp 0 0 127.0.0.1:6379 0.0.0.0:* LISTEN 129832/redis-server
tcp 0 0 127.0.0.1:6380 0.0.0.0:* LISTEN 128389/redis-server
tcp 0 0 127.0.0.1:6381 0.0.0.0:* LISTEN 128402/redis-server
tcp 0 0 127.0.0.1:7379 0.0.0.0:* LISTEN 1903/redis-server 1
tcp 0 0 127.0.0.1:7380 0.0.0.0:* LISTEN 1913/redis-server 1
tcp 0 0 127.0.0.1:7381 0.0.0.0:* LISTEN 1920/redis-server 1

## 安装Cluster
[root@db01 system]# yum install ruby rubygems -y
[root@db01 system]# gem sources --remove https://rubygems.org/
[root@db01 system]# gem sources -a http://mirrors.aliyun.com/rubygems/
[root@db01 system]# gem install redis -v 3.3.3
Fetching: redis-3.3.3.gem (100%)
Successfully installed redis-3.3.3
Parsing documentation for redis-3.3.3
Installing ri documentation for redis-3.3.3
1 gem installed

## 老版本，创建集群命令
redis-trib.rb create --replicas 1 127.0.0.1:6379 127.0.0.1:6380 127.0.0.1:6381 127.0.0.1:7379 127.0.0.1:7380 127.0.0.1:7381

## 新版本，创建集群命令(含有密码)
redis-cli -a 123 --cluster create 127.0.0.1:6379 127.0.0.1:6380 127.0.0.1:6381 127.0.0.1:7379 127.0.0.1:7380 127.0.0.1:7381 --cluster-replicas 1

## 新版本，创建集群命令(没有密码)
redis-cli --cluster create 127.0.0.1:6379 127.0.0.1:6380 127.0.0.1:6381 127.0.0.1:7379 127.0.0.1:7380 127.0.0.1:7381 --cluster-replicas 1

[root@db01 redis]# redis-cli -p 7381 shutdown
[root@db01 redis]# redis-cli -p 7380 shutdown
[root@db01 redis]# redis-cli -p 7379 shutdown
[root@db01 redis]# redis-cli -p 6379 shutdown
[root@db01 redis]# redis-cli -p 6380 shutdown
[root@db01 redis]# redis-cli -p 6381 shutdown

## 查看集群所有主库的信息
[root@db01 6379]# redis-cli -p 6379 -a 123 cluster nodes|grep master
## 查看集群中所有从库信息
[root@db01 6379]# redis-cli -p 6379 -a 123 cluster nodes|grep slave


redis-cli -p 7381 shutdown
redis-cli -p 7380 shutdown
redis-cli -p 7379 shutdown
redis-cli -p 6379 shutdown
redis-cli -p 6380 shutdown
redis-cli -p 6381 shutdown


vim /etc/redis/7381/redis.conf
vim /etc/redis/7380/redis.conf
vim /etc/redis/7379/redis.conf
vim /etc/redis/6379/redis.conf
vim /etc/redis/6380/redis.conf
vim /etc/redis/6381/redis.conf
```

