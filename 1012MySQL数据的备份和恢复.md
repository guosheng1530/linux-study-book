# MySQL数据备份和恢复

## 备份类型

- **冷备**
  - 停服务，做备份
- **温备**
  - 不停服务，但是要锁表，做备份（在做备份期间，不能写入新数据）
- **热备**
  - 不停服务，也不锁表，做备份（在做备份期间，可以写入新数据）

##备份方案

- **全备**
  - 备份所有的数据
- **增备**
  - 基于上一次备份的基础之上，备份增量的数据
- **差异备**
  - 基于全备，备份的差异部分，进行备份

![image-20211012204016502](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211012204020906-674349315.png)

## 备份方式

- **逻辑备份**
  - binlog 
  - mysqlbinlog 
  - into outfile 
  - mysqldump 
  - replication

- **物理备份**
  - 备份data目录
  - 第三方工具 Xtrabackup

## 逻辑备份 mysqldump

```bash
-u：指定用户
-p：指定密码
-P：指定端口
-S：指定sock文件
-h：指定主机域
#### 重点：恢复数据之前，执行sql_log_bin=0 避免产生垃圾数据

什么选项都不加，只加库名：只备份指定库中的所有表，没有建库语句
单表备份：什么选项都不加，mysqldump 库名 表名 > /tmp/1.sql
-B：备份指定的库：备份指定的库，以及里面的所有表，有建库语句 mysqldump 库名 库名 库名 > /tmp/1.sql
-A：备份所有的库
-F：备份的时候，刷新binlog （不常用）
--master-data=[0|1|2] # 打点备份，1 记录文件名和位置点，没有注释 2 记录文件名位置点，注释 0 关闭
-d：仅备份表结构
-t：仅备份数据
-R：备份存储过程和函数
--triggers：备份触发器
--single-transaction：快照备份（热备，不锁表）
-x：锁表备份

## 完整备份语句
mysqldump -A -R --triggers --master-data=2 --single-transaction > /文件名.sql
mysqldump -A -R --triggers --master-data=2 --single-transaction|gzip > /文件名.sql.gz
[root@db02 data]# mysqldump -A -R --triggers --master-data=2 --single-transaction|gzip > /tmp/$(date +%F)_full.sql.gz

## 恢复数据
[root@db02 tmp]# zcat 2021-10-12_full.sql.gz |mysql -uroot -pxxx
```

**注意：**

1）mysqldump在备份和恢复时都需要MySQL实例启动为前提 
2）一般数据量级100G以内，大约15-30分钟可以恢 复（PB、EB就需要考虑别的方式） 
3）mysqldump是以覆盖的形式恢复数据的

## 企业故障恢复案例

背景： 正在运行的网站系统，MySQL数据库，数据量25G，日业务增量10-15M。 

备份策略： 每天23：00，计划任务调用mysqldump执行全备脚本 

故障时间点： 上午10点开发人员误删除一个核心业务表，如何恢复？



**思路： **

1）停业务避免数据的二次伤害 
2）找一个临时的库，恢复前一天的全备 
3）截取前一天23：00到第二天10点误删除 之间的binlog，恢复到临时库 
4）测试可用性和完整性 
5）开启业务前的两种方式 
6）开启业务

### 恢复

```bash
# 1.准备新环境
[mysqld]
basedir=/app/mysql
datadir=/app/mysql/data2
pid_file=/app/mysql/data2/mysql.pid
socket=/app/mysql/data2/mysql.sock
log_error=/app/mysql/data2/mysql.err
port=3307
[mysql]
socket=/app/mysql/data2/mysql.sock

[root@db02 scripts]# ./mysql_install_db --defaults-file=/etc/my2.cnf --user=mysql --basedir=/app/mysql --datadir=/app/mysql/data2

# 2.恢复全备数据到新环境
[root@db02 scripts]# zcat /tmp/23\:00_full.sql.gz |mysql -S /app/mysql/data2/mysql.sock

# 3.查看全备中的位置点
[root@db02 scripts]# zcat /tmp/23\:00_full.sql.gz |head -25
CHANGE MASTER TO MASTER_LOG_FILE='mysql-bin.000011', MASTER_LOG_POS=474;

# 4.查找结束位置点
[root@db02 scripts]# mysqlbinlog --base64-output=decode-rows -vvv /app/mysql/data/mysql-bin.000011
起始位置点：474
结束位置点：1172

# 5.截取binlog
[root@db02 scripts]# mysqlbinlog --start-position=474 --stop-position=1172 /app/mysql/data/mysql-bin.000011 > /tmp/inc.sql

# 6.恢复数据
[root@db02 scripts]# mysql -S /app/mysql/data2/mysql.sock
mysql> set sql_log_bin=0;

# 7.将新环境的数据全备
[root@db02 scripts]# mysqldump -A -R --triggers -S /app/mysql/data2/mysql.sock > /tmp/fulllll.sql

# 8.导入老环境
mysql> set sql_log_bin=0;
mysql> source /tmp/fulllll.sql
```

## MySQL物理备份

| 选项                  | 作用                                                     |
| --------------------- | -------------------------------------------------------- |
| --user                | 指定数据库用户                                           |
| --password            | 指定数据库密码                                           |
| --defaults-file       | 指定配置文件（默认/etc/my.cnf）                          |
| --socket              | 指定socket文件                                           |
| --no-timestamp        | 备份不加时间戳                                           |
| --apply-log           | 恢复的时候使用，重做redo，回滚undo                       |
| --copy-back           | 恢复数据（将备份目录，拷贝到data目录）                   |
| --incremental         | 开启增量备份                                             |
| --incremental-basedir | 指定上一次的备份目录                                     |
| --redo-only           | 只做redo                                                 |
| --incremental-dir     | 恢复的时候使用，指定增量目录（要合并到full目录中的目录） |

**使用percona公司的 Xtrabackup进行备份**

```bash
## 安装
[root@db02 ~]# yum localinstall percona-xtrabackup-24-2.4.4-1.el6.x86_64.rpm -y
```

### Xtrabackup 特性

1）对于非innodb表（比如myisam）是直接锁表cp数据文件，属于一种温备。 

2）对于innodb的表（支持事务）， 不锁表，cp数据页最终以数据文件方式保存下来，并且把redo和undo一并备走，属于热备方式。 

3）备份时默认读 取配置文件 /etc/my.cnf

### 全备

```bash
## 备份
[root@db02 ~]# innobackupex /backup
[root@db02 ~]# innobackupex --user=root --password=123 /backup
[root@db02 ~]# innobackupex --defaults-file=/data/3306/my.cnf --user=root --password=123 /backup

[root@db02 ~]# innobackupex --no-timestamp /backup/full_$(date +%F)
[root@db02 ~]# ll /backup/full_2021-10-13/
-rw-r----- 1 root root 21 Oct 13 09:44 xtrabackup_binlog_info
-rw-r----- 1 root root 117 Oct 13 09:44 xtrabackup_checkpoints
-rw-r----- 1 root root 469 Oct 13 09:44 xtrabackup_info
-rw-r----- 1 root root 2560 Oct 13 09:44 xtrabackup_logfile

## 打点备份
[root@db02 full_2021-10-13]# cat xtrabackup_binlog_info
mysql-bin.000012 120

[root@db02 full_2021-10-13]# cat xtrabackup_checkpoints
backup_type = full-backuped                            ## 备份类型 = 全备
from_lsn = 0 			                              ## 从 哪个日志版本号 0
to_lsn = 885357368 		                               ## 到 哪个日志版本号 885357368
last_lsn = 885357368 	                               ## 最新的日志版本号
compact = 0
recover_binlog_info = 0

## 记录物理备份的详细信息
[root@db02 full_2021-10-13]# cat xtrabackup_info

## redo log
xtrabackup_logfile

```

### 全备恢复过程

```bash
前提1：被恢复的目录是空的
前提2：被恢复的数据库的实例是关闭的

## 1.准备恢复：重做redo，回滚undo
[root@db02 full_2021-10-13]# innobackupex --apply-log /backup/full_2021-10-13/

## 2.停库
[root@db02 full_2021-10-13]# /etc/init.d/mysqld stop

## 3.将原来的data目录，备份走(一定要备份，不能删除)
[root@db02 full_2021-10-13]# mv /app/mysql/data /opt/data_bak

## 4.手动恢复数据（不推荐）
[root@db02 backup]# cp -a full_2021-10-13/ /app/mysql/data

## 4.使用copy-back恢复数据
[root@db02 backup]# innobackupex --copy-back /backup/full_2021-10-13/

## 5.修改权限
[root@db02 backup]# chown mysql.mysql -R /app/mysql/data

## 6.启动服务
[root@db02 backup]# /etc/init.d/mysqld start
```

### 增量备份

1）基于上一次备份进行增量 

2）增量备份无法单独恢复，必须基于全备进行恢复 

3）所有增量必须要按顺序合并到 全备当中

```bash
# 先做一次全备
[root@db02 backup]# innobackupex /backup/full_$(date +%F)

# 模拟新增数据
mysql> create database xtra;
mysql> use xtra
mysql> create table xtra(id int);

# 第一次增量备份
[root@db02 backup]# innobackupex --no-timestamp --incremental --incrementalbasedir=/backup/full_2021-10-13 /backup/inc_$(date +%F\-%H)

[root@db02 backup]# cat full_2021-10-13/xtrabackup_checkpoints
backup_type = full-backuped
from_lsn = 0
to_lsn = 885357628
last_lsn = 885357628
compact = 0
recover_binlog_info = 0

[root@db02 backup]# cat inc_2021-10-13-10/xtrabackup_checkpoints
backup_type = incremental
from_lsn = 885357628
to_lsn = 885361381
last_lsn = 885361381
compact = 0
recover_binlog_info = 0

# 新增数据
mysql> insert into xtra values(1),(2),(3);
mysql> commit;
mysql> update xtra set id=10 where id=1;
mysql> commit;
+------+
| id |
+------+
| 10 |
| 2 |
| 3 |
+------+

# 第二次增量备份
[root@db02 backup]# innobackupex --no-timestamp --incremental --incrementalbasedir=/backup/inc_2021-10-13-10 /backup/inc_2021-10-13-11

# 修改数据
mysql> create table xtra2(id int);
mysql> insert into xtra2 values(1),(2);
mysql> commit;
xtra
+------+
| id |
+------+
| 10 |
| 2 |
| 3 |
+------+
xtra2
+------+
| id |
+------+
| 1 |
| 2 |
+------+

# 第三次增量备份
[root@db02 backup]# innobackupex --no-timestamp --incremental --incrementalbasedir=/backup/inc_2021-10-13-11 /backup/inc_2021-10-13-12

```

### 增量恢复

```bash
1）full_2021-10-13 + inc_2021-10-13-10 + inc_2021-10-13-11 + inc_2021-10-13-12
2）需要将inc_2021-10-13-10 , inc_2021-10-13-11 , inc_2021-10-13-12按顺序合并到full中
3）分步骤进行--apply-log

# 1.在全备中 只做redo 不做undo
[root@db02 backup]# innobackupex --apply-log --redo-only /backup/full_2021-10-13/

# 2.合并第一次的增量备份，只做redo 不做undo
[root@db02 backup]# innobackupex --apply-log --redo-only --incrementaldir=/backup/inc_2021-10-13-10/ /backup/full_2021-10-13/

# 3.合并第二次增量备份，只做redo 不做undo
[root@db02 backup]# innobackupex --apply-log --redo-only --incrementaldir=/backup/inc_2021-10-13-11/ /backup/full_2021-10-13/

# 4.合并最后一次增量备份，redo undo 都做
[root@db02 backup]# innobackupex --apply-log --incremental-dir=/backup/inc_2021-10-13-12/ /backup/full_2021-10-13/

# 5.合并完成所有的增量后，将full目录整体做一次redo 和 undo
[root@db02 backup]# innobackupex --apply-log /backup/full_2021-10-13/

# 6.停服务
[root@db02 backup]# /etc/init.d/mysqld stop

# 7.备份原data目录
[root@db02 backup]# mv /app/mysql/data /opt/data_ori

# 8.copy-back
[root@db02 backup]# innobackupex --copy-back /backup/full_2021-10-13/

# 9.授权
[root@db02 backup]# chown -R mysql.mysql /app/mysql/data

# 10.启动服务
[root@db02 backup]# /etc/init.d/mysqld start
```

### 差异备份

基于全备基础上，做新增数据的备份

```bash
# 1.先做一次全备
[root@db02 backup]# innobackupex --no-timestamp /backup/full

[root@db02 backup]# cat full/xtrabackup_checkpoints
backup_type = full-backuped
from_lsn = 0
to_lsn = 885369925
last_lsn = 885369925

# 2.新增数据(使用shell脚本新增数据)
#!/bin/bash
n=1
mysql -uroot -p123 -e 'create database if not exists chayi;'
mysql -uroot -p123 -e 'use chayi;create table if not exists chayi(id int);'
while true;do
  mysql -uroot -p123 -e "insert into chayi.chayi values($n);commit;"
  ((n++))
sleep 2
done

# 第一次差异备份
[root@db02 backup]# innobackupex --user=root --password=123 --no-timestamp --incremental --incremental-basedir=/backup/full/ /backup/chayi1

[root@db02 backup]# cat chayi1/xtrabackup_checkpoints
backup_type = incremental
from_lsn = 885369925
to_lsn = 885415814
last_lsn = 885415814

# 第二次差异备份
[root@db02 backup]# innobackupex --user=root --password=123 --no-timestamp --incremental --incremental-basedir=/backup/full/ /backup/chayi2

[root@db02 backup]# cat chayi2/xtrabackup_checkpoints
backup_type = incremental
from_lsn = 885369925
to_lsn = 885431195
last_lsn = 885431195

# 第三次差异备份
[root@db02 backup]# innobackupex --user=root --password=123 --no-timestamp --incremental --incremental-basedir=/backup/full/ /backup/chayi3

[root@db02 backup]# cat chayi3/xtrabackup_checkpoints
backup_type = incremental
from_lsn = 885369925
to_lsn = 885444215
last_lsn = 885444215

```

### 差异恢复

```bash
# 1.先做full的redo 不做undo
[root@db02 ~]# innobackupex --apply-log --redo-only /backup/full/

# 2.最后一次差异备份，redo undo 都做
[root@db02 backup]# innobackupex --apply-log --incremental-dir=/backup/chayi3 /backup/full/

# 3.full 整体做redo和undo
[root@db02 backup]# innobackupex --apply-log /backup/full/

# 4.停服务
[root@db02 backup]# /etc/init.d/mysqld stop

# 5.备份原data目录
[root@db02 backup]# mv /app/mysql/data /opt/123

# 6.copy-back
[root@db02 backup]# innobackupex --copy-back /backup/full/

# 7.授权
[root@db02 backup]# chown -R mysql.mysql /app/mysql/data

# 8.启动服务
[root@db02 backup]# /etc/init.d/mysqld start

## 找到起始位置点
[root@db02 backup]# cat /backup/full/xtrabackup_binlog_info
mysql-bin.000001 26263

## 在binlog中找到结束位置点
[root@db02 123]# mysqlbinlog --base64-output=decode-rows -vvv /opt/123/mysqlbin.000001
结束位置点：31375

## 截取binlog
[root@db02 123]# mysqlbinlog --start-position=26263 --stop-position=31375 /opt/123/mysql-bin.000001 > /tmp/chayi4.sql

## 关闭binlog写入
mysql> set sql_log_bin=0;

## 导入数据
mysql> source /tmp/chayi4.sql
```

### 思考:

企业级增量恢复实战 

背景： 某大型网站，mysql数据库，数据量500G，每日更新量100M-200M 

备份策略： xtrabackup，每周六0:00进行全备，周一到周五及周日00:00进行增量备份。 

故障场景： 周三下午2点出现数据库意外删除表操作。

#### 数据备份操作

```bash
# 1.做一次全备 周六00:00全备

# 2.新增数据

# 3.第一次增量备份 周日00:00增量

# 4.新增数据

# 5.第二次增量备份 周一00:00增量

# 6.新增数据

# 7.第三次增量备份 周二00:00增量

# 8.新增数据

# 9.第四次增量备份 周三00:00增量

# 10.新增数据

# 11.删库，删表 （随意删）

```

#### 恢复操作

```bash
# 1.全备（周六00:00全备） 只做redo 不做 undo

# 2.合并第一次增（周日00:00增量）备恢复到全备中，只做redo，不做undo

# 3.合并第二次增备（周一00:00增量） 只做redo 不做 undo

# 4.合并第三次增备（周二00:00增量） 只做redo 不做undo

# 5.合并第四次增备 （周三00:00增量） redo和undo都做

# 6.全备，整体做redo和undo

# 7.停库

# 8.copy-back

# 9.授权

# 10.启动服务

# 11.找到起始位置点（full/xtrabackup_binlog_info）

# 12.找到结束位置点（原data目录）

# 13.截取binlog

# 14.连接MySQL，关闭binlog写入

# 15.导入数据

```

