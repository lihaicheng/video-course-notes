# 存储引擎
overlay2: Overlay 的升级版,到目前为止,所有 Linux 发行版推荐使用的存储类型,目前 docker 的默认存储引擎为 overlay2

## docker存储引擎overlay2有什么特性
* ‌**高性能**‌：Overlay2是Docker存储驱动的一种，它在容器启动时间、镜像构建时间和镜像层缓存方面具有较高的性能表现。它利用了内核中的overlay文件系统来实现多层镜像的高效管理，使得容器的启动速度更快并且占用更少的磁盘空间‌1。

*  **高效的空间利用**‌：Overlay2只存储文件系统的变更diffs，可以最大限度地节省空间。这种特性使得它非常适合用于需要频繁更新和修改文件系统的场景，因为它可以避免不必要的重复存储‌2。

*  **快速的容器启动**‌：由于Overlay2不需要在每次启动容器时全量拷贝文件系统，因此容器启动速度较快。这有助于提高Docker环境的整体响应速度和效率‌2。

*  **层可共享**‌：底层的基础层可以被多个上层共享，省去重复存储。这种设计使得资源利用更加高效，同时也简化了管理过程‌2。

*  **多层镜像的高效管理**‌：Overlay2能够提供镜像与容器的文件系统存储与联合挂载，通过管理lowerdir、upperdir和merged三个目录来处理镜像和容器的多层结构。这种设计使得多层镜像的管理和维护变得更加高效‌2。

# docker命令
## 保存docker镜像
docker save docker.io/library/mysql:5.6.51 -o mysql-5.6.51-image.tar.gz
docker save docker.io/library/mysql:5.6.51 > mysql-5.6.51-image.tar.gz

## 拷贝到上不了网的机器上
scp mysql-5.6.51-image.tar.gz 192.168.1.2:/opt/

## 导入镜像
docker load -i mysql-5.6.51-image.tar.gz
docker load < mysql-5.6.51-image.tar.gz 

## docker images就可以看到导入的镜像了

## 删除image
docker rmi imageId

## 镜像重命名
docker tag mysql:5.6.51 xx-mysql:5.6.51-v2

## docker启动
docker run -it  --rm -name mysql-container -p 宿主机端口:容器端口 mysql:5.6.51
--rm 退出之后自动销毁

## docker在已启动的容器中执行命令
docker exec -it containerId bash
用于在已经运行的容器中执行命令。其中,exec是执行命令的意思,-it参数表示以交互式的方式进入容器。

## 批量关闭容器
docker stop $(docker ps -a -q)

## 偏高删除已退出的容器
docker rm -f `docker ps -aq -f status=exited`