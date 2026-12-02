> 参考<br>1. [dockerfile reference](https://docs.docker.com/reference/dockerfile/)
> 2. 


## 先学会看懂 `Dockerfile` 的主体——各种指令

`Dockerfile` 的一行行都基本是一个简单的格式：
```dockerfile
# Docker 的注释用 `#` 来写
INSTRUCTION arguments
```

- 指令一般写 **大写**，以便与参数相区分。
- `Dockerfile` 必须以 `FROM` 指令开头。一个常见的 `Dockerfile` 往往就可以用 `FROM` 块来分隔。但是有几个特例，例如==解析器指令、注释和全局ARG==。因为全局 `ARG` 的常见作用就是作为 `FROM` 指令的参数。

|    指令     |          描述          |                      写法                      |
| :-------: | :------------------: | :------------------------------------------: |
|   `ARG`   |       声明构建时变量        | `ARG PYTHON_IMAGE=python:3.13-slim-bookworm` |
|  `FROM`   |    从基础镜像创建新的构建阶段     |             `FROM ${ARG} AS ...`             |
| `WORKDIR` |    更改工作目录（不存在则创建）    |                `FROM /build`                 |
|   `RUN`   | 执行工作命令（*shell form*） |             `RUN npm run build`              |

- `WORKDIR` 的参数同样可以写 **相对路径（不以 ‘/’ 打头）** 也可以写 **绝对路径（以 ‘/’ 打头）**。相对路径的参照是上一次的工作目录。
- 这里的“上一次的工作目录”包含很多：首先肯定包含上一次 `WORKDIR` 指定的路径、其次还可能来源于 `FROM` 引入的基础镜像指定的路径，这是不可控难以预测的，故最佳实践是第一次使用 `WORKDIR` 时，最好先显式指定一次绝对路径。
- `RUN` 指令在**构建镜像时**执行命令，并把结果永久写入镜像。一个 `RUN` 指令可以被形象地被比喻为一个 *“层（layer）”* 最终构建的镜像就是由基础镜像与很多 *“层”* 层叠起来得到。
- 由于续行符 `\` 的存在，一般鼓励 `RUN` 指令后面跟的指令尽量合并命令以减少开销。

```dockerfile
# 不推荐：产生 3 层
RUN apt-get update
RUN apt-get install -y git
RUN rm -rf /var/lib/apt/lists/*

# 推荐：只产生 1 层
RUN apt-get update \
    && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*
```

### 环境变量
`dockerfile` 的目的是为了构建一个镜像，这是我们的根本目的。其间我们有很多种方式来声明与使用环境变量的方法：在实践中我们要充分根据具体情况选用不同方式：

在 `dockerfile` 里使用 `ENV` 指令，具体 [参见](https://docs.docker.com/reference/dockerfile/#env)，这种方式适用于构建需要将环境变量 **固化** 进镜像里。这种环境变量本来就是需要公开，至少说不涉密。

本地开发一项 **服务（不论是前端、后端还是数据库本身）** 的时候，我们可能需要用到一些环境变量，为了安全起见，我们通常不会将一些比较 **私密的环境变量（例如数据库密码、api密钥等）** 编码在使用的位置，而是通过 `.env` 文件来本地存储。在构建可能涉及私密变量的镜像时我们需要分情况讨论：
1. 构建的镜像本身是一个可以作为一个独立的服务，也就是不需要利用 `docker compose` 来管理多个容器时，那么你可以使用 `docker run` 命令的 `-e` 参数来传**单个**环境变量，或者使用 `--env-file` 参数来指定 `.env` 文件的位置，将里面的环境变量全部导入。
2. 如果你构建的镜像还需要与别的镜像一同协作才能对外服务（更加常见的情况），这时候就需要使用 `docker compose` 命令的 `--env-file` 参数来指定 `.env` 文件的位置。此外，使用`docker compose` 这种方式指定环境变量，还会涉及一些环境变量优先级的问题，参见[[Docker-compose怎么写]]


## 打包过程——是否要进行多阶段

### 一般的打包过程（以Python为例）
[Docker Reference](https://docs.docker.com/guides/python/)


### 多阶段构建（以Vue+nginx）

[Docker Reference](https://docs.docker.com/guides/vuejs/)
