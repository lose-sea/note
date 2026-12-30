# Docker 多架构镜像构建解析：Manifest List 与跨平台编译取舍

> 随着云原生集群混部 x86_64 与 ARM64 节点以及本地工作站向 Apple Silicon 迁移，单架构镜像已无法覆盖完整交付链路。理解 OCI 镜像索引机制，并在 QEMU 模拟、交叉编译与原生异构构建间合理取舍，是保障构建效率与运行稳定的关键。

## 一、多架构镜像背景与平台标识规范

早期容器交付中，单个镜像标签通常仅对应单一 CPU 架构。当集群同时挂载 x86_64 与 ARM64（如 AWS Graviton、鲲鹏）节点时，单架构镜像在异构节点启动会直接触发 `exec format error`。

解决该问题并非为各架构拆分标签名，而是借助镜像清单索引层实现“单标签、多架构透明分发”。容器运行时拉取镜像时，会依据宿主机操作系统与 CPU 架构自动筛选匹配变体。

### 1.1 异构算力下的镜像兼容问题

不同指令集在二进制编码、寄存器布局与系统调用号上存在根本差异。Linux 内核虽提供一致的 POSIX 接口，但用户态 ELF 可执行文件与动态链接库仍强绑定处理器指令集。

若镜像仅含 `amd64` 二进制文件，调度至 `arm64` 节点后，内核校验 ELF 头部 `e_machine` 字段即会拒绝执行。即便纯 Python 或 Node.js 脚本与架构无关，其底层解释器与 C 扩展依然依赖具体架构。

此外，在混合集群中若以 `app:v1.2-amd64` 与 `app:v1.2-arm64` 区分标签，会导致 Helm Chart 与部署清单复杂度上升，难以用单一声明式配置实现跨架构弹性扩缩。

### 1.2 平台三元组与架构变体规范

OCI 规范以 `os/architecture[/variant]` 三元组标识运行平台。`os` 常见为 `linux` 或 `windows`；`architecture` 沿用 Go `GOARCH` 命名，如 `amd64`、`arm64`、`arm`、`ppc64le`、`s390x`。

`variant` 用于区分同架构下的子版本与指令集扩展，如 32 位 ARM 的 `linux/arm/v7`、`linux/arm/v6` 与 64 位 ARM 的 `linux/arm64/v8`。在 `containerd` 与 Docker 中，`linux/arm64` 与 `linux/arm64/v8` 会归一化为同一目标平台。

随着 x86_64 微架构分级（x86-64-v2/v3/v4）普及，规范也预留了 `variant` 声明扩展能力。规划多架构矩阵时应明确最小覆盖集，通常优先支持 `linux/amd64` 与 `linux/arm64`，避免无谓消耗构建算力。

## 二、OCI 索引与清单列表结构解析

多架构镜像并非将多平台文件层塞进同一压缩包，而是引入轻量级元数据间接引用。仓库标签先指向索引文档，再由索引按平台指向各自独立的单架构镜像清单。

### 2.1 清单列表与镜像索引的演进

早期 Docker Registry V2 引入 Manifest List（`application/vnd.docker.distribution.manifest.list.v2+json`）聚合多份架构清单，随后 OCI 将其标准化为 OCI Image Index（`application/vnd.oci.image.index.v1+json`）。

两者 JSON 结构高度兼容，均通过 `manifests` 数组记录子清单的媒体类型、摘要（digest）、字节大小与 `platform` 元数据。区别在于 OCI Image Index 扩展了注解与引用关系，可原生承载 SBOM 与构建溯源证明（Provenance Attestation）。

| 元数据类型 | 媒体类型标识 | 多架构索引 | 溯源扩展 | 典型兼容与使用特征 |
| --- | --- | --- | --- | --- |
| Docker 单架构清单 | `application/vnd.docker.distribution.manifest.v2+json` | 不支持 | 不支持 | 兼容全部历史 Docker 客户端与仓库 |
| Docker Manifest List | `application/vnd.docker.distribution.manifest.list.v2+json` | 支持 | 有限 | 广泛兼容旧版私有仓库与同步工具 |
| OCI 单架构清单 | `application/vnd.oci.image.manifest.v1+json` | 不支持 | 基础注解 | 符合现代 OCI 规范的标准单架构产物 |
| OCI Image Index | `application/vnd.oci.image.index.v1+json` | 支持 | 原生支持 | Buildx 默认输出，需仓库支持 OCI 索引 |

工程中需留意：新版 Buildx 默认开启构建溯源证明（provenance），这会使单架构构建产物也被包装为 OCI Image Index，内含真实架构清单与一个 `unknown/unknown` 证明清单。若私有仓库版本较旧无法解析，可通过 `--provenance=false` 关闭证明或升级仓库。

以下为典型的 OCI Image Index 结构示例，声明了 `linux/amd64` 与 `linux/arm64` 双架构子清单：

```json
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.index.v1+json",
  "manifests": [
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:4a8f12c9e7b10d3e8f021a5b9c7e4d2a1f6c8b9e0d1a2b3c4d5e6f7a8b9c0d1e",
      "size": 1482,
      "platform": { "architecture": "amd64", "os": "linux" }
    },
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:9c3e71b4a5d82f1c6b4e9a0d2f5c8e1b3a7d9f0c2e4b6a8d1f3c5e7a9b0d2f4e",
      "size": 1486,
      "platform": { "architecture": "arm64", "os": "linux", "variant": "v8" }
    }
  ]
}
```

### 2.2 拉取协商与摘要寻址流程

容器运行时拉取镜像时，会在 HTTP `Accept` 头中声明自身支持的索引与单架构清单类型。镜像仓库返回顶层索引文档及 `sha256` 摘要。

客户端解析 `manifests` 数组，按本机内核的操作系统、架构及变体精确匹配条目，再凭对应 `digest` 发起二次请求，拉取单架构清单、配置 JSON 与压缩文件层。

```mermaid
flowchart LR
    A["容器运行时发起拉取"] --> B["请求镜像标签并携带 Accept 头"]
    B --> C["镜像仓库返回 OCI Image Index"]
    C --> D{"匹配宿主机 os/arch/variant"}
    D -->|"linux/amd64"| E["按摘要拉取 amd64 单架构清单"]
    D -->|"linux/arm64/v8"| F["按摘要拉取 arm64 单架构清单"]
    E --> G["并发下载 Config 与文件层"]
    F --> G
```

整个寻址链条基于内容寻址（CAS），顶层索引摘要与各子清单摘要强密码学绑定。任一子架构文件层发生字节变动，其子清单摘要与顶层索引摘要均会联动更新，保证跨平台分发完整性。

## 三、Buildx 构建架构与多节点调度机制

传统 `docker build` 采用单线程顺序执行，缺乏多平台并发与外部缓存能力。现代 Docker CLI 已将默认构建后端切换为 BuildKit，并通过 `docker buildx` 提供统一多架构编排接口。

### 3.1 构建驱动与隔离模型

Buildx 通过“驱动（Driver）”抽象底层 BuildKit 实例运行形态，不同驱动在多架构与输出能力上边界清晰。

内置 `docker` 驱动直接复用本地守护进程中的 BuildKit。在未启用 containerd 镜像存储的传统环境中，受限于本地单架构镜像库模型，该驱动无法导出多架构索引，也不支持外部缓存后端。

`docker-container` 驱动在独立容器中运行专用 BuildKit 守护进程，完整支持多平台并发构建、OCI 索引合成、SBOM 注入与远端缓存读写，是最常用的多架构构建驱动。此外，`kubernetes` 与 `remote` 驱动可直连集群内或远端常驻 BuildKit 节点。

以下命令创建支持多平台的 `docker-container` 构建器并查看可用平台：

```bash
# 创建基于容器隔离的 Buildx 构建器并设为默认
docker buildx create \
  --name multiarch-builder \
  --driver docker-container \
  --driver-opt network=host \
  --use

# 启动构建器实例并检查所支持的平台与状态
docker buildx inspect --bootstrap
```

输出模式方面需区分 `--push` 与 `--load`。传统本地镜像库无法存储多架构 Manifest List，同时指定多平台与 `--load` 会直接报错；多架构构建通常需配合 `--push` 推送仓库，或通过 `--output type=oci,dest=./image.tar` 导出 OCI 归档包。

### 3.2 多平台构建图调度方式

BuildKit 底层以 LLB（Low-Level Builder）有向无环图表示构建步骤，将 Dockerfile 指令转化为带依赖关系的图节点，而非简单逐行执行。

传入 `--platform linux/amd64,linux/arm64` 后，前端为每个平台展开独立 LLB 子图并并发求值。各子图共享内容寻址缓存池，与架构无关的前置阶段仅执行一次，平台分支则并行推进。

全部平台构建结束后，导出器自动汇总各架构清单与摘要，合成顶层 OCI Image Index 并一次性写入目标仓库，省去手工逐平台打包再拼接索引的繁琐流程。

## 四、QEMU 用户态模拟与指令翻译原理

在仅有 `amd64` 构建机的环境下，QEMU 用户态模拟是最零侵入的多架构入门方案，无需修改 Dockerfile 即可在 x86_64 宿主机运行 `arm64` 容器指令。

### 4.1 内核二进制格式拦截机制

QEMU 用户态模拟在容器内生效依赖 Linux 内核的 `binfmt_misc` 模块。该模块通过匹配可执行文件头部的魔数与掩码，识别非本机架构的 ELF 二进制文件。

当容器内执行 AArch64 架构的 `/bin/sh` 时，内核在 `execve` 路径匹配 `binfmt_misc` 规则，将其透明重定向至已注册的解释器（如 `qemu-aarch64-static`）。

容器场景中标志位 `F`（fix-binary）至关重要：注册规则时内核立即打开宿主机上的 QEMU 二进制并持有文件描述符。此后即便容器运行在隔离挂载命名空间中、根文件系统不含 QEMU 文件，内核仍可通过该描述符完成指令翻译。

以下命令通过 `tonistiigi/binfmt` 注册多架构模拟器并核验 ARM64 规则标志：

```bash
# 安装全部常见架构的静态 QEMU 模拟器并注册 binfmt_misc
docker run --privileged --rm tonistiigi/binfmt --install all

# 核对 aarch64 规则是否启用 F 标志（支持容器隔离命名空间）
cat /proc/sys/fs/binfmt_misc/qemu-aarch64
# 期望输出中 flags 包含 F，例如：flags: POCF
```

### 4.2 指令翻译开销与适用边界

QEMU 采用动态二进制翻译技术（TCG），运行期将目标架构（如 ARM64）机器码块实时转为中间表示，再编译为宿主机（如 x86_64）机器码执行。

该机制对解压、轻量脚本或依赖下载等 I/O 密集型步骤影响有限，但对 C/C++ 大型编译、Rust Cargo 构建、Python C 扩展编译及大型前端打包等计算密集型任务会造成显著减速。

此外，QEMU 在系统调用与并发原语模拟上存在边界。涉及异步抢占信号（如 Go GC）、JVM JIT 路径或复杂 `io_uring`/`futex` 竞争的多线程工具在模拟态下偶发死锁或段错误。因此，QEMU 适合轻量镜像与原型验证，不宜作为重型编译流水线的长期主力。

## 五、原生跨平台编译与构建参数传递

为规避 QEMU 的性能与稳定性瓶颈，工业界多采用“宿主机原生交叉编译 + 目标架构精简运行镜像”的两阶段模式：编译阶段运行于宿主机原生 CPU，最终运行镜像仅接收目标架构二进制产物。

### 5.1 构建阶段平台内置变量解析

BuildKit 在解析多架构 Dockerfile 时，自动向全局作用域注入两组只读参数，无需 `--build-arg` 手动传入：

- **构建端变量**：`BUILDPLATFORM`、`BUILDOS`、`BUILDARCH`、`BUILDVARIANT`，固定表示宿主机平台（如 x86_64 宿主机上 `BUILDARCH` 恒为 `amd64`）。
- **目标端变量**：`TARGETPLATFORM`、`TARGETOS`、`TARGETARCH`、`TARGETVARIANT`，表示当前 LLB 分支的目标平台（如 `linux/arm64` 分支中 `TARGETARCH` 为 `arm64`）。

编译阶段声明 `FROM --platform=$BUILDPLATFORM` 可强制在宿主机原生指令集运行，绕开 QEMU；最终运行阶段省略 `--platform`（默认 `$TARGETPLATFORM`），仅通过 `COPY --from=builder` 拷贝产物，全程零指令模拟。

需注意 Dockerfile 变量作用域：在每个 `FROM` 阶段内部，若 `RUN` 指令需引用 `TARGETOS` 或 `TARGETARCH`，必须在当前阶段内以无默认值方式重新声明 `ARG TARGETOS TARGETARCH`。

### 5.2 常见语言交叉编译模式

不同语言对交叉编译的原生支持度差异明显，需结合工具链特性选型。

Go 在关闭 CGO（`CGO_ENABLED=0`）时开箱支持跨平台编译，仅需传入 `GOOS=$TARGETOS` 与 `GOARCH=$TARGETARCH` 即可在 `amd64` 宿主机高速生成静态 `arm64` 二进制。示例如下：

```dockerfile
# syntax=docker/dockerfile:1.7
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download

COPY . .
ARG TARGETOS TARGETARCH
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} \
    go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/server

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/app /usr/local/bin/app
ENTRYPOINT ["/usr/local/bin/app"]
```

对于 C/C++、Rust 或开启 CGO 的项目，交叉编译还涉及目标架构头文件、C 标准库与链接路径（sysroot）。手动拼装工具链易出错，可借助 BuildKit 生态工具 `tonistiigi/xx` 自动映射交叉编译环境：

```dockerfile
# syntax=docker/dockerfile:1.7
FROM --platform=$BUILDPLATFORM tonistiigi/xx:1.4 AS xx

FROM --platform=$BUILDPLATFORM debian:bookworm-slim AS builder
COPY --from=xx / /
RUN apt-get update && apt-get install -y --no-install-recommends \
    clang lld make pkg-config

ARG TARGETPLATFORM
RUN xx-apt-get update && xx-apt-get install -y --no-install-recommends \
    libc6-dev libssl-dev

WORKDIR /src
COPY . .
RUN CC=xx-clang make -j"$(nproc)" \
    && xx-verify /src/build/service

FROM debian:bookworm-slim
COPY --from=builder /src/build/service /usr/local/bin/service
ENTRYPOINT ["/usr/local/bin/service"]
```

上述配置中，`xx-apt-get` 自动按 `TARGETPLATFORM` 安装目标架构头文件与库，`xx-clang` 补全 `--target` 与 sysroot，最后由 `xx-verify` 校验产物 ELF 架构是否与目标平台一致，杜绝误打宿主机二进制。

若 Python、Ruby 或 Node.js 项目包含大量需源码编译的原生 C/C++/Rust 扩展（如深度学习算子库或数据库驱动），维护交叉 sysroot 成本过高，此时更适合采用原生异构节点构建。

## 六、远程原生节点协同构建模式对比

面对强依赖原生动态库、CGO 或复杂二进制扩展的工程，可将异构物理机或云服务器组合成统一构建集群，由各架构节点原生承担对应平台构建。

### 6.1 远程构建节点的接入拓扑

Buildx 的 `docker-container` 驱动支持将多台异构 Docker 上下文纳入同一逻辑构建器。先通过 `create` 注册主节点，再用 `--append` 追加异构从节点，调度器将自动探测并按平台路由任务：

```bash
# 为远程 ARM64 构建机注册 SSH 上下文
docker context create node-arm64 --docker "host=ssh://builder@arm64.internal"

# 创建逻辑构建器并先挂载当前 amd64 节点
docker buildx create --name hybrid-builder \
  --driver docker-container \
  --platform linux/amd64 \
  --use

# 追加远程 arm64 原生节点并引导初始化
docker buildx create --name hybrid-builder \
  --append --platform linux/arm64 \
  node-arm64
docker buildx inspect --bootstrap
```

执行多平台 `--push` 时，客户端将构建上下文发送至各节点，`amd64` 与 `arm64` 节点分别在原生 CPU 上并行构建，最终由发起端聚合推送 OCI Image Index。该方案零 Dockerfile 改造且语义一致，但需维护异构节点并承担上下文跨网传输开销。

### 6.2 三类构建方案耗时推导对比

为量化各方案效率差异，以下设定一组假设输入用于推导演示（非实测结果）：假设某含原生 C++ 依赖的服务在单一原生架构上编译打包基准耗时 `T0 = 4 min`，远程上下文同步耗时 `T_net = 0.5 min`，推送与索引合成耗时 `T_push = 0.5 min`。

进一步假设 QEMU 指令翻译减速倍数 `k = 6`（ARM64 模拟耗时 `24 min`），原生交叉编译环境额外开销 `T_cross = 0.5 min` 且单机双平台串行叠加。在此假设输入下，构建双架构的总墙钟时间推导如下：

- **QEMU 模拟模式**：`amd64` 原生 `4 min` 与 `arm64` 模拟 `24 min` 并发，受慢分支主导，总耗时约为 `max(4, 24) + 0.5 = 24.5 min`。
- **原生交叉编译模式**：双平台于宿主机原生编译，按串行保守估算约为 `2 * (4 + 0.5) + 0.5 = 9.5 min`；若复用依赖下载阶段还可进一步缩短。
- **远程原生节点协同**：两节点完全并行，计入上下文传输与推送，总耗时约为 `0.5 + 4 + 0.5 = 5.0 min`。
- **CI 矩阵构建 + 索引合并**：各架构 Runner 本地拉取代码，并行完成后执行轻量合并（假设 `0.2 min`），总耗时约为 `4 + 0.5 + 0.2 = 4.7 min`。

下表综合对比了四种多架构构建方案的工程特征与适用边界：

| 构建方案 | 执行载体 | Dockerfile 改造 | 编译性能特征 | 基础设施成本 | 最佳适用场景 |
| --- | --- | --- | --- | --- | --- |
| QEMU 用户态模拟 | 单架构主机 + `binfmt_misc` | 零改造 | 计算密集型显著变慢 | 极低，仅注册模拟器 | 轻量脚本镜像、快速验证 |
| 原生交叉编译 | 单架构主机 + `$BUILDPLATFORM` | 中等，改写变量与工具链 | 接近原生，无模拟开销 | 低，无需 ARM 构建机 | Go、纯 Rust、前端静态站 |
| 远程原生节点协同 | Buildx 逻辑异构集群 | 极低 | 双架构全原生并发 | 中高，需运维异构节点 | 重型 C/C++、CGO、原生扩展 |
| CI 矩阵 + 清单合并 | 独立 `amd64`/`arm64` Runner | 低，拆分为构、合两阶段 | 原生并发无跨机传上下文 | 中等，按需用托管 Runner | 标准化大规模多架构 CI/CD |

## 七、多架构构建缓存复用与流水线实践

多架构构建会使中间层翻倍，若缓存机制设计不当，既拖慢持续集成周期，还可能引发跨架构缓存污染。

### 7.1 远端缓存后端与分层隔离

无状态 CI Runner 的本地磁盘缓存随任务销毁，必须启用 BuildKit 外部缓存导入（`--cache-from`）与导出（`--cache-to`）。

导出模式 `mode=min` 仅保存最终镜像层的元数据，会丢弃多阶段编译中间层；显式指定 `mode=max` 才能保留全阶段缓存索引，是多阶段多架构流水线的必备选项。

| 缓存后端 | 支持 `mode=max` | 跨 Runner 共享 | 生命周期管理 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| `inline` | 否（仅 `min`） | 支持，随镜像存储 | 随标签覆盖清理 | 单阶段极简镜像 |
| `registry` | 是 | 支持，独立缓存标签 | 依赖仓库 GC 回收 | 私有仓库与跨云 CI |
| `gha` | 是 | 同仓库共享 | 受配额与 LRU 淘汰 | GitHub Actions 流水线 |
| `local` | 是 | 需挂载共享目录 | 由宿主机或 CI 控制 | 自建持久化构建机 |
| `s3` | 是 | 支持，跨集群共享 | 对象存储生命周期规则 | 大规模自托管构建集群 |

使用 `RUN --mount=type=cache` 时必须区分架构无关与架构相关目录。源码依赖缓存（如 `/go/pkg/mod`、`/root/.npm`）可跨架构共享，但包含编译目标文件的目录（如 Rust `target/`、CMake 构建目录）必须在缓存 `id` 中拼入 `$TARGETARCH`（如 `id=cmake-$TARGETARCH`），防止并发覆盖写脏。

### 7.2 持续集成流水线与单架构拼接

在大型持续集成平台中，更稳健的方案是将构建拆分为“矩阵并发原生构建”与“索引清单合并”两阶段。

第一阶段在各原生 Runner 上独立构建，通过 `--output type=image,name=...,push-by-digest=true` 仅按摘要推送单架构产物；第二阶段汇总各架构 `digest`，调用 `docker buildx imagetools create` 合成统一 OCI Image Index 并绑定语义标签：

```yaml
jobs:
  build-arch:
    strategy:
      matrix:
        include:
          - platform: linux/amd64
            runner: ubuntu-latest
          - platform: linux/arm64
            runner: ubuntu-24.04-arm
    runs-on: ${{ matrix.runner }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          platforms: ${{ matrix.platform }}
          outputs: type=image,name=ghcr.io/org/app,push-by-digest=true
          cache-from: type=registry,ref=ghcr.io/org/app:buildcache
          cache-to: type=registry,ref=ghcr.io/org/app:buildcache,mode=max
```

最终索引推送后，应在流水线增加清单验收门禁，防止漏发架构或单架构清单覆盖最终标签。以下 Python 脚本读取 `docker buildx imagetools inspect --raw` 输出并核验索引完整性：

```python
import json
import sys

REQUIRED = {("linux", "amd64"), ("linux", "arm64")}
doc = json.load(sys.stdin)
media = doc.get("mediaType", "")
if "index" not in media and "manifest.list" not in media:
    sys.exit(f"非多架构索引类型: {media}")

found = set()
for item in doc.get("manifests", []):
    plat = item.get("platform", {})
    key = (plat.get("os"), plat.get("architecture"))
    if key != ("unknown", "unknown") and item.get("digest", "").startswith("sha256:"):
        found.add(key)

missing = REQUIRED - found
if missing:
    sys.exit(f"缺失目标平台: {sorted(missing)}")
print("多架构索引校验通过:", sorted(found))
```

将该脚本嵌入发布门禁，可在镜像入集群前及时拦截单架构覆盖、摘要异常与平台缺失问题。

## 八、多架构镜像交付要点与上线清单

多架构镜像落地涵盖元数据规范、构建路径选型、缓存隔离与仓库兼容治理四个维度。

### 8.1 核心技术要点与选型原则

在架构选型与长期演进中可遵循以下客观原则：

- **元数据标准优先**：对外标签始终维持 OCI Image Index 或 Docker Manifest List，禁止不同架构覆盖同一标签；对接旧版私有仓库前核验其对 OCI Index 与 provenance 条目的解析能力。
- **按编译特征分流**：轻量脚本类服务可用 QEMU 降本；Go 与纯 Rust 优先采用 `--platform=$BUILDPLATFORM` 原生交叉编译；含重型 C/C++、CGO 及原生扩展的工程应直接选用异构原生 Runner 矩阵构建并合并索引。
- **严控缓存隔离**：多阶段构建开启 `mode=max`，并将依赖下载与目标文件编译拆分至不同缓存 `id`，杜绝并发写脏。
- **验证真实运行态**：构建成功不代表运行无误，仍需在对应原生架构节点执行冒烟验证，核查动态库与指令集兼容。

### 8.2 多架构镜像上线检查清单

推向混合架构生产集群前可逐项核查以下条目：

1. **基础镜像覆盖**：确认所有 `FROM` 基础镜像均原生提供 `linux/amd64` 与 `linux/arm64` 变体，并锁定确定版本或摘要。
2. **索引结构完整**：通过 `docker buildx imagetools inspect` 核对最终标签为多架构索引，且全部目标平台具备合法 `sha256` 摘要。
3. **仓库与扫描兼容**：确认镜像仓库、同步工具与安全扫描器均可正确解析 OCI Image Index 及可选 provenance 证明。
4. **第三方工具架构映射**：确认下载外部二进制工具（如 `kubectl`、`dumb-init`）的 `RUN` 步骤按 `TARGETARCH` 动态拼接路径，无硬编码 `amd64`。
5. **缓存并行安全**：确认所有含编译产物的 `--mount=type=cache` 均携带 `$TARGETARCH` 隔离标识。
6. **跨节点冒烟验证**：在 `amd64` 与 `arm64` 节点分别通过节点亲和性拉起测试容器，确认探针通过且无 `exec format error`。
