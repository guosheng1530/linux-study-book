# ELKstack入门

## 什么是ELKstack

ELK由三个组件组成：elasticsearch（es）、logstash、kibana

ELKstack包含ELK所有组件，filebeat

**ELK优点：**

- 处理方式灵活
- 配置简单，全部使用Json接口
- 检索性能高效
- 集群扩展灵活
- 前端操作绚丽

## 部署elasticsearch

### 环境准备

| 主机  | IP        | 角色        |
| ----- | --------- | ----------- |
| elk01 | 10.0.0.81 | 172.16.1.81 |
| elk02 | 10.0.0.82 | 172.16.1.82 |

### 部署步骤

```bash
#关闭防火墙
#关闭selinux
#时间同步

-------------------------------------------------------------------安装jdk ----------------------------------------------------------
# 1.下载安装jdk
                 jdk-8u181-linux-x64.tar.gz
[root@elk01 ~]# tar xf jdk-8u181-linux-x64.tar.gz

## 2.将jdk移动到/usr/local下
[root@elk01 ~]# mv jdk1.8.0_181 /usr/local/

## 3.做软连接
[root@elk01 ~]# ln -s /usr/local/jdk1.8.0_181 /usr/local/jdk1.8

## 4.配置java环境变量
[root@elk01 ~]# vim /etc/profile.d/jdk.sh
export JAVA_HOME=/usr/local/jdk1.8
export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$PATH:$JAVA_HOME/bin

## 5.加载环境变量
[root@elk01 ~]# source /etc/profile

## 6.检查版本
[root@elk01 ~]# java -version
java version "1.8.0_181"
Java(TM) SE Runtime Environment (build 1.8.0_181-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.181-b13, mixed mode)

-------------------------------------------------------------安装elasticsearch ----------------------------------------------------------
#下载rpm包
wget https://mirrors.aliyun.com/elasticstack/yum/elastic-5.x/5.3.0/filebeat-5.3.0-x86_64.rpm
wget https://mirrors.aliyun.com/elasticstack/yum/elastic-5.x/5.3.0/elasticsearch-5.3.0.rpm
wget https://mirrors.aliyun.com/elasticstack/yum/elastic-5.x/5.3.0/kibana-5.3.0-x86_64.rpm
wget https://mirrors.aliyun.com/elasticstack/yum/elastic-5.x/5.3.0/logstash-5.3.0.rpm

# 1.安装elasticsearch
[root@elk01 ~]# yum localinstall -y elasticsearch-5.3.0.rpm

# 2.修改配置文件
[root@elk01 ~]# vim /etc/elasticsearch/elasticsearch.yml
cluster.name: elkstack
node.name: es01
path.data: /data/es/data
path.logs: /data/es/logs
bootstrap.memory_lock: true
network.host: 0.0.0.0
http.port: 9200
discovery.zen.ping.unicast.hosts: ["172.16.1.81", "172.16.1.82"]
http.cors.enabled: true            #允许跨域
http.cors.allow-origin: "*"        ## 允许任意源下的客户端的ajax都可以访问当前服务端信息: * 表示任意源

# 3.创建数据目录和日志目录
[root@elk01 ~]# mkdir -p /data/es/{data,logs}

# 4.授权
[root@elk01 ~]# chown -R elasticsearch.elasticsearch /data

# 5.CentOS7修改启动脚本
[root@elk01 ~]# vim /usr/lib/systemd/system/elasticsearch.service
LimitMEMLOCK=infinity

# 6.重新加载启动脚本
[root@elk01 ~]# systemctl daemon-reload

# 7.优化文件描述符
[root@elk01 ~]# vim /etc/security/limits.conf     #末尾添加
* soft memlock unlimited
* hard memlock unlimited
* soft nofile 131072
* hard nofile 131072

[root@elk01 ~]# vim /etc/security/20-nproc.conf
*          soft    nproc     4096                 #最小值2048，以文件最大值为准
root       soft    nproc     unlimited

# 8.修改JVM
[root@elk01 ~]# vim /etc/elasticsearch/jvm.options
-Xms512m
-Xmx512m

# 9.做jdk软连接，
[root@elk01 ~]# ln -s /usr/local/jdk1.8.0_181/bin/* /usr/local/bin/

# 10.启动es
[root@elk01 ~]# systemctl start elasticsearch.service
[root@elk01 ~]# systemctl enable elasticsearch.service

# 11.检查端口
[root@elk01 ~]# netstat -lntup|grep java
tcp6       0      0 :::9200                 :::*                    LISTEN      18102/java          
tcp6       0      0 :::9300                 :::*                    LISTEN      18102/java 

#查看web页面
http://10.0.0.81:9200/


#查询命令
{
 "hostname": "db01",
 "ip": "172.16.1.81"

}
```

![image-20211102185754566](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211102185756734-2130349008.png)

![image-20211101170726705](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211102185650831-968681033.png)

### 安装第三方插件

```bash
# 1.安装git命令
[root@elk01 ~]# yum install -y git

# 2.下载head插件
[root@elk01 ~]# git clone git://github.com/mobz/elasticsearch-head.git

# 3.下载nodejs
[root@elk01 ~]# wget https://nodejs.org/dist/v16.13.0/node-v16.13.0-linux-x64.tar.xz

# 4.解压nodejs
[root@elk01 ~]# tar xf node-v16.13.0-linux-x64.tar.xz -C /app

# 5.做软连接
[root@elk01 ~]# ln -s /app/node-v16.13.0-linux-x64 /app/node


[root@elk01 ~]# ln -s /app/node-v16.13.0 /app/node-16

# 6.添加环境变量
[root@elk01 ~]# vim /etc/profile.d/node.sh
export PATH="/app/node/bin:$PATH"

# 7.重新加载环境变量
[root@elk01 ~]# source /etc/profile

# 8.查看版本
[root@elk01 ~]# npm --version
8.1.0

# 9.进入head插件目录
[root@elk01 ~]# cd elasticsearch-head/

# 10.安装换源命令
[root@elk01 elasticsearch-head]# npm install -g nrm
[root@elk01 elasticsearch-head]# nrm ls
[root@elk01 elasticsearch-head]# nrm use taobao

# 11.安装grunt插件
[root@elk01 elasticsearch-head]# npm install grunt -save

# 12.启动head插件
[root@elk01 elasticsearch-head]# npm run start &
[root@elk01 elasticsearch-head]# netstat -lntup|grep 9*00
tcp        0      0 0.0.0.0:9100            0.0.0.0:*               LISTEN      18828/grunt         
tcp6       0      0 :::9200                 :::*                    LISTEN      18370/java          
tcp6       0      0 :::9300                 :::*                    LISTEN      18370/java 

# 13.查看web页面
http://10.0.0.81:9100
```

![image-20211101180937460](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211101180941930-802158798.png)

![image-20211101181436616](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211101181439491-1025884717.png)

![image-20211101181507500](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211101181509474-1747584667.png)

