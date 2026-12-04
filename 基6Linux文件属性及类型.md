# Linux文件属性及类型

## 文件的类型

```bash
区分：
-：普通文件
d：目录
c：字符设备文件  例如：打印机，终端
b：块设备文件  例如：硬盘，U盘，光驱
s：socket 安全套接字文件 一部分客户端与服务端建立连接
p：管道文件
l：软链接文件（快捷方式）
```

## 使用命令区分

```bash
file 文件

## txt文档文件
root@aaa[20:07:16]:/ $ file /root/zls.txt 
/root/zls.txt: ASCII text


## shell script 脚本文件
root@aaa[20:07:46]:/ $ file /root/host_ip 
/root/host_ip: Bourne-Again shell script, UTF-8 Unicode text executable


## 目录文件
root@aaa[20:08:04]:/ $ file /root
/root: directory


## 块设备文件
root@aaa[20:08:15]:/ $ file /dev/sda
/dev/sda: block special


## 字符设备
root@aaa[20:09:18]:/ $ file /dev/tty
/dev/tty: character special

## 安全套接字文件
root@aaa[20:10:05]:/ $ file /dev/log
/dev/log: socket

## 管道文件
root@aaa[20:10:38]:/ $ file /run/systemd/inhibit/1.ref
/run/systemd/inhibit/1.ref: fifo (named pipe)
```

----

**注意:** Linux文件扩展名不代表任何含义, 仅仅是为了运维人员便于

