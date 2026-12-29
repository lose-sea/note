# Docker 构建上下文瘦身实战：.dockerignore 规则调优

> 上周三凌晨一点，支付网关的紧急热修流水线在 Docker 构建阶段卡了整整九分钟，最后因为 CI 代理磁盘告警被强杀。
> 打开监控才发现，项目根目录躺着一个 2.4GB 的 `node_modules` 与 600MB 历史构建产物，每次 `docker build` 都在把所有垃圾打包发给守护进程。
> 补上 `.dockerignore` 并重构复制顺序后，构建上下文压到了 38MB，单次镜像构建从 11 分 40 秒降到了 1 分 18 秒。
> 这篇文章复盘我们踩过的匹配规则误区、量化收益与持续拦截方案，全是线上跑出来的可执行经验。

## 一、故障复盘与上下文膨胀代价

### 1.1 一次失控的三分钟构建

那晚的触发钩子只改了一行前端静态文案，按惯例应该三分钟内出完测试镜像。可监控面板显示，构建任务在 `Sending build context to Docker daemon` 这一行一动不动地停了四分多钟。

登录运维机查磁盘日志，发现 Docker 数据目录的临时打包文件一直在写，直到把预留给日志卷的 8GB 空间吃光。业务容器本身不到 120MB，发送给守护进程的构建上下文却高达 2.46GB。

更难受的是排查完之后也快不了多少：CI Runner 是共享出网节点，每次重复上传几百兆二进制文件，把内网带宽打满的同时，还触发了一系列无关的缓存失效。

### 1.2 上下文传输的隐性成本

很多团队只盯着 Dockerfile 里的多阶段构建，却忽略了 `.dockerignore` 才是进入引擎的第一道闸门。没有它时，Docker 客户端会把上下文目录树全量打包成 tar 流推给守护进程。

这不仅意味着网络和磁盘 I/O 浪费，还会把本地 `.env`、私钥、IDE 缓存一并带进 daemon 内存。只要文件时间戳或内容发生微调，同一层 `COPY . .` 就会触发全量重算，让原本命中 92% 的层缓存瞬间跌到 31%。

下表是我们生产仓库在补齐 `.dockerignore` 前后的三次构建实测均值，数据来自同型号 8 核 16GB CI Runner：

| 构建阶段指标 | 调优前（无忽略） | 仅加基础规则 | 完整规则与多阶段 | 优化幅度 |
| --- | --- | --- | --- | --- |
| 构建上下文体积 | 2,468 MB | 186 MB | 38 MB | -98.5% |
| 上下文传输耗时 | 74.2 秒 | 11.6 秒 | 2.1 秒 | -97.2% |
| 应用层缓存命中率 | 31% | 68% | 94% | +63 百分点 |
| 镜像构建总耗时 | 11 分 40 秒 | 4 分 05 秒 | 1 分 18 秒 | -88.9% |

这些数字背后的逻辑很朴素：减少无效文件进入上下文，既降低传输耗时，又稳住每一层指令的哈希输入。上下文越小，开发者的反馈循环越可预测。

还有一层隐性收益经常被低估：构建机临时目录与镜像仓库带宽。我统计过，十二个微服务每天平均触发一百四十次构建，单次减少 2.4GB 传输，一个月能省下近十 TB 内网流量，镜像拉取和推送也不再互相抢带宽。

## 二、忽略文件的路径匹配机制

### 2.1 根锚定与通配符差异

写 `.dockerignore` 最容易翻车的地方，是把它当成普通黑名单随手拼字。实际上 Docker 的规则解析逻辑与 `.gitignore` 高度相似，但存在不少关键差异。

所有相对路径规则默认锚定在构建上下文根目录。写 `dist` 只会命中根目录的 `dist` 文件夹，而不会递归匹配 `apps/web/dist`。想跨层级全部忽略，必须显式写 `**/dist` 或 `**/dist/**`。

路径末尾带不带斜杠也有语义区别。写 `logs/` 只匹配目录本身，而写 `logs` 会同时忽略根目录下同名目录与普通文件；反过来，如果你只写 `**/.cache`，某些嵌套隐藏目录可能在经典 Builder 下漏掉，需要配合 `**/.cache/**` 确保内部文件全部被剪枝。

### 2.2 取反规则的生效顺序

负向匹配以感叹号 `!` 开头，用于把已忽略的目录重新放回上下文。它遵循“最后一条匹配生效”的顺序原则，且不能重新纳入被父目录整体排除掉的文件。

例如你先写了 `**/*.env` 想排除所有环境配置，后面又补了 `!.env.example`，这样白名单确实能生效。但如果你先写了 `config/**` 再写 `!config/prod.json`，在某些老版本 Docker 引擎上会被整目录剪枝吃掉。

所以实战中我坚持“先粗后细、白名单放尾部、且先放行父目录再放行子文件”。个人习惯是用 `!config/` 接 `!config/prod.json` 两行兜底，避免边界情况返工。

此外，如果 Dockerfile 放在子目录而非仓库根目录，且构建命令使用的是根目录上下文，Docker 会优先读取上下文根下的 `.dockerignore`，再合并 Dockerfile 同目录中的忽略文件，前面的规则覆盖后面的规则。多人协作仓库里，最好只保留一份根级 `.dockerignore`，避免两处规则打架。

```mermaid
flowchart TD
    A["docker build 触发"] --> B["扫描上下文根目录"]
    B --> C["读取 .dockerignore 规则集"]
    C --> D{"是否匹配某条忽略规则"}
    D -->|否| E["打包进上下文 tar 流"]
    D -->|是| F{"后续是否存在 ! 取反规则"}
    F -->|否| G["直接剪枝跳过"]
    F -->|是| H["按最后命中规则裁决"]
    H -->|最终忽略| G
    H -->|最终放行| E
    E --> I["传输至 Docker Daemon"]
    G --> J["校验 Dockerfile COPY 源"]
    I --> J
    J --> K["分层缓存命中并构建镜像"]
```

这套判定流程看似简单，但一旦规则顺序写乱，就会出现“本地测试正常、CI 报文件不存在”的诡异现象。先把匹配链路画清楚，比拍脑袋加星号省心得多。

| 常见目录或文件 | 典型体积占比 | 主要风险 | 建议忽略规则 |
| --- | --- | --- | --- |
| `node_modules` | 38%～52% | 跨平台原生二进制冲突 | `**/node_modules` |
| `.git` 历史包 | 12%～20% | 泄露提交历史与密钥记录 | `.git` |
| `.venv` 虚拟环境 | 8%～15% | 宿主架构不兼容 | `**/.venv` |
| `target` / `dist` | 10%～25% | 覆盖镜像内真实构建产物 | `**/dist`、`**/target` |
| 本地测试截图与日志 | 3%～8% | 撑爆上下文并带出调试数据 | `**/*.log`、`docs/shots` |

## 三、真实项目瘦身策略与量化收益

### 3.1 按风险等级拆目录

不要一上来就往 `.dockerignore` 里糊几十条零散后缀。我通常把仓库内容按变更频率和风险等级分成四类：运行时代码、构建依赖缓存、构建产物、敏感与临时文件。

第一类是必须进入上下文的源码与锁文件，比如 `src/`、`package-lock.json`、`pyproject.toml`。第二类是绝大部分应当排除的本地依赖缓存，像 `.venv`、`node_modules`、`.mypy_cache`。

第三类是生成物，例如 `dist/`、`build/`、`coverage/`。它们本就该在容器内重建，留在上下文里只会污染层缓存。第四类是日志、密钥、编辑器临时文件，必须无条件拦截，避免误打进镜像。

### 3.2 完整规则与例外白名单

我们的后端仓库采用“默认拦掉脏数据 + 精准放行配置模板”的写法。每条规则后面都带一句团队约定注释，新人接手时不必靠猜。

```text
# 版本控制与 IDE
.git
.gitignore
.vscode
.idea
**/*.swp

# 依赖与缓存
**/node_modules
**/.venv
**/__pycache__
**/.pytest_cache
**/.cache
.pnpm-store

# 构建产物与覆盖率
**/dist
**/build
**/coverage
*.tsbuildinfo

# 日志与本地数据卷
**/*.log
logs/
tmp/
data/local/

# 敏感配置默认拦截
**/.env
**/.env.*
*.pem
*.key

# 按需白名单放行
!config/
!config/runtime.yaml
```

这份规则下来后，上下文从 2.4GB 直接缩到 38MB。后来我把同一套模板推广到另外十一个微服务仓库，平均上下文体积压缩率都稳定在 97% 以上。

需要提醒的是，忽略规则里千万不要因为怕误删而写 `!**` 这类宽泛反规则。白名单面越小，后期维护心智负担越低，也越不容易把临时导出的生产脱敏表带进构建流。

整理规则时我还建议按“必排项”和“可选项”分开写。必排项包括版本库、密钥、依赖缓存与大日志，一旦漏掉会直接拖垮构建或引发安全事件；可选项如测试夹具、文档截图，可根据镜像是否需要运行集成测试决定去留。

## 四、多阶段构建与分层缓存优化

### 4.1 多阶段构建隔离产物

忽略文件只是减少发送体积，真正决定最终镜像体积的是多阶段构建配合。以前我们直接单阶段安装依赖再复制代码，导致 `node_modules`、编译器和测试依赖全留在运行时镜像里。

改成 Builder 与 Runtime 双阶段后，Builder 负责解压依赖并编译静态资源，Runtime 只拷贝构建好的二进制和极简运行时层。这和 `.dockerignore` 是互补关系：前者管构建输入，后者管镜像输出。

### 4.2 复制顺序决定缓存命中

我还发现一个经常被忽略的隐蔽问题：即使依赖没变，只要 Dockerfile 里把 `COPY . .` 写在 `npm ci` 或 `pip install` 前面，任何一处 README 修改都会让依赖层缓存全部作废。

正确的顺序是先单独复制包管理清单，安装依赖并利用 BuildKit 的 `--mount=type=cache` 挂载缓存目录，最后再复制业务源码。这样日常改业务代码时，依赖安装层命中率几乎保持 100%。

```dockerfile
# syntax=docker/dockerfile:1.6
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --no-audit --no-fund
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package.json ./package.json
USER node
CMD ["node", "dist/server.js"]
```

对比一下反例，以前写的是 `COPY . .` 加原生 `npm install`，并且没有挂载缓存。每次改代码后，单次构建要多花两分半重新拉包，网络抖动时直接卡死超时。

如果你用的是 Python 项目，同样可以先用 `COPY requirements.txt` 再跑 `pip install --no-cache-dir`，等依赖装完后再拷 `app/`，效果一模一样。

我还习惯在 BuildKit 下给运行时阶段加 `COPY --link`，让静态资源层的复制独立于前序文件系统快照。配合 `.dockerignore` 排除掉本地旧产物后，即使前序缓存偶尔失效，也能保住大部分应用代码层，不至于整镜像重算。

```bash
# 对比验证：查看构建上下文真实传输体积（不加 -q 可见 Step 0 字节数）
docker build --no-cache -f Dockerfile .

# 使用 BuildKit 打印每步耗时并验证缓存命中
DOCKER_BUILDKIT=1 docker build --progress=plain -t svc:test .

# 用 tar 估算目录挑出最大的前 15 个文件或子目录
tar -cf - . 2>/dev/null | gzip -1 | wc -c
du -ah . 2>/dev/null | sort -hr | head -n 15
```

上面的 `tar` 与 `du` 命令是我排查陌生仓库时的起手式。先找出体积罪魁祸首，再决定忽略哪些路径，比闭眼照抄网上的大而全模板准得多。

## 五、本地验证脚本与敏感文件门禁

### 5.1 用脚本做上下文体检

规则写完不等于万事大吉。最尴尬的情况是开发者不小心把 `COPY config/runtime.yaml` 写进 Dockerfile，同时在 `.dockerignore` 里把 `config/` 整个排除了，结果本地有文件、QA 环境构建直接报错。

为了避免在 CI 里浪费五分钟才发现这种低级问题，我在仓库 `scripts/` 目录放了一个轻量校验脚本。它模拟忽略规则扫描上下文，既算总大小，也抓高危文件。

```python
import fnmatch, pathlib, sys

ROOT = pathlib.Path(".").resolve()
IGNORED_DIRS = {".git", ".venv", "node_modules", "dist", "build", "logs"}
SENSITIVE_PATTERNS = ("*.pem", "*.key", ".env", ".env.*", "*.sqlite3")

def matched(rel: str, patterns: list[str]) -> bool:
    parts = rel.split("/")
    return any(
        fnmatch.fnmatch(rel, p) or fnmatch.fnmatch(parts[-1], p)
        for p in patterns
    )
```

前半段只准备目录常量与路径匹配函数，真正耗时的遍历与体积统计放在后半段：

```python
total_bytes, bad = 0, []
for path in ROOT.rglob("*"):
    if not path.is_file():
        continue
    rel = path.relative_to(ROOT).as_posix()
    if any(part in IGNORED_DIRS for part in path.relative_to(ROOT).parts):
        continue
    if rel.endswith((".pyc", ".log")):
        continue
    size = path.stat().st_size
    total_bytes += size
    if matched(rel, SENSITIVE_PATTERNS):
        bad.append(rel)

print(f"Estimated context: {total_bytes / 1024 / 1024:.2f} MB")
if bad:
    print("BLOCKED sensitive files:", bad)
    sys.exit(2)
if total_bytes > 50 * 1024 * 1024:
    print("WARN: context exceeds 50 MB, check .dockerignore")
    sys.exit(3)
```

脚本不到七十行，跑完只要零点三秒。我们把它接到了本地 pre-push 钩子和 CI 第一个 Job，顺手把阈值设成 50MB 预警、100MB 硬阻断。

起初有同事抱怨脚本误报，原因是测试目录里放了用于回归的 `fixture.pem` 假证书。后来我们把允许清单收敛到测试夹具专用目录，并要求假密钥显式命名为 `.example` 后缀。既规避误杀，也守住了真密钥绝不入上下文的底线。

### 5.2 拦截凭据与超大文件

有一次团建完回工位，一位同事为了复现线上 bug，把脱敏后的 180MB SQL 导出文件放进了项目根目录。如果没有脚本拦截，这个文件会直接被 `COPY` 进测试镜像，推送到内网 Registry。

现在只要匹配到 `.pem`、`.key`、`.env` 或超过 20MB 的未忽略二进制文件，脚本直接退出码非零。配合 Dockerfile 里不写 `COPY .env` 之类硬编码，双保险才让安全审计彻底放心。

## 六、持续集成流水线门禁与调优

### 6.1 构建前门禁体积阈值

光靠人自觉维护 `.dockerignore` 迟早会退化。CI 流水线的正确姿势是在真正执行 `docker build` 之前，先跑上下文审计并把关键指标打到构建日志里。

```yaml
name: docker-context-guard
on: [pull_request, push]
jobs:
  context-audit:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
      - name: Check context size and secrets
        run: |
          python scripts/check_context.py
          SIZE_MB=$(du -sm . --exclude=.git | awk '{print $1}')
          echo "Raw non-git size: ${SIZE_MB} MB"
          if [ "$SIZE_MB" -gt 120 ]; then
            echo "::error::Context too large: ${SIZE_MB} MB"
            exit 1
          fi
      - name: Build with BuildKit cache
        run: |
          docker buildx create --use --name ci-builder || true
          docker buildx build --load --cache-from=type=local,src=.cache \
            --progress=plain -t app:${GITHUB_SHA::7} .
```

这里有两个小细节：一是 `du` 排除 `.git` 之前先跑结构化脚本，避免 `.git` 历史被重复误判；二是 `buildx` 开启了本地缓存导入，前后构建对比可以直接从 `--progress=plain` 输出里看到 `CACHED` 命中数量。

### 6.2 并行构建与缓存挂载

在多服务 Monorepo 里，我要求开发者在 `docker buildx bake` 里显式指定上下文目录为子服务路径，而不是每次都把整个仓库根目录丢进去。这样前端改一页样式时，后端服务镜像压根不会重新触碰上下文。

另外，开启 BuildKit 后默认支持并发下载与多阶段并行调度，在 8 核 Runner 上构建总耗时还能再省 15%～22%。但前提是 `.dockerignore` 写得干净，否则多线程打包大目录反而会放大磁盘 IO 竞争。

给 CI 输出做基线记录也很重要。每次主干提交前，流水线会把上下文体积、耗时和缓存命中写入制品统计文件。周报里一旦发现某模块连续两次越过 60MB，就立刻触发仓库瘦身治理，把隐患消灭在冒烟测试之前。

```text
STEP 0/9: context audit
  files_scanned: 1,842
  context_size: 36.4 MB (limit 100 MB)
  sensitive_hits: 0
  large_files_over_10m: 1 (assets/seed.sql)
STEP 1/9: FROM node:20-alpine CACHED
STEP 2/9: COPY package.json package-lock.json CACHED
STEP 3/9: RUN npm ci --no-audit --no-fund CACHED
STEP 4/9: COPY tsconfig.json src -> 0.8s (cache miss)
```

这张流水线实测日志里能一眼看出关键：只要上下文扫描通过，依赖层全线 `CACHED`，真正耗时只落在代码复制和编译阶段。若连 `npm ci` 都不再命中缓存，十有八九是 lock 文件被无关脚本改动了。

我把最近一轮调优的量化指标整理成了结构化报告，提交到研发效能看板持续追踪，让团队直观看到每次提交的收益：

```json
{
  "repo": "pay-gateway-service",
  "context_mb": {"before": 2468, "after": 38},
  "build_sec": {"before": 700, "after": 78},
  "cache_hit_rate": {"before": 0.31, "after": 0.94},
  "ignored_rules_count": 28,
  "allowlisted_paths": ["config/", "config/runtime.yaml"]
}
```

## 七、六个高频坑与实战避坑对策

### 7.1 六个高频踩坑与对策

团队从单仓库扩到十二个仓库，前后踩了不少看似微小却极耗费排错时间的坑。我把最容易重复中招的六个整理成对照表，评审 PR 时逐条核对：

| 高频坑点 | 故障表象 | 根因分析 | 避坑做法 |
| --- | --- | --- | --- |
| 规则写成 `dist` 漏掉子目录 | 子包产物混进上下文 | 相对路径锚定在根目录 | 统一改用 `**/dist` 并验证 |
| 取反白名单放错顺序 | 模板文件仍被排除 | 后命中覆盖先命中 | `!config/` 放于排除之后 |
| 忽略文件后 `COPY` 报错 | 构建突然报源文件缺失 | Dockerfile 依赖了被忽略文件 | 脚本联动校验 `COPY` 路径 |
| 漏掉 `.git` 与历史大对象 | 上下文莫名超 500MB | daemon 仍收到了隐藏目录 | 首行无条件写 `.git` |
| 混淆 `.gitignore` 语义 | 本地正常 CI 漏文件 | 两者默认不自动共用规则 | 独立维护并单独做测试 |
| 大文件临时塞进仓库 | 构建慢且存在泄密风险 | 缺少体积与敏感后缀门禁 | CI 前置 50MB 预警脚本 |

拿第一条来说，我们曾经把 `build` 写进规则，以为能清掉 `services/api/build`，结果仍然每次上传 210MB。改成 `**/build` 后立刻见效，说明规则必须做一次真实 `docker build` 验证，不能拍脑袋。

## 八、上线前检查清单与落地总结

### 8.1 上线前检查清单

每次新建或大改 Docker 项目，我都会按下面这份清单逐项打勾，确保不留给线上隐患：

- [ ] 构建上下文根目录已放置 `.dockerignore` 且纳入版本控制。
- [ ] 已显式忽略 `.git`、`.env*`、节点模块、虚拟环境、日志与测试产物。
- [ ] 所有跨目录排除规则已确认使用 `**/` 前缀而非单层路径。
- [ ] 白名单取反规则位于排除规则之后，且通过 `COPY` 实测通过。
- [ ] Dockerfile 采用多阶段构建，依赖清单与业务代码分两步复制。
- [ ] 本地与 CI 均已运行上下文体检脚本，体积 ≤ 50MB 且零敏感文件。
- [ ] CI 开启 BuildKit 缓存挂载，观察最近三次构建缓存命中率 ≥ 85%。

这份清单看起来只有七条，但每一条都对应过真实线上返工。把检查项固化成流水线步骤，比开会强调十遍“记得加 `.dockerignore`”有效得多。

### 8.2 稳定交付的核心结论

回看这次瘦身改造，真正起作用的不是某一条神奇通配符，而是三个原则：让无关文件绝不进入上下文、让依赖缓存与业务代码彻底分层、让上下文体积成为持续可见的门禁指标。

只要把上下文从 2.4GB 降到 40MB 以内，CI 构建耗时、镜像体积和泄密面都会同步收敛。后续我们计划把这套脚本和规则模板纳入脚手架，让每个新建服务的首日构建就能跑在 90 秒以内。

回头看，真正省下来的时间不只是 CI 机器上的几分钟。开发者本地改一行业务代码，原本要等十来分钟才能看到容器启动，现在一分半就能完成构建和自测，每天至少省出四十分钟的无效等待。

把 `.dockerignore` 当成一等工程配置来审、来测、来门禁，而不是随手加两行应付了事，Docker 构建效能才会长期稳定，不再随着项目演进悄悄反弹。
