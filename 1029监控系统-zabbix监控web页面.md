# zabbix监控web页面

**流程图**

![image-20211031164143819](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211031164146308-1586376685.png)

## 使用curl命令模拟登陆网站

```bash
域名解析到该主机的host文件里
# 1.保存下来zabbix的cookie
[root@db02 ~]# curl -L -c cook -b cook http://zabbix.drz.com
# 2.携带cookie登陆zabbix
curl -L -c cook -b cook -d 'name=Admin&password=zabbix&autologin=1&enter=Sign+in'
http://zabbix.drz.com
# 3.获取zabbix队列信息
curl -L -c cook -b cook 'http://zabbix.drz.com/queue.php?config=0'

```

## 配置web检测

![image-20211029193937011](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029193940154-956035335.png)

![image-20211029193957059](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029193959232-1219074027.png)

![image-20211029194140964](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029194143240-1458466504.png)

![image-20211029194408773](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029194411243-2097561643.png)

![image-20211029194905108](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029194907398-1085080548.png)

```bash
regex:name="csrf-token" content="([0-9a-z]{16})" # fbf58e66c738f858
regex:name="_wpnonce" value="([0-9a-z]{10})" # 1966bc1284
regex:name="_wpnonce" value="([0-9a-z]{10})"
```

![image-20211029195008232](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029195010467-1741640744.png)

![image-20211029195202459](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029195204342-1502309076.png)

![image-20211029195304334](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029195306509-352880677.png)

![image-20211029201143719](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029201145852-1611052705.png)

![image-20211029202203366](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211029202205736-714956241.png)

## 监测wordpress

```bash
regex:name="_wpnonce" value="([0-9a-z]{10})"

## 在服务端做hosts解析
[root@db02 ~]# vim /etc/hosts
172.16.1.54 blog.drz.com

## 使用curl测试
# 1.访问wordpress
[root@db02 ~]# curl -k https://blog.drz.com

# 2.登录wordpress
[root@db02 ~]# curl -k -L -b cook -c cook -d "log=admin&pwd=123&wpsubmit=%E7%99%BB%E5%BD%95&redirect_to=https%3A%2F%2Fblog.drz.com%2Fwpadmin%2F&testcookie=1" https://blog.drz.com/wp-login.php

# 3.验证登录
[root@db02 ~]# curl -k -L -b cook https://blog.drz.com/wp-admin|grep '仪表盘'

# 4.退出登录
[root@db02 ~]# curl -k -L -b cook https://blog.drz.com/wp-login.php?action=logout

# 5.验证退出
[root@db02 ~]# curl -k -L -b cook https://blog.drz.com/wp-login.php? loggedout=true|grep '您已注销'

```

