## nginx动静分离

### 课前回顾

#### 环境准备

| 主机名   | 角色   | 软件            | 外网IP      | 内网IP        |
| ----- | ---- | ------------- | --------- | ----------- |
| m01   | 四层负载 | nginx         | 10.0.0.61 | 172.16.1.61 |
| lb01  | 七层负载 | nginx         | 10.0.0.5  | 172.16.1.5  |
| lb02  | 七层负载 | nginx         | 10.0.0.6  | 172.16.1.6  |
| web01 | 网站   | nginx、 、php   | 10.0.0.7  | 172.16.1.7  |
| web02 | 网站   | nginx 、php    | 10.0.0.8  | 172.16.1.8  |
| db01  | 数据库  | mariadb、redis | 10.0.0.51 | 172.16.1.51 |

#### 部署

```bash
-------------------------------------------部署web -----------------------------------------------
# 1.安装nginx
[root@web01 ~]# yum install -y nginx
# 2.安装PHP
[root@web01 ~]# rpm -Uvh *.rpm
# 3.创建用户和组
[root@web01 ~]# groupadd www -g 666
[root@web01 ~]# useradd www -u 666 -g 666 -s /sbin/nologin -M
# 4.修改nginx主配置文件
[root@web01 ~]# cat /etc/nginx/nginx.conf
user www;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;
include /usr/share/nginx/modules/*.conf;
events {
worker_connections 1024;
}
http {
log_format main '$remote_addr - $remote_user [$time_local] "$request" '
'$status $body_bytes_sent "$http_referer" '
'"$http_user_agent" "$http_x_forwarded_for"';
access_log /var/log/nginx/access.log main;
sendfile on;
tcp_nopush on;
tcp_nodelay on;
keepalive_timeout 65;
types_hash_max_size 4096;
client_max_body_size 100m;
include /etc/nginx/mime.types;
default_type application/octet-stream;
include /etc/nginx/conf.d/*.conf;
}
# 5.修改php-fpm的配置文件
[root@web01 ~]# vim /etc/php-fpm.d/www.conf
[www]
user = www
group = www
listen = /dev/shm/php71w.sock
# 6.添加博客虚拟主机配置文件
[root@web01 ~]# vim /etc/nginx/conf.d/blog.drz.com.conf
server {
	listen 8000;
	server_name blog.drz.com;
	root /code/wordpress;
	index index.php index.html;
	location ~ \.php$ {
		fastcgi_pass unix:/dev/shm/php71w.sock;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		include /etc/nginx/fastcgi_params;
	}
}
# 7.添加phpmyadmin虚拟主机配置文件
[root@web01 ~]# vim /etc/nginx/conf.d/blog.drz.com.conf
server {
	listen 8001;
	server_name php.drz.com;
	root /code/phpmyadmin;
	index index.php index.html;
	location ~ \.php$ {
		fastcgi_pass unix:/dev/shm/php71w.sock;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		include /etc/nginx/fastcgi_params;
	}
}
# 8.检查nginx配置文件
[root@web01 ~]# nginx -t
# 9.启动nginx和php 加入开机自启
[root@web01 ~]# systemctl start nginx php-fpm
[root@web01 ~]# systemctl enable nginx php-fpm
# 10.修改php socket文件权限
[root@web01 ~]# chown www.www /dev/shm/php71w.sock
# 11.部署代码
[root@web01 ~]# tar xf wordpress_\(2\).tgz
[root@web01 ~]# unzip phpMyAdmin-4.9.0.1-all-languages.zip
[root@web01 ~]# mv phpMyAdmin-4.9.0.1-all-languages phpmyadmin
[root@web01 ~]# rm -f phpMyAdmin-4.9.0.1-all-languages.zip wordpress_\(2\).tgz
# 12.授权
[root@web01 code]# chown -R www.www /code/

--------------------------------------部署数据库 ---------------------------------------------
# 1.安装数据库
[root@db01 ~]# yum install -y mariadb-server
# 2.启动mysql
[root@db01 ~]# systemctl start mariadb
# 3.创建库，用户
[root@db01 ~]# mysql
MariaDB [(none)]> grant all on *.* to blog_user@'%' identified by '123';
Query OK, 0 rows affected (0.00 sec)
MariaDB [(none)]> create database wp charset utf8;
Query OK, 1 row affected (0.00 sec)

-----------------------------------------七层负载 -----------------------------------------------
# 1.安装nginx
[root@lb01 ~]# yum install -y nginx
# 2.修改配置文件
[root@lb01 ~]# vim /etc/nginx/conf.d/blog_upstream.conf
upstream blog_drz_com {
server 172.16.1.7:8000;
server 172.16.1.8:8000;
}
server {
listen 7000;
server_name blog.drz.com;
location / {
proxy_pass http://blog_drz_com;
include /etc/nginx/proxy_params;
}
}
[root@lb01 ~]# vim /etc/nginx/proxy_params
proxy_set_header Host $http_host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_connect_timeout 30;
proxy_send_timeout 60;
proxy_read_timeout 60;
proxy_buffering on;
proxy_buffer_size 32k;
proxy_buffers 4 128k;
proxy_http_version 1.1;
proxy_next_upstream error timeout http_500 http_502 http_503 http_504;
[root@lb01 ~]# vim /etc/nginx/conf.d/php_upstream.conf
upstream php_drz_com {
	server 172.16.1.7:8001;
	server 172.16.1.8:8001;
}
	server {
		listen 7001;
		server_name php.drz.com;
		location / {
			proxy_pass http://php_drz_com;
			include /etc/nginx/proxy_params;
		}
}

-----------------------------------------四层负载 -------------------------------------------------
# 1.安装官方的nginx
[root@m01 yum.repos.d]# vim nginx.repo
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
[root@m01 yum.repos.d]# yum install -y nginx
# 2.修改配置文件
stream {
upstream blog_drz_com {
server 172.16.1.5:7000;
server 172.16.1.6:7000;
}
server {
listen 80;
proxy_pass blog_drz_com;
}
upstream php_drz_com {
server 172.16.1.5:7001;
server 172.16.1.6:7001;
}
server {
listen 81;
proxy_pass php_drz_com;
}
}

---------------------------------------- 会话保持 -----------------------------------------------
 [root@web02 code]# chown www.www /var/lib/php/session
 
--------------------------------------- session 共享 ------------------------------------------
# 1.安装redis
[root@db01 ~]# yum install -y redis
# 2修改配置文件
[root@db01 ~]# vim /etc/redis.conf
bind 127.0.0.1 172.16.1.51
# 3.启动redis
```

### 动静分离原理

动静分离，通过中间件将动态请求和静态请求进行分离；

![动静分离](E:\个人学习文件\图片\动静分离.png)

### 动静分离实践

#### 环境准备

| 主机名   | 角色     | 软件     | 外网IP     | 内网IP       |
| ----- | ------ | ------ | -------- | ---------- |
| lb01  | 负载均衡   | nginx  | 10.0.0.5 | 172.16.1.5 |
| web01 | 静态资源网站 | nginx  | 10.0.0.7 | 172.16.1.7 |
| web02 | 动态资源网站 | tomcat | 10.0.0.8 | 172.16.1.8 |

#### 静态网站配置

```bash
# 1.修改nginx配置文件
[root@web01 begin]# vim /etc/nginx/conf.d/jing.conf
server {
	listen 80;
	server_name www.dj.com;
	location / {
		root /dj;
		index index.html;
	}
	location ~* \.(jpg|jpeg|gif|mp4|mp3|avi|png)$ {
		root /dj/static;
	}
	location ~ \.jsp {
		proxy_pass http://172.16.1.8:8080;
		proxy_set_header Host $http_host;
	}
}
# 2.创建一个静态页面
[root@web01 ~]# mkdir /dj
[root@web01 ~]# echo 'tangzong lsp' > /dj/index.html
# 3.创建静态资源目录
[root@web01 ~]# mkdir /dj/static
# 4.放入静态资源，视屏...图片...
# 5.打开浏览器访问http://www.dj.com
```

#### 动态网站配置

```bash
# 1.安装tomcat
[root@web02 ~]# yum install -y tomcat
# 2.创建默认站点目录
/usr/share/tomcat/webapps
[root@web02 ~]# mkdir /usr/share/tomcat/webapps/ROOT
# 3.部署java代码
[root@web02 ~]# vim /usr/share/tomcat/webapps/ROOT/dong.jsp
<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<HTML>
<HEAD>
<TITLE>曾老湿JSP Page</TITLE>
</HEAD>
<BODY>
<%
Random rand = new Random();
out.println("<h1>曾老湿随机数:<h1>");
out.println(rand.nextInt(99)+100);
%>
</BODY>
</HTML>
# 4.重启tomcat
[root@web02 ~]# systemctl restart tomcat
# 5.在浏览器里访问http://10.0.0.8:8080/dong.jsp

-----------------------------------------编辑web01里/dj/index.html --------------------------------
[root@lb01 ~]# vim /dj/index.html
<html lang="en">
<head>
        <meta charset="UTF-8" />
        <title>曾老湿测试ajax和跨域访问</title>
        <script src="http://libs.baidu.com/jquery/2.1.4/jquery.min.js"></script>
</head>
<script type="text/javascript">
$(document).ready(function(){
        $.ajax({
        type: "GET",
        url: "http://www.dj.com/dong.jsp",
        success: function(data){
                $("#get_data").html(data)
        },
        error: function() {
                alert("哎呦喂,失败了,回去检查你服务去~");
        }
        });
});
</script>
        <body>
                <h1>曾老湿带你测试动静分离</h1>
                <img src="http://www.dj.com/yue.jpeg">
                <div id="get_data"></div>
        </body>
</html>
---------------------------------------------------------------------------------------------------

[root@web01 begin]# vim /etc/nginx/conf.d/jing.conf
server {
        listen 80;
        server_name www.dj.com;
        
        location / {
                root /dj;
                index index.html;
        }
        
        location ~* \.(jpg|png|gif)$ {
                proxy_pass http://172.16.1.7;
                proxy_set_header Host $http_host;
        }

        location ~ \.jsp {
                proxy_pass http://10.0.0.8:8080;
                proxy_set_header Host $http_host;
        }
}
```

#### Nginx资源分离

```bash
----------------------------------- 配置资源分离页面 -----------------------------------------------
[root@web01 dj]# vim /etc/nginx/conf.d/zy.conf
server {
listen 9000;
location / {
root /zy/android;
index index.html;
}
}
server {
listen 9001;
location / {
root /zy/iphone;
index index.html;
}
}
server {
listen 9002;
location / {
root /zy/pc;
index index.html;
}
}
# 创建站点目录
[root@web01 dj]# mkdir /zy/{android,iphone,pc} -p
# 这个步骤是开发的活（写不同资源的前端页面）
[root@web01 dj]# echo 'anzhuo' > /zy/android/index.html
[root@web01 dj]# echo 'iphone' > /zy/iphone/index.html
[root@web01 dj]# echo 'pc' > /zy/pc/index.html

------------------------------------- 资源分离 ----------------------------------------------------
[root@lb01 ~]# cat /etc/nginx/conf.d/zy.conf
upstream android {
server 172.16.1.7:9000;
# server 172.16.1.8:9000;
}
upstream iphone {
server 172.16.1.7:9001;
}
upstream pc {
server 172.16.1.7:9002;
}
server {
listen 80;
server_name www.zy.com;
location / {
if ($http_user_agent ~* "Android") {
proxy_pass http://android;
}
if ($http_user_agent ~* "Iphone") {
proxy_pass http://iphone;
}
if ($http_user_agent ~* "MSIE") {
return 403;
}
proxy_pass http://pc;
}
}

```

