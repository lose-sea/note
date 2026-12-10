# Docker 镜像底层原理与极致瘦身实战：OverlayFS 分层、缓存命中与多阶段构建最佳实践

> 线上流量突增 5 倍，K8s HPA 毫秒级算出了扩容决策，Pod 却在 `ContainerCreating` 状态足足卡了 4 分半——罪魁祸首不是集群算力不足，而是那个业务代码不到 50 行、打包出来却高达 1.2GB 的臃肿镜像。本文从 OverlayFS 底层机制出发，系统拆解镜像分层、构建缓存、多阶段构建、BuildKit 加速与安全加固实战。

## 一、为什么一个 50 行代码的服务，打出来的镜像却有 1.2GB：臃肿镜像的隐藏代价

很多团队容器化初期都会踩同一个坑：几十行代码的 Go HTTP 接口或轻量 FastAPI 服务，随手写上 `FROM golang:1.22` 或 `FROM python:3.11`，紧接着 `COPY . .`、安装依赖、编译启动，推上仓库一看镜像竟然高达 **1.18GB**。

编译后的 Go 二进制明明只有 14MB，其余 1GB 全被“搭便车”的冗余物吞噬了：完整 Debian 系统占 130MB，`gcc`/`make` 等编译链占 350MB，语言 SDK 与包缓存占 400MB，再叠加未忽略的 `.git` 历史和跨层 `rm -rf` 删不掉的临时压缩包，体积轻松破 GB。在生产 K8s 集群中，臃肿镜像的隐藏代价会被成倍放大：

| 影响维度 | 1.2GB 臃肿镜像 | 30MB 精简镜像 | 线上真实后果 |
| :--- | :--- | :--- | :--- |
| **冷启动与扩容** | 无缓存拉取 + 解压需 45s～120s | 拉取 + 解压仅需 2s～5s | 突发流量下 HPA 扩容远水难救近火，上游直接超时雪崩 |
| **带宽与存储成本** | 每日 200 次发布分发，月出口数 TB | 增量层极小，带宽成本降 80%+ | 跨可用区拉取打满 Registry 与 NAT 带宽，拖垮同集群发布 |
| **节点磁盘驱逐** | `/var/lib/containerd` 暴涨，频触 ImageGC | 磁盘占用极低，可常驻多版快速回滚 | 触及 `imagefs.available` 阈值触发 kubelet 驱逐业务 Pod |
| **安全攻击面** | 自带 `bash`、`curl`、`apt`，常扫出上百 CVE | 仅含业务二进制与 CA 证书，漏洞趋零 | 出现 RCE 漏洞时攻击者可直接利用内置工具下载木马横向渗透 |

更隐蔽的是发布与回滚窗口期：40 副本的核心网关单批滚动替换 10 个 Pod 时，并发拉取并解压 1.2GB 镜像会直接打满宿主机磁盘 IOPS，把发布拖到 15 分钟以上；一旦异常回滚且旧版本已被 GC 清理，MTTR 瞬间翻倍。镜像瘦身本质上是同时优化**交付速度、扩容敏捷性、基础设施成本与运行时安全**的高杠杆工程。

---

## 二、Docker 镜像与 OverlayFS 分层存储原理：lowerdir、upperdir、merged、whiteout 删除陷阱全拆解

按照 OCI 镜像规范，Docker 镜像并非虚拟机那样的整块磁盘文件，而是由 **Manifest 清单**、**Config 配置 JSON**（含环境变量、`ENTRYPOINT` 与各层 `diff_id`）以及**若干只读 Tar 层（Layers）**组成。`Dockerfile` 中每条修改文件系统的指令（`FROM`、`RUN`、`COPY`、`ADD`）都会生成一个新的内容寻址只读层。容器启动时，containerd 调用 Linux 内核联合文件系统 **OverlayFS**（`overlay2` 驱动），把多层只读镜像与可写容器层叠加成统一视图：

```text
+---------------------------------------------------------------+
|  merged/  (容器根目录 /，内核实时合并呈现的统一视图)           |
+---------------------------------------------------------------+
         ^                                       ^
         | 写入/修改/删除 (触发 CoW)              | 只读逐层回退查找
+--------+------------------+       +------------+--------------+
| upperdir/ (容器专属可写层) |       | lowerdir/ (多层只读栈)    |
| - 新建文件直接落盘         |       |   Layer N (业务代码层)    |
| - 改下层文件先复制上来     |       |   Layer 2 (依赖包层)      |
| - 删下层文件写 Whiteout   |       |   Layer 1 (基础镜像层)    |
+---------------------------+       +---------------------------+
         |
+--------+------------------+
| workdir/ (同分区原子中转) |
+---------------------------+
```

- **`lowerdir`**：镜像的全部只读层按从顶到底拼接，容器绝不修改其中任何字节，宿主机上数十个容器借此共享同一份基础镜像磁盘空间。
- **`upperdir`**：每个容器独享的可写层，新建或修改的文件落在此处，容器销毁时清空。
- **`merged`**：容器看到的根目录 `/`，读操作先查 `upperdir`，未命中再沿 `lowerdir` 向下回退，形成上层遮蔽下层的视图。
- **`workdir`**：内核保障跨层原子操作的中转目录，必须与 `upperdir` 位于同一宿主机分区。

### 1. Copy-on-Write（写时复制）的体积翻倍陷阱

当进程修改 `lowerdir` 中的已有文件时，哪怕只改动 1 个字节或仅修改权限元数据，OverlayFS 都会触发 **Copy-on-Write（CoW）**：内核先把整个文件完整复制到 `upperdir`，再在副本上执行修改。

这个机制是 Dockerfile 中最隐蔽的“体积翻倍元凶”：假如第 3 层 `COPY` 了 300MB 静态资源，第 4 层你单独写一句 `RUN chown -R app:app /app`，第 4 层就会触发全量 CoW 把这 300MB 完整再存一份，镜像瞬间变成 600MB。正确做法是使用 `COPY --chown=app:app` 在文件落盘的同一层直接设定属主。

### 2. Whiteout（白化文件）与跨层删除陷阱

因为 `lowerdir` 永远只读，在后一条 `RUN` 里执行 `rm -rf` **绝对无法缩减镜像体积**。若前一层下载解压了 200MB 的 `sdk.tar.gz`，后一层再 `RUN rm -f sdk.tar.gz`，OverlayFS 不会删除底层数据，只在当前层创建同名特殊字符设备（主次设备号 `0/0`，OCI Tar 中记为 `.wh.sdk.tar.gz`；整目录删除则标记 `.wh..wh..opq`），即 **Whiteout 遮蔽机制**。这 200MB 依然留在镜像里，每次 `docker pull` 照样全量拉取解压。因此，同一阶段内的**下载、解压、安装与清理必须用 `&&` 合并在单条 `RUN` 中**，确保临时文件在封存只读层前就彻底物理删除。

---

## 三、基础镜像选型深度对比：Ubuntu/Debian、Slim、Alpine、Distroless 与 Scratch

镜像瘦身的第一刀必须砍在 `FROM` 上，但盲目追小而忽视底层 C 运行库（libc）差异，往往会在生产环境踩出隐蔽大坑。五类主流基础镜像横向对比如下：

| 基础镜像类型 | 典型示例 | 压缩体积参考 | C 运行库 | Shell/包管理 | 核心生产选型建议 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **完整发行版** | `ubuntu:24.04`、`debian:12` | 30MB～50MB（语言版 300MB+） | glibc | 有（bash+apt） | 仅作多阶段构建的 **Builder 编译层** |
| **Slim 精简版** | `debian:12-slim`、`python:3.12-slim` | 28MB～48MB | glibc | 有（sh+apt） | **Python / Node / Java 生产首选**，兼容性极稳 |
| **Alpine 轻量版** | `alpine:3.20`、`node:20-alpine` | 3MB～5MB（语言版 20MB～45MB） | musl libc | 有（ash+apk） | 轻量静态工具或已压测验证的 Node/Go 服务 |
| **Distroless** | `gcr.io/distroless/static-debian12` | 2MB～20MB | 无 / glibc | **无** | 高安全 Go / Rust / Java 生产镜像，攻击面最小 |
| **Scratch** | `scratch`（空镜像） | **0B** | 无 | **无** | 100% 静态链接二进制（需手动拷 CA 与时区） |

### 1. Alpine 的“甜蜜陷阱”：glibc 与 musl libc 的三大实战深坑

很多人一提瘦身就无脑切 `-alpine`，却忽略了 Alpine 底层采用 **musl libc** 而非主流的 **glibc**，在线上引发过三大高频故障：

1. **Python C 扩展 Wheel 失效灾难**：PyPI 上 `numpy`、`pandas`、`grpcio`、`cryptography` 等热门库预编译 `manylinux` wheel 均链接 glibc。Alpine 下 `pip install` 匹配不到预编译包就会退回源码编译，迫使你装上 `gcc`/`musl-dev`，构建耗时从 15 秒飙升到 10 分钟，镜像反而膨胀至 500MB+。
2. **K8s DNS 解析差异**：K8s 默认 `ndots:5` 下，musl 曾因缺乏 TCP 回退与并发 search domain 查询诱发 CoreDNS 超时；即便新版 musl 1.2.4 修复了 TCP 回退，其对 `resolv.conf` 高级选项的支持仍弱于 glibc。
3. **高并发内存分配与线程栈**：musl 的 `mallocng` 在密集多线程小对象分配下锁竞争强于 glibc `ptmalloc`/`jemalloc`，部分 Rust/C++ 服务吞吐下降 15%～30%；且默认线程栈仅 128KB（glibc 为 8MB），深递归程序易触发段错误。

**结论**：Python、Java、C++ 及原生插件较多的 Node 服务，首选 **`-slim`（Debian glibc）**，多花二三十 MB 换取 100% 生态兼容与秒级预编译安装，性价比远胜硬上 Alpine。

### 2. Distroless/Scratch 没 Shell 怎么线上排障？

Go/Rust 静态服务首选 `gcr.io/distroless/static-debian12:nonroot`（约 2MB，内置 CA 证书、时区与非 root 账号）。若用 `scratch`，需从 Builder 拷贝 `/etc/ssl/certs/ca-certificates.crt` 并处理时区（Go 1.15+ 可 `import _ "time/tzdata"`）。线上无 Shell 排障则用 K8s 1.25+ 的 **Ephemeral Containers**：执行 `kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>`，动态挂载诊断容器共享网络与进程命名空间，用完即焚，实现“生产极简、排障无损”。

---

## 四、构建缓存（Build Cache）命中机制：指令顺序设计、`.dockerignore` 治理与依赖文件分离原则

把镜像压小后，决定日常研发幸福感的是构建速度。要让 `docker build` 从 6 分钟降到 15 秒，必须吃透 Build Cache 的失效链条。

### 1. 缓存失效的“多米诺骨牌”规则

构建引擎按指令顺序逐层计算 Cache Key：
- **父层决定子层**：一旦第 k 步发生 `CACHE MISS`，后续第 k+1 到第 N 步无论指令是否改动，全部强制重跑。
- **`RUN` 仅比对指令文本**：引擎不会探测外部软件源是否更新，因此 `RUN apt-get update` 一旦被单独缓存，后续加包就会因索引过期报 404。
- **`COPY` / `ADD` 比对文件校验和**：被复制目录中只要改了一个注释或混入一个临时日志，该层及其后全部缓存立刻击穿。

### 2. 按变更频率从低到高分层排布

编写 `Dockerfile` 的黄金铁律是**把变化最慢、耗时最长的操作放前面，把每次提交必变的业务源码放最后**：
1. **最底层（极少变动）**：`FROM` 锁定小版本基础镜像、系统级运行库安装与时区配置。
2. **中间层（偶尔变动）**：**仅拷贝依赖清单与锁文件**（`go.mod`/`go.sum`、`package.json`/`package-lock.json`、`pyproject.toml`/`uv.lock`），独立执行依赖安装。
3. **业务层（高频变动）**：拷贝业务源码（`COPY ./src ./src`）并执行编译打包。
4. **元数据层（几乎零耗时）**：`ENV`、`EXPOSE`、`USER`、`ENTRYPOINT`。

如果反过来先写 `COPY . .` 再安装依赖，每次改一行日志都会把几百 MB 第三方库推倒重下，白白浪费 90% 的 CI 算力。

### 3. `.dockerignore` 治理：切掉上下文传输与缓存污染源

`docker build .` 的第一步是把构建上下文打包传给守护进程。缺少 `.dockerignore` 时，三类垃圾文件会直接拖垮构建并污染镜像：一是动辄数百 MB 的 **`.git/`**（每次切分支或新 commit 都会击穿 `COPY . .` 缓存，还有泄露历史密钥风险）；二是宿主机本地依赖与产物（`node_modules/`、`.venv/`、`__pycache__/`、`dist/`）；三是 `.env*`、`*.key`、`*.log`、`tests/` 等敏感或无关文件。某前端项目未配 `.dockerignore` 时上下文高达 1.4GB，仅上传就卡 38 秒；补齐后上下文骤降至 4.2MB，传输缩短到 0.3 秒。

---

## 五、多阶段构建（Multi-Stage Build）工程实战：把编译工具链彻底留在构建层

**多阶段构建**允许在同一个 `Dockerfile` 中通过多个 `FROM ... AS <stage>` 划分“构建态”与“运行态”：Builder 阶段放心使用完整 SDK 和编译器，Runtime 阶段切换到极简基础镜像，通过 `COPY --from=builder` 只提取最终可执行文件或运行产物，所有编译器、源码与中间缓存自动丢弃，不进入最终镜像。

### 1. 主流技术栈多阶段瘦身实测数据（linux/amd64）

| 技术栈场景 | 原始单阶段体积 | 多阶段瘦身关键动作 | 最终体积 | 压缩率 |
| :--- | :--- | :--- | :--- | :--- |
| **Go HTTP/gRPC** | `golang:1.22`：**965MB** | `CGO_ENABLED=0` + `-ldflags="-s -w"` 静态编译；Runtime 用 `distroless/static:nonroot` | **16.8MB** | **-98.3%** |
| **Python FastAPI** | `python:3.12`：**1.14GB** | Builder 在 `slim` 中用 `gcc` 构建 `/opt/venv`；Runtime 仅拷贝 `/opt/venv` + 源码 + `libpq5` | **138MB** | **-87.9%** |
| **Node.js Next.js** | `node:20`：**1.32GB** | 开启 `output: 'standalone'` 自动裁剪最小依赖树；Runtime 用 `node:20-slim` 仅拷产物 | **142MB** | **-89.2%** |
| **Java Spring Boot** | `maven + temurin`：**890MB** | `jlink` 定制精简 JRE + `layertools` 分层解包 Jar；Runtime 基于 `debian:12-slim` | **124MB** | **-86.1%** |

### 2. Go 服务多阶段构建标杆模板（965MB -> 17MB）

```dockerfile
# syntax=docker/dockerfile:1.7
FROM golang:1.22.5-bookworm AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app
COPY --from=builder --chown=nonroot:nonroot /out/server /app/server
EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["/app/server"]
```

工程细节：`-trimpath` 剥离宿主机绝对路径以防信息泄露并保证可复现；`-ldflags="-s -w"` 去掉符号表与 DWARF 调试信息可再省 25%～30% 体积（不影响线上 `panic` 栈追踪）。不建议用 UPX 加壳压缩——它会拖慢冷启动并破坏多副本共享代码段内存页，反推高宿主机 RSS 内存。Python 服务则可将独立 `/opt/venv` 整体跨阶段拷入 `-slim` 运行层，把 `build-essential` 彻底留在 Builder 阶段。

---

## 六、BuildKit 进阶加速：`--mount=type=cache` 依赖缓存挂载、`--mount=type=secret` 密钥安全注入与并发构建

Docker 23.0+ 默认启用的 **BuildKit** 引入了基于 LLB 的有向无环图（DAG）执行引擎：互不依赖的多阶段（如前端与后端构建）自动并行执行，未被引用的阶段直接跳过；在首行声明 `# syntax=docker/dockerfile:1.7` 后，更可解锁三大挂载利器：

1. **`--mount=type=cache`（依赖缓存挂载）**：传统构建中，只要 `requirements.txt` 新增一个 10KB 小包，缓存击穿就得重下全部 80 个依赖。`type=cache` 在 BuildKit 守护进程侧持久化维护缓存目录，执行 `RUN` 时挂载、结束时卸载——**既跨次复用下载缓存，又不占用最终镜像 1 字节体积**。
2. **`--mount=type=secret`（密钥安全注入）**：切忌用 `ARG`/`ENV` 传入私有 PyPI/npm Token，因为它们会明文残留在 `docker history --no-trunc` 中。`type=secret` 将密钥通过内存 tmpfs 临时挂载到 `/run/secrets/<id>`，该行命令结束即销毁，镜像层零残留。
3. **`--mount=type=bind`（只读绑定挂载）**：直接从构建上下文零拷贝读取清单文件，连临时 `COPY` 层都省了。

### BuildKit 组合加速模板（Python + CI 远端缓存）

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS builder
WORKDIR /app
RUN rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN --mount=type=cache,target=/root/.cache/pip \
    --mount=type=bind,source=requirements.txt,target=requirements.txt \
    --mount=type=secret,id=pip_conf,target=/etc/pip.conf \
    pip install -r requirements.txt
```

在无状态 CI Runner（GitLab CI / GitHub Actions）中，通过 `buildx` 传入密钥并开启远端镜像仓库缓存：

```bash
docker buildx build --secret id=pip_conf,src=./ci-pip.conf \
  --cache-from type=registry,ref=reg.internal/app/order:cache \
  --cache-to type=registry,ref=reg.internal/app/order:cache,mode=max \
  -t reg.internal/app/order:v2.4.1 --push .
```

两个避坑点：第一，`apt` 缓存挂载必加 **`sharing=locked`** 防并发锁冲突，且需先删 Debian 自带 `docker-clean` 钩子；第二，CI 远程缓存必须指定 **`mode=max`**（默认 `mode=min` 不导出 `builder` 中间层缓存）。某电商团队接入 BuildKit + `mode=max` 后，12 个微服务的平均 CI 构建耗时从 **9 分 40 秒** 压降至 **1 分 15 秒**。

---

## 七、容器镜像安全加固：非 root 用户运行、只读根文件系统、清理构建残留与漏洞扫描

镜像瘦身天然缩减攻击面，但要通过生产安全基线与合规审计，还必须落地四道纵深防线：

1. **强制非 root 数字 UID 运行**：容器内 UID 0 与宿主机内核 root 本质等价，遇到内核提权或挂载失误后果严重。应在 `Dockerfile` 创建高位专属账号（`UID/GID >= 10000`、`--shell /sbin/nologin`），服务监听 `8080` 等非特权端口，并写数字格式 **`USER 10001:10001`**，直接适配 K8s `runAsNonRoot: true` 校验（写用户名常因 kubelet 无法解析字符串 UID 被拒）。
2. **只读根文件系统**：日志直出 `stdout/stderr`，配合 K8s 开启 `readOnlyRootFilesystem: true`、`allowPrivilegeEscalation: false` 并 `drop: ["ALL"]`，仅对 `/tmp` 等必要目录挂载限额内存型 `emptyDir`，让攻击者连木马都无法落盘。
3. **清理构建残留**：装包必带 `--no-install-recommends`；生产镜像剥离 `curl`、`wget`、`nc`、`gcc` 等“离地攻击工具箱”，并清除无用 SUID/SGID 特权位。
4. **量化验收与漏洞门禁（`dive` + `Trivy`）**：用 `dive` 查各层空间浪费，用 `Trivy` 阻断高危 CVE 并生成 SBOM：

```bash
# 1. dive 量化检查各层重复拷贝与 Whiteout 空间浪费（CI 门禁）
dive reg.internal/app/order:v2.4.1 --ci --highestWastedBytes=20MB

# 2. Trivy 拦截已有补丁的 HIGH/CRITICAL 漏洞，并生成 SPDX SBOM
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 reg.internal/app/order:v2.4.1
trivy image --format spdx-json -o sbom.json reg.internal/app/order:v2.4.1
```

搭配 `--ignore-unfixed` 只拦截上游已有修复版本的高危漏洞，既守住安全底线，又避免因上游未发补丁卡死全员发布。

---

## 八、Dockerfile 常见 8 个反模式复盘与上线前镜像评审清单

复盘数十个生产集群的镜像治理案例，90% 的体积膨胀、构建缓慢与线上停机抖动都栽在以下 8 个反模式上：

1. **`FROM` 使用 `:latest` 或大版本浮动标签**：上游基础镜像静默升级底层 OS 或小版本，导致同一代码昨天能过今天报错；**正解**：锁定精确小版本甚至 SHA256 Digest。
2. **跨 `RUN` 删除临时文件**：触发 OverlayFS Whiteout 遮蔽而非物理删除，体积一字节没少；**正解**：单条 `RUN` 内 `&&` 清理，或用多阶段直接丢弃构建层。
3. **拆分 `apt-get update` 与 `apt-get install`**：`update` 被缓存导致后续加包因索引过期 404；**正解**：两者永远写在同一条 `RUN` 内并配 `--no-install-recommends`。
4. **无脑 `COPY . .` 且缺少 `.dockerignore`**：把 `.git`、`.env` 和本地依赖全塞进镜像并击穿依赖缓存；**正解**：依赖文件与源码分离拷贝，仓库强制维护 `.dockerignore`。
5. **跨层执行 `RUN chown -R` / `chmod -R`**：触发全量 CoW 复制，令大目录镜像体积直接翻倍；**正解**：使用 `COPY --chown=10001:10001 --chmod=755` 同层赋权。
6. **用 `ARG`/`ENV` 传私有仓库密钥**：明文永久暴露在镜像历史记录中；**正解**：构建期走 BuildKit `--mount=type=secret`，运行期走 K8s Secret。
7. **滥用 `ADD` 代替 `COPY`**：`ADD` 的自动解压与远程拉取行为隐蔽且难清理；**正解**：除明确需解压本地 tar 包外一律用 `COPY`。
8. **用 Shell 格式写 `ENTRYPOINT`/`CMD`**：如 `CMD python app.py` 会让 `/bin/sh -c` 占据 PID 1 且不转发 `SIGTERM`，导致 K8s 每次发版硬等 30 秒后被 `SIGKILL` 强杀触发 502；**正解**：一律用 exec JSON 数组格式 `ENTRYPOINT ["/app/server"]`。

### 上线前镜像评审清单（PR Review / CI 门禁）

| 维度 | 核心检查项 | 推荐验收标准 |
| :--- | :--- | :--- |
| **体积与分层** | 基础镜像精简且锁定精确版本 | 禁用 `:latest`；Go/Rust `< 30MB`，Python/Node/Java `< 200MB` |
| **体积与分层** | 多阶段构建且无跨层冗余浪费 | `dive --ci` 效率分 `>= 95%`，Wasted Space `< 20MB` |
| **构建效率** | `.dockerignore` 与依赖层分离 | 排除 `.git`/本地依赖；改业务代码时依赖层 100% 命中缓存 |
| **构建效率** | BuildKit 缓存挂载与 CI 远端缓存 | 依赖安装用 `type=cache`，CI 推送 `type=registry,mode=max` |
| **安全基线** | 非 root 数字 UID 与只读根文件系统 | 声明 `USER 10001:10001`，适配 K8s `runAsNonRoot` + `readOnlyRootFilesystem` |
| **安全基线** | 密钥零残留与漏洞门禁通过 | `docker history` 无凭据；`Trivy` 无已修复 `CRITICAL/HIGH` CVE |
| **优雅停机** | exec 入口格式与证书/时区完备 | JSON 数组 `ENTRYPOINT` 正常响应 `SIGTERM`；验证 HTTPS 与时区无误 |

### 结语

把 1.2GB 镜像压到 20MB～140MB，改动的只是几十行 `Dockerfile`，背后考验的是对 OverlayFS、libc 生态、DAG 缓存与最小权限安全的系统理解。下次面对漫长的 CI 进度条或 K8s `Pulling image` 告警，先跑一遍 `dive` 与 `docker history`，亲手卸掉层层叠加的历史包袱，整个交付链路都会随之轻快起来。
