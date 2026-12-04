# Kibana入门及部署

**什么是Kibana：**

Kibana是通过调用ES接口，展示数据图形化

## 部署Kibana

```bash
# 1.下载Kibana
[root@db01 ~]# wget https://mirrors.aliyun.com/elasticstack/yum/elastic-5.x/5.3.0/kibana-5.3.0-x86_64.rpm

# 2.安装
[root@db04 ~]# yum localinstall -y kibana-5.3.0-x86_64.rpm

# 3.修改配置文件
[root@db04 ~]# vim /etc/kibana/kibana.yml
server.port: 5601
server.host: "0.0.0.0"
elasticsearch.url: "http://elk.drz.com:80"

# 4.做hosts解析
[root@db04 ~]# vim /etc/hosts
10.0.0.54 elk.drz.com

# 5.启动
[root@db04 ~]# systemctl start kibana
[root@db04 ~]# netstat -lntup|grep 5601
tcp        0 0 0.0.0.0:5601        0.0.0.0:* LISTEN         116091/node

# 6.ES机器要配置跨域
http.cors.enabled: true
http.cors.allow-origin: "*"

```

### kibana错误操作

1.删除日志索引 =>  点击右上角弹窗的时间(270s)后的stop按钮

![image-20211103175751395](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103175753730-1574415944.png)

![image-20211103175708316](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103175711363-279153417.png)

2.会出现以下界面，kibana所有的页面操作均为空白无法使用

![img](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103180030531-573699979.png)

3.复原：删除elasticsearch页面上的kibana日志索引。

![image-20211103180316631](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103180318871-1229528256.png)

## kibana操作

### 添加普通索引

![image-20211103180826085](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103180829068-1020132471.png)

![image-20211103180905495](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103180908530-1481355381.png)

### 添加含时间戳的索引

![image-20211103181138630](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103181141264-1081609294.png)

![image-20211103181326542](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103181330302-1571213413.png)

## 非Json格式缺陷

1.无法画图 

2.日志格式不清晰 

3.搜索

## Kibana区域说明

![image-20211103184438362](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211103184441855-1067439727.png)

### 蓝色方框

时间区域，选择想要查看日志的时间段：
第一个是快速查询，可以查看今天，这周，这个月，这一年，昨天…… 等时段的日志
第二个是查看具体那个时间段之前，到现在为止的一段时间的日志
第三个是精确查找，可以根据日志，具体到某个时间点，可精确到秒

### 黄色方框

日志列表区，选择自己想看的日志，日志名以项目名开头，后面是对应的域名。
例：[wjb_]YYYY.MM.DD 标红的为日期格式。

### 红色方框

展示区 ，日志的详细信息，及过滤日志后会高亮显示。

### 放大镜区域

搜索区，使用Lucene语法搜索想要内容。

### 左侧侧边栏

功能区域，查看日志，画图工具，图形展示，时间轴，开发工具，管理工具

## kibana画图

```bash
1.下载地图
root@logstash,172.16.1.101:# wget http://test.driverzeng.com/other/GeoLite2-City_20190409.tar.gz
2.解压到/etc/logstash目录下
root@logstash,172.16.1.101:# tar xf GeoLite2-City_20190409.tar.gz -C /etc/logstash
3.编辑配置文件
root@logstash,172.16.1.101:~ # vim /etc/logstash/conf.d/geoip.conf
input {
  redis {
    host => "172.16.1.51"
    port => "6379"
    db => "0"
    key => "geoip"
    data_type => "list"
  }
}
 
filter {
        json {
            source => "message"
            remove_field => ["message"]
        }
        geoip {
                source => "clientip"
                target => "geoip"
                database => "/etc/logstash/GeoLite2-City_20190409/GeoLite2-City.mmdb"
                add_field => [ "[geoip][coordinates]", "%{[geoip][longitude]}" ]
                add_field => [ "[geoip][coordinates]", "%{[geoip][latitude]}"  ]
        }
    mutate {
      convert => [ "[geoip][coordinates]", "float"]
        }
}
 
output {
    elasticsearch {
      hosts => ["10.0.0.51:9200"]                #es的服务端
      index => "%{type}_%{+YYYY.MM.dd}"
    }
}

```

