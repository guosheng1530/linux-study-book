# docker容器化代码上线

![image-20211121205601146](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211121205603973-598530175.png)

![image-20211121205617969](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211121205620451-1910136250.png)

![image-20211123195025370](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211123195028287-802771393.png)

## 部署代码

###容器化代码上线---gitlab

```bash
## 环境
db01 10.0.0.51 6G-8G docker(gitlab) docker(jenkins) docker
db02 10.0.0.52 1G docker harbor
db03 10.0.0.53 1G docker docker(web01) docker(web02)

##准备
#安装docker
1.下载官方镜像

2.更改清华源
3.添加加速配置 
4.安装docker-ce
5.安装docker-compose
6.修改文件描述符
------------------------------------------
vim /etc/security/limits.conf
#添加如下内容:
* soft nofile 65536
* hard nofile 131072
* soft nproc 4096
* hard nproc 4096
-----------------------------------------
vim /etc/security/limits.d/XX-nproc.conf
#修改为
* soft nproc 4096
-----------------------------------------
v/etc/sysctl.conf 
#添加下面配置：
vm.max_map_count=655360
######################################## 以上db01 db02 db03均要部署 ###############################################
7.db02安装harbor
-------------------------------------------------------------------------------------------------------------------
## Gitlab 手动
# 1.创建gitlab的配置文件，日志文件，数据文件目录
[root@db01 ~]# mkdir /data/gitlab/{config,logs,data} -p
# 2.
[root@db01 ~]# docker run --detach \
--hostname 10.0.0.51 \
--publish 443:443 --publish 80:80 --publish 2222:22 \
--name gitlab \
--restart always \
--volume /data/gitlab/config:/etc/gitlab \
--volume /data/gitlab/logs:/var/log/gitlab \
--volume /data/gitlab/data:/var/opt/gitlab \
gitlab/gitlab-ce:latest

## gitlab初始密码
[root@db01 ~]# docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
Password: dYLzQL29MU1dLQmQJBmfef9JAGhuuAQ5q2sTxQ+jQiM=

## gitlab compose 自动化
[root@db01 ~]# mkdir -p /data/gitlab/{config,logs,data}
[root@db01 ~]#  vim docker-compose-gitlab.yml
version: '3'
services:
  web:
    image: 'gitlab/gitlab-ce:latest'
    restart: always
    hostname: '10.0.0.51'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://10.0.0.51:80'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
        alertmanager['enable'] = false
        grafana['enable'] = false
        prometheus['enable'] = false
        node_exporter['enable'] = false
        redis_exporter['enable'] = false
        postgres_exporter['enable'] = false
        gitlab_exporter['enable'] = false
        pgbouncer_exporter['enable'] = false
    ports:
      - '80:80'
      - '2222:22'
      - '443:443'
    volumes:
      - '/data/gitlab/config:/etc/gitlab'
      - '/data/gitlab/logs:/var/log/gitlab'
      - '/data/gitlab/data:/var/opt/gitlab'  
查看容器内的服务进程  
root@10:/# gitlab-ctl status  
##官方文档： 
https://docs.gitlab.com/ee/install/docker.html
```

![image-20211122184007903](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122184010526-1316982370.png)

创建一个新的项目：

![image-20211122184116065](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122184118203-351572926.png)

![image-20211122184247639](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122184249732-1230325747.png)

添加SSH公钥：

![image-20211122185519750](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122185522207-177333099.png)

```bash
#生成公钥
[root@db01 ~]# ssh-keygen  连续按回车键
[root@db01 ~]# cat ~/.ssh/id_rsa.pub 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCkEmiZD87mPTjqlTDfZ5xe2MK8zeykfWMB2C5XZ+fViES2YmpI+bJAx9da5FrL5WBj05wQz5OGHoY4GXhy+paMU6x9tknkRmApJZsmndZirfv+ysvsi7nkhSaJPo+GwUvK4uhChlIt/wYiwYayKu4R0zF9MyU2Y9jU5NKLTivU1b/hP6i9+3AERrmsVtAI/GDjumpajALbv84J2Wloq906+o1pvAFBW8BwdZs08t0ToRerlN3U66qikgVMcFGAG4NAVhBVX9FUTuOrzg03bpbldGaTM6qR8El+vJAA+VeUh6295yJl+9FvSI9ouPMyZmJ/qK9i7RozSItOhIm3fXkD root@db01
```

![image-20211122185720397](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122185722582-1401925314.png)

```bash
安装Git
yum install -y git

拉取代码
[root@db01 ~]# git clone git@10.0.0.51:root/gitlab-docker.git
```

![image-20211122190357063](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122190359356-1723171.png)

此时会发现，已经做了ssh连接了还是要输入密码，并且正确密码输入后还是无法拉取。

解决方法：

一，在克隆地址前添加ssh

```bash
[root@db01 ~]# git clone ssh://git@10.0.0.51:2222/root/gitlab-docker.git
```

![image-20211122192417780](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122192419928-1962326364.png)

二，修改配置，使克隆地址为ssh连接态

```bash
1.进入容器
docker exec -it 容器名/commit号 /bin/bash
2.修改配置文件
root@10:/# vi /etc/gitlab/gitlab.rb
# external_url 'GENERATED_EXTERNAL_URL'  ==> external_url 'http://10.0.0.51'
# gitlab_rails['gitlab_shell_ssh_port'] = 22  ==> gitlab_rails['gitlab_shell_ssh_port'] = 2222

#重新初始化
root@10:/# gitlab-ctl reconfigure

[root@db01 ~]# ssh://git@10.0.0.51:2222/root/gitlab-docker.git
```

![image-20211122194417161](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122194419479-732149644.png)

忘记gitlab登录密码

```bash
root@gitlab:/# gitlab-rails console
irb(main):001:0> user = User.where(id: 1).first
irb(main):002:0> user.password = '这里要输入8位密码'
irb(main):003:0> user.save!
irb(main):004:0> exit
```

![image-20211122201645372](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122201647833-1927312224.png)

### 容器化代码上线---jenkins

```bash
## Jenkins
# 1.创建Jenkins数据目录
# 2.如果不是使用root用户启动Jenkins,则需要创建一个uid为1000的用户
# 3.如果不使用root用户
## 无法使用root用户的秘钥对免密连接
## 访问不了 .docker 目录，无法保持Jenkins登录harbor状态
## 无法将代码，放入其它目录（传统方式会遇到）

[root@db01 ~]# mkdir /data/jenkins/data -p
[root@db01 ~]# groupadd jenkins -g 1000
[root@db01 ~]# useradd jenkins -u 1000 -g 1000 -s /sbin/nologin -M
[root@db01 ~]# chown -R jenkins.jenkins /data/jenkins/   (也可以不用授权)

#手动
docker run \
--name myjenkins \
--privileged=true \
--user=root\
-p 8080:8080 -p 50000:50000 \
-v /data/jenkins/data:/var/jenkins_home \
-v /root/.ssh:/root/.ssh \
-d jenkins/jenkins

#自动
[root@db01 ~]# vim gitlab-jenkins-compose.yml
version: '3'
services:
  gitlab:
    image: 'gitlab/gitlab-ce:latest'
    restart: always
    hostname: '10.0.0.53'
    container_name: gitlab
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://10.0.0.53:80'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
        alertmanager['enable'] = false
        grafana['enable'] = false
        prometheus['enable'] = false
        node_exporter['enable'] = false
        redis_exporter['enable'] = false
        postgres_exporter['enable'] = false
        gitlab_exporter['enable'] = false
        pgbouncer_exporter['enable'] = false
    ports:
      - '80:80'
      - '2222:22'
    volumes:
      - '/data/gitlab/config:/etc/gitlab'
      - '/data/gitlab/logs:/var/log/gitlab'
      - '/data/gitlab/data:/var/opt/gitlab'
  jenkins:
    image: 'jenkins/jenkins'
    restart: always
    container_name: jenkins
    privileged: true                #以特权模式启动jenkins，后期插件才可以更新在 Docker 中运行 Docker 目前需要特权访问才能正常运行。较新的 Linux 内核版本可能会放宽此要求。
    user: root
    ports:
      - '8080:8080'
      - '50000:50000'
    volumes:
      - /data/jenkins/data:/var/jenkins_home
      - /root/.ssh:/root/.ssh
      - /var/run/docker.sock:/var/run/docker.sock         #连接docker服务端
      - /bin/docker:/bin/docker                           #使容器内可使用docker
      - /etc/docker/daemon.json:/etc/docker/daemon.json   #docker
      - /root/.docker:/root/.docker                       #保持harbor登录

#修改配置连接harbor
vim /etc/docker/daemon.json
{
  "registry-mirrors": ["https://pgz00k39.mirror.aliyuncs.com"],
  "insecure-registries": ["http://10.0.0.52"]
}



保存密码：
#jenkins:
docker exec -it jenkins /bin/bash
cat /var/jenkins_home/secrets/initialAdminPassword
密码:4069eeb3d3444b9fb8ba44cda37b54f8
更改为：123


#gitlab：
已经更改为：123456789
只要映射目录没有删除或者更改，密码不变
```

#### 汉化jenkins

```bash
tar xf jenkins_plugins.tar.gz -C /data/jenkins/data/plugins/  #解压后为plugins文件夹，需要移除
mv/data/jenkins/data/plugins/plugins /data/jenkins/data/plugins/
docker restart jenkins

```

![image-20211122214708943](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122214711380-1321961181.png)

添加秘钥：

```bash
cat ~/.ssh/id_rsa
```

![image-20211122215051528](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122215053442-428152505.png)

![image-20211122215114045](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122215115670-1120261478.png)

![image-20211122222847636](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122222850214-920404912.png)

### 容器化代码上线---harbor

```bash
## harbor 配置
vim /etc/docker/daemon.json
{
  "registry-mirrors": ["https://pgz00k39.mirror.aliyuncs.com"],
  "insecure-registries": ["http://10.0.0.52"]
}
systemctl restart docker


## Dockerfile
[root@db01 ~]#  vim Dockerfile
FROM nginx:latest
COPY docker /usr/share/nginx/html

[root@db01 ~]# docker build -t 10.0.0.52/docker-harbor/we01:v1 .

```







```bash
#拉取nginx镜像
[root@db01 ~]# docker pull nginx
[root@db01 ~]# docker build -t 10.0.0.52/jenkins/web:v1 .
[root@db01 ~]# docker push 10.0.0.52/jenkins/web:v1
echo '编写dockerfile中...'
cat > /var/jenkins_home/workspace/Dockerfile <<EOF
FROM nginx:latest
COPY $JOB_NAME /usr/share/nginx/html
EOF
echo '构建docker镜像...'
cd /var/jenkins_home/workspace/ && \
docker build -t 10.0.0.52/jenkins/web:$GIT_COMMIT .
echo '镜像推送到harbor...'
docker push 10.0.0.52/jenkins/web:$GIT_COMMIT
echo '部署代码...'
container_count=`ssh root@172.16.1.53 "docker ps -a|grep 'web'|wc -l"`
if [ $container_count -ne 0 ];then
ssh root@172.16.1.53 "docker stop web;docker rm web"
fi
ssh root@172.16.1.53 "docker run -it --name web -p 80:80 -d
10.0.0.52/jenkins/web:$GIT_COMMIT"

```



















![image-20211122105305395](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211122105309211-263136251.png)

gitlab初始密码：

```bash
docker exec -it 容器名 grep 'Password:' /etc/gitlab/inittial_root_password

docker exec -it root_web_1 grep 'Password:' /etc/gitlab/inittial_root_password

#docker ps 查看容器名


##忘记root密码
1.进入容器
```



```bash
## Jenkins
docker run --name myjenkins -p 8080:8080 -p 50000:50000 -v `pwd`/data:/var/jenkins_home jenkins
## 自定义私有网络
docker network create
```

