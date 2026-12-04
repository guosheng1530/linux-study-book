# shell编程-入门

## Shell脚本的规范

- 目录统一 
- Shell脚本要以.sh结尾
- 脚本开头要有解释器

```bash
#!/bin/bash
```

- 脚本中要有作者的信息

```bash
#!/bin/bash
# Author: __DriverZeng__
# Date: __2021-09-06__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# Name: __这个脚本是干什么的__
```

- 脚本必须要加注释（开发规范、运维规范） 
- 脚本中尽量使用引文，不要用中文和拼音 
- 成对的符号和语句一次性书写完

```bash
if [ ];then
fi
''
()
{}
```

###vim的模板

```bash
# 1.编辑模板
[root@m01 ~]# vim /usr/share/vim/vimfiles/template.zls
#!/bin/bash
# Author: __DriverZeng__
# Date: __2021-09-06__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# Name: __这个脚本是干什么的__
# 2.修改vim环境变量文件
[root@m01 ~]# vim /etc/vimrc
autocmd BufNewFile *.sh 0r /usr/share/vim/vimfiles/template.zls
```

### 自定义vimscript函数

```bash
[root@m01 ~]# vim ~/.vimrc

autocmd bufNewFile *.py,*.sh,*.java exec ":call SetTitle()"
func SetTitle()
	if expand("%:e") == 'sh'
        call setline(1, "#!/bin/bash")
        call setline(2, "")
        call setline(3, "# File Name: __".expand("%") . "__")
        call setline(4, "# Version: __v1.1__ ")
        call setline(5, "# Author: __DriverZeng__ ")
        call setline(6, "# Mail: __133411023@qq.com__ ")
        call setline(7, "# Blog: __https://blog.driverzeng.com__ ")
        call setline(8, "# DateTime: __".expand(strftime("%Y-%m-%d %H:%M")) . "__")
	endif
endfunc

```

## 脚本的执行方式

```bash
[root@m01 ~]# vim zls_test.sh

#!/bin/bash
# File Name: __zls_test.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-06 09:55__
echo 'hello world'

[root@m01 ~]# sh zls_test.sh
hello world
[root@m01 ~]# bash zls_test.sh
hello world

# 必须要有执行权限
[root@m01 ~]# ./zls_test.sh
-bash: ./zls_test.sh: Permission denied
[root@m01 ~]# /root/zls_test.sh
-bash: /root/zls_test.sh: Permission denied
[root@m01 ~]# chmod +x zls_test.sh
[root@m01 ~]# ./zls_test.sh
hello world
[root@m01 ~]# /root/zls_test.sh
hello world

## 脚本的引用
[root@m01 ~]# source zls_test.sh
[root@m01 ~]# . zls_test.sh

```

## 什么是变量

变量即变化的量，核心是“变”与“量”二字，变即变化，量即衡量状态。 

量:是记录现实世界当中的某种状态 变:指的是记录的状态是可以发生变化的

## 为什么要使用变量

存,永远不是目的。 目的是为了,取 
让计算机以后在使用的时候，可以取出来。

```bash
变量名=变量值

变量名：相当于一个门牌号，便于取出变量值，是访问到值的唯一方式
=：赋值符号
变量值：用来表示状态
```

## 变量定义的规范

定义变量的语法：

- 变量名 ：相当于一个门牌号，便于取出变量值，是访问到值的唯一方式
- 赋值变量 ：将值的内存地址，绑定给变量名
- 变量值 ：用来表示状态

变量的使用规则 ：先定义，再通过变量名去引用

![image-20210906172400975](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210906172402473-1156729091.png)

**大前提：**变量名的命名应该能够反映出值记录的状态。 
变量是用来访问变量值的，所以变量名应该遵循一定规范，来方便我们标识存到内存中值的功能。

```bash
1.不能以数字开头
2.英文字母、数字、下划线任意组合（严格区分大小写）
3.不能以命令名定义变量名
```

### 推荐方式

```bash
#1.下划线_纯小写
age_of_oldboy=18
echo $age_of_oldboy
#2.驼峰体
AgeOfOldboy=18
echo $AgeOfOldboy
3.不好的方式
1）变量名为中文、拼音
2）变量名过长
3）变量名词不达意

```

### 环境变量

```bash
# 查看方式
env
declare     系统中的函数变量
export
# 重点记住
LANG    字符集 en_US.UTF-8 英文         zh_CN.UTF-8 中文
PATH    命令的环境变量
PS1     命令提示符的变量
UID
HOSTNAME  主机名
# 了解历史相关变量
HISTSIZE    HISTSIZE=5  表示只显示最新的5条历史命令
HISTFILESIZE
HISTFILE
TMOUT   连接超时时间    TMOUT=5   表示超过5秒后断开连接    #临时生效
#永久生效： vim /etc/profile  最末尾添加   export TMOUT=60
HISTCONTROL: export HISTCONTROL=ignorespace # 离职专用变量
[root@m01 ~]# 空格 命令                                    #历史命令不会记录
PROMPT_COMMAND # 跳板
PROMPT_COMMAND='date +%F'    显示时间
PROMPT_COMMAND='history 1 >> /tmp/action.log'  记录历史命令，可做日志审计
```

## 脚本中的变量

### 普通变量

在脚本中定义的变量，局部变量，只在脚本中生效

```bash
#1.变量调用注意使用{}分割
[root@m01 ~]# vim test.sh
DATE=$(data %F-%T)
IP=$(ifconfig eth0|awk 'NR==2{print $2}')

mkdir $DATE_$IP_$HOSTNAME            #错误写法
mkdir ${DATE}_${IP}_${HOSTNAME}      #正确
#2.系统环境变量（全局变量）
/etc/profile
/etc/bashrc
~/.bashrc
~/.bashrc_profile
/etc/profile.d/*.sh
#3.加载顺序
/etc/profile.d/*.sh 加载成功
/etc/profile加载成功
/etc/bashrc加载成功
~/.bashrc加载成功
#4.su加-和不加-的区别
[root@m01 ~]# su zls
/etc/profile.d/*.sh 加载成功
/etc/bashrc加载成功
[root@m01 ~]# su - zls
/etc/profile.d/*.sh 加载成功
/etc/profile加载成功
/etc/bashrc加载成功

```

### 特殊变量

匹配脚本参数，服务状态，特殊替换（重点） 
**应用场景：** 
	1.提高书写脚本及脚本执行效率 
	2.判断服务状态、脚本参数、删除、替换

#### 特殊变量-位置变量

| 变量符号 | 含义                                                | 应用场景                                                  |
| -------- | --------------------------------------------------- | --------------------------------------------------------- |
| $0       | 执行脚本的名字                                      | 在脚本执行出错时，给执行脚本的用户提示，该脚 本的使用帮助 |
| $N       | N是阿拉伯数字，脚本执行后面传递的参数， $1-$9 ${10} | 需要接收参数的脚本                                        |
| $#       | 统计传递参数的个数                                  | 控制传递参数的个数                                        |
| $*       | 获取所有传递的参数                                  | 不确定用户会传递几个参数的时候，那么就用$*全 部取出       |
| $@       | 获取所有传递的参数                                  | 不确定用户会传递几个参数的时候，那么就用$@ 全部取出       |



```BASH
#创建一个脚本存放目录
[root@m01 ~]# mkdir /scripts

#1.位置变量$0
$0：如果脚本执行失败，应该输出，告诉使用者，该脚本如何使用
[root@m01 scripts]# vim 01_position.sh
echo $0
[root@m01 scripts]# sh 01_position.sh
01_position.sh
[root@m01 scripts]# sh /scripts/01_position.sh
/scripts/01_position.sh

# 2.位置变量$n n代表是阿拉伯数字
$1 $2 $3 $4 $n ...
脚本后面需要传递的第N个参数
1）传递的参数默认以空格为分隔符
2）如果用引号引起来，引号中为一个参数
3）参数传递多了，多余的不显示，不会报错
4）参数传递少了，只显示传递的参数，不会报错
[root@m01 scripts]# vim test.sh
#传递一个1-100的数字
expr $1 + 2 &>/dev/null
if [$? -eq 0];then
	echo $1
else
	echo '报错: $0 后面接数字'
fi


# 3.位置变量    $# ：统计位置参数的个数
[root@m01 scripts]# vim 04_position.sh
#!/bin/bash
echo $0
echo $1
echo $2
echo $#
[root@m01 scripts]# sh 04_position.sh
04_position.sh
[root@m01 scripts]# sh 04_position.sh zls
04_position.sh
zls
[root@m01 scripts]# sh 04_position.sh zls cls
04_position.sh
zls
cls
[root@m01 scripts]# sh 04_position.sh zls cls wls
04_position.sh
zls
cls
[root@m01 scripts]# sh 04_position.sh "zls cls wls"
04_position.sh
zls cls wls

# 4.位置变量$*
获取脚本传递的所有参数
# 5.位置变量$@
获取脚本传递的所有参数
echo "脚本名:$0"
echo "第一个参数:$1"
echo "第二个参数:$2"
echo "\$\#:$#"
echo "\$\*:$*"
echo "\$\@:$@"
[root@m01 scripts]# sh 05_position.sh zls cls wls zhang3 li4
脚本名:05_position.sh
第一个参数:zls
第二个参数:cls
$#:5
$*:zls cls wls zhang3 li4
$@:zls cls wls zhang3 li4
## $* 和 $@区别
[root@m01 scripts]# vim 05_position.sh 
echo '$*输出的内容'
for n in "$*";do
	echo "$n"
done

echo '$@输出的内容'
for n in "$@";do
	echo "$n"
done

[root@m01 scripts]# sh 05_position.sh zls cls wls
$*输出内容
zls cls wls
$@输出内容
zls
cls
wls
$* 会把所有参数看做一个整体
$@ 会把所有参数分别当成一个整体
```

#### 特殊变量-状态变量

| 变量符号 | 含义                           | 应用场景                                       |
| -------- | ------------------------------ | ---------------------------------------------- |
| $?       | 获得上一条命令的状态（返回值） | 判断上一条命令是否执行成功                     |
| $$       | 当前执行脚本的PID              | 方便杀掉脚本                                   |
| $!       | 上一个脚本的pid                | 套娃使用                                       |
| $_       | 类似于 ESC + .                 | 获取上一个命令或脚本的最后一个参数（空格分隔） |



```BASH
#1.状态变量-$?
返回上一条命令的执行结果（返回值）
ping -c 1 -W 0.1 -i 0.1 $1 &>/dev/null
if [ $? -eq 0 ];then
echo '通'
else
echo '不通'
fi
注意：并不是所有命令执行成功，返回值都是0
在写脚本的时候，一定要先测试命令结果，在写入脚本中
#2.状态变量-$$
表示该执行脚本的pid
echo $$ > /var/run/status_sh.pid
sleep 100
#3.状态变量-$!
上一个脚本的pid
#4.状态变量-$_
类似于ESC + .

```

#### 特殊变量-变量的子串

**一般子串**

| 变量符号                   | 含义                                         | 应用场景                      |
| -------------------------- | -------------------------------------------- | ----------------------------- |
| ${variables}               | 调用变量                                     | 个人建议，所有变量都这 么调用 |
| ${#variables}              | 获取变量的长度                               | 控制传递变量的长度            |
| ${variables:offset}        | 截取字符串，指定字符下标，字符串下 标从0开始 | 待定                          |
| ${variables:offset:length} | 截取字符串的同时规定，截取多长               | 待定                          |

**替换子串**

| 变量符号             | 含义                                 | 应用场景                      |
| -------------------- | ------------------------------------ | ----------------------------- |
| ${variables#string}  | 从变量左边开始删除匹配到最短的string | 对特殊分隔符的字符串进 行截取 |
| ${variables##string} | 从变量左边开始删除匹配到最长的string | 对特殊分隔符的字符串进 行截取 |

**删除子串**

| 变量符号             | 含义                                         | 应用场景                      |
| -------------------- | -------------------------------------------- | ----------------------------- |
| ${variables#string}  | 从变量**左边**开始删除匹配到**最短**的string | 对特殊分隔符的字符串进 行截取 |
| ${variables##string} | 从变量**左边**开始删除匹配到**最长**的string | 对特殊分隔符的字符串进 行截取 |
| ${variables%string}  | 从变量**右边**开始删除匹配到**最短**的string | 对特殊分隔符的字符串进 行截取 |
| ${variables%%string} | 从变量**右边**开始删除匹配到**最长**的string | 对特殊分隔符的字符串进 行截取 |

```BASH
#1.变量的子串-${var}
正经调用变量
#2.变量的子串-${#var}
求出变量的长度
name=$1
echo $name
echo ${#name}
#3.变量的子串-${var:number}
截取第number个字符到结束
注意：字符串下标从0开始
# 4.变量的子串-${var:number:length}
截取第number个字符，总共截取出来多少个字符
# 5.变量的替换 变量的子串-${var/要替换的内容/替换成什么} (只能替换第一个匹配到的)
# 6.变量的替换 变量的子串-${var//要替换的内容/替换成什么} （替换所有匹配到的内容）
name=$1
echo ${name}
echo ${name/a/w}
echo ${name//a/w}
[root@m01 scripts]# sh 09_substring.sh "zls hen shuai ye chao chang"
zls hen shuai ye chao chang
zls hen shuwi ye chao chang
zls hen shuwi ye chwo chwng
# 7.变量的删除 变量的子串-${var#string}
从变量左边开头，删除最短匹配word的子串
# 8.变量的删除 变量的子串-${var##string}
从变量左边开头，删除最长匹配word的子串
# 9.变量的删除 变量的子串-${var%string}
从变量右边开头，删除最短匹配word的子串
${filename%/*}
# 10.变量的删除 变量的子串-${var%%string}
从变量右边开头，删除最长匹配word的子串
${filename%%/*}

```

### 扩展变量

给变量设置默认值

```bash
#1.变量默认值 ${variable:-string}
如果该变量没有被赋值，或者值为空，则使用string来代替他的默认值
[root@m01 scripts]# echo $name
[root@m01 scripts]# echo ${mode:-0644}
0644
[root@m01 scripts]# mode=0755
[root@m01 scripts]# echo ${mode:-0644}
0755
#2.变量默认值 ${variable:=string}
如果该变量没有被赋值，或者值为空，则使用string来代替他的默认值，并且将string的值赋值给变量
[root@m01 scripts]# echo $name
[root@m01 scripts]# echo ${name:=0755}
0755
[root@m01 scripts]# echo $name
0755
#3.变量默认值 ${variable:?string}
如果变量没有被赋值或者值为空，则输出一个报错信息，否则输出变量内容
[root@m01 scripts]# echo $owner
[root@m01 scripts]# echo ${owner:?command not found}
-bash: owner: command not found
[root@m01 scripts]# echo $?
1
[root@m01 scripts]# owner=root
[root@m01 scripts]# echo ${owner:?command not found}
root
#4.变量默认值 ${variable:+string}
如果变量没有被赋值或者值为空，则什么都不做，否则使用string替换变量内容
[root@m01 scripts]# echo $group
[root@m01 scripts]# echo ${group:+zls}
[root@m01 scripts]# group=www
[root@m01 scripts]# echo $group
www
[root@m01 scripts]# echo ${group:+zls}
zls

```

## 变量的赋值

- 直接赋值：简单粗暴 name=zls 
- 间接赋值：我们将一个命令执行的结果赋值给一个变量，例：IP=ifconfig eth0|awk 'NR==2{print $2}' 
- 交互赋值：我们需要跟脚本进行交互，例：read 
- 传参赋值：执行脚本的时候，将需要传递的变量值，写在脚本的后面 $1 $2 $3

### 交互赋值

```bash
read [option] variables
选项 变量名字
-p：提示信息
-s：不显示输入内容
-a：将所有的变量放入数组中
-t：设置超时时间（单位 秒）
[root@m01 scripts]# cat 13_read.sh
#!/bin/bash
# File Name: __13_read.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-07 10:03__
read -s -p "passwd: " pass
echo -e '\n'

read -s -p "new passwd: " new_pass
echo -e '\n'

if [ $pass == $new_pass ];then
	echo 'successful'
else
	echo '密码不一致'
fi

read -p "passwd: " pass1 pass2 pass3
echo $pass1
echo $pass2
echo $pass3



#!/bin/bash
# File Name: __13_read.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-07 10:03__

array=(zls cls wls tz)
echo ${array[@]}
echo ${array[2]}

read -p "passwd: " -a pass
echo ${pass[*]}
echo ${pass[0]}
echo ${pass[1]}
echo ${pass[2]}
echo ${pass[3]}

```

### shell中的数据类型

- 字符串 
  - 使用单引号引起来的都是字符串 	

- 整型
  - 只要是数字都是整型

- 数组

```bash
# 定义阶段
变量名=(str1 str2 str3)
# 调用
${变量名[*]} ## 取出全部
${变量名[下标]} ## 取单个
```

- 布尔
  - True
  - False

### 企业面试题

企业面试题 **I am oldboy linux's teacher driverzeng,welcome to our trainning.** 请打印出这句话中，单词大于6的单 词并显示长度数。

```bash
#!/bin/bash
# File Name: __12_mianshiti.sh__
# Version: __v1.1__
# Author: __DriverZeng__
# Mail: __133411023@qq.com__
# Blog: __https://blog.driverzeng.com__
# DateTime: __2021-09-07 09:14__
text="I am oldboy linux's teacher driverzeng,welcome to our trainning."

for word in ${text//[,|.]/ };do
if [ ${#word} -gt 6 ];then
echo "单词：${word}"
echo "长度：${#word}"
echo "----------------"
fi
done

#直接输入这句话，用awk直接截取
echo "I am oldboy linux's teacher driverzeng,welcome to our trainning."|awk -F '[ ,.]' '{for(i=1;i<=NF;i++) if(length($i) >6) print "单词："$i,"长度：" length($i)}'


##################################任意一段话都可找出字符大于6的单词#################################
# vim test3.sh

#!/bin/bash
read -p "请输入任意一段话： " language
for word in ${language//[,|.]/ };do               #将一段话中的逗号句号替换为空格
if [ ${#word} -gt 6 ];then
echo "单词：${word}"
echo "单词：${#word}"
echo "------------"
fi
done
```

###更改主机名和IP的脚本

```bash
[root@sb01 scripts]# vim set_hostname_ipaddress.sh

#!/bin/bash

# File Name: __set_hostname_ipaddress.sh__
# Version: __v1.1__ 
# Author: __DriverZeng__ 
# Mail: __133411023@qq.com__ 
# Blog: __https://blog.driverzeng.com__ 
# DateTime: __2021-09-07 10:52__

old_ip=$(ifconfig|awk 'NR==2{print $2}')
network_conf=/etc/sysconfig/network-scripts/ifcfg-eth

#1.接收用户传递的主机名
read -p 'please input a hostname: ' host_name
#2.接收用户传递的IP的主机位
read -p 'please input a ip host bit: ' host_bit
# 3.修改主机名
hostnamectl set-hostname ${host_name}
# 4.修改IP地址
sed -i "s#${old_ip}#${old_ip/${old_ip##*.}/${host_bit}}#g" ${network_conf}0
sed -i "s#${old_ip:+172.16.1.${old_ip##*.}}#${old_ip:+172.16.1.${host_bit}}#g" ${network_conf}1
# 5.重启网卡
systemctl restart network
```

```bash
[root@sb01 scripts]# vim set_hostname_ipaddress.sh

#!/bin/bash
#获取旧的IP
old_ip1=$(ifconfig eth0|awk 'NR==2{print $2}')
old_ip2=$(ifconfig eth1|awk 'NR==2{print $2}')

network_conf=/etc/sysconfig/network-scripts/ifcfg-eth

read -p 'please input a hostname: ' host_name
read -p 'please input a ip host bit: ' host_bit

# 1.修改主机名
hostnamectl set-hostname ${host_name}

# 2.修改IP地址
sed -i "s#${old_ip1}#${old_ip1/${old_ip1##*.}/${host_bit}}#g" ${network_conf}0
sed -i "s#${old_ip2}#${old_ip2/${old_ip2##*.}/${host_bit}}#g" ${network_conf}1

# 3.重启网卡
systemctl restart network
```



