# Zabbix自定义监控

##zabbix3.0服务

###监控当前服务器会话数量

```bash
## 1.用任何办法，取出想要的监控项
[root@db01 ~]# w|grep -Po '\d+(?= user)'
1
[root@db01 ~]# uptime |awk '{print $7}'
1
[root@db01 ~]# who|wc -l
1

## 2.配置zabbix-agent客户端配置文件
[root@db02 ~]# vim /etc/zabbix/zabbix_agentd.conf
Server=172.16.1.51,127.0.0.1,10.0.0.51
ServerActive=172.16.1.51,127.0.0.1,10.0.0.51
UserParameter=user.count,w|grep -Po '\d+(?= user)'

#### 重启
[root@db02 ~]# systemctl restart zabbix-agent

## 3.查看监控项
[root@db02 ~]# zabbix_agentd -p
user.count [t|1]

# 4.使用zabbix-get获取监控项
[root@db01 ~]# yum install -y zabbix-get
[root@db01 ~]# zabbix_get -s 127.0.0.1 -k user.count
2
[root@db01 ~]# zabbix_get -s 172.16.1.53 -k user.count
2

# 5.将监控项添加在页面上

# 1）添加主机

```

![image-20211026174341277](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026174344540-862044663.png)

![image-20211026200427172](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026200430275-1869782217.png)

**注意：**需要防护墙允许监控或者关闭防火墙

![image-20211026200910044](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026200912862-1712167970.png)

![image-20211026203543841](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026203546547-324801144.png)

###创建一个新模板

![image-20211026203919683](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026203922436-1235720849.png)

![image-20211026204240440](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026204243158-382556789.png)

#### 在模板中创建监控项

![image-20211026204510808](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026204512645-377112390.png)

![image-20211026204537090](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026204539009-1068166269.png)

![image-20211026204724709](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026204726854-1540988801.png)

![image-20211026205044356](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026205047049-1361455892.png)

![image-20211026205345542](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026205347593-1789383542.png)

####添加触发器

添加触发器：当用户登录超过2人的时候，就要报警。

![image-20211026205647519](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026205650653-12054968.png)

![image-20211026205957376](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026210000283-1244058882.png)

![image-20211026210416407](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026210419123-1911240737.png)

![image-20211026210459378](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026210501811-948208570.png)

#### 添加图形

![image-20211026213403222](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026213406638-1564564739.png)

![image-20211026213426023](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026213428330-690967557.png)

![image-20211026213741756](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026213743860-239421434.png)

![image-20211026214233322](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026214235351-119859819.png)

### zabbix邮件告警

![image-20211026214937156](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026214939843-382686551.png)

![image-20211026220011480](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026220013538-775864424.png)

#### 邮件内容优化

![image-20211026223556470](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026223600356-3204766.png)

![image-20211026223308105](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026223310558-191584614.png)

- 操作

```bash
#默认标题
故障{TRIGGER.STATUS},服务器:{HOSTNAME1}发生: {TRIGGER.NAME}故障!

#消息内容
告警地址:{HOST.IP}

告警主机:{HOSTNAME1}

告警时间:{EVENT.DATE} {EVENT.TIME}

告警等级:{TRIGGER.SEVERITY}

告警信息: {TRIGGER.NAME}

告警项目:{TRIGGER.KEY1}

问题详情:{ITEM.NAME}:{ITEM.VALUE}

当前状态:{TRIGGER.STATUS}:{ITEM.VALUE1}

事件ID:{EVENT.ID}






swap.state,free -m|awk '/^Swap/{print $3*100/$2}'
```

![image-20211026223402551](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026223406877-1294720928.png)

- 恢复操作

```bash
#默认标题
恢复{TRIGGER.STATUS}, 服务器:{HOSTNAME1}: {TRIGGER.NAME}已恢复!

#消息内容
告警地址:{HOST.IP}

告警主机:{HOSTNAME1}

告警时间:{EVENT.DATE} {EVENT.TIME}

告警等级:{TRIGGER.SEVERITY}

告警信息: {TRIGGER.NAME}

告警项目:{TRIGGER.KEY1}

问题详情:{ITEM.NAME}:{ITEM.VALUE}

当前状态:{TRIGGER.STATUS}:{ITEM.VALUE1}

事件ID:{EVENT.ID}
```

![image-20211026223422710](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026223425225-459151566.png)

### 监控SSH端口

![image-20211026223939923](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026223942510-1896410803.png)

![image-20211026223956211](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026223958151-1894597290.png)

![image-20211026224328341](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026224330498-2138909897.png)

![image-20211026224232501](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026224235295-131506932.png)

#### 映射值

![image-20211026225813307](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026225816777-948813526.png)

![image-20211026225836299](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026225838640-699315864.png)

![image-20211026225926899](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211026225928897-607342541.png)

## zabbix5.0服务

### 监控TCP11种状态

```bash
# 1.修改客户端配置文件
[root@db04 wordpress]# vim /etc/zabbix/zabbix_agentd.conf
UserParameter=tcp.state[*],netstat -ant|grep -c $1

# 2.重启zabbix客户端
[root@db04 wordpress]# systemctl restart zabbix-agent

# 3.页面配置
```

![image-20211027185038628](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027185041445-1329475547.png)

![image-20211027185222231](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027185225881-898772253.png)

![image-20211027190133707](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027190136173-943634125.png)

![image-20211027185421232](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027185423763-1357641872.png)

![image-20211027185619535](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027185622154-578402134.png)

![image-20211027185653143](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027185655742-234692602.png)

![image-20211027185901518](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027185903743-1981714104.png)

![image-20211027190019006](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027190021764-1904055010.png)

### 多条件触发器

```bash
# 监控内存
free -m|awk '/Mem/{print $NF}'

# 修改配置文件
[root@db04 wordpress]# vim /etc/zabbix/zabbix_agentd.conf
UserParameter=mem.state,free -m|awk '/Mem/{print $NF/$2*100}'

# 重启zabbix客户端
[root@db04 wordpress]# systemctl restart zabbix-agent

# zabbix_get测试
[root@db02 ~]# zabbix_get -s 172.16.1.54 -k mem.state
38.2716

# 添加监控项
```

![image-20211027190505132](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027190520996-1876897537.png)

![image-20211027190523384](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027190526210-915577183.png)

![image-20211027190709948](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027190715311-437393511.png)

![image-20211027191045095](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027191047617-683577622.png)

![image-20211027191233305](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027191236131-1032557982.png)

```bash
# 添加swap监控
UserParameter=swap.state,free -m|awk '/Swap/{print $3/$2*100}'

------------------------------------------------------- 常用表达式 -----------------------------------------------------------------------
and            #并且                                                                                                                   |
or             #或者                                                                                                                   |
last()         #比对最新的值
avg()          #平均值
diff()         #比对上一次文件的内容
nodata()       #收不不到数据进行报警nodata(5m)
(5m)           #表示最近5分钟得到值
(#5)           #表示最近5次得到的值
----------------------------------------------------------------------------------------------------------------------------------------
```

![image-20211027191518307](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027191520556-1430472627.png)

![image-20211027191629658](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027191632594-767730165.png)

## zabbix自愈模式-SSH

有些时候，我们的服务宕机了，或者有些服务停掉了，那么我们可以先尝试让他启动，看是否能起的来，为了不影响 用户的体验，先把服务起起来，然后再去排查，是什么原因故障的。 那么此时我们就需要用到zabbix的自愈模式，这个...叫起来很好听，说白了，就是在让zabbix-server通过远程执行命 令的方式，在agent上执行命令，启动服务。

### 配置自愈

```bash
## 修改客户端sudo配置
[root@db04 ~]# visudo
%zabbix ALL=(ALL) NOPASSWD:ALL
[root@db04 ~]# usermod -s /bin/bash zabbix
[root@db04 ~]# su - zabbix

#修改客户端配置文件
[root@db04 ~]# vim /etc/zabbix/zabbix_agentd.conf
EnableRemoteCommands=1

#重启客户端
[root@db04 ~]# systemctl restart zabbix-agent
```

### Web页面配置

![image-20211027201158660](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027201159095-2070655072.png)

![image-20211027200733379](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027200736275-1684669210.png)

![image-20211027200758872](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027200801827-68135777.png)

![image-20211027200836992](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027200839078-1119833424.png)

![image-20211027200900073](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211027200902404-1728138676.png)

