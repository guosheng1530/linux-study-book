### Blackbox_exporter

```bash
blackbox_exporter 是 Prometheus 拿来对 http/https、tcp、icmp、dns、进行的黑盒监控工具

## 注意！！
常规的各种exporter都是和需要监控的机器一起安装的,如果需要监控一些tcp端口和七层应用层的状态呢,这个时候就需要黑盒监控了,不需要安装在目标机器上即可从外部去监控。
```

二进制安装

```bash
wget https://github.com/prometheus/blackbox_exporter/releases/download/v0.16.0/blackbox_exporter-0.16.0.linux-amd64.tar.gz
tar zxvf blackbox_exporter-0.16.0.linux-amd64.tar.gz
cd blackbox_exporter-0.16.0.linux-amd64
./blackbox_exporter <flags>

```

blackbox_exporter 有用的参数大概是如下几个

```bash
# ./blackbox_exporter --help
usage: blackbox_exporter [<flags>]

Flags:
  -h, --help                     Show context-sensitive help (also try --help-long and --help-man).
      --config.file="blackbox.yml"  
                                 Blackbox exporter configuration file.
      --web.listen-address=":9115"  
                                 The address to listen on for HTTP requests.

      --log.level=info           Only log messages with the given severity or above. One of: [debug, info, warn, error]

```

启动

```bash
# 默认端口为9115
nohup ./blackbox_exporter --config.file="blackbox.yml" &

```





#### docker安装

由于 Prometheus 所有组件默认时区都使用的 UTC ，所以推荐用 Docker 去运行它

```bash
# 如果你不需要开 debug，请去掉最后的 --log.level=debug
docker run --rm -d -p 9115:9115 \
--name blackbox_exporter \
-v /usr/share/zoneinfo/Asia/Shanghai:/etc/localtime:ro \
-v /data/prometheus/blackbox_exporter/blackbox.yml:/config/blackbox.yml prom/blackbox-exporter:master \ --config.file=/config/blackbox.yml \ 
--log.level=debug

```

blackbox.yml

```bash
# 官方默认的配置文件
modules:
  http_2xx:
    prober: http
  http_post_2xx:
    prober: http
    http:
      method: POST
  tcp_connect:
    prober: tcp
  pop3s_banner:
    prober: tcp
    tcp:
      query_response:
      - expect: "^+OK"
      tls: true
      tls_config:
        insecure_skip_verify: false
  ssh_banner:
    prober: tcp
    tcp:
      query_response:
      - expect: "^SSH-2.0-"
  irc_banner:
    prober: tcp
    tcp:
      query_response:
      - send: "NICK prober"
      - send: "USER prober prober prober :prober"
      - expect: "PING :([^ ]+)"
        send: "PONG ${1}"
      - expect: "^:[^ ]+ 001"
  icmp:
    prober: icmp

```

### 配置

prometheus.yml

HTTP配置

```bash
scrape_configs:
  - job_name: 'blackbox'
    metrics_path: /probe
    params:
      module: [http_2xx]  # 模块对应 blackbox.yml 
    static_configs:
      - targets:
        - http://baidu.com    # http
        - https://baidu.com   # https
        - http://xx.com:8080 # 8080端口的域名
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115  # blackbox安装在哪台机器

```

#### TCP 配置

```bash
  - job_name: blackbox_tcp
    metrics_path: /probe
    params:
      module: [tcp_connect]
    static_configs:
      - targets:
        - 192.168.1.2:280
        - 192.168.1.2:7013

    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 192.168.1.99:9115 # Blackbox exporter.

```

重启 Prometheus ，打开 targets ，即可看到。

借鉴网址：

[Prometheus 使用 blackbox 监控 http tcp - 海口-熟练工 - 博客园 (cnblogs.com)](https://www.cnblogs.com/fsckzy/p/12614176.html)



想查看有哪些指标，则点击 Endpoint 下面的 URL 即可：



HTTP 比较值得关注的有如下几项：

```bash
# 返回的 http 状态码
probe_http_status_code 200
# https 证书过期时间，默认使用 unixtime
probe_ssl_earliest_cert_expiry 1.637745419e+09
# 如果探测成功则为 1，反之为 0
probe_success 1

```

#### 告警规则

```bash
# 以下两条二选一
groups:
  - name: http
    rules:
    - alert: xxx域名解析失败
      expr: probe_success{instance="https://xx.com"} == 0
      for: 1m
      labels:
        severity: "error"
      annotations:
        summary: "xxx域名解析失败"
    - alert: xxx域名解析失败
      expr: probe_http_status_code{instance="https://xx.com"} != 200
      for: 5m
      labels:
        severity: "error"
      annotations:
        summary: "xxx域名解析失败"

```

#### 自定义模块

有时可能对于某些 URL 需要带参数，如 header、body 之类的，就需要自定义一个模块，[官方例子](https://github.com/prometheus/blackbox_exporter/blob/master/example.yml)。

编辑 blackbox.yml

```bash
  http_2xx_wxjj:
    prober: http
    timeout: 5s
    http:
      method: GET
      headers:
        Cookie: JSESSIONID=C123455dfdf
        sid: 41c912344555-24rkjkffd
        appid: 1221kj2h1k3hjk13hk
      body: '{}'

```

编辑 Prometheus.yml

```bash
  - job_name: 'blackbox_wxjl'
    metrics_path: /probe
    params:
      module: [http_2xx_wxjj]  # Look for a HTTP 200 response.
    static_configs:
      - targets:
        - http://192.168.201.173:808/byxxxxx/41234456661f-4357c9?head=APP_GeList&user=%E9%BB%84%E5%AE%15
   # Target to probe with http.

    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 172.18.11.154:9115  # The blackbox exporter's real hostname:port.

```

### 开启 debug

当你觉得自己设置没错，http 状态码却返回不正确，想要调试一下，就需要打开debug。

- 启动时指定 --log.level=debug
- targets 后面带上 &debug=true，即 [http://172.18.11.154:9115/probe?module=http_2xx_wxjj&target=http://192.168.201.173:808/byxxxxx/41234456661f-4357c9?head=APP_GeList&user=黄��&debug=true](http://172.18.11.154:9115/probe?module=http_2xx_wxjj&target=http://192.168.201.173:808/byxxxxx/41234456661f-4357c9?head=APP_GeList&user=%E9%BB%84%E5%AE%15&debug=true)

targets 开启 debug 会比正常链接输出更多信息

```bash

Module configuration:
prober: http
timeout: 5s
http:
    ip_protocol_fallback: true
    method: GET
    headers:
        Cookie: JSESSIONID=C123455dfdf
        appid: 41c912344555-24rkjkffd
        sid: 1221kj2h1k3hjk13hk
    body: '{}'
tcp:
    ip_protocol_fallback: true
icmp:
    ip_protocol_fallback: true
dns:
    ip_protocol_fallback: true

```

### FAQ

**需要安装多少个 blackbox_exporter ？**
理论上只安装一个即可，在特别的网络环境，比如政务云，和第三方对接的时候，只有几台机器开通了网络，那就需要在那几台机器中的其中一台部署 blackbox_exporter，同时 Prometheus.yml 里的 replacement 填上相应的 ip



本文借鉴： [Prometheus 使用 blackbox 监控 http tcp - 海口-熟练工 - 博客园 (cnblogs.com)](https://www.cnblogs.com/fsckzy/p/12614176.html)





**记录一次grafana + prometheus + blackbox_exporter实战**

需求

```bash
ping探活：
19楼出口：115.236.165.162
office vpn 115.236.165.163
20楼出口：115.238.87.90


TCP探活
115.238.87.90:3316
呼叫中心映射地址1： （添加监控机器白名单）
呼叫中心映射地址2： （添加监控机器白名单）
```

二进制部署prometheus

```bash
# 1.下载
wget https://github.com/prometheus/prometheus/releases/download/v2.31.1/prometheus2.31.1.linux-amd64.tar.gz
# 2.解压
[root@db01 app]# tar xf prometheus-2.31.1.linux-amd64.tar.gz
# 3.改名
[root@db01 app]# mv prometheus-2.31.1.linux-amd64 prometheus-2.31.1
# 4.软链接
[root@db01 app]# ln -s /app/prometheus-2.31.1 /app/prometheus
# 5.启动prometheus
[root@db01 /app/prometheus]# nohup ./prometheus &

配置文件内容如下：
prometheus.yml
[root@k1 prometheus]# cat prometheus.yml 
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: "prometheus"

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ["localhost:9090"]
  - job_name: black_box
    static_configs:
      - targets: 
          - 10.0.0.61:9115

  - job_name: port_status
    metrics_path: /probe
    params:
      module: [tcp_connect]
    static_configs:
      - targets:
        - 115.238.87.90:3316
        labels:
            instance: 'port_status'
            group: 'tcp'


    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 10.0.0.61:9115

  - job_name: 115.236.165.162
    metrics_path: /probe
    params:
      module: [icmp]
    static_configs:
      - targets: ['115.236.165.162']
        
        labels:
           instance: '115.236.165.162'
           group: 'node'

    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: 10.0.0.61:9115


  - job_name: 115.236.165.163
    metrics_path: /probe
    params:
      module: [icmp]
    static_configs:
      - targets: ['115.236.165.163']
        
        labels:
           instance: '115.236.165.163'
           group: 'node'

    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: 10.0.0.61:9115

  - job_name: 115.238.87.90
    metrics_path: /probe
    params:
      module: [icmp]
    static_configs:
      - targets: ['115.238.87.90']
        
        labels:
           instance: '115.238.87.90'
           group: 'node'

    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: 10.0.0.61:9115


## 重启prometheus服务，使配置生效
```

**部署blackbox_exporter组件用于具体TCP探活和PING探活**

```bash
# 如果你不需要开 debug，请去掉最后的 --log.level=debug
docker run --rm -d -p 9115:9115 --name blackbox_exporter -v /usr/share/zoneinfo/Asia/Shanghai:/etc/localtime:ro -v /app/blackbox_exporter/blackbox.yml:/config/blackbox.yml prom/blackbox-exporter:master --config.file=/config/blackbox.yml --log.level=debug

```

**部署granfana图形界面展示监控数据**

```bash
[root@k1 ~]# docker run -d -p 3000:3000 grafana/grafana:latest
```

# grafana中加入blackbox_exporter监控数据

```bash
1.登录grafana
访问 http://127.0.0.1:3000,用户名密码都为admin。


2.导入blackbox_exporter模板
此模板为9965号模板，数据源选择Prometheus 模板下载地址 https://grafana.com/grafana/dashboards/9965



3.此模板需要安装饼状图插件 下载地址 https://grafana.com/grafana/plugins/grafana-piechart-panel
安装插件，重启grafana生效。


4.访问grafana
访问 http://127.0.0.1:3000，查看数据。
```



**排坑：**

```bash
Warning: Error fetching server time: Detected 1518.4409999847412 seconds time difference between your browser and the server. Prometheus relies on accurate time and time drift might cause unexpected query results.


##原因：
数据库端的时间和浏览器端的时间不同步导致浏览器端无法正常显示数据，将数据库端的时间与浏览器端的时间进行同步即可。

## 解决：
到装prometheus的机器上同步一下时间
ntpdate time3.aliyun.com
```

