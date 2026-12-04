# Bash初识

## 什么是Bash shell

![img](https://blog.driverzeng.com/wp-content/uploads/2019/06/15596397177834.jpg)

**Bash shell 就是一个"翻译官" ，为了让用户和系统(内核)交互**

## Bash shell的作用

- 文件管理
  - 增：创建文件
  - 删：删除文件
  - 改：修改文件
  - 查：查看文件
- 权限管理
- 用户管理
- 磁盘管理
- 网络管理

```bash
#1.安装网络工具
yum install -y net-tools

#2.安装telnet命令
yum install -y telnet
```

- 软件管理
- 应用管理

## 平时如何使用Bash shell

- 直接敲命令
  - 效率低，适合少量的工作
- 使用脚本执行
  - 效率高，适合大量的工作

## shell提示符（命令提示符）

```bash
[root@localhost ~]# 

root：当前登录的用户
@：就是一个分隔符，没有任何实意
localhost：当前的主机名称
~：当前所在的目录
#：代表超级用户
$：代表普通用户

# 查看当前登录的用户命令
[root@localhost ~]# whoami

# echo命令，所见即所得
1.输出内容
2.识别变量

[root@localhost ~]# echo $PS1
[\u@\h \W]\$


# 1.编辑 .bashrc文件
vi .bashrc
# 2.按下将光标移至到文件末尾
# 3.按o另起一行进入INSERT模式
PS1='[\u@\h \w]\$ '
# 4. ESC退出INSERT模式
# 5.输入:wq 保存并且退出
# 6.让文件生效
source .bashrc
```

## 今日用到的命令

```bash
# cd    change directory  切换目录

# ls    list   列表    列出当前目录下的所有文件和目录(不包括隐藏文件)

# ifconfig   查看网卡信息
```

