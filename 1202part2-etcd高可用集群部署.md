

# @[toc]

# #  创建三节点etcd数据库集群

# ##  2.3.2创建CA根证书

```bash
在etcd服务和 Kubernetes 服务启用基于 CA 认证的安全机制，需要 CA 证书进行配置
果组织能够提供统一的 CA 认证中心，则直接使用组织颁发的 CA 证书即可 如果没有统
一的 CA 认证中心，则可以通过颁发自签名的 CA 证书来完成安全配置

etcd Kubernetes 在制作 CA 证书时，均需要基于 CA 根证书，本文以为 Kubernetes和
etcd 使用同一套 CA 根证书为例，对 CA 证书的制作进行说明。


CA 证书的制作可以使用 openssl easyrsa cfssl 等工具完成 ，本文以 openssl 为例进
行说明。下面是创建 CA 根证 书的命令，包括私钥文 ca.key 和证书文件 a.crt



1.生成私钥文件
[root@k1 ~]# openssl genrsa -out ca.key 2048
2.生成证书文件
[root@k1 ~]# openssl req -x509 -new -nodes -key ca.key -subj "/CN=10.0.0.61" -days 36500 -out ca.crt

参数：
     -subj: "/CN"的值为master主机名或IP地址
     -days: 设置证书的有效期
将生成的ca.key和ca.crt文件保存在/etc/kubernetes/pki目录下     
```

##  2.3.3  部署安全的 etcd 高可用集群

​          etcd 作为 Kubernetes 集群 的主数据库，在安装 Kubernetes 各服务之前需要首先安装和启动。

​        ###  1.下载etcd二进制文件，配置systemd服务

```bash
1.下载etcd二进制文件，配置systemd服务
https://github.com/coreos/etcd/releases/download/v3.4.17/etcd-v3.4.17-linux-amd64.tar.gz
```

![image-20220123144443673](C:\Users\myworkstation\AppData\Roaming\Typora\typora-user-images\image-20220123144443673.png)

```bash
2.解压缩后得到 etcd etcdctl 文件， 将它们复制 usr/bin 录下。
[root@k1 etcd-v3.4.17-linux-amd64]# cp etcd etcdctl /usr/bin/

3.然后将其部署为一个 system 的服务，创建 systemd 服务配置文件 /usr/lib/systemd/system/etcd.service


[Unit]
Description=etcd key-value store
Documentation=https://github.com/etcd-io/etcd
After=network.target

[Service]
EnvironmentFile=/etc/etcd/etcd.conf
ExecStart=/usr/bin/etcd
Restart=always

[Install]
WantedBy=multi-user.target



参数: EnvironmentFile 指定配置文件的全路径，例如 tc etcd etcd.conf, 其中的参数以
环境变保的格式进行配置。
```

###  2.创建etcd的CA证书

```bash
先创建一个 x509 v3 配置文件 etcd_ssl.cnf 其中 ubjectAltName 参数 alt_names)包
括所有 etcd 主机的 地址，例如：

[root@k1 ~]# cat etcd_ssl.cnf 
[ req ]
req_extensions = v3_req
distinguished_name = req_distinguished_name

[ req_distinguished_name ]

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = @alt_names

[ alt_names ]

IP.1 = 10.0.0.61
IP.2 = 10.0.0.62
IP.3 = 10.0.0.63

然后使用 openssl 命令创建 etcd 的服务端 CA 证书，包括 etcd_ server.key etcd_ server.crt 
文件，将其保存到 /etc /etcd/pki目录下：
[root@k1 ~]# openssl genrsa -out etcd_server.key 2048
[root@k1 ~]# openssl req -new -key etcd_server.key -config etcd_ssl.cnf -subj "/CN=etcd-server" -out etcd_server.csr

[root@k1 ~]# openssl x509 -req -in etcd_server.csr -CA /etc/kubernetes/pki/ca.crt -CAkey /etc/kubernetes/pki/ca.key -CAcreateserial -days 36500 -extensions v3_req -extfile etcd_ssl.cnf -out etcd_server.crt

[root@k1 ~]# mkdir -p /etc/etcd/pki
[root@k1 ~]# mv etcd_server.crt etcd_server.key /etc/etcd/pki


再创建客户端使用的 CA 证书，包括 etcd_client.key etcd_client.crt 文件，也将其保
存到/etc/etcd/pki 目录下，后续供 kube-apiserver 连接 etcd 时使用：

[root@k1 ~]# openssl genrsa -out etcd_client.key 2048
[root@k1 ~]# openssl req -new -key etcd_client.key -config etcd_ssl.cnf -subj "/CN=etcd-client" -out etcd_client.csr

[root@k1 ~]# openssl x509 -req -in etcd_client.csr -CA /etc/kubernetes/pki/ca.crt -CAkey /etc/kubernetes/pki/ca.key -CAcreateserial -days 36500 -extensions v3_req -extfile etcd_ssl.cnf -out etcd_client.crt

[root@k1 ~]# mv etcd_client.crt etcd_client.key /etc/etcd/pki/
```

###  3. etcd参数配置说明

```bash
接下来对 3个etcd 节点进行配置。 etcd 节点的配置方式包括启动参数、环境变量、配置文件等，本例使用环境变量方式将其配置到/etc/etcd/etcd.conf 文件中，供 systemd 服务读取


3个etcd节点将被部署到，10.0.0.61 10.0.0.62 10.0.0.63 三台主机上，配置文件/etc/etcd/etcd.conf内容如下

etcd1节点：
[root@k1 etcd]# cat etcd.conf 
ETCD_NAME=etcd1
ETCD_DATA_DIR=/etc/etcd/data ## /etc/etcd/data的权限必须是700，官方规定


ETCD_CERT_FILE=/etc/etcd/pki/etcd_server.crt
ETCD_KEY_FILE=/etc/etcd/pki/etcd_server.key
ETCD_TRUSTED_CA_FILE=/etc/kubernetes/pki/ca.crt
ETCD_CLIENT_CERT_AUTH=true
ETCD_LISTEN_CLIENT_URLS=https://10.0.0.61:2379
ETCD_ADVERTISE_CLIENT_URLS=https://10.0.0.61:2379

ETCD_PEER_CERT_FILE=/etc/etcd/pki/etcd_server.crt
ETCD_PEER_KEY_FILE=/etc/etcd/pki/etcd_server.key
ETCD_PEER_TRUSTED_CA_FILE=/etc/kubernetes/pki/ca.crt
ETCD_LISTEN_PEER_URLS=https://10.0.0.61:2380
ETCD_INITIAL_ADVERTISE_PEER_URLS=https://10.0.0.61:2380

ETCD_INITIAL_CLUSTER_TOKEN=etcd-cluster
ETCD_INITIAL_CLUSTER="etcd1=https://10.0.0.61:2380,etcd2=https://10.0.0.62:2380,etcd3=https://10.0.0.63:2380"
ETCD_INITIAL_CLUSTER_STATE=new


etcd2节点2：

[root@k2 etcd]# cat etcd.conf 
ETCD_NAME=etcd2
ETCD_DATA_DIR=/etc/etcd/data


ETCD_CERT_FILE=/etc/etcd/pki/etcd_server.crt
ETCD_KEY_FILE=/etc/etcd/pki/etcd_server.key
ETCD_TRUSTED_CA_FILE=/etc/kubernetes/pki/ca.crt
ETCD_CLIENT_CERT_AUTH=true
ETCD_LISTEN_CLIENT_URLS=https://10.0.0.62:2379
ETCD_ADVERTISE_CLIENT_URLS=https://10.0.0.62:2379

ETCD_PEER_CERT_FILE=/etc/etcd/pki/etcd_server.crt
ETCD_PEER_KEY_FILE=/etc/etcd/pki/etcd_server.key
ETCD_PEER_TRUSTED_CA_FILE=/etc/kubernetes/pki/ca.crt
ETCD_LISTEN_PEER_URLS=https://10.0.0.62:2380
ETCD_INITIAL_ADVERTISE_PEER_URLS=https://10.0.0.62:2380

ETCD_INITIAL_CLUSTER_TOKEN=etcd-cluster
ETCD_INITIAL_CLUSTER="etcd1=https://10.0.0.61:2380,etcd2=https://10.0.0.62:2380,etcd3=https://10.0.0.63:2380"
ETCD_INITIAL_CLUSTER_STATE=new


etcd3节点3：
[root@k3 etcd]# cat etcd.conf 
ETCD_NAME=etcd3
ETCD_DATA_DIR=/etc/etcd/data


ETCD_CERT_FILE=/etc/etcd/pki/etcd_server.crt
ETCD_KEY_FILE=/etc/etcd/pki/etcd_server.key
ETCD_TRUSTED_CA_FILE=/etc/kubernetes/pki/ca.crt
ETCD_CLIENT_CERT_AUTH=true
ETCD_LISTEN_CLIENT_URLS=https://10.0.0.63:2379
ETCD_ADVERTISE_CLIENT_URLS=https://10.0.0.63:2379

ETCD_PEER_CERT_FILE=/etc/etcd/pki/etcd_server.crt
ETCD_PEER_KEY_FILE=/etc/etcd/pki/etcd_server.key
ETCD_PEER_TRUSTED_CA_FILE=/etc/kubernetes/pki/ca.crt
ETCD_LISTEN_PEER_URLS=https://10.0.0.63:2380
ETCD_INITIAL_ADVERTISE_PEER_URLS=https://10.0.0.63:2380

ETCD_INITIAL_CLUSTER_TOKEN=etcd-cluster
ETCD_INITIAL_CLUSTER="etcd1=https://10.0.0.61:2380,etcd2=https://10.0.0.62:2380,etcd3=https://10.0.0.63:2380"
ETCD_INITIAL_CLUSTER_STATE=new


```

###  4.启动etcd集群

```bash
基于systemd的配置，3个节点分别启动etcd,并设置开机自启动
systemctl restart etcd && systemctl enable etcd


然后用 etcdctl 客户端命令行工具携带客户端 CA 证书，运行 etcdctl endpoint health
令访问 etcd 集群，验证集群状态是否正常，命令如下:

[root@k1 etcd]# etcdctl \
--cacert=/etc/kubernetes/pki/ca.crt \
--cert=/etc/etcd/pki/etcd_client.crt \
--key=/etc/etcd/pki/etcd_client.key \
--endpoints=https://10.0.0.61:2379,https://10.0.0.62:2379,https://10.0.0.63:2379 endpoint health
https://10.0.0.63:2379 is healthy: successfully committed proposal: took = 10.012288ms
https://10.0.0.62:2379 is healthy: successfully committed proposal: took = 9.298688ms
https://10.0.0.61:2379 is healthy: successfully committed proposal: took = 10.327828ms



结果显示各节点状态均为 "healthy" ，说明 集群正常运行。


至此，一个启用了 HTTPS 3节点 etcd 集群就部署完成了，更多的配嚣参数请参考etcd 官方文档的说明
```



###  5.警告！！！

```bash
etcdctl用于与etcd交互的控制台程序。API版本可以通过ETCDCTL_API环境变量设置为2或3版本。默认情况下，v3.4以上的etcdctl使用v3 API，v3.3及更早的版本默认使用v2 API。

注意：用v2 API创建的任何key将不能通过v3 API查询。同样，用v3 API创建的任何key将不能通过v2 API查询。
```





