# MySQL 存储引擎

## 存储引擎介绍

![image-20211010195136440](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010195140500-331816089.png)

**MySQL引擎**： 可以理解为，MySQL的“文件系统”，只不过功能更加强大。 

**MySQL引擎功能**： 除了可以提供基本的 存取功能，还有更多功能事务功能、锁定、备份和恢复、优化以及特殊功能

## MySQL的存储引擎

**MySQL 提供以下存储引擎**: 
**01）InnoDB  **                                              **02）MyISAM **
03）MEMORY                                             04）ARCHIVE 
05）FEDERATED                                       06） EXAMPLE 
07）BLACKHOLE                                       08）MERGE 
09）NDBCLUSTER                                    10）CSV

```bash
# 查看存储引擎
mysql> show engines;

#查看innodb的表有哪些
mysql> select table_schema,table_name,engine from information_schema.tables where engine='innodb';

#查看myisam的表有哪些
mysql> select table_schema,table_name,engine from information_schema.tables where engine='myisam';

#查看当前MySQL默认的存储引擎
mysql> select @@default_storage_engine;
+--------------------------+
| @@default_storage_engine |
+--------------------------+
| InnoDB                   |
+--------------------------+
```

## innodb 和 myisam的区别

### 物理区别

```bash
#进入mysql目录
[root@db01~l]# cd /application/mysql/data/mysql
#查看所有user的文件
[root@db01 mysql]# ll user.*
-rw-rw---- 1 mysql mysql 10684 Mar 6 2017 user.frm
-rw-rw---- 1 mysql mysql 960 Aug 14 01:15 user.MYD
-rw-rw---- 1 mysql mysql 2048 Aug 14 01:15 user.MYI
#进入world目录
[root@db01 world]# cd /application/mysql/data/world/
#查看所有city的文件
[root@db01 world]# ll city.*
-rw-rw---- 1 mysql mysql 8710 Aug 14 16:23 city.frm
-rw-rw---- 1 mysql mysql 688128 Aug 14 16:23 city.ibd
```

![image-20211010195651172](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010195653948-333796399.png)

### innodb核心特性

**重点: MVCC 事务 行级锁 热备份 Crash Safe Recovery（自动故障恢复）**

#### 设置默认存储引擎

```bash
### /etc/my.cnf
[mysqld]
default_storage_engine=innodb
```

## InnoDB存储引擎表空间

![image-20211010195848846](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010195851250-1740126197.png)

### 共享表空间

```bash
-rw-r----- 1 mysql mysql 12582912 10月 9 10:29 ibdata1
mysql> show variables like '%path%';
+----------------------------------+------------------------+
| Variable_name | Value |
+----------------------------------+------------------------+
| innodb_data_file_path | ibdata1:12M:autoextend |
+----------------------------------+------------------------+
## MySQL 5.6中 共享表空间存储：
1.系统数据
2.undo
3.临时表
## MySQL5.7中，共享表空间
系统数据
## 扩展共享表空间
innodb_data_file_path=ibdata1:12M;ibdata2:50M:autoextend
```

### 独立表空间

```bash
```

### 企业案例

在没有备份数据的情况下，突然断电导致表损坏，打不开数据库。

![image-20211010200118195](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010200120262-334358985.png)

```bash
1.准备新环境 mysql的版本一致
2.拷贝物理数据
[root@db02 data]# scp -r world 172.16.1.51:/app/mysql/data/

3.授权
[root@db01 data]# chown mysql.mysql -R world/

4.知道表结构（管开发要建表语句）#删除外键
mysql> show create table world.city;

CREATE TABLE `city` (
`ID` int(11) NOT NULL AUTO_INCREMENT,
`Name` char(35) NOT NULL DEFAULT '',
`CountryCode` char(3) NOT NULL DEFAULT '',
`District` char(20) NOT NULL DEFAULT '',
`Population` int(11) NOT NULL DEFAULT '0',
PRIMARY KEY (`ID`),
KEY `CountryCode` (`CountryCode`),
KEY `idx_pop` (`Population`)
) ENGINE=InnoDB AUTO_INCREMENT=4080 DEFAULT CHARSET=latin1;

5.创建新表
CREATE TABLE `city_new` (
`ID` int(11) NOT NULL AUTO_INCREMENT,
`Name` char(35) NOT NULL DEFAULT '',
`CountryCode` char(3) NOT NULL DEFAULT '',
`District` char(20) NOT NULL DEFAULT '',
`Population` int(11) NOT NULL DEFAULT '0',
PRIMARY KEY (`ID`),
KEY `CountryCode` (`CountryCode`),
KEY `idx_pop` (`Population`)
) ENGINE=InnoDB AUTO_INCREMENT=4080 DEFAULT CHARSET=latin1;

5.删除新表的表空间
mysql> alter table city1 discard tablespace;

6.拷贝原来表的表空间
[root@db01 world]# cp -a city.ibd city_new.ibd

7.导入新的表空间
mysql> alter table city_new import tablespace;

8.物理删除原表
rm -rf city.*

9.更改表名
mysql> alter table city_new rename city;
mysql> show tables;
mysql> select * from world.city\G
```

## InnoDB核心特性-事务

主要针对DML语句

- insert
- update
- delete

一组数据操作执行步骤，这些步骤被视为一个工作单元: 1）用于对多个语句进行分组 2）可以在多个客户机并发访问 同一个表中的数据时使用

**事务的特性**

A：原子性 
C：一致性 
I：隔离性 
D：持久性

### 事务的操作语句

```bash
mysql> create table py(name varchar(10),money int);

begin
commit
rollback
savepoint 记录一个位置点，可以随时回滚到该位置点
rollback to savepoint 回滚都某个记录的位置点
release savepoint 删除位置点

##1.事务的开启
start transaction

### 成功的事务
begin
DML1
DML2
commit

### 失败的事务
begin
DML1
DML2
rollback
```

1.MySQL中默认开启 autocommit，自动提交 
2.MySQL在执行DML语句之后，就会自动开启一个事务

### 事务的隐式提交

1.在事务执行期间，如果执行了DDL或者DCL，都会提交上一个事务 
2.在事务执行期间，如果执行了begin 
3.在事务运行期间，执行锁定语句（lock tables、unlock tables） 
4.load data infile 
5.select for update 
6.在autocommit=1的时候

### 事务的隔离级别

```bash
mysql> show variables like '%iso%';
+---------------+-----------------+
| Variable_name | Value |
+---------------+-----------------+
| tx_isolation | REPEATABLE-READ | MySQL 默认隔离级别
+---------------+-----------------+

## 修改事务的隔离级别
### v/etc/my.cnf
transaction_isolation=read-uncommit

READ UNCOMMITTED（独立提交）  #更改后未提交也可以查看
允许事务查看其他事务所进行的未提交更改

READ COMMITTED               #更改提交后才可以查看
允许事务查看其他事务所进行的已提交更改

REPEATABLE READ******       #更改提交后必须刷新才可以查看
确保每个事务的 SELECT 输出一致
InnoDB 的默认级别

SERIALIZABLE               #一个事务未结束，其他事务无法进行
将一个事务的结果与其他事务完全隔离

```

