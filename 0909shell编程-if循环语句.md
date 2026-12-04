# Shell 编程-流程控制if判断

##if判断语法

###单分支

```bash
## 1.语法一：
if [ 条件 ];then
  cmd1
  cmd2
fi
## 2.语法二：
if [ 条件 ]
then
  cmd1
  cmd2
fi

```

###多分支

```bash
#1.多分支语法
if [ 条件 ];then
  cmd1
  cmd2
elif [ 条件2 ];then
  cmd1
  cmd2
elif [ 条件3 ];then
  cmd1
  cmd2
else
  cmd3
  cmd4
fi
#2.if嵌套
if [ 条件1 ];then
  cmd1
  cmd2
if [ 条件1.1 ];then
  cmd3
  cmd4
elif [ 条件1.2 ];then
  cmd5
  cmd6
else
  cmd7
  cmd8
fi
elif [ 条件2 ];then
  cmd9
  cmd10
else
  cmd13
  cmd14
  if [ 条件3.1 ];then
    cmd11
    cmd12
  fi
fi

```

### 脚本中常用的监控命令

```bash
本地端口
netstat -lntup  # 查看所有端口
	netstat -lntup|grep 22  # 查看指定端口
	netstat -lntup|grep -w '22'  # 精确查找端口
		netstat -lntup|grep -w '22'|wc -l  	# 转化成数字
		
ss -lntup 
    ss -lntup|grep -w 22   # 精确查找端口
    
lsof
	lsof -i:22

远端端口监控
telnet
	telnet 127.0.0.1 22			#需要交互
	echo | telnet 127.0.0.1 22		#免交互
	echo | telnet 127.0.0.1 22  2>/dev/null|grep 'Connected'|wc -l		#免交互
	
nc netcat 网络中的瑞士军刀，功能很牛
	echo |nc 127.0.0.1 22
	-l：创建端口
		nc -l 8888
	-k：保持连接
		nc -lk 8888
    -u：指定nc使用udp协议（默认tcp）
    -s：指定发送数据的源IP地址，适用于多网卡机器
    -w：设置超时时间
    -z：扫描时不发送任何数据
nmap  网络扫描工具

    # 扫描IP
    nmap 10.0.0.61
    # 扫描一个主机的一个端口
    nmap -p 22 10.0.0.61
    # 扫描一个主机的多个端口
    nmap -p 22-1024 10.0.0.61
    # 扫描多个主机的多个端口
    nmap -p 22-1024 10.0.0.61 baidu.com
    
进程监控
ps -ef
ps aux

web监控
curl   (具体请点击下方TP)
    -I：只显示响应头信息
    -H：修改请求头信息
    -v：显示详细的请求过程
    -L --location：跟随跳转
    -s：不显示头部的统计信息
    -X：指定请求方式
    -w：取出指定内容，例如：%{http_code}取出状态码
    -o：指定输出位置
    -A：指定User-Agent
    -u：指定用户名密码
    
# 访问百度
[root@zabbix01 ~]# curl www.baidu.com
# 只显示响应头部信息
[root@zabbix01 ~]# curl -I www.baidu.com
# 只要状态码
[root@zabbix01 ~]# curl -s -w "%{http_code}" -o /dev/null https://blog.driverzeng.com
[root@zabbix01 ~]# curl -s -w "%{http_code}\n" -o /dev/null https://blog.driverzeng.com
# 追踪跳转
[root@zabbix01 ~]#   curl www.360buy.com
[root@zabbix01 ~]#   curl -v www.360buy.com
[root@zabbix01 ~]#   curl -v www.360buy.com -L
# -s取消头部信息，一般配合管道符使用
[root@zabbix01 ~]# curl -I -s https://blog.driverzeng.com|awk 'NR==1{print $2}'

wget
    -O：指定输出位置
    -r：递归下载
    --debug：类似于curl的-v显示过程
    -q：静默输出
    --spider：不下载，就访问（爬虫模式）
[root@zabbix01 ~]# wget -r https://nginx.org/en/docs/
[root@zabbix01 ~]# wget -q --spider www.baidu.com
[root@zabbix01 ~]# echo $?
0
[root@zabbix01 ~]# wget -q --spider www.baidu.com/asdasda
[root@zabbix01 ~]# echo $?
8

数据库
mysql -uroot -p123 -e 'select ping()'

内存
free -m

磁盘
df -h

文件内容
md5  只能用于文件内容发生改变，文件的权属改变无法监控
# 获取文件md5值
[root@zabbix01 ~]# md5sum /etc/passwd
38b06c70e862085e22f23838dc873ade  /etc/passwd
# 将md5值保存到文件中
[root@zabbix01 ~]# md5sum /etc/passwd > passwd.md5
# 检测md5
[root@zabbix01 ~]# md5sum -c passwd.md5
/etc/passwd: OK
# 如果内容有改动则md5会发生变化
[root@zabbix01 ~]# useradd test_md5
[root@zabbix01 ~]# md5sum -c passwd.md5
/etc/passwd: FAILED
md5sum: WARNING: 1 computed checksum did NOT match
```

[TP](https://blog.driverzeng.com/zenglaoshi/6885.html)

## if判断企业实战

### 内存邮件告警

**监控系统内存，如果不足30%就发送邮件告警通知运维人员**

####需求分析

```bash
# free -m
total used free shared buff/cache available
Mem: 972 360 206 11 404 420
Swap: 1023 4 1019
yum install mailx -y
vim /etc/mail.rc
set from=253097001@qq.com
set smtp=smtps://smtp.qq.com:465
set smtp-auth-user=253097001@qq.com
set smtp-auth-password=#客户端授权码
set smtp-auth=login
set ssl-verify=ignore
set nss-config-dir=/etc/pki/nssdb/
#发邮件命令
echo '邮件内容' | mail -s '邮件标题' 收件人
-s：邮件标题
-c：抄送
-a：加附件
```

#### 脚本命令

```bash
mem_used=`free -m|awk '/Mem/{print $3}'`
mem_total=`free -m|awk '/Mem/{print $2}'`
awk "BEGIN{print int($mem_used/$mem_total*100)}"
## 压内存
dd </dev/zero >/dev/null bs=500M count=1000
## 脚本内容
#!/bin/bash
# File Name: __21_mem_warn.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-09 15:19__
mem_used=`free -m|awk '/Mem/{print $3}'`
mem_total=`free -m|awk '/Mem/{print $2}'`
ip_info=`ifconfig eth0|awk 'NR==2{print $2}'`
if [ ${#mem_used} -eq 0 -o ${#mem_total} -eq 0 ];then
  awk "BEGIN{print int(${mem_used:-0}/${mem_total:-1}*100)}"
else
  mem_info=`awk "BEGIN{print int(${mem_used:-0}/${mem_total:-1}*100)}"`
  if [ $mem_info -gt 80 ];then
    echo -e "服务器内容使用率超过：80%\n当前内存使用率: ${mem_info}%" \
    |mail -s "${ip_info}:${HOSTNAME}:内存告警" 133411023@qq.com
  fi
fi

```

### nginx服务及业务是否正常

**相关知识**

```bash
#1.本地检测端口
netstat：netstat -lntup|grep -w '80'
ss： ss -lntup|grep -w '80'
lsof：lsof -i:80
#2.远程检测端口
echo '' |telnet 10.0.0.61 80 2>/dev/null |grep -w 'Connected'|wc -l
echo ''|nc 10.0.0.61 80
echo ''|nc 10.0.0.61 81
#3.curl
-I：只显示响应头部信息
-w：按照指定格式输出内容
-H：修改响应头部信息
-L：追中跳转内容
-X：指定请求方式
-o：将内容重定向到指定位置（下载文件）
-A：指定user-agent，伪装
-u：指定用户名和密码
curl http://zls:zls@10.0.0.61
curl -u zls:zls http://10.0.0.61
curl -s -I 10.0.0.61|awk 'NR==1{print $2}'
curl -s -I 10.0.0.61 -w %{http_code} -o /dev/null
```

####**需求分析**

```bash
#1.检测进程
ps -ef
#2.检测端口
netstat
#3.检测网站是否能正常访问
curl
### 注意：检测服务，永远不要把服务名写到脚本名里
check_nginx.sh
ps -ef

```

#### 脚本命令

```bash
#!/bin/bash
# File Name: __check_ngx.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-09 17:08__
process_count=`ps -ef|grep -c [n]ginx`
port_count=`netstat -lntup|grep -wc '80'`
status_code=`curl -s -I http://zls:zls@10.0.0.61 -w %{http_code} -o /dev/null`
if [ $process_count -eq 0 ];then
  echo "进程不存在"
elif [ $port_count -eq 0 ];then
  echo "端口不存在"
elif [[ $status_code =~ ^4|^5 ]];then
  echo -e "服务挂了\n当前状态码是: $status_code"
else
  echo "业务正常"
fi

```

### rsync服务启动脚本

#### 需求分析

```bash
#1.rsync服务部署
uid = rsync
gid = rsync
port = 873
fake super = yes
use chroot = no
max connections = 200
timeout = 600
ignore errors
read only = false
list = false
pid file = /var/run/rsyncd.pid
auth users = rsync_backup
secrets file = /etc/rsync.passwd
log file = /var/log/rsyncd.log
#####################################
[backup]
comment = welcome to oldboyedu backup!
path = /backup
#2.rsync启动命令
rsync --daemon
#3.rsync停止命令
kill -3 `cat /var/run/rsyncd.pid`
```

####脚本命令

```bash
[root@oldman yum.repos.d]# cat /etc/init.d/rsyncd
#!/bin/bash
# chkconfig: 2345 99 98
# File Name: __rsyncd.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-09 17:46__
. /etc/init.d/functions
option=$1
pid_file="/var/run/rsyncd.pid"
process_count=`ps -ef|grep -cw [r]sync`
if [ $# -ne 1 ];then
  echo "Usage: $0 {start|stop|restart}"
else
  if [ -f $pid_file -a $process_count -eq 0 ];then
    rm -f $pid_file
  fi
  if [ $option == 'start' ];then
    process_count=`ps -ef|grep -cw [r]sync`
    if [ $process_count -gt 0 ];then
      action "rsyncd running..." /bin/true
    else
      rsync --daemon &>/dev/null
      action "rsyncd start" /bin/true
    fi
  elif [ $option == 'stop' ];then
    kill -3 `cat $pid_file`
    rm -f $pid_file
    process_count=`ps -ef|grep -cw [r]sync`
    if [ $process_count -eq 0 ];then
      action "rsyncd stop" /bin/true
    else
      action "rsyncd stop" /bin/false
    fi
  elif [ $option == 'restart' ];then
    process_count=`ps -ef|grep -cw [r]sync`
    if [ $process_count -gt 0 ];then
      kill -3 `cat $pid_file`
      rm -f $pid_file
      action "rsyncd stop" /bin/true
      rsync --daemon
      action "rsyncd start" /bin/true
    else
      action "rsyncd stop" /bin/false
      rsync --daemon
      action "rsyncd start" /bin/true
    fi
  else
    echo "Usage: $0 {start|stop|restart}"
  fi
fi
```

### 监控脚本

​       请监控Linux系统中重要的文件，如果文件内容被改动，权限被修改，通过发邮件的方式，告知运维人员需要尽快处理，并且要告知运维人员，是哪里被改动了，如果是内容，请告知运维人员，第几行的内容。

####需求解析

1.监控文件
 2.监控内容 
3.监控权限 
4.发送邮件    

```bash
- 时间
- 主机    
- IP    
- 文件位置    
- 第几行    
- 什么权限
```

5.如果是创建了用户，请告诉运维人员，什么时间创建了什么用户？uid gid 等...

#### 相关命令

```bash
1.复制源文件做备份
cp /etc/passwd /tmp/

2.输出文件相同部分(备份文件与源文件做对比)
grep -f /tmp/passwd /etc/passwd

3.输出文件不同部分(备份文件与源文件做对比)
grep -vf /tmp/passwd /etc/passwd

4.输出文件不同部分并且输出行号(备份文件与源文件做对比)
grep -nvf /tmp/passwd /etc/passwd

5.获取文件权限
stat -c %a /etc/passwd
```

#### 脚本命令

```bash
read -p '请输入你要监控的文件 ' dir
mkdir -p ${dir}_back
cp $dir ${dir}_back


#!/bin/bash

# File Name: __monitor.sh__
# Version: __v1.1__ 
# Author: __DriverZeng__ 
# Mail: __464544265@qq.com__ 
# Blog: __https://blog.driverzeng.com__ 
# DateTime: __2021-09-09 21:42__

#备份文件信息
diff1=`grep -nvf /tmp/passwd /etc/passwd`
power1=`stat -c %a /etc/passwd`
main1=`echo ${power1:0:1}`
group1=`echo ${power1:1:1}`
other1=`echo ${power1:2:1}`

#源文件信息
diff2=`grep -nvf /etc/passwd /tmp/passwd`
power2=`stat -c %a /tmp/passwd`
main2=`echo ${power2:0:1}`
group2=`echo ${power2:1:1}`
other2=`echo ${power2:2:1}`

main_count=`awk "BEGIN{print ${main1}-${main2}}"`
group_count=`awk "BEGIN{print ${group1}-${group2}}"`
other_count=`awk "BEGIN{print ${other1}-${other2}}"`

ip=`ifconfig eth0|awk 'NR==2{print $2}'`
time=`date +%F_%T`

#内容修改
if [ ${#diff1} -ne 0 ];then
  echo -e "修改内容：${diff1} \n修改时间：${time}" |mail -s "${ip}:${HOSTNAME}:添加用户" 1442036512@qq.com
  cp /etc/passwd /tmp/passwd
elif [ ${#diff2} -ne 0 ];then
  echo -e "修改内容：$diff2 \n修改时间：${time}" |mail -s "${ip}:${HOSTNAME}:删除用户" 1442036512@qq.com
  cp /etc/passwd /tmp/passwd
fi
#权限修改
if [ $main_count -ne 0 ];then
  echo -e "修改了属主文件权限. \n修改时间：${time}" |mail -s "${ip}:${HOSTNAME}:更改权限" 1442036512@qq.com
  cp /etc/passwd /tmp/passwd
elif [ $group_count -ne 0 ];then
  echo -e "修改了属组文件权限. \n修改时间：${time}" |mail -s "${ip}:${HOSTNAME}:更改权限" 1442036512@qq.com
  cp /etc/passwd /tmp/passwd
elif [ $other_count -ne 0 ];then
  echo -e "修改了其他用户使用文件权限. \n修改时间：${time}" |mail -s "${ip}:${HOSTNAME}:更改权限" 1442036512@qq.com
  cp /etc/passwd /tmp/passwd
fi
```

