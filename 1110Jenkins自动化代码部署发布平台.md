#Jenkins自动化代码部署发布平台--freestyle

## Jenkins简介

Jenkins是一个开源软件项目，是基于Java开发的一种持续集成工具，用于监控持续重复的工作，旨在提供一个开放 易用的软件平台，使软件的持续集成变成可能。

Jenkins非常的灵活，可以配合很多平台工作，所以这也是为什么自动化CI CD会使用Jenkins。只要给Jenkins安装上 对应的插件，那么Jenkins就会变的很强大。

安装插件之前的jenkins：

![image-20211110163354275](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110163356756-1034421677.png)

安装插件后jenkins：

![image-20211110163512050](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110163515013-1035087253.png)



### 部署

部署方式

- rpm包         yum localinstall -y  rpm包
- war包         装好tomcat，直接将war包扔到站点目录下
- jar包           装好jdk，java -jar xxx.jar

```bash
#下载Jenkins安装包
[root@db03 ~]# wget https://mirrors.tuna.tsinghua.edu.cn/jenkins/redhat-stable/jenkins-2.289.1-1.1.noarch.rpm --no-check-certificate
#安装jdk
[root@db03 ~]# yum install -y java-1.8.0-openjdk
#安装Jenkins
[root@db03 ~]# yum localinstall -y jenkins-2.289.1-1.1.noarch.rpm
#启动Jenkins
[root@db03 ~]# systemctl start jenkins
#访问jenkins

本地域名解析：10.0.0.53 jenkins.qy.com

http://jenkins.qy.com:8080
```

### 解锁Jenkins

1.输入密码文件里的加密密码

![image-20211110170914442](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110170917060-1653218377.png)

```bash
[root@db03 ~]# cat /var/lib/jenkins/secrets/initialAdminPassword
256f197b332e4f048a182b765a3ec1db
```

![image-20211110171110575](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110171112883-1783667291.png)

2.选择右上角×号，**一定要跳过插件的安装**

![image-20211110171325242](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110171327520-870992016.png)

3.点击开始使用jenkins

![image-20211110171547214](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110171550017-1606952866.png)

### 修改密码

![image-20211110171838537](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110171840582-783713964.png)

修改密码后，点击保存

![image-20211110171928687](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110171930571-472340645.png)

### Jenkins安装插件

- 1.Jenkins页面直接安装
  - 汉化插件
- 2.各种源，下载插件
- 3.手动解压插件

####Jenkins页面直接安装

仪表盘—>系统管理—>插件管理

![image-20211110172527319](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110172530505-1953547084.png)

![image-20211110172915719](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110172917977-748490665.png)

如果未搜到需要插件，可在其他地方下载该插件后，上传

![image-20211110173043198](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110173057260-1411505674.png)

```bash
#插件安装完成后，重启jenkins，使插件生效
[root@db03 ~]# systemctl restart jenkins
```

#### 使用镜像站安装

```bash
## 清华源
https://mirrors.tuna.tsinghua.edu.cn/jenkins/plugins/localization-zh-cn/latest/

## 下载汉化包
[root@db03 ~]# wget https://mirrors.tuna.tsinghua.edu.cn/jenkins/plugins/localizationzh-cn/latest/localization-zh-cn.hpi --no-check-certificate

## 手动解压
[root@db03 plugins]# unzip localization-zh-cn.jpi -d localization-zh-cn

## 重启服务
[root@db03 ~]# systemctl restart jenkins
## 网页添加
[root@db03 plugins]# tar xf jenkins_plugins.tar.gz
```

## Jenkins freestyle

创建一个自由风格的项目

![image-20211110174043091](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110174045986-20332380.png)

![image-20211110174115757](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110174118530-634008104.png)

![image-20211110174852530](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110174854729-1923768559.png)

![image-20211110174541291](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211110174544386-2006504017.png)

## jenkinsfreestyle集成Git

![image-20211111210805725](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211111210810121-1756016330.png)

![image-20211111214716716](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211111214719564-1298412602.png)

![image-20211111215235368](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211111215237611-343972618.png)

![image-20211111215933084](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211111215935193-1052049796.png)

### 发布代码

#### 环境准备

| 主机名 | IP        | 角色    |
| ------ | --------- | ------- |
| db01   | 10.0.0.51 | web     |
| db02   | 10.0.0.52 | gitlab  |
| db03   | 10.0.0.53 | jenkins |
| db04   | 10.0.0.54 | web     |

#### web服务器先决条件

<font color=yellow>**Jenkins服务器一定要有其它web服务器的免密连接方式，ssh-key**</font>

```bash
#生成密钥
[root@db03 ~]# ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa >/dev/null 2>&1
#派发公钥
[root@db03 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.51
[root@db03 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.52
[root@db03 ~]# ssh-copy-id -i ~/.ssh/id_dsa.pub 172.16.1.54
```

**准备好nginx**

```bash
[root@db04 ~]# vim /etc/nginx/conf.d/guanwang.conf
server {
  listen 80;
  server_name www.drz.com;
  location / {
    root /code/www;
    index index.html;
  }
}
```

### 代码手动上线流程

```bash
# 1.在Jenkins机器上拉gitlab中的代码
[root@db02 jenkins]# git clone git@gitlab.qy.com:root/dev.git
# 2.进入代码存放目录
[root@db02 jenkins]# cd /var/lib/jenkins/workspace/freestyle-git
# 3.压缩代码目录
[root@db02 freestyle-git]# zip -r guanwang_$(date +%F).zip ./*
# 4.将代码发送给web机器的/opt
[root@db02 freestyle-git]# scp guanwang_2021-11-11.zip 172.16.1.51:/opt/
[root@db02 freestyle-git]# scp guanwang_2021-11-11.zip 172.16.1.54:/opt/
# 5.解压代码
[root@db01 opt]# unzip guanwang_2021-11-11.zip -d guanwang_2021-11-11
# 6.删除旧代码的软链接
[root@db01 opt]# rm -f /code/www
# 7.做软链接（方便回滚）
[root@db01 opt]# ln -s /opt/guanwang_2021-11-11 /code/www
```

### 使用Jenkins自动上线

```bash
# 0.一定要修改Jenkins的启动用户为root
[root@db02 workspace]# vim /etc/sysconfig/jenkins
JENKINS_USER="root"
[root@db02 workspace]# systemctl restart jenkins
# 1.在Jenkins机器上创建脚本
[root@db02 ~]# mkdir /var/lib/jenkins/scripts
# 2.修改权限
[root@db02 ~]# chown jenkins.jenkins /var/lib/jenkins/scripts
# 3.编写代码上线脚本
[root@db02 ~]# vim /var/lib/jenkins/scripts/guanwang_deploy.sh

#!/bin/bash
DATE=$(date +%F)
app_package="guanwang_${DATE}.zip"
web_server="172.16.1.51 172.16.1.54"
app_package_dir="/opt"
code_dir="/code/www"

# ------ 获取代码 ------
cd $WORKSPACE &&\
zip -r $app_package ./*

# ----- 发送代码 ------
for ip in $web_server;do
  scp ${WORKSPACE}/${app_package} root@${ip}:${app_package_dir}
  ssh root@${ip} "cd ${app_package_dir};unzip ${app_package} -d ${app_package%%.*}"
  ssh root@${ip} "rm -f ${code_dir}"
  ssh root@${ip} "ln -s ${app_package_dir}/${app_package%%.*} ${code_dir}"
done

# 4.给执行权限
[root@db02 ~]# chmod +x /var/lib/jenkins/scripts/guanwang_deploy.sh
```

1.从git上拉取代码
2.压缩代码目录
3.发送代码到web服务器上
4.解压代码
5.做软连接

![image-20211112195802792](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211112195807602-1252047478.png)

git@gitlab.qy.com:root/dev.git

![image-20211112195853135](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211112195855222-1739468720.png)

sh -x /var/lib/jenkins/scripts/guanwang_deploy.sh

![image-20211112195930226](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211112195932112-1651679921.png)

![image-20211112200115704](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211112200117681-207446374.png)

![image-20211112200153592](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211112200156309-145279003.png)

```bash
# 脚本优化
[root@db02 workspace]# cat /var/lib/jenkins/scripts/guanwang_deploy.sh

#!/bin/bash
DATE=$(date +%F)
app_package="guanwang_${DATE}.zip"
web_server="172.16.1.51 172.16.1.54"
app_package_dir="/opt"
code_dir="/code/www"

# ------ 获取代码 ------
get_code(){
  cd $WORKSPACE &&\
  zip -r $app_package ./*
}

# ----- 发送代码 ------
send_code(){
  for ip in $web_server;do
    scp ${WORKSPACE}/${app_package} root@${ip}:${app_package_dir}
  done
}

# ----- 部署代码 ------
deploy_code(){
  for ip in $web_server;do
    ssh root@${ip} "cd ${app_package_dir};unzip ${app_package} -d ${app_package%%.*}"
    ssh root@${ip} "rm -f ${code_dir}"
    ssh root@${ip} "ln -s ${app_package_dir}/${app_package%%.*} ${code_dir}"
  done
}

main(){
  get_code
  send_code
  deploy_code
}

main
```

#### 参数化构建

![image-20211112200551340](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211112200554973-323174399.png)

![image-20211114174731457](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114174737224-2044509170.png)

![image-20211114174916909](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114174919030-37628604.png)

1.general区域

![image-20211114175129706](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114175131757-544298635.png)

2.码源管理区域

![image-20211114175437125](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114175439300-977171241.png)

3.构建区域

![image-20211114175651062](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114175653207-906009886.png)

![image-20211114175951091](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114175951411-377826168.png)

```bash
sh -x /var/lib/jenkins/scripts/guanwang_deploy.sh
```

#### gitlab webhook（钩子）

```bash
## 全自动，开发提交了代码之后，自动将代码部署到测试环境
#1.Jenkins触发器功能：Jenkins通知地址: http://jenkins.drz.com:8080/project/guanwang-autowebhook
#2.Jenkins获取令牌：Jenkins生成tocken令牌：ff48fea17d7106f006f7412ecaa1f0a5
#3.gitlab开启功能
管理中心-设置-网络设置-外发请求-允许钩子和服务访问本地网络
#4.gitlab配置url地址和令牌
找到对应项目-设置-集成（新版本webhooks）
- 链接：Jenkins通知地址
- 令牌：Jenkins对应令牌
#5.开发上传代码，web检查结
```

jenkins操作：

**在普通项目的基础之上添加了构建触发器区域**

```bash
记录通知地址：URL: http://jenkins.qy.com:8080/project/guanwang-auto-webhook
tocken地址：573374732b5f5dfb7cf9924b8ff3a9ea
```

![image-20211114182234053](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114182237003-1082102600.png)

gitlab操作：

选定一个项目

![image-20211114182423913](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114182426335-861865727.png)

![image-20211114183317512](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114183320378-1097194882.png)

![image-20211114183455793](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114183458044-1149910304.png)

![image-20211114183550436](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114183552691-150528607.png)

![image-20211114183604577](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114183606467-1621360741.png)

jenkins界面：

![image-20211114183923722](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114183926248-342377117.png)

测试：

编辑代码index.html中的“代码迭代过程，曾老师”—>“webhook-钩子”

```bash
git add .
git commit -m "webhooks"
git tag -a "版本1.1.2" -m "webhooks"
git push --all
git push --tags
```

![image-20211114185316807](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114185319056-1006207362.png)

**注意：<font color=yellow>此功能只能在测试环境中使用，不可用于生产环境</font>**

#### jenkins上线报错

1.权限问题

![image-20211111101818275](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211111101820863-2118585251.png)

```bash
/var/lib/jenkins/plugins 不是jenkins权限，无法访问
```

![image-20211111101919615](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211111101921575-853363392.png)

2.添加git仓库url报错

![image-20211114202236886](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114202237417-496511931.png)

```bash
# 1.Jenkins无法拉取gitlab中的代码
gitlab 上没有添加Jenkins的公钥
# 2.jenkins机器上要有gitlab的域名解析
[root@db02 ~]# vim /etc/hosts
10.0.0.53 gitlab.drz.com
```

![image-20211114202412766](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114202415637-1833477199.png)

![image-20211114202609871](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114202612512-1891368725.png)

![image-20211114202627896](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114202630197-376094498.png)

3.命令操作

![image-20211114202707250](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114202709658-1406803657.png)

```bash
在Jenkins机器上安装git命令
```

### 使用gitlab commit号部署代码

jenkins机器上的工程操作与自动化上线一致，只是执行了不同的脚本命令

```bash
[root@db02 ~]# cat /var/lib/jenkins/scripts/guanwang_prod_deploy.sh

#!/bin/bash
#--------编辑变量---------
DATE=$(date +%F)
app_package="guanwang_${DATE}_${GIT_COMMIT}.zip"
web_server="172.16.1.51 172.16.1.54"
app_package_dir="/opt"
code_dir="/code/www"
# ------ 获取代码的函数 ------
get_code(){
  cd $WORKSPACE &&\
  zip -r $app_package ./*
}
# ----- 发送代码的函数 ------
send_code(){
  for ip in $web_server;do
    scp ${WORKSPACE}/${app_package} root@${ip}:${app_package_dir}
  done
}
# ----- 部署代码的函数------
deploy_code(){
  for ip in $web_server;do
    ssh root@${ip} "cd ${app_package_dir};unzip ${app_package} -d ${app_package%%.*}"
    ssh root@${ip} "rm -f ${code_dir}"
    ssh root@${ip} "ln -s ${app_package_dir}/${app_package%%.*} ${code_dir}"
  done
}
#-----主函数------
main(){
  get_code
  send_code
  deploy_code
}

main

```

###使用tag号部署代码

![image-20211114204339887](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114204342701-1277522528.png)

![image-20211114204603151](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114204605117-536201046.png)

![image-20211114204940556](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114204943036-757843051.png)

```bash
[root@db02 ~]# cat /var/lib/jenkins/scripts/guanwang_prod_deploy.sh

#!/bin/bash
#--------编辑变量---------
DATE=$(date +%F)
app_package="guanwang_${DATE}_${git_tag_version}.zip"
web_server="172.16.1.51 172.16.1.54"
app_package_dir="/opt"
code_dir="/code/www"
# ------ 获取代码的函数 ------
get_code(){
  cd $WORKSPACE &&\
  zip -r $app_package ./*
}
# ----- 发送代码的函数 ------
send_code(){
  for ip in $web_server;do
    scp ${WORKSPACE}/${app_package} root@${ip}:${app_package_dir}
  done
}
# ----- 部署代码的函数------
deploy_code(){
  for ip in $web_server;do
    ssh root@${ip} "cd ${app_package_dir};unzip ${app_package} -d ${app_package%.*}"
    ssh root@${ip} "rm -f ${code_dir}"
    ssh root@${ip} "ln -s ${app_package_dir}/${app_package%%.*} ${code_dir}"
  done
}
#-----主函数------
main(){
  get_code
  send_code
  deploy_code
}
main

```

#### 避免重复部署

```bash
jenkins变量
1. GIT_COMMIT 当前版本提交产生的哈希唯一值
2. GIT_PREVIOUS_SUCCESSFUL_COMMIT 已经提交过的版本的哈希唯一值
使用以上两个值做比较，如果已提交则退出，如果没有提交过则继续执行构建，更改脚本做判断

if [ "$deploy_env" == "deploy" ];then
  if [ "$GIT_COMMIT" == "$GIT_PREVIOUS_SUCCESSFUL_COMMIT" ];then
    echo "构建失败该 $git_version 版本号已部署"
  else
    main
  fi
elif [ "$deploy_env" == "rollback" ];then
  ln_html
fi

```

## Jenkins部署Maven项目

### Maven介绍

Maven是一个项目管理和综合工具。Maven提供给开发人员构建一个完整的生命周期框架。 开发团队可以自动完成 该项目的基础设施建设，Maven使用标准的目录结构和默认构建生命周期。 Apache的开源项目主要服务于JAVA平台 的构建、依赖管理、项目管理。 Project Object Model，项目对象模型。通过xml格式保存的pom.xml文件。该文件 用于管理：源代码、配置文件、开发者的信息和角色、问题追踪系统、组织信息、项目授权、项目的url、项目的依 赖关系等等。该文件是由开发维护，我们运维人员可以不用去关心。

### JAVA代码手动上线流程

```bash
## 安装tomcat
[root@db01 ~]# tar xf apache-tomcat-8.0.27.tar.gz
[root@db01 ~]# mv apache-tomcat-8.0.27 /app/tomcat-8.0.27
[root@db01 ~]# ln -s /app/tomcat-8.0.27 /app/tomcat
[root@db01 ~]# rpm -ivh jdk-8u181-linux-x64.rpm
[root@db04 ~]# /app/tomcat/bin/startup.sh

访问浏览器：http://10.0.0.51:8080/ http://10.0.0.54:8080/

[root@db01 ~]# tar xf hello-world-war.tar.gz
# 1.开发将代码提交到gitlab
[root@db01 hello-world-war]# git init
[root@db01 hello-world-war]# git add .
[root@db01 hello-world-war]# git commit -m 'v1.0'
[root@db01 hello-world-war]# git remote add origin git@gitlab.linuxgc.com:ops/helloworld-war.git
[root@db01 hello-world-war]# git push --all
[root@db01 hello-world-war]# git push --tags
```

![image-20211114221138674](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114221141040-1646395727.png)

解决：（建议选择第二种）

```bash
1.更换用户
git remote add hello git@gitlab.qy.com:dev/hello-world-war.git
git push hello master

2.删除用户
git remote remove origin
git remote add origin git@gitlab.qy.com:dev/hello-world-war.git
git push --all
git push --tags
```

```bash
# 2.运维将代码从gitlab中拉下来
[root@db02 ~]# git clone git@gitlab.linuxgc.com:ops/hello-world-war.git
# 3.代码质量检测（可做可不做）

# 4.对源码进行编译
[root@db02 ~]# yum install -y maven
[root@db02 ~]# cd /root/hello-world-war/
[root@db02 hello-world-war]# mvn package

### mvn换源
[root@db02 hello-world-war]# vim /etc/maven/settings.xml
<mirror>
  <id>aliyunmaven</id>
  <mirrorOf>*</mirrorOf>
  <name>阿里云公共仓库</name>
  <url>https://maven.aliyun.com/repository/public</url>
</mirror>

[root@db02 hello-world-war]# mvn clean

# 5.发布代码（web机器）
[root@db02 hello-world-war]# scp /root/hello-world-war/target/hello-world-war-1.0.0.war 172.16.1.51:/opt
[root@db02 hello-world-war]# scp /root/hello-world-war/target/hello-world-war-1.0.0.war 172.16.1.54:/opt
# 6.删除Tomcat原有界面
[root@db01 opt]# rm -rf /app/tomcat/webapps/ROOT
-------------------------------------------------------------------------------------
# 7.将代码直接移到Tomcat的站点目录下
[root@db01 opt]# mv hello-world-war-1.0.0.war /app/tomcat/webapps/

浏览器：10.0.0.51:8080/hello-world-war-1.0.0/

------------------------------------------------------------------------------
# 7.
[root@db01 opt]# unzip hello-world-war-1.0.0.war -d hello-world-war
[root@db01 opt]# ln -s /opt/hello-world-war /app/tomcat/webapps/ROOT
浏览器：10.0.0.51:8080


- 灰度发布
- 蓝绿发布
- 滚动发布

```

gitlab上创建hello项目

![image-20211114214002029](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114214004829-1050210617.png)

jenkins上先配置JDK和Maven的相关配置

![image-20211114214556717](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114214559046-195368954.png)

![image-20211114214616950](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114214618952-1031538456.png)

![image-20211114230501740](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114230505072-1423987079.png)

![image-20211114230637684](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114230639547-791648752.png)

以上2个参数用`mvn -v`获取，最后点击保存

jenkins上创建相同Gitlab项目的任务

![image-20211114214156705](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114231324050-1200392643.png)

![image-20211114231233446](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114231235329-1132838658.png)

![image-20211114231920650](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114231923083-817187632.png)

![image-20211114232111236](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211114232113268-608809944.png)

```bash
#执行shell命令的脚本
sh -x new-hello-world-war.sh


vim new-hello-world-war.sh

#!/bin/bash
web_server="172.16.1.51 172.16.1.54"
java_package_dir="/usr/local/src"
package_name="hello-world-war-${war_version}.war"
code_dir="/app/tomcat/webapps/ROOT"
DATE=$(date +%F)

for ip in $web_server;do
  scp ${WORKSPACE}/target/${package_name} root@${ip}:${java_package_dir}
  ssh root@${ip} "cd ${java_package_dir} && unzip ${package_name} -d ${package_name%-*}_${DATE}_${git_tag_version}"
  ssh root@${ip} "rm -fr ${code_dir}"
  ssh root@${ip} "ln -s ${java_package_dir}/${package_name%-*}_${DATE}_${git_tag_version} ${code_dir}"
done
```

## 部署代码质量检测sonarqube

```bash
####安装mysql

# 1.换源
[root@lb01 ~]# vim /etc/yum.repos.d/mysql.repo
[mysql56-community]
name=MySQL 5.6 Community Server
baseurl=http://repo.mysql.com/yum/mysql-5.6-community/el/7/$basearch/
enabled=1
gpgcheck=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql
# 2.安装
[root@lb01 ~]# yum install mysql-community-server -y
# 3.启动数据库
[root@lb01 ~]# systemctl start mysql
# 4.创建sonar数据库
[root@lb01 ~]# mysql -uroot -p123 -e "CREATE DATABASE sonar DEFAULT CHARACTER SET utf8;"
[root@lb01 ~]# mysql -u root -p123 -e "show databases"
##遇错
access  denied for user 'root'@'%' to database 'sonar'
##解决
grant all on xxx.* to 'root'@'%' identified by 'password' with grant option;
```

![image-20211113104950810](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211113104953678-172343015.png)

```bash
# 5.解压sonar
[root@lb01 ~]# unzip sonarqube-7.0.zip 
# 6.移动到安装目录
[root@lb01 ~]# mv sonarqube-7.0 /app/
# 7.做软链接
[root@lb01 ~]# ln -s /app/sonarqube-7.0 /app/sonarqube
# 8.创建sonar用户
[root@lb01 ~]# useradd sonar
# 9.给权限
[root@lb01 ~]# chown -R sonar.sonar /app/sonarqube-7.0/
# 10.修改配置文件
[root@lb01 ~]# vim /app/sonarqube/conf/sonar.properties
sonar.jdbc.username=root
sonar.jdbc.password=123
sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance&useSSL=false
# 11.安装jdk
[root@lb01 ~]# yum install -y java
# 12.交互启动sonar
[root@lb01 ~]# su - sonar -c '/app/sonarqube/bin/linux-x86-64/sonar.sh start'
# 13.浏览器登录sonar 
http://10.0.0.5:9000/about

用户名：admin
密码：admin


#记录token
jenkins: 01c988ff84d675a158e8401a3005001c857947f2
admin: 94382f684e986e6794e1a80f52094d46640de4d8


mvn sonar:sonar \
  -Dsonar.host.url=http://10.0.0.5:9000 \
  -Dsonar.login=94382f684e986e6794e1a80f52094d46640de4d8
```

![image-20211115211038274](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115211041187-649666088.png)

![image-20211113110832104](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211113110834840-1402227156.png)

 ### Jenkins集成sonar

![image-20211115212144694](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115212146614-1784779304.png)

![image-20211115212158964](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211115212201739-1330203646.png)

