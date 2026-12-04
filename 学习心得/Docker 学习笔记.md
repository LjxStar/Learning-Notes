# Docker 核心概念与实战指南

## 1. Docker 基础概念

- **Docker 概述**：一种成熟高效的软件部署技术，利用容器化技术为应用程序封装独立的运行环境。每个运行环境即一个**容器**，承载容器运行的计算机称为**宿主机**。

### 容器与虚拟机的区别

| 对比项 | Docker 容器 | 虚拟机 |
| --- | --- | --- |
| 内核 | 多个容器**共享**同一个系统内核 | 每个虚拟机包含一个操作系统的**完整内核** |
| 资源开销 | 更轻量、占用空间更小 | 笨重、占用空间大 |
| 启动速度 | 秒级 | 分钟级 |

> 由于共享内核，容器更轻量；也因为共享内核，容器的隔离性弱于虚拟机。

### 三个核心概念

| 概念               | 定义            | 类比              |
| ---------------- | ------------- | --------------- |
| **镜像 Image**     | 容器的模板         | 软件安装包 / 做糕点的模具  |
| **容器 Container** | 基于镜像运行的应用程序实例 | 装好的软件 / 模具做出的糕点 |
| **仓库 Registry**  | 存放和分享镜像的场所    | 应用商店            |

- **镜像**可创建多个容器，也可以分享给他人。
- **Docker Hub**（`hub.docker.com`）是 Docker 的官方公共仓库，存放了大量用户分享的镜像。

---

## 2. Docker 安装

- **运行环境**：Docker 基于 Linux 容器化技术。在 Windows 和 Mac 上，Docker 通过虚拟化一个 Linux 子系统来运行。
- **推荐环境**：Linux 宿主机是最佳的 Docker 实战环境。

### Linux 安装

1. 访问 `get.docker.com` 获取安装脚本。
2. 下载并执行脚本：

   ```bash
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   ```

3. 安装完成后，若当前不是 `root` 用户，需在所有 `docker` 命令前加 `sudo` 获取管理员权限。

### Windows 安装

1. **启用 Windows 功能**：勾选「Virtual Machine Platform」（虚拟机平台）和「适用于 Linux 的 Windows 子系统」（WSL）。
2. **重启电脑**：按提示重启。
3. **安装 WSL**（以管理员身份打开 CMD）：

   ```powershell
   wsl --set-default-version 2
   wsl --update
   ```

   国内网络建议加 `--web-download` 参数，减少下载失败。

4. **安装 Docker Desktop**：从官网下载对应 CPU 架构的安装包（Windows 通常为 AMD64），按提示安装。
5. **启动 Docker Desktop**：使用期间需保持该软件运行。
6. **验证安装**：

   ```bash
   docker --version
   ```

   能打印版本号即安装成功。

### macOS 安装

1. 按芯片类型（Intel 或 Apple Silicon）下载对应的 Docker Desktop 安装包。
2. 按提示完成安装。

> [!tip] 命令行优先
> Docker Desktop 虽有可视化界面，但命令行在各系统上通用性更强，本笔记统一以命令行为准。

---

## 3. 镜像管理命令

### `docker pull` —— 下载镜像

- **功能**：从 Docker 仓库下载镜像到本地。
- **镜像名称构成**：`[registry_address/][namespace/]image_name[:tag]`

| 部分                 | 含义             | 可省略                       |
| ------------------ | -------------- | ------------------------- |
| `registry_address` | 仓库注册表地址        | `docker.io`（Docker Hub）可省 |
| `namespace`        | 命名空间，通常是作者或组织名 | `library`（官方仓库）可省         |
| `image_name`       | 镜像名称           | 不可省                       |
| `tag`              | 标签，通常表示版本号     | `latest` 可省               |

**示例**：

```bash
# 从 Docker Hub 官方仓库下载最新版 Nginx
docker pull nginx

# 从组织命名空间下载 n8n 镜像
docker pull n8nio/n8n
```

**Registry 与 Repository**：

- **Registry**：整个 Docker Hub 网站可视为一个 Registry（注册表）。
- **Repository**：一个 Repository（如 Nginx）存储了同一个镜像的不同版本。

### 网络问题：配置镜像站

- **Linux**：编辑 `/etc/docker/daemon.json`，添加镜像站后重启服务。

  ```json
  {
    "registry-mirrors": ["https://<your-mirror-address>"]
  }
  ```

  ```bash
  sudo systemctl restart docker
  ```

- **Windows / Mac**：Docker Desktop → Settings → **Docker Engine**，在 `registry-mirrors` 中填入镜像站地址，点击 **Apply & Restart**。

### `docker images` —— 列出本地镜像

- **功能**：列出所有已下载到本地的 Docker 镜像。

### `docker rmi` —— 删除镜像

- **功能**：删除本地的 Docker 镜像。
- **参数**：可指定镜像名称或 ID。

### 镜像的 CPU 架构（`--platform`）

- **背景**：镜像是软件，在不同 CPU 架构下（AMD64、ARM64）有不同版本。
- **默认行为**：`docker pull` 会自动选择最适合当前宿主机架构的镜像。
- **特殊情况**：
  - 低功耗迷你主机（如香橙派）通常为 ARM64，需确认镜像是否提供 ARM64 版本。
  - Mac（ARM64）上的 Docker Desktop 会用 QEMU 模拟 X86-64 指令集来兼容部分 AMD64 镜像，但存在兼容性与性能损耗。

---

## 4. 容器管理命令

### `docker run` —— 创建并运行容器（最重要命令）

- **功能**：使用指定镜像创建并运行一个容器。
- **自动拉取**：本地不存在该镜像时，`docker run` 会先自动拉取，再创建并运行容器。
- **语法**：

  ```bash
  docker run [参数] <镜像名称> [命令]
  ```

#### 常用参数一览

| 参数                 | 作用                  | 要点                          |
| ------------------ | ------------------- | --------------------------- |
| `-d`               | 后台运行（Detached Mode） | 只打印容器 ID，日志不占终端             |
| `-p <宿主>:<容器>`     | 端口映射                | **先外后内**，如 `-p 80:80`       |
| `-v <宿主路径>:<容器路径>` | 绑定挂载                | 宿主机目录会**覆盖**容器原内容           |
| `-v <卷名>:<容器路径>`   | 命名卷挂载               | 首次使用会把容器内容同步进卷              |
| `-e <KEY>=<VALUE>` | 传入环境变量              | 常用来配数据库账号密码                 |
| `--name <名称>`      | 自定义容器名              | 需在宿主机内唯一，便于管理               |
| `-it`              | 交互式终端               | 配合 `/bin/bash` 或 `/bin/sh`  |
| `--rm`             | 停止后自动删除容器           | 常与 `-it` 联用做临时调试            |
| `--restart <策略>`   | 重启策略                | `always` / `unless-stopped` |

#### 参数详解

- **`-d`（后台运行）**：容器在后台执行，不阻塞终端；控制台只打印容器 ID，容器日志不再直接输出到终端。
- **`-p`（端口映射）**：
  - **背景**：容器运行在独立的虚拟网络中，默认无法从宿主机直接访问容器内部网络。
  - **语法**：`-p <宿主机端口>:<容器内部端口>`（先外后内）。
  - **示例**：`-p 80:80` 把宿主机 80 端口转发到容器内 80 端口。
- **`-v`（挂载卷）**：
  - **目的**：实现数据**持久化**。容器删除时其内部数据一并删除，挂载卷可把数据留在宿主机上。
  - **绑定挂载（Bind Mount）**：直接把宿主机目录路径写进命令，语法 `-v <宿主机目录>:<容器内目录>`。宿主机目录内容会**覆盖**容器内对应目录的原始内容。
  - **命名卷（Named Volume）**：由 Docker 自动创建存储空间并命名。

    ```bash
    docker volume create <卷名>            # 创建命名卷
    docker run -v <卷名>:<容器内目录> ...   # 使用命名卷
    ```

    - **特点**：首次使用时，Docker 会把容器的目录内容**同步进卷**做初始化（绑定挂载没有此行为）。
- **`-e`（环境变量）**：
  - **语法**：`-e <KEY>=<VALUE>`。
  - **用途**：常用于配置数据库账号密码等。
  - **查找**：可用的环境变量见 Docker Hub 镜像文档或开源项目的 GitHub 仓库。
- **`--name`（自定义容器名）**：为容器指定宿主机内唯一的名称，方便记忆和管理。
- **`-it`（交互式终端）**：进入容器内部，获得交互式命令行环境，用于临时调试、执行 Linux 命令。

  ```bash
  docker run -it <镜像名称> /bin/bash   # 或 /bin/sh
  ```

- **`--rm`**：容器停止时自动从宿主机删除，常与 `-it` 联用。
- **`--restart`（重启策略）**：
  - `always`：容器一停止（内部崩溃、宿主机断电等）就立即重启。
  - `unless-stopped`：除非**手动**停止，否则都会尝试重启。生产环境推荐，可自动拉起意外停止的容器，而手动停止的不会复活。

#### 卷管理命令

| 命令                           | 作用              |
| ---------------------------- | --------------- |
| `docker volume ls`           | 列出所有卷           |
| `docker volume inspect <卷名>` | 查看详情，含宿主机上的真实目录 |
| `docker volume rm <卷名>`      | 删除一个卷           |
| `docker volume prune`        | 删除所有未被容器使用的卷    |

### 容器启停与管理

| 命令                       | 作用                                                             |
| ------------------------ | -------------------------------------------------------------- |
| `docker ps`              | 查看正在运行的容器，输出含 `Container ID`（唯一 ID）、`Image`（基础镜像）、`Names`（容器名） |
| `docker ps -a`           | 查看所有容器，含运行中与已停止的。                                              |
| `docker stop <ID或名称>`    | 停止正在运行的容器                                                      |
| `docker start <ID或名称>`   | 启动已停止的容器                                                       |
| `docker rm <ID或名称>`      | 删除已停止的容器（加 `-f` 可强制删除运行中的）                                     |
| `docker inspect <ID或名称>` | 查看容器详细配置（输出复杂，可借助 AI 分析）                                       |
| `docker create <镜像名称>`   | 只创建容器不启动，后续用 `docker start` 启动                                 |

> [!note] 参数会被保留
> 用 `stop` / `start` 启停容器时，`docker run` 时设置的端口映射、挂载卷、环境变量等都会被 Docker 记录，无需重设。

### 容器内部操作与调试

- **`docker logs <ID或名称>`**：查看容器运行日志；加 `-f` 可滚动实时刷新。

  ```bash
  docker logs -f <ID或名称>
  ```

- **`docker exec`**：在**正在运行**的容器内部执行命令。

  ```bash
  docker exec <ID或名称> <命令>              # 执行单条命令
  docker exec my_nginx ps -ef                # 示例：查看容器内进程
  docker exec -it <ID或名称> /bin/sh         # 进入交互式环境
  ```

  进入后可查看文件系统、管理进程、深入调试。

> [!warning] 容器内工具可能缺失
> 容器内通常是极简系统，可能没有 `vi` 等常用工具，需自行安装（Debian 系：`apt update && apt install -y vim`）。

### Docker 技术原理简述

- **Cgroups（Control Groups）**：限制和隔离进程的资源使用（CPU、内存、网络带宽等），确保某个容器不会拖垮宿主机或其他容器。
- **Namespaces**：隔离进程的资源视图，使容器只能看到自己的进程 ID、网络与文件目录，看不到宿主机的。
- **本质**：容器就是一个**特殊的进程**，只是进入其内部后表现得像一个独立操作系统。

---

## 5. Dockerfile —— 构建镜像的蓝图

- **定义**：一个文本文件，逐行列出制作镜像的步骤与指令，相当于「制作模具的图纸」。

### 常用指令

| 指令 | 作用 |
| --- | --- |
| `FROM <基础镜像>` | 第一行，指定新镜像基于哪个镜像构建 |
| `WORKDIR <路径>` | 设置镜像内工作目录，后续命令在此执行 |
| `COPY <源路径> <目标路径>` | 把宿主机文件/目录拷贝进镜像 |
| `RUN <命令>` | 构建镜像时执行的命令（如安装依赖） |
| `EXPOSE <端口>` | **声明**服务端口（仅声明，实际映射仍由 `-p` 决定） |
| `CMD <命令>` | 容器运行时的默认启动命令，一个 Dockerfile 只能有一个 |
| `ENTRYPOINT <命令>` | 与 `CMD` 类似，但优先级更高，不易被 `docker run` 覆盖 |

### 最小示例

```dockerfile
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/app.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

### `docker build` —— 构建镜像

```bash
docker build -t <镜像名称>[:<版本号>] <Dockerfile所在目录>

# 在当前目录构建名为 docker-test 的镜像
docker build -t docker-test .
```

### 推送镜像到 Docker Hub

1. **登录**：

   ```bash
   docker login
   ```

2. **重新打标签**：推送时镜像名必须包含用户名作命名空间。

   ```bash
   docker tag <本地镜像> <用户名>/<镜像名>[:<版本号>]
   ```

3. **推送**：

   ```bash
   docker push <用户名>/<镜像名>[:<版本号>]
   ```

4. **验证**：在 Docker Hub 网站可搜到已推送的镜像，其他用户即可 `docker pull` 下载。

---

## 6. 网络模式

### Bridge（桥接模式，默认）

- 所有容器默认连接到此网络。
- 每个容器分配内部 IP（通常 `172.17.x.x` 开头）。
- 同网络内容器可用内部 IP 互访；容器网络与宿主机网络默认隔离，需 `-p` 端口映射才能从宿主机访问。

**自定义子网**：

```bash
docker network create <子网名称>
docker run --network <子网名称> ...
```

**优势**：

- 同一子网内的容器可用**容器名称**互访（Docker 内置 DNS）。
- 不同子网之间默认隔离。

### Host（主机模式）

- 容器直接共享宿主机的网络命名空间，使用宿主机 IP。
- 无需 `-p`，容器内服务直接占用宿主机端口。
- 用于解决一些复杂网络问题。

```bash
docker run --network host ...
```

### None（无网络模式）

- 容器不连接任何网络，完全隔离。

```bash
docker run --network none ...
```

### 网络管理命令

| 命令 | 作用 |
| --- | --- |
| `docker network ls` | 列出所有网络（默认 bridge、host、none 及自定义子网） |
| `docker network rm <网络名>` | 删除自定义子网（默认网络不可删） |

---

## 7. Docker Compose —— 多容器编排

- **背景**：一个完整应用由多个模块（前端、后端、数据库）组成。全打包进一个巨大容器 → 故障蔓延、伸缩性差；每模块独立容器 → 创建与网络配置繁琐。
- **解决方案**：Docker Compose 是一种轻量级容器编排技术，用于管理多容器的创建与协同。
- **核心**：用 YAML 文件（通常命名 `docker-compose.yml`）定义多服务应用，本质是「多个 `docker run` 按固定格式组织进一个文件」。

### 与 `docker run` 的对应关系

| YAML 字段 | 等价于 |
| --- | --- |
| `services` | 顶级元素，每个服务对应一个容器 |
| 服务名（如 `mongodb`） | `--name`，也是容器名的一部分 |
| `image` | 镜像名 |
| `environment` | `-e` |
| `volumes` | `-v` |
| `ports` | `-p` |
| `depends_on` | 启动顺序，确保依赖服务先启动 |

- **网络**：Compose 会自动为每个 Compose 文件创建默认子网，文件中所有容器自动加入，并可通过**服务名**互访。

### 示例

```yaml
services:
  mongodb:
    image: mongo:7
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: "123456"
    volumes:
      - mongo-data:/data/db
    ports:
      - "27017:27017"

  app:
    image: docker-test
    environment:
      MONGO_URI: mongodb://admin:123456@mongodb:27017
    depends_on:
      - mongodb
    ports:
      - "8080:8080"

volumes:
  mongo-data:
```

> [!tip] 用服务名访问
> 服务之间直接用「服务名:端口」访问即可，例如 `mongodb:27017`，无需关心容器内部 IP。

### 常用命令

| 命令 | 作用 |
| --- | --- |
| `docker compose up` | 启动文件内所有服务（自动创建子网与容器） |
| `docker compose up -d` | 后台运行 |
| `docker compose down` | 停止并**删除**服务与网络 |
| `docker compose stop` | 仅停止服务，不删除容器 |
| `docker compose start` | 启动已停止的服务 |
| `docker compose -f <文件名.yml> up` | 指定非标准文件名的 Compose 文件 |

- **适用场景**：个人使用、单机运行的轻量级编排。
- **与 Kubernetes 对比**：K8s 面向企业级服务器集群与大规模编排，功能更复杂。

---

## 8. 命令速查

### 镜像

```bash
docker pull nginx                 # 拉取镜像
docker images                     # 列出本地镜像
docker rmi <镜像>                 # 删除镜像
docker build -t app:1.0 .         # 构建镜像
docker tag app:1.0 user/app:1.0   # 重命名标签
docker push user/app:1.0          # 推送
```

### 容器

```bash
docker run -d --name web -p 80:80 -v web-data:/data nginx

docker ps                         # 运行中的容器
docker ps -a                      # 所有容器
docker logs -f web                # 实时日志
docker exec -it web sh            # 进入容器
docker stop web                   # 停止
docker start web                  # 启动
docker rm web                     # 删除
docker inspect web                # 查看详情
```

### 网络与卷

```bash
docker network ls                 # 网络列表
docker network create mynet       # 自定义子网
docker network rm mynet           # 删除子网
docker volume ls                  # 卷列表
docker volume inspect web-data    # 卷详情
docker volume prune               # 清理无用卷
```

---

## 9. 总结

本笔记覆盖 Docker 的核心概念、各系统安装方法、镜像与容器管理命令、Dockerfile 构建流程、网络模式，以及轻量级编排工具 Docker Compose。抓住「镜像 → 容器 → 网络 → 编排」这条主线，即可覆盖绝大多数日常使用与部署场景。

![[Docker核心概念与实战指南.avif]]