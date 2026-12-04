### Web进阶Nginx常用模块

nginx的配置文件非常灵活，可随意编写，但是每行需以  ；结尾除非此行有{    } 
配置文件的位置/etc/nginx/conf.d/*.conf   表示在/etc/nginx/conf.d/目录下必须以  .conf结尾才行

#### nginx 目录索引模块

ngx_http_autoindex_module 模块处理以斜杠字符（'/'）结尾的请求，并生成目录列表。
 当ngx_http_index_module 模块找不到索引文件时，通常会将请求传递给 ngx_http_autoindex_module 模块。

```bash
Syntax: autoindex on | off;
Default:
autoindex off;
Context: http, server, location
例：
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
		autoindex on;
		}
}


## autoindex的优化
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
		autoindex on;
## 修改时间为当前系统时间（不使用格林威治时间）
		autoindex_localtime on;
## 显示文件大小（显示单位）
		autoindex_exact_size off;
		}
}

```

#### Nginx的状态模块

```bash
状态模块，需要配置URL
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
autoindex on;
## 修改时间为当前系统时间（不使用格林威治时间）
autoindex_localtime on;
## 显示文件大小（显示单位）
autoindex_exact_size off;
}
location /nginx_status {
## 开启
stub_status;
}
}

```



![0719](C:\Users\Administrator\Pictures\Camera Roll\0719.png)

```bash
Active connections # 当前活动的连接数
accepts # 当前的总连接数TCP
handled # 成功的连接数TCP
requests # 总的http请求数
Reading # 请求
Writing # 响应
Waiting # 等待的请求数，开启了keepalive
# 注意, 一次TCP的连接，可以发起多次http的请求, 如下参数可配置进行验证
keepalive_timeout 0; # 类似于关闭长连接
keepalive_timeout 65; # 65s没有活动则断开连接
```

#### nginx访问控制模块

```bash
------------------------------------- 基于 IP 的访问控制模块 ---------------------------------------
location / {
allow IP或者网段;
deny IP或者网段，all;
}
location / {
## 允许单个IP访问
allow 10.0.0.1;
## 允许一个网段访问
allow 10.0.0.0/24;
## 拒绝所有
deny all;
}
--------------------------------------- 基于用户登录的访问控制模块 ----------------------------------
## 页面需要用户认证，使用htpasswd命令
# 1.安装httpd-tools工具
[root@web02 auth]# yum install -y httpd-tools
# 2.创建认证用户目录
[root@web02 auth]# mkdir /etc/nginx/auth
# 3.创建一个用户名和密码
[root@web02 auth]# htpasswd -b -c /etc/nginx/auth/zls_auth zls 123
Adding password for user zls
location /cc {
root /code/auth;
index index.html;
auth_basic "ruozhi ni cai bu dao";
auth_basic_user_file /etc/nginx/auth/zls_auth;
}

```

#### nginx的访问限制模块

```bash
----------------------------------- ngx_http_limit_conn_module (限制连接数) -----------------------
http{
...
## http层设置，针对远端的IP开辟一块内存空间，空间名称=zls_zone:空间大小1m
limit_conn_zone $remote_addr zone=zls_zone:1m;
...
server{
...
## server层调用，允许同时最高2个IP访问
limit_conn zls_zone 2;
...
}
}

---------------------------------- ngx_http_limit_req_module (限制请求频率) ------------------------
http{
...
## 请求频率限制
limit_req_zone $binary_remote_addr zone=suibian:1m rate=1r/s;
...
server{
location / {
limit_req zone=suibian burst=2 nodelay;
}
}
}
-------------------------------## http层设置 ---------------------------------------------------
[root@web02 conf.d]# cat /etc/nginx/nginx.conf
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log notice;
pid /var/run/nginx.pid;
events {
worker_connections 1024;
}
http {
include /etc/nginx/mime.types;
default_type application/octet-stream;
log_format main '$remote_addr - $remote_user [$time_local] "$request" '
'$status $body_bytes_sent "$http_referer" '
'"$http_user_agent" "$http_x_forwarded_for"';
access_log /var/log/nginx/access.log main;
sendfile on;
#tcp_nopush on;
keepalive_timeout 65;
#gzip on;
## 连接数限制
limit_conn_zone $remote_addr zone=zls_zone:1m;
## 请求频率限制
limit_req_zone $binary_remote_addr zone=suibian:1m rate=1r/s;
include /etc/nginx/conf.d/*.conf;
}
------------------ ## server层或者location层调用 ------------------------------------
[root@web02 conf.d]# cat /etc/nginx/conf.d/game.drz.com.conf
server{
# 监听80端口
listen 80;
# 指定访问的域名
server_name game.drz.com;
limit_req zone=suibian burst=2 nodelay;
# 配置URL
location / {
# 站点目录
root /code/h5_games;
# 指定主页面
autoindex on;
autoindex_localtime on;
autoindex_exact_size off;
}
location /aa {
stub_status;
allow 10.0.0.1;
deny all;
}
location /bb {
default_type text/html;
return 200 "tz";
}
location /cc {
root /code/auth;
index index.html;
auth_basic "ruozhi ni cai bu dao";
auth_basic_user_file /etc/nginx/auth/zls_auth;
}
}
```

##### 限制模块优化

```bash
# yum -y install php71w php71w-cli php71w-common php71w-devel php71wembedded php71w-gd php71w-mcrypt php71w-mbstring php71w-pdo php71w-xml php71w-fpm php71w-mysqlnd php71w-opcache php71w-pecl-memcached php71w-pecl-redis php71w-peclmongodb
```

