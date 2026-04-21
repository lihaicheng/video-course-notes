![](.topwrite/assets/image_1726542103842.png)
![](.topwrite/assets/image_1726542128167.png)
![](.topwrite/assets/image_1726542193414.png)
![](.topwrite/assets/image_1726542406966.png)

1、客户端发送fin报文段
2、服务器端发送ack报文段
3、服务器发送fin报文段
4、客户端发送ack报文段
如果第4步的ack报文没有被服务器收到，服务器会重传fin报文。
如果没有等待2msl，那么被回收的socket可能会被重新建立，这时候如果收到了fin报文就会出错。
2msl代表ack包到达或消失的时间 + 重传的fin包到达的时间