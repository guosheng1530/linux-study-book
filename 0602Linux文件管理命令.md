# Linux文件管理命令

在Linux中，有三个命令，称之为Linux的三剑客

```bash
grep
sed
awk
```

### 过滤内容

```bash
|：管道符的作用：管道符左边命令的标准输出交给管道符右边命令标准输入处理

标准输入：在终端输入的内容
标准输出：在终端输出的内容
```

### grep

**语法**

```bash
grep [选项]... 文件
```

**选项**

```bash
^:以...开头
$:以...结尾
.:任意字符

-n:显示行号
-w:指定单词内容过滤
-o:只显示过滤的内容，其它内容都不显示
-A:after 显示过滤内容及内容的后n行内容
-B:before显示过滤内容及内容的前n行内容
-C:center显示过滤内容及内容的前后n行内容
-v:取反，过滤非单引号中的内容
-E:可以过滤多个值，值需要用|分割
-i:不区分大小写
-r:递归查找，指定目录下的所有文件，是否带想要过滤的字段
```

**使用**

```bash
## 过滤带'禾'的内容所在行
root@aaa[17:56:14]:~ $ grep '禾' /oldboyedu/zls.txt 
锄禾日当午
汗滴禾下土


## 过滤以'床'开头的行内容
root@aaa[18:03:32]:~ $ grep '^床' /oldboyedu/zls.txt 
床前明月光


## 过滤以'床'结尾的行内容
root@aaa[18:03:42]:~ $ grep '床$' /oldboyedu/zls.txt 
xxxxxoooo床

## 以inet为单词，过滤只有inet的行
root@aaa[18:07:10]:~ $ ifconfig|grep -w 'inet'

## 只显示过滤单引号中的内容
root@aaa[18:12:57]:~ $ ifconfig|grep -o 'inet'
inet
inet
inet

$ grep -n -v '床' /oldboyedu/zls.txt 
```

## 上传下载命令

### rz 上传命令（小于4G）

```bash
rz
```

### sz下载命令

```bash
sz 文件名
```

### wget 从外网下载文件

```bash
wget 网址
```

## 文件查找命令

```bash
## which 查找可执行的二进制文件（命令位置）
root@aaa[19:24:11]:~ $ which cp
alias cp='cp -i'
	/usr/bin/cp

locate  了解
type 	了解
whereis 了解
```

## 字符串处理

### 排序sort

默认按照文件的开头排序

**语法**

```bash
sort [选项] 文件名
```

**选项**

```bash
-t:指定分隔符（默认sort以空格为分隔符）需要用单引号将分隔符
-k:指定分割后的区域
-n:number以阿拉伯数字排序
-r:revers    倒序排列
```



## 去重uniq

**语法**

```bash
uniq [选项] 文件名
```

**选项**

```bash
-c:count 统计去重的个数并显示出来
```

## 文件内容截取

### cut截取列

**语法**

```bash
cut [选项] 文件名
```

**选项**

```bash
-d:指定分隔符
-f:选择分割后的区域
-c:按字符截取
```

**例子**

```bash
root@aaa[17:31:01]:~ $ cut -d ' ' -f 6 info.txt 
133411023
123456789
111111111
222222222
888888888

root@aaa[17:34:23]:~ $ cut -d ' ' -f 2,6 info.txt|cut -d ',' -f 2 
18 133411023
20 123456789
73 111111111
84 222222222
86 888888888

root@aaa[17:39:36]:~
$ cut -d "'" -f 4 info.txt
133411023
123456789
111111111
222222222
888888888

root@aaa[18:06:41]:~ $ cut -c 10-11,25-34 info.txt |tr "'" " "
18 133411023
20 123456789
73 111111111
84 222222222
86 888888888
```

## tr 替换

**语法**

```bash
注意：替换，原内容的位数必须与新内容的位数相同
tr '原来的内容' '新内容' < 文件名
```

**用法**

```bash
cat info.txt |tr "'" " "|tr '"' ' '|tr ',' ' '|xxx -d ' ' -f 5,9
```

## 统计命令

### wc

**语法**

```bash
wc [选项] 文件名
默认情况下，统计出一个文件中的 行 单词数量 字符数量
```

**选项**

```bash
-l:统计行数
-w:统计单词数
-c:统计字符数
```

### awk过滤列

**语法**

```bash
awk [选项] '{print $n}'  n：代表第几列内容   
```

**选项**

```bash
-F:指定分隔符

默认以空格为分隔符
```

**用法**

```bash
# 获取ip地址
ifconfig eth0|grep inet|awk '{print $2}'
```

### 小练习

```bash
1.过滤出/etc/passwd以nologin结尾的内容，并统计行数
使用命令：grep wc
命令：grep 'nologin$' /etc/passwd|wc -l




2.使用ifconfig命令获取当前的IP地址
使用命令：ifconfig grep cut
命令：ifconfig eth0 |grep inet|cut -d ' ' -f 10
ifconfig |awk -F '[ ]+' 'NR==2{print $3}'
ifconfig |awk -F '[ ]+' '{print $3}'|sed -nr '2p'


3.将/etc/sysconfig/selinux文件中的SELINUX=enforcing替换为SELINUX=disabled
sed -i 's#SELINUX=enforcing#SELINUX=disabled#g' /etc/sysconfig/selinux




4.分析如下日志内容，每个域名被访问次数

[root@student tmp]# cat web.log 
https://blog.driverzeng.com/index.html
https://blog.driverzeng.com/1.html
http://post.driverzeng.com/index.html
http://mp3.driverzeng.com/index.html
https://blog.driverzeng.com/3.html
http://post.driverzeng.com/2.html


5.用普通用户身份登陆虚拟机上完成练习




6.在用户家目录下创建6个文件 song1.mp3 ~ song6.mp3
命令：touch ~/song{1..6}.mp3



7.把上题创建的songX.mp3文件移动到Music目录下（不存在则创建）
命令：
mkdir Music
mv song{1..6}.mp3 Music
mv song* Music/
mv *.mp3 Music/


8.在用户家目录下创建三个目录,分别为 friends,family,work
mkdir friends family work
mkdir {friends,family,work}



9.切换到friends目录下,把Music目录下的song1.mp3 ~ song3.mp3 拷贝到当前目录
cd friends
cp ../Music/song{1..3}.mp3 .


10.切换到family目录下,把Music目录下的song4.mp3 ~ song6.mp3 移动到当前目录
cd ../family/
cd /home/zls01/family/
cp ../Music/song{4..6}.mp3 .


11.切换到用户主目录
cd
cd ~
cd /home/zls01


12.删除family目录
rm -rf family/

13.切换到friends目录,把目录下的所有文件删除
rm -f ./*


14.切换到主目录,把friends目录删除.
cd
rm -fr friends/
```







