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

|    指令     |       描述       |                      写法                      |
| :-------: | :------------: | :------------------------------------------: |
|   `ARG`   |    声明构建时变量     | `ARG PYTHON_IMAGE=python:3.13-slim-bookworm` |
|  `FROM`   | 从基础镜像创建新的构建阶段  |             `FROM ${ARG} AS ...`             |
| `WORKDIR` | 更改工作目录（不存在则创建） |                      ``                      |
|   `RUN`   |     执行工作命令     |                                              |

- `WORKDIR` 的参数同样可以写 **相对路径（不以 ‘/’ 打头）** 也可以写 **绝对路径（以 ‘/’ 打头）**。绝对路径的参照是上一次的工作目录。
- 这里的“上一次的工作目录”包含很多：首先肯定包含上一次 `WORKDIR` 指定的路径、其次是

|    指令     |   描述   | 写法  |
| :-------: | :----: | :-: |
| `WORKDIR` | 更改工作目录 | ``  |
|   `RUN`   | 执行工作命令 |     |



## 
