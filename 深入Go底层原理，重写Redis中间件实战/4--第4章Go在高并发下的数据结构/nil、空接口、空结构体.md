![](.topwrite/assets/image_1723799988654.png)

# nil
![](.topwrite/assets/image_1723800619595.png)
![](.topwrite/assets/image_1723800038415.png)
Type对应6种可能类型，nil是其零值
![](.topwrite/assets/image_1723800076414.png)
不包括结构体，所以也不可能是其零值
![](.topwrite/assets/image_1723800192318.png)
nil是有类型的
![](.topwrite/assets/image_1723800564678.png)
# 空结构体
![](.topwrite/assets/image_1723800674530.png)
# 空接口
![](.topwrite/assets/image_1723800806155.png)
原因：
a是空接口，eface{}，初始时类型和数据都为空，所以a这个空结构体的eface{}结构体实例是空。
当c赋值给a，a有了类型，*int，int指针，所以此时这个结构体不再为空，尽管此时数据还是为空。
![](.topwrite/assets/image_1723801047014.png)

![](.topwrite/assets/image_1723801070533.png)