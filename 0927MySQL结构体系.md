# MySQL体系结构

## 客户端与服务器

MySQL是一个C/S结构的应用

### MySQL的客户端

- **mysql：**连接mysql ，登录mysql，免交互
- **mysqldump：**导出数据，做备份
- **mysqladmin**：服务端的管理工具

### 图形化客户端

- Navicat
- SQLyog
- SQLmanager
- datagrip
- 各个开发语言的IDE

### MySQL的连接方式

- TCP/IP

```bash
mysql -uroot -p123 -h10.0.0.51
```

- Socket

```bash
mysql -uroot -p123 -S /app/mysql/tmp/mysql.sock
```

```bash
mysql -uroot -p123
socket连接方式（默认）
```

```bash
mysql -uroot -p123 -h10.0.0.51 -S /app/mysql/tmp/mysql.sock TCP/IP
mysql -uroot -p123 -S /app/mysql/tmp/mysql.sock -h10.0.0.51 TCP/IP
mysql -uroot -p123 -h127.0.0.1 TCP/IP
mysql -uroot -p123 -hlocalhost Socket
```

1.MySQL默认使用socket连接方式，原因：不用建立三次握手 
2.-h指定IP地址，一般是建立TCP连接，当主机域是localhost的时候，是socket连接 
3.-S指定socket文件路径，只能本地连接，不能远程连接 
4.-h和-S并存的时候，一般是TCP连接，当主机域是localhost的时候，是socket连接

## MySQL服务端的构成

**实例:**有一个进程 + 多个线程 + 预分配的内存结构

### mysqld的程序结构

![image-20210927174026261](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210927174026667-323736122.png)

####连接层 

1.提供两种连接方式（TCP、Socket） 
2.检验用户的合法性 
3.检查黑名单白名单（主机域） 
4.检验用户的权限 
5.提供一个单独的线程，将合法的语句交给SQL层处理

####SQL层 

1.检测语法 
2.检测语义（select、drop、delete、truncate、update.... DDL，DCL，DQL，DML） 
3.使用对应的解析器，来解析SQL语句
4.优化器，优化SQL语句（基础优化）
5.执行器：将优化好的SQL语句，交给执行器来执行

- 1.建立一个专用的线程，将要解析好的SQL语句，交给存储引擎层
- 2.接收存储引擎层，传递回，结构化成表的数据

6.如果前端有缓存，将查询出的数据，存放到缓存中（开发做）
7.将执行语句，保存到日志中（binlog）

#### 存储引擎层

1.接收SQL层传来的解析好的SQL语句
2.存储引擎层到磁盘上找对应的数据，将数据结构化成表的形式，返回给SQL层
3.提供一个专用的线程跟SQL层建立连接

#### MySQL的结构

- 逻辑结构

**段：**一张表，连续的多个区组成的 
**区：**连续的多个页组成，64个，一个区默认1M 
**页（块）：**存储用户真实数据，一个页默认大小16k 

MySQL的逻辑结构，就是数据库管理员的操作对象

```bash
库：存放所有表的
表：真实数据 + 元数据
元数据：用来描述真实数据的数据（information_schema）列 + 其它属性
列（字段field）：字段名 + 数据类型 + 约束 + 默认值...
行（记录record）：真实数据
```

- 物理结构

```bash
MySQL物理结构，就是最底层的数据文件
```

## MySQL的多实例

**什么是多实例**

**实例：**一个进程 + 多个线程 + 预分配的内存结构 
**多实例：**多个进程 + 多个线程 + 多个预分配的内存结构 
类似：windows 双开QQ 

**多实例的作用： **
1.避免一个实例挂了，导致其他业务不能使用 
2.避免所有的库表操作，全部记录到一个binlog中

**先决条件：**

- 多个配置文件
  - 多个数据目录
  - 多个socket文件
  - 多个端口
  - 多个pid文件

### 环境准备

| 主机名 | 外网IP    | 内网IP      | 安装包                                     |
| ------ | --------- | ----------- | ------------------------------------------ |
| db04   | 10.0.0.54 | 172.16.1.54 | mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz |

### 使用二进制安装

```bash
0.安装依赖
[root@db04 bin]# yum install -y libaio-devel
1.下载安装包
wget https://downloads.mysql.com/archives/get/p/23/file/mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz
2.解压
[root@db04 ~]# tar xf mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz
3.创建安装目录
[root@db04 ~]# mkdir /app
4.移动MySQL并改名
[root@db04 ~]# mv mysql-5.7.32-linux-glibc2.12-x86_64 /app/mysql-5.7.32
5.做软链接
[root@db04 ~]# ln -s /app/mysql-5.7.32 /app/mysql
6.创建MySQL系统用户
[root@db04 ~]# useradd mysql -s /sbin/nologin -M
7.创建多个data目录
[root@db04 ~]# mkdir -p /data/mysql330{6..8}
[root@db04 ~]# tree /data
/data
├── mysql3306
├── mysql3307
└── mysql3308
8.进入初始化目录
[root@db04 ~]# cd /app/mysql/bin/
9.创建多个配置文件
------------------------- 3306 -------------------------
[root@db04 bin]# vim /data/mysql3306/my.cnf
[mysqld]
port=3306
basedir=/app/mysql
datadir=/data/mysql3306/data
socket=/data/mysql3306/data/mysql.sock
pid_file=/data/mysql3306/data/mysql.pid
------------------------- 3307 -------------------------
[root@db04 bin]# vim /data/mysql3307/my.cnf
[mysqld]
port=3307
basedir=/app/mysql
datadir=/data/mysql3307/data
socket=/data/mysql3307/data/mysql.sock
pid_file=/data/mysql3307/data/mysql.pid
------------------------- 3308 -------------------------
[root@db04 bin]# vim /data/mysql3308/my.cnf
[mysqld]
port=3308
basedir=/app/mysql
datadir=/data/mysql3308/data
socket=/data/mysql3308/data/mysql.sock
pid_file=/data/mysql3308/data/mysql.pid
10.进入初始化
[root@db04 bin]# cd /app/mysql/bin/
11.初始化(本次使用的均是不创建初始密码的方式)
------------------------- 3306 -------------------------
[root@db04 bin]# ./mysqld --defaults-file=/data/mysql3306/my.cnf --initialize-insecure --user=mysql
--initialize-insecure：不创建初始密码
--initialize：初始密码
------------------------- 3307 -------------------------
[root@db04 bin]# ./mysqld --defaults-file=/data/mysql3307/my.cnf --initialize-insecure --user=mysql
------------------------- 3308 -------------------------
[root@db04 bin]# ./mysqld --defaults-file=/data/mysql3308/my.cnf --initialize-insecure --user=mysql
12.启动多实例
[root@db04 bin]# /app/mysql/bin/mysqld --defaults-file=/data/mysql3306/my.cnf --user=mysql &
[root@db04 bin]# /app/mysql/bin/mysqld --defaults-file=/data/mysql3307/my.cnf --user=mysql &
[root@db04 bin]# /app/mysql/bin/mysqld --defaults-file=/data/mysql3308/my.cnf --user=mysql &
13.查看端口
[root@db04 ~]# netstat -lntup|grep 330
tcp6       0      0 :::3306        :::*        LISTEN      8138/mysqld         
tcp6       0      0 :::3307        :::*        LISTEN      8192/mysqld         
tcp6       0      0 :::3308        :::*        LISTEN      8246/mysqld
```

### 管理多实例

```bash
# 1.启动管理
------------------------- 3306 -------------------------
[root@db04 ~]# vim /usr/lib/systemd/system/mysqld3306.service
[Unit]
Description=MySQL Server
Documentation=man:mysqld(8)
Documentation=https://dev.mysql.com/doc/refman/en/using-systemd.html
After=network.target
After=syslog.target
[Install]
WantedBy=multi-user.target
[Service]
User=mysql
Group=mysql
ExecStart=/app/mysql/bin/mysqld --defaults-file=/data/mysql3306/my.cnf
ExecStop=kill -HUP `cat /data/mysql3306/data/mysql.pid`
LimitNOFILE = 5000
------------------------- 3307 -------------------------
[root@db04 ~]# vim /usr/lib/systemd/system/mysqld3307.service
[Unit]
Description=MySQL Server
Documentation=man:mysqld(8)
Documentation=https://dev.mysql.com/doc/refman/en/using-systemd.html
After=network.target
After=syslog.target
[Install]
WantedBy=multi-user.target
[Service]
User=mysql
Group=mysql
ExecStart=/app/mysql/bin/mysqld --defaults-file=/data/mysql3307/my.cnf
ExecStop=kill -HUP `cat /data/mysql3307/data/mysql.pid`
LimitNOFILE = 5000
------------------------- 3308 -------------------------
[root@db04 ~]# vim /usr/lib/systemd/system/mysqld3308.service
[Unit]
Description=MySQL Server
Documentation=man:mysqld(8)
Documentation=https://dev.mysql.com/doc/refman/en/using-systemd.html
After=network.target
After=syslog.target
[Install]
WantedBy=multi-user.target
[Service]
User=mysql
Group=mysql
ExecStart=/app/mysql/bin/mysqld --defaults-file=/data/mysql3308/my.cnf
ExecStop=kill -HUP `cat /data/mysql3308/data/mysql.pid`
LimitNOFILE = 5000
## 启动
[root@db04 ~]# systemctl start mysqld330{6..8}
d
[root@db04 ~]# systemctl start mysqld3306
[root@db04 ~]# systemctl start mysqld3307
[root@db04 ~]# systemctl start mysqld3308
## 加入开机自启
[root@db04 ~]# systemctl enable mysqld330{6..8}
# 2.连接管理
## 添加环境变量
[root@db04 ~]# echo 'PATH="/app/mysql/bin:$PATH"' > /etc/profile.d/mysqld.sh
[root@db04 ~]# source /etc/profile
## 连接MySQL
[root@db04 ~]# mysql -uroot -S /data/mysql3306/data/mysql.sock
[root@db04 ~]# mysql -uroot -S /data/mysql3307/data/mysql.sock
[root@db04 ~]# mysql -uroot -S /data/mysql3308/data/mysql.sock


## 编辑启动文件
[root@db04 ~]# vim /usr/local/bin/mysql3306
mysql -uroot -S /data/mysql3306/data/mysql.sock
[root@db04 ~]# vim /usr/local/bin/mysql3307
mysql -uroot -S /data/mysql3307/data/mysql.sock
[root@db04 ~]# vim /usr/local/bin/mysql3308
mysql -uroot -S /data/mysql3308/data/mysql.sock
----------------------------------------连接需要密码时 -----------------------------------------------
[root@db04 ~]# vim /usr/local/bin/mysql3306
mysql -uroot -p  -S /data/mysql3306/data/mysql.sock          #-p后面＋空格，输入密码交互连接MySQL
[root@db04 ~]# vim /usr/local/bin/mysql3307
mysql -uroot -p  -S /data/mysql3307/data/mysql.sock          #-p后面＋空格，输入密码交互连接MySQL
[root@db04 ~]# vim /usr/local/bin/mysql3308
mysql -uroot -p  -S /data/mysql3308/data/mysql.sock          #-p后面＋空格，输入密码交互连接MySQL
-----------------------------------------------------------------------------------------------------
[root@db04 ~]# ll /usr/local/bin/
-rw-r--r-- 1 root root 48 Sep 27 20:08 mysql3306
-rw-r--r-- 1 root root 48 Sep 27 20:08 mysql3307
-rw-r--r-- 1 root root 48 Sep 27 20:09 mysql3308
## 授权启动文件
[root@db04 ~]# chmod +x /usr/local/bin/*
## 连接MySQL
[root@db04 ~]# mysql3306
[root@db04 ~]# mysql3307
[root@db04 ~]# mysql3308
```

