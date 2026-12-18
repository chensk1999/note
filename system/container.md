# 基础

容器是一种**虚拟化技术**，为软件应用及其依赖组件提供独立的运行环境。容器包含了应用程序及其所有资源，容器内与容器外的程序共享操作系统，但是文件系统、网络、内存相互隔离

容器技术源于**软件部署的需求**：现代软件除了自己之外，还有大量依赖，比如某个库的DLL文件，系统环境变量，特定的操作系统功能等。软件更新时这些依赖有可能改变，而且在同一台计算机上安装多个软件时依赖可能冲突。这些麻烦的解决方案就是把软件本身和依赖打包在一起，在独立的环境中运行

打包、独立环境最初的实现方法是虚拟机。但运行虚拟机时，在宿主机的操作系统上运行了虚拟机操作系统，两个操作系统的文件、功能都有冗余——宿主有一套操作系统文件，虚拟机中又有一套；宿主的内核进程管理着内存和CPU的分配，虚拟机的内核进程也在做类似的事。为了减少冗余提高性能，发展出了以下技术：

- **联合文件系统**（Union File System）：Union FS是一种分层的文件系统，访问文件时首先寻找上层，若上层没有则使用下层的文件。在容器中，下层是共享的系统文件，若需要修改，则增加一层，在容器自己独有的层中修改。这样就实现了文件复用
- **控制组**（Control Groups）：简称cgroup，是Linux内核功能。cgroup控制进程组使用的系统资源（内存，CPU占用，IO带宽等）。运行在cgroup中的进程只能使用组内资源，并且无法和组外进程直接通信。这样，只需要一套操作系统内核就能管理多个容器的资源

将上述技术整合在一起，并提供一套好用的接口，这就是我们今天使用的容器。最早也最出名的容器是Docker，但它在激烈竞争中落败，目前最成功的容器软件是Kubernetes，简称K8s

## Docker

Docker是基于Linux容器（Linux Container，LXC）技术的一个虚拟化工具。Linux容器可以简单视作一个轻量级虚拟机，不同容器共享操作系统，但是文件系统、网络、进程相互隔离；而Docker在此基础上提供了创建、运行容器的服务

- **镜像**（Image）：包含了程序运行所需要的所有内容，包括代码、配置文件、库文件、环境变量等。Docker镜像只读，不可修改
- **容器**（Container）：镜像的运行实例，每个容器具有自己的文件系统、网络和进程空间

使用官方脚本安装：

```bash
 curl -fsSL https://test.docker.com -o test-docker.sh
 sudo sh test-docker.sh

 sudo systemctl start docker   # 启动Docker守护进程
```

安装完之后需要加入用户组（或者用sudo），否则没有权限，比如显示`docker: Got permission denied`

```bash
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

然后还需要配置镜像（详见配置Docker - 代理和镜像）

# 镜像

镜像就是Docker容器的“安装包”

```bash
# 下载镜像。默认下载源：https://hub.docker.com/
docker pull ubuntu:13.10

# 管理镜像
docker image ls               # 查看本地镜像（别名：docker images）
docker image rm ubuntu:13.10  # 删除镜像（别名：docker rmi）
```

注意：Docker Hub被墙了，需要配置代理或者镜像

## 构建镜像

可以使用Dockerfile构建镜像。Dockerfile文件包含了创建镜像使用的每一条指令

```dockerfile
FROM python:3.12
WORKDIR /usr/local/app

# Install the application dependencies
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy in the source code
COPY src ./src
EXPOSE 5000

# Setup an app user so the container doesn't run as the root user
RUN useradd app
USER app

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

详细说明见[文档](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/)。注：这只是一个简单示例，文档建议采用[Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)的写法

```bash
docker build -t "my_image:dev" ./
```

# 容器

容器相当于使用镜像创建出的虚拟机

容器中包含了容器配置以及可写层的数据。Docker的设计理念是：**容器可以随时删除**，因此配置、重要数据应放在容器之外（例如把配置写在Docker Compose文件、重要数据挂载Volume）

```bash
docker run --name ubuntu ubuntu:15.10     # 启动容器
docker run --name ubuntu -d ubuntu:15.10  # 启动容器，并在后台运行

docker ps -a                          # 查看所有容器
docker exec -it $container /bin/bash  # 以交互模式运行/bin/bash。$container可以是容器ID或名字

docker start $container  # 恢复容器
docker stop $container   # 停止容器
docker rm $container     # 删除容器

docker cp $container:/etc/nginx ./conf  # 将容器内文件复制到宿主机
```

## Volume

Volume是持久化保存容器内数据的方法，它有数据卷（volume）、挂载点（bind mount）两种方式

- bind mount：将宿主机指定文件、目录挂载到容器内。可以让容器直接访问宿主机文件，但可移植性一般较差
- volume：将Docker指定的目录挂载到容器内。需要用`docker volume`命令管理数据卷（或者用root权限直接访问`/var/lib/docker/volumes`）

```bash
# bind mount示例：将宿主机的/home/admin/nginx挂载到容器的/etc/nginx/conf.d，并设为只读(Read Only)
# 参数格式为 宿主机目录:容器目录:选项
docker run --name nginx -v /home/admin/nginx:/etc/nginx/conf.d:ro nginx:latest
```

管理Volume

```bash
docker volume ls
docker volume rm $name       # 删除Volume
docker volume inspect $name  # 查看数据卷信息
docker volume prune          # 删除未使用的Volume（慎用）
```

## Docker Compose

Compose是管理多个容器的工具（旧版本为`docker-compose`，需要独立安装）

```bash
# 启动服务
docker compose up -d    # 启动服务。若容器缺失则创建新的；若配置变了，则重建容器
docker compose start    # 启动已有容器。常用于启动单个服务
docker compose run      # 使用compose配置创建容器并运行。常用于临时任务

# 停止服务
docker compose stop     # 停止所有服务
docker compose down     # 停止所有服务，并删除容器

# 启停单个服务
docker compose stop nginx
docker compose start nginx
docker compose restart nginx # 重启服务

docker compose logs -f     # 滚动查看容器日志
docker compose exec app sh # 进入容器调试
```

# 网络

容器通常通过网桥（Bridge）进行网络通信。Docker守护进程启动时，会在宿主机上自动创建一个虚拟网桥接口，容器接到这个虚拟交换机上

```bash
docker network inspect bridge                 # 查看网桥详细信息
docker network inspect bridge | grep Gateway  # 查看网桥网关
```

其他模式：

- Host：直接使用宿主机的IP和端口，没有网络隔离，高性能
- Overlay：用于多主机集群、跨主机微服务通信

# 配置Docker

Docker配置文件位于`/etc/docker/daemon.json`。注意，Docker可能占用配置文件，如果写不进去就关掉Docker再改

```bash
sudo systemctl stop docker     # 关闭Docker
systemctl list-units --type=service | grep docker  # 确认已经关掉了

sudo systemctl daemon-reload
sudo systemctl restart docker  # 重启Docker
```

## 代理和镜像

Docker仓库被墙了，需要配置代理或者镜像

```json
{
  "proxies": {
    "http-proxy": "http://proxy.example.com:3128",
    "https-proxy": "https://proxy.example.com:3129",
    "no-proxy": "*.test.example.com,.example.org,127.0.0.0/8"
  }

  "registry-mirrors": ["https://docker.xuanyuan.me/"]
}
```

## TLS验证

如果仓库的CA证书有问题，Docker会拒绝操作（`tls: failed to verify certificate`），需要加上如下配置：

```json
{
    "insecure-registries": ["registrydomain.com:5000"]
}
```
