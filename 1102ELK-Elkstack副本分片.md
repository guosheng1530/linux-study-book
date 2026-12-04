

# ES副本分片

## 什么是副本分片

副本分片的主要目的就是了故障转移，如果持有主分片的节点挂掉了，一个副本分片就会晋升为主分片的角色。 

在索引写入时，副本分片做着与主分片相同的工作。新文档首先被索引进主分片然后再同步到其它所有的副本分片。 增加副本数并不会增加索引容量。 

无论如何，副本分片可以服务于读请求，如果你的索引也如常见的那样是偏向查询使用的，那你可以通过增加副本的 数目来提升查询性能，但也要为此，增加额外的硬件资源。

## ES内部分片处理机制

### 逆向索引

与传统的数据库不同，在Elasticsearch中，每个字段里面的每个单词都是可以被搜索的。如teacher：“zls，bgx， lidao，oldboy，alex”我们在搜索关键字oldboy时，所有包含oldboy的文档都会被匹配到Elasticsearch的这个特性也 叫做全文搜索。 

为了支持这个特性，Elasticsearch中会维护一个叫做“invertedindex”（也叫逆向索引）的表，表内包含了所有文档中 出现的所有单词，同时记录了这个单词在哪个文档中出现过。 

随意搜索任意一个单词，Elasticsearch只要遍历一下这个表，就可以知道有些文档被匹配到了。 

逆向索引里面不止记录了单词与文档的对应关系，它还维护了很多其他有用的数据。如：每个文档一共包含了多少个 单词，单词在不同文档中的出现频率，每个文档的长度，所有文档的总长度等等。这些数据用来给搜索结果进行打 分，如搜索zls时，那么出现zls这个单词次数最多的文档会被优先返回，因为它匹配的次数最多，和我们的搜索条件 关联性最大，因此得分也最多。

### 逆向索引不可变

1.没有必要给逆向索引加锁，因为不允许被更改，只有读操作，所以就不用考虑多线程导致互斥等问题。 

2.索引一旦被加载到了缓存中，大部分访问操作都是对内存的读操作，省去了访问磁盘带来的io开销。 

3.因为逆向索引的不可变性，所有基于该索引而产生的缓存也不需要更改，因为没有数据变更。 

4.使用逆向索引可以压缩数据，减少磁盘io及对内存的消耗。

### segment

1.新增的文档首先会被存放在内存的缓存中 

2.当文档数足够多或者到达一定时间点时，就会对缓存进行commit 

- a. 生成一个新的segment，并写入磁盘 
- b. 生成一个新的commit point，记录当前所有可用的segment 
- c. 等待所有数据都已写入磁盘 

3.打开新增的segment，这样我们就可以对新增的文档进行搜索了

4.清空缓存，准备接收新的文档

## ES合理使用副本分片

### 名词介绍

大多数ElasticSearch用户在创建索引时通用会考虑一个重要问题是:我需要创建多少个分片? 

分片分配是个很重要的概念, 很多用户对如何分片都有所疑惑, 当然是为了让分配更合理. 在生产环境中, 随着数据集的 增长, 不合理的分配策略可能会给系统的扩展带来严重的问题。 

同时, 这方面的文档介绍也非常少。很多用户只想要明确的答案而不仅仅一个数字范围, 甚至都不关心随意的设置可能 带来的问题。 

首先，我们需要了解ES中以下几个名词，是做什么的：

 <font color=yellow>**集群(cluster):**</font>由一个或多个节点组成, 并通过集群名称与其他集群进行区分

 <font color=yellow>**节点(node):**</font>单个ElasticSearch实例. 通常一个节点运行在一个隔离的容器或虚拟机中 

<font color=yellow>**索引(index):**</font>在ES中, 索引是一组文档的集合（就是我们所说的一个日志）

  <font color=yellow>**分片(shard):**</font>因为ES是个分布式的搜索引擎, 所以索引通常都会分解成不同部分, 而这些分布在不同节点的数据就是分 片. ES自动管理和组织分片, 并在必要的时候对分片数据进行再平衡分配, 所以用户基本上不用担心分片的处理细节， 一个分片默认最大文档数量是20亿.

 <font color=yellow>**副本(replica):**</font>ES默认为一个索引创建5个主分片, 并分别为其创建一个副本分片. 也就是说每个索引都由5个主分片成 本, 而每个主分片都相应的有一个copy. 

对于分布式搜索引擎来说, 分片及副本的分配将是高可用及快速搜索响应的设计核心.主分片与副本都能处理查询请求, 它们的唯一区别在于只有主分片才能处理索引请求.

### 谨慎分片

如果真的担心数据的快速增长, 我们建议你多关心这条限制: ElasticSearch推荐的最大JVM堆空间是30~32G, 所以把你 的分片最大容量限制为30GB, 然后再对分片数量做合理估算. 例如, 你认为你的数据能达到200GB, 我们推荐你最多分 配7到8个分片. 

总之, 不要现在就为你可能在三年后才能达到的10TB数据做过多分配. 如果真到那一天, 你也会很早感知到性能变化的. 

尽管本部分并未详细讨论副本分片, 但我们推荐你保持适度的副本数并随时可做相应的增加. 如果你正在部署一个新的 环境, 也许你可以参考我们的基于副本的集群的设计.这个集群有三个节点组成, 每个分片只分配了副本. 不过随着需求 变化, 你可以轻易的调整副本数量. 

对大数据集, 我们非常鼓励你为索引多分配些分片--当然也要在合理范围内. 上面讲到的每个分片最好不超过30GB的 原则依然使用. 

不过, 你最好还是能描述出每个节点上只放一个索引分片的必要性. 在开始阶段, 一个好的方案是根据你的<font color=yellow>**节点数量按 照1.5~3倍**</font>的原则来创建分片. 例如：如果你有<font color=yellow>**3**</font>个节点, 则推荐你创建的分片数最多不超过<font color=yellow>**9(3x3)**</font>个. 

随着数据量的增加,如果你通过集群状态API发现了问题,或者遭遇了性能退化,则只需要增加额外的节点即可. ES会自动 帮你完成分片在不同节点上的分布平衡. 

再强调一次, 虽然这里我们暂未涉及副本节点的介绍, 但上面的指导原则依然使用: **是否有必要在每个节点上只分配一 个索引的分片. 另外, 如果给每个分片分配1个副本, 你所需的节点数将加倍. 如果需要为每个分片分配2个副本, 则需要 3倍的节点数**

## 分片实战

```BASH
#在每个节点上执行，分配1个副本6个分片
[root@elkstack01 ~]# curl -XPUT 10.0.0.81:9200/_template/my_template -d'
{    "template": "*",
     "settings": {
        "index": {
            "number_of_shards": 6,
            "number_of_replicas": 1
        }
     }
}'

$返回值为true，执行成功：{"acknowledged":true}


####注意：在分片之前就已经有的日志索引文件是无法增加分片的
```

分配前：

![image-20211102180734678](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211102180737666-127824866.png)

分配后：

![image-20211102190019501](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211102190021567-1416588903.png)

```bash
[root@elk01 ~]# curl –s -X GET http://10.0.0.81:9200/_cluster/health?pretty=true
curl: (6) Could not resolve host: xn--s-5gn; Unknown error
{
  "cluster_name" : "elkstack",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 2,
  "number_of_data_nodes" : 2,
  "active_primary_shards" : 11,
  "active_shards" : 22,
  "relocating_shards" : 0,
  "initializing_shards" : 0,
  "unassigned_shards" : 0,
  "delayed_unassigned_shards" : 0,
  "number_of_pending_tasks" : 0,
  "number_of_in_flight_fetch" : 0,
  "task_max_waiting_in_queue_millis" : 0,
  "active_shards_percent_as_number" : 100.0
}


#编写python脚本
[root@elk01 ~]# vim es_cluster_status.py
#!/usr/bin/env python
#coding:utf-8
#Author:_DriverZeng_
#Date:2017.02.12
 
import smtplib
from email.mime.text import MIMEText
from email.utils import formataddr
import subprocess
body = ""
false = "false"
clusterip = "10.0.0.81"
obj = subprocess.Popen(("curl -sXGET http://"+clusterip+":9200/_cluster/health?pretty=true"),shell=True, stdout=subprocess.PIPE)
data =  obj.stdout.read()
data1 = eval(data)
status = data1.get("status")
if status == "green":
    print "\033[1;32m 集群运行正常 \033[0m"
elif status == "yellow":
    print "\033[1;33m 副本分片丢失 \033[0m"
else:
    print "\033[1;31m 主分片丢失 \033[0m"
 
#执行结果如下
[root@elk01 ~]# python es_cluster_status.py
集群运行正常
```

web页面分析：http://10.0.0.81:9100/

![image-20211102204232808](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211102204237162-837233514.png)

![image-20211102204806023](https://img2020.cnblogs.com/blog/2409633/202111/2409633-20211102204810904-714710218.png)

### 主节点和副本节点的区别

**主节点**的职责： 统计各node节点状态信息、集群状态信息统计、索引的创建和删除、索引分配的管理、关闭node节点等。

 **副本节点**的职责： 同步数据，等待机会成为Master（当主节点宕机或者重启时）。

