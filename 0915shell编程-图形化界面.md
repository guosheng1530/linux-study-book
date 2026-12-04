# shell编程-图形化界面

## whiptail命令介绍

在CentOS6系统中，我们可以使用 setup 指令来修改网卡的IP等信息，交互起来十分方便 在CentOS7系统中， setup 命令已经没有了，但是还有 nmtui 命令，可以让我们修改IP和主机名。 那么 whiptail 命令的作用，就是出现一个可以交互的图形化界面，并且样式有很多。 在之前的课程中，我们已经使用流程控制语句，满足了一个跳板机的需求，但是我们还想是想更多的功能，当然脚本 也都能实现，但是我们想要更炫酷的，脱离死气沉沉的命令行。

### 消息框

```bash
## 1.语法
whiptail
--title "<标题>"
--msgbox "<信息>" <高度> <宽度>

## 2.实践
whiptail --title '曾老湿跳板机' --msgbox '欢迎使用曾老湿跳板机' 10 60
ip_addr=`ifconfig eth0|awk 'NR==2{print $2}'`
whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '欢迎使用曾老湿跳板机' 10 60

## 3.返回值
$?
```

### 布尔值选择框

```bash
## 1.语法
whiptail --title "<标题>" --yesno "<信息>" <高度> <宽度>
## 2.实践
ip_addr=`ifconfig eth0|awk 'NR==2{print $2}'`
whiptail --title "曾老湿跳板机-$ip_addr" --yesno '欢迎使用曾老湿跳板机' 10 60
## 3.返回值
选择：
- yes 0
- no 1
## 自定义button值
--yes-button '运维' #修改yes按钮的值
--no-button '开发' #修改no按钮的值
ip_addr=`ifconfig eth0|awk 'NR==2{print $2}'`
whiptail --title "曾老湿跳板机-$ip_addr" --yes-button '运维' --no-button '开发' --yesno
'欢迎使用曾老湿跳板机' 10 60
if [ $? -eq 0 ];then
  whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '欢迎运维人员登录跳板机' 10 60
else
 whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '欢迎开发人员登录跳板机' 10 60
fi

```

### 交互式输入框

```bash
## 1.语法
whiptail --title "<标题>" --inputbox "<信息>" <高度> <宽度> <默认值>
## 2.实践
ip_addr=`ifconfig eth0|awk 'NR==2{print $2}'`
whiptail --title "曾老湿跳板机-$ip_addr" --yes-button '运维' --no-button '开发' --yesno
'欢迎使用曾老湿跳板机' 10 60
if [ $? -eq 0 ];then
  pass=$(whiptail --title "曾老湿跳板机-$ip_addr" --inputbox '欢迎运维人员登录跳板机' 10 60 aaa 3>&1 1>&2 2>&3)
  if [ $pass == '123@qq.com' ];then
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '欢迎运维人员登录' 10 60
  else
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '你丫不是运维人员，滚' 10 60
  fi
else
  pass=$(whiptail --title "曾老湿跳板机-$ip_addr" --inputbox '欢迎开发人员登录跳板机' 10 60 123 3>&1 1>&2 2>&3)
  if [ $pass == '123' ];then
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '欢迎开发人员登录' 10 60
  else
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '你丫不是开发人员，滚' 10 60
  fi
fi
## 3.返回值
输出结果，可以保存到变量中，注意：加上 3>&1 1>&2 2>&3
$?

```

### 密码输入框

```bash
## 1.语法
whiptail --title "<标题>" --inputbox "<信息>" <高度> <宽度>
## 2.实践
ip_addr=`ifconfig eth0|awk 'NR==2{print $2}'`
whiptail --title "曾老湿跳板机-$ip_addr" --yes-button '运维' --no-button '开发' --yesno
'欢迎使用曾老湿跳板机' 10 60
if [ $? -eq 0 ];then
  pass=$(whiptail --title "曾老湿跳板机-$ip_addr" --passwordbox '欢迎运维人员登录跳板机' 10 60 3>&1 1>&2 2>&3)
  if [ $pass == '123@qq.com' ];then
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '欢迎运维人员登录' 10 60
  else
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '你丫不是运维人员，滚' 10 60
  fi
else
  pass=$(whiptail --title "曾老湿跳板机-$ip_addr" --passwordbox '欢迎开发人员登录跳板机' 10 60 3>&1 1>&2 2>&3)
  if [ $pass == '123' ];then
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '欢迎开发人员登录' 10 60
  else
    whiptail --title "曾老湿跳板机-$ip_addr" --msgbox '你丫不是开发人员，滚' 10 60
  fi
fi
## 3.返回值
输出结果，可以保存到变量中，注意：加上 3>&1 1>&2 2>&3
$?

```

### 菜单栏

```bash
## 1.语法
whiptail --title "<标题>" --menu "<信息>" <高度> <宽度> <显示行数> <输出内容> <菜单信息>
## 2.实践
host=$(whiptail --title "曾老湿跳板机-$ip_addr" --menu '请从下列主机中选择一个连接' 20 60 12
\
"1" "lb01" \
"2" "lb02" \
"3" "web01" \
"4" "web02" \
"5" "web03" \
"6" "nfs" \
"7" "backup" \
"8" "db01" \
"9" "db02" \
"10" "db03" \
"11" "zabbix" \
"12" "m01" 3>&1 1>&2 2>&3)

lb01="10.0.0.5"
lb02="10.0.0.6"
web01="10.0.0.7"
web02="10.0.0.8"
web03="10.0.0.9"
nfs="10.0.0.31"
backup="10.0.0.41"
db01="10.0.0.51"
db02="10.0.0.52"
db03="10.0.0.53"
zabbix="10.0.0.71"
m01="10.0.0.61"
host=$(whiptail --title "曾老湿跳板机-$ip_addr" --menu '请从下列主机中选择一个连接' 20 60 12
\
"lb01" "$lb01" \
"lb02" "$lb02" \
"web01" "$web01" \
"web02" "$web02" \
"web03" "$web03" \
"nfs" "$nfs" \
"backup" "$backup" \
"db01" "$db01" \
"db02" "$db02" \
"db03" "$db03" \
"zabbix" "$zabbix" \
"m01" "$m01" 3>&1 1>&2 2>&3)
case $host in
  lb01)
    ssh $lb01
    ;;
  lb02)
    ssh $lb02
esac
## 3.返回值
输出结果，可以保存到变量中，注意：加上 3>&1 1>&2 2>&3
$?
```

### 单选框

```bash
## 1.语法
whiptail --title "<标题>" --radiolist "<信息>" <高度> <宽度> <显示行数> <输出内容> <菜单信息>
<开关>
## 2.实践
action=$(whiptail --title "请选择" --radiolist "在下面选择一项内容，进行操作" 20 60 3 \
"connect" "远程连接" OFF \
"send" "发送文件" ON \
"game" "玩小游戏" OFF 3>&1 1>&2 2>&3)
echo $action
## 3.返回值
输出结果，可以保存到变量中，注意：加上 3>&1 1>&2 2>&3
$?

```

### 复选框

```bash
## 1.语法
whiptail --title "<标题>" --checklist "<信息>" <高度> <宽度> <显示行数> <输出内容> <菜单信息>
<开关>
## 2.实践
host=$(whiptail --title "请选择" --checklist "在下面选择一项内容，进行操作" 20 60 3 \
$lb01 检测lb01内存信息 OFF \
$lb02 lb02 ON \
$web01 web01 OFF \
$web02 web02 OFF 3>&1 1>&2 2>&3)
## 3.返回值
输出结果，可以保存到变量中，注意：加上 3>&1 1>&2 2>&3
$?
```

### 进度条

```bash
whiptail --title "<标题>" --gauge "<信息>" <高度> <宽度> <起始值>
{
for ((i = 0 ; i <= 100 ; i+=20)); do
  sleep 1
  echo $i
  done
} | whiptail --gauge "等一下子，正在安装" 6 60 0

```

