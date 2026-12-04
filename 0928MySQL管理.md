MySQL命令行中只要含有password的语句，就无法在history中记载，

# MySQL配置管理

## MySQL用户权限管理

### Linux中用户管理

```bash
# 1.增
useradd adduser
# 2.删
userdel
# 3.改
usermod
# 4.查
id cat /etc/passwd
```

### MySQL

```bash
# 1.增
mysql> create user dev@'%'(用户名@主机域);
mysql> create user dev2@'%'(用户名@主机域) identified by '123';
# 2.删
mysql> drop user test@'%'(用户名@主机域);
# 3.改
grant：修改权限 和 密码           #明确要被改密码的用户权限
show grants for '用户名'@'主机域'
grant 权限 on 库.表 to 用户名@主机域 identified by '密码';
#注意：有些MySQL版本，在用户不存在的情况下，不能直接grant，需要先create user，再grant(老版本5.7和新版本8.0)
set：修改密码
set password=PASSWORD('密码')     #修改当前登陆用户MySQL密码

update：啥都能改
#修改当前登陆用户MySQL5.6密码
update mysql.user set password=PASSWORD('密码') where user='用户名' and host='主机域';
flush privileges;
#修改当前登陆用户MySQL5.7密码
update mysql.user set authentication_string=PASSWORD('密码') where user='用户名' and host='主机域';
flush privileges;

mysqladmin
mysqladmin password
# 4.查
mysql> select user,host from mysql.user;
```

### 用户的定义

```bash
# 在MySQL中，用户：
用户名@主机域
# 用户的写法
root@'%'
root@'10.0.0.%'
root@'10.0.%.%'
root@'10.0.0.0/24' # 错误的写法
root@'10.0.0.0/255.255.255.0'
root@'localhost'
root@'10.0.0.5%'
```

### 用户密码管理

```bash
# 1.修改密码
[root@db02 ~]# mysqladmin -uroot -p password '123'
# 2.set
mysql> set password=PASSWORD('456');
# 3.update
mysql> update mysql.user set password=PASSWORD('123') where user='root' and
host='localhost';
Query OK, 0 rows affected (0.00 sec)
Rows matched: 1 Changed: 0 Warnings: 0
mysql> flush privileges;
Query OK, 0 rows affected (0.01 sec)
## 注意：flush privileges ，只有在update改用户密码的时候，才使用，这个SQL语句是全局的
# 4.grant
## 前提：首先要知道该用户的权限
mysql> show grants for dev@'%';
mysql> grant usage on *.* to 'dev'@'%' identified by '456';
mysql> select user,host,authentication_string from mysql.user;
+---------------+-----------+-------------------------------------------+
| user | host | authentication_string |
+---------------+-----------+-------------------------------------------+
| root | localhost | *23AE809DDACAF96AF0FD78ED04B6A265E05AA257 |
| mysql.session | localhost | *THISISNOTAVALIDPASSWORDTHATCANBEUSEDHERE |
| mysql.sys | localhost | *THISISNOTAVALIDPASSWORDTHATCANBEUSEDHERE |
| wp | % | *23AE809DDACAF96AF0FD78ED04B6A265E05AA257 |
+---------------+-----------+-------------------------------------------+
## MySQL5.7
mysql> update mysql.user set authentication_string=PASSWORD('123') where user='root'
and host='localhost';
mysql> flush privileges;
mysql> set authentication_string=PASSWORD('456');

```

### 用户权限管理

```bash
INSERT,SELECT, UPDATE, DELETE, CREATE, DROP, RELOAD, SHUTDOWN, PROCESS, FILE,
REFERENCES, INDEX, ALTER, SHOW DATABASES, SUPER, CREATE TEMPORARY TABLES, LOCK TABLES,
EXECUTE, REPLICATION SLAVE, REPLICATION CLIENT, CREATE VIEW, SHOW VIEW, CREATE
ROUTINE, ALTER ROUTINE, CREATE USER, EVENT, TRIGGER, CREATE TABLESPACE

                 #on mysql.user 
grant   all      on *.*          to         user@'host'       identified by'123';
      所有权限   授权对象       给哪个用户   用户名@主机域		   给用户密码（改密码）

*.* [当前MySQL实例中所有库下的所有表]
wordpress.* [当前MySQL实例中wordpress库中所有表（单库级别）]
wordpress.user [当前MySQL实例中wordpress库中的user表（单表级别）]
# 脱敏，脱离敏感信息
mysql> grant select(user,host) on mysql.user to dongge@'%' identified by '123';
## dongge@'localhost' 用户没有权限查询authentication_string 字段
ERROR 1143 (42000): SELECT command denied to user 'dongge'@'localhost' for column
'authentication_string' in table 'user'
## 一般情况
select,update,delete,insert 单库.*
select,update,insert 单库.*

```

### 思考问题

```bash
mysql> create database wordpress;
mysql> use wordpress;
mysql> create table t1 (id int);
mysql> create table t2 (id int);
mysql> create database blog;
mysql> create table blog.tb1 (id int);
mysql> show databases;
+--------------------+
| Database |
+--------------------+
| blog |
| wordpress |
+--------------------+
mysql> show tables from blog;
+----------------+
| Tables_in_blog |
+----------------+
| tb1 |
+----------------+
1 row in set (0.00 sec)
mysql> show tables from wordpress;
+---------------------+
| Tables_in_wordpress |
+---------------------+
| t1                  |
| t2 				 |
+---------------------+
## 给wordpress用户 授权select权限 针对 所有库所有表 密码123
1、grant select on *.* to wordpress@’10.0.0.5%’ identified by ‘123’;
## 给wordpress用户 授权 insert,delete,update 针对wordpress库下的所有表 密码123
2、grant insert,delete,update on wordpress.* to wordpress@’10.0.0.5%’ identified by
‘123’;
## 给wordpress用户 授权所有权限 针对wordpress库下的t1表 密码123
3、grant all on wordpress.t1 to wordpress@’10.0.0.5%’ identified by ‘123’;
# 问题：
1、对t1表的管理能力？ all
2、对t2表的管理能力？ select，insert，update，delete 1 + 2
3、对tb1表的管理能力？ select
# 总结：
1.权限不冲突的情况下，权限是可以叠加的
2.权限冲突的情况下，以最大的为准
3.在企业中，针对一个用户是不会这么授权的，固定，单库级别

```

## MySQL连接管理

- mysql

```bash
-u：指定用户
-p：指定密码
-P：指定端口
-S：指定socket文件
-h：指定主机ip
-e：免交互执行sql

连接到MySQL之后的命令：
\h:help，可以查看命令帮助 
\c:clear,结束当前命令， Ctrl + c(MySQL5.7)
\q:quit,退出MySQL  exit Ctrl + c(MySQL5.6)
\s:status 查看状态 
\u:use 切库 
\!:system 执行当前系统命令 
\.:source 导入sql文件 
\T：tee，导出数据
\G：格式化显示，以key：value的形式显示出结果
```

- mysqladmin

```bash
ping：检测MySQL是否存活，mysql is alive
status：查看MySQL状态
shutdown：停服务
variables：查看MySQL的默认参数（配置）

drop：删除数据库
[root@db03 ~]# mysqladmin -uroot -p123 drop blog

create：创建数据库
[root@db03 ~]# mysqladmin -uroot -p123 create zls

reload：重新加载配置
flush-log：刷新二进制日志，刷新 binlog
password：改密码

```

## MySQL启动和关闭流程

![image-20211006183705325](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211006183706386-875692751.png)

mysql.server 内置脚本（5.6二进制安装）

mysqld_safe

mysqld

```bash
# 1.启动命令：
/etc/init.d/mysqld start
service mysqld start
systemctl start mysqld
./mysqld_safe --defaults-file=/etc/my.cnf &
./mysqld --defaults-file=/etc/my.cnf &

# 2.关闭命令
/etc/init.d/mysqld stop
service mysqld stop
systemctl stop mysqld
mysqladmin shutdown

## dsb才用
kill -9 pid
killall mysqld
pkill mysqld
pkill -9 pid
```



##MySQL配置管理

![image-20211006183742494](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211006183750984-1445077005.png)

```bash
# 预编译：源码安装
cmake . -DCMAKE_INSTALL_PREFIX=/app/mysql-5.6.50 \
-DMYSQL_DATADIR=/app/mysql-5.6.50/data \
-DMYSQL_UNIX_ADDR=/app/mysql-5.6.50/tmp/mysql.sock \
-DDEFAULT_CHARSET=utf8 \
-DDEFAULT_COLLATION=utf8_general_ci \
-DWITH_EXTRA_CHARSETS=all \
-DWITH_INNOBASE_STORAGE_ENGINE=1 \
-DWITH_FEDERATED_STORAGE_ENGINE=1 \
-DWITH_BLACKHOLE_STORAGE_ENGINE=1 \
-DWITHOUT_EXAMPLE_STORAGE_ENGINE=1 \
-DWITH_ZLIB=bundled \
-DWITH_SSL=system \ ## 新版本需要使用系统的openssl
-DENABLED_LOCAL_INFILE=1 \
-DWITH_EMBEDDED_SERVER=1 \
-DENABLE_DOWNLOADS=1 \
-DWITH_DEBUG=0
# 配置文件
/etc/my.cnf
[mysqld]
basedir=/app/mysql
datadir=/data/mysql/data
socket=/tmp/mysql.sock
# 命令行
mysqld --basedir=/app/mysql --datadir=/tmp/data --socket=/opt/mysql.sock
```

**命令行优先级 > 配置文件 > 预编译**

配置文件： 
/etc/my.cnf server_id=10 
/etc/mysql/my.cnf server_id=20 
/app/mysql/my.cnf server_id=30 
--defaults-extra-file=/tmp/my.cnf 
~/.my.cnf serveri_id=50 

**注意：**如果启动命令 加上 **--defaults-file=配置文件** 只会读取，指定的配置文件，不读取其它配置文件

#### 思考问题

```bash
# cmake：
socket=/application/mysql/tmp/mysql.sock
## 命令行
--socket=/tmp/mysql.sock
## 配置文件
/etc/my.cnf中[mysqld]标签下：socket=/opt/mysql.sock
## --defaults-file
--defaults-file=/tmp/a.txt配置文件中[mysqld]标签下：socket=/tmp/test.sock
1./application/mysql/tmp/mysql.sock
2./tmp/mysql.sock
3./opt/mysql.sock
4./tmp/test.sock
mysqld --defaults-file=/tmp/a.txt --user=mysql --socket=/tmp/mysql.sock &

```

优先级

1.命令行

2.配置文件

- 1.~/.my.cnf
- 2.--defaults-extra-file=/tmp/my.cnf
- 3.$BASEDIR/my.cnf
- 4./etc/mysql/my.cnf
- 5./etc/my.cnf

3.cmake,预编译

## 配置文件的构成

[mysqld] [server]：服务端的配置 

[mysql]：客户端的配置（mysql） 

[mysqladmin]：客户端的配置（mysqladmin） 

[mysqldump]：客户端的配置（mysqldump） 

[client]：所有客户端的配置 

修改服务端配置需要重启服务，修改客户端配置，直接生效

