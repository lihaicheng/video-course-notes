# MNT

![](.topwrite/assets/image_1724810340806.png)

# IPC、UTS

![](.topwrite/assets/image_1724810445674.png)

# docker启动流程

![](.topwrite/assets/image_1724811150364.png)
docker客户端向dockerd发送创建容器的命令，dockerd创建containerd和docker-proxy两个进程。containerd创建containerd-shim， containerd-shim主要作用包括管理容器的基本生命周期、执行容器中的新进程、调整TTY的大小以及执行与特定平台相关的其他操作。docker-proxy进程的主要作用是实现容器与宿主机之间的网络通信代理，用于管理iptable。
创建容器是通过grpc调用接口。在 Docker 的场景下，Docker 客户端会发起一个请求来创建容器，而这个请求会被转换为 gRPC 调用发送到 Docker 的守护进程（dockerd也叫Docker daemon），后者再负责与容器运行时进行通信并完成容器的创建。

# Net

![](.topwrite/assets/image_1724837936273.png)

docker0是虚拟网关，内部维护一个虚拟iptable，当容器1访问容器2，数据先跳到172.17.0.1，然后查表，发现容器2的虚拟ip被注册在本地，那么就直接跳转
