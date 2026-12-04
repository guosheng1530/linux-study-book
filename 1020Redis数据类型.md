#Redis数据类型

## 数据类型

- string 字符串类型
- hash哈希类型
- list列表类型
- set集合类型
- sorted set有序集合类型

## Redis库

0-15个库

登陆后默认是0库

select num ：切换到指定的库

## Redis通用操作

```bash
[root@db01 ~]# redis-cli -a 123
------------------------------- 危险 危险 危险 -------------------------------------------------------------------------------------
## 删除当前库内所有key
127.0.0.1:6379[1]> FLUSHDB
## 删除0-15库内所有key
127.0.0.1:6379[15]> FLUSHALL
## 查看所有key
127.0.0.1:6379> KEYS *
-------------------------------通用操作 ------------------------------------------------------------------------------------------

## 查看指定key
127.0.0.1:6379> KEYS dianzan
1) "dianzan"
## 判断key是否存在
127.0.0.1:6379> EXISTS k4 k1 k2
(integer) 3
127.0.0.1:6379> EXISTS k4 k1 k2 k11
(integer) 3
## 修改key名字
127.0.0.1:6379> rename k1 k11
## 查看key的类型
127.0.0.1:6379> TYPE k11
string
## 删除指定的key
127.0.0.1:6379> DEL k11
(integer) 1
## 查看key的生存时间
127.0.0.1:6379> TTL "PHPREDIS_SESSION:18852d33a1c686ef5b59d4d1b36986f2"
## 按毫秒设置生存时间（必须该key存在）
127.0.0.1:6379> PEXPIRE "PHPREDIS_SESSION:18852d33a1c686ef5b59d4d1b36986f2" 1420
## 按秒设置key生存时间
127.0.0.1:6379> EXPIRE "PHPREDIS_SESSION:dcd63fc3a008499e7b2699e5bed54adb" 10
## 取消生存时间
127.0.0.1:6379> PERSIST "PHPREDIS_SESSION:17d0f57ee588e69020d771babb8a9657"
```

## Redis字符串类型操作

```bash
--------------------------------------------------增 ------------------------------------------------------------------------
set key value
## 增 添加一个key
127.0.0.1:6379> set name {zls,cls,wls}
## 一次性创建多个key
127.0.0.1:6379> mset name zls age 18 gender male

----------------------------------------------------查 ------------------------------------------------------------------------------
## 查 查询一个key的value
127.0.0.1:6379> get name
"{zls,cls,wls}"

## 先查看一个key的值，然后修改该key值
127.0.0.1:6379> getset abc 5
"2"
## 创建一个key并按秒设置生存时间
127.0.0.1:6379> set "PHPREDIS_SESSION:dcd63fc3a008499e7b2699e5bed54adb" test ex 20
OK
127.0.0.1:6379> ttl "PHPREDIS_SESSION:dcd63fc3a008499e7b2699e5bed54adb"
(integer) 11
## 创建一个key并按毫秒设置生存时间
127.0.0.1:6379> set "PHPREDIS_SESSION:dcd63fc3a008499e7b2699e5bed54adb" test px 20
OK
127.0.0.1:6379> ttl "PHPREDIS_SESSION:dcd63fc3a008499e7b2699e5bed54adb"
(integer) 11
## 创建一个自增的key（一般企业用于点赞）
127.0.0.1:6379> INCR name 如果key不存在则创建，如果key存在，则增加里面的值，如果里面是字符
串，则报错
## 按照指定数字自增
127.0.0.1:6379> INCRBY num 2
(integer) 14
## 自减
127.0.0.1:6379> DECR num
## 按照指定数字自减
127.0.0.1:6379> DECRBY num 2
## 浮点型自增
127.0.0.1:6379> INCR shuzi
(integer) 1
127.0.0.1:6379> INCRBYFLOAT shuzi 0.1
"1.1"


------------------------------------------------------------- 改 ----------------------------------------------------------------
# append 不存在则创建，存在则追加
127.0.0.1:6379> APPEND name xxx
(integer) 5
127.0.0.1:6379> APPEND zxc xxx
(integer) 3
127.0.0.1:6379> get name
"31xxx"
127.0.0.1:6379> get zxc
"xxx"
# 按指定下标，修改字符串内容
127.0.0.1:6379> SETRANGE name 3 w
(integer) 5
127.0.0.1:6379> get name
"31xwx"
----------------------------------------------------------------------- 查 ----------------------------------------------------------
# 查看key长度
127.0.0.1:6379> STRLEN name
(integer) 5
# 按照范围查询字符串下标
127.0.0.1:6379> GETRANGE name 0 2
"31x"
# 按照毫秒查看生存时间
127.0.0.1:6379> EXPIRE name 1000
(integer) 1
127.0.0.1:6379> TTL name
(integer) 994
127.0.0.1:6379> TTL name
(integer) 994
127.0.0.1:6379> TTL name
(integer) 993
127.0.0.1:6379> PTTL name
(integer) 989377
# 查看多个key的值
127.0.0.1:6379> mget name age gender
1) "31xwx"
2) "18"
3) "male"
```

## hash类型操作

**应用场景：** 存储部分变更的数据，如用户信息，商品信息等。 最接近表结构的一种类型。

```bash
## 增
# hash类型创建key
127.0.0.1:6379> hset stu name zls age 18 gender male
127.0.0.1:6379> hmset stu2 name zls age 18 gender male
## 查
# 查询某个hash
127.0.0.1:6379> hget stu name
"zls"
127.0.0.1:6379> hget stu age
"18"
127.0.0.1:6379> HGETALL stu
1) "name"
2) "zls"
3) "age"
4) "18"
5) "gender"
6) "male"
127.0.0.1:6379> HMGET stu name age
1) "zls"
2) "18"
## 删
# 指定删除某个字段
127.0.0.1:6379> HDEL stu2 name
## 改
127.0.0.1:6379> hset fan hei 1 bai 1
(integer) 2
127.0.0.1:6379> HINCRBY fan hei 1
(integer) 2
127.0.0.1:6379> HINCRBY fan hei 1
(integer) 3
127.0.0.1:6379> HINCRBY fan hei 1
(integer) 4
127.0.0.1:6379> HINCRBY fan hei 1
(integer) 5
127.0.0.1:6379> HINCRBY fan hei 1
(integer) 6
127.0.0.1:6379> HINCRBY fan hei 1
(integer) 7
127.0.0.1:6379> HGETALL fan
1) "hei"
2) "7"
3) "bai"
4) "1"
```

## 列表类型操作

**消息队列系统：** 比如sina微博：在redis中我们的最新微博ID使用了常驻缓存，这是一直更新的。 但是做了限制不能超过5000个ID， 因此获取ID的函数会一只询问redis。 系统不会像传统方式那样“刷新”缓存，redis实例中的信息永远是一致的。 SQL 数据库（或是硬盘上的其他类型数据）只是在用户需要获取“很远”的数据时才会被触发，而主页或第一个评论页是不 会麻烦到硬盘上的数据库了。

```bash
## 增
# 创建list类型
127.0.0.1:6379> lpush stu zls
(integer) 1
127.0.0.1:6379> lpush stu cls
(integer) 2
127.0.0.1:6379> rpush stu tangzong

#追加一个value值，若key不存在，则不创建
127.0.0.1:6379> lpushx stu2 aaa

# linsert插入到指定字段的 前面或者后面
127.0.0.1:6379> linsert stu after cls donggie
(integer) 3
127.0.0.1:6379> linsert stu before cls donggie
(integer) 3
127.0.0.1:6379> LRANGE stu 0 3
1) "cls"
2) "donggie"
3) "zls"
127.0.0.1:6379> lrange stu 0 1
1) "cls"
2) "zls"
127.0.0.1:6379> lrange stu2 0 1
1) "tangzong"
2) "donggie"
127.0.0.1:6379> lrange stu 0 1
1) "cls"
2) "zls"
127.0.0.1:6379> lrange stu2 0 1
1) "tangzong"
2) "donggie"
127.0.0.1:6379> RPOPLPUSH stu stu2
"zls"
127.0.0.1:6379> LRANGE stu2 0 2
1) "zls"
2) "tangzong"
3) "donggie"

# 查看list长度
127.0.0.1:6379> LLEN stu
(integer) 1
127.0.0.1:6379> LLEN stu2
(integer) 3

## 删
127.0.0.1:6379> LRANGE stu 0 6
1) "zls"
2) "zls"
3) "zls"
4) "zls"
5) "zls"
6) "zls"
7) "cls"
127.0.0.1:6379> LREM stu 3 zls
(integer) 3
127.0.0.1:6379> LRANGE stu 0 6
1) "zls"
2) "zls"
3) "zls"
4) "cls"

## 保留指定元素，其余全部删除
127.0.0.1:6379> LRANGE stu 0 6
1) "zls"
2) "zls"
3) "zls"
4) "cls"
127.0.0.1:6379> LTRIM stu 2 3
OK
127.0.0.1:6379> LRANGE stu 0 6
1) "zls"
2) "cls"

## 查
127.0.0.1:6379> LPOP stu
"tangzong"
127.0.0.1:6379> RPOP stu
"donggie"
127.0.0.1:6379> LRANGE stu 0 3
1) "cls"
2) "zls"
127.0.0.1:6379> LINDEX stu -1
"cls"

## 改
127.0.0.1:6379> LRANGE stu 0 6
1) "zls"
2) "cls"
127.0.0.1:6379> LSET stu 0 tangzong
OK
127.0.0.1:6379> LRANGE stu 0 6
1) "tangzong"
2) "cls"

## 朋友圈
127.0.0.1:6379> lpush wechat_zls "jin tian you shuai le"
(integer) 1
127.0.0.1:6379> lpush wechat_zls "2 jin tian you shuai le"
(integer) 2
127.0.0.1:6379> lpush wechat_zls "3 jin tian you shuai le"
(integer) 3
127.0.0.1:6379> lrange wechat_zls 0 -1
1) "3 jin tian you shuai le"
2) "2 jin tian you shuai le"
3) "jin tian you shuai le"

```

## set 集合类型

在微博应用中，可以将一个用户所有的关注人存在一个集合中，将其所有粉丝存在一个集合。Redis还为集合提供了 求交集、并集、差集等操作，可以非常方便的实现如共同关注、共同喜好、二度好友等功能，对上面的所有集合操 作，你还可以使用不同的命令选择将结果返回给客户端还是存集到一个新的集合中。

```bash
## 增
127.0.0.1:6379> sadd zls_fan cls wls
(integer) 2
127.0.0.1:6379> sadd donggie cls tangzong
(integer) 2
## 删
# 删除指定的元素，返回删除数量
127.0.0.1:6379> SREM zls_fan cls
# 弹出元素，并且返回弹出的元素
127.0.0.1:6379> spop zls_fans
## 查
# 查询指定元素，如果存在返回1 如果不存在返回0
127.0.0.1:6379> SISMEMBER donggie cls
(integer) 1
127.0.0.1:6379> SISMEMBER donggie aaa
(integer) 0
# 查看集合中有几个元素
127.0.0.1:6379> SCARD zls_fan
(integer) 2
127.0.0.1:6379> SCARD donggie
(integer) 3
# 随机返回一个幸运观众
127.0.0.1:6379> srandmember donggie
"tangzong"
# 查看集合中所有元素
127.0.0.1:6379> SMEMBERS zls_fan
1) "bdls"
2) "cls"
3) "wls"
# 查看集合中的不同元素（差集）
127.0.0.1:6379> SDIFF donggie zls_fan
1) "tangzong"
2) "bdls"
# 取出两个集合中的不同元素，存到第三个集合中
127.0.0.1:6379> SDIFFSTORE tangzong_fan donggie zls_fan
(integer) 2
127.0.0.1:6379> SMEMBERS tangzong_fan
1) "tangzong"
2) "bdls"
# 共同好友（交集）
127.0.0.1:6379> SINTER donggie zls_fan
1) "cls"
# 并集
127.0.0.1:6379> sunion donggie zls_fan
1) "tangzong"
2) "bdls"
3) "cls"
4) "wls"
# 取交集存入第三个集合中
127.0.0.1:6379> SINTERSTORE zwy donggie zls_fan
(integer) 1
127.0.0.1:6379> SMEMBERS zwy
1) "cls"
# 取并集存入第三个集合
127.0.0.1:6379> SUNIONSTORE wz donggie zls_fan
(integer) 4
127.0.0.1:6379> SMEMBERS wz
1) "tangzong"
2) "bdls"
3) "cls"
4) "wls"
## 改
127.0.0.1:6379> SMOVE zls_fan donggie bdls
(integer) 1
127.0.0.1:6379> SMEMBERS zls_fan
1) "cls"
2) "wls"
127.0.0.1:6379> SMEMBERS donggie
1) "bdls"
2) "tangzong"
3) "cls"

```

## 有序集合类型操作

**应用场景：** 排行榜应用，取TOP N操作 这个需求与上面需求的不同之处在于，前面操作以时间为权重，这个是以某个条件为权 重，比如按顶的次数排序，这时候就需要我们的sorted set出马了，将你要排序的值设置成sorted set的score，将具 体的数据设置成相应的value，每次只需要执行一条ZADD命令即可。

```bash
## 增
127.0.0.1:6379> zadd paihangbang 1 "liuyang" 2 "zls"
(integer) 2
# 显示排行，并且显示名次
127.0.0.1:6379> zrange myzset 0 -1 WITHSCORES
# 查看指定元素的排行
127.0.0.1:6379> zrank paihangbang liuyang
(integer) 0
127.0.0.1:6379> zrank paihangbang zls
(integer) 1
# 查看有几个元素
127.0.0.1:6379> zcard paihangbang
(integer) 2
# 按照score范围取值（返回的元素个数）
127.0.0.1:6379> zcount paihangbang 0 1
(integer) 1
# 查询指定元素的score
127.0.0.1:6379> zscore paihangbang li4
"4"
# 按照score范围取值（返回的是元素名）
127.0.0.1:6379> ZRANGEBYSCORE paihangbang 2 3
1) "zls"
2) "zhang3"
#-inf 表示第一个成员，+inf最后一个成员
#limit限制关键字
#2 3 是索引号
127.0.0.1:6379> zrangebyscore paihangbang -inf +inf limit 2 3
1) "zhang3"
2) "li4"
3) "wang5"
127.0.0.1:6379> zrangebyscore paihangbang -inf +inf limit 2 1
1) "zhang3"
# 使用score删除
127.0.0.1:6379> zremrangebyscore paihangbang 0 2 socre
(integer) 2
127.0.0.1:6379> zrangebyscore paihangbang -inf +inf
1) "zhang3"
2) "li4"
3) "wang5"
# 使用rank删除
127.0.0.1:6379> zremrangebyrank paihangbang 0 1
(integer) 1
# 按照分数排行
127.0.0.1:6379> zrevrange paihangbang 0 -1
1) "wang5"
2) "li4"
3) "zhang3"
# 按照分数排行 并打印分数（倒序）
127.0.0.1:6379> zrevrange paihangbang 0 -1 WITHSCORES
1) "wang5"
2) "5"
3) "li4"
4) "4"
5) "zhang3"
6) "3"
# 按照指定score 排序
127.0.0.1:6379> zrevrangebyscore paihangbang 5 3
1) "wang5"
2) "li4"
3) "zhang3"
# 按照指定score 排序 限制索引
127.0.0.1:6379> zrevrangebyscore paihangbang 5 3 limit 1 1
1) "li4"

```

