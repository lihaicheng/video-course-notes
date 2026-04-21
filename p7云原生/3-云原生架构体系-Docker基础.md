namespace。
cgroups

pid namespace的实现依赖于两个信号（9/19），当容器的1号进程被销毁，docker可以销毁子进程，但是不能销毁僵尸进程。

network namespace
网络组网方案，这是个非常致命的问题
我们大致有三种组网方案，第一种是overlay，第二种是大二层互通，第三种呢，是IP互联

