# Xshell的使用

打开Xshell

![1621912286148](1621912286148.png)

## SSH协议

作用：远程连接(Linux系统，mac系统)

默认端口：22



扩展Windows远程连接协议：RDP  （remote desktop）

默认端口：3389



连接虚拟机的方式：IP地址+端口

地址+门牌号

![1621912948859](1621912948859.png)

![1621913019122](1621913019122.png)

![1621913107165](1621913107165.png)

## Xshell连接虚拟机问题

- 1.确认IP是否通
  - 检测方法：ping 10.0.0.100
- 2.端口问题
  - 检测方法：telnet 10.0.0.100 22
- 3.用户名
- 4.密码

## 虚拟机的电源状态

![1621915904537](1621915904537.png)

- 开机
- 关机
- 挂起：保存当前状态的关机（不释放内存）
- 重启

## 把脚本放到模板机中

```bash
#1.输入编辑脚本
vi host_ip.sh

#2.输入i
输入后   -- INSERT -- 

#3.复制脚本内容
#!/bin/bash

read -p "please input new IP: " new_IP

old_IP=$(ip a|grep inet|awk -F '[ /]+' 'NR==3{print $3}')
read -p "please input new HOSTNAME: " HOSTNAME

sed -i "s#$old_IP#$new_IP#g" /etc/sysconfig/network-scripts/ifcfg-eth0
hostnamectl set-hostname $HOSTNAME

systemctl restart network

#4.按ESC
#5.输入：
#6.输入wq
#7.输入回车
```

![1621917425400](1621917425400.png)