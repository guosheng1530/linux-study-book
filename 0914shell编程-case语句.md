# shell编程-case语句

## case...esac语句

case ... esac 为多选择语句，与其他语言中的 switch ... case 语句类似，是一种多分枝选择结构，每个 case 分支用 右圆括号开始，用两个分号 ;; 表示 break，即执行结束，跳出整个 case ... esac 语句，esac（就是 case 反过来）作 为结束标记。

### 语法

```bash
case 变量 in
  action)
	command
	;;
  action)
	command
	;;
esac

例：
case $1 in
  start)
	start_rsync
    ;;
  stop)
	stop_rsync
	;;
  restart)
	restart_rsync
	;;
  *)
	echo "Usage: $0 {start|stop|restart}"
esac
```

### case练习

输入阿拉伯数字或者英文，输出中文大写数字

```bash
## if
num=$1
if [ $num == 1 -o $num == 'one' ];then
	echo '壹'
elif [ $num == 2 -o $num == 'two' ];then
	echo '贰'
elif [ $num == 3 -o $num == 'three' ];then
	echo '叁'
elif [ $num == 4 -o $num == 'four' ];then
	echo '肆'
elif [ $num == 5 -o $num == 'five' ];then
	echo '伍'
elif [ $num == 6 -o $num == 'six' ];then
	echo '陆'
elif [ $num == 7 -o $num == 'seven' ];then
	echo '柒'
elif [ $num == 8 -o $num == 'eight' ];then
	echo '捌'
elif [ $num == 9 -o $num == 'nine' ];then
	echo '玖'
elif [ $num == 10 -o $num == 'ten' ];then
	echo '拾'
else
	echo '请输入1-10的数字'
fi


## case
num=$1
case $num in
  1|one)
	echo '壹'
	;;
  2|two)
	echo '贰'
	;;
  3|three)
	echo '叁'
	;;
  4|four)
	echo '肆'
	;;
  5|five)
	echo '伍'
	;;
  6|six)
	echo '陆'
	;;
  7|seven)
	echo '柒'
	;;
  8|eight)
	echo '捌'
	;;
  9|nine)
	echo '玖'
	;;
  10|ten)
	echo '拾'
esac

## 接收多个参数
num=$*
for n in $num;do
  case $n in
	1|one)
	  echo '壹'
	  ;;
	2|two)
  	  echo '贰'
	  ;;
	3|three)
	  echo '叁'
	  ;;
	4|four)
	  echo '肆'
	  ;;
    5|five)
      echo '伍'
      ;;
    6|six)
      echo '陆'
      ;;
    7|seven)
      echo '柒'
      ;;
    8|eight)
      echo '捌'
      ;;
    9|nine)
      echo '玖'
      ;;
    10|ten)
      echo '拾'
      ;;
    *)
	  echo "Usage: $0 {1..10} or {one..ten}"
  esac
done
```

## Shell中加颜色

```bash
加颜色固定格式
\e[条件 \e[条件
\033[1;31m \033[0m
\e[1;31m \e[0m
1:字体选项
31m:字体颜色
0m:背景颜色

#代表字体的状态
0：关闭所有属性
1：表示加粗
4：下划线
5：闪烁
7: 反显
8: 消隐
# Nm表示字体颜色
30m：黑色
31m：红色
32m：绿色
33m：黄色
34m：蓝色
35m：紫色
36m：天蓝
37m：白色
 
4）背景颜色
40：黑底
41：红底
42：绿底
43：黄底
44：蓝底
45：紫底
46：天蓝
47：白底

# echo -e '\e[1;31m 红色的zls\e[0m'
# echo -e '\e[1;42;31m 绿底红色的zls\e[0m'
# echo -e '\e[1;5;42;31m 闪烁绿底红色的zls\e[0m'
```

###练习

####1

需求：根据菜单，输入水果名字或者菜单的编号，然后输出该水果的名称并且带上该水果的颜色

```bash
cat <<EOF
    1.apple
    2.pear
    3.banana
    4.cherry
    5.orange
    6.watermalon
    7.grapes
EOF

read -p "请输入水果名或菜单编号: " name
case $name in
  1|apple)
	echo -e '\e[1;31m apple \e[0m'
	;;
  2|pear)
	echo -e '\e[1;37m pear \e[0m'
	;;
  3|banana)
	echo -e "\e[1;33m banana \e[0m"
	;;
  4|cherry)
	echo -e "\e[1;31m cherry \e[0m"
	;;
  5|orange)
	echo -e "\e[1;42;33m orange \e[0m"
	;;
  6|watermalon)
	echo -e "\e[1;42;30m watermalon \e[0m"
	;;
  7|grapes)
	echo -e "\e[1;35m grapes \e[0m"
	;;
  *)
	echo "Usage: $0 看菜单"
esac

```

####2

用户可以输入任意字符串，根据菜单，给字符串加颜色

```bash
#!/bin/bash

cat <<EOF
    1.red
    2.green
    3.blue
    4.black
    5.purple
    6.yellow
    7.white
    8.lightblue
EOF

red="\e[1;31m"
green="\e[1;32m"
blue="\e[1;34m"
black="\e[1;30m"
purple="\e[1;35m"
yellow="\e[1;33m"
white="\e[1;37m"
ligthblue="\e[1;36m"
end="\e[0m"

read -p 'Please input string and color ' str color
case $color in
  1|red)
	echo -e "$red $str $end"
	;;
  2|green)
	echo -e "$green $str $end"
	;;
  3|blue)
	echo -e "$blue $str $end"
	;;
  4|black)
	echo -e "$black $str $end"
	;;
  5|purple)
	echo -e "$purple $str $end"
	;;
  6|yellow)
	echo -e "$yellow $str $end"
	;;
  7|white)
	echo -e "$white $str $end"
	;;
  8|lightblue)
	echo -e "$lightblue $str $end"
	;;
  *)
	echo "Usage: $0 没有该颜色"
esac
```

##简易版跳板机

```bash
跳板机菜单
下发公钥
判断是否通
ssh连接

```

```bash
#!/bin/bash

# File Name: __jump.sh__
# Version: __v1.1__ 
# Author: __DriverZeng__ 
# Mail: __464544265@qq.com__ 
# Blog: __https://blog.driverzeng.com__ 
# DateTime: __2021-09-14 16:05__
ssh_key(){
  name=$1
  if [ ! -f ~/.ssh/id_dsa ];then
    ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa &>/dev/null 2>&1
  fi
    ssh-copy-id -i ~/.ssh/id_dsa.pub $name -o StrictHostKeyChecking=no &>/dev/null
    ssh $name
}

ping_host (){
  name=$1
  ping -c 1 -w 1 $name &>/dev/null
  if [ $? -eq 1 ];then
    echo "$name 该主机不可达..."
  fi
}


lb01=10.0.0.5
lb02=10.0.0.6
web01=10.0.0.7
web02=10.0.0.8
web03=10.0.0.9
nfs=10.0.0.31
backup=10.0.0.41
db01=10.0.0.51
db02=10.0.0.52
db03=10.0.0.53
m01=10.0.0.61
zabbix=10.0.0.71
elk01=10.0.0.81
elk02=10.0.0.82
flage=true

while $flage; do
cat <<EOF
  +--------------------+—————————————————————+
  | 1.lb01 10.0.0.5    | 8.db01 10.0.0.53    |
  +--------------------+—————————————————————+
  | 2.lb02 10.0.0.6    | 9.db02 10.0.0.52    |
  +--------------------+—————————————————————+
  | 3.web01 10.0.0.7   | 10.db03 10.0.0.51   |
  +--------------------+—————————————————————+
  | 4.web02 10.0.0.8   | 11.m01 10.0.0.61    |
  +--------------------+—————————————————————+
  | 5.web03 10.0.0.9   | 12.zabbix 10.0.0.71 |
  +--------------------+—————————————————————+
  | 6.nfs 10.0.0.31    | 13.elk01 10.0.0.81  |
  +--------------------+—————————————————————+
  | 7.backup 10.0.0.41 | 14.elk02 10.0.0.82  |
  +--------------------+—————————————————————+
EOF
read -p '输入你需要连接的主机:' host
case $host in
  1|lb01)
    ping_host $lb01
    ssh_key $lb01 &>/dev/null
    ;;
  2|lb02)
    ssh_key $lb02
    ssh_key $lb02 &>/dev/null
    ;;
  3|web01)
    ping_host $web01
    ssh_key $web01 &>/dev/null
    ;;
  4|web02)
    ssh_key $web02
    ssh_key $web02 &>/dev/null
    ;;
  5|web03)
    ssh_key $web03
    ssh_key $web03 &>/dev/null
    ;;
  6|nfs)
    ssh_key $nfs
    ssh_key $nfs &>/dev/null
    ;;
  7|backup)
    ssh_key $backup
    ssh_key $backup &>/dev/null
    ;;
  8|db01)
    ssh_key $db01
    ssh_key $db01 &>/dev/null
    ;;
  9|db02)
    ssh_key $db02
    ssh_key $db02 &>/dev/null
    ;;
  10|db03)
    ssh_key $db03
    ssh_key $db03 &>/dev/null
    ;;
  11|m01)
    ssh_key $m01
    ssh_key $m01 &>/dev/null
    ;;
  12|zabbix)
    ssh_key $zabbix
    ssh_key $zabbix &>/dev/null
    ;;
  13|elk01)
    ssh_key $elk01
    ssh_key $elk01 &>/dev/null
    ;;
  14|elk02)
    ssh_key $elk02
    ssh_key $elk02 &>/dev/null
    ;;
  close)
    read -s -p '请输入退出密码:' key
    if [ $key -eq 1 ];then
    break 1
    fi
    ;;
  *)
    echo "Useage: $0 $host 不在该菜单内,请看清楚..."
esac
done

```

```bash
#!/bin/bash

ssh_key(){
  name=$1
  if [ ! -f ~/.ssh/id_dsa ];then
    ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa >/dev/null 2>&1
  fi
    ssh-copy-id -i ~/.ssh/id_dsa.pub $name -o StrictHostKeyChecking=no &>/dev/null
    ssh $name
}

ping_host (){
  name=$1
  ping -c 1 -w 1 $name &>/dev/null
  if [ $? -eq 1 ];then
    echo "$name 该主机不可达..."
  fi
}

lb01=10.0.0.5
lb02=10.0.0.6
web01=10.0.0.7
web02=10.0.0.8
web03=10.0.0.9
nfs=10.0.0.31
backup=10.0.0.41
db01=10.0.0.51
db02=10.0.0.52
db03=10.0.0.53
m01=10.0.0.61
zabbix=10.0.0.71
elk01=10.0.0.81
elk02=10.0.0.82

while true ;do
cat <<EOF
  +--------------------+—————————————————————+
  | 1.lb01 10.0.0.5    | 8.db01 10.0.0.53    |
  +--------------------+—————————————————————+
  | 2.lb02 10.0.0.6    | 9.db02 10.0.0.52    |
  +--------------------+—————————————————————+
  | 3.web01 10.0.0.7   | 10.db03 10.0.0.51   |
  +--------------------+—————————————————————+
  | 4.web02 10.0.0.8   | 11.m01 10.0.0.61    |
  +--------------------+—————————————————————+
  | 5.web03 10.0.0.9   | 12.zabbix 10.0.0.71 |
  +--------------------+—————————————————————+
  | 6.nfs 10.0.0.31    | 13.elk01 10.0.0.81  |
  +--------------------+—————————————————————+
  | 7.backup 10.0.0.41 | 14.elk02 10.0.0.82  |
  +--------------------+—————————————————————+
EOF
num=( 1 2 3 4 5 6 7 8 9 10 11 12 13 14 )
host=( lb01 lb02 web01 web02 web03 nfs backup db01 db02 db03 m01 zabbix elk01 elk02 )
read -p '输入你需要连接的主机:' string
case $string in
  $num|$host)
    ping_host $host
    ssh_key $host &>/dev/null
    ;;
  *)
    echo "Useage: $0 $host 不在该菜单内,请看清楚..."
do
```

```bash
#!/bin/bash

# File Name: __shell.sh__
# Version: __v1.1__ 
# Author: __wang__ 
# Mail: __3474046419@qq.com__ 
# Blog: __https://direqunimade.vip__ 
# DateTime: __2021-09-14 13:08__

. /etc/init.d/functions
year=`date +%y`  
month=`date +%m`  
day=`date +%d`  
hour=`date +%H`  
minute=`date +%M`  
second=`date +%S`  
lb01="172.16.1.5"
lb02="172.16.1.6"
web01="172.16.1.7"
web02="172.16.1.8"
mo1="172.16.1.61"
web03="172.16.1.9"
db01="172.16.1.51"
db02="172.16.1.52"
db03="172.16.1.53"
nfs="172.16.1.31"

passwd=1
name=$1  #未引用bian'lian
ssh_key(){
  ping -c 1 -W 0.1 -i 0.1 $1 &>/dev/null
  if [ $? -eq 0 ];then
    if [ ! -f ~/.ssh/id_dsa.pub ];then
      ssh-keygen -t dsa -f ~/.ssh/id_dsa  -P "" &>/dev/null
    fi
    #which sshpass &>/dev/null
    #if [ $? -ne 0 ];then
    #yum install -y sshpass &>/dev/null
    #fi
    sshpass -p $passwd ssh-copy-id -i ~/.ssh/id_dsa.pub $1 -o StrictHostKeyChecking=no &>/dev/null
  else
    action "$host 主机不可达..."  /bin/false
    return 1
  fi
}

ash(){
ssh_key $1
if [ $? -eq 0 ];then
  ssh $1 
fi
}

trap "" HUP INT TSTP
dan(){
cat <<EOF
        当前时间
20$year年$month月$day日$hour时$minute分$second秒
  选择你要连接的虚拟机
+=======================+
| 1. lb01     10.0.0.5  |
+=======================+
| 2. lb02     10.0.0.6  |
+=======================+
| 3. web01    10.0.0.7  |
+=======================+
| 4. web02    10.0.0.8  |
+=======================+
| 5. m01      10.0.0.61 |
+=======================+
| 6. web03    10.0.0.9  |
+=======================+
| 7. db01     10.0.0.51 |
+=======================+
| 8. db02     10.0.0.52 |
+=======================+
| 9. db03     10.0.0.53 |
+=======================+
| 10. nfs     10.0.0.31 |
+=======================+
| help|man 重新查看菜单 |
+=======================+
EOF
}

dan

while true;do
  read -p "选择你要连接的主机 or 编号: "  host
  case $host in
    1|lb01)
      ash $lb01
      ;;
    2|lb02)
      ash $lb02
      ;;
    3|web01)
      ash $web01
      ;;
    4|web02)
      ash $web02
      ;;
    5|m01)
      ash $mo1
      ;;
    6|web03)
      ash $web03
      ;;
    7|db01)
      ash $db01
      ;;
    8|db02)
      ash $db02
      ;;
    9|db03)
      ash "$db03"
      ;;
    10|nfs)
      ash "$nfs"
      ;;
    help|man)
      dan
      ;;
    cos)
      read -s -p "请输入密码" pass
      if [ $pass == 123 ];then
        exit 0
      else
        echo "密码错误"
      fi
      ;;
    *)
      echo "Uasge: $0 只能输入清单里的主机"
  esac
done
```

