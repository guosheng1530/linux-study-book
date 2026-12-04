# MySQL安装区别

## MySQL安装部署

### MySQL5.6编译安装

```bash
# 0.安装依赖
[root@db02 mysql-5.6.50]# yum install -y cmake openssl-devel ncurses-devel autoconf
# 1.下载源码包
[root@db02 ~]# wget https://downloads.mysql.com/archives/get/p/23/file/mysql5.6.50.tar.gz
# 2.解压
[root@db02 ~]# tar xf mysql-5.6.50.tar.gz
# 3.进入安装目录
[root@db02 ~]# cd mysql-5.6.50/
# 4.生成使用cmake
#程序存放位置
cmake . -DCMAKE_INSTALL_PREFIX=/app/mysql-5.6.50 \
#数据存放位置
-DMYSQL_DATADIR=/app/mysql-5.6.50/data \
#socket文件存放位置
-DMYSQL_UNIX_ADDR=/app/mysql-5.6.50/tmp/mysql.sock \
#使用utf8字符集
-DDEFAULT_CHARSET=utf8 \
#校验规则
-DDEFAULT_COLLATION=utf8_general_ci \
#使用其他额外的字符集
-DWITH_EXTRA_CHARSETS=all \
#支持的存储引擎
-DWITH_INNOBASE_STORAGE_ENGINE=1 \
-DWITH_FEDERATED_STORAGE_ENGINE=1 \
-DWITH_BLACKHOLE_STORAGE_ENGINE=1 \
#禁用的存储引擎
-DWITHOUT_EXAMPLE_STORAGE_ENGINE=1 \
#启用zlib库支持（zib、gzib相关）
-DWITH_ZLIB=bundled \
#启用SSL库支持（安全套接层）
-DWITH_SSL=bundled \
#启用本地数据导入支持
-DENABLED_LOCAL_INFILE=1 \
#编译嵌入式服务器支持
-DWITH_EMBEDDED_SERVER=1 \
# mysql5.6支持了google的c++mock框架了，允许下载，否则会安装报错。
-DENABLE_DOWNLOADS=1 \
#禁用debug（默认为禁用）
-DWITH_DEBUG=0
-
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
-DWITH_SSL=system \
-DENABLED_LOCAL_INFILE=1 \
-DWITH_EMBEDDED_SERVER=1 \
-DENABLE_DOWNLOADS=1 \
-DWITH_DEBUG=0
----------------------------------------------------------------------------------------------------
# 5.编译
[root@db02 mysql-5.6.50]# make
# 6.安装
[root@db02 mysql-5.6.50]# make install
# 7.后面的步骤就是二进制安装的所有步骤
# 7.1 创建软连接
[root@db02 app]# ln -s /app/mysql-5.6.50 /app/mysql
# 7.2 创建MySQL系统用户
[root@db02 app]# useradd mysql -s /sbin/nologin -M
# 7.3 进入初始化目录
[root@db02 app]# cd /app/mysql/scripts/
# 7.4 初始化
[root@db02 scripts]# ./mysql_install_db --user=mysql --basedir=/app/mysql --datadir=/app/mysql/data
# 7.5 进入support目录
[root@db02 scripts]# cd /app/mysql/support-files/
# 7.6 拷贝配置文件
[root@db02 support-files]# cp my-default.cnf /etc/my.cnf
cp: overwrite ‘/etc/my.cnf’? y
# 7.7 拷贝启动脚本
[root@db02 support-files]# cp mysql.server /etc/init.d/mysqld
# 7.8 修改配置文件
[root@db02 support-files]# vim /etc/my.cnf
[mysqld]
basedir=/app/mysql
datadir=/app/mysql/data
socket=/app/mysql/data/mysql.sock
###### 或者：######
# 创建socket文件目录
mkdir /app/mysql-5.6.50/tmp
chown mysql.mysql /app/mysql/tmp/
# 7.9 启动
[root@db02 support-files]# /etc/init.d/mysqld start
Starting MySQL.Logging to '/app/mysql/data/db02.err'.
SUCCESS!
# 7.10添加环境变量
[root@db02 support-files]# echo 'export PATH="/app/mysql/bin:$PATH"' >/etc/profile.d/mysql.sh
# 7.11 加载环境变量
[root@db02 support-files]# source /etc/profile
## mysql在启动之前，先读取配置文件
```

### MySQL5.7编译安装

```bash
#创建安装目录
[root@db02 ~]# mkdir /app && cd /app
#1.安装依赖
[root@db02 /app]# yum install -y gcc gcc-c++ automake autoconf
[root@db02 /app]# yum install -y make cmake bison-devel ncurses-devel libaio-devel openssl-devel
#2.下载编译包和boost包
[root@db02 /app]#
wget https://boostorg.jfrog.io/artifactory/main/release/1.77.0/source/boost_1_77_0.tar.gz
wget https://downloads.mysql.com/archives/get/p/23/file/mysql-5.7.32.tar.gz
#登录boost.org下载也可以

#3.解压
[root@db02 /app]# tar xf boost_1_59_0.tar.gz -C /usr/local/
[root@db02 /app]# tar xf mysql-5.7.32.tar.gz
# 4.进入安装目录
[root@db02 /app]# cd mysql-5.7.32

# 生成: 如果生产时抛出异常，解决异常以后重新生成需要删除生成的缓存文件。rm -f CMakeCache.txt
# 5.生成使用cmake
[root@db02 mysql-5.7.32]#
cmake . -DCMAKE_INSTALL_PREFIX=/app/mysql-5.7.32 \
-DMYSQL_DATADIR=/app/mysql-5.7.32/data \
-DMYSQL_UNIX_ADDR=/app/mysql-5.7.32/tmp/mysql.sock \
-DDOWNLOAD_BOOST=1 \
-DWITH_BOOST=/usr/local/boost_1_59_0 \
-DDEFAULT_CHARSET=utf8 \
-DDEFAULT_COLLATION=utf8_general_ci \
-DWITH_EXTRA_CHARSETS=all \
-DWITH_INNOBASE_STORAGE_ENGINE=1 \
-DWITH_FEDERATED_STORAGE_ENGINE=1 \
-DWITH_BLACKHOLE_STORAGE_ENGINE=1 \
-DWITHOUT_EXAMPLE_STORAGE_ENGINE=1 \
-DWITH_ZLIB=bundled \
-DWITH_SSL=system \
-DENABLED_LOCAL_INFILE=1 \
-DWITH_EMBEDDED_SERVER=1 \
-DENABLE_DOWNLOADS=1 \
-DWITH_DEBUG=0 

# 5.编译,安装
[root@db02 mysql-5.7.32]# make && make install
set password=PASSWORD('4')

# 7.后面的步骤就是二进制安装的所有步骤
# 7.1 创建软连接
[root@db02 app]# ln -s /app/mysql-5.7.32 /app/mysql
# 7.2 创建MySQL系统用户
[root@db02 app]# useradd mysql -s /sbin/nologin -M
# 7.3 进入初始化目录
[root@db02 app]# cd /app/mysql/scripts/
# 7.4 初始化
[root@db02 scripts]# ./mysql_install_db --user=mysql --basedir=/app/mysql --datadir=/app/mysql/data
# 7.5 进入support目录
[root@db02 scripts]# cd /app/mysql/support-files/
# 7.6 拷贝配置文件
[root@db02 support-files]# cp my-default.cnf /etc/my.cnf
cp: overwrite ‘/etc/my.cnf’? y
# 7.7 拷贝启动脚本
[root@db02 support-files]# cp mysql.server /etc/init.d/mysqld
# 7.8 修改配置文件
[root@db02 support-files]# vim /etc/my.cnf
[mysqld]
basedir=/app/mysql
datadir=/app/mysql/data
socket=/app/mysql/data/mysql.sock
###### 或者：######
# 创建socket文件目录
mkdir /app/mysql-5.7.32/tmp
chown mysql.mysql /app/mysql/tmp/
# 7.9 启动
[root@db02 support-files]# /etc/init.d/mysqld start
Starting MySQL.Logging to '/app/mysql/data/db02.err'.
SUCCESS!
# 7.10添加环境变量
[root@db02 support-files]# echo 'export PATH="/app/mysql/bin:$PATH"' >/etc/profile.d/mysql.sh
# 7.11 加载环境变量
[root@db02 support-files]# source /etc/profile
## mysql在启动之前，先读取配置文件
```



### MySQL5.7二进制安装

```bash
# 0.安装依赖
[root@db03 bin]# yum install -y libaio
# 1.解压
[root@db03 ~]# tar xf mysql-5.7.32-linux-glibc2.12-x86_64.tar.gz
# 2.创建一个安装目录
[root@db03 ~]# mkdir /app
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
--initialize：初始密码
--initialize-insecure：不创建初始密码
# 8.记录初始密码
sj&j41#dju&E
# 9.进入support目录
[root@db03 mysql]# cd /app/mysql/support-files/
# 10.拷贝启动脚本到/etc/init.d/
[root@db03 support-files]# cp mysql.server /etc/init.d/mysqld
# 11.修改脚本
[root@db03 support-files]# sed -i 's#/usr/local#/app#g' /etc/init.d/mysqld
# 12.修改默认配置文件
[root@db03 support-files]# vim /etc/my.cnf
[mysqld]
# 13.启动
[root@db03 support-files]# /etc/init.d/mysqld start
Starting MySQL.Logging to '/app/mysql/data/db03.err'.
SUCCESS!
# 14.添加环境变量
[root@db03 support-files]# echo 'export PATH="/app/mysql/bin:$PATH"' > /etc/profile.d/mysql.sh
# 15.加载环境变量
[root@db03 support-files]# source /etc/profile
# 16.连接MySQL
[root@db03 support-files]# mysql -uroot -p'sj&j41#dju&E'
# 17.修改MySQL初始密码
[root@db03 support-files]# mysqladmin -uroot -p'sj&j41#dju&E' password '123'
```

![image-20210927173850640](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210927173851741-1146316186.png)

## 使用systemd管理MySQL

```bash
[root@db02 ~]# vim /usr/lib/systemd/system/mysqld.service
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
ExecStart=/app/mysql/bin/mysqld --defaults-file=/etc/my.cnf
ExecStop=kill -HUP `cat /app/mysql/data/db02.pid`
LimitNOFILE = 5000
## 一定要配合配置文件
[root@db02 ~]# vim /etc/my.cnf
[mysqld]
basedir=/app/mysql
datadir=/app/mysql/data
或者
ExecStart=/app/mysql/bin/mysqld --user=mysql --basedir=/app/mysql --datadir=/app/mysql/data
ExecStop=kill -HUP `cat /app/mysql/data/db02.pid`
```

## 误删除root用户

###方法一

```bash
# 1.停掉MySQL
[root@db01 ~]# /etc/init.d/mysqld stop
# 2.启动mysql
[root@db01 ~]# mysqld_safe --skip-grant-tables --skip-networking
--skip-grant-tables：跳过MySQL的授权表
--skip-networking：不允许网络连接
# 3.连接数据库
[root@db01 data]# mysql
# 错误做法1
mysql> create user root@localhost;
# 错误做法2
mysql> grant all on *.* to root@'localhost' identified by '123';
# 往表中插入数据（错误做法3）
insert into user(user,host,password,ssl_cipher,x509_issuer,x509_subject)
values('root','localhost',password('123'),'','','');
# 4.往表中插入数据
insert into mysql.user values (‘localhost’,’root’,PASSWORD(‘123’),
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
‘Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’Y’,
’’,
’’,
’’,
’’,0,0,0,0,’mysql_native_password’,’’,’N’);
# 5.重新启动mysql
[root@db01 data]# /etc/init.d/mysqld restart
```

### 方法二

```bash
# 1.停掉MySQL
[root@db01 ~]# /etc/init.d/mysqld stop
# 2.启动mysql
[root@db01 ~]# mysqld_safe --skip-grant-tables --skip-networking
--skip-grant-tables：跳过MySQL的授权表
--skip-networking：不允许网络连接
# 3.连接数据库
[root@db01 data]# mysql
mysql> flush privileges;
mysql> grant all on *.* to root@'localhost' identified by '123';
[root@db01 data]# /etc/init.d/mysqld restart
```

