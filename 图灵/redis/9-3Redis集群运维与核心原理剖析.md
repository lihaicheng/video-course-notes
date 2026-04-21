# redis集群
![](.topwrite/assets/image_1732017081921.png)
把原来放在一个master的数据分散到多个master，各个master中的数据不重叠。
把多个master的内存总数，划分16384个hash slot（哈希槽）然后把1-a/a-b/b-16384分别归属给各个master，数据需要存取时，首先通过hash算法把数据映射到某个hash slot，进一步就可以确定归属哪个master。由客户端决定分到哪个slot。

# 哨兵和redis集群对比
哨兵模式存在瞬断的情况，一段时间不能提供服务。
让所有数据放在一套主从集群上，有数据量过大，导致备份性能低下的问题。
## 没有完全解决瞬断问题
比哨兵模式好一些，因为只有部分分片会有瞬断问题，没有挂主节点的集群不受影响。
## 数据量过大问题被解决
可以横向扩展，理论上可以扩展到上万，但是官方推荐不超过1000，因为gossip协议完成同步时间随节点数指数增加。

# Redis集群节点间的通信机制

## redis cluster节点间采取gossip协议进行通信

## 集中式和gossip
维护集群的元数据（集群节点信息，主从角色，节点数量，各节点共享的数据等）有两种方式：集中式和gossip

### 集中式：

优点在于元数据的史新和读取，时效性非常好，一旦元数据出现变史立即就会更新到集中式的存储中，其他节点读取的时候立即就可以立即感知到；不足在于所有的元数据的史新压力全部集中在一个地方，可能导致元数据的存储压力。很多中间件都会借助zookeeper集中式存储元数据。

### gossip:
是最终一致性，不是强一致性

# Redis集群选举原理分析

> redis集群自身就拥有选举能力，当某个master挂掉之后，谁拥有投票权？其他master。

当slave发现自己的master变为FAIL状态时，便尝试进行Failover，以期成为新的master。由于挂掉的master可能会有多个slave，从而存在多个slave竞争成为master节点的过程。

其过程如下：

1. slave发现自己的master变为FAIL
2. ﻿﻿将自己记录的集群currentEpoch加1，井广播FAILOVER\_AUTH\_REQUEST 信息
3. ﻿﻿其他节点收到该信息，只有master响应（只有master有投票权），判断请求者的合法性，并发送FAILOVER\_AUTH\_ACK，对每一个epoch只发送一次ack
4. ﻿﻿尝试failover的slave收集master返回的FAILOVER\_AUTH\_ACK
5. slave收到超过半数master的ack后变成新Master（这里解释了集群为什么至少需要三个主节点，如果只有两个，当其中一个挂了，只剩一个主节点是不能选举成功的）
6. slave广播Pong消息通知其他集群节点。

从节点并不是在主节点一进入 FAIL 状态就马上尝试发起选举，而是有一定延迟，一定的延迟确保我们等待FAIL状态在集群中传播，slave如果立即尝试选举，其它masters或许尚末意识到FAIL状态，可能会拒绝投票

•延迟计算公式：

DELAY = 500ms + random(0 \~ 500ms) + SLAVE\_RANK \* 1000ms

•SLAVE\_RANK表示此slave已经从master复制数据的总量的rank。Rank越小代表已复制的数据越新。这种方式下，持有最新数据的slave将会首先发起选举（理论上）。

# 集群脑裂数据丢失问题

redis集群没有过半机制会有脑裂问题，网络分区导致脑裂后多个主节点对外提供写服务，一旦网络分区恢复，会将其中一个主节点变为从节点，这时会有大量数据丢失。

规避方法可以在redis配置里加上参数（这种方法不可能百分百避免数据丟失，参考集群leader选举机制）：

```
min-slaves-to-write 1 //写数据成功录少同步的slave数量，这个数量可以模仿大于半数机制配置，比如集群总共三个节点可以配買1，加上leader就是2，超过了半数
```

注意：这个配置在一定程度上会影响集群的可用性，比如slave要是少于1个，这个集群就算leader正常也不能提供服务了，需愛具体场景权衡选择。

# CAP分析
一致性（Consistency）、可用性（Availability）和分区容忍性（Partition tolerance）

redis是一个AP架构，如果丢少量数据是没问题的，会出现缓存不能命中，只需要去mysql取数据即可。
zookeeper是CP架构。zk就是用来做多节点架构一致性协调的。他本身就是为了保障别的集群的一致性，所以自身的一致性就非常重要。

> *ZooKeeper*是一个分布式的，开放源码的分布式应用程序协调服务，是Google的Chubby一个开源的实现，是Hadoop和Hbase的重要组件。它是一个为分布式应用提供一致性服务的软件，提供的功能包括：配置维护、域名服务、分布式同步、组服务等。--百度百科


# 集群是否完整才能对外提供服务

当redis.conf的配置cluster-require-full-coverage为no时，表示当负责一个插槽的主库下线目没有相应的从库进行故障复时，集群仍然可用，如果为yes则群不可用。

# Redis集群为什么至少需要三个master节点，并且推荐节点数为奇数？

因为新master的选举需要大于半数的集群master节点同意才能选举成功，如果只有两个master节点，当其中一个挂了，是达不到选举新master的条件的。

奇数个master节点可以在满足选举该条件的基础上节省一个节点，比如三个master节点和四个master节点的集群相比，大家如果都挂了一个master节点都能选举新master节点，如果都挂了两个master节点都没法选举新master节点了，所以奇数的master节点更多的是从节省机器资源角度出发说的。

# 哨兵leader选举流程

当一个master服务器被某sentinel视为下线状态后，该sentinel会与其他sentinel协商选出sentinel的leader进行故障转移工作。每个发现master服务器进入下线的sentineI都可以要求其他sentinel选自己为sentinel的leader，选举是先到先得，同时每个sentinel每次选举都会自增配置纪元（选举周期），每个纪元中只会选择一个sentinel的leader。如果所有超过一半的sentinel选举某sentine！作为leader。之后该sentine进行故障转移操作，从存活的slave中选举出新的master，这个选举过程跟集群的master选举很类似。

哨兵集群只有一个哨兵节点，redis的主从也能正常运行以及选举master，如果master挂了，那唯一的那个哨兵节点就是哨兵leader了，可以正常选举新master。

不过为了高可用一般都准荐至少部署三个哨兵节点。为什么推荐奇数个哨兵节点原理跟集群奇数个master节点类似。
