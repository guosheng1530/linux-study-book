# Docker compose单机编排工具

![image-20211119174015084](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119174018310-1592473041.png)

Compose是用于定义和运行多容器 Docker应用工具 

通过Compose 可以使用YML文件来配置应用程序所需要的所有服务

Docker Compose使用的三步： 

- 1.使用docker file 定义应用程序的环境 
- 2.docker-compose定义构成应用程序的服务 
- 3.启动Compose，就相当于启 动应用

Docker Compose官方版本说明：

```bash
https://docs.docker.com/compose/compose-file/compose-versioning
```

## 部署docker-compose

```bash
## yum安装docker Compose
[root@db02 ~]# yum install -y docker-compose（需要epel源）
## 官方下载方式
[root@db02 ~]# curl -L "https://github.com/docker/compose/releases/download/1.29.2/dockercompose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
#给执行权限
[root@db02 ~]# chmod +x /usr/local/bin/docker-compose-Linux-x86_64
[root@db02 ~]# mv /usr/local/bin/docker-compose-Linux-x86_64 /usr/local/bin/docker-compose
## 查看版本
[root@db02 ~]# docker-compose version
docker-compose version 1.29.2, build 5becea4c
docker-py version: 5.0.0
CPython version: 3.7.10
OpenSSL version: OpenSSL 1.1.0l  10 Sep 2019

#指定启动脚本
docker-compose up -f 
```

![image-20211119101410841](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119101414011-1453019752.png)

语法错误

docker-compose常用命令

```bash
## 第一次启动
docker-compose up
## 放后台启动
docker-compose up -d
## 指定文件启动
docker-compose -f 文件名.yml up -d
## 查看进程
docker-compose ps
## 查看日志
docker-compose logs
## 查看单个服务日志
docker-compose logs container_name
## 开启/停止
docker-compose start/stop
## 启动/停止单个服务
docker-compose start/stop container_name
## 重启单个服务
docker-compose restart container_name
```

## Docker-compose语法

### 手动启动zabbix

```bash
# 1.启动MySQL
[root@db02 ~]# mkdir -p /data/mysql/data

docker run \
--name mysql57 \
-p 3306:3306 \
-v /data/mysql/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123 \
-e MYSQL_DATABASE=zabbix \
-e MYSQL_USER=zabbix \
-e MYSQL_PASSWORD=zabbix \
-d mysql:5.7 \
--character-set-server=utf8 \
--collation-server=utf8_bin

docker run \
--name zabbix-server \
-p 10051:10051 \
--link mysql57 \
-e DB_SERVER_HOST="mysql57" \
-e MYSQL_USER="zabbix" \
-e MYSQL_PASSWORD="zabbix" \
-d zabbix/zabbix-server-mysql

docker run \
--name zabbix-web \
--link zabbix-server \
--link mysql57 \
-p 80:8080 \
-e DB_SERVER_HOST="mysql57" \
-e MYSQL_USER="zabbix" \
-e MYSQL_PASSWORD="zabbix" \
-e ZBX_SERVER_HOST="zabbix-server" \
-e PHP_TZ="Asia/Shanghai" \
-d zabbix/zabbix-web-nginx-mysql
```

### YAML语法

```bash
version: '版本号'
services:
  服务名称1:
  image: 容器镜像
  container_name: 容器名称
  environment:
    - 环境变量1=值1
    - 环境变量2=值2
  volumes:
    - 宿主机数据目录:容器内数据目录
  ports:
    - 宿主机端口:容器内映射端口
  networks:
    - 自定义网络名称
  links:
    - namenode
  command:
    - 数据库使用字符集变量时可以用
  restart: always

  服务名称2:
  image: 容器镜像
  container_name: 容器名称
  environment:
    - 环境变量1=值1
    - 环境变量2=值2
  user: 宿主机用户:容器用户
  volumes:
    - 宿主机数据目录:容器内数据目录
  ports:
    - 宿主机端口:容器内映射端口
  networks:
    - 自定义网络名称
  links:
    - namenode
  depends_on:
    - 依赖服务
  restart: always

networks:
  default:
  externnal: true
  name: 自定义网络名称
```

### docker compose布置zabbix

```bash
[root@db02 zabbix-server]# chown -R mysql.mysql /data/mysql/data
[root@db02 zabbix-server]# cat docker-compose.yml
version: '3'
services:
  mysql5.7:
    image: 'mysql:5.7'
    container_name: mysql5.7
    environment:
      - MYSQL_ROOT_PASSWORD=123
      - MYSQL_DATABASE=zabbix
      - MYSQL_USER=zabbix
      - MYSQL_PASSWORD=zabbix
    volumes:
      - /data/mysql/data:/var/lib/mysql
    user: 1000:999
    ports:
      - 3306:3306
    command:
      --character-set-server=utf8
      --collation-server=utf8_bin
    restart: always
  zabbix-server:
    image: zabbix/zabbix-server-mysql
    container_name: zabbix-server
    environment:
      - DB_SERVER_HOST=mysql5.7
      - MYSQL_USER=zabbix
      - MYSQL_PASSWORD=zabbix
    ports:
      - 10051:10051
    links:
      - mysql5.7
    depends_on:
      - mysql5.7
    restart: always
  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql
    container_name: zabbix-web
    environment:
      - DB_SERVER_HOST=mysql5.7
      - MYSQL_USER=zabbix
      - MYSQL_PASSWORD=zabbix
      - ZBX_SERVER_HOST=zabbix-server
      - PHP_TZ=Asia/Shanghai
    ports:
      - 80:8080
    links:
      - mysql5.7
      - zabbix-server
    depends_on:
      - mysql5.7
      - zabbix-server
    restart: always
  
  # docker-compose -f docker-compose.yml up -d 放后台运行
```

报错：

![image-20211119182613743](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119182615868-1877546383.png)

脚本已运行，但是服务没起来，zabbix无法访问

![image-20211119183623278](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119183625693-203640815.png)

![image-20211119183700119](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119183702020-1525403109.png)

docker inspect 容器名    #获取容器的元数据

![image-20211119211726185](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119211728863-137716658.png)

```bash
telnet 127.0.0.1 90
curl 127.0.0.1:90
在通讯正常情况下，web页面不显示，需要添加IP转发
```

### 官方MySQL compose

```bash
[root@db02 ~]# cat mysql-compose.yml
version: '3.1'
services:
  db:
    image: mysql
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: 123
    
  adminer:
    image: adminer
    restart: always
    links:
      - db
    ports:
      - 8080:8080
   
[root@db02 ~]# docker-compose -f mysql-compose.yml up
```

![image-20211119181746502](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119181748829-1072146141.png)

![image-20211119181807237](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119181809428-1363877730.png)

###官网es compose

```bash
[root@db02 ~]# cat es-compose.yml up
version: '2.2'
services:
  es01:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.5.2
    container_name: es01
    environment:
      - node.name=es01
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es02,es03
      - cluster.initial_master_nodes=es01,es02,es03
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - data01:/usr/share/elasticsearch/data
    ports:
      - 9200:9200
    networks:
      - elastic
  es02:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.5.2
    container_name: es02
    environment:
      - node.name=es02
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es01,es03
      - cluster.initial_master_nodes=es01,es02,es03
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - data02:/usr/share/elasticsearch/data
     ports:
      - 5601:5601
    networks:
      - elastic
  es03:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.5.2
    container_name: es03
    environment:
      - node.name=es03
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es01,es02
      - cluster.initial_master_nodes=es01,es02,es03
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - data03:/usr/share/elasticsearch/data
    networks:
      - elastic
  kibana:
    image: docker.elastic.co/kibana/kibana:7.5.2
    depends_on:
      - es01
      - es02
      - es03
    environment:
      SERVER_NAME: kibana.qy.com
      ELASTICSEARCH_HOSTS: '["http://es01:9200","http://es02:9200","http://es03:9200"]'
    networks:
      - elastic
volumes:
  data01:
    driver: local
  data02:	
    driver: local
  data03:
    driver: local

networks:
  elastic:
    driver: bridge

[root@db02 ~]# docker-compose -f es-compose.yml up
    
 docker load < kibana.tgz
 
 
version: '2.2'
services:
  es01:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.5.2
    container_name: es01
    environment:
      - node.name=es01
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es02
      - cluster.initial_master_nodes=es01,es02
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - data01:/usr/share/elasticsearch/data
    ports:
      - 9200:9200
    networks:
      - elastic
  es02:
    image:  .elastic.co/elasticsearch/elasticsearch:7.5.2
    container_name: es02
    environment:
      - node.name=es02
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es01
      - cluster.initial_master_nodes=es01,es02
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - data02:/usr/share/elasticsearch/data
    networks:
      - elastic
  kibana:
    image: docker.elastic.co/kibana/kibana:7.5.2
    container_name: kibana
    ports:
      - 5601:5601
    networks:
      - elastic
    depends_on:
      - es01
      - es02	
    environment:
      SERVER_NAME: kibana.drz.com
      ELASTICSEARCH_HOSTS: ["http://es01:9200"]
volumes:
  data01:
    driver: local
  data02:
    driver: local
networks:
  elastic:
    driver: bridge

```

浏览器访问：http://10.0.0.52:9200/

![image-20211121190250943](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211121190340993-2014269335.png)

浏览器访问：http://10.0.0.52:5601/

![image-20211121190307680](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211121190308141-669324367.png)

##### es 启动报错备注：

错误摘要：

```bash
ERROR: bootstrap checks failed
max file descriptors [10240] for elasticsearch process likely too low, increase to at least [65536]
max number of threads [1024] for user [elsearch] likely too low, increase to at least [2048]
max virtual memory areas vm.max_map_count [65530] likely too low, increase to at least [262144]
```

修改limits.conf

```bash
vim /etc/security/limits.conf
#添加如下内容:
* soft nofile 65536
* hard nofile 131072
* soft nproc 4096
* hard nproc 4096
```

修改 /etc/security/limits.d/ XX-nproc.conf 

```bash
vim /etc/security/limits.d/XX-nproc.conf
#修改为
* soft nproc 4096
```

修改/etc/sysctl.conf 

```bash
v/etc/sysctl.conf 
#添加下面配置：
vm.max_map_count=655360
```

执行命令：

```javascript
sysctl -p
```

## Docker跨主机通讯

![image-20211119214902495](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119214905541-666179525.png)

```bash
#跨主机通讯网路类型：
静态路由
flannel (k8s)
overlay
macvlan
calico
```

###静态路由

![image-20211119215148372](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119215151096-901412551.png)

### flannel

![image-20211119215304944](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119215307374-190293363.png)

![image-20211121190731353](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211121190741590-1372013681.png)

### 部署etcd

```bash
## 1.安装etcd
yum install -y etcd
## 2.修改配置文件
#[Member]
ETCD_DATA_DIR="/var/lib/etcd/default.etcd"
ETCD_LISTEN_CLIENT_URLS="http://10.0.0.51:2379,http://127.0.0.1:2379"
ETCD_NAME="default"
#[Clustering]
ETCD_ADVERTISE_CLIENT_URLS="http://10.0.0.51:2379"
ETCD_INITIAL_CLUSTER_TOKEN="etcd-cluster"
ETCD_INITIAL_CLUSTER_STATE="new"
## 3.启动etcd
[root@db01 ~]# systemctl start etcd
## 4.测试
[root@db01 ~]# etcdctl -C http://10.0.0.51:2379 cluster-health
member 8e9e05c52164694d is healthy: got healthy result from http://10.0.0.51:2379
cluster is healthy
[root@db01 ~]# etcdctl -C http://10.0.0.51:2379 set /testdir/testkey "hello world"
hello world
[root@db01 ~]# etcdctl -C http://10.0.0.51:2379 get /testdir/testkey
hello world
```

### 部署flannel

```bash
## 安装flannel
## 在所有docker容器的宿主机上安装flannel

[root@db01 ~]# yum install -y flannel
[root@db02 ~]# yum install -y flannel
## 修改flannel配置
[root@db02 ~]# vim /etc/sysconfig/flanneld
FLANNEL_ETCD_ENDPOINTS="http://10.0.0.51:2379"
FLANNEL_ETCD_PREFIX="/atomic.io/network"

[root@db01 ~]# vim /etc/sysconfig/flanneld
FLANNEL_ETCD_ENDPOINTS="http://10.0.0.51:2379"
FLANNEL_ETCD_PREFIX="/atomic.io/network"

## 创建etcd配置
etcdctl mk /atomic.io/network/config '{"Network":"172.17.0.0/16"}'
## 启动flannel
[root@db01 ~]# systemctl start flanneld.service
[root@db02 ~]# systemctl start flanneld.service
```

### 关联docker和flannel

```bash
[root@db01 ~]# vim /usr/lib/systemd/system/docker.service
EnviromentFile=/run/flannel/docker
ExecStart=/usr/bin/dockerd -H fd:// $DOCKER_NETWORK_OPTIONS

## 开启forward转发
echo 1 > /proc/sys/net/ipv4/ip_forward  #临时

## iptables开启forward功能
[root@node-1 ~]# iptables -P FORWARD ACCEPT
[root@node-1 ~]# iptables -F
```

### Dcoker跨主机容器通信之overlay

![image-20211119215506714](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211119215508925-82470959.png)

http://www.cnblogs.com/CloudMan6/p/7270551.html

docker03上： consul存储ip地址的分配

```bash
docker run -d -p 8500:8500 -h consul --name consul progrium/consul -server -bootstrap
```

设置容器的主机名

 consul：kv类型的存储数据库（key:value）

```bash
docker01、02上：
vim /etc/docker/daemon.json
{
  "cluster-store": "consul://10.0.0.13:8500",
  "cluster-advertise": "10.0.0.11:2376"
}
vim /usr/lib/systemd/system/docker.service
systemctl daemon-reload
systemctl restart docker
```

2）创建overlay网络 docker network create -d overlay --subnet 172.16.2.0/24 --gateway 172.16.2.254 ol1 3）启动容器测试 :

docker run -it --network ol1 --name oldboy01 busybox /bin/sh 每个容器有两块网卡,eth0实现容器间的通讯,eth1 实现容器访问外网

### Docker跨主机容器之间的通信macvlan

默认一个物理网卡，只有一个物理mac地址，虚拟多个mac地址

```bash
## 创建macvlan网络
docker network create --driver macvlan --subnet 10.0.0.0/24 --gateway 10.0.0.254 -o parent=eth0 macvlan_1

## 设置eth0的网卡为混杂模式
ip link set eth0 promisc on

## 创建使用macvlan网络的容器
docker run -it --network macvlan_1 --ip=10.0.0.200 busybox
```

