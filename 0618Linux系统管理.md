# Linux系统管理

## 管道符

### 含义

管道操作符号 "|" ：连接左右两个命令, 将左侧的命令的标准输出, 交给右侧命令的标准输入。

![img](https://blog.driverzeng.com/wp-content/uploads/2019/06/15618990441091.jpg)

```bash
应用举例
#案例1: 将/etc/passwd 中的UID取出并按大小排序
	#正常按第三列排序
	[root@zls ~]# sort -t":" -k3 -n /etc/passwd          #顺序输出结果
	[root@zls ~]# sort -t":" -k3 -n /etc/passwd -r       #逆序输出结果
	[root@zls ~]# sort -t":" -k3 -n /etc/passwd |head    #顺序输出结果，取前十行
#案例2: 打印当前所有 IP
	[root@zls ~]# ip addr |grep 'inet ' |awk '{print $2}' |awk -F"/" '{print $1}'
	127.0.0.1
	192.168.69.112
	#ip addr |grep 'inet '：输出含有inet的行。|awk '{print $2}'：输出第二列。|awk -F"/" '{print 			$1}'：以/为分隔符，输出第一列
#案例3: 统计当前/etc/passwd 中用户使用的 shell 类型
	#思路:取出第七列(shell) | 排序(把相同归类)| 去重
	[Fri Jun 18 05:25:04 root@localhost ~]# cat /etc/passwd         ##首先查看/etc/passwd信息
	[root@zls ~]# awk -F: '{print $7}' /etc/passwd                  ##以：为分隔符，打印出第七列信息
	[root@zls ~]# awk -F: '{print $7}' /etc/passwd |sort   ##以：为分隔符，打印出第七列信息。条件：排		 序(默认以字母序列)
	[root@zls ~]# awk -F: '{print $7}' /etc/passwd |sort |uniq ##以：为分隔符，打印出第七列信息。条			件：排序(默认以字母序列)，去重
	[root@zls ~]# awk -F: '{print $7}' /etc/passwd |sort |uniq -c ##以：为分隔符，打印出第七列信息。		条件：排序(默认以字母序列)，添加统计出现次数前缀后去重。
#案例4: 打印根分区已用空间的百分比(仅打印数字)
	[root@zls ~]# df |grep '/$' |awk '{print $5}' |awk -F"%" '{print $1}'  
	   ##  df:报告文件系统磁盘空间的使用情况 
	   ##  grep '/$':输出/的使用情况
	   ##  awk '{print $5}'：输出第五列
	   ##  awk -F"%" '{print $1}'：以%为分隔符，输出第一列
```

## 管道技术tee

![img](https://blog.driverzeng.com/wp-content/uploads/2019/06/15618995953870.jpg)

```bash
#案例: 打印当前所有 IP，并输出到ip.txt文件里。
	[root@zls ~]# ip addr |grep 'inet ' |tee ip.txt |awk -F"/" '{print $1}' |awk '{print $2}'
	127.0.0.1
	192.168.69.112
	192.168.122.1
```

## 参数传递xargs

有些命令不支持管道技术, 但是可以通过`xargs`来实现管道传递。

```bash
#案例
#例如: which cat|xargs ls-l    #报错
#例如: ls |xargs rm -rvf
#例如: ls |xargs cp -rvft /tmp/ -> ls | xargs -I {} cp -rvf {} /tmp
#例如: ls |xargs mv -t /tmp/ -> ls | xargs -I {} mv {} /tmp
```

