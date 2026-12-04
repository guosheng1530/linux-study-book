# Redis API

## 安装Python环境

```bash
[root@db01 ~]# yum install -y python3-devel

## 安装Python连接redis库
[root@db01 ~]# pip3 install redis
WARNING: Running pip install with root privileges is generally not a good idea. Try `pip3 install --user` instead.
Collecting redis
Downloading https://files.pythonhosted.org/packages/a7/7c/24fb0511df653cf1a5d938d8f5d19802a88cef255706fdda242ff97e91b7/redis-3.5.3-py2.py3-none-any.whl (72kB)
100% |████████████████████████████████| 81kB 13kB/s
Installing collected packages: redis
Successfully installed redis-3.5.3

## 导入redis库
>>> import redis

## redis连库命令设置为变量
>>> r=redis.StrictRedis(host='172.16.1.54',port='6379',db=0)

## 使用python在redis中设置key
>>> r.set('stu','cls')

## 使用python在redis中查看key
>>> r.get('age')
b'18'
>>> r.get('stu')
b'cls'

```

## Python连接Sentinel

```bash

port 6381
daemonize yes
dir /etc/redis/
dbfilename dump.rdb
bind 172.16.1.51 127.0.0.1
pidfile /etc/redis/6381.pid
logfile /etc/redis/6381.log
protected-mode no

## 连接redis 导入Sentinel库
>>> from redis.sentinel import Sentinel
sentinel = Sentinel([('172.16.1.51', 26380)], socket_timeout=0.1)

## 查看master节点
>>> sentinel.discover_master('myclass')
('172.16.1.51', 6381)

## 查看slave节点
>>> sentinel.discover_slaves('myclass')
[('172.16.1.51', 6383), ('172.16.1.51', 6382)]

## 做读写分离
>>> master=sentinel.master_for('myclass', socket_timeout=0.1)
>>> slave=sentinel.slave_for('myclass', socket_timeout=0.1)

>>> master.set('test','1')
True
>>> master.get('test','1')
Traceback (most recent call last):
File "<stdin>", line 1, in <module>
TypeError: get() takes 2 positional arguments but 3 were given
>>> slave.get('test','1')
Traceback (most recent call last):
File "<stdin>", line 1, in <module>
TypeError: get() takes 2 positional arguments but 3 were given
>>> slave.get('test')
b'1'
>>> slave.set('test2','2')
Traceback (most recent call last):
File "<stdin>", line 1, in <module>
File "/usr/local/lib/python3.6/site-packages/redis/client.py", line 1801, in set
return self.execute_command('SET', *pieces)
File "/usr/local/lib/python3.6/site-packages/redis/client.py", line 901, in execute_command
return self.parse_response(conn, command_name, **options)
File "/usr/local/lib/python3.6/site-packages/redis/client.py", line 915, in parse_response
response = connection.read_response()
File "/usr/local/lib/python3.6/site-packages/redis/sentinel.py", line 55, in read_response
return super(SentinelManagedConnection, self).read_response()
File "/usr/local/lib/python3.6/site-packages/redis/connection.py", line 756, in read_response
raise response
redis.exceptions.ReadOnlyError: You can't write against a read only replica.

```

## Python操作Cluster

```bash
[root@db01 ~]# pip3 install redis-py-cluster
WARNING: Running pip install with root privileges is generally not a good idea. Try `pip3 install --user` instead.
Collecting redis-py-cluster

Downloading
https://files.pythonhosted.org/packages/b2/96/153bbcf5dee29b52b2674e77a87ce864d381f721
51737317529b7de4f337/redis_py_cluster-2.1.3-py2.py3-none-any.whl (42kB)
100% |████████████████████████████████| 51kB 13kB/s
Requirement already satisfied: redis<4.0.0,>=3.0.0 in /usr/local/lib/python3.6/sitepackages
(from redis-py-cluster)
Installing collected packages: redis-py-cluster
Successfully installed redis-py-cluster-2.1.3

## 导入库文件
## Python3.6.4
from rediscluster import StrictRedisCluster
## python 3.6.8
>>> from rediscluster import RedisCluster

## 设置连接redis cluster配置
startup_nodes = [{"host": "172.16.1.51", "port": "6379"}]
rc = StrictRedisCluster(startup_nodes=startup_nodes, decode_responses=True)

## Python在cluster中设置key
>>> rc.set('abc','123')
True

## python在cluster中查询key
>>> rc.get('abc')
'123'

```

## Redis常见故障

**缓存穿透** 

**概念:** 访问一个不存在的key，缓存不起作用，请求会穿透到DB，流量大时DB会挂掉。 

**解决方案:** 采用布隆过滤器，使用一个足够大的bitmap，用于存储可能访问的key，不存在的key直接被过滤； 访问 key未在DB查询到值，也将空值写进缓存，但可以设置较短过期时间。 

**缓存雪崩** 

**概念:** 大量的key设置了相同的过期时间，导致在缓存在同一时刻全部失效，造成瞬时DB请求量大、压力骤增，引起 雪崩。 

**解决方案:** 可以给缓存设置过期时间时加上一个随机值时间，使得每个key的过期时间分布开来，不会集中在同一时刻 失效。 

**缓存击穿** 

**概念:** 一个存在的key，在缓存过期的一刻，同时有大量的请求，这些请求都会击穿到DB，造成瞬时DB请求量大、压 力骤增。 

**解决方案:** 在访问key之前，采用SETNX（set if not exists）来设置另一个短期key来锁住当前key的访问，访问结束再 删除该短期key。

