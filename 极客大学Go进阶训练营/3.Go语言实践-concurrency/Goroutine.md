一个goroutine什么时候结束，如何让其结束？

log.Fatal 调用了 os.Exit，会无条件终止程序；defers 不会被调用到
log.Fatal只在mian函数和init函数处理致命错误。

函数提供者不应该在内部启动goroutine，而是由调用者异步调用

![](.topwrite/assets/image_1725116055196.png)

3-1 50：00-1：32：00

如何保证两个goroutine的可见性，一个修改另一个怎么知道，channel、sync、sync/atomic。
go的内存模型就是为了保证发生序关系。



