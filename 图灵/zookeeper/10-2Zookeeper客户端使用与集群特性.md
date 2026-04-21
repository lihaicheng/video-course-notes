# 目录
Zookeeper Java客户端
Apache Curator 开源客户端   
Zookeeper集群&不停机动态扩容/缩容
Zookeeper经典应用场景    
# Zookeeper Java客户端
## 一个配置中心的demo

![](.topwrite/assets/image_1733143269763.png)
![](.topwrite/assets/image_1733143323799.png)
![](.topwrite/assets/image_1733143373935.png)
服务对节点注册一个监听，当配置项修改之后，产生一个datachange事件，服务监听到事件产生，做出响应处理，然后再次注册，注意，监听到一次事件之后，监听就失效了。

zookeeper的初始化是异步的，通过启动两个守护进程来完成，有一个问题，就是如果主进程结束了，zk的初始化还没完成，那么这个初始化过程也会被杀死，所以需要阻塞主进程，保证zk的初始化完成。

## 多个线程修改同一个节点的数据
可以基于乐观锁，每次修改的时候带version，如果version匹配可以修改成功，否则会修改失败，注意，多个线程修改同一个节点的数据不会产生并发问题，因为在zk内部会被排队执行。

# Apache Curator 开源客户端   
对zk的封装
# Zookeeper集群&不停机动态扩容/缩容
![](.topwrite/assets/image_1733197170150.png)

zk的zab写数据机制，要保证写数据成功过半。
leader选举，尽量让有最新数据的节点成为leader。
配置文件，对于observer要特别标注，例如：
![](.topwrite/assets/image_1733230591400.png)

## 动态扩容
version3.5之后，可以动态加机器

# Zookeeper经典应用场景  
zk适合写少读多的场景。写涉及到多节点间同步数据，性能有损；读，因为数据在内存中，所以性能很好。
所有的follower/oberver都可以处理读请求，但是写请求只能由leader服务器处理。
zk适合当注册中心使用。
不是强一致性，是最终一致性。（zab章节会讲）
