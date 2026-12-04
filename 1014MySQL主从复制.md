# MySQL主从复制

## 为什么要做主从复制？

1）传统主从复制，不能用来做备份 

2）延时从库，可以做备份 

3）主要解决性能问题，分担主库压力 

**作用：**复制是 MySQL 的一项功能，允许服务器将更改从一个实例复制到另一个实例。

## 主从复制前提条件

1）至少有两个实例

2）主库

- 开启binlog
- server_id 越小越好，但不能等于零
- 要有主从复制用户

3）从库

- binlog 不开
- server_id 越小越好，但不能等于零，且不能跟主库一直，从库之间可以一致
- 不创建主从复制用户

## 主从复制的原理 

![image-20211014205622096](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211014205626092-1648523150.png)

**文字解析：**

1）从库执行change master to语句，开启主从复制（IO线程和SQL线程） 

2）主库会开启一个dump线程 

3）从库会将change master to语句的信息，通过IO线程写入master.info 

4）读取master.info文件的信息（binlog名字和位置点） 

5）跟主库的dump线程建立连接，获取最新的binlog和位置点 

6）主库dump线程，去binlog中取出最新的数据返回给IO线程 

7）IO线程将数据，写入TCP/IP缓存，并写入realy-log中 

8）TCP/IP缓存，返回ACK给IO线程，IO线程继续连接dump线程，读取最新数据 

9）SQL线程先读取relay-log.info中上一次执行到的位置点数据 

10）去relay-log中找到最新位置点的数据，读取后将位置点记录到relay-log.info中

11）执行SQL语句

## 主从复制相关文件和线程

|      | 主库   | 从库                                                  |
| ---- | ------ | ----------------------------------------------------- |
| 文件 | binlog | master.info        relay-log.info           realy-log |
| 线程 | dump   | IO Thread           SQL Thread                        |

```bash
1）通过change master to语句告诉从库主库的ip，port，user，password，file，pos
2）从库通过start slave命令开启复制必要的IO线程和SQL线程
3）从库通过IO线程拿着change master to用户密码相关信息，连接主库，验证合法性
4）从库连接成功后，会根据binlog的pos问主库，有没有比这个更新的
5）主库接收到从库请求后，比较一下binlog信息，如果有就将最新数据通过dump线程给从库IO线程
6）从库通过IO线程接收到主库发来的binlog事件，存储到TCP/IP缓存中，并返回ACK更新master.info
7）将TCP/IP缓存中的内容存到relay-log中
8）SQL线程读取relay-log.info，读取到上次已经执行过的relay-log位置点，继续执行后续的relay-log日志，执行完成后，更新relay-log.info
```

## 传统复制

### 主库操作

```bash
# 1.修改配置文件
vim /etc/my.cnf
[mysqld]
server_id=1
log-bin=mysql-bin

# 2.创建主从复制用户
mysql> grant replication slave on *.* to rep@'10.0.0.5%' identified by '123';

# 3.查看master状态
mysql> show master status;
mysql-bin.000001 120
```

### 从库操作

```bash
# 1.修改配置文件
vim /etc/my.cnf
[mysqld]
server_id=2

# 2.change master 语句
change master to
master_host='10.0.0.51',
master_user='rep',
master_password='123',
master_log_file='mysql-bin.000001',
master_log_pos=120;

# 3.开启IO线程和SQL线程
start slave;

# 4.检查状态
show slave status\G
```

## 故障解析

### IO线程故障

```bash
#线程IO关闭
Slave_IO_Running: No

------------------------------------------------------报错 --------------------------------------------------------
## 建立连接是错误
Last_IO_Error: error connecting to master 'rep@172.16.1.51:3306' - retry-time: 60 retries: 1

## 建立连接后，读取binlog失败
Last_IO_Error: Got fatal error 1236 from master when reading data from binary log: 'Could not find first log file name in binary log index file'
-------------------------------------------------------------------------------------------------------------------

#原因：
-------------------------------------------------------------------------------------
可能位置  |  解决方法|
-------------------------------------------------------------------------------------
1.网络     ping 10.0.0.51    在从库上ping 主库IP
2.防火墙   检查防火墙 关闭防火墙，开启3306端口，firewall-cmd --list-all
3.端口     telnet 10.0.0.51 3306   telnet 主库IP 3306
4.用户名   根据grant命令.select user,host from mysql.user;
5.密码     grant replication slave on *.* to rep@'10.0.0.5%' identified by '123';   如果忘记，直接重新grant，update 改密码
6.文件名   ll /app/mysql/data cat /app/mysql/data/mysql-bin.index
```

### SQL线程故障

**主要问题：执行SQL语句的时候会报错：**

- **数据不一致导致：**

  - 主库有，从库没有

  ```bash
  Last_Error: Error 'Table 'aaa.aaa' doesn't exist' on query. Default database: 'aaa'. Query: 'insert into aaa values(331)'
  ```

  - 主库没有，从库有

  ```bash
  Last_Error: Error 'Can't create database 'xtra'; database exists' on query. Default database: 'xtra'. Query: 'create database xtra'
  ```

#### SQL线程故障解决方案

```bash
# 1.跳过一个错误指针 (治标不治本)
stop slave;
set global sql_slave_skip_counter=1;
start slave;

# 2.跳过错误代码 （治标不治本）
slave-skip-errors=1032,1062,1007,1050
################# 但是以上操作都是有风险存在的
-------------------------------------------------------------------------------------------------------------------
# 3.先让两边库数据保持一致

## 1）打点导出数据
[root@db01 ~]# mysqldump -uroot -p123 -A -R --triggers --master-data=1 --singletransaction > /tmp/full2.sql

## 2）将导出的数据传送给从库
[root@db01 ~]# scp /tmp/full2.sql 172.16.1.52:/tmp

## 3）在从库上导入主库数据
## 在从库上执行，给从库设置为只读
set global read_only=1; （只对普通用户生效，并且 select update insert）

[root@db02 ~]# mysql -uroot -p123 < /tmp/full2.sql

## 4）查找位置点
[root@db02 ~]# head -25 /tmp/full2.sql
CHANGE MASTER TO MASTER_LOG_FILE='mysql-bin.000012', MASTER_LOG_POS=97967;

## 5）执行change语句
change master to
master_host='10.0.0.51',
master_user='rep',
master_password='123',
master_log_file='mysql-bin.000012',
master_log_pos=97967;

## 6）开启slave
start slave;

## 查看状态
show slave status\G
```

## 延时从库

**作用：**可以用于数据备份或者恢复，但是该库不能提供服务，比较浪费资源

### 延时从库原理

![image-20211014211950201](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211014211952585-412435172.png)

**注意：**IO线程正常工作，所以主库的数据会被保存在 relay-log中

### 配置

```bash
change master to
master_host='10.0.0.51',
master_user='rep',
master_password='123',
master_log_file='mysql-bin.000012',
master_log_pos=612175,
master_delay=300;

## 全备之后的起始位置点
[root@db02 data]# cat relay-log.info
491696

## 结束位置点 relay log
502514

# 全备后数据修改起始位置点
502612

# 全备后数据修改结束位置点
612175

[root@db02 data]# mysqlbinlog --start-position=491696 --stop-position=502514 > /tmp/inc1.sql
[root@db02 data]# mysqlbinlog --start-position=502612 --stop-position=612175 > /tmp/inc2.sql

stop slave sql_thread;
```

## 半同步复制

![img](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211015180101591-1221614826.png)

5.5 出现概念，但是不建议使用，性能太差 
5.6出现group commit 组提交功能，来提升开启半同步复制的性能 
5.7更 加完善了，在group commit基础上出现了MGR 
5.7的增强半同步复制的新特性：after commit； after sync；

**作用：**主要是保证数据的一致性

**原因：**从库SQL线程，没有执行完SQL语句之前，会阻塞主库写入数据

### 部署

```bash
## 1.检查是否动态支持半同步复制(主库从库都要)
mysql> show global variables like 'have_dynamic_loading';
+----------------------+-------+
| Variable_name        | Value |
+----------------------+-------+
| have_dynamic_loading | YES   |
+----------------------+-------+

-------------------------------------------------------主库 -----------------------------------------------------
## 2.在主库上安装半同步插件
INSTALL PLUGIN rpl_semi_sync_master SONAME'semisync_master.so';

## 3.启动插件
SET GLOBAL rpl_semi_sync_master_enabled = 1;

## 4.设置超时时间
SET GLOBAL rpl_semi_sync_master_timeout = 1000;

## 5.永久生效
rpl_semi_sync_master_enabled=1
rpl_semi_sync_master_timeout=1000

## 6.检查
mysql>  show variables like'rpl%';
+-------------------------------------------+------------+
| Variable_name                             | Value      |
+-------------------------------------------+------------+
| rpl_semi_sync_master_enabled              | ON         |
| rpl_semi_sync_master_timeout              | 1000       |
| rpl_semi_sync_master_trace_level          | 32         |
| rpl_semi_sync_master_wait_for_slave_count | 1          |
| rpl_semi_sync_master_wait_no_slave        | ON         |
| rpl_semi_sync_master_wait_point           | AFTER_SYNC |
| rpl_stop_slave_timeout                    | 31536000   |
+-------------------------------------------+------------+

mysql> show global status like 'rpl_semi%';
+--------------------------------------------+-------+
| Variable_name                              | Value |
+--------------------------------------------+-------+
| Rpl_semi_sync_master_clients               | 0     |
| Rpl_semi_sync_master_net_avg_wait_time     | 0     |
| Rpl_semi_sync_master_net_wait_time         | 0     |
| Rpl_semi_sync_master_net_waits             | 0     |
| Rpl_semi_sync_master_no_times              | 0     |
| Rpl_semi_sync_master_no_tx                 | 0     |
| Rpl_semi_sync_master_status                | ON    |
| Rpl_semi_sync_master_timefunc_failures     | 0     |
| Rpl_semi_sync_master_tx_avg_wait_time      | 0     |
| Rpl_semi_sync_master_tx_wait_time          | 0     |
| Rpl_semi_sync_master_tx_waits              | 0     |
| Rpl_semi_sync_master_wait_pos_backtraverse | 0     |
| Rpl_semi_sync_master_wait_sessions         | 0     |
| Rpl_semi_sync_master_yes_tx                | 0     |
+--------------------------------------------+-------+

---------------------------------------------------从库 -----------------------------------------------------------
## 从库
# 1.安装插件
INSTALL PLUGIN rpl_semi_sync_slave SONAME'semisync_slave.so';
# 2.启动插件
SET GLOBAL rpl_semi_sync_slave_enabled = 1;
# 3.永久生效
rpl_semi_sync_slave_enabled =1
# 4.重启IO线程
mysql> stop slave io_thread;
mysql> start slave io_thread;

```

## 过滤复制

```bash
mysql> grant replication slave on wzry.* to wz_user@'%' identified by '123'; ERROR 1221 (HY000): Incorrect usage of DB GRANT and GLOBAL PRIVILEGES

## replication slave 权限是全局的，只能写*.*
```

### 主库设置

- **白名单：**
  - binlog-do-db 允许复制的库
  - 主库，只记录该指定库的，相关binlog

- **黑名单：**
  - binlog-ignore-db 不允许复制的库
  - 主库，只不记录该指定库的，相关binlog

### 从库设置

- **白名单：**
  - replicate-do-db 只复制的库
  - replicate-do-table 只复制某张表
  - replicate-wild-do-table 通过通配符或者正则表达式，匹配指定的表 进行复制

- **黑名单：**
  - replicate-ignore-db 除了指定的库，其它都复制 
  - replicate-ignore-table 除了指定的表，其它都复制 
  - replicate-wild-ignore-table 除了指定的，通过正则匹配到的表，其它都复制

```bash
## 添加主库的白名单
[root@db01 ~]# vim /etc/my.cnf
binlog-do-db=wzry

## 重启
/etc/init.d/mysqld restart

## 查看主库状态
mysql> show master status;
+------------------+----------+--------------+------------------+-------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+------------------+----------+--------------+------------------+-------------------+
| mysql-bin.000013 | 219      | wzry         |                  |                   |
+------------------+----------+--------------+------------------+-------------------+

## 新版本支持写法
binlog-do-db=wzry,lol

## 老版本不支持
binlog-do-db=wzry,lol
## 需要写成：
binlog-do-db=wzry
binlog-do-db=lol

binlog_ignore_db=test_ignore 生效前提：use该指定库，之后的建表，插入数据操作，都不会记录binlog

## 注意：所有的操作，都得在指定库，use之后的操作才可以复制
#白名单：
replicate-do-db
replicate-do-table
replicate-wild-do-table
#黑名单：
replicate-ignore-db
replicate-ignore-table
replicate-wild-ignore-table

```



