# Docker 多阶段构建实战：Go 与 Python 服务镜像瘦身对照

> Go 服务能从 1.2GB 压到 10MB，Python 服务往往只能减半。差别不在工具链先进与否，而在于运行期到底需要什么。

镜像瘦身被讲得太轻巧：加个多阶段、换个 alpine，体积掉下来就算完事。

真推到生产才发现，拉镜像慢、冷启动久、节点磁盘被撑爆，问题一个没少。

这篇文章把 Go 与 Python 两个服务放在同一张桌上，逐层拆开看体积从哪来，再逐层拆掉。

看完你应该能自己判断：你的服务该用 `scratch`、`distroless`，还是老实待在 `slim` 上。

## 一、先看清镜像里的每一层

镜像不是一整块，是若干只读层叠出来的。搞不清层，就谈不上瘦身。

### 基础镜像与运行时

第一层是基础镜像。`golang:1.22` 带完整工具链、GCC、Git、头文件，接近 800MB。

`python:3.12` 的非 slim 版本更狠，连 `build-essential` 都装好了，1GB 起步。

这些体积在生产里毫无用处：线上只需要一个能跑的进程，不需要编译器。

### 依赖层与应用层

第二层是依赖。Go 是静态链接语言，依赖编译完就"化"进二进制，不额外占层。

Python 相反，`site-packages` 是实打实的目录，几百 MB 很常见，还必须跟着镜像走。

第三层是业务代码，通常几百 KB，几乎可以忽略。

把这三层再加上包管理器缓存，就得到下面这张体积账。

| 组成 | Go 服务 | Python 服务 |
| --- | --- | --- |
| 基础镜像 | 约 800MB（含工具链） | 约 1.0GB（含编译器） |
| 运行时库 | 0（静态链接） | 约 45MB（libpython + glibc） |
| 第三方依赖 | 0（编进二进制） | 约 120MB（site-packages） |
| 应用代码 | 约 15MB（二进制） | 约 1MB |
| 包管理器缓存 | 常被忽略，200MB+ | 常被忽略，300MB+ |

### 极简基镜怎么选

结论很清楚：瘦身就是把"构建期需要"和"运行期需要"切开，只把后者塞进最终镜像。

多阶段构建正是干这个的。`AS builder` 阶段随便折腾，最后一个干净的 `FROM` 只 `COPY --from=builder` 拿产物。

顺带说一句，层数多并不等于体积大，层里的冗余文件才一定占体积。

所以别只盯着 `docker history` 的行数，要看每层的实际字节数。老教程里常见的 `--squash` 现在基本可以放弃，多阶段能做到同样效果，而且可复现。

## 二、Go 静态构建的瘦身路径

Go 是瘦身里最省心的语言，前提是你真的把它编译成静态二进制。

### 编译参数与裁剪

关键开关是 `CGO_ENABLED=0`。关掉 cgo 就不再依赖目标机的 glibc，`net` 包会退回纯 Go 实现。

再加 `-trimpath` 去掉构建机的绝对路径，`-ldflags="-s -w"` 去掉符号表和调试信息。

这两个 flag 通常能再省 25%～30%，代价是 `panic` 堆栈里只剩地址，排查时得多备一份带符号的产物。

`-trimpath` 还有一个附带好处：构建可复现。两台机器编出来的二进制校验和一致，做供应链校验时省事很多。

另外 `go build` 默认会尝试写入版本库信息，`-buildvcs=false` 能避免 CI 里因为 `.git` 不在构建上下文中而报错。

静态编译还要照顾 DNS 解析。关掉 cgo 之后，标准库的网络包会自动切换到纯 Go 实现，这也是空镜像里能正常出网的前提。

反过来说，如果服务依赖了必须开 cgo 的库，那 `scratch` 这条路从一开始就走不通，早点换方案更省时间。

### 运行时基镜选择

静态二进制可以直接放进 `scratch`——一个空镜像，零字节。

但 `scratch` 里没有 `/etc/passwd`、没有根证书、没有时区库，要 HTTPS 出网就得自己拷证书。

`gcr.io/distroless/static-debian12:nonroot` 更稳：多约 2MB，自带 CA 证书、时区数据和非 root 用户。

实际项目里我默认 distroless，只有极端在意体积或安全审计硬要求时才退到 `scratch`。

alpine 也常被当成万能答案，但它的 musl libc 与 glibc 在域名解析行为上有差异，偶发的解析超时多半来自这里。

如果服务里有必须开 cgo 的依赖，alpine 基本别想了，直接换 debian 系的 slim 更省心。

体积上 alpine 比 distroless 大六兆，却还要自己补证书，从工程角度看并不划算。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM golang:1.22-alpine AS builder
WORKDIR /src
ENV CGO_ENABLED=0 GOOS=linux
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build -trimpath -ldflags="-s -w" -o /out/api ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/api /api
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/api"]
```

注意 `COPY go.mod go.sum` 单独一行，这是为了让依赖下载这一层能被缓存复用。

后面讲层序时会重点说这件事，它比换基镜更影响日常构建速度。

### Go 侧体积对照

| 方案 | 基础镜像 | 最终体积 | 备注 |
| --- | --- | --- | --- |
| 单阶段 | `golang:1.22` | 1.21GB | 工具链全进生产 |
| 多阶段 + alpine | `alpine:3.20` | 18.4MB | 需装 ca-certificates |
| 多阶段 + distroless | `distroless/static` | 12.1MB | 自带证书与时区 |
| 多阶段 + scratch | `scratch` | 9.8MB | 证书需手动 COPY |

从 1.21GB 到 9.8MB，压缩比超过 120 倍。这不是魔法，只是把 800MB 的编译器留在了 builder 阶段。

我见过不少项目确实写了多阶段，但 builder 和运行阶段共用一个 `FROM`，只换了个别名，等于白做。

判断方法很简单：最终那个 `FROM` 后面跟的镜像名，如果不是 alpine、slim、distroless、scratch 这几类，基本可以认定瘦身没生效。

还有一种更隐蔽的情况：`COPY --from=builder / /` 一把梭。看着干净，实际把工具链原样搬了过去。

## 三、Python 为什么瘦不下来

很多人以为 Python 也能照抄这套，结果 `COPY --from=builder` 之后容器直接起不来。

### 为什么不能静态

Python 没有"静态链接的解释器"这种产物，解释器本身动态链接，依赖 libc、libpython、openssl。

你的业务代码也不是二进制，而是 `.py` 文件，必须由解释器在运行期加载。

所以 Python 镜像的体积下限，就等于"解释器 + 依赖 + 你的代码"，这一块砍不掉。

有人会问，能不能把解释器打包成自解压形式，运行期再展开。技术上可行，但换来的是启动变慢和调试困难，收益不成正比。

更现实的目标是让镜像稳定在一百五十兆上下，并且每一兆都能说清用途。

### wheels 与 venv

更麻烦的是 C 扩展。`psycopg2`、`numpy`、`cryptography` 都要在安装时编译，编译又需要 GCC 和头文件。

这些编译依赖绝不能进运行镜像，否则白瘦身。

标准做法是在 builder 阶段把依赖预编译成 wheel，运行阶段只做离线安装。

`--no-cache-dir` 也必须加，否则 pip 会把下载的包缓存一份在镜像里，白占几百 MB。

### 编译期与运行期分离

还有一个细节：很多包在运行期仍需要系统库，比如 `psycopg2` 要 `libpq.so.5`。

builder 阶段装的是 `libpq-dev`（带头文件），运行阶段要装 `libpq5`（只有运行时库）。

这个区分是 Python 瘦身最容易踩空的地方，缺了就是一句 `ImportError: libpq.so.5`。

用 `--prefix` 可以把依赖装进一个独立目录，整个目录 COPY 过去，不污染系统 `site-packages`。

```bash
# 把依赖装进独立前缀目录，便于整目录 COPY 到运行阶段
pip install --no-cache-dir --prefix=/install -r requirements.txt
du -sh /install/lib/python3.12/site-packages
```

运行阶段只需一句 `COPY --from=builder /install/lib/python3.12/site-packages ...`，不搬 `bin`，也不搬头文件。

`--prefix` 的好处是可预测：产物路径固定，不会因为基础镜像的 Python 版本微调而漂移。

代价是 `bin` 下的可执行脚本不在 `PATH` 里，需要额外处理或直接用 `python -m` 调用。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS builder
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential libpq-dev && rm -rf /var/lib/apt/lists/*
WORKDIR /build
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip wheel -r requirements.txt -w /wheels
```

两个阶段刻意用同一个基础镜像 tag，只差装哪些系统包。这样解释器版本与路径完全一致，不会出现编译期和运行期 ABI 不匹配这种怪事。

运行阶段只补运行时库，编译器和头文件一律不带。

```dockerfile
FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 tzdata ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /wheels /wheels
COPY requirements.txt .
RUN pip install --no-index --find-links=/wheels --no-cache-dir \
    -r requirements.txt && rm -rf /wheels requirements.txt
COPY app ./app
USER 10001
CMD ["python", "-m", "app.main"]
```

关键点有三个：`pip wheel` 在 builder 里编译，`--no-index --find-links` 保证运行阶段不联网，`libpq5` 单独装。

少任何一个，要么镜像大、要么启动失败、要么构建需要外网。

wheel 还有平台标签的区别。`manylinux` 的 x86 与 arm 版本不是同一个包，多架构构建时这一步必须按平台分开跑。

纯 Python 包可以用 `--only-binary=:all:` 强制走 wheel，避免在构建阶段白白触发一次源码编译。

判断某个包到底依赖哪些系统库，最直接的办法是 `ldd` 一下它的共享对象文件。这一步花五分钟，能省下上线后半小时的排查。

### Python 侧体积对照

| 方案 | 基础镜像 | 最终体积 | 说明 |
| --- | --- | --- | --- |
| 单阶段 | `python:3.12` | 1.05GB | 编译器、头文件全在 |
| 多阶段 + slim | `python:3.12-slim` | 268MB | 已去掉编译期依赖 |
| 加 `--no-cache-dir` | `python:3.12-slim` | 186MB | 去掉 pip 缓存 |
| wheels + 运行库精简 | `python:3.12-slim` | 152MB | 只留 `libpq5` 等 |

1.05GB 到 152MB，约 7 倍。和 Go 的 120 倍不在一个量级，这就是语言模型的差别。

认清这一点，就不会再拿"为什么 Python 瘦不到 10MB"去为难同事。

## 四、两份 Dockerfile 对照

把两条流水线画在一起，差异比读代码更直观。

```mermaid
flowchart LR
  A["Go: 源码 + go.mod"] --> B["builder golang:1.22"]
  B --> C["静态二进制 15MB"]
  C --> D["scratch / distroless"]
  D --> E["最终镜像 9.8MB"]
  F["Python: 源码 + requirements"] --> G["builder python:3.12-slim"]
  G --> H["wheels 预编译 + libpq-dev"]
  H --> I["runtime python:3.12-slim"]
  I --> J["最终镜像 152MB"]
```

| 维度 | Go 服务 | Python 服务 |
| --- | --- | --- |
| 最终基镜 | `distroless/static` | `python:3.12-slim` |
| 运行期依赖 | 无（静态链接） | 解释器 + 系统库 |
| 依赖落地方式 | 编进二进制 | wheels 离线安装 |
| 瘦身主要手段 | 换基镜 + 去符号 | 分离编译期与运行期 |
| 压缩比 | 约 120 倍 | 约 7 倍 |
| 调试难度 | 高（无 shell） | 低（有 shell） |

最后一行常被忽略。`distroless` 和 `scratch` 里没有 `sh`，`docker exec` 进去什么都干不了。

所以 Go 服务的排障要提前准备：要么临时切一份带 busybox 的 debug 镜像，要么靠日志和指标。

Python 服务因为带着解释器，反而保留了 `python -c` 这种应急手段。

还有一个隐性差异：Go 的最终镜像里没有 shell，健康检查不能依赖 `curl`，只能用应用自带的探针接口。

Python 镜像有 shell，健康检查写起来方便，但攻击面也更大，两者要各自权衡。

## 五、层序与缓存命中策略

镜像体积是静态结果，构建速度是动态体验，两者都由层序决定。

### 层序重排技巧

Docker 的缓存规则很简单：某层变了，它后面所有层全部失效。

所以要把"变化慢的"放前面，"变化快的"放后面。

依赖清单变化频率远低于业务代码，因此 `COPY requirements.txt` 必须在 `COPY app` 之前。

```dockerfile
# 反例：每次改代码都要重装依赖
COPY . .
RUN pip install -r requirements.txt

# 正例：先依赖，后代码
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
```

### 缓存挂载细节

`--mount=type=cache` 比层缓存更细一档：它把包缓存挂到宿主机，不写进镜像层。

Go 的 `go mod download` 和 `go build` 都该挂，两个 target 分别对应模块缓存和编译缓存。

Python 的 `pip wheel` 也该挂 `/root/.cache/pip`，否则每次构建都重新下载几百 MB。

注意它需要 BuildKit。默认的 `docker build` 在较新版本已经走 BuildKit，但 CI 里老镜像不一定。

构建突然变慢又找不到原因时，先确认 `DOCKER_BUILDKIT=1` 有没有生效。

层缓存的键由父层摘要和当前指令的内容共同决定，`COPY` 的文件一变，后面全部作废。

这也是为什么要把依赖清单和应用代码拆成两句 `COPY`。一句偷懒，整条流水线每次多等几分钟。

顺带提醒，缓存挂载点不要放在会被 `COPY` 覆盖的路径下，否则缓存会被构建内容顶掉。

| 变更内容 | 反例是否命中缓存 | 正例是否命中缓存 |
| --- | --- | --- |
| 改业务代码 | 否（依赖重装） | 是 |
| 改 `requirements.txt` | 否 | 否 |
| 改 README | 否 | 是 |
| 改基础镜像 tag | 否 | 否 |
| 改 `app` 目录 | 否（依赖重装） | 是（仅 COPY 层重建） |

### 裁剪与去符号

除了层序，还有两个"顺手就能省"的动作。

Go 侧是 `-ldflags="-s -w"`，Python 侧是 `find / -name "*.pyc" -delete` 配合 `PYTHONDONTWRITEBYTECODE=1`。

另外 `.dockerignore` 一定要写。`.git` 目录动辄几十 MB，`node_modules`、`__pycache__`、测试数据同理。

一个没写 `.dockerignore` 的项目，`COPY . .` 可能一次带进 200MB 无用文件。

这是性价比最高的一项优化。写完记得验证：构建后用 `docker history` 看 `COPY` 层的大小，和源码目录比一比，差得多说明漏了规则。

## 六、构建缓存挂载与裁剪

上一节提到缓存挂载，这里补一个容易忽略的点：缓存目录不该出现在最终镜像里。

BuildKit 的 cache mount 天然不落层，这是它比"先装后删"更优的根本原因。

`RUN pip install ... && rm -rf /root/.cache` 这种写法虽然也能减体积，但那一层的 diff 里已经写入了数据。

镜像层是叠加的，删掉只是新增一个"白障"层，实际存储并未减少。

| 写法 | 镜像体积 | 构建速度 | 结论 |
| --- | --- | --- | --- |
| 不清理缓存 | 最大 | 最快 | 不可接受 |
| 装完再 `rm -rf` | 仍偏大 | 中等 | 常见误区 |
| `--no-cache-dir` | 小 | 中等 | 可用 |
| `--mount=type=cache` | 小 | 最快 | 推荐 |

所以正确姿势是：能挂载就挂载，不能挂载就 `--no-cache-dir`，别指望 `rm -rf` 救场。

`dive` 的效率评分算的是有效字节占比，冗余文件越多分数越低。新项目先把阈值设在 0.9 更现实，等稳定了再收到 0.95。

## 七、多架构产出与体积复核

现在默认要出 `amd64` 和 `arm64` 两套，尤其是有 ARM 节点的集群或本地 M 系列机器。

### buildx 多架构

`docker build` 单平台够用，多平台必须走 `buildx`，并且要 `--push` 而不是 `--load`。

因为 `--load` 只能把单平台镜像装进本地 `docker images`，多平台清单无处可放。

```bash
docker buildx create --name multi --use --driver docker-container
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --build-arg VERSION=$(git describe --tags --always) \
  -t registry.example.com/shop/api:1.4.0 \
  --push .
docker buildx imagetools inspect registry.example.com/shop/api:1.4.0
```

最后那句 `imagetools inspect` 是验收动作，能确认两个平台的 digest 都在清单里。

多架构镜像在仓库里表现为一个清单，清单里指向两个平台各自的镜像层集合。拉取时由 Docker 按当前架构自动选。

所以别给两个平台打不同的标签，比如 `api:1.4.0-amd64` 和 `api:1.4.0-arm64`。那样部署文件里就得按节点架构分支，维护成本立刻翻倍。

CI 里则更省事，直接用官方 action 把 QEMU 和 buildx 配好。

```yaml
name: image
on:
  push:
    tags: ["v*"]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ghcr.io/acme/api:${{ github.ref_name }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

`cache-to: type=gha,mode=max` 会把中间层也缓存下来，多阶段构建的收益在这一项上最明显。

QEMU 模拟构建 arm64 会比原生慢三到五倍。如果慢到不可接受，就用远程构建机，或者按架构拆成两个 job 并行。

`--build-arg` 传版本号也是同理，别把版本写死在 Dockerfile 里，否则每次发版都要改文件、连带重建下面所有层。

### 体积复核方式

别只看 `docker images` 的总数，要看层。`docker history` 能列出每一层的大小。

```bash
docker images --format 'table {{.Repository}}\t{{.Tag}}\t{{.Size}}' | grep api
docker history --no-trunc api:1.4.0 | head -20
dive api:1.4.0 --ci --lowestEfficiency=0.95
```

`dive` 的 `--ci` 模式可以直接卡在流水线里，效率低于阈值就让构建失败。

这比靠人盯着体积数字靠谱得多。

## 八、运行期依赖不能想当然

瘦身最贵的成本不是时间，是"上线才发现跑不起来"。

### ldd 与依赖核查

Go 侧先确认二进制真的静态。`file` 和 `ldd` 两句话就能定性。

```bash
# 1) 确认二进制是否真的静态
file ./api            # statically linked
ldd ./api             # not a dynamic executable

# 2) 缺库时看它到底找了哪些 so
strace -f -e trace=openat ./api 2>&1 | grep '\.so' | head

# 3) 检查镜像里是否带了证书与时区
docker run --rm --entrypoint sh api:1.4.0 -c \
  'ls /etc/ssl/certs/ca-certificates.crt; ls /usr/share/zoneinfo/Asia/Shanghai'
```

第 3 步在 `scratch` 镜像上会直接失败，因为里面没有 `sh`。这本身就是一条有效信号。

遇到这种情况，用 `docker create` 加 `docker export` 把文件系统导出来检查，不依赖 shell。

Python 侧则用 `pip check` 和一次真实的冷启动请求来验证，别只看 `docker build` 成功。

还有一个容易忘的点：进程以非 root 运行时，某些库会尝试写用户主目录，而 distroless 的用户没有可写目录。

遇到这类报错，先确认代码里有没有硬编码的临时路径，别急着加 `--user root` 把安全边界拆掉。

### 时区与根证书

这两样是"小体积"最经典的副作用。

`scratch` 里没有 `/usr/share/zoneinfo`，`time.Local` 会退回 UTC，日志时间整体偏 8 小时。

`scratch` 里也没有 `/etc/ssl/certs`，任何 HTTPS 出网请求都会报 `x509: certificate signed by unknown authority`。

生产上遇到这类报错，很多人的第一反应是查代理和防火墙，其实九成是镜像里没有根证书。

一条命令就能确认：进容器看 `/etc/ssl/certs` 在不在。没有 shell 的镜像，就用导出文件系统的方式再查。

解决办法只有两个：换 `distroless/static`，或者手动 `COPY` 证书和时区目录。

`distroless` 更省事，多出的 2MB 换来的是一整类问题消失，这笔账很划算。

## 九、六个高频坑与验收清单

### 六个常见坑位

1. `scratch` 里没有 CA 证书，HTTPS 请求全挂，报错还特别像网络问题。
2. 忘了 `CGO_ENABLED=0`，换基镜后启动报 `no such file or directory`。
3. Python 运行阶段装了 `-dev` 包，体积直接反弹 100MB。
4. `COPY . .` 把 `.git`、`node_modules`、`__pycache__` 一起打进镜像。
5. `--mount=type=cache` 在没开 BuildKit 的环境静默失效，构建变慢但没人发现。
6. 多架构构建用了 `--load`，报错信息晦涩，实际是单平台限制。

第 2 条最隐蔽：alpine 上编译时开了 cgo，产物依赖 `musl`，换到 debian 系基镜就找不到。

判断方法就是 `ldd`，只要输出里出现 `libc.musl` 或 `libpthread`，就说明不是静态。

这六条里，只有前两条会造成真实故障，其余都是效率与体积问题。

所以排查顺序应该反过来：先保证能跑，再谈瘦身。反过来做，往往会用一轮线上事故换几兆空间。

### 上线验收清单

- `ldd` 输出为 `not a dynamic executable`（Go 侧）
- 镜像内能读到 `/etc/ssl/certs/ca-certificates.crt`
- 时区文件存在，或代码里显式 `time.LoadLocation("Asia/Shanghai")` 有兜底
- `docker history` 中没有单层超过 100MB 的意外层
- `dive` 效率评分达标，无冗余文件
- 非 root 用户运行，`USER` 指令存在
- 多平台清单用 `imagetools inspect` 确认过
- 冷启动一次真实请求，确认数据库连接与出网都正常

清单不长，但每一条都对应过一次线上事故。

把它贴在发布流程里，比事后复盘便宜得多。

## 写在最后的几点判断

Go 与 Python 的瘦身差距，本质是"编译产物"和"解释器 + 依赖目录"的差距。

Go 能到 10MB，是因为最终镜像里只有一个二进制；Python 停在 150MB，是因为解释器必须跟着走。

理解了这个前提，就不会再追求不切实际的数字，而是把精力放在真正有效的地方：

切干净构建期依赖、排好层序、挂好缓存、验好运行期依赖。

这四件事做完，两个语言都能拿到接近理论下限的结果。
