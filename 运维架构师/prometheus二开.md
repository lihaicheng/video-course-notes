![](.topwrite/assets/0dad09488c344e75f5ffb3a064aa9c34.png)


![](.topwrite/assets/ddd1b835ce0937240c32c149d01f4008.png)

prometheus的监控目的可以背一下，作为方法论。

![](.topwrite/assets/2707f4634b5d1ddfb5b040adae665092.png)
prometheus本身是个时序数据库，pg也提供时序数据库的能力。

![](.topwrite/assets/9fecee38182012a741071cf55eaf6450.png)
p-s服务端获取数据有两种形式：pull 和 push
pull ： 被采集方提供http/rpc接口，p-s访问接口获取数据。要求，p-s要有对服务的访问权限
push： p-s暴露http/rpc/消息队列，被采集方调用，主动把数据推送给p-s。要求服务队p-s有访问权限。

![](.topwrite/assets/ab2528de870c2ee264dfa84b32c4a373.png)
结合两者，在服务和p-s之间设置一层push gateway，服务推送数据给gateway，p-s从gateway拉取数据。

![](.topwrite/assets/ba764cd7c5a975eb64f7d479519d8754.png)
数据采集依赖于p-s的客户端，应用程序会集成进去，采集系统数据的时候，可以开发一个go程序，调用系统接口，集成p-s的客户端，推送数据。这些叫做exporter。

![](.topwrite/assets/3fd7a33b943bfe06860bac9fcb6299bd.png)
![](.topwrite/assets/649072ba9c57f8d3bad4e244307ec19d.png)
![](.topwrite/assets/e58837d1e1646f094448ed3c974445ad.png)

2:56:29 准备搭环境，写配置文件