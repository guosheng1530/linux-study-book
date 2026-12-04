# Bash 命令介绍

## Bash shell的基础语法

```bash
# 命令      选项       参数
command [option]  [arguments]

# 看命令帮助的时候，中括号代表可有可无,选项可以结合使用
1.没有选项，没有参数
ls
2.有选项，没有参数
ls -l
ls -a
ls -la
3.有选项，有参数
ls -l /


# 选项分两种情况
1.长格式   --选项
2.短格式   -选项
```

## Bash shell的特性

### 第一个特性 命令补全

```bash
# Tab  特性
1.命令补全  *****
2.选项补全
3.参数补全  *****
```

### 第二个特性 快捷键

```bash
# 将光标移至行首  ahead
Ctrl + a

# 将光标移至行末  end
Ctrl + e

# 终止当前的命令
Ctrl + c

# 以空格为分隔符，删除光标之前的命令
Ctrl + w

# 注销，返回登录页面  exit  logout
Ctrl + d

# 将前台的程序放在后台运行
Ctrl + z

# 清屏  clear
Ctrl + l

# 将光标后面的所有内容都删除(包括光标所在内容)
Ctrl + k

# 将光标前面的所有内容都删除(不包括光标)
Ctrl + u

# 获取最后一个空格后面的指令
ESC + .

# 按照单词跳光标
Ctrl + 左右

#搜索历史命令
ctrl + r

# 锁住Xshell
Ctrl + s

# 解锁Xshell
Ctrl + q
```

### 第三个特性 历史命令

```bash
# 历史命令
history

# 使用感叹号 + 历史命令编号（重新执行历史命令中的第179条命令）
!179

# 使用感叹号接命令的一部分,执行上一次执行过的vi命令
!vi

# 历史命令的选项 -c  清除所有的历史记录
history -c

## ! 只能调出历史记录中的命令

# 历史命令的选项 -d 清除指定的历史记录
history -d 100

# 历史命令选项 -w 保存历史记录到文件 在/root目录下的 .bash_history
history -w

# ！！  执行上一次命令
```

### 第四个特性 别名

```bash
# 别名的命令
alias

# 设置别名  临时设置别名 系统重启后 失效
alias 别名='命令'
alias wk='vi /etc/sysconfig/network-scripts/ifcfg-eth0'

# 删除别名
unalias 别名
unalias wk

# 永久保存别名
# 放在.bashrc里
1.vi /root/.bashrc
2.将光标移动到文件末尾
3.按o另起一行
4.输入： alias wk='vi /etc/sysconfig/network-scripts/ifcfg-eth0'
5.ESC 退出编辑INSERT模式
6.输入:wq   保存退出
7.输入source /root/.bashrc 加载内容
```



### 第五个特性 获取帮助

```bash
# 获取帮助
man 命令
命令 --help


ls 
-a：显示所有文件包括隐藏文件
-l：显示文件的属性
```

举例：

```bash
root@localhost[19:49:52]:~ $ ls /
bin   c    etc   lib    media  opt   root  sbin  sys  usr
boot  dev  home  lib64  mnt    proc  run   srv   tmp  var
```

[Linux命令手册](http://linux.51yip.com/)

[Linux命令大全](https://man.linuxde.net/)





