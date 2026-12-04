# Docker私有仓库harbor

## Harbor私有仓库介绍

Harbor 是为企业用户设计的容器镜像仓库开源项目，包括了权限管理(RBAC)、LDAP、审计、安全漏洞扫描、镜像验 真、管理界面、自我注册、HA 等企业必需的功能，同时针对中国用户的特点，设计镜像复制和中文支持等功能。 

官网：[TP](https://goharbor.io/)

## Harbor部署

```bash
# 1.安装依赖docker-compose
[root@db01 ~]# yum install -y docker-compose
# 2.检查是否安装成功
[root@db01 ~]# docker-compose version
docker-compose version 1.18.0, build 8dd22a9
docker-py version: 2.6.1
CPython version: 3.6.8
OpenSSL version: OpenSSL 1.0.2k-fips 26 Jan 2017
# 3.下载harbor安装包
wget https://github.com/goharbor/harbor/releases/download/v2.3.4/harbor-offlineinstaller-v2.3.4.tgz
# 4.解压
[root@db01 ~]# tar xf harbor-offline-installer-v1.9.0-rc1.tgz
# 5.修改配置文件
[root@db01 harbor]# vim /root/harbor/harbor.yml
hostname: 10.0.0.51
harbor_admin_password: 123
# 6.安装harbor
[root@db01 ~]# cd /root/harbor
[root@db01 harbor]# ./install.sh
```

![image-20211118184037435](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118184040465-659750049.png)

###报错：空间不足

![image-20211118184151593](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118184154038-1255577019.png)

端口被占用

![image-20211118213034807](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118213037373-1067168520.png)

浏览器访问：：http://10.0.0.51/

![image-20211118184350182](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118184352336-1950442754.png)

#### 报错思路

1.查看日志2.curl 相关网站页面看是否可以获取网站信息

3.防火墙

4.selinux

5.端口/IP转发

```bash
#临时生效
echo 1 >/proc/sys/net/ipv4/ip_forward
#永久生效
vim /etc/sysctl.conf
# 找到下面的值并将0改成1
net.ipv4.ip_forward = 1
# sysctl –p（使之立即生效）
```

## Harbor使用

```bash
# harbor的启停
[root@db01 harbor]# docker-compose stop
[root@db01 harbor]# docker-compose start
[root@db01 harbor]# docker-compose restart

# 上传镜像到harbor
需要修改镜像名称
命名规则：
harbor地址/项目名称/镜像名称:标签
10.0.0.51/suibian/centos7:7

# docker修改镜像名称
[root@db01 harbor]# docker tag centos:7 centos7:v1
[root@db01 harbor]# docker tag centos:7 10.0.0.51/guanwang/centos7:v2

# 修改docker配置文件
{
  "bip": "192.168.200.1/24",
  "registry-mirrors": ["https://pgz00k39.mirror.aliyuncs.com"],
  "insecure-registries": ["http://10.0.0.51"]    #添加
}

[root@db01 harbor]# systemctl restart docker

# 登录harbor
[root@db01 harbor]# docker login 10.0.0.51
Username: admin
Password: 123
WARNING! Your password will be stored unencrypted in /root/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
Login Succeeded

# 推送镜像，推送之前先建一个项目：guanwang
[root@db01 harbor]# docker push harbor地址/项目名/镜像名:
[root@db01 harbor]# docker push 10.0.0.51/guanwang/centos7:v2


[root@db01 harbor]# grep -Er '10.0.0.51' ./*
当要求所有人都可以拉取harbor项目时需要修改2处http：//10.0.0.51 IP
```

![image-20211118185324654](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118185328338-2018448824.png)

![image-20211118185343064](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118185345365-1594590051.png)

## Harbor拉镜像

```bash
# 1.修改配置文件
[root@db02 ~]# vim /etc/docker/daemon.json
{
  "registry-mirrors": ["https://pgz00k39.mirror.aliyuncs.com"],
  "insecure-registries": ["http://10.0.0.51"]
}

# 2.重启docker
[root@db02 ~]# systemctl restart docker

# 3.认证
[root@db02 ~]# docker login 10.0.0.51
Username: admin
Password: 123
WARNING! Your password will be stored unencrypted in /root/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
Login Succeeded

# 4.拉取镜像
[root@db02 ~]# docker pull 10.0.0.51/guanwang/centos7:v2
v2: Pulling from guanwang/centos7
Digest: sha256:dead07b4d8ed7e29e98de0f4504d87e8880d4347859d839686a31da35a3b532f
Status: Downloaded newer image for 10.0.0.51/guanwang/centos7:v2
10.0.0.51/guanwang/centos7:v2

```

## 自制镜像推送到Harbor

```bash
# 1.修改MySQL镜像名称
[root@db01 ~]# docker tag mysql:5.7 10.0.0.51/guanwang/mysql57:v1
# 2.推送镜像到 Harbor
[root@db01 ~]# docker push 10.0.0.51/guanwang/mysql57:v1

# 3.编写dockerfile
[root@db01 ~]# vim /root/Dockerfile/Dockerfile
FROM centos:7
ADD php.tgz /opt
RUN rm -fr /etc/yum.repos.d/* \
    && curl -o /etc/yum.repos.d/epel.repo http://mirrors.aliyun.com/repo/epel-7.repo \
    && curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo \
    && sed -i '/mirrors.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo \
    && sed -i '/mirrors.cloud.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo \
    && yum install -y nginx \
    && yum localinstall -y /opt/*.rpm \
    && sed -i 's#user = apache#user = nginx#g' /etc/php-fpm.d/www.conf \
    && sed -i 's#group = apache#group = nginx#g' /etc/php-fpm.d/www.conf \
    && mkdir /code
COPY nginx.conf /etc/nginx/nginx.conf
COPY start.sh /start.sh
ADD latest.tar.gz /code/
RUN chown -R nginx.nginx /code \
    && rm -fr /opt/* \
    && yum clean all
EXPOSE 80
EXPOSE 9000
CMD ["/bin/sh","/start.sh"]

# 4.编写启动脚本
[root@db01 ~]# vim /Dockerfile/start.sh
#!/bin/bash

/usr/sbin/php-fpm --nodaemonize --fpm-config /etc/php-fpm.conf &
nginx -g "daemon off;"

##查看目录文件
[root@db01 ~]# ll /Dockerfile/
-rw-r--r-- 1 root root      856 Nov 19 03:05 Dockerfile
-rw-r--r-- 1 root root 15073609 Jul 21 00:23 latest.tar.gz
-rw-r--r-- 1 root root     1127 Nov 18 19:03 nginx.conf
-rw-r--r-- 1 root root 19674604 Jul 22 16:12 php.tgz
-rw-r--r-- 1 root root      101 Nov 18 19:15 start.sh

# 自动构建镜像
[root@db01 Dockerfile]# docker build -t nginx_php:v1 .
[root@db01 Dockerfile]# docker build -t 10.0.0.51/guanwang/nginx_php:v1 .
## 改名
[root@db01 Dockerfile]# docker tag nginx_php:v1 10.0.0.51/guanwang/nginx_php:v1
[root@db01 Dockerfile]# docker push 10.0.0.51/guanwang/nginx_php:v1

### 部署项目

## 创建MySQL的数据目录
[root@db02 ~]# mkdir /data/mysql/data -p

## 启动MySQL

[root@db02 ~]# docker run \
--name wordpress-mysql57 \
-p 3306:3306 \
-v /data/mysql/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123 \
-e MYSQL_DATABASE=wordpress \
-e MYSQL_USER=wordpress \
-e MYSQL_PASSWORD=wordpress \
-d 10.0.0.51/guanwang/mysql57:v6 \
--character-set-server=utf8 \
--collation-server=utf8_general_ci

[root@db02 ~]# docker run \
--name wordpress-nginx-php \
--link wordpress-mysql57 \
-p 80:80 \
-d 192.168.3.250/guanwang/nginx_php:v6
```

![image-20211118191016372](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118191018211-1716792014.png)

### 作业：

```bash
1.docker容器化zabbix
2.docker容器化gitlab
3.docker容器化Jenkins
4.docker容器化es Kibana
5.自制docker镜像，部署Wecenter
6.将所有镜像推送到harbor


cat /usr/lib/systemd/system/nginx.service
```

```bash
本地主机IP：192.168.3.59



docker run \
--name wordpress-mysql57 \
-p 3306:3306 \
-v /data/mysql/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123 \
-e MYSQL_DATABASE=wordpress \
-e MYSQL_USER=wordpress \
-e MYSQL_PASSWORD=wordpress \
-d 10.0.0.51/wordpress/mysql57:v1 \
--character-set-server=utf8 \
--collation-server=utf8_general_ci

[root@db02 ~]# docker run \
--name wordpress-nginx-php \
--link wordpress-mysql57 \
-p 80:80 \
-d 10.0.0.51/wordpress/nginx_php:v1


docker run \
--name zh-mysql57 \
-p 3306:3306 \
-v /data/mysql/zh:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123 \
-e MYSQL_DATABASE=zh \
-e MYSQL_USER=zh \
-e MYSQL_PASSWORD=zh \
-d 10.0.0.7/wecenter/mysql57:v1 \
--character-set-server=utf8 \
--collation-server=utf8_general_ci

[root@db02 ~]# docker run \
--name zh-nginx-php \
--link zh-mysql57 \
-p 82:80 \
-d 10.0.0.7/wecenter/nginx_php:v1
```



























harbor查看日志：

```bash
docker logs -f 容器名
docker images



docker tag centos:7 10.0.0.51/guanwang/centos7:v1



vim /etc/docker/daemon.json
systemctl restart docker
docker login 10.0.0.51
admin
123
docker push 10.0.0.51/guanwang/centos7:v1


docker pull mysql:5.7
docker tag mysql:5.7 10.0.0.51/guanwang/mysql57
docker push 10.0.0.51/guanwang/mysql57
```

![image-20211118102030181](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118102036083-1423688832.png)

```bash
docker run \
--name wordpress-mysql57 \
-p 3306:3306 \
-v /data/mysql/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123 \
-e MYSQL_DATABASE=wordpress \
-e MYSQL_USER=wordpress \
-e MYSQL_PASSWORD=wordpress \
-d 10.0.0.51/guanwang/mysql57:v1 \
--character-set-server=utf8 \
--collation-server=utf8_general_ci


docker run \
--name wordpress-nginx-php \
--link wordpress-mysql57 \
-p 80:80 \
-d 10.0.0.51/guanwang/nginx_php:v1
```

![image-20211118114119030](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118114121373-151200322.png)

![image-20211118114529977](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211118114531958-158700504.png)

```bash
grep -r '192.168.3.250' 
```

