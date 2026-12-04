# logstash深入日志收集

## 调整LogstashJVM

```bash
[root@logstash ~]# vim /etc/logstash/jvm.options
-Xms256m
-Xmx512m

Logstash配置
[root@logstash logstash]# grep '^[a-z]' logstash.yml
path.data: /var/lib/logstash
path.config: /etc/logstash/conf.d
path.logs: /var/log/logstash

```

## Logstash收集日志

### 将日志收集到指定文件中

```bash
## 收集message日志
[root@logstash conf.d]# vim /etc/logstash/conf.d/messages_to_file.conf
input {
  file{
    type => "system_log"
    path => "/var/log/messages"
    start_position => "beginning"
  }
}

output{
  file{
    path => "/tmp/messages_%{+YYYY.MM.dd}"
  }
}

## 检测语法
[root@logstash conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/messages_to_file.conf -t

Configuration OK
03:02:14.043 [LogStash::Runner] INFO  logstash.runner - Using config.test_and_exit mode. Config Validation Result: OK. Exiting Logstash

## 启动logstash
[root@logstash conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/messages_to_file.conf &

03:02:35.378 [Api Webserver] INFO  logstash.agent - Successfully started Logstash API endpoint {:port=>9600}
03:02:38.264 [LogStash::Runner] WARN  logstash.agent - stopping pipeline {:id=>"main"}
```

###Logstash收集多日志到文件中

```bash
[root@logstash ~]# vim /etc/logstash/conf.d/msg_sec_file.conf
input{
  file{
    type => "msg_log"
    path => "/var/log/messages"
    start_position => "beginning"
  }
  
  file{
    type => "sec_log"
    path => "/var/log/secure"
    start_position => "beginning"
  }
}
-----------------------------------------------------------变量 ------------------------------------------------------------------
output{
  file{
    path => "%{type}_%{+YYYY.MM.dd}"
  }
}

----------------------------------------------------------- if 判断 ---------------------------------------------------------------

output{
  if [type] == "msg_log" {
    file{
      path => "/tmp/msg_%{+YYYY.MM.dd}"
    }
  }else if [type] == "sec_log" {
    file{
      path => "/tmp/sec_%{+YYYY.MM.dd}"
    }
  }
}

#检查语法
[root@logstash ~]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/msg_sec_file.conf -t
# 启动
[root@logstash ~]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/msg_sec_file.conf &
```

###Logstash收集多个日志到ES中

```bash
[root@logstash ~]# vim /etc/logstash/conf.d/system_to_es.conf

input{
  file{
    type => "msg_log"
    path => "/var/log/messages"
    start_position => "beginning"
  }
  file{
    type => "sec_log"
    path => "/var/log/secure"
    start_position => "beginning"
  }
}

output{
  elasticsearch{
    hosts => ["10.0.0.81:9200"]
    index => "%{type}_%{+YYYY.MM.dd}"
  }
}

#检查语法

[root@logstash ~]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/system_to_es.conf -t
# 启动
[root@logstash ~]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/system_to_es.conf &
```

![image-20211103195326122](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103195329360-27351211.png)

## Logstash收集JAVA日志

```bash
# 1.安装tomcat
[root@db04 ~]# wget https://mirrors.tuna.tsinghua.edu.cn/apache/tomcat/tomcat-9/v9.0.54/bin/apache-tomcat-9.0.54.tar.gz --no-check-certificate
[root@db04 ~]# tar xf apache-tomcat-9.0.54.tar.gz -C /app
[root@db04 ~]# ln -s /app/apache-tomcat-9.0.54 /app/tomcat
# 2.修改启动脚本
[root@db04 ~]# vim /app/tomcat/bin/catalina.sh
CATALINA_OPTS="$CATALINA_OPTS -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=12345 -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Djava.rmi.server.hostname=172.16.1.54"

# 3.启动并查看12345 8080 8005 端口
[root@db04 bin]# /app/tomcat/bin/startup.sh
[root@db04 bin]# netstat -lntup|grep java
tcp6       0      0 :::8080                 :::*                    LISTEN      7185/java           
tcp6       0      0 :::34232                :::*                    LISTEN      7185/java           
tcp6       0      0 :::12345                :::*                    LISTEN      7185/java           
tcp6       0      0 :::36508                :::*                    LISTEN      7185/java           
tcp6       0      0 :::10052                :::*                    LISTEN      7073/java           
tcp6       0      0 127.0.0.1:8005          :::*                    LISTEN      7185/java  

# 4.编辑logstash配置文件
[root@db04 ~]# vim /etc/logstash/conf.d/tomcat_to_es.conf
input{
  file{
    type => "tomcat_catalina"
    path => "/app/tomcat/logs/catalina.out"
    start_position => "beginning"
  }
  file{
    type => "tomcat_access"
    path => "/app/tomcat/logs/localhost_access_log.*.txt"
    start_position => "beginning"
  }
}

output{
  elasticsearch{
    hosts => ["10.0.0.81:9200"]
    index => "%{type}_%{+YYYY.MM.dd}"
  }
}
# 5.检查语法
[root@db04 ~]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/tomcat_to_es.conf -t
# 6.启动logstash
[root@db04 ~]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/tomcat_to_es.conf &

```

![image-20211103222235403](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103222238354-1989788240.png)

```bash
echo '
java.lang.ArithmeticException: / by zero
at cn.xm.exam.action.exam.exam.TestAction.error(TestAction.java:29)
at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
atsun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
at java.lang.reflect.Method.invoke(Method.java:606)
at ognl.OgnlRuntime.invokeMethod(OgnlRuntime.java:871)
at ognl.OgnlRuntime.callAppropriateMethod(OgnlRuntime.java:1294)
at ognl.ObjectMethodAccessor.callMethod(ObjectMethodAccessor.java:68)
atcom.opensymphony.xwork2.ognl.accessor.XWorkMethodAccessor.callMethodWithDebugInfo(XWorkMethodAccessor.java:117)
atcom.opensymphony.xwork2.ognl.accessor.XWorkMethodAccessor.callMethod(XWorkMethodAccessor.java:108)
at ognl.OgnlRuntime.callMethod(OgnlRuntime.java:1370)
at ognl.ASTMethod.getValueBody(ASTMethod.java:91)
at ognl.SimpleNode.evaluateGetValueBody(SimpleNode.java:212)
at ognl.SimpleNode.getValue(SimpleNode.java:258)
at ognl.Ognl.getValue(Ognl.java:467)
at ognl.Ognl.getValue(Ognl.java:431)
at com.opensymphony.xwork2.ognl.OgnlUtil$3.execute(OgnlUtil.java:352)
atcom.opensymphony.xwork2.ognl.OgnlUtil.compileAndExecuteMethod(OgnlUtil.java:404)
at com.opensymphony.xwork2.ognl.OgnlUtil.callMethod(OgnlUtil.java:350)
atcom.opensymphony.xwork2.DefaultActionInvocation.invokeAction(DefaultActionInvocation.java:430)
atcom.opensymphony.xwork2.DefaultActionInvocation.invokeActionOnly(DefaultActionInvocation.java:290)
atcom.opensymphony.xwork2.DefaultActionInvocation.invoke(DefaultActionInvocation.java:251)
atorg.apache.struts2.interceptor.DeprecationInterceptor.intercept(DeprecationInterceptor.java:41)
atcom.opensymphony.xwork2.DefaultActionInvocation.invoke(DefaultActionInvocation.java:245)
atorg.apache.struts2.interceptor.debugging.DebuggingInterceptor.intercept(DebuggingInterceptor.java:256)
atcom.opensymphony.xwork2.DefaultActionInvocation.invoke(DefaultActionInvocation.java:245)
atcom.opensymphony.xwork2.interceptor.DefaultWorkflowInterceptor.doIntercept(DefaultWorkflowInterceptor.java:168)
atcom.opensymphony.xwork2.interceptor.MethodFilterInterceptor.intercept(MethodFilterInt
erceptor.java:98)
atcom.opensymphony.xwork2.DefaultActionInvocation.invoke(DefaultActionInvocation.java:245)
atcom.opensymphony.xwork2.validator.ValidationInterceptor.doIntercept(ValidationInterceptor.java:265)' >> /app/tomcat/logs/catalina.out
```

###将tomcat日志修改成json格式

```bash
vim /app/tomcat/conf/server.xml
<Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
prefix="access" suffix=".log"
pattern="{&quot;clientip&quot;:&quot;%h&quot;,&quot;ClientUser&quot;:&quot;%l&quot;,&quot;authe nticated&quot;:&quot;%u&quot;,&quot;AccessTime&quot;:&quot;%t&quot;,&quot;method&quot;:&quot;%r&quot;,&quot;status&quot;:&quot;%s&quot;,&quot;SendBytes&quot;:&quot;%b&quot;,&quot;Query?string&quot;:&quot;%q&quot;,&quot;partner&quot;:&quot;%{Referer}i&quot;,&quot;AgentVersion&quot;:&quot;%{User-Agent}i&quot;}" />

```

### 收集tomcat json日志

**日志改成json格式的原因：** 

便于 <font color=yellow>**画图** </font>和 <font color=yellow>**搜索**</font>

```bash
[root@db04 conf.d]# vim /etc/logstash/conf.d/tomcat_json_es.conf
input{
  file{
    type => "tomcat_access"
    path => "/app/tomcat/logs/access.*.log"
    start_position => "beginning"
  }
}

output{
  elasticsearch{
    hosts => ["10.0.0.81:9200"]
    index => "%{type}_%{+YYYY.MM.dd}"
    codec => "json"
  }
}

[root@db04 conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/tomcat_json_es.conf &

```

![image-20211103230551764](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103230553787-1340764558.png)

**这个json不是我们想要的json,无法出图。**

**我们需要给logstash加规则**

```bash
[root@db04 conf.d]# vim /etc/logstash/conf.d/tomcat_json_es.conf
input{
  file{
    type => "tomcat_access"
    path => "/app/tomcat/logs/access.*.log"
    start_position => "beginning"
  }
}

filter {
  json {
    source => "message"
  }
}

output{
  elasticsearch{
    hosts => ["10.0.0.81:9200"]
    index => "%{type}_%{+YYYY.MM.dd}"
    codec => "json"
  }
}

[root@db04 conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/tomcat_json_es.conf &
```

删除一坨message <font color=yellow>切记，日志中不要出现以message命名的key</font>

**最优收集Tomcat json 日志**

```bash

[root@db04 conf.d]# vim /etc/logstash/conf.d/tomcat_json_es.conf
input{
  file{
    type => "tomcat_access"
    path => "/app/tomcat/logs/access.*.log"
    start_position => "beginning"
    stat_interval => "3"                               #收集日志间隔时间3秒,避免大量数据同时涌入
  }
}

filter {
  json {
    source => "message"
    remove_field => ["message"]
  }
}

output{
  elasticsearch{
    hosts => ["10.0.0.81:9200"]
    index => "%{type}_%{+YYYY.MM.dd}"
    codec => "json"
  }
}

[root@db04 conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/tomcat_json_es.conf &
```

![image-20211103233424836](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103233450290-1077292762.png)

## Logstash收集nginx日志

### 安装部署nginx

```bash
#安装nginx依赖包
[root@elkstack03 ~]# yum install -y gcc gcc-c++ automake pcre-devel zlib-devel openssl-devel
#下载nginx安装包
[root@elkstack03 ~]# wget http://nginx.org/download/nginx-1.10.3.tar.gz
#解压
[root@elkstack03 ~]# tar xf nginx-1.10.3.tar.gz
#进入nginx安装目录
[root@elkstack03 ~]# cd nginx-1.10.3/
#生成编译文件
[root@elkstack03 nginx-1.10.3]#  ./configure  --prefix=/usr/local/nginx-1.10.3
#编译
[root@elkstack03 nginx-1.10.3]# make
#安装
[root@elkstack03 nginx-1.10.3]# make install
#做软链接
[root@elkstack03 nginx-1.10.3]# ln -s /usr/local/nginx-1.10.3 /usr/local/nginx
#检测nginx语法
[root@elkstack03 nginx-1.10.3]# /usr/local/nginx/sbin/nginx -t
nginx: the configuration file /usr/local/nginx-1.10.3/conf/nginx.conf syntax is ok
nginx: configuration file /usr/local/nginx-1.10.3/conf/nginx.conf test is successful
#启动nginx
[root@elkstack03 nginx-1.10.3]# /usr/local/nginx/sbin/nginx

--------------------------------------------------------配置nginx ------------------------------------------------
#简化nginx配置文件
[root@elkstack03 ~]# grep -Ev '#|^$' /usr/local/nginx/conf/nginx.conf.default  > /usr/local/nginx/conf/nginx.conf
#编辑nginx配置文件
[root@elkstack03 ~]# vim /usr/local/nginx/conf/nginx.conf
worker_processes  1;
events {
    worker_connections  1024;
}
http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;
    server {
        listen       80;
        server_name  localhost;
        location / {
            root   /code/html;
            index  index.html index.htm;
        }
    }
}
#创建nginx站点目录
[root@elkstack03 ~]# mkdir /code/html
#写测试页面
[root@elkstack03 ~]# echo zls nginx test page > /code/html/index.html
#重新加载nginx
[root@elkstack03 ~]# /usr/local/nginx/sbin/nginx -s reload

打开浏览器，访问：http://10.0.0.53/

--------------------------------------------------------修改nginx日志格式为Json ----------------------------------
	
#编辑nginx日志，添加日志格式，源main格式和Json格式
[root@elkstack03 ~]# vim /usr/local/nginx/conf/nginx.conf
worker_processes  1;
events {
    worker_connections  1024;
}
http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;
 
#main格式日志
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
 
    access_log  logs/access.log  main;
 
#Json格式日志
    log_format access_json '{"@timestamp":"$time_iso8601",'
            '"host":"$server_addr",'
            '"clientip":"$remote_addr",'
            '"size":$body_bytes_sent,'
            '"responsetime":$request_time,'
            '"upstreamtime":"$upstream_response_time",'
            '"upstreamhost":"$upstream_addr",'
            '"http_host":"$host",'
            '"url":"$uri",'
            '"domain":"$host",'
            '"xff":"$http_x_forwarded_for",'
            '"referer":"$http_referer",'
            '"status":"$status"}';
    access_log  logs/access_json.log  access_json;
 
    server {
        listen       80;
        server_name  10.0.0.53;
        location / {
            root   /code/html;
            index  index.html index.htm;
        }
    }
}
#检测nginx配置文件语法
[root@elkstack03 ~]# /usr/local/nginx/sbin/nginx -t
nginx: the configuration file /usr/local/nginx-1.10.3/conf/nginx.conf syntax is ok
nginx: configuration file /usr/local/nginx-1.10.3/conf/nginx.conf test is successful
#重新加载nginx
[root@elkstack03 ~]# /usr/local/nginx/sbin/nginx -s reload


打开浏览器，访问：http://10.0.0.53/ 查看日志
```

### Logstash收集nginx日志到ES中

```bash
[root@elkstack03 ~]# cd /etc/logstash/conf.d/
[root@elkstack03 conf.d]# vim nginx_es.conf
input {
  file {
    path => "/usr/local/nginx/logs/access_json.log"
    start_position => "end"
    type => "nginx_access"
    codec => json
  }
}
 
output {
    elasticsearch {
      hosts => ["10.0.0.51:9200"]
      index => "nginx_access-%{+YYYY.MM.dd}"
   }
}
#检测Logstash语法
[root@elkstack03 conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/nginx_es.conf -t
#启动Logstash
[root@elkstack03 conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/nginx_es.conf &

```

### 优化含有大量message的日志

```bash
[root@elkstack03 conf.d]# /etc/logstash/conf.d/nginx_to_es.conf
input{
  file{
    type => "blog.drz.com_access"
    path => "/var/log/nginx/blog.drz.com_access.log"
    start_position => "beginning"
  }
}
filter{
  json{
    source => "message"
    remove_field => ['message']
  }
}
output{
  elasticsearch{
    hosts => ['10.0.0.51:9200']
    index => "%{type}_%{+YYYY.MM.dd}"
    codec => "json"
  }
}

[root@elkstack03 conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/nginx_to_es.conf &
```

## Logstash 收集TCP日志

```bash
[root@db04 code]# /etc/logstash/conf.d/tcp.conf
input{
  tcp{
    port => 2222
    type => "tcp"
    mode => "server"
  }
}
output{
  elasticsearch{
    hosts => ['10.0.0.51:9200']
    index => "%{type}_%{+YYYY.MM.dd}"
  }
}

[root@db04 code]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/tcp.conf &
```

### 打印日志到指定端口

```bash
# telnet
telnet 10.0.0.54 2222
输入内容及日志

# nc
echo 'nc 收集日志'|nc 10.0.0.54 2222
nc 10.0.0.54 2222 < /etc/passwd

# 伪设备
cat /etc/passwd > /dev/tcp/10.0.0.54/2222

```

## 使用rsyslog收集日志

### 部署rsyslog

```bash
#安装rsyslog
[root@db04 code]# yum install -y rsyslog

#修改配置文件
[root@db04 code]# vim /etc/rsyslog.conf
# Provides UDP syslog reception
$ModLoad imudp
$UDPServerRun 514

# Provides TCP syslog reception
$ModLoad imtcp
$InputTCPServerRun 514

local6.* @@10.0.0.54:2223     #最后面一行添加，local6对应haproxy配置文件定义的local级别,端口为Logstash的端口
```

### 安装配置haproxy

```bash
#安装haproxy
[root@elkstack03 ~]# yum install -y haproxy
#编辑haproxy配置文件
[root@elkstack03 ~]# vim /etc/haproxy/haproxy.cfg
global
maxconn 100000
chroot /var/lib/haproxy
uid 188                    #id haproxy  可查看启动的UID和gid
gid 188
daemon
nbproc 1
pidfile /var/run/haproxy.pid
log 10.0.0.51 local6 info
 
defaults
option http-keep-alive
option  forwardfor
maxconn 100000
mode http
timeout connect 300000ms
timeout client  300000ms
timeout server  300000ms
 
listen stats
 mode http
 bind 0.0.0.0:9999
 stats enable
 log global
 stats uri     /haproxy-status
 stats auth    haadmin:123456
 
#frontend web_port
frontend web_port
        bind 0.0.0.0:80
        mode http
        option httplog
        log global
        option  forwardfor
###################ACL Setting##########################
        acl pc          hdr_dom(host) -i www.elk.com
        acl mobile      hdr_dom(host) -i m.elk.com
###################USE ACL##############################
        use_backend     pc_host        if  pc
        use_backend     mobile_host    if  mobile
########################################################
 
backend pc_host
        mode    http
        option  httplog
        balance source
        server web1  10.0.0.53:8081 check inter 2000 rise 3 fall 2 weight 1
 
backend mobile_host
        mode    http
        option  httplog
        balance source
        server web1  10.0.0.53:8080 check inter 2000 rise 3 fall 2 weight 1
        
#启动haproxy
[root@elkstack03 ~]# systemctl start haproxy
[root@elkstack03 ~]# /etc/init.d/haproxy start
正在启动 haproxy：                                         [确定]
 
#启动rsyslog
[root@elkstack03 ~]# systemctl start rsyslog
[root@elkstack03 ~]# /etc/init.d/rsyslog start
启动系统日志记录器：
 
#验证端口
[root@elkstack03 ~]# netstat -lntup
tcp        0      0 0.0.0.0:9999                0.0.0.0:*                   LISTEN      9082/haproxy
tcp        0      0 0.0.0.0:80                  0.0.0.0:*                   LISTEN      9631/haproxy
 
#验证进程
[root@elkstack03 ~]# ps -ef|grep haproxy
nobody     9082      1  0 14:04 ?        00:00:00 /usr/sbin/haproxy -D -f /etc/haproxy/haproxy.cfg -p /var/run/haproxy.pid
 
#修改nginx配置文件，将端口改为8081
[root@elkstack03 ~]# vim /usr/local/nginx/conf/nginx.conf
worker_processes  1;
events {
    worker_connections  1024;
}
http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
 
    access_log  logs/access.log  main;
 
    log_format access_json '{"@timestamp":"$time_iso8601",'
            '"host":"$server_addr",'
            '"clientip":"$remote_addr",'
            '"size":$body_bytes_sent,'
            '"responsetime":$request_time,'
            '"upstreamtime":"$upstream_response_time",'
            '"upstreamhost":"$upstream_addr",'
            '"http_host":"$host",'
            '"url":"$uri",'
            '"domain":"$host",'
            '"xff":"$http_x_forwarded_for",'
            '"referer":"$http_referer",'
            '"status":"$status"}';
    access_log  logs/access_json.log  access_json;
 
    server {
        listen       8081;
        server_name  10.0.0.53;
        location / {
            root   /code/html;
            index  index.html index.htm;
        }
    }
}
 
#修改tomcat配置文件，将默认站点目录改成/webapps/webdir
[root@elkstack03 ~]# vim /usr/local/tomcat/conf/server.xml
      <Host name="localhost"  appBase="webapps"
            unpackWARs="true" autoDeploy="true">
 
     <Context path="" docBase="/usr/local/tomcat/webapps/webdir" debug="0" reloadable="false"
              crossContext="true"/>
              
#重启nginx
[root@elkstack03 ~]# /usr/local/nginx/sbin/nginx -t
nginx: the configuration file /usr/local/nginx-1.10.3/conf/nginx.conf syntax is ok
nginx: configuration file /usr/local/nginx-1.10.3/conf/nginx.conf test is successful
[root@elkstack03 ~]# /usr/local/nginx/sbin/nginx -s reload
 
#重启tomcat
[root@elkstack03 ~]# cd /usr/local/tomcat/bin/
[root@elkstack03 bin]# ./catalina.sh stop
[root@elkstack03 bin]# ./catalina.sh start
 
#修改本地hosts文件
10.0.0.53 www.elk.com
10.0.0.53 m.elk.com
```

###配置logstash

```bash
input{
  syslog{
    port => 2223
    type => "haproxy"
  }
}
output{
  elasticsearch{
    hosts => ['10.0.0.51:9200']
    index => "%{type}_%{+YYYY.MM.dd}"
  }
}

```

## Logstash收集日志写入redis

```bash
# 1.先启动一台redis
[root@db01 ~]# redis-server /etc/redis/6379/redis.conf
input{
  file{
    type => "blog.drz.com_access"
    path => "/var/log/nginx/blog.drz.com_access.log"
    start_position => "beginning"
  }
}
output{
  redis{
    data_type => "list"
    key => "%{type}"
    host => "10.0.0.51"
    port => "6379"
    db => "15"
  }
}

[root@db04 conf.d]# logstash -f /etc/logstash/conf.d/nginx_to_redis.conf &
```

### 取出redis日志到es中

```bash
[root@db03 conf.d]# vim redis_to_es.conf

input{
  redis{
    data_type => "list"
    key => "blog.drz.com_access"
    host => "172.16.1.51"
    port => "6379"
    db => "15"
    codec => "json"
  }
}

filter{
  json{
    source => "message"
    remove_field => ["message"]
  }
}

output{
  elasticsearch{
    hosts => ["10.0.0.51:9200"]
    index => "blog.drz.com_access_%{+YYYY.MM.dd}"
    codec => "json"
  }
}

[root@db03 conf.d]# /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/redis_to_es.conf &

```

## Lostash收集日志-filebeat

![image-20211105185103486](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211105185106762-1455450983.png)

通过轻量级的filebeat收集日志存储到Redis中，通过Redis存储到logstash里，然后再存储到elasticsearch里

![img](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211105201331198-1111656274.jpg)

### filebeat部署及简单测试

```BASH
#安装
[root@db04 ~]# yum localinstall -y filebeat-5.3.0-x86_64.rpm

# 修改配置文件
[root@db04 ~]# vim /etc/filebeat/filebeat.yml

filebeat.prospectors:
- input_type: log
  paths:
    - /var/log/nginx/blog.drz.com_access.log
#不收集的行
  exclude_lines: ["^DBG","^$"]
#日志类型
  document_type: ngx_log
output.file:
  path: "/tmp"
  filename: "zls_filebeat.txt"
  
# 启动
[root@db04 ~]# systemctl start filebeat
```

### filebeat日志输出到logstash

```bash
# 1.先启动一个带有端口的logstash
tcp
syslog
beats

[root@db03 ~]# vim /etc/logstash/conf.d/filebeat_es.conf
input{
  beats{
    port => 6666
    codec => "json"
  }
}
output{
  elasticsearch{
    hosts => ["10.0.0.51:9200"]
    index => "%{type}_%{+YYYY.MM.dd}"
  }
}

[root@db03 ~]# logstash -f /etc/logstash/conf.d/filebeat_es.conf &
[root@db03 ~]# netstat -lntup|grep 6666
tcp6 0 0 :::6666 :::* LISTEN 7787/java

# 2.配置filebeat
[root@db04 tmp]# vi /etc/filebeat/filebeat.yml
filebeat.prospectors:
- input_type: log
  paths:
    - /var/log/nginx/access.log
  exclude_lines: ["^DBG","^$"]
  document_type: drz_access
  
- input_type: log
  paths:
    - /var/log/nginx/blog.drz.com_access.log
  exclude_lines: ["^DBG","^$"]
  document_type: bdc_access
  
output.logstash:
  hosts: ["10.0.0.53:6666"]
  enabled: true
  worker: 1
  compression_level: 3

```

![image-20211105202222731](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211105202225384-513324115.png)

### filebeat输入日志到redis

```bash
[root@db04 tmp]# vi /etc/filebeat/filebeat.yml
filebeat.prospectors:
- input_type: log
  paths:
    - /var/log/nginx/access.log
  exclude_lines: ["^DBG","^$"]
  document_type: drz_access
  
- input_type: log
  paths:
    - /var/log/nginx/blog.drz.com_access.log
  exclude_lines: ["^DBG","^$"]
  document_type: bdc_access
  
output.redis:
  hosts: ["172.16.1.51:6379"]
  #Redis中的key名称
  key: "nginx_access"
  #使用0库
  db: 0
  #设置超时时间
  timeout: 5
  
[root@db04 tmp]# systemctl restart filebeat
## logstash从redis取出放入es
input{
  redis{
    data_type => "list"
    key => "nginx_access"
    db => "0"
    host => "172.16.1.51"
    port => 6379
    codec => "json"
  }
}

filter{
  json{
    source => "message"
    remove_field => ["message"]
  }
}

output{
  elasticsearch{
    hosts => ["10.0.0.51:9200"]
    index => "%{type}_%{+YYYY.MM.dd}"
  }
}

[root@db03 ~]# logstash -f /etc/logstash/conf.d/ngx_redis_es.conf &
```

