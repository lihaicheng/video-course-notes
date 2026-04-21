
1. Redis核心数据结构
2. ﻿﻿微博与微信消息流Redis实现
3. ﻿﻿微信点资、收藏与标签基于Redis实现
4. ﻿﻿微博与微信朋友关注模型基于Redis实现
5. ﻿﻿电商购物车如何用Redis实现
6. ﻿﻿电商推荐系统如何用Redis实现
7. Redis高性能核心原剖桥
8. Redis 6.0多线程模型初探

# 基本操作
- 字符串常用操作

|                                 |                  |
| ------------------------------- | ---------------- |
| SET key value                   | //存入字符串键值对       |
| MSET key value \[key value ...] | //批量存储字符串键值对     |
| SETNX key value                 | //存入一个不存在的字符串键值对 |
| GET key                         | //获取一个字符串键值      |
| MGET key \[key ...]             | //批量获取字符串键值      |
| DEL key \[key ...]              | //删除一个键          |
| EXPIRE key seconds              | //设置一个键的过期时间（秒）  |

- 原子加減

|                                 |                  |
| ------------------------------- | ---------------- |
| INCR key                  | //将key中储存的数字值加1       |
| DECR key | //将key中储存的数字值減1     |
| INCRBY key increment                 | //将key所储存的值加上increment |
| DECRBY key decrement                        | //将Key所储存的值减去decrement      |


- 单值存储
SET key value
GET key


- 对象缓存
SET 对象名 json格式的数据
优势：简单
MSET 对象名:字段 字段值 对象名:字段 字段值 
MGET 对象名:字段 对象名:字段
优势：如果需要经常修改某个字段

- 分布式锁
SETNX key true 返回1表示获取锁成功
SETNX key true 返回0表示获取锁不成功
。。业务
DEL key 释放锁
SET key true ex 10 nx 设置超时防止死锁


- 计数器
INCR article:readcount:{文章id}
GET article:readcount:{文章id}

- Web集群session共享
spring session + redis实现session共享

- 分布式系统全局序列号
INCRBY orderld 1000 //redis批量生成序列号提升性能


# 五种数据结构
![](.topwrite/assets/image_1725761933443.png)

## hash的优缺点
- 优点
1） 同类数据归类整合储存，方便数据管理
2） 相比string操作消耗内存与Cpu更小
3） 相比string储存更节省空间

- 缺点
1）过期功能不能使用在field上，只能用在key上
2） Redis集群架梅下不适合大规模使用

## set 应用场景
### - 微博、朋友圈的关注
### - 微信抽奖小程序
1.  点击参与抽奖加入集合
SADD key (userD)
1. 查看参与抽奖所有用户
SMEMBERS key
1.  抽取count名中奖者
SRANDMEMBER key \[count] / SPOP key \[count]

## Zset应用场景
###  ZSet集合操作实现排行榜

1.  点击新闻
ZINCRBY hotNews:20190819 1 守护香港
1. 展示当日排行前十
ZREVRANGE hotNews:20190819 0 9 WITHSCORES
1.  七日搜索榜单计算
ZUNIONSTORE hotNews:20190813-20190819 7
hotNews:20190813 hotNews:20190814... hotNews:20190819
1.  展示七日排行前十
ZREVRANGE hotNews:20190813-20190819 0 9 WITHSCORES


# Redis的单线程和高性能

## Redis是单线程吗？

Redis 的单线程主要是指 Redis 的网络io和键值对读写是由一个线程来完成的，这也是 Redis 对外提供键值存储服务的主要流程。但Redis 的其他功能，比如持久化、异步删除、集群数据同步等，其实是由额外的线程执行的。

## Redis 单线程为什么还能这么快？

因为它所有的数据都在内存中，所有的运算都是内存级别的运算，而且单线程避免了多线程的切换性能损耗问题。正因为 Redis 是单线程，所以要小心使用 Redis 指令，对于那些耗时的指令（比如keys），一定要谨慎使用，一不小心就可能会导致 Redis 卡顿。

## Redis 单线程如何处理那么多的并发客户端连接？

Redis的io多路复用：redis利用epoll来实现io多路复用，将连接信息和事件放到队列中，依次放到文件事件分派器，事件分派器将事件分发给事件处理器。
（redis通过epoll的io多路复用，把连接信息和时间放到事件分发器，事件分发器分发给事件处理器。
大量连接把请求发给redis，redis通过多路复用进行排队。）