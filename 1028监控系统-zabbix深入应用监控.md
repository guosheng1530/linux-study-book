#Zabbix深入应用监控

## 安装WordPress Nginx  PHP MySQL Redis MHA 

## zabbix监控WordPress

```bash

```



## 监控nginx状态页

```bash
#修改配置文件
root@db04,172.16.1.54:~ # vim /etc/nginx/nginx.conf
	location /nginx_status {
	stub_status on;
	access_log off;
	}
#重启Nginx服务
root@db04,172.16.1.54:~ # systemctl restart nginx

#在客户端上域名解析并测试是否可以获得信息
root@db04,172.16.1.54:~ # vim /etc/hosts
127.0.0.1   blog.qy.com

root@db04,172.16.1.54:~ # curl -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status
Active connections: 2 
server accepts handled requests
 12 12 9 
Reading: 0 Writing: 1 Waiting: 1 
```

![image-20211028182843291](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028182846112-80107506.png)

```bash
# 创建zabix监控脚本存放目录
[root@db04 ~]# mkdir /etc/zabbix/scripts

#编写脚本
[root@db04 ~]# vim /etc/zabbix/scripts/nginx_status.sh

#!/bin/bash
############################################################
# $Name: nginx_status.sh
# $Version: v1.0
# $Function: Nginx Status
# $Author: DriverZeng
# $organization: www.driverzeng.com
# $Create Date: 2016-06-23
# $Description: Monitor Nginx Service Status
############################################################
NGINX_PORT=443 #如果端口不同仅需要修改脚本即可，否则修改xml很麻烦
NGINX_COMMAND=$1
nginx_active(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status |awk '/Active/ {print $NF}'
}

nginx_reading(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status |awk '/Reading/ {print $2}'
}

nginx_writing(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status |awk '/Writing/ {print $4}'
}

nginx_waiting(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status |awk '/Waiting/ {print $6}'
}

nginx_accepts(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status |awk 'NR==3 {print $1}'
}

nginx_handled(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status |awk 'NR==3 {print $2}'
}

nginx_requests(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/nginx_status |awk 'NR==3 {print $3}'
}

	case $NGINX_COMMAND in
	  active)
	    nginx_active;
	    ;;
	  reading)
	    nginx_reading;
	    ;;
	  writing)
	    nginx_writing;
	    ;;
	  waiting)
	    nginx_waiting;
	    ;;
	  accepts)
	    nginx_accepts;
	    ;;
	  handled)
	    nginx_handled;
	    ;;
	  requests)
	    nginx_requests;
	    ;;
	  *)
	    echo $"USAGE:$0 {active|reading|writing|waiting|accepts|handled|requests}"
	esac
	
## 给脚本添加执行权限
[root@db04 ~]# chmod +x /etc/zabbix/scripts/nginx_status.sh

## 修改客户端配置文件
UserParameter=nginx.state[*],/bin/bash /etc/zabbix/scripts/nginx_status.sh $1

## 重启客户端
[root@db04 ~]# systemctl restart zabbix-agent

## 页面添加监控项

```

![image-20211028191938362](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028191940997-332649618.png)

![image-20211028191959449](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028192001700-1005122561.png)

![image-20211028192015308](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028192017868-889250091.png)

![image-20211028192110669](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028192113112-396737535.png)

## zabbix监控PHP状态页

```bash
#安装PHP服务
yum install -y php-fpm

## 修改php配置文件
[root@db04 ~]# vim /etc/php-fpm.d/www.conf
pm.status_path = /phpfpm_status

## 添加php状态页的location
[root@db04 ~]# vim /etc/nginx/nginx.conf
location ~ ^/(phpfpm_status)$ {
   include fastcgi_params;
   fastcgi_pass 127.0.0.1:9000;
   fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}

## 重启nginx和php
[root@db04 ~]# systemctl restart php-fpm nginx

#在浏览器上查看
blog.qy.com/phpfpm_status
#在客户端查看
[root@db04 ~]# curl -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status
pool:                 www
process manager:      dynamic
start time:           29/Oct/2021:03:47:37 +0800
start since:          557
accepted conn:        2
listen queue:         0
max listen queue:     0
listen queue len:     128
idle processes:       4
active processes:     1
total processes:      5
max active processes: 1
max children reached: 0
slow requests:        0
```

![image-20211028195746477](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028195749306-1923935121.png)

```bash
#编写脚本
[root@db04 scripts]# vim /etc/zabbix/scripts/phpfpm_status.sh

#!/bin/bash
############################################################
# $Name: phpfpm_status.sh
# $Version: v1.0
# $Function: Nginx Status
# $Author: DriverZeng
# $organization: www.driverzeng.com
# $Create Date: 2016-06-23
# $Description: Monitor Nginx Service Status
############################################################
PHPFPM_COMMAND=$1
PHPFPM_PORT=80 #根据监听不同端口进行调整
start_since(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^start since:/ {print $NF}'
}

accepted_conn(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^accepted conn:/ {print $NF}'
}

listen_queue(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^listen queue:/ {print $NF}'
}

max_listen_queue(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^max listen queue:/ {print $NF}'
}

listen_queue_len(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^listen queue len:/ {print $NF}'
}

idle_processes(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^idle processes:/ {print $NF}'
}

active_processes(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^active processes:/ {print $NF}'
}

total_processes(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^total processes:/ {print $NF}'
}

max_active_processes(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^max active processes:/ {print $NF}'
}

max_children_reached(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^max children reached:/ {print $NF}'
}

slow_requests(){
/usr/bin/curl -s -k --cert /etc/nginx/ssl/server.crt --key /etc/nginx/ssl/server.key https://blog.qy.com/phpfpm_status|awk '/^slow requests:/ {print $NF}'
}

    case $PHPFPM_COMMAND in
      start_since)
        start_since;
        ;;
      accepted_conn)
        accepted_conn;
        ;;
      listen_queue)
        listen_queue;
        ;;
      max_listen_queue)
        max_listen_queue;
        ;;
      listen_queue_len)
        listen_queue_len;
        ;;
      idle_processes)
        idle_processes;
        ;;
      active_processes)
        active_processes;
        ;;
      total_processes)
        total_processes;
        ;;
      max_active_processes)
        max_active_processes;
        ;;
      max_children_reached)
        max_children_reached;
        ;;
      slow_requests)
        slow_requests;
        ;;
      *)
        echo $"USAGE:$0 {start_since|accepted_conn|listen_queue|max_listen_queue|listen_queue_len|idle_processes|active_processes|total_processes|max_active_processes|max_children_reached}"
    esac


## 脚本测试
[root@db04 scripts]# sh phpfpm_status.sh start_since
446
## 授权
[root@db04 scripts]# chmod +x phpfpm_status.sh
## 修改配置文件
[root@db04 scripts]# vim /etc/zabbix/zabbix_agentd.conf
UserParameter=phpfpm.state[*],/bin/bash /etc/zabbix/scripts/phpfpm_status.sh $1
## 重启客户端
[root@db04 scripts]# systemctl restart zabbix-agent
## 服务端测试
[root@db03 alertscripts]# zabbix_get -s 172.16.1.54 -k phpfpm.state[max_active_processes]
1
## 页面配置监控项
```

![image-20211028201858274](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028201900665-2079975091.png)

![image-20211028201915673](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028201917795-356455128.png)

![image-20211028201955016](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028201957183-757540789.png)

![image-20211028202029605](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211028202031526-1233081569.png)

## zabbix监控Redis

```bash
[root@Agent ~]# vim /etc/zabbix/scripts/redis_status.sh
#!/bin/bash
############################################################
# $Name:         redis_status.sh
# $Version:      v1.0
# $Function:     Redis Status
# $Author:       DriverZeng
# $organization: blog.driverzeng.com
# $Create Date:  2016-06-23
# $Description:  Monitor Redis Service Status
############################################################
 
R_COMMAND="$1"
R_PORT="6379"  #根据实际情况调整端口
R_SERVER="127.0.0.1"  #根据具体情况调整IP地址
PASSWD=""    #如果没有设置Redis密码,为空即可
 
 
redis_status(){
   (echo -en "AUTH $PASSWD\r\nINFO\r\n";sleep 1;) | /usr/bin/nc "$R_SERVER" "$R_PORT" > /tmp/redis_"$R_PORT".tmp
      REDIS_STAT_VALUE=$(grep "$R_COMMAND:" /tmp/redis_"$R_PORT".tmp | cut -d ':' -f2)
       echo "$REDIS_STAT_VALUE"
}
 
case $R_COMMAND in
    used_cpu_user_children)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    used_cpu_sys)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    total_commands_processed)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    role)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    lru_clock)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    latest_fork_usec)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    keyspace_misses)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    keyspace_hits)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    keys)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    expires)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    expired_keys)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    evicted_keys)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    connected_clients)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    changes_since_last_save)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    blocked_clients)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    bgsave_in_progress)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    bgrewriteaof_in_progress)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    used_memory_peak)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    used_memory)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    used_cpu_user)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    used_cpu_sys_children)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    total_connections_received)
      redis_status "$R_PORT" "$R_COMMAND"
      ;;
    *)
      echo $"USAGE:$0 {used_cpu_user_children|used_cpu_sys|total_commands_processed|role|lru_clock|latest_fork_usec|keyspace_misses|keyspace_hits|keys|expires|expired_keys|connected_clients|changes_since_last_save|blocked_clients|bgrewriteaof_in_progress|used_memory_peak|used_memory|used_cpu_user|used_cpu_sys_children|total_connections_received}"
    esac
```

## zabbix监控mysql

```bash
CATALINA_OPTS="$CATALINA_OPTS -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=12345 -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Djava.rmi.server.hostname=172.16.1.54"


http://zabbix.qy.com
```

##zabbix监控JVM

在Zabbix中，JMX监控数据的获取由专门的代理程序来实现,即Zabbix-Java-Gateway来负责数据的采集，ZabbixJava-Gateway和JMX的Java程序之间通信获取数据

```bash
-------------------------------------- zabbix服务端 -----------------------------------------------------------
# 1.安装JAVA Gateway
[root@db03 bin]# yum install -y zabbix-java-gateway
# 2.启动javaGateway
[root@db03 zabbix_agentd.d]# systemctl start zabbix-java-gateway
[root@db03 zabbix_agentd.d]# systemctl enable zabbix-java-gateway
# 3.配置zabbix-server
[root@db03 zabbix_agentd.d]# vim /etc/zabbix/zabbix_server.conf
JavaGateway=127.0.0.1
JavaGatewayPort=10052
StartJavaPollers=5
# 4.重启zabbix-server
[root@db03 zabbix_agentd.d]# systemctl restart zabbix-server
------------------------------------------------------------------------------------------------------------------
------------------------------------------- zabbix客户端 ----------------------------------------------------------
# 5.安装tomcat
[root@db04 ~]# wget https://mirrors.tuna.tsinghua.edu.cn/apache/tomcat/tomcat9/v9.0.54/bin/apache-tomcat-9.0.54.tar.gz --no-check-certificate
[root@db04 ~]# tar xf apache-tomcat-9.0.54.tar.gz -C /app
[root@db04 ~]# ln -s /app/apache-tomcat-9.0.54 /app/tomcat
# 6.修改启动脚本
[root@db04 ~]# vim /app/tomcat/bin/catalina.sh
CATALINA_OPTS="$CATALINA_OPTS -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=12345 -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Djava.rmi.server.hostname=172.16.1.54"

# 7.启动并查看12345 8080 8005 端口
[root@db04 bin]# /app/tomcat/bin/startup.sh
[root@db04 bin]# netstat -lntup|grep java
tcp6       0      0 :::8080                 :::*                    LISTEN      7185/java           
tcp6       0      0 :::34232                :::*                    LISTEN      7185/java           
tcp6       0      0 :::12345                :::*                    LISTEN      7185/java           
tcp6       0      0 :::36508                :::*                    LISTEN      7185/java           
tcp6       0      0 :::10052                :::*                    LISTEN      7073/java           
tcp6       0      0 127.0.0.1:8005          :::*                    LISTEN      7185/java  

# 8.页面配置时选择JMX 填写IP 12345

[root@db04 ~]# vim /app/tomcat/bin/catalina.sh
CATALINA_OPTS="$CATALINA_OPTS -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=12345 -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Djava.rmi.server.hostname=172.16.1.54"
或
CATALINA_OPTS="${CATALINA_OPTS} -Djava.rmi.server.hostname=172.16.1.54"
CATALINA_OPTS="${CATALINA_OPTS} -Djavax.management.builder.initial="
CATALINA_OPTS="${CATALINA_OPTS} -Dcom.sun.management.jmxremote=true"
CATALINA_OPTS="${CATALINA_OPTS} -Dcom.sun.management.jmxremote.port=12345"
CATALINA_OPTS="${CATALINA_OPTS} -Dcom.sun.management.jmxremote.ssl=false"
CATALINA_OPTS="${CATALINA_OPTS} -Dcom.sun.management.jmxremote.authenticate=false"
```

![image-20211029192722254](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029192725420-1358682125.png)

![image-20211029192806657](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029192808800-95576002.png)

**原理图**

![image-20211031163144174](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211031163146415-1562259243.png)

