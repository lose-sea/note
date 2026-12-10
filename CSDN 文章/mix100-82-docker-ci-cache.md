# Docker 镜像构建加速实战：BuildKit 远程缓存与 CI 流水线

> 同一份提交，开发机增量构建 38 秒，CI 上从头跑 10 分钟。代码一行没改，慢的不是编译，而是缓存压根没跟到 runner 上。这篇文章只解决一件事：让层缓存跨机器、跨流水线、跨架构活下来。

## 一、CI 构建为什么越跑越慢

本地构建快，是因为 `buildkitd` 的本地缓存一直在。CI 是另一套物理环境。

每次 job 起一台干净的 runner，`/var/lib/buildkit` 是空的，上一步装好的依赖、编好的中间产物，随机器销毁一起蒸发。

第二次流水线跑，还是从零开始。项目越大浪费越狠：一次冷构建重装 1.4GB 依赖、重编 600 个包，全在 runner 上白干一遍。

更麻烦的是并发。矩阵构建把六个服务分到六台 runner，六份一模一样的 base 层各拉一次、各装一次。

还有个隐蔽点：`actions/checkout` 检出的文件 mtime 全是当前时间。任何依赖时间戳判断的构建工具，都会认为"全部变了"。

先看清 runner 的形态。GitHub 托管的 runner 是一次性虚拟机，默认 2 核 7GB，磁盘 IO 还是共享的，job 一结束机器就销毁。

自托管 runner 复用同一台机器时，`buildkitd` 的本地缓存反而能留下来，但缓存污染的风险也跟着来了。

两种形态的优化重点完全不同。一次性 runner 必须靠远端导出器把缓存搬走；自托管则要管住污染，同一个 tag 反复构建时，旧缓存可能把过期依赖带进新镜像。

还有一种配置更常见：机器复用，builder 每次重建。`docker buildx create` 写在每个 job 里，缓存目录随容器清空，等于白留了机器。

所以 CI 慢的根因就三条：

- **作用域错位**：缓存留在上一台机器上，下一台看不见；
- **缓存键不稳**：`COPY . .` 把无关文件的变动写进了键里；
- **后端缺位**：没配任何 exporter，缓存从没离开过 runner。

先量化再优化。在 CI 里跑一次 `--progress=plain`，把每步耗时抄下来，你会发现时间高度集中在两三步，其余都是陪跑。

顺带一提，构建慢不等于一切都能靠缓存解决。国内网络下拉一个 `python:3.12-slim` 本身就要一两分钟，这类开销只能靠镜像加速器或内网 registry 消化。

## 二、层缓存的失效判定规则

很多人以为"改了一个文件只重跑一层"，实际是"改了一个文件重跑后面全部"。因为缓存是链式的。

一条指令命中缓存的前提，是它的父层也命中。父层断了，子层键再一样也没用。

BuildKit 为每条指令算一个指纹：指令原文、父层 digest、以及输入文件的内容摘要。命令多一个空格都算不同指令。

对 `RUN` 而言，命中条件还多了两条：挂载源（`COPY`/`ADD` 来的文件）的内容摘要，以及参与插值的构建参数值。

| 指令 | 指纹由什么构成 | 最常见的失效原因 | 稳定写法 |
| :--- | :--- | :--- | :--- |
| `FROM` | 镜像 digest + 平台 | 用了 `latest` 这类浮动 tag | 固定 digest 或语义版本 |
| `RUN` | 父层 + 命令字符串 + `ARG` 值 | 命令里嵌入了时间戳、随机数 | 命令纯静态，变量走 `ARG` |
| `COPY`/`ADD` | 父层 + 源文件内容摘要 + 目标路径 | 源路径覆盖了 `.git`、`docs` | 只拷 `requirements.txt`、`app/` |
| `ARG` | 参与插值才进指纹 | `ARG` 值带 `$(date)` | 只放版本号、镜像地址 |
| 缓存挂载 | **不进指纹、不进镜像** | 基本不会失效 | 依赖安装首选方案 |

关键结论：想让某一步稳定命中，就要让它的输入尽量小、尽量静态。依赖清单天然稳定，业务代码天然易变，两者必须分层。

有几个失效场景特别反直觉，踩过一次才记得住：

- **`ADD https://...` 拉远端文件**：指令字符串没变，远端内容早已变了，多数情况直接命中旧层，装进去的是三个月前的包；
- **`RUN apt-get update` 单独一层**：索引更新被缓存，后面的 `install` 拿着过期索引去装已下架的版本，报 404；
- **`COPY` 会保留源文件 mtime**：靠时间戳判断的 `make` 认为无需重编，产物其实是旧的；
- **改 `.dockerignore` 也算输入变化**：context digest 变了，第一条 `COPY` 立刻失效；
- **`ARG` 默认值改动**：只要该参数参与了插值，所有引用它的层一起失效。

这些坑的共同点是“指纹没变，语义变了”。缓存只认内容摘要，不认你的意图。

需要主动击穿缓存时，用 `ARG CACHEBUST=1` 插在目标步骤之前，构建时传一个新值即可，比 `--no-cache` 精细得多。

## 三、COPY 顺序踩坑与重构

这是最高频的错误，几乎每个新项目都写过。

```dockerfile
# 反例：任何文件变动都会击穿依赖层
FROM python:3.12-slim
WORKDIR /app
COPY . .                      # 含 .git / tests / docs，指纹极不稳定
RUN pip install --no-cache-dir -r requirements.txt
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]
```

### 反例长什么样

改一行 README，`COPY . .` 的指纹就变了，后面的 `pip install` 连带全部重跑。

改一个测试文件、调一下 CI 配置、甚至编辑器生成一个临时文件，效果完全一样。

缺 `.dockerignore` 时更糟：`.git`、`node_modules`、`.venv` 被打进 context，上传阶段就能吃掉两分钟。

### 分层重排之后

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .          # 只有依赖清单进指纹
RUN --mount=type=cache,target=/root/.cache/pip,sharing=locked \
    pip install -r requirements.txt
COPY app/ ./app/                 # 业务代码单独一层
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]
```

重排后，改业务代码只重跑最后两层，通常三秒内结束。改依赖才触发安装。

注意 `COPY app/ ./app/` 而不是 `COPY . .`，是为了把前端产物、测试、文档彻底排除在指纹之外。

`.dockerignore` 必须显式写上 `.git`、`**/__pycache__`、`.venv`、`node_modules`、`*.log`、`dist`。它的作用是缩减 context，不是缩减镜像。

前端仓库同理，只是要连锁文件一起拷。只拷 `package.json`，锁文件一变 `npm ci` 就报依赖不一致；两个一起拷，指纹才算完整。

顺序也讲究：先 `COPY package*.json`，再 `RUN npm ci`，最后 `COPY . .`。这三步把装依赖与拷代码彻底隔开，`node_modules` 层的复用率能稳定在九成以上。

## 四、BuildKit 缓存机制解析

### 为什么必须显式开启

Docker 23.0 之后 BuildKit 已是默认构建器，但 `buildx` 的默认 builder 用的是 `docker` driver。

这个 driver 不支持导出缓存，`--cache-to type=registry` 会直接报错或静默失效。这是"配了缓存却不生效"的头号原因。

必须显式建一个 `docker-container` driver 的 builder：

```bash
docker buildx create --name ci-builder --driver docker-container --use
docker buildx inspect ci-builder --bootstrap
```

`--bootstrap` 会提前把构建器容器拉起来，避免第一次构建多等三十秒。

### LLB 与内容寻址

BuildKit 先把 Dockerfile 编译成 LLB 有向无环图，每个节点是不可变的操作，输出按内容寻址（digest）命名。

缓存命中就是"这个 digest 的产物已经存在"。所以缓存天然可迁移：只要 digest 一样，谁算的都算数。

缓存有两个位置：本地 `buildkitd` 的存储，以及远端 exporter 导出的包。跨机器的关键就是后者。

顺便说清那行 `# syntax=docker/dockerfile:1`。它的作用是让构建去拉取最新的 1.x 语法前端镜像。

不写这行，老版本 Docker 会退回内置解析器，`--mount=type=cache` 直接报语法错误，或者更糟：静默忽略。

生产建议锁到具体小版本，比如 `docker/dockerfile:1.7`。`1` 是浮动 tag，前端一升级，解析行为与缓存键都可能变。

```mermaid
flowchart LR
    A["Dockerfile<br/>语法前端"] --> B["编译成 LLB<br/>有向无环图"]
    B --> C{"该 digest<br/>已存在?"}
    C -- 命中 --> D["直接复用层<br/>耗时接近 0"]
    C -- 未命中 --> E["执行指令<br/>产出新层"]
    E --> F["本地 buildkitd<br/>缓存存储"]
    E --> G["导出器<br/>registry / gha"]
    G --> H["下次构建<br/>cache-from 导入"]
    H --> C
    D --> I["镜像清单<br/>push 到仓库"]
    F --> C
```

图中最关键的那条回头边，就是流水线提速的全部秘密：缓存必须能被下一次构建**拉回来**。

## 五、缓存挂载的类型与语义

`RUN --mount` 是 BuildKit 给出的第二件武器，解决的是"下载的东西不该进镜像"。

支持的挂载类型有 `bind`、`cache`、`tmpfs`、`secret`、`ssh`。依赖安装只关心 `cache`。

### 挂载的四个参数

- `target`：容器内路径，比如 `/root/.cache/pip`、`/root/.cache/uv`；
- `id`：缓存标识，同一 id 在多阶段、多服务间共享，默认等于 target；
- `sharing`：`shared` 允许并发读写，`private` 每构建独立副本，`locked` 串行化写；
- `mode`/`uid`/`gid`：挂载目录的权限，非 root 用户构建时必须给。

`sharing=locked` 是并行构建的正确选择。两个构建同时往同一个 pip 缓存写，会出现随机出现的 wheel 损坏报错。

非 root 构建是最容易漏的一条。用 `USER app` 切了用户却没给 `uid=1000`，挂载目录属主还是 root，pip 写不进去，构建直接失败，报错只说权限不足。

给 `id` 显式命名还有额外收益：多阶段构建里 builder 阶段和测试阶段共用一个 `id`，一份 wheel 缓存两边都能用，测试镜像不必再下一遍依赖。

缓存挂载的内容**不进镜像层**，所以它既不影响镜像体积，也不进指纹——这正是它比"把缓存留在层里"更优的原因。

本地验证一遍，看 `CACHED` 出现的位置：

```bash
# 第一次：全量执行
docker buildx build --progress=plain --load -t app:local .

# 第二次：应看到依赖层显示 CACHED
docker buildx build --progress=plain --load -t app:local . 2>&1 \
  | grep -E "CACHED|DONE|pip install"

# 改一行业务代码，验证只有末尾层重跑
printf '\n# touch\n' >> app/main.py
docker buildx build --progress=plain --load -t app:local . 2>&1 | grep CACHED
```

如果第二次构建里 `pip install` 那行不是 `CACHED`，先查这两点：命令字符串是否被 `ARG` 污染，以及父层是不是刚被 `COPY . .` 打断。

还有一个容易被忽略的限制：缓存挂载的内容不会被 registry 或 gha 导出器带走。跨 runner 时它依然是冷的，只能靠“层缓存”或自行预热。

需要预热时，可以先用一次 `--cache-to type=local` 的构建把缓存目录落在持久卷上，后续构建再挂回来。

这招在自托管 runner 上很实用，代价是必须保证卷路径与 builder 的 `--root` 一致，否则挂上去的是个空目录。

## 六、Registry 远程缓存实战

把缓存写进镜像仓库，是最通用的跨机器方案。任何能 `push` 的地方都能当缓存后端。

```bash
docker buildx build \
  --builder ci-builder \
  --file Dockerfile \
  --tag registry.example.com/app/api:${GIT_SHA} \
  --cache-from type=registry,ref=registry.example.com/app/api:buildcache \
  --cache-to   type=registry,ref=registry.example.com/app/api:buildcache,mode=max \
  --push .
```

两个参数成对出现：`--cache-to` 负责写回，`--cache-from` 负责拉取。少写一个，缓存就只单向流动。

缓存镜像建议单独用一个 tag（`:buildcache`），不要和发布 tag 混在一起，方便单独清理、单独设保留策略。

它也要有保留策略。这个 tag 每天被覆盖几十次，旧 layer 会以悬空镜像的形式占着仓库空间。定期跑一次仓库 GC，或者设一条七天过期规则，能省掉不少存储账单。

如果 registry 开了 tag 不可变策略，记得给 `:buildcache` 留个例外，否则第二次 `push` 就会被直接拒掉。

`mode=max` 必须显式指定。默认的 `mode=min` 只导出最终阶段的层。

### min 与 max 的差别

多阶段构建里，`min` 会让 builder 阶段的所有层留在 runner 上。下次构建时 builder 阶段冷启，依赖重装一遍，前面省下的时间又还回去了。

`max` 导出所有阶段的中间层，代价是缓存镜像更大、push 更慢。对内网 registry 来说这点带宽几乎可以忽略。

`image-manifest=true` 可以让缓存以 OCI image manifest 形式存储，配合 `oci-mediatypes=true` 能提升部分 registry 的兼容性。

## 七、GH Actions 缓存后端

GitHub Actions 有自己的缓存服务，比自建 registry 省事，代价是有配额。

```yaml
- uses: docker/setup-buildx-action@v3
  with:
    driver: docker-container
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
- uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    tags: ghcr.io/acme/api:${{ github.sha }}
    cache-from: type=gha,scope=api
    cache-to: type=gha,mode=max,scope=api
```

`setup-buildx-action` 必须显式写 `driver: docker-container`，否则后面两条缓存参数无效。

`scope` 用来隔离不同服务的缓存。六个服务共用一个 scope，会互相挤掉对方的条目。

### 配额与淘汰规则

仓库级缓存上限约 10GB，超出后按最近最少使用淘汰。大项目很容易把别人的缓存挤没。

缓存写入失败不该让构建失败。给 `cache-to` 加 `ignore-error=true`，配额打满时降级为冷构建而不是红叉。

首次运行往往比不用缓存还慢，因为要额外导出。判断收益要看第二次及之后的稳定值。

也别只盯 job 总时长。导出器本身要额外读写几十秒，净收益要到第二次运行才显现，前两次的对比几乎没有意义。

矩阵构建时，每个分片写同一个 scope 会相互覆盖。按 `scope=api-${{ matrix.arch }}` 分开，命中率立刻回升。

还有一个绕不开的现实：分支构建很难命中主干的缓存。功能分支上的 scope 往往是空的，第一次构建必然冷启。

常见做法是双源回退：先读本分支 scope，读不到再读主干 scope。代价是首次构建多拉一份索引，收益是分支构建也能省两三分钟。

## 八、多架构构建与证明清单

多架构是缓存最容易失效的场景，因为每个平台是独立的一套层。

```bash
docker buildx build --builder ci-builder \
  --platform linux/amd64,linux/arm64 \
  --provenance=mode=max \
  --sbom=generator=docker/buildkit-syft-scanner \
  --cache-from type=registry,ref=registry.example.com/app/api:buildcache \
  --cache-to   type=registry,ref=registry.example.com/app/api:buildcache,mode=max \
  --tag registry.example.com/app/api:1.8.0 --push .
```

| 参数 | 作用 | 代价与注意 |
| :--- | :--- | :--- |
| `--platform` | 指定目标平台列表 | 平台越多构建越久，缓存也按平台分片 |
| `--provenance=mode=max` | 生成完整来源证明 | manifest list 多一条 attestation |
| `--sbom` | 生成软件物料清单 | 需要扫描器镜像，首次拉取较慢 |
| `--attest` | 自定义证明类型 | 老 registry 可能不认 |
| `--output type=image,push=true` | 显式指定输出 | 与 `--push` 等价，便于脚本化 |

### 跨架构的执行陷阱

在 amd64 机器上构建 arm64，靠的是 QEMU 模拟。`pip install` 会慢五到十倍，编译型依赖更夸张。

正确做法是让依赖安装在原生架构跑：用 `--platform=$BUILDPLATFORM` 声明 builder 阶段，产物再 `COPY --from=builder` 到 `$TARGETPLATFORM` 阶段。

这两个变量在 Dockerfile 里要先用 `ARG` 接住，否则不生效。这是多架构构建最常见的静默失败。

另外，QEMU 模拟下的 `apt-get install` 也经常超时。加 `--network=host` 并不能解决，正确做法是把系统依赖也放到 `$BUILDPLATFORM` 阶段装好，再 `COPY --from` 过去。

另外，加了 attestation 后 manifest list 会多出条目。某些老版本镜像扫描器只认第一个 entry，会误报"镜像为空"。排查不动时先加 `--provenance=false` 对照一次。

多架构还有个操作上的限制：`--load` 只能加载单个平台的结果。想在本地验证 arm64，要么 `--platform linux/arm64 --load` 单独构一次，要么推到仓库再 `docker pull --platform`。

CI 里通常不需要 `--load`，直接 `--push` 让 registry 承担分发。少一次本地导入导出的磁盘往返，构建能再快十几秒。

## 九、并行构建与跨服务去重

微服务仓库里，六个 Dockerfile 往往共享同一个 base 和同一套依赖。逐个 `docker build` 等于把这份 work 重复六次。

`buildx bake` 把多个 target 声明成一张图，由 BuildKit 统一调度，共享的层只算一次。

```json
{
  "group": { "default": ["api", "worker"] },
  "target": {
    "base": {
      "dockerfile": "docker/base.Dockerfile",
      "tags": ["acme/base:1.8"]
    },
    "api": {
      "context": ".",
      "dockerfile": "docker/api.Dockerfile",
      "args": { "BASE_IMAGE": "acme/base:1.8" },
      "cache-from": ["type=gha,scope=api"],
      "cache-to": ["type=gha,mode=max,scope=api"]
    },
    "worker": {
      "context": ".",
      "dockerfile": "docker/worker.Dockerfile",
      "args": { "BASE_IMAGE": "acme/base:1.8" },
      "cache-from": ["type=gha,scope=worker"],
      "cache-to": ["type=gha,mode=max,scope=worker"]
    }
  }
}
```

### bake 的 DAG 去重

`api` 和 `worker` 都 `FROM acme/base:1.8`，BuildKit 会识别出同一个 digest，只构建一次、只推一次。

写完配置，一条命令就能吃到并行红利：

`docker buildx bake -f docker-bake.json --push`

它会按依赖顺序自动调度：`base` 先出，`api` 与 `worker` 同时跟进，谁先完成谁先推。

bake 还支持命令行注入变量，`--set api.args.BASE_IMAGE=...` 让同一份配置在开发与发布环境复用，不必维护两套文件。

注意 `docker compose build` 不做这层去重，且默认不走 buildx 的缓存导出。想复用缓存，必须显式切到 bake 或手工串 buildx 命令。

## 十、体积与构建时间的取舍

缓存挂载顺带解决了体积问题：pip 的 wheel 缓存不进层，镜像自然更小。

但有两个反向操作要避开，它们会让优化互相抵消。

### 两个反向优化

第一，`pip install --no-cache-dir` 配 `--mount=type=cache`。前者告诉 pip 别用缓存目录，后者挂了个缓存目录，等于白挂。

第二，为了减小体积做层压缩（squash）。压完只剩一层，缓存粒度归零，后续构建全部冷启。体积省了几十 MB，构建时长翻几倍，不划算。

顺带提一下压缩算法：`--output type=image,compression=zstd` 能让拉取更快，但老版本 containerd 不认 zstd 层，混用集群时会拉取失败。省下的几十秒，可能换来一次全量回滚。

| 阶段 | 改造前 | 改造后 | 变化 |
| :--- | ---: | ---: | ---: |
| 拉取基础镜像 | 46s | 14s | -70% |
| 系统依赖 apt | 78s | 9s | -88% |
| Python 依赖安装 | 214s | 21s | -90% |
| 业务代码 COPY | 12s | 3s | -75% |
| 前端构建 | 186s | 34s | -82% |
| 导出与 push | 63s | 38s | -40% |
| **合计** | **599s** | **119s** | **-80%** |

这组数据来自一个 FastAPI + Vite 的单体仓库，三条改动：分层重排、pip 缓存挂载、registry 缓存后端。

测量方法比优化本身更重要。`--progress=plain` 会为每步打时间戳，把输出重定向到文件按行解析，就能得到上面这样一张分步表。

至少测三档：完全冷启（清空 builder 并加 `--no-cache`）、热缓存（连跑两次取第二次）、只改业务代码（`touch app/main.py` 后重建）。

三档之间的差值，才是优化空间的真实刻度。只看“优化后快了多少”，很容易被首次缓存写回的开销骗过去。

把三档数据写进 CI 的 job summary，每周回看趋势。构建从两分钟涨到六分钟，通常是某次改动破坏了分层，而不是 runner 变慢。

前端那一项降幅来自 Vite 的 `node_modules/.vite` 也挂了 cache mount，不是靠压缩。

这组数字有个前提：runner 与 registry 在同一区域。跨区域拉缓存镜像可能比冷启还慢，那点带宽开销足以把命中收益全部吃回去。

## 十一、六个高频翻车场景复盘

1. **配了缓存但没生效**：默认 builder 是 `docker` driver，不支持导出。必须 `docker-container`。
2. **`mode=min` 只导最终层**：builder 阶段永远冷启，多阶段构建收益归零。
3. **`COPY . .` 排在装依赖之前**：改一个 README 打穿全部后续层。
4. **缺 `.dockerignore`**：context 上传 1GB，卡在 `transferring context` 几分钟。
5. **并行构建用 `sharing=shared`**：pip 缓存被并发写坏，随机报 wheel 校验失败。
6. **`--no-cache-dir` 与缓存挂载同时存在**：挂了缓存却禁用缓存，命中率恒为 0。

排查时先确认三件事：

```bash
# 是否有步骤命中
docker buildx build --progress=plain --load -t app:debug . 2>&1 \
  | grep -c CACHED

# 当前 builder 的 driver 类型
docker buildx inspect ci-builder | grep -i "Driver"

# 缓存占用，异常膨胀时清理
docker buildx du --builder ci-builder
docker buildx prune --builder ci-builder --filter until=168h
```

`grep -c CACHED` 是最好用的健康指标：稳定态下应该大于总步骤数的一半。

这个指标还能当软门禁用。命中率连续三次低于 40% 就发告警，通常意味着有人改了 `COPY` 顺序，或者新加了一个参与插值的 `ARG`。

比起等构建慢到有人抱怨，这种前置信号出现的时机早得多，也更容易定位到具体那次提交。

## 十二、落地验收核对清单与指标

按这个顺序改，一天内能全部落地。

- **分层**：依赖清单先 `COPY`，业务代码后 `COPY`，禁止在装依赖前 `COPY . .`；
- **忽略**：`.dockerignore` 覆盖 `.git`、虚拟环境、构建产物、日志；
- **挂载**：`pip`/`npm`/`uv` 缓存目录全部加 `--mount=type=cache`，并行场景用 `sharing=locked`；
- **后端**：CI 用 `type=gha` 或 `type=registry`，且 `mode=max`，按服务分 `scope`；
- **前端锁**：`# syntax=docker/dockerfile:1` 固定语法版本，避免前端升级改行为；
- **多架构**：依赖装在 `$BUILDPLATFORM`，产物拷到 `$TARGETPLATFORM`。

改造顺序建议从分层开始，那是零成本、当天见效的一步。缓存后端放第二步，因为分层没做好时，导出器只是在搬运一堆永远失效的层。

多架构与证明链放最后，它们影响的是交付合规，不是构建速度，混在一起改会让排查变得很痛苦。

验收指标别只看一次构建，看两周的趋势：

- 冷构建（无缓存）时长，目标低于三分钟；
- 热构建时长 P50 与 P95，两者差距不应超过一倍；
- `CACHED` 步骤占比，稳定态目标 70% 以上；
- 缓存镜像体积，超过源镜像两倍就该查 `mode` 是否被误设。

关于体积有个反直觉点：`mode=max` 下缓存镜像比业务镜像大好几倍是正常的，它存的是所有中间层；但一旦超过源镜像两倍，往往说明每层都在重新导出，`mode` 或 `scope` 配错了。

最后提醒一句：缓存是加速手段，不是正确性手段。任何依赖外部状态的构建（拉取远端最新数据、执行数据库迁移）都该显式击穿缓存，否则某天会产出"看起来正常、实际陈旧"的镜像。
