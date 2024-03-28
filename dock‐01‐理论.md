# dock特性：
- 弱隔离
- 共享内核kernel
- cgroup/namespace原理

# 修改长命令为另名
- 进入 linux中修改 bashrc文件： ` vi ~/.bashrc ` 文件中，`source ~/.bashrc` 生效 
```bash
alias dockerps='docker ps --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}\t{{.Names}}"'
alias dockerImgs='docker images'
```

# 卷-volumes
- 在宿主机上的默认位置： `/var/lib/docker/volumes`
- 卷是容器目录与宿主机目录进行映射的桥梁，宿主机与容器内的目录双向绑定，修改任何一个，另一个也会被修改；
- 卷本质是：虚拟目录
- 查看volumes所有命令： `docker volumes --help`
- 创建volumes
    - 创建卷`docker create volume xxx`
    - 映射宿主机卷与容器卷：创建容器时`docker run`命令时使用` -v 数据卷xxx:容器内目录 ` 才可创建映射，此命令会自动调用`docker volumes create`命令；
- docker volumes ls 查看所有volumes
- 挂 volumes 
    - `docker run -i -t --mount type=build,src='xxx',target=/src ` ;src对应宿主机volumes目录,target对应容器volume目录
- 已创建容器是否可创建volumes？
- docker volume inspect xxx

# 自定义镜像
- 部署java应用步骤：1-准备linux服务器，2-安装jre，3-拷贝jar包，4-运行jar包；
- 镜像使用层layer的目的：
    - 层可共享，节省空间，多个镜像可使用同一个基础镜像避免重复存储
    - 层可提高加载速度；层是增量的，只需要加载增量部分的层即可完成同步，不需要加载整个镜像；
    - 除了最高层，底层是只读的，保证不可被修改；最高层是可修改的；
