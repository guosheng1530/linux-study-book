

#走进云计算-docker基础

## 什么是Docker

Docker 是Docker.Inc公司开源的，一个基于LXC技术之上构建的Container容器引擎，源码托管在GitHub上，基 于Go语言，并基于Apache2.0协议开源。 Docker是通过内核虚拟化技术（namespace及cgroup等）来提供容器的资源隔离与安全保障等。 由于Docker通过操作系统层的虚拟化实现隔离，所以Docker容器在运行时，不需要类似虚拟机（VM）额外的操作系统 开销，提高资源利用率。

## 容器与虚拟机对比

传统虚拟化和docker分层对比

![image-20211115212729901](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115212732285-1271996397.png)

VM虚拟化和Docker特性对比

| 特性       | Docker             | VM         |
| ---------- | ------------------ | ---------- |
| 启动速度   | 秒级               | 分钟级     |
| 硬盘使用   | 一般为MB           | 一般为GB   |
| 性能       | 接近原生           | 弱于原生   |
| 系统支持量 | 单机支持上千个容器 | 一般几十个 |
| 隔离性     | 安全隔离           | 完全隔离   |

## 什么是容器

容器是隔离的环境中运行的一个进程,如果进程结束,容器就会停止,容器的隔离环境,拥有自己的ip地址,系统文件,主机 名,进程管理

程序: 代码,软件,命令 

进程:正在运行的程序

## namespace 和 cgroup

**namespace 资源隔离** 

内核提供了namespace的机制用来隔离相关资源，namespace设计之初就是为了实现轻量级的系统资源隔离，可以 让容器中的进程仿佛置身于一个独立的系统环境中。

| Namespace | 系统调用参数  | 隔离内容                   |
| --------- | ------------- | -------------------------- |
| UTC       | CLONE_NEWUTC  | 主机名和域名               |
| IPC       | CLONE_NEWIPC  | 信号量，消息队列，共享内存 |
| PID       | CLONE_NEWPID  | 进程号                     |
| Network   | CLONE_NEWNET  | 网络设备，网络栈，端口     |
| Mount     | CLONE_NEWNS   | 文件系统                   |
| User      | CLONE_NEWUSER | 用户和用户组               |

**cgroup**

cgroups 限制一个进程能够使用的资源。cpu，内存，硬盘io

**cgroup的四大作用：**

```bash
资源限制：例如设定任务指定内存
优先级分配：比如跟任务分配的CPU时间，片数，磁盘IO，带宽大小来控制任务的优先级
资源统计：统计CPU，内存，IO等资源使用时长，该功能比较适合用于计费
任务控制：cgroup可以对任务进行 运行，挂起，恢复等操作
```

## Docker三个重要概念

![image-20211115213324277](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115213327433-1973911659.png)

###镜像

Docker镜像可以看做是一个特殊的文件系统，除了提供容器运行时所需要的程序、库、资源、配置文件以外，还包含了 一些为运行时，准备的配置参数（匿名卷，环境变量，用户等），镜像是不可更改的

###容器

容器的定义和镜像，几乎是一模一样，唯一区别在于容器的最上面那一层是可读可写的。

### 仓库

仓库是Docker用来存放镜像的地方，类似于我们之前常用的代码仓库。 

通常一个仓库会包含，同一个软件，不同版本的镜像 

我们可以通过<仓库名>:<标签>格式来指定具体使用哪个版本的镜像，如果不给标签，那么默认以Latest作为默认标签

![image-20211115213451131](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115213453003-875471000.png)

## Docker组成部分

Docker是一个传统的C/S结构程序 

Docker Client 

Docker Server

## Docker部署及使用

清华源docker部署帮助网站：TP

```bash
# 1.先卸载以前使用的docker
yum remove -docker docker-common docker-selinux docker-engine
# 2.下载docker官方源
    wget -O /etc/yum.repos.d/docker-ce.repo https://download.docker.com/linux/centos/docker-ce.repo
# 3.替换官方源为 清华源
    sed -i 's+download.docker.com+mirrors.tuna.tsinghua.edu.cn/docker-ce+' /etc/yum.repos.d/docker-ce.repo
# 4.更新yum缓存
yum makecache fast
# 5.安装docker
    [root@db01 ~]# yum install docker-ce -y
# 6.查看docker版本
[root@db02 ~]# docker version
Client: Docker Engine - Community
Version: 20.10.10
API version: 1.41
Go version: go1.16.9
Git commit: b485636
Built: Mon Oct 25 07:44:50 2021
OS/Arch: linux/amd64
Context: default
Experimental: true
# 7.启动docker服务端并加入开机自启
[root@db02 ~]# systemctl start docker
[root@db02 ~]# systemctl enable docker

```

### 配置docker镜像站加速

1.登录阿里云，进入控制台

![image-20211115213944358](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115213948550-1075659483.png)

2.搜索镜像加速器

![image-20211115214145141](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115214147889-1339708130.png)

![image-20211115214111335](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115214113662-654768201.png)

3.在docker服务器上输入

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://46z2kybb.mirror.aliyuncs.com"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

### 启动人生中的第一个容器

```bash
[root@db01 ~]# docker run alpine /bin/echo "hello world"

Unable to find image 'alpine:latest' locally
latest: Pulling from library/alpine
97518928ae5f: Pull complete
Digest: sha256:635f0aa53d99017b38d1a0aa5b2082f7812b03e3cdb299103fe77b5c8a07f1d2
Status: Downloaded newer image for alpine:latest
hello world

[root@db01 ~]# docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES

[root@db01 ~]# docker ps -a
CONTAINER ID IMAGE COMMAND CREATED STATUS
PORTS NAMES
6b28aebeb5d2 alpine "/bin/echo 'hello wo…" 26 seconds ago Exited (0) 25
seconds ago fervent_shannon

## Docker设计理念：
1.一个容器，最好只做一件事
2.Docker运行容器，在PID进程为1的进程结束后，Docker结束运行
```

## Docker命令-镜像

```bash
Docker镜像的组成，仓库名称:镜像标签，标签不指定，默认是latest
# 拉取镜像潜规则：
1.拉取官方版
2.拉取星标最多的版本

## 1.下载镜像
[root@db01 ~]# #docker pull 仓库名称:镜像标签
[root@db01 ~]# docker pull centos:7

## 2.查找镜像
[root@db01 ~]# docker search centos

### 查找镜像黑科技
[root@db01 ~]# yum install -y jq
[root@db01 ~]# curl -s https://registry.hub.docker.com/v1/repositories/centos/tags|jq

## 3.查看下载好的镜像
[root@db01 ~]# docker images
-q：只查看所有镜像的ID

## 仓库名   ## 标签名 镜像id     ## 创建时间 ## 镜像大小
REPOSITORY   TAG     IMAGE ID   CREATED      SIZE
alpine latest 0a97eee8041e 2 days ago 5.61MB
centos centos7 eeb6ee3f44bd 2 months ago 204MB

## 4.删除镜像
[root@db01 ~]# docker rmi 仓库名:标签
[root@db01 ~]# docker rmi alpine:latest
[root@db01 ~]# docker rmi $(docker images -q)

[root@db01 ~]# #docker rmi ID
[root@db01 ~]# docker rmi 04661cdce581
## 5.导出镜像
[root@db01 ~]# docker save centos:7 -o centos_7.tar.gz
[root@db01 ~]# docker save centos:7 > centos_7_v2.tar.gz
## 6.导入镜像
[root@db02 ~]# docker load -i centos_7.tar.gz
[root@db02 ~]# docker load < centos_7_v2.tar.gz

```

## Docker命令-容器

```bash
# 1.查看正在运行的容器
[root@db01 ~]# docker ps

# 2.查看所有的容器
[root@db01 ~]# docker ps -a

# 3.运行容器
[root@db01 ~]# docker run centos:7
[root@db01 ~]# docker ps -a

CONTAINER ID IMAGE COMMAND CREATED STATUS
PORTS NAMES
ceccded0881c centos:7 "/bin/bash" 15 seconds ago Exited (0) 14 seconds ago
youthful_varahamihira

[root@db01 ~]# docker run -it -d centos:7 /bin/bash
-i：Keep STDIN open even if not attached # 提供一个交互的标准输入
-t：Allocate a pseudo-TTY # 提供一个终端设备
-d：Run container in background and print container ID # 启动容器，在后台运行，并打印ID

# 4.进入容器（连接到虚拟机中）
[root@db01 ~]# docker exec -it d15441db5e7c /bin/bash
[root@db01 ~]# docker exec -it vibrant_dhawan /bin/bash

# 5.停止容器
[root@db01 ~]# docker stop d15441db5e7c # ID 或者 名字
[root@db01 ~]# docker stop vibrant_dhawan
[root@db01 ~]# docker stop $(docker ps -q)
# 6.只查看容器id

## 只查看在运行的容器id
[root@db01 ~]# docker ps -q
d0795224cc70

## 查看所有容器的id
[root@db01 ~]# docker ps -aq
d0795224cc70
d15441db5e7c
781bf6115914
ceccded0881c

## 删除所有容器
docker rm $(docker ps -qa)
## 杀掉docker进程
docker kill ID 或者 名字

```

### Docker部署nginx项目

####端口映射，文件映射，拷贝文件到容器中

```bash
## 查看容器内部信息
[root@db01 ~]# docker inspect nginx:latest
-p 宿主机端口:容器端口
[root@db01 ~]# docker run -it -p 80:80 -d nginx
-p 宿主机IP:宿主机端口:容器端口
[root@db01 ~]# docker run -it -p 10.0.0.51:81:80 -d nginx
-P (大写)随机端口
[root@db01 ~]# docker run -it -P -d nginx
## 映射多个端口
[root@db01 ~]# docker run -it -p 80:80 -p 3306:3306 -p 9000:9000 -d nginx


docker run
-v 宿主机文件目录:容器文件目录
-v 宿主机文件路径:容器文件路径

docker cp 宿主机文件 容器ID:路径
docker cp 容器ID:文件路径 宿主机路径


# 1.拉nginx项目
[root@db01 ~]# docker pull nginx
# 2.启动nginx
[root@db01 ~]# docker run -d nginx
# 3.进入容器
[root@db01 ~]# docker exec -it f66e862ef70a /bin/bash
# 4.先查看镜像内，服务端口
[root@db01 ~]# docker inspect 仓库名:标签
# 5.端口映射
[root@db01 ~]# docker run -p 9999:80 -d nginx:latest
```

####docker容器命令

```bash
## 启动nginx容器
[root@db01 ~]# docker run -it -d -p 80:80 nginx
## 拷贝指定文件到docker容器中
[root@db01 ~]# docker cp h5_games.zip 96dc3c8ce6b6:/opt
## 进入容器
[root@db01 ~]# docker exec -it 96dc3c8c /bin/bash
## 查看opt目录
root@96dc3c8ce6b6:/# ls /opt/
h5_games.zip
sed -i 's#/usr/share/nginx/html#/opt/h5_game#g' default.conf
## 重启容器
[root@db01 ~]# docker restart 96dc3c8ce6b6



[root@db01 h5_game]# vim /opt/default.conf
server {
  listen 80;
  server_name localhost;
  location / {
    root /opt/h5_game;
    index index.html;
  }
}


docker 进入容器----nginx 不能够直接进入，需要分2步，先运行，在进入
[root@db01 h5_game]# docker run -it \
-p 80:80 \
-v /opt/h5_game:/opt/h5_game \
-v /opt/default.conf:/etc/nginx/conf.d/default.conf \
-d nginx
```

![image-20211116172211240](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211116172214787-406356425.png)

```BASH
原因：没有开启内核转发
## 临时开启
echo "1" > /proc/sys/net/ipv4/ip_forward
## 永久开启
vim /etc/sysctl.conf
net.ipv4.ip_forward = 1
```

### 手动制作docker镜像

```BASH
# 1.启动一个纯净系统的镜像
[root@db01 ~]# docker run -it -d centos:7 /bin/bash
# 2.连接到容器中
[root@db01 ~]# docker exec -it 7f3783f2f56d /bin/bash
# 3.删除默认国外源
[root@7f3783f2f56d yum.repos.d]# rm -fr /etc/yum.repos.d/*
# 4.下载base源
[root@7f3783f2f56d yum.repos.d]# curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo
# 5.下载epel源
[root@7f3783f2f56d yum.repos.d]# curl -o /etc/yum.repos.d/epel.repo http://mirrors.aliyun.com/repo/epel-7.repo
# 6.安装nginx
[root@7f3783f2f56d ~]# yum install -y nginx
# 7.优化Base源
sed -i '/mirrors.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
sed -i '/mirrors.cloud.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
# 8.修改配置文件
[root@7f3783f2f56d nginx]# sed -i 's#/usr/share/nginx/html#/opt/h5_game#g' /etc/nginx/nginx.conf
[root@7f3783f2f56d nginx]# sed -ri '43a\\tindex index.html;' /etc/nginx/nginx.conf
# 9.启动nginx
nginx -g "daemon off;"
# 10.部署代码
[root@db01 ~]# docker cp /opt/h5_game 7f3783f2f56d:/opt/
# 11.手动制作镜像
[root@db01 ~]# docker commit 容器ID 镜像名字:标签
[root@db01 ~]# docker commit 7f3783f2f56d centos_nginx:v1
## 12.导出镜像
[root@db01 ~]# docker save centos_nginx:v1 > c7_nginx_v1.tar.gz
[root@db01 ~]# scp c7_nginx_v1.tar.gz 172.16.1.52:/opt
## 13.导入镜像
[root@db02 ~]# docker load < /opt/c7_nginx_v1.tar.gz
## 14.启动镜像
[root@db02 ~]# docker run -it \
-p 81:80 \
-d centos_nginx:v1 \
nginx -g "daemon off;"
```

### 自动制作镜像

#### dockerfile常用选项

```BASH
FROM 基础镜像
RUN 制作镜像过程中需要的执行命令(安装服务)
CMD 容器启动的时候执行的初始命令，容易被替换(启动服务)
ENTRYPOINT 容器启动的时候执行的初始命令，不能被替换，如果同时使用CMD和ENTRYPOINT，cmd命令将作为 ENTRYPOINT命令的参数
ADD 把dockerfile当前目录下的文件拷贝到容器中（自动解压tar包）
COPY 把dockerfile当前目录下的文件拷贝到容器中（不解压tar包）
WORKDIR 指定容器的默认工作目录
EXPOSE 声明镜像要暴露的端口
VOLUME 随机的持久化卷
ENV 环境变量(ssh的密码,数据库的密码)
LABEL 镜像的属性标签
MAINTAINER 管理者标识
```

```BASH
## 目录结构
[root@db01 src]# tree -L 3 Dockerfile/
Dockerfile/
    └── nginx_game
        ├── Dockerfile
        └── h5_game
            ├── ceshi
            ├── game
            ├── img
            ├── index.html
            └── readme.txt



## 编写dockerfile
[root@db01 nginx_game]# vim Dockerfile
FROM centos:7
RUN rm -fr /etc/yum.repos.d/*
RUN curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos7.repo
RUN curl -o /etc/yum.repos.d/epel.repo http://mirrors.aliyun.com/repo/epel-7.repo
RUN sed -i '/mirrors.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
RUN sed -i '/mirrors.cloud.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
RUN yum install -y nginx
RUN sed -i 's#/usr/share/nginx/html#/opt/h5_game#g' /etc/nginx/nginx.conf
RUN sed -ri '43a\\tindex index.html;' /etc/nginx/nginx.conf
COPY h5_game /opt/h5_game
CMD ["nginx","-g","daemon off;"]
EXPOSE 80

## 构建镜像
[root@db01 nginx_game]# docker build -t c7_nginx:v2 .

## 查看镜像详细信息
[root@db01 nginx_game]# docker inspect c7_nginx:v2

## 启动容器
[root@db01 nginx_game]# docker run -it -p 99:80 -d c7_nginx:v2


## dockerfile 优化原则：
1：尽可能选择体积小linux发行版，alpine
2：尽可能合并RUN指令，清理无用的文件（yum缓存，源码包）
3：修改dockerfile，把变化的内容尽可能放在dockerfile结尾
4： 使用 \ 减少不必要的文件RUN 和 ADD


## 优化Dockerfile
FROM centos:7
RUN rm -fr /etc/yum.repos.d/* \
&& curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo \
&& curl -o /etc/yum.repos.d/epel.repo http://mirrors.aliyun.com/repo/epel-7.repo \
&& sed -i '/mirrors.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo \
&& sed -i '/mirrors.cloud.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo \
&& yum install -y nginx \
&& sed -i 's#/usr/share/nginx/html#/opt/h5_game#g' /etc/nginx/nginx.conf \
&& sed -ri '42a\\tindex index.html;' /etc/nginx/nginx.conf \
&& yum clean all
COPY h5_game /opt/h5_game
CMD ["nginx","-g","daemon off;"]
EXPOSE 80

## 导出镜像
[root@db01 nginx_game]# docker save c7_nginx:v3 > c7_nginx_v3.tar.gz
[root@db01 nginx_game]# scp c7_nginx_v3.tar.gz 172.16.1.52:/root
## 导入镜像
[root@db02 ~]# docker load < c7_nginx_v3.tar.gz
[root@db02 ~]# docker run -it -p 8888:80 -d c7_nginx:v3
```

### 作业：制作一个wordpress的镜像

```bash
---------------------------------------------- 手动制作 ----------------------------------------------------------------------------
# 1.使用一个基础镜像
[root@db01 ~]# docker pull centos:7
# 2.启动一个容器
[root@db01 ~]# docker run -it centos:7 /bin/bash
# 3.在容器中部署想要的服务
## 1）换源
[root@3b91f49d39d6 /]# rm -fr /etc/yum.repos.d/*
[root@3b91f49d39d6 /]# curl -o /etc/yum.repos.d/epel.repo http://mirrors.aliyun.com/repo/epel-7.repo
[root@3b91f49d39d6 /]# curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo
## 2）优化源
[root@3b91f49d39d6 /]# sed -i '/mirrors.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
[root@3b91f49d39d6 /]# sed -i '/mirrors.cloud.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
## 3）安装服务
[root@3b91f49d39d6 /]# yum install -y nginx mariadb-server
[root@db01 ~]# docker cp php.tgz 3b91f49d39d6:/opt
[root@3b91f49d39d6 opt]# tar xf php.tgz -C /opt
[root@3b91f49d39d6 opt]# yum localinstall *.rpm -y
[root@3b91f49d39d6 opt]# rm -fr /opt/*
[root@3b91f49d39d6 opt]# yum clean all
## 4）修改配置文件
[root@3b91f49d39d6 opt]# sed -i 's#user = apache#user = nginx#g' /etc/php-fpm.d/www.conf
[root@3b91f49d39d6 opt]# sed -i 's#group = apache#group = nginx#g' /etc/php-fpm.d/www.conf
[root@db01 ~]# cat nginx.conf

user nginx;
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
    
    include           /etc/nginx/mime.types;
    default_type      application/octet-stream;
    
    include /etc/nginx/conf.d/*.conf;
    server {
        listen 80;
        server_name _;
        root /code/wordpress;
        index index.php index.html;
        
        location ~ \.php$ {
            root /code/wordpress;
            fastcgi_pass 127.0.0.1:9000;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include fastcgi_params;
        }
    }
}

[root@db01 ~]# docker cp nginx.conf 3b91f49d39d6:/etc/nginx/nginx.conf
## 5）部署代码
[root@3b91f49d39d6 /]# mkdir /code
[root@db01 ~]# tar xf latest.tar.gz
[root@db01 ~]# docker cp /root/wordpress/ 3b91f49d39d6:/code/
[root@3b91f49d39d6 /]# chown nginx.nginx -R /code/
[root@3b91f49d39d6 /]# /usr/libexec/mariadb-prepare-db-dir %n
[root@3b91f49d39d6 /]# /usr/bin/mysqld_safe --basedir=/usr
[root@3b91f49d39d6 /]# mysqladmin -uroot password '123'
[root@3b91f49d39d6 /]# mysql -uroot -p123 -e "create database wordpress charset utf8"
[root@3b91f49d39d6 /]# mysql -uroot -p123 -e "grant all on wordpress.* to wordpress@'%' identified by '123'"


mysqld_safe Starting mysqld daemon with databases from /var/lib/mysql
/usr/sbin/php-fpm --nodaemonize --fpm-config /etc/php-fpm.conf &
/usr/sbin/nginx

## 6）制作镜像
docker commit 容器ID 镜像名:tag
docker images
[root@db01 ~]# docker run -it -p 80:80 -p 3306:3306 -d lnmp:wp /bin/sh /start.sh

--------------------------------------自动制作 --------------------------------------------------


```



##Docker容器化官方镜像

```bash
-------------------------------------------------------------MySQL-------------------------------------------------------------
## 启动一个MySQL
docker run \
--name mysql57 \
-p 3306:3306 \
-v /data/mysql/data:/var/lib/mysql \          #映射数据库，保证在容器被删的情况下，数据不会丢失
-e MYSQL_ROOT_PASSWORD=123 \
-d mysql:5.7 \
--character-set-server=utf8mb4 \
--collation-server=utf8mb4_unicode_ci

[root@db01 ~]# mkdir /data/mysql/data -p

-----------------------------------------------WordPress数据库容器--------------------------------
docker run \
--name mysql57 \
-v /data/mysql/data:/var/lib/mysql \
-p 3306:3306 \
-e MYSQL_DATABASE=wordpress \
-e MYSQL_USER=wordpress \
-e MYSQL_PASSWORD=222 \
-e MYSQL_ROOT_PASSWORD=123456 \
-d mysql:5.7 \
--character-set-server=utf8mb4 \
--collation-server=utf8mb4_unicode_ci

------------------------------------------------------es-----------------------------------------------------------------------
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.5.2



----------------------------------------------------------------zabbix-----------------------------------------------------
#zabbix数据库
docker run \
--name mysql57 \
--restart always \
-v /opt/mysql/data:/usr/lib/mysql \
-p 3306:3306 \
-e MYSQL_DATABASE=zabbix \
-e MYSQL_USER=zabbix \
-e MYSQL_PASSWORD=zabbix \
-e MYSQL_ROOT_PASSWORD=123 \
-d mysql:5.7 \
--character-set-server=utf8 \
--collation-server=utf8_bin

#zabbix后端
docker run \
--name zabbix-server-mysql \
--link mysql57 \
--restart always \
-p 10051:10051 \
-e DB_SERVER_HOST="mysql57" \
-e MYSQL_USER="zabbix" \
-e MYSQL_PASSWORD="zabbix" \
-d zabbix/zabbix-server-mysql

#zabbix前端
docker run \
--name zabbix-web-nginx-mysql \
--link mysql57 \
--link zabbix-server-mysql \
--restart always \
-p 80:8080 \
-e DB_SERVER_HOST="mysql57" \
-e MYSQL_USER="zabbix" \
-e MYSQL_PASSWORD="zabbix" \
-e ZBX_SERVER_HOST="zabbix-server-mysql" \
-e PHP_TZ="Asia/Shanghai" \
-d zabbix/zabbix-web-nginx-mysql

---------------------------------------------------gitlab-------------------------------------------------------------------------

sudo docker run --detach \
  --hostname gitlab.qy.com \
  --publish 443:443 --publish 82:80 --publish 83:22 \
  --name gitlab \
  --restart always \
  -v /gitlab/config:/etc/gitlab \
  -v /gitlab/logs:/var/log/gitlab \
  -v /gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ee:latest
  
  #获取密码
  sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
  Password: p5slULImCFvA20rbQ004soUoM5HfCiandopu7U1OhoQ=
```

## Docker网络

### Docker跟VMware对比

####**VMware**

```bash
# VM网络工作模式：
1.桥接模式
物理机网卡 和 虚拟机网卡桥接，让虚拟机IP和物理机IP在同一网段（上外网）
2.NAT模式
动态网络地址转换：让物理机的网卡编程路由器，虚拟机分配虚拟地址（上外网）
3.仅主机模式
让物理机成为一个局域网，所有其他虚拟机可自定义网段，但是不能上外网

## 查看网络模式
docker network ls
route -n
brctl show
```

#### Docker

##### 桥接模式：Bridge

在宿主机上起一个docker0网卡，其它容器桥接到docker0网卡，和宿主机同一网段（默认模式）

```bash
# Docker网络工作模式：
1.Bridge
2.Host
3.Container
4.None

## 0.查看docker网络，网卡模式

[root@db01 ~]# docker network ls
NETWORK ID NAME DRIVER SCOPE
bf879512e96f bridge bridge local
43406807c060 host host local
e9f69b17eba4 none null local

## 1.使用docker镜像做网络测试
[root@db01 ~]# docker pull busybox

## 2.运行容器
[root@db01 ~]# docker run -it -d busybox /bin/sh
[root@db01 ~]# docker exec -it a7ed209f3f9f /bin/sh

# 3.修改桥接网卡的IP----启动脚本
[root@db01 ~]# vim /usr/lib/systemd/system/docker.service
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock --bip=192.168.100.1/24
[root@db01 ~]# systemctl daemon-reload
[root@db01 ~]# systemctl restart docker

# 4.修改修改配置文件
[root@db01 ~]# vim /etc/docker/daemon.json
{
  "bip": "192.168.200.1/24",
  "registry-mirrors": ["https://pgz00k39.mirror.aliyuncs.com"]
}
[root@db01 ~]# systemctl restart docker

```

![image-20211117200408009](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211117200410841-1377130206.png)

##### host模式

跟主机共用所有网卡，通过namespace做到资源隔离

```bash
docker run --network=host

[root@db01 ~]# docker run -it --network host -d busybox /bin/sh
[root@db01 ~]# docker exec -it 9ea2e1b2d244 /bin/sh
/ # ifconfig
通过namespace隔离，和宿主机共用一块网卡
```

![image-20211117200455319](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211117200457852-1880883864.png)

#####**容器模式：Container** 

Container：与另一个运行中的容器共享Network Namespace，--net=container:containerID（K8S）

![image-20211117200529723](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211117200531852-981944764.png)

```bash
docker run --net=container:containerID

[root@db01 ~]# docker run -it -d centos:7 /bin/bash
[root@db01 ~]# docker exec -it a68ac3a931 /bin/bash
[root@a68ac3a931b4 /]# curl 127.0.0.1
curl: (7) Failed connect to 127.0.0.1:80; Connection refused
[root@db01 ~]# docker run -it --net=container:a68ac3a931b4 -d nginx
[root@db01 ~]# docker exec -it a68ac3a931 /bin/bash
[root@a68ac3a931b4 /]# curl 127.0.0.1
<!DOCTYPE html>
<html>
    <head>
        <title>Welcome to nginx!</title>
    <style>
        html { color-scheme: light dark; }
        body { width: 35em; margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif; }
    </style>
    </head>
    <body>
        <h1>Welcome to nginx!</h1>
        <p>If you see this page, the nginx web server is successfully installed and
            working. Further configuration is required.</p>
        <p>For online documentation and support please refer to
            <a href="http://nginx.org/">nginx.org</a>.<br/>
            Commercial support is available at
            <a href="http://nginx.com/">nginx.com</a>.</p>
        <p><em>Thank you for using nginx.</em></p>
    </body>
</html>

```

#####无网络模式：none

![image-20211117200624729](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211117200626861-257042808.png)

```bash
docker run --net=none
[root@db01 ~]# docker exec -it b39e0789 /bin/sh
/ # ifconfig
lo Link encap:Local Loopback
inet addr:127.0.0.1 Mask:255.0.0.0
UP LOOPBACK RUNNING MTU:65536 Metric:1
RX packets:0 errors:0 dropped:0 overruns:0 frame:0
TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
collisions:0 txqueuelen:1000
RX bytes:0 (0.0 B) TX bytes:0 (0.0 B)
```

##### 自定义网络模式

```bash
## 创建自定义网络
docker network create -d <mode> --subnet <CIDR> --gateway <网关> <自定义网路名称>
[root@db01 ~]# docker network create -d bridge --subnet 172.16.2.0/24 --gateway
172.16.2.1 my_network
## 查看网络
[root@db01 ~]# docker network ls
## 使用自定义网络
[root@db01 ~]# docker run -it --network my_network -d busybox /bin/sh
## 删除自定义网络
[root@db01 ~]# docker network rm 网络ID 或者 网络名称
```

![image-20211117200723585](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211117200726478-984534406.png)

