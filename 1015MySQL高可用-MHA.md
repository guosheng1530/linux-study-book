# MySQL高可用-MHA

## 环境准备

| 主机 名 | 外网IP    | 内网IP      | 角色             | 安装包                                                       |
| ------- | --------- | ----------- | ---------------- | ------------------------------------------------------------ |
| db01    | 10.0.0.51 | 172.16.1.51 | 主库 node节点    | mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz <bar> mha4mysql-node-0.56-0.el6.noarch.rpm |
| db02    | 10.0.0.52 | 172.16.1.52 | 从库 node节点    | mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz <bar> mha4mysql-node-0.56-0.el6.noarch.rpm |
| db03    | 10.0.0.53 | 172.16.1.53 | 从库 node节点    | mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz<bar> mha4mysql-node-0.56-0.el6.noarch.rpm |
| db04    | 10.0.0.54 | 172.16.1.54 | 从库 manager节点 | mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz <bar> mha4mysql-node-0.56-0.el6.noarch.rpm <bar>mha4mysql-manager-0.56- 0.el6.noarch.rpm |

## 二进制安装MySQL5.7

```bash
# 0.安装依赖
[root@db03 bin]# yum install -y libaio
# 1.解压
[root@db03 ~]# tar xf mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz
# 2.创建一个安装目录
[root@db03 ~]# mkdir  /app
# 3.移动二进制目录到安装目录下并改名
[root@db03 ~]# mv mysql-5.7.32-linux-glibc2.12-x86_64 /app/mysql-5.7.32
# 4.创建软链接
[root@db03 ~]# ln -s /app/mysql-5.7.32 /app/mysql
# 5.进入初始化目录
[root@db03 mysql]# cd /app/mysql/bin/
# 6.创建用户
[root@db03 bin]# useradd mysql -s /sbin/nologin -M
# 7.创建data目录
[root@db03 bin]# mkdir /app/mysql/data
# 7.初始化
[root@db03 bin]# ./mysqld --initialize-insecure --user=mysql --basedir=/app/mysql --datadir=/app/mysql/data
# 8.进入support目录
[root@db03 mysql]# cd /app/mysql/support-files/
# 9.拷贝启动脚本到/etc/init.d/
[root@db03 support-files]# cp mysql.server /etc/init.d/mysqld
# 10.修改脚本
[root@db03 support-files]# sed -i 's#/usr/local#/app#g' /etc/init.d/mysqld
# 11.修改默认配置文件
[root@db03 support-files]# vim /etc/my.cnf
[mysqld]
# 12.启动
[root@db03 support-files]# /etc/init.d/mysqld start
Starting MySQL.Logging to '/app/mysql/data/db03.err'.
SUCCESS!
# 13.添加环境变量
[root@db03 support-files]# echo 'export PATH="/app/mysql/bin:$PATH"' > /etc/profile.d/mysql.sh
# 14.加载环境变量
[root@db03 support-files]# source /etc/profile
```

## MHA 介绍

### 高可用方案

- keepalived
- MHA
- hartbeat + DRBD
- mycat
- MGR

MHA能够在较短的时间内实现自动故障检测和故障转移，通常在10-30秒以内;在复制框架中，MHA能够很好地解决 复制过程中的数据一致性问题，由于不需要在现有的replication中添加额外的服务器，仅需要一个manager节点，而 一个Manager能管理多套复制，所以能大大地节约服务器的数量;另外，安装简单，无性能损耗，以及不需要修改现 有的复制部署也是它的优势之处。 

MHA还提供在线主库切换的功能，能够安全地切换当前运行的主库到一个新的主库中(通过将从库提升为主库),大概 0.5-2秒内即可完成。 

MHA由两部分组成：MHA Manager（管理节点）和MHA Node（数据节点）。MHA Manager可以独立部署在一台 独立的机器上管理多个Master-Slave集群，也可以部署在一台Slave上。<font color=red>当Master出现故障时，它可以自动将最新数 据的Slave提升为新的Master,然后将所有其他的Slave重新指向新的Master。</font>整个故障转移过程对应用程序是完全透 明的。

### MHA的架构

![image-20211018164410456](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211018164413608-205778676.png)

1）一个MHA manager可以管理多套MySQL主从集群

2）MHA manager 可以独立安装在任何一台服务器上

3）MHA manager 尽量不要安装在主库上

## MHA工具介绍

- **manager**

```bash
masterha_check_repl 		 # 1.检测主从复制状态（manager会在启动之前，自动检测主从）
masterha_check_ssh 			 # 2.检测ssh状态（manager会在启动之前，自动检测ssh）
masterha_check_status 		 # 3.检测MHA的启动状态 systemctl status mha
masterha_conf_host 			 # 4.配置主机（MHA调用）
masterha_manager 			 # 5.MHA启动命令 systemctl start mha
masterha_master_monitor 	  # 6.主库心跳检测（MHA调用）
masterha_master_switch 		  # 7.故障切换（MHA调用）
masterha_secondary_check 	  # 8.建立TCP/IP连接
masterha_stop 				 # 9.停止MHA
```

- node

```bash
apply_diff_relay_logs        # 1.对比差异日志，找到最新数据的从库
filter_mysqlbinlog           # 2.截取binlog 封装
purge_relay_logs             # 3.清除relay log
save_binary_logs             # 4.保存主库binlog events
```

### MHA原理

![QQ图片20211018173524](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211018173734796-399649950.png)

- 1.保存宕机的主库上所有binlog events
- 2.对比所有从库上的差异日志，找到数据最新的一台从库
- 3.将最新数据的从库，中继日志中的数据，补全到其他从库上 
- 4.将最新数据的从库，提升为主库，并补全binlog 
- 5.其他从库指向新主库，并开启主从复制

### MHA优点总结

1）Masterfailover and slave promotion can be done very quickly 自动故障转移快

2）Mastercrash does not result in data inconsistency 主库崩溃不存在数据一致性问题

3）Noneed to modify current MySQL settings (MHA works with regular MySQL) 不需要对当前mysql环境做重大 修改

4）Noneed to increase lots of servers 不需要添加额外的服务器(仅一台manager就可管理上百个replication) 

5）Noperformance penalty 性能优秀，可工作在半同步复制和异步复制，当监控mysql状态时，仅需要每隔N秒向 master发送ping包(默认3秒)，所以对性能无影响。你可以理解为MHA的性能和简单的主从复制框架性能一样。 

6）Works with any storage engine 只要replication支持的存储引擎，MHA都支持，不会局限于innodb

## 主从复制

###传统主从

- 主库开启binlog日志
- 主库设置server_id和从库不一致，从库可以一致 
- 主库要创建主从复制用户，从库不需要 
- 主库和从库的uuid也不能相同

```bash
# 1.修改主库配置文件
[root@db01 bin]# vim /etc/my.cnf
[mysqld]
server_id=1
log-bin=mysql-bin

# 2.修改从库配置文件
[root@db02 ~]# vim /etc/my.cnf
[mysqld]
server_id=2
[mysqld]
server_id=2
[mysqld]
server_id=2

# 3.创建主从复制用户
mysql> grant replication slave on *.* to rep@'%' identified by '123';

# 4.连接主库 查看master 装态
mysql> show master status;
+------------------+----------+
| File             | Position |
+------------------+----------+
| mysql-bin.000001 | 436      |
+------------------+----------+

# 5.从库执行change master
change master to
master_host='172.16.1.51',
master_user='rep',
master_password='123',
master_log_file='mysql-bin.000018',
master_log_pos=154;

# 6.开启主从复制
start slave;

# 7.查看状态
mysql> show slave status\G
Slave_IO_Running: Yes
Slave_SQL_Running: Yes

```

### 基于MHA的主从复制

- 主库开启binlog日志，从库也要开启（原因：从库，随时都有可能会被提升为主库） 
- 主库设置server_id和从库不一致，从库之间也不能一致（原因：从库，随时都有可能会被提升为主库） 
- 主库需要创建主从复制用户，从库也需要创建（原因：从库，随时都有可能会被提升为主库） 
- 主库和从库的uuid也不能相同

```bash
# 1.修改主库配置文件
[root@db01 bin]# vim /etc/my.cnf
[mysqld]
server_id=1
log-bin=mysql-bin

# 2.修改从库配置文件
[root@db02 ~]# vim /etc/my.cnf
[mysqld]
server_id=2
log-bin=mysql-bin
[root@db03 ~]# vim /etc/my.cnf
[mysqld]
server_id=3
log-bin=mysql-bin
[root@db04 ~]# vim /etc/my.cnf
[mysqld]
server_id=4
log-bin=mysql-bin

# 3.启动MySQL (1主3从)
[root@db01 ~]# /etc/init.d/mysqld start
[root@db01 ~]# mysqladmin -uroot password 123
[root@db01 ~]# mysql -uroot -p123

# 4.创建主从复制用户(1主3从)
mysql> grant replication slave on *.* to rep@'%' identified by '123';

# 5.连接主库 查看master 装态
mysql> show master status;
+------------------+----------+
| File             | Position |
+------------------+----------+
| mysql-bin.000001 | 436      |
+------------------+----------+

# 6.从库执行change master
change master to
master_host='172.16.1.51',
master_user='rep',
master_password='123',
master_log_file='mysql-bin.000001',
master_log_pos=978;

# 7.开启主从复制
start slave;

# 8.查看状态
mysql> show slave status\G
Slave_IO_Running: Yes
Slave_SQL_Running: Yes

```

## 部署MHA

```bash
# 1.在所有节点上创建MHA的管理用户（4台）
grant all on *.* to mha@'%' identified by 'mha';

# 2.在所有节点上安装node包（4台）
[root@db01 ~]# yum localinstall -y mha4mysql-node-0.56-0.el6.noarch.rpm

# 3.在db04安装manager
[root@db04 ~]# yum localinstall -y mha4mysql-manager-0.56-0.el6.noarch.rpm

# 4.在所有节点上，做命令的软连接（4台）
[root@db01 ~]# ln -s /app/mysql/bin/* /usr/bin/

# 5.创建MHA配置文件存放目录
[root@db04 ~]# mkdir -p /etc/mha/app1/logs/

# 6.添加MHA管理端配置
[root@db04 ~]# vim /etc/mha/app1.cnf
[server default]
manager_log=/etc/mha/app1/logs/mha_manager.log
manager_workdir=/etc/mha/app1
master_binlog_dir=/app/mysql/data
user=mha
password=mha
ping_interval=2
repl_user=rep
repl_password=123
ssh_user=root
[server1]
hostname=172.16.1.51
port=3306
[server2]
hostname=172.16.1.52
port=3306
[server3]
hostname=172.16.1.53
port=3306
[server4]
hostname=172.16.1.54
port=3306

# 7.所有节点都要ssh免密，互相信任（4台）
[root@db01 ~]# ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa >/dev/null 2>&1
[root@db02 ~]# ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa >/dev/null 2>&1
[root@db03 ~]# ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa >/dev/null 2>&1
[root@db04 ~]# ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa >/dev/null 2>&1

[root@db01 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.51
[root@db01 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.52
[root@db01 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.53
[root@db01 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.54

[root@db02 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.51
[root@db02 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.52
[root@db02 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.53
[root@db02 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.54

[root@db03 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.51
[root@db03 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.52
[root@db03 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.53
[root@db03 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.54

[root@db04 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.51
[root@db04 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.52
[root@db04 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.53
[root@db04 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.54

# 8.检测ssh
[root@db04 ~]# masterha_check_ssh --conf=/etc/mha/app1.cnf
All SSH connection tests passed successfully.     # 结果成功

# 9.检测repl
[root@db04 ~]# masterha_check_ssh --conf=/etc/mha/app1.cnf
All SSH connection tests passed successfully.    # 结果成功

## 10.启动MHA
nohup masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf --ignore_last_failover < /dev/null > /etc/mha/app1/logs/mha_manager.log 2>&1 &

## 11.启动成功
[root@db04 ~]# masterha_check_status --conf=/etc/mha/app1.cnf
app1 (pid:19440) is running(0:PING_OK), master:172.16.1.51
```

### 报错问题

```bash
--------------------------------------------------------- 报错1 ----------------------------------------------------------------------
Sat Oct 16 20:19:58 2021 - [warning] relay_log_purge=0 is not set on slave 172.16.1.53(172.16.1.53:3306).
Sat Oct 16 20:19:58 2021 - [warning] log-bin is not set on slave 172.16.1.53(172.16.1.53:3306). This host cannot be a master.
------------------------------------------------------------------------------------------------------------------------------------

## 原因：从库没有开启binlog
[root@db02 ~]# vim /etc/my.cnf
[mysqld]
server_id=2
log-bin=mysql-bin
[root@db03 ~]# vim /etc/my.cnf
[mysqld]
server_id=2
log-bin=mysql-bin
[root@db04 ~]# vim /etc/my.cnf
[mysqld]
server_id=2
log-bin=mysql-bin
[root@db02 ~]# /etc/init.d/mysqld restart
[root@db03 ~]# /etc/init.d/mysqld restart
[root@db04 ~]# /etc/init.d/mysqld restart

--------------------------------------------------------- 报错2 ------------------------------------------------------------------------
[error][/usr/share/perl5/vendor_perl/MHA/Server.pm, ln393]
172.16.1.52(172.16.1.52:3306): User rep does not exist or does not have REPLICATION
SLAVE privilege! Other slaves can not start replication from this host.
--------------------------------------------------------------------------------------------------------------------------------------

## 原因：从库没有主从复制用户
主库执行：mysql> grant replication slave on *.* to rep@'%' identified by '123';
--------------------------------------------------------- 报错3 -------------------------------------------------------------------------
The slave I/O thread stops because master and slave have equal MySQL server ids; these ids must be different for replication to work (or the --replicate-same-server-id option must be used on slave but this does not always make sense; please check the manual before using it).
---------------------------------------------------------------------------------------------------------------------------------------

## 原因：主库和从库有相同的server_id
[root@db02 ~]# vim /etc/my.cnf
[mysqld]
server_id=2
log-bin=mysql-bin
[root@db03 ~]# vim /etc/my.cnf
[mysqld]
server_id=3
log-bin=mysql-bin
[root@db04 ~]# vim /etc/my.cnf
[mysqld]
server_id=4
log-bin=mysql-bin

--------------------------------------------------------- 报错4 -------------------------------------------------------------------------
  2 ✗ 21:25:50 root@db04,172.16.1.54:~ # nohup masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf --ignore_last_failover < /dev/null > /etc/mha/app1/logs/mha_manager.log 2>&1 &
[1] 52133
  0 ✓ 21:25:51 root@db04,172.16.1.54:~ # masterha_check_status --conf=/etc/mha/app1.cnf
app1 is stopped(2:NOT_RUNNING).
[1]+  Exit 1                  nohup masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf --ignore_last_failover < /dev/null > /etc/mha/app1/logs/mha_manager.log 2>&1
-----------------------------------------------------------------------------------------------------------------------------------------
#先执行命令查看原因
---------------------------------------------------------------------------------------------------------------------------------------
  0 ✓ 21:45:11 root@db04,172.16.1.54:~ # masterha_check_repl --conf=/etc/mha/app1.cnf
Wed Oct 27 21:46:18 2021 - [warning] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Wed Oct 27 21:46:18 2021 - [info] Reading application default configuration from /etc/mha/app1.cnf..
Wed Oct 27 21:46:18 2021 - [info] Reading server configuration from /etc/mha/app1.cnf..
Wed Oct 27 21:46:18 2021 - [info] MHA::MasterMonitor version 0.56.
Wed Oct 27 21:46:19 2021 - [error][/usr/share/perl5/vendor_perl/MHA/Server.pm, ln930] SQL Thread is stopped(error) on 172.16.1.53(172.16.1.53:3306)! Errno:1062, Error:Could not execute Write_rows event on table zabbix.trends_uint; Duplicate entry '23287-1635184800' for key 'PRIMARY', Error_code: 1062; handler error HA_ERR_FOUND_DUPP_KEY; the event's master log mysql-bin.000013, end_log_pos 6101679
Wed Oct 27 21:46:19 2021 - [error][/usr/share/perl5/vendor_perl/MHA/ServerManager.pm, ln703] Server 172.16.1.53(172.16.1.53:3306) is alive, but does not work as a slave!
Wed Oct 27 21:46:19 2021 - [error][/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln424] Error happened on checking configurations.  at /usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm line 326.
Wed Oct 27 21:46:19 2021 - [error][/usr/share/perl5/vendor_perl/MHA/MasterMonitor.pm, ln523] Error happened on monitoring servers.
Wed Oct 27 21:46:19 2021 - [info] Got exit code 1 (Not master dead).

MySQL Replication Health is NOT OK!
---------------------------------------------------------------------------------------------------------------------------------------
#172.16.1.53的数据库没有开启主从复制



```

### MHA启动命令解析

```bash
nohup                          放后台使用
masterha_manager
--conf=/etc/mha/app1.cnf：     指定配置文件
--remove_dead_master_conf：    删除旧主库server标签，从配置文件中
--ignore_last_failover：       忽略上一次切换   ### MHA内部机制在一次切换后，会生成一个lock文件，在上一次切换后，8小时之内，不会做第二次切换
< /dev/null > /etc/mha/app1/logs/mha_manager.log 2>&1 & 放后台
```

### MHA切换的优先级

- 1.candidate_master=1 配合 check_repl_delay=0 忽略从库落后主库100M数据 
- 2.relay log 最新 
- 3.server标签 按数字排序 
- 4.server标签 按字母排序

### VIP漂移

- keepalived db01 和 db02之间互相切换，candidate_master=1 + check_repl_delay=0
- MHA内置脚本，master_ip_failover
  - 1.语法问题
  - 2.权限问题
  - 3.格式问题

**修改配置文件**

```bash
[root@db04 ~]# vim /etc/mha/app1.cnf
[server default]
master_ip_failover_script=/etc/mha/app1/master_ip_failover

## 移动脚本
[root@db04 ~]# mv master_ip_failover /etc/mha/app1

## 添加执行权限
[root@db04 app1]# chmod +x /etc/mha/app1/master_ip_failover

## 手动绑定VIP
[root@db03 ~]# ifconfig eth1:1 172.16.1.55/24
[root@db03 ~]# ifconfig
eth1:1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST> mtu 1500
inet 172.16.1.55 netmask 255.255.255.0 broadcast 172.16.1.255
ether 00:0c:29:2f:b2:b6 txqueuelen 1000 (Ethernet)

## 转换成unix格式
[root@db04 app1]# dos2unix /etc/mha/app1/master_ip_failover
dos2unix: converting file /etc/mha/app1/master_ip_failover to Unix format ...

## 启动检测
[root@db04 app1]# masterha_check_status --conf=/etc/mha/app1.cnf
app1 (pid:29765) is running(0:PING_OK), master:172.16.1.53
```



####vip漂移测试

```bash
## 在51 和 52上关闭IO线程
stop slave io_thread;
## 停掉53主库
## 分析日志

```

### 使用脚本恢复集群状态

- 1.先截取日志中，change master to语句，并替换xxx 
- 2.修复MySQL旧主库，（/etc/init.d/mysqld start） 
- 3.执行change master to语句 
- 4.开启主从复制 
- 5.修改MHA配置文件，将宕机的server标签添加回来 
- 6.启动MHA

```bash
#!/bin/bash
#可连接数据库的用户
user_sql=mha
passwd=mha

# 1.先截取日志中，change master to语句，并替换xxx
change=`sed -nr "/CHANGE/s#^.*: (.*)'xxx';#\1'123';#gp" /etc/mha/app1/logs/mha_manager.log`

# 2.截取日志中down的主库
old_master=`sed -nr '/Master/s#.* (.*)\(.*down!$#\1#gp' /etc/mha/app1/logs/mha_manager.log`

# 3.先启动旧主库
ssh root@"$old_master" '/etc/init.d/mysqld start' &> /dev/null

# 4.在主库中，执行change master to
mysql -u"$user_sql" -p"$passwd" -h"$old_master" -e "$change start slave;"

# 5.修改配置 文件
cat > /etc/mha/app1.cnf <<EOF
[server default]
manager_log=/etc/mha/app1/logs/mha_manager.log
manager_workdir=/etc/mha/app1
master_binlog_dir=/app/mysql/data
password=mha
ping_interval=2
repl_password=123
repl_user=rep
ssh_user=root
user=mha

[server1]
hostname=172.16.1.51
port=3306

[server2]
hostname=172.16.1.52
port=3306

[server3]
hostname=172.16.1.53
port=3306

[server4]
hostname=172.16.1.54
port=3306
EOF

# 6.启动MHA
nohup masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf --ignore_last_failover < /dev/null > /etc/mha/app1/logs/mha_manager.log 2>&1 &






#禁用自动删除relay log 功能
mysql> set global relay_log_purge = 0;
#在mysqld标签下添加
[mysqld]
#禁用自动删除relay log 永久生效
relay_log_purge = 0
## master_ip_failover做什么用的？
Mon Oct 18 17:44:29 2021 - [warning] master_ip_failover_script is not set. Skipping invalidating dead master IP address.
## 优先级，优先选主
Candidate masters from the configuration file:
Non-candidate masters


grep -i 'CHANGE MASTER TO MASTER_HOST' /etc/mha/app1/logs/mha_manager.log|awk -F: '{print $4}'
```

### MHA binlog server

**作用：**防止断电，断网，无法保存旧主库上所有binlog events

```BASH
[binlog1]
no_master=1
hostname=10.0.0.54
master_binlog_dir=/data/mysql/binlog/

## 创建binlog存放目录
[root@db04 app1]# mkdir -p /data/mysql/binlog/

mysqlbinlog -R --host=172.16.1.55 --user=mha --password=mha --raw --stop-never mysqlbin.000001 &
```

## 基于GTID主从复制

**GTID=UUID+TID**

**完整的GTID：**`e3e6a4fa-2e67-11ec-bd37-000c29a80880:23`

**优点：**

- 1.传统主从需要记录binlog名字和位置点，GTID不需要，自动寻找位置点 
- 2.将原本的主从相关文件，记录到表中，增强可用性 
- 3.每一个库都开启一个SQL线程 
- 4.每一个事务只允许被执行一次
- 5.节省网络资源，磁盘空间，内存使用

**缺点：**

- 1.不支持传统主从复制跳过错误的方式 
- 2.mysqldump需要额外加 ，不记录GTID的选项 
- 3.配置起来麻烦

```BASH
## MySQL 5.7
gtid_mode=ON
enforce_gtid_consistency

## MySQL 5.6
gtid_mode=ON
enforce_gtid_consistency
log_slave_updates
```



## MySQL读写分离 Atlas

能做MySQL读写分离的软件：

- mysql-porxy （官方）
- mycat
- Atlas
- 开发层面做读写分离

```bash
1.读写分离
2.从库负载均衡
3.IP过滤
4.自动分表
5.DBA可平滑上下线DB
6.自动摘除宕机的DB
```

### Atlas优势

```bash
1.将主流程中所有Lua代码用C重写，Lua仅用于管理接口
2.重写网络模型、线程模型
3.实现了真正意义上的连接池
4.优化了锁机制，性能提高数十倍
```

### 安装Atlas

```bash
[root@db01 ~]# rpm -ivh Atlas-2.2.1.el6.x86_64.rpm

## 配置文件
[root@db01 ~]# vim /usr/local/mysql-proxy/conf/test.cnf
proxy-backend-addresses = 172.16.1.54
proxy-backend-addresses = 172.16.1.54:3306

#管理接口的用户名
admin-username = user

#管理接口的密码
admin-password = pwd

#Atlas监听的管理接口IP和端口
admin-address = 0.0.0.0:2345
127.0.0.1

## 启动服务
[root@db01 conf]# /usr/local/mysql-proxy/bin/mysql-proxyd base start

## Atlas管理接口
[root@db01 conf]# mysql -uuser -ppwd -h127.0.0.1 -P2345
mysql> SELECT * FROM help;
+----------------------------+--------------------------------------------------------+
| command                    | description                                            |
|                            |                                                        |
+----------------------------+--------------------------------------------------------+
| SELECT * FROM help         | 查看help帮助                                            |
| SELECT * FROM backends     | 查看后端代理的数据库                                     |
| SET OFFLINE $backend_id    | 平滑下线数据库，例：SET OFFLINE 1; 加后端ID               |
| SET ONLINE $backend_id     | 平滑上线数据库，例：ADD MASTER 1; 加后端ID                |
| ADD MASTER $backend        | 添加一个主库，例：ADD MASTER 172.16.1.56:3306;           |
| ADD SLAVE $backend         | 添加一个从库，例：ADD SLAVE 172.168.1.57:3306;           |
| REMOVE BACKEND $backend_id | 删除一个后端的库：例：REMOVE BACKEND 1; 加后端ID          |
| SELECT * FROM clients      | 查看可连接管理接口客户端                                  |
| ADD CLIENT $client         | 添加一个客户端，例：ADD CLIENT 10.0.0.52;                |
| REMOVE CLIENT $client      | 删除一个客户端，例：REMOVE CLIENT 10.0.0.52;             |
| SELECT * FROM pwds         | 查看Atlas可连接用户                                      |
| ADD PWD $pwd               | 添加用户(密码会自动加密)例：ADD PWD mha:mha;              |
| ADD ENPWD $pwd             | 添加用户(需要加密后的密码)例：ADD ENPWD mha:O2jBXONX098=  |
| REMOVE PWD $pwd            | 删除用户，例：REMOVE PWD mha;                           |
| SAVE CONFIG                | 保存到配置文件                                          |
| SELECT VERSION             | 查看版本信息                                            |
+----------------------------+--------------------------------------------------------+

```

##脚本

###恢复集群状态

```bash
#!/bin/bash
#可连接数据库的用户
. /etc/init.d/functions
user_sql=mha
passwd=mha
while true;do
# 1.先截取日志中，change master to语句，并替换xxx
change=`sed -nr "/CHANGE/s#^.*: (.*)'xxx';#\1'123';#gp" /etc/mha/app1/logs/mha_manager.log`
# 2.截取日志中down的主库
old_master=`sed -nr '/Master/s#.* (.*)\(.*down!$#\1#gp' /etc/mha/app1/logs/mha_manager.log`
if [ -z "$old_master" -o -z "$change" ];then
  sleep 0.5
  continue
fi

# 3.先启动旧主库
ssh root@"$old_master" '/etc/init.d/mysqld start' &> /dev/null

# 4.在主库中，执行change master to
mysql -u"$user_sql" -p"$passwd" -h"$old_master" -e "$change start slave;"

# 5.修改配置 文件
cat > /etc/mha/app1.cnf <<EOF
[server default]
manager_log=/etc/mha/app1/logs/mha_manager.log
master_ip_failover_script=/etc/mha/app1/master_ip_failover
manager_workdir=/etc/mha/app1
master_binlog_dir=/app/mysql/data
password=mha
ping_interval=2
repl_password=123
repl_user=rep
ssh_user=root
user=mha

[server1]
hostname=172.16.1.51
port=3306

[server2]
hostname=172.16.1.52
port=3306

[server3]
hostname=172.16.1.53
port=3306

[server4]
hostname=172.16.1.54
port=3306
EOF

# 6.启动MHA
nohup masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf --ignore_last_failover < /dev/null > /etc/mha/app1/logs/mha_manager.log 2>&1 &
done

```

###Atlas与MHA配合

```bash
[root@db04 ~]# vim /etc/mha/app1.cnf
[server default]
master_ip_failover_script=/etc/mha/app1/master_ip_failover

## 移动脚本
[root@db04 ~]# mv master_ip_failover /etc/mha/app1

## 添加执行权限
[root@db04 app1]# chmod +x /etc/mha/app1/master_ip_failover

## 手动绑定VIP
[root@db03 ~]# ifconfig eth1:1 172.16.1.55/24
[root@db03 ~]# ifconfig
eth1:1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST> mtu 1500
inet 172.16.1.55 netmask 255.255.255.0 broadcast 172.16.1.255
ether 00:0c:29:2f:b2:b6 txqueuelen 1000 (Ethernet)

## 转换成unix格式
[root@db04 app1]# dos2unix /etc/mha/app1/master_ip_failover
dos2unix: converting file /etc/mha/app1/master_ip_failover to Unix format ...

## 启动检测
[root@db04 app1]# masterha_check_status --conf=/etc/mha/app1.cnf
app1 (pid:29765) is running(0:PING_OK), master:172.16.1.53
```













```bash
CREATE TABLE `test_table` (
			`ID` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
			`DOMAIN_CODE` varchar(20) NOT NULL COMMENT '考试单位编号',
			`EXAM_NAME` varchar(300) NOT NULL COMMENT '考试名称',
			`EXAM_TYPE` int(1) NOT NULL COMMENT '考试类型(正式考试，补考)',
			`TARGET_EXAM_ID` bigint(20) DEFAULT NULL COMMENT '关联正式考试的ID(如果是补考，该处是必填)',
			`EXAM_PICTURE_PATH` varchar(100) DEFAULT NULL COMMENT '图示路径',
			`EXAM_BEGIN_TIME` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '考试开始时间',
			`EXAM_END_TIME` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '考试结束时间',
			`EXAM_TIME` int(3) NOT NULL COMMENT '考试时长',
			`EXAM_NEED_SCORE` int(5) NOT NULL COMMENT '考试所需积分',
			`EXAM_PAPER_TYPE` int(1) DEFAULT NULL COMMENT '考试试卷类型（0固定、1随机）',
			`EXAM_SCORE` double(6,2) DEFAULT NULL COMMENT '考试总分(关联试卷后回填)',
			`EXAM_PASS_SCORE` double(6,2) NOT NULL COMMENT '考试及格分',
			`EXAM_COMMIT_NUM` int(2) NOT NULL COMMENT '参考最大次数',
			`EXAM_STATUS` int(1) NOT NULL COMMENT '发布状态0未发布，1已发布',
			`EXAM_YEAR` varchar(5) NOT NULL COMMENT '年份',
			`EXAM_PAPER_ID` bigint(20) DEFAULT NULL COMMENT '关联试卷ID',
			`EXAM_DISCRIPTION` varchar(1000) DEFAULT NULL COMMENT '考试备注',
			`OPERATOR_USER_ACCOUNT` varchar(20) NOT NULL COMMENT '修改人',
			`OPERATOR_TIME` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '修改时间',
			`TARGET_DOMAIN_CODE` varchar(20) DEFAULT NULL COMMENT '发布目标单位编号（发布时回填）',
			`RANK` varchar(100) DEFAULT NULL COMMENT '职务级别（发布时回填）',
			`EXAM_DIPLOMA_ID` bigint(20) DEFAULT NULL COMMENT '关联证书',
			`DIPLOMA_NAME` varchar(200) DEFAULT NULL COMMENT '证书标题(关联证书后回填',
			`DIPLOMA_PICTURE_PATH` varchar(200) DEFAULT NULL COMMENT '证书背景图片保存位置(关联证书后回填)',
			`INDUSTRY_CODES` varchar(1000) DEFAULT NULL,
			`LANGUAGE` int(2) NOT NULL DEFAULT '1' COMMENT 'è¯­è¨€ï¼ˆ0:å…¨éƒ¨,1:æ±‰è¯­,2:ç»´è¯­,3:è’è¯­,4:å“ˆè¯­ï¼‰',
			`EXT1` int(1) NOT NULL DEFAULT '1' COMMENT '成绩计入学分的字段标识（0 是，1否）',
			`EXT2` int(3) DEFAULT NULL COMMENT '成绩所占比例',
			`EXT3` varchar(1) DEFAULT NULL,
			`EXT4` varchar(1) DEFAULT NULL,
			`EXT5` varchar(1) DEFAULT NULL,
			PRIMARY KEY (`ID`),
			KEY `DOMAIN_CODE` (`DOMAIN_CODE`),
			KEY `EXAM_PAPER_ID` (`EXAM_PAPER_ID`)
			) ENGINE=InnoDB AUTO_INCREMENT=365 DEFAULT CHARSET=utf8;
```

```bash
change master to 
master_host='172.16.1.53',
master_user='rep',
master_password='123',
master_log_file='mysql-bin.000002',
master_log_pos=154;


CHANGE MASTER TO MASTER_HOST='172.16.1.52', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000004', MASTER_LOG_POS=154, MASTER_USER='rep', MASTER_PASSWORD='123';

nohup masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf --ignore_last_failover < /dev/null > /etc/mha/app1/manager.log 2>&1 &


CHANGE MASTER TO MASTER_HOST='172.16.1.53', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000001', MASTER_LOG_POS=696, MASTER_USER='rep', MASTER_PASSWORD='123';

CHANGE MASTER TO MASTER_HOST='172.16.1.51', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000006', MASTER_LOG_POS=154, MASTER_USER='rep', MASTER_PASSWORD='123';


mha_status=`masterha_check_status --conf=/etc/mha/app1.cnf`
mha_status=`echo $mha_status | awk -F '[ :)]+' '{print $6}'`
if [ "$mha_status" == "PING_OK" ];then
  echo "mha_status: $mha_status"
  sleep 0.5
  continue
fi

```

