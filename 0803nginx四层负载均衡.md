## Nginx四层负载均衡

#### 课前回顾

```bash
# 七层负载
## 负载均衡的软件
- nginx
- haproxy
- LVS
- F5（硬件）
## 共有云中的负载均衡
阿里云：slb
腾讯云：clb
青云：qlb
ucloud：ulb
## 七层和四层的区别
七层是应用层，识别域名
四层是传输层，识别端口
## 七层负载的语法
upstream：建立后端服务器的连接池
proxy：反向代理web，java
## 负载均衡处理请求主要是根据：调度算法
轮询 按照顺序依次分配请求
加权轮询 按照权重分配请求 weight=2
IP哈希 优点：可以做会话保持（session共享）缺点：无法做到负载均衡
URL哈希 根据URL来轮询分配请求到后端服务器
最小连接数 哪台服务器的请求数量最少，就分配到哪台服务器
## 配置
upstream blog_drz_com {
	server 172.16.1.7;
	server 172.16.1.8;
}
server{
	listen 80;
	server_name blog.drz.com;
	location / {
		proxy_pass http://blog_drz_com;
		proxy_next_upstream error timeout http_500 http_502 http_503 http_504;   # 负载均衡常见故障
	}
}
```

#### Nginx负载均衡会话保持

会话保持：将用户登录的状态记录下来，并且保持用户登录。
做会话保持的方式：
​				nginx 的 ip_hash （运维）
​				session共享（开发）
cookie：前端记录会话保持
session：后端记录会话保持

##### 环境准备

| 主机名   | 软件                   | 外网IP     | 内网IP       |
| ----- | -------------------- | -------- | ---------- |
| web01 | phpmyadmin,nginx,php | 10.0.0.7 | 172.16.1.7 |
| web02 | phpmyadmin,nginx,php | 10.0.0.8 | 172.16.1.8 |
| lb01  | nginx                | 10.0.0.5 | 172.16.1.5 |

##### 部署web

```bash
[root@wb01 conf.d]# vim /etc/nginx/conf.d/php.conf
server{
	listen 80;
	server_name php.drz.com;
	root /code/phpmyadmin;
	location / {
		index index.php index.html;
	}
	location ~ \.php$ {
		fastcgi_pass unix:/code/php71w.sock;
		include /etc/nginx/fastcgi_params;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	}
}
[root@wb01 conf.d]# unzip phpMyAdmin-4.9.0.1-all-languages.zip
[root@wb01 conf.d]# mv phpMyAdmin-4.9.0.1-all-languages phpmyadmin
[root@web01 phpmyadmin]# chown -R www.www phpmyadmin
[root@web01 phpmyadmin]# cp config.sample.inc.php config.inc.php
[root@web01 phpmyadmin]# vim config.inc.php
	$cfg['Servers'][$i]['host'] = '172.16.1.51';
[root@web01 phpmyadmin]# chown www.www /var/lib/php/session/

登陆数据库db01,授权一个可以远程登陆的用户
[root@db01 ~]# mysql
MariaDB [(none)]> select user,host from mysql.user;      #查看用户和主机
+-----------+-----------+
| user      | host      |
+-----------+-----------+
| blog_user | %         |
| zh_user   | %         |
| root      | 127.0.0.1 |
| root      | ::1       |
|           | db01      |
| root      | db01      |
|           | localhost |
| root      | localhost |
+-----------+-----------+
8 rows in set (0.00 sec)

# 授权给root用户并设置密码使其可以远程登陆
MariaDB [(none)]> grant all on *.* to root@'%' identified by '123';  
Query OK, 0 rows affected (0.00 sec)

```

##### 配置负载均衡

```bash
[root@lb01 conf.d]# vim php_upstream.conf
upstream php_drz_com {
	server 172.16.1.7;
	server 172.16.1.8;
}
server{
	listen 80;
	server_name php.drz.com;
	location / {
		proxy_pass http://php_drz_com;
		include /etc/nginx/proxy_params;
	}
}
[root@lb01 conf.d]# vim /etc/nginx/proxy_params 
proxy_next_upstream error timeout http_500 http_502 http_503 http_504;  #添加进去以后直接调用

```

#### 配置session共享

##### 环境准备

| 主机名 | 软件                 | 外网IP    | 内网IP      |
| ------ | -------------------- | --------- | ----------- |
| web01  | phpmyadmin,nginx,php | 10.0.0.7  | 172.16.1.7  |
| web02  | phpmyadmin,nginx,php | 10.0.0.8  | 172.16.1.8  |
|        |                      |           |             |
| db01   | redis                | 10.0.0.51 | 172.16.1.51 |

##### 部署db01环境

```bash
# 1.安装redis
[root@db01 ~]# yum install redis -y
# 2.修改redis配置文件
[root@db01 ~]# vim /etc/redis.conf
bind 127.0.0.1 172.16.1.51
# 3.启动redis
[root@db01 ~]# systemctl start redis
# 4.加入开机自启
[root@db01 ~]# systemctl enable redis
# 5.检查端口
[root@db01 ~]# netstat -lntup|grep 6379
# 6.检查进程
[root@db01 ~]# ps -ef|grep redis
# 7.连接redis
[root@db01 ~]# redis-cli
127.0.0.1:6379>
       select +数字  ：进入该数字表示的数据库
       KEYS *   :查看redis库里的文件
       TTL 文件名 :查看会话保持剩余时间
       del 文件名 ：删除文件
       expire 文件名 数字  :修改会话保持时间
# 8.修改程序，将session存放到Redis中
[root@web01 phpmyadmin]# vim /etc/php.ini
1231 session.save_handler = redis
1265 session.save_path = "tcp://172.16.1.51:6379"
1295 session.auto_start = 1

[root@web01 phpmyadmin]# vim /etc/php-fpm.d/www.conf
396 ;php_value[session.save_handler] = files
397 ;php_value[session.save_path] = /var/lib/php/session
# 9.重启php
[root@web01 phpmyadmin]# systemctl restart php-fpm
```

#### 四层负载均衡

根据 OSI 七层模型，四层负载均衡，在传输层做负载均衡

##### 应用场景

4层负载可以保证7层负载的高可用
端口映射(端口转发)

##### 四层负载小结

1、四层负载均衡仅能转发TCP/IP协议、UDP协议、通常用来转发端口，如：tcp/22、udp/53； 
2、四层负载均衡可以用来解决七层负载均衡端口限制问题；（七层负载均衡最大使用65535个端口号）;
3、四层负载均衡可以解决七层负载均衡高可用问题；（多台后端七层负载均衡能同事的使用）; 
4、四层的转发效率比七层的高得多，但仅支持tcp/ip协议，不支持http和https协议； 
5、通常大并发场景通常会选择使用在七层负载前面增加四层负载均衡。

##### 四层负载做端口映射

```bash
[root@m01 ~]# vim /etc/yum.repos.d/nginx.repo 
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/7/$basearch/
gpgcheck=0
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key

#在m01上安装nginx
[root@m01 yum.repos.d]# yum install -y nginx




[root@lb01 conf.d]# vim /etc/nginx/nginx.conf
######################## 放在events和http层之间 #########################################
stream {
	upstream web02_ssh {
	server 172.16.1.8:22;	
	}
	upstream db01_ssh {
	server 172.16.1.51:22;
	}
	server {
		listen 2222;
		proxy_pass web02_ssh;
	}
	server {
		listen 2223;
		proxy_pass db01_ssh;
	}
}

[root@lb01 conf.c]# vim lb_db01.conf
stream {
	upstream db01_ssh {
		server 172.16.1.51:22;
	}
	server {
		listen 2223;
		proxy_pass db01_ssh;
	}
}
```

##### stream做4层负载

```bash
[root@m01 ~]# vim /etc/nginx/nginx.conf
stream {
############# 下面是4层负载均衡 ###############
	upstream lb {
		server 172.16.1.5:80;
		server 172.16.1.6:80;
	}
	server {
		listen 80;
		proxy_pass lb;
		proxy_connect_timeout 3s;
		proxy_timeout 3s;
	}
}
端口映射：
- 虚拟机
- nginx stream
- 防火墙 iptables firewalld
## 4层负载添加日志
log_format proxy '$remote_addr $remote_port - [$time_local] $status $protocol '
'"$upstream_addr" "$upstream_bytes_sent" "$upstream_connect_time"' ;
access_log /var/log/nginx/tcp.log proxy;




#如果需要日志则需要配置在stream下面
[root@web03 conf.c]# cat lb_domain.conf 
stream {
    log_format  proxy '$remote_addr $remote_port - [$time_local] $status $protocol '
                  '"$upstream_addr" "$upstream_bytes_sent" "$upstream_connect_time"' ;
    access_log /var/log/nginx/proxy.log proxy;
    upstream lb {
            server 172.16.1.5:80 weight=5 max_fails=3 fail_timeout=30s;
            server 172.16.1.6:80 weight=5 max_fails=3 fail_timeout=30s;
    }

    server {
            listen 80;
            proxy_connect_timeout 3s;
            proxy_timeout 3s;
            proxy_pass lb;
    }
}
```

