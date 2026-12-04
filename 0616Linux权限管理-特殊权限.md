# Linux权限管理-特殊权限

## 特权一：suid---SetUID权限(针对用户)

```bash
##问题一：普通用户是否可以修改密码 
         可以修改密码，但是之能修改自己的密码
##问题二：修改密码相关的文件是什么？
          /etc/shadow
##问题三：密码相关文件的权限是什么？
          [Wed Jun 16 11:05:18 root@localhost ~]
# ll /etc/shadow
----------. 1 root root 617 Jun 15 17:42 /etc/shadow


##问题四：普通用户没有权限操作/etc/shadow文件，为什么还可以修改密码？
           [Wed Jun 16 02:52:24 root@localhost ~]
# ll /usr/bin/passwd
-rwsr-xr-x. 1 root root 27832 Jun 10  2014 /usr/bin/passwd

     1.因为、usr/bin/passwd修改密码的命令，在原本属主位上执行权限位应该是x，现在是s
     2.s是一个特殊权限：setuid 数字是：4000 占用属主权限位上的执行权限
     3.s权限的作用：让执行该命令的用户以该命令的属主身份去执行
     4.如果是s，证明该文件原属主权限位上有执行权限，如果是S，证明该文件原属主权限为上没有执行权限。
 ## 授权方法
 	chmod u+s
 ##例：[Wed Jun 16 10:59:37 root@localhost ~]# ll /root/wjb/0000
-rwxr--r--. 1 root root 0 Jun 16 10:52 /root/wjb/0000
[Wed Jun 16 10:59:56 root@localhost ~]# chmod u+s /root/wjb/0000
[Wed Jun 16 11:01:25 root@localhost ~]# ll /root/wjb/0000
-rwsr--r--. 1 root root 0 Jun 16 10:52 /root/wjb/0000
 	chmod 4000(4后面是原文件的基本权限数字)
 ##例：[Wed Jun 16 11:04:05 root@localhost ~]# ll /root/wjb/0000
-rwxr--r--. 1 root root 0 Jun 16 10:52 /root/wjb/0000    ##基本权限为744
[Wed Jun 16 11:04:19 root@localhost ~]# chmod 4744 /root/wjb/0000
[Wed Jun 16 11:05:08 root@localhost ~]# ll /root/wjb/0000
-rwsr--r--. 1 root root 0 Jun 16 10:52 /root/wjb/0000
```

## 特权二：sgid--SetGID 权限(针对用户组)

```bash
#作用
将目录设置了sgid后，在该目录中新建的文件都将与该目录的所属组保持一致。
#设置    sgid数字权限：2000
[Wed Jun 16 05:35:28 root@localhost ~]# ll /usr/bin/write
-rwxr-sr-x. 1 root tty 19624 Oct 31  2018 /usr/bin/write
[Wed Jun 16 05:42:59 root@localhost ~]# chmod 2755 /usr/bin/write    #数字（2000+原目录权限755）
[Wed Jun 16 05:42:59 root@localhost ~]# chmod g+s /usr/bin/write     #属组+s

1.setgid是在原本属组权限位上的执行权限位有个s
2.s:表明该文件属组权限位上有执行权限，S：表明该文件的属组权限位上没有执行权限
```

### 随堂练习

```bash
创建三个用户，分别是zls,oldboy,yourname这些用户都属于oldboyedu组的成员。这些用户的密码都是123
1.要求以上用户和组可以在/home/oldboyedu目录里访问，创建，删除文件
2.其他用户一律不允许访问该目录
3.在该目录下新建的文件会自动属于oldboyedu组拥有
```

```bash
[Wed Jun 16 02:56:18 root@localhost ~]# groupadd oldboyedu              $创建oldboyedu组
[Wed Jun 16 03:23:48 root@localhost ~]# useradd zls -g oldboyedu        $创建用户zls到oldboyedu组
[Wed Jun 16 03:25:16 root@localhost ~]# useradd oldboy -g oldboyedu     $创建用户oldboy到oldboyedu组
[Wed Jun 16 03:25:42 root@localhost ~]# useradd wjb -g oldboyedu        $创建用户wjb到oldboyedu组

[Wed Jun 16 03:25:57 root@localhost ~]# echo 123 |passwd --stdin zls    $给用户zls设置密码123
Changing password for user zls.
passwd: all authentication tokens updated successfully.  ##表明密码附加成功
[Wed Jun 16 03:36:38 root@localhost ~]# echo 123 |passwd --stdin oldboy
[Wed Jun 16 03:37:36 root@localhost ~]# echo 123 |passwd --stdin wjb

[Wed Jun 16 03:37:43 root@localhost ~]# mkdir /home/oldboyedu             $创建/home/oldboyedu目录
[Wed Jun 16 03:50:12 root@localhost ~]# chown :oldboyedu /home/oldboyedu/ $修改目录属组权限
[Wed Jun 16 03:51:01 root@localhost ~]# chmod 2770 /home/oldboyedu/       $修改目录的sgid权限
[Wed Jun 16 03:51:32 root@localhost ~]# ll -d /home/oldboyedu/
drwxrws---. 2 root oldboyedu 6 Jun 16 15:50 /home/oldboyedu              #在原本属组执行权限位变更为s
```

## 特权三：sbit粘滞位(针对目录有效)

```bash
##作用
1.让多个用户都具有写权限的目录，并让每个用户只能删自己的文件。
2.特殊sticky目录表现在others的x位，用小t表示，如果没有执行权限是T
3.一个目录即使它的权限为"777"如果是设置了粘滞位，除了目录的属主和"root"用户   有权限删除，除此之外其他用户都不允许删除该目录。
##授权方式
chmod o+t
[Wed Jun 16 03:51:57 root@localhost ~]# ll -d /tmp/        #查看/tmp/权限
drwxrwxrwt. 13 root root 4096 Jun 16 09:45 /tmp/
[Wed Jun 16 04:17:12 root@localhost ~]# stat /tmp/ -c %a   #查看/tmp/权限以数字形式
1777
[Wed Jun 16 04:17:40 root@localhost ~]# chmod o+t /tmp/    #设置/tmp/权限t
[Wed Jun 16 04:18:48 root@localhost ~]# ll -d /tmp/
drwxrwxrwt. 13 root root 4096 Jun 16 09:45 /tmp/

chmod 1000(1后面是原目录的基本权限数字)
[Wed Jun 16 04:24:05 root@localhost ~]# chmod 1777 /tmp/
[Wed Jun 16 04:24:43 root@localhost ~]# ll -d /tmp/
drwxrwxrwt. 13 root root 4096 Jun 16 09:45 /tmp/

##说明
   1.t是一个特殊权限：sbit 数字是：1000 占用其他用户权限位上的执行权限
   2.如果是t，证明该文件在其他用户权限位上有执行权限，如果是T，证明该文件在其他用户权限位上没有执行权限。
```

### 凌驾于rwx基础权限之上的特殊权限

```bash
##chattr简述
1.chattr只有root用户可以使用，用来修改文件系统的权限属性，建立凌驾于rwx基础权限之上的授权
2.chattr命令格式：[root@db04 ~]# chattr [+-=][选项] 文件名或目录名
3.设置文件属性(权限)，针对所有用户，包括 root
##设置
chattr
i:不能移动、删除和修改内容，可以拷贝
a:只能追加内容和拷贝
lsattr:查看chattr设置的特殊权限
##例
	#创建文件并设置属性
	[root@zls ~]# touch file_a file_i
	[root@zls ~]# lsattr file_a file_i
	---------------- file_a
	---------------- file_i

	#设置属性
	[root@zls ~]# chattr +a file_a
	[root@zls ~]# chattr +i file_i
	[root@zls ~]# lsattr file_a file_i
	-----a---------- file_a
	----i----------- file_i

	#a权限, 无法覆盖写入和删除文件
	[root@zls ~]# echo "aa" > file_a
	bash: file_a: Operation not permitted
	[root@zls ~]# rm -f file_a
	rm: cannot remove ‘file_a’: Operation not permitted

	#a权限, 只能追加和拷贝
	[root@zls ~]# echo "aa" >> file_a                            #追加
     [Wed Jun 16 05:05:31 root@localhost ~]# lsattr file_a
	-----a---------- file_a
	[Wed Jun 16 05:05:45 root@localhost ~]# cp file_a /tmp       #拷贝

	#i权限, 无法写入, 无法删除但是可以拷贝
	[root@zls ~]# echo "i" > file_i                              #写入
	bash: file_i: Permission denied
	[root@zls ~]# echo "i" >> file_i                             #追加
	bash: file_i: Permission denied 
	[root@zls ~]# rm -f  file_i                                  #删除
	rm: cannot remove ‘file_i’: Operation not permitted
    [Wed Jun 16 05:10:16 root@localhost ~]# cp file_i /tmp       #拷贝

	#解除限制
	[root@zls ~]# chattr -a file100 
	[root@zls ~]# chattr -i file200
```

### Linux进程掩码umask

```bash
##作用
1.设置用户创建文件的默认权限，系统默认umask为022（$UID大于199，并且gid等于uid的情况下，umask为002）
2.目录默认权限：755   文件默认权限：644
##例
1.假设umask值为：022（所有位为偶数）
//文件的起始权限值：6 6 6  -  0 2 2  = 6 4 4 

2.假设umask值为：045（其他用户组位为奇数）
//计算出来的权限。由于umask的最后一位数字是5，所以，在其他用户组位再加1。
6 6 6  -   0 4 5 = 6 2 1

3.默认目录权限计算方法：7 7 7  -  0 2 2 = 7 5 5
 
umask 044    //umask所有位全为偶数时
示例：mkdir d044   //目录733
示例：touch f044   //文件622

umask 023    //umask值的部分位为奇数时
示例：mkdir d023   //目录754
示例：touch f023   //文件644

umask 035    //umask值的所有位为奇数时
示例：mkdir d035   //目录742
示例：touch f035   //文件642

##设置方法
[Wed Jun 16 05:10:39 root@localhost ~]# umask 033      #临时修改

[root@zls ~]# vim /etc/profile                           #永久修改（不建议）
if [ $UID -gt 199 ] && [ "`id -gn`" = "`id -un`" ]; then 
umask 002
else
umask 022
fi

//立即在当前 shell 中生效
[root@zls ~]# source /etc/profile

```



