# Linux三剑客

##三剑客——sed

### sed介绍

在sed中，我们核心的内容，主要分为四个部分： 

- 增 
- 删 
- 改 
- 查 
- 模式空间与保持空间

### sed执行流程

```bash
## 文件内容
1,zls,666
2,wls,777
3,cls,888
4,lls,999
```

sed -n '3p' test.txt 

1.sed读取文件是按行读取 
2.读取一行做一次判断 

- 判断是不是你想要的行（会将读取到的内容保存在内存中） 
  - 不是：判断是否加了-n选项，加-n取消默认输出，不加-n显示在命令行
  - 是：则执行后续动作 

3.动作处理完成后，输出指定内容 
4.即便是输出了内容，sed也会继续往后读，直到文件的最后一行

#### 参数

```bash
-n：取消默认输出
-r：支持扩展正则
-i：写入文件，-i.str

```

**注意：**当我们要使用 sed -i 选项时，一定要先，不加-i执行一次，然后再加-i.bak

#### 动作

```bash
p：print打印输出
,：从逗号前面的内容取到逗号后面的内容
~：1~np，隔n-1行读取文件
d：删除 == -n !p 3d == -n '3!p'
c：replace 整行替换
a：append 追加
i：insert 在前面插入
s：substitute 替换
g：global 全局
N：sed一次读两行内容，并保存到内存中
:label;循环体 ;t label  == for do;循环体;done
$:最后一行
```

### sed-查

```bash
p：print 打印，输出
# 查指定行内容
sed -n '3p' test.txt
sed '3p' test.txt
# 范围查询：第一行到第三行内容
sed -n '1,3p' test.txt
# 模糊查询：查询含有zls的行
sed -n '/zls/p' test.txt
sed -n '/zls/,/cls/p' test.txt
sed -nr '/zls|cls/p' test.txt
## 截取日志时间段
sed -nr '/08:26:25/,/10:55:58/p' blog.driverzeng.com_access.log
## 打印匹配到内容的后n行 grep 'zls' -A 2
sed -nr '/wls/,+2p' test.txt
cat -n /etc/passwd|sed -n '3,+5p'
## 隔1行读1行
cat -n /etc/passwd|sed -n '1~2p'
## 取反
sed -n '/root/p' /etc/passwd
sed -n '/root/!p' /etc/passwd

```

### sed-删

```bash
sed '$d' test.txt.xxx
```

### sed-增

```bash
## 往最后一行追加内容
sed -i '$a 10,lbz,999' test.txt.xxx
echo "10,lbz,999" >> test.txt.xxx
# 按照之前讲的sed流程，如果不加$会怎么样？
## 将含有zls字符串前界面插入内容
sed '/zls/i 0,tangzong,69' test.txt.xxx
## 将含有tangzong字符串的行替换指定内容
sed '/tangzong/c 0,yuzong,69' test.txt.xxx
## 追加多行内容
sed '$a 1\n2\n3' test.txt.xxx
```

### sed-改

```bash
# 1.最基础的用法
sed 's#cls#yuzong#g' test.txt
sed 's#ls#abc#' test.txt
# 2.正则用法
sed 's#[0-9]#666#g' test.txt
# 3.后向引用
echo {1..5}{a..e}|sed -nr 's#([0-9][a-z])#<\1>#gp'
# 4.取IP
ifconfig eth0|sed -nr 's#.*t (.*).*n.*#\1#gp'
# 5.uptime里面的用户
top -n1|sed -nr '1s#.*, (.*) user.*#\1#gp'
top -n1|grep -Po '\d+(?= user)'
top -n1|grep -Po '[0-9]+(?= user)'

```

### sed 模式空间

使用sed命令将文件中的回车替换成空格

```bash
sed 's#\n# #g' test.txt
2,wls,ls777
3,cls,ls888
4,lls,ls999
## 注意：sed在读取文件的时候，将一行内容保存到内存后，取消换行符，直到输出结果时，才会加上换行符
sed -r ":label;N;s#\n# #g;t label" test.txt
2,wls,ls777 3,cls,ls888 4,lls,ls999 2,wls,ls777 3,cls,ls888 4,lls,ls999 2,wls,ls777
3,cls,ls888 4,lls,ls999 2,wls,ls777
## sed执行流程
1.按行读取
2.读取一行内容后，判断是不是想要的行
- 不是：判断有没有-n
- 有-n：不输出该行内容
- 没有-n：输出该行内容
- 是：执行后面的动作
3.一直读取到文件结尾
2,wls,ls777
3,cls,ls888
4,lls,ls999
2,wls,ls777
3,cls,ls888
4,lls,ls999
2,wls,ls777
3,cls,ls888
4,lls,ls999
2,wls,ls777
```

## 三剑客——grep

### grep命令

```bash
OPTION:
-n：显示行号
-w：精确匹配
-i：忽略大小写
-E：支持扩展正则 ERE
-G：支持基础正则 BRE
-P：支持perl正则 PRE
-v：取反
-c：统计行号
-o：只显示匹配到的内容
-A：after 显示匹配到的内容的后n行
-B：before 显示匹配到内容的前n行
-C：center 显示匹配到内容的前后n行
-r：递归查找文件内容
-R：递归查找文件内容（支持软连接文件）
-f：对比两个文件的内容，显示相同的内容
-h：配合r R使用只显示文件内容
-l：配合r R使用只显示文件名
企业级案例：代码被篡改
grep -ERl '*.baidu.com' ./*|xargs sed -i 's#baidu.com#driverzeng.com#g
```

##三剑客——awk

### awk概述

awk 不是一个命令，是一门语言。 
awk 又叫做GNU awk，gawk

```bash
ll $(which awk)
lrwxrwxrwx. 1 root root 4 Jul 5 19:00 /usr/bin/awk -> gawk
```

### awk执行流程

```bash
awk 'BEGIN{}{}END{}' filename
```

- BEGIN{} 
  - 1.读取文件之前，先要判断选项，有没有-F或者-v 
  - 2.如果写了BEGIN{}，先执行BEGIN{}中的指令 

- 读取文件{} 
  - 1.awk在读取文件的时候，按行读取
  - 2.是不是我要匹配的内容，是，执行{}里面的指令 
  - 3.如果不满足条件，继续读取下一行，直到满足条件，直到读取到最后一行
-  END{} 
  - 1.读取完文件之后，执行END{}，里面的指令

### awk中行与列

#### 参数与变量

**1.参数**

```bash
-F：指定分隔符
-v：给awk传递变量

```

**2.动作**

```bash
print：打印
~：成员运算（模糊匹配包含）
gsub：替换
	gsub(/被替换的内容/,"替换后的内容")
	gsub(/被替换的内容/,"替换后的内容",指定列)
!~：取反
```

**3.内置变量**

```bash
NR：Number of Record 行号
RS：Record Separator 记录分隔符（默认是\n）
FS：Field Separator 字段分隔符，可以用-F
NF：Number of Field 这个文件总共有多少字段
OFS：Output Field Separator 输出字段分隔符
```

#### 行：record 记录

```bash
## 取行（取记录）
awk 'NR==1' /etc/passwd

## 取第5行到第10行
awk 'NR>=5 && NR<=10{print NR,$0}' /etc/passwd  或 awk 'NR>=5,NR<=10{print NR,$0}' /etc/passwd
5 lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin
6 sync:x:5:0:sync:/sbin:/bin/sync
7 shutdown:x:6:0:shutdown:/sbin:/sbin/shutdown
8 halt:x:7:0:halt:/sbin:/sbin/halt
9 mail:x:8:12:mail:/var/spool/mail:/sbin/nologin
10 operator:x:11:0:operator:/root:/sbin/nologin

## 取第一行和第三行
awk 'NR==1 || NR==3{print NR,$0}' /etc/passwd
1 root:x:0:0:root:/root:/bin/bash
3 daemon:x:2:2:daemon:/sbin:/sbin/nologin

## 精确匹配指定字段的行
awk '/root/' /etc/passwd
awk '/root/,/zls/' /etc/passwd
## 模糊匹配：/etc/passwd中，第一列包含n字符串的内容
awk -F: '$1~/n/' /etc/passwd
## awk控制结束标记
awk -vRS=, '{print NR,$0}' /etc/passwd  #不输出字段分隔符
awk -vORS=, -F: '{print NR,$0}' /etc/passwd  #输出字段分隔符
```

#### 列：field 字段

```bash
## 取列（取字段）
awk -F: '{print $1,$3}' /etc/passwd
# 注意：在awk中，$数字，$内容 都是指取某一列，别和shell中的位置变量搞混了
## 1,3，最后一列
awk -F: '{print $1,$3,$NF}' /etc/passwd
## 将每一列的分隔符改为#
awk -F: '{print $1"#"$3"#"$NF}' /etc/passwd
如果文件有10万行
awk -vOFS=# -F: '{print $1,$3,$NF}' /etc/passwd

```

#### 取行，取列

```bash
# 取top中的运行时间
top -n1|awk -F '[ ,]+' 'NR==1{print $5,$6,$7}'

# 取出网卡配置文件中的IP地址
awk -F= '/IPADDR/{print $2}' /etc/sysconfig/network-scripts/ifcfg-eth0
10.0.0.61

## 文件内容
Zeng Laoshi 133411023 :110:100:75
Deng Ziqi 44002231 :250:10:88
Zhang Xinyu 877623568 :120:300:200
Gu Linazha 11029987 :120:30:79
Di Lireba 253097001 :220:100:200
Jiang Shuying 535432779 :309:10:2
Ju Jingyi 68005178 :130:280:385
Zhang Yuqi 376788757 :500:290:33
Wen Zhang 259872003 :100:200:300

## 请找出姓氏是张的人，他们第二次捐款的数额及姓名
awk -F '[ :]+' '$2~/Zhang/{print $2,$3,$6}' test.txt 
Zhang Xinyu 300
Zhang Yuqi 290
awk -F '[ :]+' '$2~/Zhang/{print $2,$3,$(NF-1)}' test.txt
Zhang Xinyu 300
Zhang Yuqi 290

## 显示所有以25开头的QQ号及姓名
awk '$3~/^25/{print $1,$2,$3}' test.txt
Di Lireba 253097001
Wen Zhang 259872003

## 显示所有QQ号最后一位是1或者3的人，全名及QQ
awk '$3~/1$|3$/{print $1,$2,$3}' test.txt 或
awk '$3~/[13]$/{print $1,$2,$3}' test.txt 或
awk '$3~/(1|3)$/{print $1,$2,$3}' test.txt
Zeng Laoshi 133411023
Deng Ziqi 44002231
Di Lireba 253097001
Wen Zhang 259872003
## 显示所有QQ号第一位是1或者3的人，全名及QQ
awk '$3~/^1|^3/{print $1,$2,$3}' test.txt
awk '$3~/^[13]/{print $1,$2,$3}' test.txt
awk '$3~/^[13]/{print $1,$2,$3}' test.txt
Zeng Laoshi 133411023
Gu Linazha 11029987
Zhang Yuqi 376788757
## 显示每个捐款值都以$开头 $110:$00$75
awk '{gsub(/:/,"$",$4);print $0}' test.txt
## 综合应用：找出ifconfig中范围是1-255的数字

```

### 模式

####正则表达式

```bash
# 正则表达式写法
'/正则表达式/flag'
'$1~/正则表达式/flag'
'$1!~/正则表达式/flag'
只不过我们在awk中很少使用flag
```

#### 比较表达式

```bash
NR==1
NR>=10
NR<=100
NR>=1 && NR<=10
$1>=100

```

#### 范围模式

```bash
## 精确匹配行号：从第10行到第20行
NR==10,NR==20
## 精确匹配字符串：从该字符串的行到另一个字符串所在行
'/root/,/zls/'
'/从哪个字符串所在行/,/到那个字符串所在行/' #中间的行都包含进去
## 模糊匹配字符串：从含有该字符串所在行到含有另一字符串所在行
'$1~/oo/,$1~/zl/'

```

#### 特殊模式：BEGIN 和 END

awk '{line++}END{print line}' /etc/services

**BEGIN** 

如果要使用BEGIN模式，那么一定要成双成对的出现： BEGIN{} 
那么我们要知道，BEGIN{}中，大括号里面的内容，会在读取文件内容之前执行 主要应用场景：

- 1.统计或计算

  ```bash
  [root@zabbix01 ~]# awk 'BEGIN{print 1/3}'
  0.333333
  ```

- 2.awk功能测试

- 3.输出表格的表头

**END**

一般来说，END{}要比BEGIN{}重要一些，BEGIN{}可有可无，计算其实可以放在读取文件的时候，也可以执行 END{}中，大括号里面的内容，会在awk读取完文件的最后一行后，进行处理

作用：一般我们使用END{}来显示对日志内容分析后的一个结果 当然，还有其他功能，比如文件读取完了，可以显示 一些尾部信息

### 动作

在awk中，可以使用的动作：

- print打印   (常用)
- gsub替换 
- 变量赋值 
- 统计计算

```bash
# 统计/etc/service文件中一共有多少行
awk '{line++}END{print line}' /etc/services
0 ✓ 12:44:06 root@m01,172.16.1.61:~ # sed -n '$=' /etc/services
11176
0 ✓ 12:44:16 root@m01,172.16.1.61:~ # wc -l /etc/services
11176 /etc/services
状态码：10
流量：11
awk '$10==200{line++;liuliang+=$11}END{print "200次数："line,"200的流量："liuliang}'
blog.driverzeng.com_access.log
200次数：166 200的流量：5068201
```

### 计算统计方式

```bash
变量++
sum+=变量 sum=sum+变量
```

```bash
#1.统计/etc/passwd行数
awk '{line=line+1}END{print line}' /etc/passwd
awk '{line++}END{print line}' /etc/passwd
37

#2.统计/etc/service空行的数量
grep -c '^$' /etc/services
awk '/^$/{line++}END{print line}' /etc/services
17

# 3.统计出下列文件中所有人的年龄和
[root@zabbix01 ~]# vim student.txt
姓名 年龄
曾老湿 23
苍颈空 18
西冶详 99
# awk 'NR>1{sum=sum+$2}END{print sum}' student.txt
# awk 'NR>1{sum+=$2}END{print sum}' student.txt
140

# 4.统计nginx日志中，状态码是200的次数以及，状态码是200时占用的流量
条件：
- 获取状态码 $10
- 获取大小 /流量 $11
awk '$10==200{liuliang+=$11}END{print liuliang/1024/1024}' blog.driverzeng.com_access.log
4.83341
# awk '$10==200{line++;liuliang+=$11}END{print "200次数："line,"总流量mb："liuliang/1024/1024}' blog.driverzeng.com_access.log
200次数：166 总流量mb：4.83341

## 统计2xx 3xx 4xx 5xx的总流量和次数
awk '
$10~/^2/{line2++;liuliang2+=$11}
$10~/^3/{line3++;liuliang3+=$11}
$10~/^4/{line4++;liuliang4+=$11}
$10~/^5/{line5++;liuliang5+=$11}
END{
print line2,liuliang2
print line3,liuliang3
print line4,liuliang4
print line5,liuliang5
}' blog.driverzeng.com_access.log

awk '{print $7}' blog.driverzeng.com_access.log |sort|uniq -c|sort -nr|head
    29 /
    19 /wp-json/sakura/v1/image/cover
    16 /wp-json/sakura/v1/meting/aplayer?
server=netease&type=url&id=28665224&meting_nonce=1fc734eef9
    15 /wp-json/sakura/v1/meting/aplayer?
server=netease&type=pic&id=5947258394929291&meting_nonce=fcdda12051
    8 /favicon.ico
    6 /wp-login.php
    5 /zenglaoshi/1507.html
    5 /wp-json/sakura/v1/meting/aplayer?
server=netease&type=playlist&id=425390397&_wpnonce=53f1bad901
    5 /wp-json/sakura/v1/meting/aplayer?
server=netease&type=lyric&id=28665224&meting_nonce=f6a2606065
    5 /?_pjax=%23page
```

### awk数组

在awk中的数组数据类型，是非常好用的一个类型，不像是shell，当然shell中数组也有它自己的优点。 
awk中的数组，专门用来统计不同的分类。 
**例如：** 1.nginx日志中每个IP出现的次数 2.nginx日志中每种状态码出现的次数 3.nginx日志中每个URI的访问次数

```bash
awk '{print $1}' blog.driverzeng.com_access.log |sort|uniq -c|sort -nr|head
        22 180.97.165.74
        15 180.97.165.55
        13 180.97.165.53
        12 180.97.165.43
        8 58.215.115.111
        5 58.215.115.59
        5 58.215.115.49
        5 58.215.115.35
        5 58.215.115.106
        5 58.215.115.102
```

### awk数组赋值

```bash
awk 'BEGIN{array[0]="zls";array[1]="cls"}'
```

### awk数组取值

```bash
## 取值，只支持数字下标
awk 'BEGIN{array[0]="zls";array[1]="cls";print array[0]}'
awk 'BEGIN{array[0]="zls";array[1]="cls";print array[1]}'

```

### 循环数组

```bash
## shell
array=("a" "b" "c")
for n in ${array[*]};do
  echo $n
done

## awk
for(n in array){
  print n
}

# 例：
awk 'BEGIN{
array[0]="zls"
array[1]="cls"
for(name in array){
  print name
}}'
0
1

## 注意，在awk中循环数组，出来的结果是数组的下标（索引）
awk 'BEGIN{
array[0]="zls"
array[1]="cls"
for(idx in array){
print idx
print array[idx]
}}'
0
zls
1
cls
```

#### 数组练习

```bash
#1.取出下列域名并根据域名，进行统计排序处理
https://blog.driverzeng.com/index.html
https://blog.driverzeng.com/1.html
http://post.driverzeng.com/index.html
http://mp3.driverzeng.com/index.html
https://blog.driverzeng.com/3.html
http://post.driverzeng.com/2.html
awk -F/ '{print $3}' web.log |sort|uniq -c
3 blog.driverzeng.com
1 mp3.driverzeng.com
2 post.driverzeng.com
## 统计日志中，每个IP出现的次数，及流量总和
IP：$1
流量：$11
统计IP及流量总和 array[$1]=array[$1]+$11 可以写成ip[$1]+=$11
awk '{array[$1]++;sum[$1]+=$11}END{for(ip in array){print ip,"访问次数："array[ip],"访问总流量："sum[ip]}}' blog.driverzeng.com_access.log
```

![QQ图片20210922212234](https://img2020.cnblogs.com/blog/2409633/202109/2409633-20210922212329725-100114637.png)

### awk判断-if

```bash
# shell
#单条件
if [ 条件 ];then
fi

#双条件
if [ 条件 ];then
else
fi

#多条件
if [ 条件 ];then
elif [ 条件 ];then
...
else
fi

# awk
#单条件
if(条件){
}

#双条件
if(条件){
}else{
}

#多条件
if(条件){
}else if(条件){
}else{
}

# awk -F: '{if($1~/root/){print $0}}' /etc/passwd
root:x:0:0:root:/root:/bin/bash
# awk -F: '$1~/root/{print }' /etc/passwd
root:x:0:0:root:/root:/bin/bash
```

#### 练习

```bash
#1.判断磁盘使用率大于50%，大于显示磁盘空间不足，不大于显示正常
## 取出磁盘使用率
df -h|awk -F '[ %]+' 'NR>1{sum+=$5}END{if(sum>50){print "磁盘空间不足,当前:"sum}else{print "磁盘空间够用当前:"sum}}'
磁盘空间不足,当前:52
```

### awk循环-for

```bash
## 1.数组循环
awk '{array[$1]++}END{for(n in array){print n,array[n]}}' filename
for(num in array){
  print num,array[num]
}

## 2.按次数循环
for(i=1;i<=10;i++){
  print i
}

# 1.从1加到100
seq 100 |awk '{sum+=$0}END{print sum}'
5050
awk 'BEGIN{for(i=1;i<=100;i++){sum+=i}print sum}'
5050

#2.企业面试题：统计每个学生的总成绩和平均成绩
stu01 70 80 90 100 90 80
stu02 89 78 98 67 97 90
stu03 56 12 33 44 55 66
stu04 89 78 77 99 100 30
stu05 98 97 96 95 94 93
stu06 100 20 20 20 20 20
awk '{print $2+$3+$4+$5+$6+$7,($2+$3+$4+$5+$6+$7)/6}' grade.txt
510 85
519 86.5
266 44.3333
473 78.8333
573 95.5
200 33.3333
awk '{sum=0;for(i=0;i<=NF;i++){sum+=$i}print "总成绩："sum,"平均成绩："sum/(NF-1)}'
grade.txt
总成绩：510 平均成绩：85
总成绩：89 平均成绩：89
总成绩：101 平均成绩：33.6667
总成绩：473 平均成绩：78.8333
总成绩：386 平均成绩：96.5
总成绩：180 平均成绩：36

```

##作业：统计出日志文件里的uil正确访问次数，错误访问次数，总次数

```bash
#文件名：blog.driverzeng.com_access.log
uil
 awk '{array[$7]++}END{for(uil in array){print NR,uil}}' blog.driverzeng.com_access.log
总次数
 awk '{array[$7]++;sum[$7]+=$11}END{for(uil in array){print uil,array[uil]}}' blog.driverzeng.com_access.log
错误访问次数
awk '{if($10~/^[345]/){array[$7]++;sum[$7]+=$10}}END{for(uil in array){print uil,array[uil]}}' blog.driverzeng.com_access.log |sort -t ' ' -k 2 -nr|head
正确访问次数


awk '
{
  uri_array[$7]++
  if($10~/^[1-3]/){
    uri_right_array[$7]++
  }else{
    uri_error_array[$7]++
  }
}END{
  for(uri in uri_array){
    if(uri_right_array[uri]){uri_right_count=uri_right_array[uri]}else{uri_right_count=0}
    if(uri_error_array[uri]){uri_error_count=uri_error_array[uri]}else{uri_error_count=0}
    print uri,uri_array[uri],uri_right_count,uri_error_count
  }
}
' blog.driverzeng.com_access.log |sort -t ' ' -nrk 2 | column -t

```

