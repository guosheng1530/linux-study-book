# 条件表达式

## 条件表达式介绍

条件表达式，我们非常的常用，可以说，任何编程语言，都离不开条件表达式，但是每种变成语言的写法都不太一 样，在shell中，有一种独特的写法。

### 条件测试语句

```bash
test：条件测试
[]：条件测试（语法：中括号两边一定要有空格）例：[ -f /etc/passwd ] 错误写法： [-f /etc/passwd]
[[]]：支持正则（语法：中括号两边一定要有空格）
```

### 文件判断

```bash
-f：file 判断普通文件是否存在，如果存在则为真，如果不存在则为假
-d：directory 判断目录是否存在，如果存在则为真，如果不存在则为假
-e：exists 判断是否存在，如果存在则为真，如果不存在则为假
-r：read 先判断文件是否存在，如果存在再判断是否有读权限，如果存在并且有读权限则为真，否则为假（root用
户永远有读权限）
-w：write 先判断文件是否存在，如果存在再判断是否有写权限，如果存在并且有写权限则为真，否则为假（root用
户永远有写权限）
-x：exec 先判断文件是否存在，如果存在再判断是否有执行权限，如果存在并且有执行权限则为真，否则为假
-s：size 先判断文件是否存在，如果存在再判断文件大小是否为0，如果是0则为假，如果大于0则为真（空文件为
假，非空文件为真）
-L：link 先判断文件是否存在，如果存在再判断文件是否为软连接文件，如果是则为真，否则为假
-nt：newer than 判断文件是否较新，如果是则为真，否则为假
# [ simple_ip_host.sh -nt 01_position.sh ]
-ot：older than 判断文件是否较旧，如果是则为真，否则为假
# [ simple_ip_host.sh -ot 01_position.sh ]
## 做判断
[ -f /etc/zls.txt ] && echo '文件已存在' || echo '文件不存在'
[ -f /etc/passwd ] && {
	echo '文件已存在'
} || {
	echo '文件不存在'
	touch /etc/zls.txt
}

```

## 字符串条件表达式

注意：大写的注意，在shell脚本中所有变量的调用，请一定加上双引号，尤其是和字符串相关的。

```bash
-n：not null 非空则成立
# name=zls
# [ -n "$name" ]
# age=
# [ -n "$age" ]

-z：null 空则成立
"str1" = "str2"
"str1" != "str2"
# name1=zls
# name2=cls
# [ "$name1" = "$name2" ]
# name2=zls
# [ "$name1" = "$name2" ]
# [ "$name1" = "$name2" ]
# [ "$name1" != "$name2" ]
```

### 整数表达式

```bash
-eq：equal 等于
-ne：not equal 不等于
-gt：greater than 大于
-ge：greater than or equal 大于等于
-lt：less than 小于
-le：less than or equal 小于等于
=
!=
>
>=
<
<=

```

### 两个中括号的成员运算（正则表达式）

```bash
#!/bin/bash
# File Name: __16_exprestion.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-08 10:39__
[ 1 = 1 ] && echo ok || echo not ok
[ 1 -eq 1 ] && echo ok || echo not ok
[ 1 -ge 1 ] && echo ok || echo not ok
[ 2 > 1 ] && echo ok || echo not ok
name=zls996
[[ "$name" =~ 'z' ]] && echo '在' || echo '不在'
[[ "$name" =~ [0-9] ]] && echo '有' || echo '没有'


#优化计算器
#!/bin/bash
# File Name: __14_cal.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-08 08:34__
num1=$1
num2=$2
#判断是否传递了2个参数
[ $# -ne 2 ] && {
	echo '传递两个参数'
	exit 1
}
#判断是否传递了2个数字
expr $num1 + $num2 &>/dev/null
[ $? -ne 0 ] && {
	echo '传递两个数字'
	exit 2
}
------------------------------------------#一 -------------------------------------------------------
#定义数据类型
float_int="^[-0-9]+$|^[-0-9]+\.[0-9]+$"

if [[ $num1 =~ $float_int && $num2 =~ $float_int ]];then
awk "BEGIN{print $num1+$num2}"
awk "BEGIN{print $num1-$num2}"
awk "BEGIN{print $num1*$num2}"
awk "BEGIN{print $num1/$num2}"
else
echo '传递两个整数或者浮点数'
fi


------------------------------------------#二 -------------------------------------------------------
float="^[-0-9]+\.[0-9]+$"
int="^[-0-9]+$"
if [[ $num1 =~ $float || $num1 =~ $int && $num2 =~ $float || $num2 =~ $int ]];then
awk "BEGIN{print $num1+$num2}"
awk "BEGIN{print $num1-$num2}"
awk "BEGIN{print $num1*$num2}"
awk "BEGIN{print $num1/$num2}"
else
echo '传递两个整数或者浮点数'
fi

[ 条件1 -a 条件2 ] 两个条件都满足
[[ 条件1 && 条件2 ]] 两个条件都满足
[ 条件1 -o 条件2 ] 两个条件满足一个即可
[[ 条件1 || 条件2 ]] 两个条件满足一个即可
```

## 企业面试题

### 面试题1

命令行中输入一个数字，如果数字是1，则输出1，如果是2则输出2，既不是1也不是2则显示脚本使用方法，并退出 程序

```bash
0 ✓ 11:36:53 root@m01,172.16.1.61:/scripts # vim 17_interview.sh
#!/bin/bash
# File Name: __17_interview.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-08 11:32__
[ $# -eq 1 ] || {
	echo "Usage: $0 {1|2}"
	exit 1
}


[ $1 -eq 1 -o $1 -eq 2 ] && [ $1 -ne 1 -a $1 -ne 2 ] 
[ $1 -eq 1 -o $1 -eq 2 ] && echo "$1" || echo "Usage: $0 {1|2}"
[ $1 -ne 1 -a $1 -ne 2 ] && echo "Usage: $0 {1|2}" || echo "$1"
```

###面试题2 

使用read进行传参，实现两个整数比较大小，并将大的数字打印到屏幕上。

```bash
#!/bin/bash
# File Name: __18_interview.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-08 11:46__
read -p 'Pls Input Two Numbers: ' num1 num2
[ $num1 -gt $num2 ] && echo $num1 || echo $num2
#!/bin/bash
# File Name: __18_interview.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-08 11:46__
read -p 'Pls Input Two Numbers: ' num1 num2
#[ $num1 -gt $num2 ] && echo $num1 || echo $num2
[[ $num1>$num2 ]] && echo $num1 || echo $num2
```

###作业

 1.写一个登录框（必做）

```bash
#1.用户登录界面
用户名：
密码：
判断：
    1）用户是否存在
    2）如果存在，密码是否正确
    3）如果存在并且密码正确，登录成功
    4）如果用户不存在，进入注册界面
    5）注册界面：
        注册名：
        注册密码：
        确认密码：
    6）注册完成后再返回登录页面
```

```bash
#!/bin/bash

read -p '请输入用户名: ' user_name1
grep -w  "${user_name1}" /root/login.txt &>/dev/null
if [ $? -eq 0 ];then
    read -p '请输入密码: ' login_pass1
  pass=$(grep "${user_name1}" /root/login.txt|awk '{print $2}')
    if [ $pass = $login_pass1 ];then
        echo '登陆成功'
    else
       echo '密码错误' && read -p '请输入正确密码: ' login_pass0
          if [ $pass = $login_pass0 ];then
            echo '登陆成功'
          else
            echo '登陆失败'
          fi
    fi
else
    echo '该用户尚未注册' && read -p '请问是否注册 yes/no: ' key
    if [ $key = yes ];then
    read -p '请输入注册用户名: ' user_name2
    grep -w  "${user_name2}" /root/login.txt &>/dev/null
         if [ $? -ne 0 ];then
            read -p '请输入注册密码:' login_pass2 && read -p '请确认注册密码:' login_pass3
               if [ $login_pass2 = $login_pass3 ];then
                  echo ${user_name2} ${login_pass2}>> /root/login.txt
                  read -p '请输入用户名: ' user_name1 && read -p '请输入密码: ' login_pass2 
                     if [$pass = $login_pass2 ];then
                         echo '登陆成功'
                     else
                         echo '登陆失败'
                     fi
               else
                   echo '注册失败'
               fi
         else 
             echo '该用户已存在，注册失败.'
         fi
     else
         exit 1
     fi
fi
```

```bash
#!/bin/bash
# File Name: __login.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-09 13:42__
data_file="/scripts/user_data.txt"
[ ! -f $data_file ] && {
	touch $data_file
}
echo -e "\n------ 登录界面 ------"
read -p '用户名：' user_name
read -p '密码：' user_pass
[ ${#user_name} -eq 0 -o ${#user_pass} -eq 0 ] && {
	echo -e "\e[5;31m 用户名和密码不能为空\e[0m "
	exit 3
}
awk '{print $1}' $data_file|grep -w "$user_name" &>/dev/null
[ $? -eq 0 ] && {
	pass=`grep -w "$user_name $user_pass" user_data.txt |awk '{print $2}'`
	[ ${#pass} -ne 0 ] && {
	echo "登录成功"
	} || {
	echo -e "\e[5;31mError:\e[0m 密码错误"
	exit 2
	}
} || {
	echo -e "\n------ 注册界面 ------"
	read -p "输入注册用户名：" register_name
	read -p "输入注册用户密码：" register_pass1
	read -p "输入确认用户密码：" register_pass2
	[ ${#register_name} -eq 0 -o ${#register_pass1} -eq 0 -o ${#register_pass2} -eq 0 ]
&& {
	echo "用户名和密码不能为空"
	exit 3
	}
	awk '{print $1}' $data_file|grep -w "$register_name" &>/dev/null
	[ $? -eq 0 ] && {
		echo -e "\e[1;31mError:\e[0m $register_name 已注册"
		exit 1
	} || {
		[ $register_pass1 == $register_pass2 ] && {
			echo "$register_name $register_pass1" >> $data_file
			echo -e "用户\e[5;32m [$register_name] \e[0m 注册成功"
			echo -e "\n------ 登录界面 ------"
			read -p '用户名：' user_name
			read -p '密码：' user_pass
			[ ${#user_name} -eq 0 -o ${#user_pass} -eq 0 ] && {
				echo "用户名和密码不能为空"
				exit 3
			}
			awk '{print $1}' $data_file|grep -w "$register_name" &>/dev/null
			[ $? -eq 0 ] && {
				pass=`grep -w "$user_name $user_pass" user_data.txt |awk '{print $2}'`
				[ ${#pass} -ne 0 ] && {
					echo "登录成功"
				} || {
					echo "密码错误"
					exit 2
				}
			}
		} || {
			echo "两次密码不一致"
			echo -e "\n------ 重新输入密码 ------"
			read -p "输入注册用户密码：" register_pass1
			read -p "输入确认用户密码：" register_pass2
			[ ${#register_pass1} -eq 0 -o ${#register_pass2} -eq 0 ] && {
				echo "密码不能为空"
				exit 3
			}
			[ $register_pass1 == $register_pass2 ] && {
				echo "$register_name $register_pass1" >> $data_file
				echo "$register_name 注册成功"
				echo -e "\n------ 登录界面 ------"
				read -p '用户名：' user_name
				read -p '密码：' user_pass
				awk '{print $1}' $data_file|grep -w "$register_name" &>/dev/null
				[ $? -eq 0 ] && {
					pass=`grep -w "$user_name $user_pass" user_data.txt |awk '{print $2}'`
					[ ${#pass} -ne 0 ] && {
						echo "登录成功"
					} || {
						echo "密码错误"
						exit 2
					}
				}
			} || {
				echo "两次输入密码不一致，再见"
				exit
			}
		}
	}
}
```



2.多选题（选做）

```bash
请选择你心仪对象的条件：
A: 女 B：身材好 C：有钱 D：脸蛋好
请输入对象条件：A
你选择的对象条件是 ： 脸蛋好 身材好
```

```bash
#!/biin/bash

cat <<EOF

请选择心仪对象的条件（）

A.女 B.男 C.长相好 D.有钱 E.身材好

EOF

choice_array=("女" "男" "长相好" "有钱" "身材好")
read -p '请输入心仪对象条件：' your_choice
text=`echo $your_choice|sed 's#.#&\ #g'|tr ',./、\\' ' ' 2>/dev/null`
echo -e "\n--- 你选择的条件是 ---"
for choice in $text;do
  A=0
  B=1
  C=2
  D=3
  E=4
  [[ "ABCDE" =~ $choice ]] && {
      echo ${choice_array[$choice]}
  } || {
     echo "请输入A-E选项"
  }
done  
```

