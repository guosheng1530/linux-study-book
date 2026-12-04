# Zabbix基础入门

**监控的作用:**监控系统，主要起到一个预警的作用，在问题来临时，可以让我们及时发现问题，定位问题

## 单机监控命令

### CPU监控

```bash
[root@db01 ~]# w
17:36:08 up 9 days, 7 min, 1 user, load average: 0.00, 0.01, 0.05
USER TTY FROM LOGIN@ IDLE JCPU PCPU WHAT
root pts/3 10.0.0.1 Sat17 0.00s 0.64s 0.05s w
[root@db01 ~]# who
root pts/3 2021-10-23 17:13 (10.0.0.1)
[root@db01 ~]# whoami
root

[root@db01 ~]# top -n 1
[root@db01 ~]# glances
[root@db01 ~]# htop
[root@db01 ~]# uptime
# 将time放在要执行的命令前面，就能得到该命令的执行时间
[root@db01 ~]# time
```

### 内存监控

```bash
[root@db01 ~]# free -h
total used free shared buff/cache available
Mem: 972M 129M 346M 39M 497M 611M
Swap: 1.0G 8.5M 1.0G
[root@db01 ~]# free -m
total used free shared buff/cache available
Mem: 972 129 346 39 497 611
Swap: 1023 8 1015
#进程占用内存公式
pmem = VmRSS / MemTotal * 100
process mem = 虚拟内存 / 总内存 * 100

[root@web02 ~]# cat mem.py
#!/usr/bin/env python
# _*_ coding:UTF-8 _*_
# 收集程序所占用的物理内存大小，占所有物理内存的比例
# Python: 2.7.6
 
import sys
import os
from subprocess import Popen,PIPE
 
def get_pid(program):
    '获取目标程序的PID列表'
    p = Popen(['pidof',program],stdout=PIPE,stderr=PIPE)
    pids,stderrput = p.communicate()
#     pids = p.stdout.read()  #这种方法也是可以的
#     这里也可以对stderrput来进行判断
    if pids:
        return pids.split()
    else:
        raise ValueError
 
def mem_calc(pids):
    '计算PIDs占用的内存大小'
    mem_total = 0
    for pid in pids:
        os.chdir('/proc/%s' % pid)
        with open('status') as fd:
            for line in fd:
                if line.startswith('VmRSS'):
                    mem = line.strip().split()[1]
                    mem_total += int(mem)
                    break
    return mem_total
 
 
def mem_percent(mem):
    '计算程序内存占用物理内存的百分比'
    with open('/proc/meminfo') as fd:
        for line in fd:
            if line.startswith('MemTotal'):
                total = line.strip().split()[1]
        percent = (float(mem)/int(total)) * 100
    return percent
 
 
def main():
    try:
        program = sys.argv[1]
        pids = get_pid(program)
    except IndexError as e:
        sys.exit('%s need a Program name ' % __file__)
    except ValueError as e:
        sys.exit('%s not a Process Name or not Start' % program )
    mem_total = mem_calc(pids)
    percent = mem_percent(mem_total)
    return program,mem_total,percent
 
if __name__ == '__main__':
    program,mem_total,mem_percent=main()
    print('进程名称:%s\n物理内存为:%s\n百分比为:%.2f%%'% (program,mem_total,mem_percent))

```

### 磁盘监控命令

```bash
[root@db01 ~]# df -i
Filesystem Inodes IUsed IFree IUse% Mounted on
/dev/sda3 9704960 51022 9653938 1% /
devtmpfs 121762 377 121385 1% /dev
tmpfs 124487 1 124486 1% /dev/shm
tmpfs 124487 724 123763 1% /run
tmpfs 124487 16 124471 1% /sys/fs/cgroup
/dev/sda1 256000 326 255674 1% /boot
tmpfs 124487 1 124486 1% /run/user/0

[root@db01 ~]# df -h
Filesystem Size Used Avail Use% Mounted on
/dev/sda3 19G 5.1G 14G 28% /
devtmpfs 476M 0 476M 0% /dev
tmpfs 487M 0 487M 0% /dev/shm
tmpfs 487M 45M 443M 10% /run
tmpfs 487M 0 487M 0% /sys/fs/cgroup
/dev/sda1 497M 120M 378M 25% /boot
tmpfs 98M 0 98M 0% /run/user/0

## 监控磁盘读写
[root@db01 ~]# iotop
Total DISK READ : 0.00 B/s | Total DISK WRITE : 0.00 B/s
Actual DISK READ: 0.00 B/s | Actual DISK WRITE: 0.00 B/s

## 监控磁盘IO
[root@db01 ~]# iostat -dm 1 1
Linux 3.10.0-957.el7.x86_64 (db01) 10/25/2021 _x86_64_ (1 CPU)
Device: tps MB_read/s MB_wrtn/s MB_read MB_wrtn
scd0 0.00 0.00 0.00 1 0
sda 0.42 0.01 0.01 6323 7486

## 监控磁盘IO.....
[root@db01 ~]# dstat -cdngy
----total-cpu-usage---- -dsk/total- -net/total- ---paging-- ---system--
usr sys idl wai hiq siq| read writ| recv send| in out | int csw
0 0 100 0 0 0|8508B 10k| 0 0 | 0 11B| 153 252
0 1 99 0 0 0| 0 0 | 22k 24k| 0 0 | 286 453
0 0 100 0 0 0| 0 0 | 25k 26k| 0 0 | 312 473
0 0 100 0 0 0| 0 0 | 14k 16k| 0 0 | 285 465

```

### 网络监控命令

```bash
[root@db01 ~]# iftop 按 p 查看谁占用带宽
[root@db01 ~]# nethogs
[root@db01 ~]# ifconfig
[root@db01 ~]# route
```

### TCP

```bash
127 ✗ 10:15:26 root@driver-zeng,172.24.156.150:~ # netstat -an|awk '/^tcp/
{++state[$NF]} END {for(key in state) print key," \t" ,state[key]}'
LISTEN 15
ESTABLISHED 8

0 ✓ 10:15:39 root@driver-zeng,172.24.156.150:~ # netstat -an|awk '/^tcp/{print
$6}'|sort |uniq -c|sort -nr
15 LISTEN
4 ESTABLISHED

[root@db01 ~]# ss|awk '/^tcp/{print $2}'|sort|uniq -c|sort -nr
48 ESTAB

```

### 系统的oom

```bash
[root@web02 ~]# dd < /dev/zero > /dev/null bs=2000M
[root@web02 ~]# tail -f /var/log/messages
Out of memory: Kill process 29957 (dd) score 366 or sacrifice child
Killed process 29957 (dd) total-vm:2532680kB, anon-rss:1416508kB, filers:0kB
```

## 部署zabbix

### 环境准备

| 主机名   | 外网IP        | 内网IP          | 角色                |
| -------- | ------------- | --------------- | ------------------- |
| **db01** | **10.0.0.51** | **172.16.1.51** | **zabbix3.0服务端** |
| **db02** | **10.0.0.52** | **172.16.1.52** | **zabbix3.0客户端** |
| db03     | 10.0.0.53     | 172.16.1.53     | zabbix5.0服务端     |
| db04     | 10.0.0.54     | 172.16.1.54     | zabbix5.0客户端     |

### zabbix3.0部署

```bash
# 1.下载zabbix3.0官方源
rpm -ivh http://repo.zabbix.com/zabbix/3.4/rhel/7/x86_64/zabbix-release-3.4-1.el7.noarch.rpm
# 阿里云源
rpm -ivh https://mirrors.aliyun.com/zabbix/zabbix/3.4/rhel/7/x86_64/zabbix-release3.4-2.el7.noarch.rpm

# 2.安装zabbix相关软件
[root@db01 ~]# yum install -y zabbix-server-mysql zabbix-web-mysql

# 3.安装zabbix客户端
[root@db01 ~]# yum install -y zabbix-agent

# 4.安装MySQL，并启动
- 源码 5.6
- 源码 5.7
- 二进制 5.6
- 二进制 5.7
- yum 5.6
- yum 5.7
[root@db01 ~]# /etc/init.d/mysqld start

# 5.进入zabbix sql文件目录
[root@db01 ~]# cd /usr/share/doc/zabbix-server-mysql-3.4.15/

# 6.登录MySQL创建zabbix库和用户
[root@db01 zabbix-server-mysql-3.4.15]# mysql -uroot -p123
#6.1创建zabbix数据库
mysql> create database zabbix character set utf8 collate utf8_bin;
Query OK, 1 row affected (0.00 sec)
#6.2创建zabbix用户
mysql> grant all privileges on zabbix.* to zabbix@localhost identified by '123';
Query OK, 0 rows affected, 1 warning (0.00 sec)

# 7.导入数据
[root@db01 zabbix-server-mysql-3.4.15]# zcat create.sql.gz |mysql -uroot -p123 zabbix

# 8.修改zabbix配置文件
[root@db01 ~]# vim /etc/zabbix/zabbix_server.conf
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=123

# 9.启动zabbix server
[root@db01 zabbix-server-mysql-3.4.15]# systemctl restart zabbix-server

# 10.检查端口
[root@db01 zabbix-server-mysql-3.4.15]# netstat -lntup|grep 10051
tcp 0 0 0.0.0.0:10051 0.0.0.0:* LISTEN
86371/zabbix_server
tcp6 0 0 :::10051 :::* LISTEN
86371/zabbix_server

# 11.编辑Zabbix前端的PHP配置（修改时区）
[root@db01 zabbix-server-mysql-3.4.15]# vim /etc/httpd/conf.d/zabbix.conf
php_value max_execution_time 300
php_value memory_limit 128M
php_value post_max_size 16M
php_value upload_max_filesize 2M
php_value max_input_time 300
php_value max_input_vars 10000
php_value always_populate_raw_post_data -1
php_value date.timezone Asia/Shanghai

# 12.启动httpd
[root@db01 zabbix-server-mysql-3.4.15]# systemctl start httpd
systemctl start zabbix-server zabbix-agent rh-nginx116-nginx rh-php72-php-fpm
# 13.访问zabbix页面
http://10.0.0.51/zabbix

# 14.创建MySQL sock文件存放目录
/var/lib/mysql/

# 15.授权
chown mysql.mysql /var/libmysql

# 16.修改MySQL配置文件
socket=/var/lib/mysql/mysql.sock

# 17.修改zabbix server配置文件
[root@db01 ~]# vim /etc/zabbix/zabbix_server.conf
DBSocket=/var/lib/mysql/mysql.sock

# 18.重启MySQL httpd zabbix-server
[root@db01 zabbix]# /etc/init.d/mysqld restart
Shutting down MySQL.. SUCCESS!
Starting MySQL. SUCCESS!

[root@db01 zabbix]# systemctl restart httpd zabbix-server

# 19.启动客户端
[root@db01 zabbix]# systemctl start zabbix-agent


```

### zabbix5.0部署

```bash
# 1.下载源
[root@db03 ~]# rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbixrelease-5.0-1.el7.noarch.rpm

# 2.安装服务端和客户端
[root@db03 ~]# yum install -y zabbix-server-mysql zabbix-agent

# 3.安装zabbix前端
[root@db03 ~]# yum install centos-release-scl -y

# 4.修改zabbix.repo文件
[root@db03 ~]# vim /etc/yum.repos.d/zabbix.repo

[zabbix-frontend]
name=Zabbix Official Repository frontend - $basearch
baseurl=http://repo.zabbix.com/zabbix/5.0/rhel/7/$basearch/frontend
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-ZABBIX-A14FE591

# 5.安装前端
[root@db03 ~]# yum install zabbix-web-mysql-scl zabbix-nginx-conf-scl -y

# 6.创建zabbix库和用户
mysql> create database zabbix charset utf8 collate utf8_bin;
Query OK, 1 row affected (0.00 sec)
mysql> grant all on zabbix.* to zabbix@'localhost' identified by '123';
Query OK, 0 rows affected, 1 warning (0.03 sec)

# 7.导入数据
[root@db03 ~]# cd /usr/share/doc/zabbix-server-mysql-5.0.17/
[root@db03 zabbix-server-mysql-5.0.17]# zcat create.sql.gz |mysql -uzabbix -p123 zabbix

# 8.修改zabbix配置文件
[root@db03 ~]# vim /etc/zabbix/zabbix_server.conf
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=123
DBSocket=/tmp/mysql.sock

# 9.修改nginx配置文件
[root@db03 ~]# vim /etc/opt/rh/rh-nginx116/nginx/conf.d/zabbix.conf
listen 80;
server_name zabbix.drz.com;
#server标签内的注释打开，并修改域名


# 10.修改php配置文件
[root@db03 ~]# vim /etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf
[zabbix]
user = nginx
group = nginx
listen = /var/opt/rh/rh-php72/run/php-fpm/zabbix.sock
listen.acl_users = nginx
listen.allowed_clients = 127.0.0.1
pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
php_value[session.save_handler] = files
php_value[session.save_path] = /var/opt/rh/rh-php72/lib/php/session/
php_value[max_execution_time] = 300
php_value[memory_limit] = 128M
php_value[post_max_size] = 16M
php_value[upload_max_filesize] = 2M
php_value[max_input_time] = 300
php_value[max_input_vars] = 10000
php_value[date.timezone] = Asia/Shanghai

# 11.授权
[root@db03 ~]# chown nginx.nginx /var/opt/rh/rh-php72/lib/php/session/

-----------------------------------------------------客户端-------------------------------------------------------------------------
# 1.下载源
[root@db04 ~]# rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm

# 2.安装客户端
[root@db04 ~]# yum install -y zabbix-agent

#3.修改客户端配置文件
[root@db04 ~]# vim /etc/zabbix/zabbix_agentd.conf

#将客户端与服务端绑定，以便链接
Server=127.0.0.1,172.16.1.53,10.0.0.53
ServerActive=127.0.0.1,172.16.1.53,10.0.0.53

#4.重启客户端
[root@db04 ~]# systemctl restart zabbix-agent
```

zabbix-server配置文件优化

```bash
[root@db03 ~]# vim /etc/zabbix/zabbix_server.conf
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=123
DBSocket=/tmp/mysql.sock
StartPollers=20
StartPollersUnreachable=20
CacheSize=8M
HistoryCacheSize=16M
HistoryIndexCacheSize=4M
```

