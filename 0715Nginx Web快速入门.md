## Nginx Web快速入门

### Nginx 的概述

Nginx 是一个开源且高性能、可靠的Http Web服务、代理服务。
开源：直接获取源代码，GPL协议
高性能：支持海量并发

#### 选择nginx的原因

1.Nginx技术成熟，具备的功能是企业最常使用而且最需要的
2.适合当前主流架构趋势, 微服务、云架构、中间层
3.统一技术栈, 降低维护成本, 降低技术更新成本。
**Nginx:**采用Epool网络模型，Apache采用Select模型
**Select: **当用户发起一次请求，select模型就会进行一次遍历扫描，从而导致性能低下。
**Epool:** 当用户发起请求，epool模型会直接进行处理，效率高效，并无连接限制。

### 源码安装Nginx

Nginx 的官方网站：[TP](https://nginx.org/download/nginx-1.20.1.tar.gz)

```BASH
# 1.获取Nginx的源码包
[root@web01 ~]# mkdir /source_code
[root@web01 ~]# cd /source_code/
[root@web01 source_code]# wget https://nginx.org/download/nginx-1.20.1.tar.gz
# 2. 安装nginx的依赖包
[root@web01 nginx-1.20.1]# yum install -y pcre-devel zlib-devel
	# 2.1解压
	[root@web01 source_code]# tar xf nginx-1.20.1.tar.gz
	# 2.2生成
	[root@web01 source_code]# ./configure --prefix=/app/nginx-1.20.1
	# 2.3编译
	[root@web01 source_code]# make
	# 2.4安装
	[root@web01 source_code]# make install
# 3.安装后做软链接
[root@web01 source_code]# ln -s /app/nginx-1.20.1 /app/nginx
# 4.添加nginx命令的环境变量
[root@web01 source_code]# vim /etc/profile
PATH="/app/nginx/sbin:$PATH"
# 5.加载环境变量
[root@web01 source_code]# source /etc/profile
# 6.检测配置文件
[root@web01 source_code]# nginx -t
nginx: the configuration file /app/nginx-1.20.1/conf/nginx.conf syntax is ok
nginx: configuration file /app/nginx-1.20.1/conf/nginx.conf test is successful
# 7.启动nginx服务
[root@web01 source_code]# nginx
# 8.检测nginx进程
[root@web01 source_code]# ps -ef|grep [n]ginx
root 39281 1 0 10:58 ? 00:00:00 nginx: master process nginx
nobody 39283 39281 0 10:58 ? 00:00:00 nginx: worker process
# 9.检测nginx的端口
[root@web01 source_code]# netstat -lntup|grep 80
tcp 0 0 0.0.0.0:80 0.0.0.0:* LISTEN 39281/nginx:master
```

打开浏览器：http://10.0.0.7

### Yum安装nginx

```BASH
## 1.更改nginx的官方源
[root@web02 ~]# vim /etc/yum.repos.d/nginx.repo
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
## 2.压缩epel源，使用官方源
[root@web02 ~]# gzip /etc/yum.repos.d/epel.repo
## 3.yum安装
[root@web02 ~]# yum install -y nginx
## 4.启动nginx
[root@web02 ~]# systemctl start nginx
## 5.检查nginx的进程
[root@web02 ~]# ps -ef|grep '[n]ginx'
## 6.检查端口
[root@web02 ~]# netstat -lntup|grep 80


# 2.安装nginx
[root@web01 source_code]# yum install -y nginx
--prefix=/app/nginx-1.20.1/nginx --with-compat --with-file-aio --with-threads --withhttp_addition_module --with-http_auth_request_module --with-http_dav_module --withhttp_flv_module --with-http_gunzip_module --with-http_gzip_static_module --withhttp_mp4_module --with-http_random_index_module --with-http_realip_module --withhttp_secure_link_module --with-http_slice_module --with-http_ssl_module --withhttp_stub_status_module --with-http_sub_module --with-http_v2_module --with-mail --with-mail_ssl_module --with-stream --with-stream_realip_module --withstream_ssl_module --with-stream_ssl_preread_module --with-cc-opt='-O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector-strong --param=ssp-buffer-size=4 -grecord-gcc-switches -m64 -mtune=generic -fPIC' --with-ld-opt='-Wl,-z,relro -Wl,-z,now -pie'
```

###  部署nginx网站

```bash
# 1.添加nginx虚拟主机配置
[root@web02 ~]# vi /etc/nginx/conf.d/game.drz.com.conf
server{
# 监听80端口
listen 80;
# 指定访问的域名
server_name game.drz.com;
# 配置URL
location / {
# 站点目录
root /code/h5_games;
# 指定主页面
index index.html;
		   }
	  }
# 2.创建站点目录
[root@web02 ~]# mkdir /code
# 3.修改站点目录权限
[root@web02 ~]# chown nginx.nginx /code/
# 4.部署代码
[root@web02 ~]# mv h5_games.zip /code/
# 5.解压代码
[root@web02 ~]# unzip h5_games.zip
# 6.重新加载nginx的配置文件
[root@web02 code]# systemctl reload nginx
# 7.本地域名解析
windows打开：C:\Windows\System32\drivers\etc\hosts文件
10.0.0.8 game.drz.com
# 8.打开浏览器：http://game.drz.com
```



### Nginx相关的配置文件

1.Nginx主配置文

| 路径                             | 类型   | 作用                 |
| ------------------------------ | ---- | ------------------ |
| /etc/nginx/nginx.conf          | 配置文件 | nginx主配置文件         |
| /etc/nginx/conf.d/default.conf | 配置文件 | 默认网站配置文件（虚拟主机配置文件） |

2.Nginx代理相关参数文件

| 路径                        | 类型类型 | 作用            |
| :------------------------ | :--- | ------------- |
| /etc/nginx/fastcgi_params | 配置文件 | Fastcgi代理配置文件 |
| /etc/nginx/scgi_params    | 配置文件 | scgi代理配置文件    |
| /etc/nginx/uwsgi_params   | 配置文件 | uwsgi代理配置文件   |

3.Nginx编码相关配置文件

| 路径                    | 类型类型 | 作用               |
| --------------------- | ---- | ---------------- |
| /etc/nginx/win-utf    | 配置文件 | Nginx编码转换映射文件    |
| /etc/nginx/koi-utf    | 配置文件 | Nginx编码转换映射文件    |
| /etc/nginx/koi-win    | 配置文件 | Nginx编码转换映射文件    |
| /etc/nginx/mime.types | 配置文件 | Content-Type与扩展名 |

4.Nginx管理相关命令

| 路径                    | 类型类型 | 作用              |
| --------------------- | ---- | --------------- |
| /usr/sbin/nginx       | 命令   | Nginx命令行管理终端工具  |
| /usr/sbin/nginx-debug | 命令   | Nginx命令行与终端调试工具 |

5.Nginx日志相关目录与文件

| 路径                     | 类型类型 | 作用            |
| ---------------------- | ---- | ------------- |
| /var/log/nginx         | 目录   | Nginx默认存放日志目录 |
| /etc/logrotate.d/nginx | 配置文件 | Nginx默认的日志切割  |

### Nginx的配置文件讲解

```BASH
0 ✓ 11:58:52 root@web01,172.16.1.7:~ # vim /etc/nginx/nginx.conf
-------------------------- 核心模块 -------------------------
## 服务的启动用户
user nginx;
## worker进程（子进程），根据cpu的核心数
worker_processes auto;
## 错误日志，以及日志的级别
error_log /var/log/nginx/error.log notice;
## pid文件的存放路径
pid /var/run/nginx.pid;
-------------------------------------------------------------
----------------------- 事件驱动模块 -------------------------
events {
## 每个worker进程最大连接数
worker_connections 1024;
}
-------------------------------------------------------------
------------------------ HTTP网站配置 ----------------------------
http {
	server {
	}
## 默认nginx支持的文件类型
	include /etc/nginx/mime.types;
## 默认需要下载的类型
	default_type application/octet-stream;
## 日志格式 格式名称
	log_format main '$remote_addr - $remote_user [$time_local] "$request" '
'$status $body_bytes_sent "$http_referer" '
'"$http_user_agent" "$http_x_forwarded_for"';
## 日志的路径，调用日志格式
	access_log /var/log/nginx/access.log main;
## 高效文件传输
	sendfile on;
	#tcp_nopush on;
## 长链接超时时间
	keepalive_timeout 65;
## 传输过程中压缩
	#gzip on;
## 虚拟主机相关配置（网站的配置）
server {
## 监听在80端口
		listen 80;
## 配置访问的域名或者IP或者主机
		server_name _;
		## 该网站的站点目录
		root 	/usr/share/nginx/html;
		## 404页面的报错路径
		error_page 404 /404.html;
		## 页面跳转的相关配置
		location = /404.html {
		}
		error_page 500 502 503 504 /50x.html;
		location = /50x.html {
		}
	}
## 包含所有nginx的虚拟主机配置文件
	include /etc/nginx/conf.d/*.conf;
}
-------------------------------------------------------------
```

