# Docker Buildx Bake 实战：多服务矩阵构建与缓存复用

> 我们的单体仓库里有 11 个 Go 与 Python 服务，CI 里用 for 循环逐个 docker build，一次全量构建要 28 分钟。
> 更糟的是，改一个公共库，所有服务缓存集体失效，流水线排队到深夜，发布窗口一拖再拖。
> 迁到 Buildx Bake 后，用 HCL 声明矩阵并接上 Registry 缓存，全量构建压到 6 分半。
> 这篇复盘矩阵编排、多阶段 Dockerfile、缓存复用策略和踩过的坑。

## 一、多服务构建失控的真实复盘

项目早期只有 3 个服务，一个 shell 脚本串行构建足够用。后来业务拆到 11 个服务，公共基础镜像也更新频繁，老脚本开始处处冒烟。

最典型的一次事故：周五下午升级 Go 1.22 基础镜像，流水线跑了 28 分钟才失败在第 9 个服务，因为磁盘空间被中间镜像占满。

```text
[build] api-gateway   ... 142s  (cache hit: 12%)
[build] order-svc     ... 168s  (cache hit: 9%)
[build] user-svc      ... 155s  (cache hit: 10%)
[build] worker        ... FAILED: no space left on device
[ci] total elapsed: 27m48s
```

### 1.1 串行脚本的三重隐性成本

那次复盘后我统计了近两周的流水线数据，发现 70% 的时间耗在重复下载依赖和重复编译公共库上，真正变化的是业务代码。

串行构建还有一个隐形问题：每个服务都要单独跑一次 `docker build`，每次都要重新加载 BuildKit 上下文，11 次上下文传输就吃掉两分多钟。

所以我要解决的其实不是“构建命令好不好看”，而是三件事：并行、共享缓存、统一声明。

除了耗时，串行脚本在资源利用上也很浪费。构建单个服务时，其余 CPU 核几乎都在空转，而一旦某个服务卡在拉基础镜像，后面十个服务只能干等，整个流水线没有任何取消或跳过机制。

排查第 9 个服务失败时还发现，老脚本每次都在宿主机默认的 `docker build` 缓存里堆积悬空镜像，几周下来就吃掉了 60 多 GB 磁盘。由于临时执行器没有定期清理，镜像层越积越厚，最终把构建目录和日志分区一起撑爆。

更麻烦的是，各服务的构建参数散落在不同分支的 shell 片段里，有人加了 `--build-arg`，有人改了 `Dockerfile` 路径，排查失败原因要同时翻脚本、流水线配置和分支记录，定位成本极高。

## 二、Bake 声明式模型核心概念

Docker Buildx Bake 是 BuildKit 自带的构建编排工具，核心思想是把“构建哪些镜像、用什么参数、缓存放哪”写进声明式文件，而不是塞进 shell 脚本。

它支持三种文件格式：`docker-bake.hcl`、`docker-bake.json` 和 `docker-compose.yml`。我选 HCL，因为它能定义变量、函数和 `target` 继承。

几个概念必须分清：`target` 对应一个构建目标，`group` 把多个目标分组，`variable` 定义变量，`function` 做简单计算，`rule` 用来定制输出路径。

```mermaid
flowchart LR
    A["docker-bake.hcl 声明文件"] --> B["group: default"]
    B --> C["target: common"]
    C --> D["target: api-gateway"]
    C --> E["target: order-svc"]
    C --> F["target: user-svc"]
    D --> G["BuildKit 并行构建"]
    E --> G
    F --> G
    G --> H["cache-from: registry"]
    G --> I["cache-to: mode=max"]
    H --> J["推送镜像到仓库"]
    I --> J
```

理解这张图的关键是：Bake 本身不构建，它只是把声明翻译成 BuildKit 的请求，真正的并行调度和缓存命中由 BuildKit 完成。

相比 `docker build` 单命令，Bake 的优势在于一次调用就能拉起多个 target，并且共享同一份 BuildKit 守护进程和缓存索引。

| 方式 | 声明位置 | 并行能力 | 缓存复用 | 维护成本 |
| --- | --- | --- | --- | --- |
| for 循环 docker build | Shell 脚本 | 无，串行 | 本地缓存易丢失 | 高，参数散落 |
| docker compose build | compose.yml | 有限并行 | 依赖本地层缓存 | 中，偏开发环境 |
| buildx bake | docker-bake.hcl | 原生并行 | 支持远程 Registry 缓存 | 低，声明集中 |
| Makefile + buildx | Makefile | 需手工控制 | 需手工传参 | 中，逻辑与构建混杂 |
| 自研 Python 脚本 | 脚本代码 | 可并行 | 需自己实现 | 高，重复造轮子 |

我的判断标准很简单：服务超过 5 个、需要跨 CI 复用缓存、或者基础镜像经常升级，就应该上 Bake。

### 2.1 求值顺序与覆盖优先级

Bake 求值时遵循固定顺序：先加载 HCL 文件里的 `variable` 默认值，再叠加环境变量与命令行 `--set` 覆盖，最后解析 `inherits` 并生成每个 target 的最终配置。理解这个顺序很重要，很多“改了文件却不生效”的问题，其实是被 CI 里更高优先级的 `--set` 覆盖掉了。

日常调试我最常用的是 `docker buildx bake --print`。它不会真正触发构建，而是把变量合并、继承展开后的最终配置打印成 JSON，任何字段拼错、缓存路径写歪或者 `tags` 少了一层前缀，一眼就能看出来。

## 三、Bake 文件矩阵编排实战

我的 `docker-bake.hcl` 分成三层：公共变量、基础 target、业务 target。业务 target 通过 `inherits` 继承基础配置，避免每个服务重复写一遍参数。

```hcl
variable "REGISTRY" { default = "harbor.example.com/app" }
variable "TAG" { default = "latest" }
variable "CACHE_REF" { default = "harbor.example.com/app/cache" }

group "default" {
  targets = ["api-gateway", "order-svc", "user-svc", "worker"]
}

target "common" {
  context = "."
  dockerfile = "services/${target.name}/Dockerfile"
  platforms = ["linux/amd64", "linux/arm64"]
  cache-from = ["type=registry,ref=${CACHE_REF}:${target.name}"]
  cache-to = ["type=registry,ref=${CACHE_REF}:${target.name},mode=max"]
}

target "api-gateway" {
  inherits = ["common"]
  tags = ["${REGISTRY}/api-gateway:${TAG}"]
}
```

这里有两个细节。第一，`${target.name}` 在 `common` 里是占位符，实际求值时会被替换成子 target 的名字，这样 11 个服务可以共用一套缓存路径规则。

第二，`mode=max` 会把中间阶段的所有层都写入缓存，比默认的 `mode=min` 多传一些数据，但能显著提高多阶段构建的命中率。

如果服务数量很多，可以再抽一层 `function` 生成 target，但我不建议过度抽象，HCL 调试报错信息不算友好，写得越绕越难排查。

### 3.1 公共基座与继承边界

拆继承关系时，我建议把“所有服务都相同”的字段放进公共 target，把“只有部分服务需要”的字段放进中间层，而不要把某个服务的特例硬塞进 base，否则后续别的服务会被迫继承不需要的配置。比如我们的 Python 服务需要额外的 `pip` 代理参数，我就单独建了 `python-common` 继承 `common`，再让 `order-svc` 与 `worker` 继承它。

继承层级最好控制在三层以内。层级一多，某个字段到底来自哪一层就很难追踪，尤其在排查缓存引用冲突时，需要把多层配置在脑子里叠一遍，非常容易看漏。

### 3.2 差异参数与矩阵扩展

11 个服务里有 4 个需要传编译期版本号，有 2 个需要在构建时注入前端静态资源哈希。这些差异统一通过 `args` 声明，并在 CI 里用 `--set "api-gateway.args.GIT_SHA=${GIT_SHA}"` 注入，避免为每个服务复制一段几乎一样的 target。

当服务数量继续增长到二三十个时，可以把重复的声明抽成一个 HCL `function`，例如根据服务名自动拼接缓存引用与仓库标签。但我给自己的底线是函数只做字符串拼接，不写复杂分支，否则报错栈会非常难读，新手改起来更容易出错。

## 四、多阶段镜像与缓存设计

Bake 只负责调度，缓存能不能命中，八成取决于 Dockerfile 写得对不对。我的原则是：依赖安装层和源码复制层严格分离，并且固定顺序。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -trimpath -o /out/app ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

这段 Dockerfile 有三个缓存友好点：先复制 `go.mod` 再下载依赖，源码变动不会击穿依赖层；使用 `--mount=type=cache` 共享编译缓存；最终镜像只带二进制，体积从 78MB 降到 9MB。

还有一个常被忽略的 `.dockerignore`。如果构建上下文里混进了 `node_modules`、`.git` 和测试数据，每次上下文传输都可能多出几百 MB。

```text
.git
node_modules
**/__pycache__
**/*.test
dist
tmp
*.log
```

我的仓库里曾因为漏写 `.dockerignore`，构建上下文高达 1.4GB，每次传输就耗掉 40 秒，补上之后直接降到 6MB。

### 4.1 缓存友好的分层顺序

判断 Dockerfile 是否“缓存友好”，我的土办法是看修改一行业务代码后重新构建会重跑多少层。理想情况下，依赖下载层全部命中 `CACHED`，只重新执行编译和打包层；如果连 `go mod download` 或 `pip install` 都被触发，说明依赖清单和源码复制的顺序没有拆开。

Python 服务同样遵守这个原则：先复制 `pyproject.toml` 与锁文件安装依赖，再复制 `app/` 目录。注意不要把虚拟环境目录也 COPY 进去，构建期安装到独立路径，运行阶段只从 builder 复制依赖与代码，既减少体积又避免本机缓存污染镜像。

### 4.2 上下文瘦身与安全边界

清理 `.dockerignore` 时不要只盯着 `node_modules` 和 `.git`，本地生成的大型测试夹具、覆盖率报告、压缩包和 IDE 配置同样应该排除。还有一个容易忽略的点是 `.env` 与私钥文件，它们一旦进入构建上下文，就有被误 COPY 进镜像层的风险。

涉及私有依赖仓库时，我推荐使用 BuildKit 的 `--mount=type=secret` 临时挂载凭证，而不是把 token 写进 `ARG` 或 `ENV`。前者只在单条 `RUN` 阶段可见，不会残留在镜像历史里；后者即使在最终镜像里删除，也可能被 `docker history` 翻出来。

## 五、Registry 缓存与复用策略

本地缓存适合开发机，CI 场景必须用远程缓存。BuildKit 支持 `registry`、`local`、`inline`、`gha` 和 `s3` 几种后端，我最终选了 Registry。

原因是我们的 CI Runner 是临时容器，每次构建结束就被销毁，本地目录缓存根本留不下；而 Harbor 已经在用，不用额外引入新组件。

| 缓存后端 | 适用场景 | 优点 | 缺点 | 我的结论 |
| --- | --- | --- | --- | --- |
| local | 单机开发 | 命中快、零依赖 | 无法跨节点共享 | 仅本地调试 |
| registry | 自建 Harbor | 跨节点共享、稳定 | 需要管理缓存仓库 | 生产首选 |
| gha | GitHub Actions | 配置简单 | 有配额与并发限制 | 小团队可用 |
| inline | 镜像内嵌 | 无需额外仓库 | 只能缓存部分层 | 兜底方案 |
| s3 | 云上对象存储 | 容量大、便宜 | 引入对象存储依赖 | 大规模备选 |

用 Registry 缓存时，每个服务独立一个缓存引用，避免不同服务互相覆盖。我还给缓存加了清理策略：Harbor 保留最近 14 天，超过自动清理。

参数上，`mode=max` 和 `mode=min` 的取舍我也踩过坑：`mode=max` 缓存体积大约是镜像的 3 倍，我们 11 个服务的缓存总量到 46GB，但命中率从 58% 提到 89%。

如果磁盘或带宽紧张，可以只给核心服务开 `mode=max`，边缘服务用 `mode=min`，我实测这样能把缓存总量压到 22GB，命中率仍有 82%。

### 5.1 缓存后端与权限隔离

Registry 缓存本质上是把构建层元数据与产物以 OCI 镜像形式推到仓库里，所以它同样受仓库权限、配额和网络带宽约束。我们的做法是单独建一个 `app/cache` 项目，只给 CI 机器人读写权限，业务研发只保留只读，避免有人误删缓存后导致全量重编。

在多平台构建场景下，我会在缓存参数里补上 `image-manifest=true` 和必要的元数据选项，让不同架构的层按平台分别索引，而不会相互覆盖。如果临时遇到缓存仓库抖动，也可以加上 `ignore-error=true`，让缓存拉取失败降级为普通构建，而不是直接把整条发布流水线卡死。

### 5.2 缓存维护与容量控制

缓存仓库同样需要定期治理。除了 Harbor 的保留策略，我还会每月跑一次 `docker buildx du` 查看本地残留的构建记录，并核对远程缓存仓库的体积增速，防止某个高频服务把几十 GB 的临时工具链层一直留在仓库里。

基础镜像升级后，旧版本的缓存引用要及时清理或等待过期策略回收，否则旧层会长期挂在仓库里拖慢 GC 和列表查询。清理前先在预发环境确认新缓存能正常命中，再执行回收更稳妥。

## 六、CI 流水线并行构建实践

在 CI 里调用 Bake 很简单，关键是要显式指定 `--set` 参数和缓存，并开启 BuildKit 的并发限制，防止 Runner 内存被打爆。

```bash
export TAG="${GITHUB_SHA::7}"
docker buildx create --name ci-builder --driver docker-container --use
docker buildx bake \
  --file docker-bake.hcl \
  --set "*.platform=linux/amd64,linux/arm64" \
  --set "*.cache-from=type=registry,ref=${CACHE_REF}:${CI_TARGET}" \
  --push
```

CI 编排方面，我把 Bake 放进 GitHub Actions，用 `matrix` 只拆分部署阶段，构建阶段统一走一个 job，避免多个 job 重复拉缓存。

```yaml
name: build-and-push
on:
  push:
    branches: [main]
jobs:
  bake:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: harbor.example.com
          username: ${{ secrets.REG_USER }}
          password: ${{ secrets.REG_PASS }}
      - run: |
          docker buildx bake --push \
            --set "*.tags=${REGISTRY}/{target}:${GITHUB_SHA::7}"
```

这里有个小技巧：`--set "*.tags=...{target}..."` 里的 `{target}` 会在求值时替换为 target 名，省去在每个 target 里重复写 tags。

如果 Runner 规格较小，可以在 `docker buildx create` 时加 `--driver-opt network=host` 或限制并发数，避免 11 个构建同时拉依赖把网络打满。

### 6.1 构建器实例与资源限额

临时 Runner 上最常见的坑是 BuildKit 默认并发太高，11 个服务同时开始拉依赖和解压层，内存瞬间打满触发 OOM。我会在构建器配置里显式限制 `max-parallelism`，一般按 Runner 的 CPU 核数一半来设，比如 8 核机器限制为 4，宁可多跑一轮也不要让进程被内核杀掉。

另外，`docker-container` 驱动的构建器需要先 `--bootstrap` 才能稳定接收请求，否则第一次构建会多等几秒甚至因为容器启动慢而超时。CI 里可以在登录仓库后立即创建并引导构建器，再开始拉取缓存，避免权限尚未就绪导致缓存读取失败。

### 6.2 编排策略与失败排查

并行构建不等于所有阶段都塞进同一个任务。我们的流水线把“单元测试与镜像构建”放在同一个 Bake job 里共享缓存，把“部署到预发”和“部署到生产”拆成后续独立 job，通过制品版本号串联，这样排查失败时可以清楚看到究竟是编译挂了、推送挂了还是部署挂了。

当构建失败时，默认的折叠日志很难定位具体是哪一个 target 出错。我的习惯是本地复现时加 `--progress=plain` 并把输出重定向到文件，再按 target 名称过滤；如果是 CI 偶发超时，则先看队列等待时间和网络拉取耗时，而不是盲目重跑，否则可能连续几次都在同一层卡住。

## 七、构建耗时与缓存命中观测

迁移完成后不能只看“感觉变快了”，我写了脚本解析 `docker buildx bake` 的输出和 `buildx du` 的缓存统计，把数据落到看板。

```json
{
  "target": "order-svc",
  "duration_sec": 41,
  "cache_hit_ratio": 0.89,
  "image_size_mb": 11.2,
  "cache_size_mb": 186,
  "platforms": ["linux/amd64", "linux/arm64"]
}
```

解析脚本不复杂，核心是匹配 Bake 输出的 `=> CACHED` 行和耗时字段，再计算命中率。命中率低于 70% 就自动发告警到群里。

```python
import re

CACHED = re.compile(r"=> CACHED")
STEP = re.compile(r"=> .*?(\d+\.\d+)s")

def parse_build_log(log: str):
    lines = [l for l in log.splitlines() if "=>" in l]
    total = len(lines)
    hit = sum(1 for l in lines if CACHED.search(l))
    durations = []
    for l in lines:
        m = STEP.search(l)
        if m:
            durations.append(float(m.group(1)))
    return {
        "steps": total,
        "cache_hits": hit,
        "hit_ratio": round(hit / total, 3) if total else 0.0,
        "step_seconds": round(sum(durations), 2),
    }
```

迁移前后数据对比很直观：全量构建从 27 分 48 秒降到 6 分 32 秒，单服务平均耗时从 150 秒降到 38 秒，缓存命中率稳定在 85% 以上。

有一次命中率突然掉到 31%，排查发现是基础镜像 tag 从 `1.22-alpine` 改成了 `1.22.3-alpine`，所有层重新拉取。后来我固定了具体小版本并在升级时走单独流水线。

### 7.1 指标采集与基线看板

解析终端日志虽然上手快，但 BuildKit 的输出格式一旦升级，正则很容易错配。更稳妥的补充手段是给 `docker buildx bake` 加上 `--metadata-file`，把每个目标的产物元数据落成结构化文件，再结合构建总耗时、镜像大小和缓存仓库增长量一起入库，避免只看单一命中率造成误判。

我还会给核心服务单独画一张趋势图：横轴是最近 20 次提交，纵轴分别是总耗时、缓存命中率和镜像体积。正常发版时三条线应当保持平稳，一旦某个提交后耗时台阶式抬升，基本就能把问题锁定在对应的 Dockerfile 或 Bake 变更上。

### 7.2 缓存击穿排障实录

那次命中率掉到 31% 之后，我总结了一份缓存击穿速查表。第一类原因是基础镜像标签变化，比如把 `alpine` 小版本写死之后没有人同步升级；第二类原因是构建上下文里混入了动态生成的文件，导致每次 COPY 摘要都不同；第三类原因是把带时间戳或提交号的 `ARG` 放在了依赖安装层之前，每次提交都强制击穿缓存。

排查时我会先跑一次 `docker buildx bake --print`，核对所有 target 最终的 `cache-from` 与 `args`，再看构建日志里第一处 `CACHED` 消失的层。找到首个未命中层后往前对比指令，通常十分钟内就能定位到是哪一行 COPY 或 ARG 破坏了缓存连续性。

## 八、六个高频坑与上线检查

### 8.1 六个高频踩坑清单

| 序号 | 常见坑 | 现象 | 根因 | 正确做法 |
| --- | --- | --- | --- | --- |
| 1 | 忘记开启 BuildKit | bake 命令直接报错 | 环境变量未设置 | 设 DOCKER_BUILDKIT=1 |
| 2 | 缓存引用互相覆盖 | 命中率忽高忽低 | 多服务共用同一 ref | 按 target 拆缓存路径 |
| 3 | COPY 全部源码放太早 | 改一行代码全量重编 | 依赖层被源码层击穿 | 先复制依赖清单 |
| 4 | 未写 .dockerignore | 上下文传输极慢 | 把 .git 等打进上下文 | 精简忽略规则 |
| 5 | 多平台构建超时 | arm64 阶段失败 | QEMU 模拟太慢 | 使用原生 arm 节点 |
| 6 | 缓存仓库无限膨胀 | 磁盘被缓存打满 | 未配置保留策略 | Harbor 设 14 天清理 |

### 8.2 上线前检查清单

| 检查项 | 期望值 | 验证方式 |
| --- | --- | --- |
| BuildKit 与 buildx 版本 | buildx ≥ 0.12 | `docker buildx version` |
| Bake 文件语法 | 解析无报错 | `docker buildx bake --print` |
| 缓存命中率 | 核心服务 ≥ 80% | 解析构建日志 |
| 多平台产物 | amd64 与 arm64 均推送 | `docker buildx imagetools inspect` |
| 上下文大小 | 单服务 ≤ 20MB | 构建日志 Context 行 |
| 缓存清理策略 | 自动保留 14 天 | 检查 Harbor 策略配置 |
| 回滚开关 | 可切回单服务构建 | 流水线参数验证 |

上线初期也不建议一步到位把所有边缘服务都迁进 Bake。可以先挑 3 个构建最频繁的服务试点，把旧脚本与 Bake 并行跑一周，对比耗时、缓存命中率和失败率都稳定后，再批量迁移其余服务。

最后给一条可执行结论：用 `docker-bake.hcl` 统一声明 target 与 group，按服务拆分 Registry 缓存并开 `mode=max`，Dockerfile 严格分离依赖层与源码层，再用命中率告警守住缓存健康度。
