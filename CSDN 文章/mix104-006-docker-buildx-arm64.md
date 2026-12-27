# Docker Buildx 跨平台构建实战：x86 与 ARM64 多架构镜像发布

> 去年公司把一批微服务迁到云上 ARM64 实例降本，测算一年能省三十多万。结果灰度发布第一晚，K8s 集群一片 `CrashLoopBackOff`，日志只冷冰冰地写着：`exec /usr/local/bin/app: exec format error`。
> 原因很简单：开发机和 CI 全是 x86_64，推上去的镜像里只有 `linux/amd64`。有人手动在 Mac M2 上重打并覆盖原标签救火，结果第二天 x86 老节点又全挂了。

这一课交得很值。如今开发机普遍是 Apple Silicon，云端大量混部 Graviton/鲲鹏 ARM 节点，**同一个镜像标签同时兼容 `linux/amd64` 与 `linux/arm64` 已成交付基线**。下面结合十几个微服务的改造实录，讲透 Buildx 的原理、加速和避坑方案。

## 一、跨架构镜像发布的真实故障复盘

很多人误以为容器镜像"一次构建到处运行"，忽略了底层约束：容器共享宿主机内核，运行的是原生 Linux 二进制文件。

x86 编译器产出的指令集丢到 ARM64 处理器上，连第一条指令都解不出来，报 `exec format error` 是必然结果。

那晚值班复盘时我们发现，整个研发体系里其实从来没人真正检查过"推送到仓库的镜像到底包含哪些架构"。开发机在苹果芯片上构建测试全绿，持续集成机器在传统服务器上打包推送全绿，大家各自活在自己的架构舒适区里，直到异构节点第一次真正拉起服务，隐藏了半年多的跨平台断层才瞬间炸开。

这次事故之后，我们把"多架构兼容"定成了基础设施迁移的第一道红线：任何业务容器想要接入新架构节点池，必须先过自动化的双架构构建与清单验收门禁，绝对不允许任何人手工在本地打单架构包往生产标签上覆盖推送。

### 1.1 覆盖同标签引发的双向事故

在引入多架构清单前，团队常维护两套标签，例如 `app:v1.2-amd64` 和 `app:v1.2-arm64`。

一旦发布脚本漏拼后缀，或有人图省事直接把 ARM 包推回 `app:v1.2`，就会瞬间覆盖远端 x86 镜像。更坑的是老节点有本地缓存策略短期看不出异常，半夜自动扩缩容拉新镜像时新 Pod 直接全部起不来。

这种延迟爆雷最折磨运维团队。白天灰度发布一切风平浪静，业务监控曲线平稳如水；结果凌晨三点某次定时任务或者流量波峰触发了自动扩容，新拉起的节点本地没有缓存，直接去远端拉到了被错误覆盖的异构镜像，值班电话瞬间响成一片，排查时还容易被"白天上线明明是好的"这个假象带偏方向。

此外，手工维护带架构后缀的双标签也会让所有下游配置变得极其臃肿。发布系统要记两套版本号，监控报警要按架构拆规则，回滚脚本一不小心就会把其中一个架构漏回滚，造成新老逻辑在同一集群里混跑。

### 1.2 单架构与多架构本质差异

多架构镜像并不是把两个平台的二进制塞进同一层，那样会让镜像体积翻倍。

OCI 规范的优雅解法是 **Manifest Index（清单列表）**：对外只暴露统一标签 `app:v1.2`，背后指向轻量 JSON 索引。节点拉取时携带自身架构信息，精准下载只属于自己的那一份镜像层。

```text
registry.example.com/team/app:v1.2  (OCI Image Index)
  ├── [linux/amd64]    sha256:aa11... -> amd64 layers (x86节点)
  ├── [linux/arm64/v8] sha256:bb22... -> arm64 layers (ARM节点)
  └── [attestation]    sha256:cc33... -> SBOM / 溯源证明
```

这样做既省了拉取流量，也让 Helm Chart 和 K8s 部署清单完全不用写架构分支判断。

你可以把清单列表理解成一个聪明的"总目录"。镜像仓库在对外响应时，会根据客户端请求头里携带的操作系统与硬件架构信息，精准把对应平台的哈希指针递给节点。节点拿到指针后只拉取自己需要的二进制层和基础库，磁盘占用、网络带宽与启动速度和单架构时代一模一样。

更有价值的是，这份索引文件本身只有几千字节，几乎不增加任何存储负担，还能顺带挂载安全扫描清单、构建来源证明和软件物料清单，给后续的供应链安全审计打下非常干净的基础。

## 二、Buildx核心架构与驱动选型对比

旧版 `docker build` 只是单机单架构客户端，而 Buildx 基于 **BuildKit** 引擎，把命令行客户端与干活的 Builder 守护进程彻底解耦。

### 2.1 四种Builder驱动横评

新手最容易撞到的报错是：`Multiple platforms feature is currently not supported for docker driver`。默认 `docker` 驱动不支持直接生成多架构清单，必须选对驱动。

| 驱动模式 | 运行位置 | 多架构 | 远程缓存 | 适用场景 |
| --- | --- | --- | --- | --- |
| `docker` | 宿主机默认引擎 | 不支持 | 仅 inline | 本地单架构调试 |
| `docker-container` | 独立 BuildKit 容器 | 支持 | 完整支持 | 本地与 CI 首选 |
| `kubernetes` | 集群 Pod 组 | 支持 | 完整支持 | 大团队分布式构建 |
| `remote` | 远程 `buildkitd` 实例 | 支持 | 完整支持 | 已有独立编译机 |

直接给结论：日常开发和 CI 默认选 `docker-container`；若公司已有独立 x86 与 ARM 编译机，用多节点挂载或 `remote` 驱动把真实机器挂到同一个 builder 上。

需要特别说明一个版本细节：近期的桌面版容器引擎虽然引入了全新的镜像存储后端，让默认驱动在特定配置下也能打包多架构，但线上自建构建机绝大多数依然停留在稳定旧版存储上。为了保证本地、测试、生产三套环境行为完全一致，避免出现"我电脑上能编、流水线上报错"的扯皮，统一显式创建并切换到容器驱动是最稳妥的工程习惯。

同时，独立容器驱动还有一个额外好处：构建引擎的版本、内存上限、并发数和清理策略都可以独立于宿主机守护进程进行精细管控，升级构建器不会动摇宿主机上正在运行的其他业务容器。

### 2.2 多架构构建到拉取全链路

理清哪一步推 digest、哪一步拼索引，能避开大半发布事故。下面这张图是我们线上标准双架构流水线。

```mermaid
flowchart LR
    A["Push Tag"] --> B["Buildx Builder"]
    B --> C["amd64 原生构建"]
    B --> D["arm64 原生/QEMU构建"]
    C --> E["推送 amd64 digest"]
    D --> F["推送 arm64 digest"]
    E --> G["生成 Manifest List"]
    F --> G
    G --> H["推送统一 Tag"]
    H --> I["x86 节点拉取 amd64 层"]
    H --> J["ARM 节点拉取 arm64 层"]
```

并行构建各自推送无标签的 **digest 镜像**，最后再合并成统一标签，既拉满并发又彻底消灭互相覆盖标签的风险。

很多人初学时会把"双架构构建"误解成必须在一台机器上串行把两个平台全编完，不仅构建时间直接翻倍，而且一旦第二个架构编到一半因为某个依赖源超时失败，第一个架构已经编好的成果也很难优雅复用。

拆成按摘要独立推送加最后一步合并索引后，整个流水线就变成了彻底的幂等操作。就算某个架构因为偶发网络抖动失败，你只需要单独重跑失败的那个子任务，成功后再执行两秒钟的合并指令，就能立刻产出一个完整的双架构发布版本，运维体验提升非常明显。

## 三、QEMU模拟与原生构建节点搭建

在 x86 机器上产 ARM64 镜像有三条路：QEMU 模拟、原生远程节点、语言级交叉编译，速度差距非常悬殊。

### 3.1 启用QEMU与初始化

依赖较轻的纯 Go 静态二进制或 Nginx 静态前端，用 QEMU（`binfmt_misc` 用户态翻译）冷启动最快。

```bash
# 注册 QEMU 多架构模拟器
docker run --privileged --rm tonistiigi/binfmt --install all

# 创建 docker-container 驱动 builder 并设为默认
docker buildx create --name multiarch \
  --driver docker-container --use --bootstrap

# 核对 Platforms 行是否含 linux/amd64 与 linux/arm64
docker buildx inspect --bootstrap
```

提醒一个重启坑：宿主机重启后 `/proc/sys/fs/binfmt_misc` 注册默认会丢失。私有 CI 构建机建议配 systemd 服务，或在脚本开头直接执行一次 `binfmt --install arm64`。

除了重启丢失，模拟环境还经常遇到一个隐蔽问题：老旧版本的模拟器对某些新的系统调用支持不完整，导致在模拟构建阶段偶尔出现莫名其妙的段错误或者多线程死锁，尤其在运行虚拟环境包安装或浏览器内核压缩时特别容易复现。

因此我的原则非常清晰：模拟环境只用来验证纯静态语言、脚本拷贝、轻量工具镜像和前期原型验证；一旦项目进入正式生产交付且包含重度编译步骤，务必尽快切到原生构建节点或交叉编译方案，别把宝贵的研发时间耗在排查模拟器怪问题上。

### 3.2 挂载原生ARM64节点

只要项目涉及 Python C 扩展（如 `numpy`、`cryptography`）、Rust 编译或 `node-gyp`，QEMU 指令翻译开销就会慢到怀疑人生。

我在同一个带 C 扩展的 FastAPI 服务上做了实测，三组数据一目了然：

| 构建策略 | amd64 耗时 | arm64 耗时 | 总发布耗时 | 成本与维护 |
| --- | --- | --- | --- | --- |
| QEMU 纯模拟 | 1m 42s | 16m 28s | 约 18m 10s | 零机器成本，极易超时 |
| 双原生节点 | 1m 42s | 1m 55s | 约 2m 05s | 需 Spot ARM 机，飞快 |
| 交叉编译 | 0m 58s | 1m 05s | 约 1m 10s | 零额外机器，写法略复杂 |

**QEMU 模拟比原生慢 8～10 倍。** 把一台 4 核 8G ARM 云主机通过 SSH 挂进 builder，发布时间直接从 18 分钟砍到 2 分钟。

```bash
# 将原生 ARM64 主机通过 SSH 追加至现有 builder
docker buildx create --name multiarch --append \
  --node arm64-node --platform linux/arm64 \
  ssh://deployer@10.20.30.40

docker buildx inspect --bootstrap
```

配好后无需改构建命令，Buildx 会自动把 amd64 留本地、arm64 派发给远端原生执行，开发侧完全无感。

搭建远程构建节点时，有三件安全与稳定性小事一定要提前做好。第一，给构建专用账户开最小权限，只允许加入容器运行组并使用专属免密密钥登录，绝对不要直接拿最高权限账户写死在流水线里。

第二，提前调大连接保活参数。大项目编译过程可能持续几分钟没有日志输出，容易被内网防火墙或负载均衡器误判为空闲连接强行掐断，导致远程构建任务莫名失败。

第三，建议在构建机所在的私有云区域内就近配置内网镜像仓库端点，让两个节点推拉中间层都走高速内网流量，既省下公网带宽费用，又能把推送耗时压到几秒钟之内。

## 四、多架构Dockerfile编写规范

搭好 Builder 只是半程，如果 `Dockerfile` 里写死了 `x86_64` 下载链接，切 ARM64 照样一路飘红。

### 4.1 必用的四个内置平台参数

BuildKit 会自动注入以下变量（须在 `FROM` 后用 `ARG` 声明才能读取），掌握四个就覆盖九成需求。

| 内置参数 | 含义 | amd64 构建 arm64 时的值 |
| --- | --- | --- |
| `BUILDPLATFORM` | 构建宿主机完整平台 | `linux/amd64` |
| `BUILDARCH` | 构建宿主机架构 | `amd64` |
| `TARGETPLATFORM` | 目标镜像完整平台 | `linux/arm64` |
| `TARGETARCH` | 目标镜像架构 | `arm64` |

### 4.2 交叉编译与缓存挂载实战

拿 Go 服务为例，直接写 `FROM golang:1.22` 会逼着 Buildx 用 QEMU 模拟 Go 编译器。

正确写法是**让编译器固定跑在原生 `--platform=$BUILDPLATFORM` 上**，再通过 `GOOS/GOARCH` 交叉编译，速度甚至比双节点还快。

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} \
    go build -ldflags="-s -w" -o /out/app ./cmd/server

FROM alpine:3.20
RUN addgroup -S app && adduser -S app -G app
USER app
COPY --from=builder /out/app /usr/local/bin/app
ENTRYPOINT ["/usr/local/bin/app"]
```

`CGO_ENABLED=0` 静态链接彻底告别 C 库兼容问题；`--mount=type=cache` 让二次构建复用依赖缓存又不增大镜像体积；第二阶段不指定平台，确保产出纯正目标架构镜像。

如果你的业务离不开动态链接库或者使用的是解释型语言，那交叉编译就没那么直接了，但依然可以套用相同的缓存分层思路。比如在数据科学和后端服务中常见的依赖安装步骤，把依赖声明文件单独放在源码拷贝之前，并挂载包管理器的本地缓存目录，就算改了十次业务代码，也无需反复下载和解包底层二进制轮子。

还有一点经常被忽略：基础镜像本身最好锁定到具体的小版本号甚至摘要值。如果长期使用滚动标签，某天上游悄悄移除了某个旧架构变体或者升级了基础库大版本，你的双架构构建很可能会在毫无代码改动的情况下突然翻车。

### 4.3 第三方二进制与源映射坑点

若镜像需下载外部工具（如 `yq`、`kubectl`），必须替换写死的架构词。

更常见的是**命名不一致**：Docker 的 `TARGETARCH` 为 `amd64`/`arm64`，但不少开源 Release 包用 `x86_64`/`aarch64`。在 `RUN` 里加一段 `case` 映射，是跨平台 Dockerfile 最保命的小习惯。

另外记得确认内部 APT/Alpine 私有源同步了 `arm64` 索引，否则安装系统包时直接 404。

在真实企业内网里，这个问题比想象中还要普遍。很多基础设施团队早年搭建内部软件源镜像站时，为了节省磁盘同步空间，只勾了传统处理器架构目录。结果业务容器在自己本地测试全通，一进内网构建机执行包安装就报找不到文件或者签名校验失败。

所以在开启多架构改造的第一周，最好先列一张清单：核对基础镜像仓库、系统包镜像站、语言私有依赖库以及日志监控探针这四类外部依赖，逐一确认它们是不是都已经完整提供了双架构二进制包。把外围依赖一次摸清，后面推进十几个服务会顺畅得像开了挂一样。

## 五、清单列表Manifest与推送策略

Buildx 初学者最常疑惑：为什么多平台加 `--load` 会报错？提示是 `docker exporter does not currently support exporting manifest lists`。

原因在于默认本地存储不支持多架构索引。记住两条规则：**本地调试只传单平台加 `--load`；完整发布直接加 `--push` 推远端仓库。**

### 5.1 验收远端多架构清单

推送退出码为 0 不代表万事大吉，发版后顺手跑 `imagetools inspect` 确认双架构都在，心里才踏实。

```bash
# 检查远端清单列表
docker buildx imagetools inspect registry.example.com/team/app:v1.2

# 若分别推送了 digest，手动合并成统一标签
docker buildx imagetools create -t registry.example.com/team/app:v1.2 \
  registry.example.com/team/app@sha256:aa11... \
  registry.example.com/team/app@sha256:bb22...
```

### 5.2 发布前自动化核验脚本

CD 流水线光靠肉眼检查迟早漏掉，我把下面这段 Python 门禁挂在滚动升级前：缺少任意架构直接拒发。

```python
import json, subprocess, sys

REQ = {"linux/amd64", "linux/arm64"}

def verify(ref: str) -> None:
    cmd = ["docker", "buildx", "imagetools", "inspect", "--raw", ref]
    doc = json.loads(subprocess.check_output(cmd, text=True))
    found = set()
    for m in doc.get("manifests", []):
        p = m.get("platform", {})
        if p.get("os") and p.get("architecture") not in (None, "unknown"):
            found.add(f"{p['os']}/{p['architecture']}")
    missing = REQ - found
    if missing:
        print(f"REJECT {ref}: missing {sorted(missing)}")
        sys.exit(1)
    print(f"PASS {ref}: {sorted(found)}")

verify(sys.argv[1])
```

注意过滤 `unknown`：新版 Buildx 默认会附加溯源证明记录，其平台字段就是 `unknown/unknown`，不过滤会导致统计异常。

这道门禁脚本虽然只有二十来行，但上线之后实打实拦下过三次事故。有一次是某个新同事复制了老项目的配置文件，忘了在构建参数里加上第二个架构；另一次是某个基础组件仓库网络闪断，合并脚本误用了上一轮的旧清单。多亏流水线在升级前直接红灯阻断，问题全被摁死在了测试环境里。

再往深走一步，除了检查架构条目齐全，还可以在门禁里顺手验证镜像体积是否合理。如果某个架构的镜像体积突然暴增一倍或者缩水成几兆空壳，多半是复制步骤漏掉了编译产物或者误把构建缓存打进了最终镜像里。

## 六、CI流水线自动化与签名校验

GitHub Actions 现已提供原生 ARM64 Runner（`ubuntu-24.04-arm`），矩阵并行 + 按 digest 推送 + 单 Job 合并，是目前最快的标准模板。

### 6.1 CI矩阵并行发布模板

双架构各自在原生机器并行跑完，最后 `merge` 任务只花 3 秒拼出统一标签。

```yaml
name: multiarch-release
on:
  push:
    tags: ["v*"]
jobs:
  build:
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
          push: true
          platforms: ${{ matrix.platform }}
          outputs: type=image,name=ghcr.io/org/app,push-by-digest=true,name-canonical=true
          cache-from: type=gha,scope=${{ matrix.platform }}
          cache-to: type=gha,mode=max,scope=${{ matrix.platform }}
```

务必加上 `scope=${{ matrix.platform }}`：若偷懒共用同一个缓存作用域，两个架构会互相覆写缓存，越优化越慢。

在流水线设计上，还有个容易忽视的细节是版本号和提交标签的同步。并行构建时如果直接拿"最新"这类动态可变标签做合并目标，一旦有两次提交间隔不到一分钟触发了并发构建，后完成的任务可能会覆盖掉新提交的清单，导致线上代码回退。

稳妥的做法是：在合并发布时严格绑定不可变的提交短哈希或语义化发布标签，把动态标签的更新放到所有安全检查、架构校验和集成测试全部通过后的最后一步，并且用并发锁确保同一分支同时只有一个合并任务在更新同一标签。

### 6.2 溯源证明与企业内网兼容

从 Buildx v0.10 起默认生成 Provenance attestation。新仓库（GHCR、Harbor 2.8+）支持良好，但内网老版 Harbor 2.4 可能会报 400 或显示一堆怪标签。

遇到老仓库兼容报错时，构建参数加上 `--provenance=false` 即可立刻恢复干净的双架构索引。若涉及等保合规，还可叠加 Cosign 按 digest 做镜像签名与验签，防止供应链篡改。

值得强调的是，签名动作一定要针对不可变的摘要值或者完整的清单列表执行，而不是仅仅签某个容易被覆盖的可变标签。同时，把验签规则通过准入控制器挂在集群入口，就能确保哪怕有人绕过流水线往仓库里塞了未验证的野镜像，或者偷换了其中一个架构的子镜像，集群调度器也会在拉起之前直接拒绝执行。

安全与多架构其实是一体两面：规范的清单管理越清晰，每一层二进制的来源和校验就越透明，出问题时定位和止损的速度也就越快。

## 七、构建加速与远程缓存治理实战

多架构带来的隐形成本是耗时与缓存存储费，做好缓存分层才能让研发愿意老老实实走流水线。

### 7.1 四种远程缓存后端对比

Buildx 支持把中间层缓存放到外部存储，让无状态 CI Runner 命中率稳在 80%～95%。

| 缓存后端 | 速度 | 成本与清理 | 多架构要点 | 推荐度 |
| --- | --- | --- | --- | --- |
| `inline` | 快 | 零配置 | 仅 `mode=min` | 单阶段简单项目 |
| `registry` | 较快 | 占仓盘，须配 GC | 按架构拆 tag | 内网 Harbor 首选 |
| `gha` | 快 | 免费 10GB 上限 | 必须配 `scope` | GitHub Actions 首选 |
| `s3` | 中等 | 极低，自动过期 | 按架构分 prefix | 超大 AI 镜像 |

踩过的坑：别对所有服务无脑开 `mode=max`。一个 500MB 的 Node 服务每次把全量缓存推回 Harbor，两周就能吃掉 400GB 磁盘，必须给 `cache-*` 标签配 7 天自动清理策略。

做缓存治理还要学会观察命中率。很多团队配完远程缓存就以为万事大吉，其实构建脚本里只要有人不小心把拷贝当前全部源码的语句放到了安装依赖之前，或者往上下文目录里塞了每次构建都变化的临时日志文件，后面所有耗时的缓存层都会瞬间全部失效。

建议把代码仓库的忽略清单配置严格到位，剔除本地测试产物、文档图片、版本控制元数据以及临时调试文件。构建上下文每瘦身一百兆字节，双架构并行构建的打包传输时间就能实实在在缩短好几秒，缓存的复用稳定性也会大幅提升。

### 7.2 并发与镜像加速配置

内网使用 `docker-container` 驱动时，常见困惑是明明配了宿主机 `daemon.json` 加速，拉基础镜像依然龟速。原因在于 **BuildKit 容器不读取宿主机配置**。

必须通过 `--config` 传入独立 `buildkitd.toml`（下面以结构化 JSON 展示关键字段，便于脚本转 TOML 下发）：

```json
{
  "debug": false,
  "worker_oci": {
    "max-parallelism": 4,
    "gc": true,
    "gc-keepstorage": 20480
  },
  "registry_mirrors": {
    "docker.io": ["https://mirror.internal.example.com"],
    "ghcr.io": ["https://ghcr-mirror.internal.example.com"]
  },
  "insecure_registries": ["harbor.internal.local:5000"]
}
```

里面 `gc-keepstorage: 20480`（20GB）能防止自建 CI 盘被构建缓存悄悄塞爆。建议再配合 Prometheus 监控构建耗时与磁盘余量，异常涨价一眼发现。

### 7.3 混合集群灰度验收要点

多架构镜像推上去后，K8s 节点混部还有一道小门槛。可以在灰度 Deployment 中临时利用 `nodeSelector: kubernetes.io/arch=arm64` 单独拉起 1 个副本验证探针与性能，确认无误再放开调度。

对于依赖 SIMD 指令、JNI 动态库或老旧闭源 SDK 的组件，一定要跑真实业务压测，而不要仅凭容器状态变成 `Running` 就宣布迁移完成。我之前就遇到过某个加密库在 ARM64 上能启动，一进高并发签名才触发指令兼容崩溃。

另外别忘了对比两套架构下的资源画像。由于指令集效率和处理器缓存层级设计不同，同样的微服务在异构节点上表现出的内存峰值、垃圾回收频率与请求吞吐可能会有细微差异。灰度期间建议拉齐压测基线，把关键接口的延迟分位、错误率和单核吞吐单独做一张对照面板，确认成本真的降下来且稳定性完全持平，再稳步把老架构流量切过去。

回过头看，这套改造真正带来的收益不只是每年省下的那三十多万云主机账单，更让整个研发团队具备了随时按性价比切换底层算力的主动权。

## 八、六个高频坑与上线前检查清单

### 8.1 跨平台构建六个高频坑速查

下面六个问题在多架构推广期最常撞见，直接按表排查即可。

| 序号 | 高频坑现象 | 根本原因 | 可执行修复动作 |
| --- | --- | --- | --- |
| 1 | 报不支持多平台 docker 驱动 | 仍在用默认 `docker` 驱动 | 新建切换 `docker-container` builder |
| 2 | 多平台与 `--load` 报错 | 默认本地存储不支持索引 | 改用 `--push`；本地仅测单平台 |
| 3 | ARM 构建 20 分钟超时 | QEMU 模拟编译原生依赖 | 接原生 ARM 节点或交叉编译 |
| 4 | 宿主机重启后报格式错 | `binfmt_misc` 重启丢失 | 配 systemd 或 CI 开头重新注册 |
| 5 | 老 Harbor 报 400 或怪标签 | 默认生成 attestation 证明 | 加 `--provenance=false` 并过滤 |
| 6 | 远程缓存越编越慢 | 双架构共用同一缓存键 | 按架构拆 `scope` 或 cache tag |

### 8.2 上线前十项检查清单

切多架构发布与灰度 ARM64 之前，按清单逐项核对打勾。

| 序号 | 检查项 | 验证标准 | 通过 |
| --- | --- | --- | --- |
| 1 | 基础镜像双架构 | 所有 `FROM` 支持 `amd64/arm64` | [ ] |
| 2 | 去除架构硬编码 | 无写死 `x86_64` 下载链接 | [ ] |
| 3 | 缓存挂载到位 | 依赖目录启用 `--mount=type=cache` | [ ] |
| 4 | 驱动配置合规 | CI 用 `docker-container` 或原生 | [ ] |
| 5 | 缓存键隔离 | 双架构独立 `scope` 或 tag | [ ] |
| 6 | 仓库回收策略 | `cache-*` 标签仅留 7 天 | [ ] |
| 7 | 索引门禁检查 | 脚本确认含 `amd64` 与 `arm64` | [ ] |
| 8 | 仓库兼容确认 | 老 Harbor 确认 `--provenance=false` | [ ] |
| 9 | 磁盘自动清理 | 配 `gc=true` 与 `gc-keepstorage` | [ ] |
| 10 | 异构集群压测 | x86 与 ARM 节点各跑通探针压测 | [ ] |

多架构交付最怕留"手工凑合"的缝隙。把原生/交叉构建、缓存隔离与发布前 Manifest 门禁焊死在 CI 里，双架构混部就能真正省钱又省心。
