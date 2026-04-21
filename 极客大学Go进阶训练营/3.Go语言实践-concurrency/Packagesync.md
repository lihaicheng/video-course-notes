最晚加锁最早释放

Copy-On-Write与redis怎么在有写数据时落盘。
redis会创建一个新的进程，新老进程指向同一个地址空间，当新数据写入时，标记为脏，指向空间开始分离。

![](.topwrite/assets/image_1725197267352.png)
![](.topwrite/assets/image_1725196964054.png)
![](.topwrite/assets/image_1725197346840.png)
![](.topwrite/assets/image_1725197358459.png)

3-2 1：06：44
后面是errgroup