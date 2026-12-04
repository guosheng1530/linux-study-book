# MySQL日志管理

## MySQL中的日志分类

| 日志名         | 选项                                   | 文件名                                | 程序          | 默认开启 |
| -------------- | -------------------------------------- | ------------------------------------- | ------------- | -------- |
| 错误日志       | --log_error <br>log_error=位置         | 位置：data目录下 <br>主机名.err       | NULL          | 是       |
| 常规日志       | --general_log <br>general_log=ON       | 位置：data目录下 <br>主机名.log       | NULL          | 否       |
| 慢查询日志     | --slow_query_log <br>--long_query_time | 位置：data目录下 <br>主机名-slow.log  | mysqldumpslow | 否       |
| **二进制日志** | --log_bin                              | 位置：data目录下 <br>mysql-bin.00000N | mysqlbinlog   | 否       |
| 审计日志       | --audit_log <br>--audit_log_file       | 位置：data目录下 <br>audit.log        | NULL          | 否       |
| 中继日志       |                                        | 位置：data目录下 <br>relay.00001      | mysqlbinlog   | 否       |

## MySQL的二进制日志

### 作用

1.记录一个完整生命周期的DML事务语句

2.记录所有的DDL、DCL语句

**总结：**二进制日志，主要记录所有对表数据发生修改的语句

### 工作模式

statment：语句模式（5.6默认模式）主要记录，完整生命周期的DML，DDL，DCL

row：行级模式（5.7默认模式）主要记录，完整生命周期的DML，DDL，DCL，变化过程

mixed：混合模式

企业中推荐使用：行级模式 row

### 优缺点

statment优点：

- 占用资源小
- SQL简单易读

statment缺点：

- 没有变化过程，不严谨

row行及模式优点:

- 有变化过程，严谨

row行级模式缺点：

- 占用磁盘空间大
- SQL语句不易读

### 如何开启并修改模式

```bash
## 在/etc/my.cnf 中[mysql]标签下添加

# MySQL5.6开启binlog
log-bin=mysql-bin
### 可选
binlog_format=statment 使用行级模式就改成row

# MySQL5.7开启binlog
server_id=1
log-bin=mysql-bin
binlog_format=row
```

### 如何查看binlog

```bash
## statment
mysqlbinlog mysql-bin.000001

## row
mysqlbinlog --base64-output=decode-rows -vvv mysql-bin.000001

## 在终端查看
mysql> show binary logs;
mysql> show master status;

## 默认查看，第一个binlog的事件
show binlog events;

## 查看指定binlog中的事件
show binlog events in 'mysql-bin.000007';

## 起始位置点：
MySQL5.6:120
MySQL5.7:154
```

###事件介绍

1）在binlog中最小的记录单元为event 

2）一个事务会被拆分成多个事件（event）

### 事件特性

1.每一个事件，都有一个起始位置点和一个结束位置点 

2.所谓的位置就是event对整个二进制的文件的相对位置（就是文件的大小） 

3.对于一个二进制日志中，前120个position是文件格式信息预留空间。（MySQL5.6） 

4.MySQL第一个记录的事件，都是从120开始的。（MySQL5.6）

## binlog还原数据 案例

```bash
#查看binlog信息
mysql> show master status;
#创建一个binlog库
mysql> create database binlog;
#使用binlog库
mysql> use binlog
#创建binglog_table表
mysql> create table binlog_table(id int);
#查看binlog信息
mysql> show master status;
#插入数据1
mysql> insert into binlog_table values(1);
#查看binlog信息
mysql> show master status;
#提交
mysql> commit;
#查看binlog信息
mysql> show master status;
#插入数据2
mysql> insert into binlog_table values(2);
#插入数据3
mysql> insert into binlog_table values(3);
#查看binlog信息
mysql> show master status;
#提交
mysql> commit;
#删除数据1
mysql> delete from binlog_table where id=1;
#查看binlog信息
mysql> show master status;
#提交
mysql> commit;
#更改数据2为22
mysql> update binlog_table set id=22 where id=2;
#查看binlog
mysql> show master status;
#提交
mysql> commit;
#查看binlog信息
mysql> show master status;
#查看数据
mysql> select * from binlog_table;
#删表
mysql> drop table binlog_table;
#删库
mysql> drop database binlog;
```

```bash
库：binlog
表：binlog_table
#原数据
1
2
3
#删除数据
2
3
#修改数据
22
3

## 恢复第一步z
[root@db02 data]# mysqlbinlog --base64-output=decode-rows -vvv /app/mysql/data/mysql-bin.000006
create database binlog
use `binlog`
create table binlog_table(id int)
INSERT INTO `binlog`.`binlog_table`
INSERT INTO `binlog`.`binlog_table`
INSERT INTO `binlog`.`binlog_table`
DELETE FROM `binlog`.`binlog_table`

#MySQL5.6
起始位置点：120
结束位置点：1034
#MySQL5.7
起始位置点：154
结束位置点：1563
## 截取binlog
[root@db02 data]# mysqlbinlog --start-position=120 --stop-position=1034 mysqlbin.000006 > /tmp/a.sql
## 恢复数据
[root@db02 data]# mysql < /tmp/a.sql
```

## 慢日志

**作用： **

1）是将mysql服务器中影响数据库性能的相关SQL语句记录到日志文件 

2）通过对这些特殊的SQL语句分析，改进以 达到提高数据库性能的目的

### 配置

```BASH
#指定是否开启慢查询日志
slow_query_log = 1
#指定慢日志文件存放位置（默认在data）
slow_query_log_file=/app/mysql/data/aaa-slow.log
#设定慢查询的阀值(默认10s)
long_query_time=0.05
#不使用索引的慢查询语句是否记录到日志
log_queries_not_using_indexes
#查询检查返回少于该参数指定行的SQL不被记录到慢查询日志
min_examined_row_limit=100

mysqldumpslow
-s:
是表示按照何种方式排序，c、t、l、r分别是按照记录次数、时间、查询时间、返回的记录数来排序，ac、at、al、
ar，表示相应的倒叙；
-t:
是top n的意思，即为返回前面多少条的数据；
-g:
后边可以写一个正则匹配模式，大小写不敏感的；
```

### 慢日志分析第三方工具

```BASH
[root@db02 ~]# yum localinstall -y percona-toolkit-3.0.11-1.el6.x86_64.rpm
[root@db02 ~]# pt-query-digest /app/mysql/data/aaa-slow.log
```

