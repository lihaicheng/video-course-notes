

nacos如果采用raft协议，那么nacos可以组成一个CP架构，经过选举产生leader/follower节点，由leader负责写数据，follower提供读数据的能力。

类比于AP架构，如果在node1未完成同步数据时，node2和node1分区了，node2没有拿到最新数据。客户端经过负载均衡访问了node2，这时候获取不到最新的数据。

配置中心选择CP，注册中心选择AP架构，AP架构，是最终一致，万一我丢一点数据，其实关系并不大，重新注册即可。

raft的核心是两个点：leader选举 和 数据同步。

leader选举 的核心：半数同意。
数据同步 的核心：两阶段提交，保证半数以上的节点写入成功。

leader选举 详细流程：
对raft集群节点，包含三种状态 leader、follower、candidate。
一开始都叫follower，经过150ms到300ms的随机时间的休眠，node1最先苏醒，把自己的属性置为candidate，并给自己投票，然后邀请其他节点给自己投票，如果收到了半数的投票，就认为自己是leader了，Leader 向所有Follower周期性发送心跳包，如果Follower在选举超时时间内没有收到Leader的心跳包，就会等待一段随机的时间后发起一次Leader选举。

数据同步-两阶段提交 详细流程：
当客户端向raft服务端注册一个信息，集群需要分阶段记录数据。首先leader写日志文件 并 同步数据给follower，follower写日志，然后给leader发ack信号，如果收到半数以上node的ack，第一阶段完成。
第二阶段，leader commit数据，正式写入内存，然后要求follower也commit。

对于脑裂问题，nodeb是第一任leader，但是ab节点的分区没有超过半数，所以写数据是失败的。
当分区恢复，会以第二任期的leader为新leader，因为第二任期的leader是获取了超过半数选票的，所以第二任期的leader是允许成功写数据的，那他的数据就是最新的。
![](.topwrite/assets/b14b24724a9e51d112626e38a8c3ba1b.png)


 Raft协议中，每个节点只能投票一次，并且投票给第一个请求投票的候选人。而在 ZAB 协议中，节点可能会改变自己的投票，投给 ZXID 更大的节点。所以 ZAB 不存在随机超时时间，虽然第一票都会投给自己，但后续如果发现其他节点的 ZXID 更大，就修改自己的选票。

nacos的CP架构数据持久化不是写db，而是写文件，操作系统下的一个真实文件。mysql是用来记录集群的配置信息的。

leader发送心跳会携带所有数据的key，不带value。