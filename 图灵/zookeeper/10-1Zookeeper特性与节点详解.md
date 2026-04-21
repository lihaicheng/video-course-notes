# 目录
1. 1. ﻿﻿﻿什么是Zookeeper
2. ﻿﻿﻿Zookeeper核心概念
3. ﻿﻿﻿Zookeeper实操
4. ﻿﻿﻿Zookeeper ACLs权限控制
5. ZooKeeper 内存数据和持久化


在了解Zookeeper之前，需要对分布式相关知识有一定了解，什么是分布式系统呢？通常情况下，单个物理节点很容易达到性能，计算或者容量的瓶颈，所以这个时候就需要多个物理节点来共同完成某项任务，一个分布式系统的本质是分布在不同网络或计算机上的程序组件，彼此通过信息传递来协同工作的系统，而Zookeeper正是一个分布式应用协调框架，在分布式系统架构中有广泛的应用场景。

# 1\. 什么是Zookeeper？

官方文档上这么解释zookeeper，它是一个分布式协调框架，是Apache Hadoop 的一个子项目，它主要是用来解决分布式应用中经常遇到的一些数据管理问题，如：统一命名服务、状态同步服务、集群管理、分布式应用配置项的管理等。
![](.topwrite/assets/image_1733108040654.png)
# 2. Zookeeper 核心概念
上面的解释有点抽象，同学们暂时可以理解为 Zookeeper 是一个用于存储少量数据的基于内存的数据库，主要有如下两个核心的概念：文件系统数据结构+监听通知机制。
## 2.1、文件系统数据结构
Zookeeper维护一个类似文件系统的数据结构：
![](.topwrite/assets/image_1733108210928.png)
每个子目录项都被称作为 znode（目录节点），和文件系统类似，我们能够自由的增加、删除znode，在一个znode下增加、删除子znode。

有四种类型的znode（老版本4种，新版本6种）：
1、PERSISTENT-持久化目录节点

客户端与zookeeper断开连接后，该节点依旧存在，只要不手动删除该节点，他将永远存在

2、 PERSISTENT\_SEQUENTIAL-持久化顺序编号目录节点

客户端与zookeeper断开连接后，该节点依旧存在，只是Zookeeper给该节点名称进行顺序编号

3、EPHEMERAL-临时目录节点

客户端与zookeeper断开连接后，该节点被删除

4、EPHEMERAL\_SEQUENTIAL-临时顺序编号目录节点

客户端与zookeeper断开连接后，该节点被删除，只是Zookeeper给该节点名称进行顺序编号

5、 ﻿﻿﻿Container 节点（3.5.3 版本新增，如果Container节点下面没有子节点，则Container节点在未来会被Zookeeper自动清除，定时任务默认60s检查一次）
> 分布式锁就是基于容器节点实现的

6、﻿﻿﻿TTL 节点（默认禁用，只能通过系统配置 zookeeper.extendedTypesEnabled=true 开启，不稳定）

![](.topwrite/assets/image_1733108561518.png)


## 2.2、监听通知机制

客户端注册监听它关心的任意节点，或者目录节点及递归子目录节点

1. ﻿﻿如果注册的是对某个节点的监听，则当这个节点被删除，或者被修改时，对应的客户端将被通知
2. ﻿﻿﻿如果注册的是对某个目录的监听，则当这个目录有子节点被创建，或者有子节点被删除，对应的客户端将被通知
3. ﻿﻿如果注册的是对某个目录的递归子节点进行监听，则当这个目录下面的任意子节点有目录结构的变化（有子节点被创建，或被删除）或者根节点有数据变化时，对应的客户端将被通知。

注意：所有的通知都是一次性的，及无论是对节点还是对目录进行的监听，一旦触发，对应的监听即被移除。递归子节点，监听是对所有子节点的，所以，每个子节点下面的事件同样只会被触发一次。

# 3. ﻿﻿﻿Zookeeper实操
```
create /test1        # 创建/test1节点
create /test2 abc    # 创建带数据的节点
```

临时节点不能创建子节点。

# 4\. Zookeeper 的 ACL 权限控制（Access Control List）

Zookeeper 的ACL权限控制，可以控制节点的读写操作，保证数据的安全性，Zookeeper ACL 权限设置分为3部分组成，分别是：**权限模式**（Scheme）、**授权对象**（ID）、**权限信息**（Permission）。最终组成一条例如"scheme:id:permission"格式的 ACL 请求信息。下面我们具体看一下这3部分代表什么意思：

## **权限模式**（Scheme）：
用来设置 ZooKeeper 服务器进行权限验证的方式。ZooKeeper 的权限验证方式大体分为两种类型：

一种是**范围验证**。所谓的范围验证就是说 ZooKeeper 可以针对一个IP 或者一段IP 地址授予某种权限。比如我们可以让一个IP 地址为"ip:192.168.0.110"的机器对服务器上的某个数据节点具有写入的权限。或者也可以通过"ip:192.168.0.1/24"给一段IP 地址的机器赋权。

另一种权限模式就是**口令验证**，也可以理解为用户名密码的方式。在 ZooKeeper 中这种验证方式是Digest 认证，而 Digest 这种认证方式首先在客户端传送"username:password”这种形式的权限表示符后，ZooKeeper 服务端会对密码 部分使用 SHA-1 和 BASE64 算法进行加密，以保证安全性。

还有一种Super权限模式，Super可以认为是一种特殊的 Digest 认证。具有 Super 权限的客户端可以对 ZooKeeper 上的任意数据节点进行任意操作。

## **授权对象**（ID）

授权对象就是说我们要把权限赋予谁，而对应于 4 种不同的权限模式来说，如果我们选择采用IP 方式，使用的授权对象可以是一个IP 地址或IP地址段；而如果使用 Digest 或 Super 方式，则对应于一个用户名。如果是 World 模式，是授权系统中所有的用户。


## **权限信息**（Permission）

权限就是指我们可以在数据节点上执行的操作种类，如下所示：在 ZooKeeper 中已经定义好的权限有5种：

数据节点（c:create）创建权限，授予权限的对象可以在数据节点下创建子节点；

数据节点（w:wirte）更新权限，授予权限的对象可以更新该数据节点；

数据节点（r:read）读取权限，授予权限的对象可以读取该节点的内容以及子节点的列表信息；

数据节点（d: delete）删除权限，授予权限的对象可以删除该数据节点的子节点：

数据节点（a: admin）管理者权限，授予权限的对象可以对该数据节点体进行 ACL 权限设置。

命令：

getAcl：获取某个节点的adl权限信息

setAcl：设置某个节点的acI权限信息

addauth：输入认证授权信息，相当于注册用户信息，注册时输入明文密码，zk将以密文的形式存储

可以通过系统参数200keeper.skipACL进行配置，默认是no，可以配置为true，则配置过的ACL将不再进行权限检测


# 5. ZooKeeper 内存数据和持久化
我们可以认为，Zookeeper是一个基于内存的小型数据库
內存中的数据：

```
public class DataTree {
    private final ConcurrentHashMap<String, DataNode > nodes =
    new ConcurrentHashMap<String, DataNode>();|
    private final WatchManager dataWatches = new WatchManager);
    private final WatchManager childWatches = new WatchManager ();
}
```

DataNode 是Zookeeper存储节点数据的最小单位

```
public class DataNode implements Record {
    byte data[];
    Long acl;
    public StatPersisted stat;
    private Set<String> children = null;
}
```

## 事务日志

针对每一次客户端的事务操作，Zookeeper都会将他们记录到事务日志中，当然，Zookeeper也会将数据变更应用到内存数据库中。我们可以在zookeeper的主配置文件zoo.cfg 中配置内存中的数据持久化目录，也就是事务日志的存储路径 dataLogDir. 如果没有配置datalogDir（非必填），事务日志将存储到dataDir（必填项）目录，

zookeeper提供了格式化工具可以进行数据查看事务日志数据
Zookeeper进进行事务日志文件操作的时候会频繁进行磁盘I0操作，事务日志的不断追加写操作会触发底层磁盘I0为文件开辟新的磁盘块，即磁盘Seek。因此，为了提升磁盘I0的效率，Zookeeper在创建事务日志文件的时候就进行文件空间的预分配-即在创建文件的时候，就向操作系统申请一块大一点的磁盘块。这个预分配的磁盘大小可以通过系统参数 zookeeper.preAllocSize 进行配置。

事务日志文件名为：log.<当时最大事务ID>，应为日志文件时顺序写入的，所以这个最大事务ID也将是整个事务日志文件中，最小的事务ID，日志满了即进行下一次事务日志文件的创建


## 数据快照

数据快照用于记录Zookeeper服务器上某一时刻的全量数据，并将其写入到指定的磁盘文件中。

可以通过配置snapCount配置每间隔事务请求个数，生成快照，数据存储在dataDir 指定的目录中，可以通过如下方式进行查看快照数据（为了避免集群中所有机器在同一时间进行快照，实际的快照生成时机为事务数达到［snapCount/2 + 随机数（随机数范围为1~snapCount2）个数时开始快照）

快照事务日志文件名为：snapshot.<当时最大事务ID>，日志满了即进行下一次事务日志文件的创建

有了事务日志，为啥还要快照数据。

快照数据主要时为了快速恢复，事务日志文件是每次事务请求都会进行追加的操作，而快照是达到某种设定条件下的内存全量数据。所以通常快照数据是反应当时内存数据的状态。事务日志是更全面的数据，所以恢复数据的时候，可以先恢复快照数据，再通过增量恢复事务日志中的数据即可。

