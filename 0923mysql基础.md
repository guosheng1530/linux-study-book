#MySQL基础

## 什么是数据库管理系统

DBMS：（database manager system） 

- 管理数据 
- 存储数据

## 数据库管理系统分类

关系型数据库（RDBMS

- 使用SQL查询
- 以多张二维表的方式来存储，又给多张表建立了一定的关系（关系型数据库）

非关系型数据库（NoSQL） 

- 不使用SQL语句 
- 以JSON格式存储

### 关系型数据库和非关系型数据库的功能对比

| 功能           | 关系型数据库 | 非关系型数据库 |
| -------------- | ------------ | -------------- |
| 强大的查询功能 | 具备         | 不具备         |
| 强一致性       | 具备         | 不具备         |
| 二级索引       | 具备         | 不具备         |
| 灵活模式       | 不具备       | 具备           |
| 扩展性         | 弱           | 强             |
| 性能           | 低           | 高             |

## MySQL部署（二进制）

**版本选择**

MySQL官网：[TP](https://www.mysql.com)

![image-20210923182624923](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210923182625916-669382660.png)

选择社区稳定版

![image-20210923182723586](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210923182724041-2119964307.png)

![image-20210923183440846](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210923183441311-1488702346.png)

![image-20210923183550012](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210923183550466-2080409708.png)

![image-20210923183853768](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210923183854254-1978787953.png)

潜规则： 

- MySQL5.6：选择小版本是偶数版，GA版 
- MySQL5.7：选择小版本是偶数版，GA版，5.7.20（MGR）

### 安装步骤

```bash
1.安装依赖
[root@db01 scripts]# yum install -y autoconf libaio

2.解压
[root@db01 ~]# tar xf mysql-5.6.50-linux-glibc2.12-x86_64.tar.gz

3.MySQL目录
[root@db01 ~]# ll mysql-5.6.50-linux-glibc2.12-x86_64
total 216
drwxr-xr-x 2 root root 4096 Sep 23 20:30 bin
drwxr-xr-x 3 root root 18 Sep 23 20:30 data
drwxr-xr-x 2 root root 55 Sep 23 20:29 docs
drwxr-xr-x 3 root root 4096 Sep 23 20:30 include
drwxr-xr-x 3 root root 316 Sep 23 20:29 lib
-rw-r--r-- 1 7161 31415 198041 Sep 23 2020 LICENSE
drwxr-xr-x 4 root root 30 Sep 23 20:30 man
drwxr-xr-x 10 root root 291 Sep 23 20:30 mysql-test
-rw-r--r-- 1 7161 31415 587 Sep 23 2020 README
drwxr-xr-x 2 root root 30 Sep 23 20:30 scripts
drwxr-xr-x 28 root root 4096 Sep 23 20:30 share
drwxr-xr-x 4 root root 4096 Sep 23 20:30 sql-bench
drwxr-xr-x 2 root root 136 Sep 23 20:30 support-files

4.创建软件安装目
[root@db01 ~]# mkdir /app

5.拷贝安装目录
[root@db01 ~]# mv mysql-5.6.50-linux-glibc2.12-x86_64 /app/mysql-5.6.50

6.做软连接
[root@db01 ~]# ln -s /app/mysql-5.6.50 /app/mysql

7.进入初始化目录
[root@db01 ~]# cd /app/mysql/scripts/

8.创建mysql系统用户
[root@db01 scripts]# useradd mysql -s /sbin/nologin -M

9.初始化数据库
[root@db01 scripts]# ./mysql_install_db --user=mysql --basedir=/app/mysql --datadir=/app/mysql/data
 
10.拷贝配置文件
[root@db01 mysql]# cp /app/mysql/my.cnf /etc/
cp: overwrite ‘/etc/my.cnf’? y

11.拷贝启动脚本
[root@db01 support-files]# cp /app/mysql/support-files/mysql.server /etc/init.d/mysqld

12.修改脚本
[root@db01 support-files]# vim /etc/init.d/mysqld
:%s#/usr/local#/app#g

13.启动服务
[root@db01 support-files]# /etc/init.d/mysqld start
Starting MySQL SUCCESS!

14.添加环境变量
[root@db01 support-files]# vim /etc/profile.d/mysql.sh
export PATH="/app/mysql/bin:$PATH"
[root@db01 support-files]# echo 'export PATH="/app/mysql/bin:$PATH"' >>/etc/profile.d/mysql.sh

15.重新加载环境变量
[root@db01 support-files]# source /etc/profile



####MySQL免交互使用
mysql -uroot -p123 -e "create database aa charset utf8;"
mysql -u root -p123 -e "show databases"
```

#### 如何解决误删除数据库

```bash
# 1.第一种误删方式
truncate mysql.user;
## 1）.如果有备份：使用近期的备份去恢复，因为用户表的变动很小，使用最近的备份基本是能够恢复所有数据的。

## 2）.没有备份
	[1]查找my.cnf文件的位置:find -name my.cnf 编辑配置文件 vim /etc/my.cnf 
	[2]找到[mysqld],在它的后面任意下一行添加如下代码：skip-grant-tables(跳过授权表)  退出 重新启动数据库
	[3]进入数据库 依次输入： create user 'root'@'%' identified by '123'; flush privileges; 退出
	[4]编辑配置文件删除：skip-grant-tables 重新启动数据库
	[5]


# 2.第二种误删方式
delete from mysql.user;
如果是使用delete删除了mysql.user表的数据，直接通过binlog2sql生成回滚数据插入即可
```

![image-20210924101811521](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210924101813100-1788112182.png)

```bash
l9a3,dwBRs8#
```

