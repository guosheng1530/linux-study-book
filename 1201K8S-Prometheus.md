# kubernetes监控prometheus

## prometheus概述

```bash
Prometheus是一个开源系统监控和警报工具包，最初是在SoundCloud上构建的。自2012年成立以来，许多公司和组织都采用了Prometheus，该项目拥有非常活跃的开发者和用户社区。

Prometheus现在是一个独立的开源项目，独立于任何公司进行维护。为了强调这一点，并澄清项目的治理结构，Prometheus于2016年加入云原生计算基金会，作为继Kubernetes之后的第二个托管项目。

我们可以简单的理解Prometheus是一个监控系统同时也是一个时间序列数据库。

推荐阅读:
官网地址: https://prometheus.io
官方文档: https://prometheus.io/docs/introduction/overview/
GitHub地址: https://github.com/prometheus
```

## prometheus架构

官方文档:  https://prometheus.io/docs/introduction/overview/

```bash
如下图所示，展示了普罗米修斯(prometheus)的建筑和它的一些生态系统组成部分。
# (1)Prometheus server: 
prometheus的服务端，负责收集指标和存储时间序列数据，并提供查询接口。
# (2)exporters:
如果想要监控，前提是能获取被监控端数据，并且这个数据格式必须遵循Prometheus数据模型，这样才能识别和采集，一般使用exporter数据采集器(类似于zabbix_agent端)提供监控指标数据。
exporter数据采集器，除了官方和GitHub提供的常用组件exporter外，我们也可以为自己自研的产品定制exporters组件哟。
# (3)Pushgateway:
短期存储指标数据，主要用于临时性的任务。比如备份数据库任务监控等。
本质上我们可以理解为Pushgateway可以帮咱们监控自定义的监控项，这需要咱们自己编写脚本来推送到Pushgateway端，而后由Prometheus server从Pushgateway去pull监控数据。
换句话说，请不要被官方的架构图蒙骗了，咱们完全可以基于Pushgateway来监控咱们自定义的监控项
# (4)Service discovery:
服务发现，例如我们可以配置动态的服务监控，无需重启Prometheus server实例就能实现动态监控。
# (5)Alertmanager:
支持报警功能，比如可以支持基于邮件，微信，钉钉报警。
据网友反馈该组件在生产环境中存在缺陷，因此我们可以考虑使用Grafana来展示并实现报警功能。
# (6)Prometheus Web UI
Prometheus比较简单的Web控制台，通常我们可以使用grafana来集成做更漂亮的Web展示哟。
温馨提示:
大多数Prometheus组件都是用Go编写的，这使得它们易于构建和部署为静态二进制文件。
```

![image-20211201204646318](https://img2020.cnblogs.com/blog/2409633/202112/2409633-20211201204649095-1093136784.png)

## promtheus部署 K8S方式

```bash
cat > prom-cm.yaml <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: prom-config
  namespace: prom
data:
  prometheus.yml: |
    global:                                 #全局配置
      scrape_interval: 15s                  #抓取数据间隔时间
      scrape_timeout: 15s                   #抓取数据超时时间
    scrape_configs:                         #抓取配置
    - job_name: 'prometheus'                #任务名称
      static_configs:                       #静态配置
      - targets: ['localhost:9090']         #抓取数据节点的IP端口
EOF
```

### PV和PVC

```bash
cat > prom-pv-pvc.yaml <<EOF
apiVersion: v1
kind: PersistentVolume
metadata:
  name: prom-localhost
  labels:
    app: prometheus
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  storageClassName: local-storage
  local:
    path: /data/k8s/prometheus
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - elkstack02
  persistentVolumeReclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: prom-data
  namespace: prom
spec:
  selector:
    matchLabels:
      app: prometheus
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: local-storage
EOF
```

### RBAC

```bash
cat > prom-rbac.yml <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus
  namespace: prom
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
- apiGroups:
  - ""
  resources:
  - nodes
  - services
  - endpoints
  - pods
  - nodes/proxy
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - "extensions"
  resources:
  - ingresses
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - ""
  resources:
  - configmaps
  - nodes/metrics
  verbs:
  - get
- nonResourceURLs:
  - /metrics
  verbs:
  - get
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: prometheus
subjects:
- kind: ServiceAccount
  name: prometheus
  namespace: prom
EOF

```

### Deployment

```bash
cat > prom-dp.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: prom
  labels:
    app: prometheus
spec:
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      serviceAccountName: prometheus
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: prom-data
      - name: config-volume
        configMap:
          name: prom-config
      initContainers:
      - name: fix-permissions
        image: busybox
        command: [chown, -R, "nobody:nobody", /prometheus]
        volumeMounts:
        - name: data
          mountPath: /prometheus
      containers:
      - name: prometheus
        image: prom/prometheus:v2.24.1
        args:
        - "--config.file=/etc/prometheus/prometheus.yml"         # 配置文件路径
        - "--storage.tsdb.path=/prometheus"                      # 数据保存路径
        - "--storage.tsdb.retention.time=24h"                    # 数据保留，默认15天
        - "--web.enable-admin-api"                               # 控制对admin HTTP API访问
        - "--web.enable-lifecycle"                               # 支持热更新
        ports:
        - containerPort: 9090
          volumeMounts:
        - name: config-volume
          mountPath: /etc/prometheus
        - name: data
          mountPath: /prometheus
        resources:
          requests:
            cpu: 100m
            memory: 512Mi
          limits:
            cpu: 100m
            memory: 512Mi
EOF
```

### Service

```bash
cat > prom-svc.yaml <<EOF
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: prom
  labels:
    app: prometheus
spec:
  selector:
    app: prometheus
  ports:
  - name: web
    port: 9090
    targetPort: http
  type: ClusterIP
EOF

```

### ingress

```bash
cat > prom-ingress.yaml <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prometheus
  namespace: prom
  labels:
    app: prometheus
spec:
  rules:
  - host: prom.drz.com
    http:
      paths:
      - path: /
      pathType: ImplementationSpecific
      backend:
        service:
          name: prometheus
          port:
            number: 9090
EOF  
```

## prometheus部署二进制方式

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
# 6.配置
global:
scrape_interval:
设置prometheus采集数据的间隔时间，默认是1分钟。通常该值设置15秒就够用了。学习环境中我们可以将其设置为5秒。如果设置的间隔时间过短，比如设置为1秒，可能会造成更多的存储空间哟。
evaluation_interval:
监控数据规则的评估评论，默认值为每1分钟。通常该值设置每15秒评估一次规则就够用了。举个例子: 假如我们定义的rule(规则)是当内存使用率大于70%就发出报警，那么prometheus会默认15秒来执行这个规则并检查内存的情况。

# Alertmanager configuration(先战略性忽略)
alerting:
  alertmanagers:
  - static_configs:
    - targets:
      # - alertmanager:9093
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"
  
# 抓取数据的配置
scrape_configs:
  job_name:               #定义任务的名称。
  static_configs:         #定义静态的配置，比如使用targets指定要监控的对象。
  file_sd_configs:        #定义基于文件的动态配置，比如使用files指定文件路径，使用refresh_interval指定监控的间隔时间。
```

## 部署node_exporter

```bash
# 1.下载
wget
https://github.com/prometheus/node_exporter/releases/download/v1.3.0/node_exporter1.3.0.linux-amd64.tar.gz
# 2.解压
[root@db01 app]# tar xf node_exporter-1.3.0.linux-amd64.tar.gz
# 3.改名
[root@db01 app]# mv node_exporter-1.3.0.linux-amd64 node_exporter-1.3.0
# 4.软链接
[root@db01 app]# ln -s /app/node_exporter-1.3.0 /app/node_exporter
# 5.启动
[root@db02 node_exporter]# nohup ./node_exporter &
# 6.修改prometheus配置
[root@db01 prometheus]# cat prometheus.yml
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
  - job_name: "db01_node_exporter"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["localhost:9100"]
  - job_name: "db02_node_exporter"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["10.0.0.52:9100"]
  - job_name: "db03_node_exporter"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["10.0.0.53:9100"]
      
      
###注：相同的job_name可以放在一起  targets: ["10.0.0.53:9100","10.0.0.52:9100",localhost:9100,...]
```

![image-20211201213511660](https://img2020.cnblogs.com/blog/2409633/202112/2409633-20211201213514235-213853800.png)

##PQL初识

```bash
node_cpu_seconds_total{cpu="0",mode="idle"} 147471.32
## 组成
key=监控项+条件表达式
           key                                 value
node_cpu_seconds_total{cpu="0",mode="idle"}    147471.32

## mode不是以i开头
node_cpu_seconds_total{instance='10.0.0.52:9100',mode!~'i.*'}

## mode以i 开头
node_cpu_seconds_total{instance='10.0.0.52:9100',mode=~'i.*'}

## 精确匹配
node_cpu_seconds_total{instance='10.0.0.52:9100',mode='idle'}

## 取反精确匹配
node_cpu_seconds_total{instance='10.0.0.52:9100',mode!='idle'}

```

## 配置prometheus的自动发现

```bash
## 容器中启动node_exporter
docker container run -dp 9100:9100 -v "/:/host:ro,rslave" --name=node_exporter quay.io/prometheus/node-exporter --path.rootfs /host

## 容器中启动cAdvisor
docker run --volume=/:/rootfs:ro --volume=/var/run:/var/run:rw --volume=/sys:/sys:ro --volume=/var/lib/docker/:/var/lib/docker:ro --publish=8080:8080 --detach=true --name=cadvisor google/cadvisor:latest

[root@db01 prometheus]# cat prometheus.yml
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
  - job_name: "discorver"
    file_sd_configs:
    - files:
      - zls_node_exporter.yml
      refresh_interval: 5s
  - job_name: "prometheus"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["localhost:9090"]
  - job_name: "db01_node_exporter"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["localhost:9100"]
  - job_name: "db02_node_exporter"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["10.0.0.52:9100"]
  - job_name: "db03_node_exporter"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["10.0.0.53:9100"]
## 自动发现文件
[root@db01 prometheus]# cat zls_node_exporter.yml
[
  {
    "targets": ["10.0.0.52:19100","10.0.0.52:29100"]
  }
]
```

### prometheus数据收集指标类型

```bash
prometheus监控中对于采集过来的数据统一称为metrics数据。
metrics是一种对采样数据的总称，其并不代表一种具体的数据格式，而是一种对于度量计算单位的抽象。当我们需要为某个系统或者某个服务做监控，统计时，就需要用到metrics。

prometheus支持的metrics包括但不限于以下几种常见的类型:
# gauge:
Gauges是最简单的度量指标，只有一个简单的返回值，或者叫瞬时状态。例如，我们想衡量一个待处理队列中任务的个数，这个个数是会变化的。当我们要监控硬盘容量或者内存的使用量，那么就应该使用Gauges的metrics格式来衡量，因为硬盘的容量或者内存的使用量是随时间的推移，不断瞬时且无规则变化的。这种变化没有规律，当前是多少，采集回来的就是多少。
# counter:
Counters就是计数器，从数据量0开始积累计算，在理想情况下，只能是永远的增长，不会降低(一些特殊情况另说,比如说粉丝数,未必就是只增不减.)。比如统计一小时，一天，一周，一个月的用户的访问量，这就是一个累加的操作。
# histograms:
histograms是统计数据的分布情况。比如最小值，最大值，中间值，还有中位数，75百分位，90百分位，95百分位，98百分位，99百分位和99.9百分位的值(percentiles)。很显然，这是一种特殊的metrics数据类型，代表的是一种近似百分比估算数值。
## 举个例子:
如果我们想通过监控的方式抓取当天nginx的access.log，并且想监控用户的访问服务出现的故障时间，我们应该怎么做呢?
## 错误解决方案:
把日志每行的"http_response_time"数值统统采集下来，然后计算一下总的平均值。这是毫无意义的，因为故障发生时间可能只有一小段时间，比如网络延迟放生在12:30-12:40之间，其它时间都是正常的，如果计算总的平均值，则结果看起来会很正常，无法触发报警功能，运维人员可能也不知道这件事情发生了。
## 正确解决方案:
通过Histograms函数，可以分别统计出全部用户的响应时间在0.05秒,1秒,2秒,5秒,10秒的量。这样运维人员就能根据这个值进行报警，分析这些时间的产生原因，从而避免以后类似的问题发生。
# summary:
因为histogram在客户端就是简单的分桶计数，在prometheus服务端基于这么有限的数据做百分位估算，所以的确不是很准确，summary就是解决百分位准确的问题而来的。
```

### K/V的数据形式

```bash
prometheus的数据类型就是依赖于上面提到的metris的类型来计算的。而对于采集回来的数据类型，必须要以一种具体的数据格式供我们查看和使用。
如上图所示，是一个node_exporter被安装和运行在被监控的服务器上后，使用简单的curl命令就可以看到exporter帮我们采集到metrics数据的样子，均是以空格分割的K/V的形式展现和保存的。
如下图所示，请不要忽略以"#"开头的行，每个metric都除了以空格分割的K/V数据外，其上面会最少存在两行注释信息，分别为HELP和TYPE，其中HELP是对该条metric作用的简单描述，而TYPE表示该metric的类型。
```

### PromQL的数据类型

```bash
Prometheus基于指标名称(metrics name)以及附属的标签集(labelset)唯一定义一条时间序列。
  (1)指标名称代表着监控目标上某类可测量数量的基本特征标识;
  (2)标签则是这个基本特征上再次细分的多个可测量维度;
  
PromQL(Prometheus Query Language)是Prometheus Server内置数据查询语言：
  (1)PromQL使用表达式(expression)来表述查询需求;
  (2)根据其使用的指标和标签，以及时间范围，表达式的查询请求可灵活地覆盖在一个或多个时间序列的一定范围内的样本之上，甚至是只包含单个时间序列的单个样本;
  
基于PromQL表达式，用户可以针对指定的特征及其细分的维度进行过滤，聚合，统计等运算而产生期望的计算结果。

PromQL的表达式中支持以下四种数据类型:
# 即时向量(Instant Vector):
特定或全部的时间序列集合上，具有相同时间戳的一组样本称为即时向量。
# 范围向量(Range Vector):
特定或全部的时间序列集合上，在指定的同一范围内的所有样本值。
# 标量(Scalar):
一个浮点型的数据值。
# 字符串(String)：
支持使用单引号，双引号或反引号进行引用，但反引号中不会转移字符进行转义。
```

## prometheus常用函数

### increase函数

```bash
increase函数:
在prometheus中是用来针对Counter这种持续增长的数值，截取其中的一段时间的增量。

举个例子:
# increase(node_cpu_seconds_total[1m]):
获取CPU总使用时间在1分钟内的增量，计算的是1分钟内增加的总量。在实际工作中，我们的服务器通常是多核的，因此这个采集的是所有核心的值哟。
# increase(node_cpu_seconds_total{instance="10.0.0.101:9100"}[100m]):
我们也可以借助标签选择器过滤查看某个服务器实例的配置.
```

### sum函数

```bash
sum函数:
顾名思义，主要是起到加和的作用。

举个例子:
# sum(increase(node_cpu_seconds_total[1m])):
在"increase(node_cpu[1m])"外面套用一个sum函数就可以把所有CPU核心数在1分钟内的增量做一个累加。
```

### by函数

```bash
by函数:
将数据进行分组，类似于MySQL的"group by"。

举个例子:
# by (instance):
这里的"instance"代表的是机器名称，意思是将数据按照instance标签进行强行拆分。该函数通常会和sum函数搭配使用，比如"(sum(increase(node_cpu_seconds_total[1m])) by (instance))",表示把sum函数中累加和按照"instance"(机器名称)强行拆分成多组数据。当然，如果只有一个机器名称的话，你会发现只有一组数据，因此从结果上可能看不到明显的变化哟。

温馨提示:
	instance是node_exporter内置的标签，当然，我们也可以自定义标签，比如根据生产环境中不同的集群添加
相应的标签。比如基于自定义的"cluster_name"标签进行分组等。
```

### rate函数

```bash
rate函数:
它的功能是按照设置的一个时间段，取counter在这个时间段中的平均每秒的增量。因此是专门搭配counter类型数据使用的函数。

举个例子:
# rate(node_cpu_seconds_total[1m]):
获取CPU总使用时间在1分钟内的增加的总量并除以60秒，计算的是每秒的增量。
# rate(node_network_receive_bytes_total[1m]):
获取一分钟内网络接收的总量。查看的时间越短，某一瞬间的突起或降低在成图的时候会体现的更细致，更铭感。
# rate(node_network_receive_bytes_total[20m])
获取二十分钟内网络接收的总量。查看的时间越长，那么当发生瞬间的突起或降低时候，会显得平缓一些，因为取得时间段越长会把波峰波谷都给平均消下去了。

increase函数和rate函数如此相似如何选择?
# (1)对于采集频率较低的数据采用建议使用increase函数，因为使用rate函数可能会出现断点(比如按照5分钟采样数据量较小的场景，以采集硬盘可用容量为例，可能会出现某次采集数据未采集到的情况，因为会按照平均每秒来计算最终的增量)的情况;
# (2)对于采集频率较高的数据采用建议使用rate函数，比如对CPU，内存，网络流量等都可以基于rate函数来采样，当然，硬盘也是可以用rate函数来采样的哟;

温馨提示:
在实际工作中，我们取监控频率为1分钟还是5分钟这取决与我们对于监控数据的敏感程度来挑选。
```

### topk函数

```bash
topk函数:
取前几位的最高值。实际使用的时候一般会用该函数进行瞬时报警，而不是为了观察曲线图。

举个例子:
# topk(3,rate(node_cpu_seconds_total[1m])):
获取CPU总使用时间在1分钟内的增加的总量并除以60秒，计算的是每秒的数量。并只查看top3。

温馨提示:
如下图所示，我们通常使用topk只会关注"Console"中的瞬时结果，不太会关心Graph的出图效果，因为关注他并没有太大意义，存在太多的断点啦！下图之所以会出现中断的情况，是因为在20分钟内这一刻的数据其并没有排进top3，自然就会出现断点的状况。
```

### count函数

```bash
count函数:
把数值符合条件的，输出数目进行累计加和。一般用它进行一些模糊的监控判断。
比如说企业中有100台服务器，那么只有10台服务器CPU使用率高于80%的时候，这个时候不需要报警，当符合80%CPU的服务器数量超过70台的时候那么就触发报警。

举个例子:
# count(zls_tcp_wait_conn > 500):
我们假设zls_tcp_wait_conn是咱们自定义的KEY，上述案例是找出当前(或者历史的)当前TCP等待数大于500的机器数量。
```

prometheus的其它函数自行阅读官网: https://prometheus.io/docs/prometheus/latest/querying/functions/

## 自定义监控pushgateway

```bash
# 1.下载
wget https://github.com/prometheus/pushgateway/releases/download/v1.4.2/pushgateway1.4.2.linux-amd64.tar.gz
# 2.解压
[root@db01 app]# tar xf pushgateway-1.4.2.linux-amd64.tar.gz
# 3.改名
[root@db01 app]# mv pushgateway-1.4.2.linux-amd64 pushgateway-1.4.2
# 4.软链接
[root@db01 app]# ln -s /app/pushgateway-1.4.2 /app/pushgateway
# 5.启动
[root@db01 pushgateway]# nohup ./pushgateway &
```

### 容器运行时间监控

```bash
#!/bin/bash
instance_name=`hostname -f | cut -d '.' -f 1` # 以点号作为分割只取第一段作为本机的主机标签
# 要求机器名不能是"localhost"不然标签就没有区分了
if [ $instance_name == "localhost" ]
    then
        echo "Must FQDN hostname"
        exit
fi
# 获取所有运行的容器名称
allname=`docker ps --format "{{.Names}}"`
function dockerruntime(){
    # 获取各个容器的启动时间
    t=`docker inspect -f '{{.State.StartedAt}}' $1`
    # 将时间转成时间戳
    t1=`date +%s -d "$t"`
    # 获取当前时间的时间戳
    t2=`date +%s`
    # 计算运行时间
    let tt=$t2-$t1
    echo $tt
    return $tt
}
# 将需要往pushgateway上传的数据写入"zls_temp.log"文件
echo """# TYPE docker_runtime gauge
# HELP docker_runtime time sec""" > zls_temp.log
for i in ${allname}
do
    t=`dockerruntime $i`
    echo "zls_docker_runtime{name=\"$i\"} $t" >> zls_temp.log # 格式化写入数据
done
# 修改地址和参数名向特定的url上传数据，数据在zls_temp.log文件中
curl --data-binary "@zls_temp.log" http://10.0.0.52:9091/metrics/job/docker_runtime/instance/$instance_name
```

### TCP状态监控

```bash
cat > tcp_conn.sh <<'EOF'
#!/bin/bash
#instance_name=`hostname -i` # 该指令要求hosts文件必须有解析
# instance_name=`hostname -f | cut -d '.' -f 1` # 以点号作为分割只取第一段作为本机的主机标签
INSTANCE_NAME=`hostname -s`
# 要求机器名不能是"localhost"不然标签就没有区分了
if [ $INSTANCE_NAME == "localhost" ]
  then
    echo "Must FQDN hostname"
    exit
fi
# 定义Prometheus抓取的KEY值，用于保存TCP的wait状态相关的连接(connections)
METRICS_NAME="zls_tcp_conn"
# 通过netstat工具抓取connected链接的数量
TCP_CONN_VALUE=`netstat -an| grep -i connected | wc -l`
# 发送数据
echo "$METRICS_NAME $TCP_CONN_VALUE" | curl --data-binary @- http://10.0.0.52:9091/metrics/job/sh-linux/instance/$INSTANCE_NAME
EOF
```

### 监控文件描述符

```bash
# (1)编写脚本
[root@docker201.zls.com ~]# cat /oldboy/softwares/pushgateway/script/network_delay.sh
#!/bin/bash
#instance_name=`hostname -i` # 该指令要求hosts文件必须有解析
instance_name=`hostname -f | cut -d '.' -f 1` # 以点号作为分割只取第一段作为本机的主机标签
# 要求机器名不能是"localhost"不然标签就没有区分了
if [ $instance_name == "localhost" ]
    then
        echo "Must FQDN hostname"
        exit
fi
# 指定需要ping的主机
monitoring_site="www.zls.com"
# 获取丢包率相关字段
# -q:
# 安静模式ping，即不输出每次ping的返回的中间结果，仅返回最终的结果。
# -A:
# 启用并行的ping效果，可以加快ping的处理过程。
# -s:
# 一个ping包的大小。
# -W:
# 执行ping命令最大的延迟等待时间(timeout),以ms为单位。
# -c:

# 发送多少个数据包。
package_loss_rate=`timeout 5 ping -q -A -s 500 -W 1000 -c 100 $monitoring_site | grep transmitted | awk '{print $6}'`
# 获取延迟情况的相关字段(本质上是执行ping命令所耗费的时间哟~)
delay_time=`timeout 5 ping -q -A -s 500 -W 1000 -c 100 $monitoring_site | grep transmitted | awk '{print $10}'`

# 获取数字类型
package_loss_rate_number=`echo $package_loss_rate | sed "s/%//g"`
delay_time_number=`echo $delay_time | sed "s/ms//g"`

# 将数据上传到pushgateway
echo "zls_linux_package_loss_rate_$instance_name $package_loss_rate_number" | curl --
data-binary @- http://docker201.zls.com:9091/metrics/job/zls_linux_package_loss_rate/instance/localhost:9092
echo "zls_linux_delay_time_$instance_name $delay_time_number" | curl --data-binary @- http://docker201.zls.com:9091/metrics/job/zls_linux_package_loss_rate/instance/localhost:9092

# (2)编写周期性任务
[root@docker201.zls.com ~]# crontab -l
...
*/10 * * * * /oldboy/softwares/pushgateway/script/network_delay.sh
[root@docker201.zls.com ~]#
# (3)在Prometheus server中查看KEY
zls_linux_package_loss_rate_docker201
zls_linux_delay_time_docker201

```

## alertmanager实战案例

```bash
1.下载:  https://prometheus.io/download/#alertmanager
[root@docker201.oldboyedu.com ~]# tar xf alertmanager-0.22.2.linux-amd64.tar.gz -C /oldboy/softwares/

[root@docker201.oldboyedu.com ~]# cd /oldboy/softwares/
[root@docker201.oldboyedu.com /oldboy/softwares]# ln -sv alertmanager-0.22.2.linuxamd64 alertmanager
"alertmanager" -> "alertmanager-0.22.2.linux-amd64"

```

### 修改alertmanager的配置文件

```bash
global:
resolve_timeout: 5m
smtp_from: 'xxxxxxxx@qq.com'
smtp_smarthost: 'smtp.qq.com:465'
smtp_auth_username: 'xxxxxxxx@qq.com'
smtp_auth_password: 'xxxxxxxxxxxxxxx'
smtp_require_tls: false
smtp_hello: 'qq.com'
route:
group_by: ['alertname']
group_wait: 5s
group_interval: 5s
repeat_interval: 5m
receiver: 'email'
receivers:
- name: 'email'
email_configs:
- to: 'xxxxxxxx@qq.com'
send_resolved: true
inhibit_rules:
- source_match:
severity: 'critical'
target_match:
severity: 'warning'
equal: ['alertname', 'dev', 'instance']
相关参数说明:
global:
resolve_timeout:
解析超时时间。
smtp_from:
发件人邮箱地址。
smtp_smarthost:
邮箱的服务器的地址及端口，例如: 'smtp.qq.com:465'。
smtp_auth_username:
发送人的邮箱用户名。
smtp_auth_password:
发送人的邮箱密码。
smtp_require_tls:
是否基于tls加密。
smtp_hello:
邮箱服务器，例如: 'qq.com'。
route:
group_by: ['alertname']
group_wait: 5s
group_interval: 5s
repeat_interval:
重复报警的间隔时间，如果没有解即报警问题，则会间隔指定时间一直触发报警，比如:5m。
receiver:
采用什么方式接收报警，例如'email'。
receivers:
- name:
定义接收者的名称，注意这里的name要和上面的route对应，例如: 'email'
email_configs:
- to:
邮箱发给谁。
send_resolved: true
inhibit_rules:
- source_match:
severity:
匹配报警级别，例如: 'critical'。
target_match:
severity: 'warning'
equal: ['alertname', 'dev', 'instance']
```

### 修改环境变量并后台启动alertmanager服务

```bash
```





