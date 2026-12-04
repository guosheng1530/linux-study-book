#  Linux用户管理-环境变量 #

### 切换用户

```bash
su [-] username
	从root用户可随意切换到其他用户，无需密码
	普通用户需要输入密码才能正常切换
```

## 用户提权

```bash
sudo
/etc/sudoers    (sudo命令的配置文件)
##提权方式一
vim /etc/sudoers
test    ALL=(ALL)      NOPASSWD: ALL
用户名   指定主机         命令（不需要输入密码）
%users  ALL=(ALL)       /data/logs

 ##提权方式二
 将用户加入到wheel用户组中；usermod 用户名 -G wheel
 [Wed Jun 16 12:33:43 root@localhost ~]# usermod test -G wheel

```

# Linux权限管理

### Linux文件的基础权限

| 权限   | 作用    | 对应数字 |      |
| ---- | ----- | ---- | ---- |
| r    | 可读    | 4    |      |
| w    | 可写    | 2    |      |
| x    | 可执行   | 1    |      |
| -    | 未分配权限 | 0    |      |

![img](https://blog.driverzeng.com/wp-content/uploads/2019/06/15614304341170.jpg)

```bash
#以数字的方式查看文件权限
## 方法一；
[Wed Jun 16 12:34:18 root@localhost ~]# ll /tmp/sshd.txt |tr 'rwx-' '4210'|awk -F '' '{print$2+$3+$4,$5+$6+$7,$8+$9+$10}'

##方法二；
[Wed Jun 16 12:55:09 root@localhost ~]
# stat /tmp/pass.txt|awk -F '[(/]' 'NR==4{print $2}'

##方法三；
[Wed Jun 16 12:57:48 root@localhost ~]
# stat /tmp/pass.txt -c %a

```

### 如何设置权限

```bash
##设置权限的命令；chmod (change mode)
###方法一；数字
[Wed Jun 16 01:03:16 root@localhost ~]
# chmod 755 /tmp/wjb.txt
###方法二；ugo a=all
[Wed Jun 16 01:03:52 root@localhost ~]
# chmod o+w /tmp/wjb.txt
[Wed Jun 16 01:03:52 root@localhost ~]
# chmod u-x /tmp/wjb.txt
[Wed Jun 16 01:03:52 root@localhost ~]
# chmod g+r /tmp/wjb.txt
[Wed Jun 16 01:03:52 root@localhost ~]
# chmod a+w /tmp/wjb.txt

```

### rwx对文件的影响

```bash
w;可写但是不能读取
r;可读但是不能写入
x;啥也不能干

执行权限必须配合r权限，因为只有能读取里面的内容，才可以执行
```

### rwx对目录的影响

```bash
r;只能查看目录下的内容，不能创建文件，看到目录下的文件名是乱码的
w;啥也不能干
x;啥也不能干

## 目录权限必须组合才能使用
rw;可以查看，但是乱码，不能创建
wx;只能在目录下创建文件，但是不能查看
rx;可以查看目录下的文件详细属性，不是乱码，但是不能创建文件
rwx;可以创建，可以查看
```

```bash
chown (change owner)
-R:递归修改该目录下所有目录及文件的属主合属组

[Wed Jun 16 01:19:59 root@localhost ~]
# chown sa02.root /tmp/sa02.txt
[Wed Jun 16 01:19:59 root@localhost ~]
# chown sa02:root /tmp/sa02.txt
[Wed Jun 16 01:19:59 root@localhost ~]
# chown :root /tmp/sa02.txt

```

