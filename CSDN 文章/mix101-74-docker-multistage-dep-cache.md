# Docker 多阶段构建依赖缓存实战

> 去年双十一前一天，我们的主服务镜像流水线从 4 分钟涨到 47 分钟，两个发版窗口直接作废。
> 翻构建日志才发现，问题不在机器慢，也不在网络抖动，而在 `COPY . .` 把会变的文件放到了依赖安装之前。
> 下面是那次改造的完整记录：实测数据、BuildKit 挂载参数、CI 缓存共享方案，以及六个踩过的坑。

## 一、依赖层失效的真实成本

先说结论：依赖层失效不是「慢一点」，而是把整条发版链路拖成串行瓶颈，并且成本会逐日累积。

我们的主服务镜像要装 210 个包，纯安装耗时 168 秒，占单次构建总时长的九成以上。

这 168 秒一旦在每次提交上重跑，后面的单测、镜像扫描、灰度发布全都要排队等它。

更麻烦的是它会掩盖真正的问题：机器慢、网络抖、源站限速，所有异常都会先表现成「依赖装得慢」。

于是团队的时间都花在换构建机上，而真正的原因只是一个 `COPY` 的位置。

### 1.1 一次四十七分钟流水线

那天早上第一个 MR 触发了全量构建，日志里四个阶段全部 miss，当时没人在意。

```text
=> [deps 1/4] FROM python:3.11-slim          1.9s   CACHED=true
=> [deps 2/4] COPY . .                       0.3s   CACHED=false
=> [deps 3/4] RUN pip install -r r.txt     168.4s   CACHED=false
=> [build 4/4] RUN python -m build          62.1s   CACHED=false
=> exporting to image                       38.7s   CACHED=false
=> DONE 4/4  total 271.3s   cache_hit 1/4
```

四个阶段零命中，271 秒里 206 秒是纯重复劳动，而这只算一个 MR 的一次构建。

当天 11 个 MR 各自 rebase 了三次，累积浪费的排队时间就是 47 分钟这个数字的来源。

注意第二行的 0.3 秒：上下文拷贝本身极快，可它把后面 230 秒全部作废了。

### 1.2 三个被忽视的损耗

第一笔是计算成本。按 4 核 8G 的构建机计费，一次浪费 206 秒约合 0.11 元，一天两百次构建就是 22 元。

第二笔是等待成本，它比钱贵得多。开发改一行文案要等 5 分钟才能看到预览环境，改十次就是五十分钟。

第三笔最隐蔽：缓存长期失效会让人放弃缓存。我见过团队直接在 CI 里加 `--no-cache`，彻底躺平。

一旦有人加了 `--no-cache`，构建时间就变成固定值，所有异常都被「正常」掉了。

### 1.3 先把基线量出来

改造之前我先固定了三个基线指标，否则后面所有优化都是自说自话。

- 单次构建总时长，取最近 30 次构建的中位数，不看平均值。
- 依赖安装步的耗时与是否命中，从日志里按阶段名提取。
- 每千次构建的缓存命中率，作为唯一对外汇报的北极星指标。

基线是 `cache_hit 0.8 / 4`、构建中位数 286 秒，只有基础镜像层偶尔命中。

取样方式很关键：我坚持用中位数而不是均值，因为有几次冷缓存会把均值拉高三成。

有了这三个数，后面每改一处都能立刻看出是收益还是心理安慰。

## 二、缓存失效的四类根因分析

缓存为什么失效，很多人第一反应是「Docker 的缓存不可靠」，这其实是误解。

Docker 的层缓存判定规则非常简单：一条指令的输入没变，就直接复用上一次的结果。

所以失效一定意味着某条指令的输入变了。问题只在于，你可能不知道那个输入是什么。

### 2.1 上下文哈希被污染

`COPY . .` 会把整个构建上下文压成一个校验值参与比对，任何文件变动都会让后面全部失效。

最常见的是 `node_modules`、`.venv`、`dist`、以及 IDE 自动生成的 `.idea/`。

还有一个几乎没人注意的角色：`.git` 目录。分支切换后 `HEAD` 变了，上下文哈希跟着变。

一个 300MB 的 `.git` 目录不只让哈希变，它还会在每次 `COPY` 时被完整传进构建上下文。

### 2.2 指令顺序与时间戳

第二个根因是指令顺序。哪怕你只改了一行 README，只要它在 `COPY . .` 范围内，依赖层就重建。

时间戳类问题更阴险：某些构建脚本会写 `date` 到文件，或者用 `pip install --upgrade`。

我遇到过一次 `RUN apt-get update && apt-get install -y curl`，因为 apt 源每天变，这层几乎必失效。

这条指令还有个隐患：`update` 与 `install` 分开写会用到过期的索引，合并写才能稳定。

| 根因 | 典型触发 | 影响层数 | 修复难度 |
|---|---|---|---|
| 上下文污染 | `COPY . .` 含 `node_modules` | 全部后续层 | 低 |
| 指令顺序 | 源码拷贝早于装包 | 依赖层 | 低 |
| 标签漂移 | `FROM python:3.11` | 基础层 | 中 |
| 后端清空 | CI 临时机器无持久盘 | 全部 | 中 |
| 时间戳变动 | 构建脚本写 `date` | 该层及之后 | 高 |

### 2.3 基础镜像标签漂移

`FROM python:3.11` 这类浮动标签，上游每周重新推一次，你的基础层摘要就变了。

基础层一变，依赖层必然重建，因为它的父层已经不同了——这条规则没有例外。

解决办法是按摘要锁定，或者至少在发版分支上锁死小版本号。

我倾向锁 digest，因为它连「同一个 tag 被重推」这种情况也能挡住，代价是可读性差。

### 2.4 缓存后端被清空

最后一个根因不在 Dockerfile 里，而在 CI 环境本身。托管 Runner 每次都是全新机器。

如果缓存只存在本地 `/var/lib/docker`，那么第一次构建之后它就随机器一起消失了。

这类失效在日志上的特征特别明显：命中数恒为 0，且第一层也不命中。

看到这个特征就别改 Dockerfile 了，先去看看缓存到底存在哪里，否则改十次也没用。

排查手法很土但有效：在构建日志里搜 `CACHED` 这个词，如果连 `FROM` 那一行都没有出现，基本可以断定是缓存后端的问题。

因为基础层是纯拉取加解压，它没有任何理由不命中，除非那台机器上压根没有上一次的层。

## 三、先拷清单再装包的顺序

这一节是全文最有效的一条改动，落地成本十分钟，收益是依赖层命中率从 20% 到 95%。

核心思路只有一句话：先让「不常变的东西」进镜像，再让「常变的东西」进镜像。

依赖清单不常变，源码常变。所以清单必须单独一层，并且排在装包之前。

### 3.1 反面写法有多贵

这是我们原来的写法，看起来完全正常，但它把最贵的一步放在了最不可控的位置。

```dockerfile
FROM python:3.11-slim
WORKDIR /app
ENV PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
COPY . .                      # 任何源码改动都会打断下面这一层
RUN pip install --no-cache-dir -r requirements.txt
EXPOSE 8000
CMD ["python", "-m", "app"]
```

审计下来，这一份 Dockerfile 在 30 天里让依赖层重建了 1,842 次。

### 3.2 清单优先的正确序

改法是把清单拷贝抽成独立一层，装包紧跟其后，源码最后才进来。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.11-slim AS deps
WORKDIR /app
COPY requirements.txt requirements.lock ./
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --require-hashes -r requirements.lock
COPY . .
EXPOSE 8000
CMD ["python", "-m", "app"]
```

清单和锁文件一起拷，是因为 `--require-hashes` 需要两份都在场。

顺序调整后，改业务代码只影响最后一层，依赖层稳定命中。

如果项目有多个清单（比如 `dev` 与 `prod`），把它们放在同一条 `COPY` 里，别拆成两条。

### 3.3 锁文件指纹校验

有个细节值得单独说：只拷 `requirements.txt` 而忽略锁文件，会让缓存「命中但装错版本」。

我在 Dockerfile 里加了一步显式校验，把锁文件哈希打进构建产物，出问题能立刻定位。

```bash
set -eu
test -f requirements.lock || { echo "lock file missing"; exit 1; }
sha256sum requirements.lock | tee /app/build.lock.sha256
grep -cv '^#' requirements.lock | xargs -I{} echo "pinned packages: {}"
```

两个文件必须在同一条 `COPY` 指令里，否则会多出一层，反而降低命中率。

校验失败要直接让构建失败，不要退化成 `RUN echo` 打一行日志了事，否则等于没校验。

| 写法 | 依赖层命中率 | 单次构建 | 备注 |
|---|---|---|---|
| `COPY . .` 后装包 | 20% | 286s | 改造前基线 |
| 仅拷 `requirements.txt` | 78% | 121s | 缺锁文件 |
| 拷清单 + 锁文件 | 95% | 58s | 推荐 |
| 再加缓存挂载 | 98% | 34s | 见下一节 |

## 四、缓存挂载与多阶段组合

顺序优化解决的是「层缓存」，缓存挂载解决的是「包管理器自己的缓存」，两者互不替代。

层缓存的粒度是整层，一旦某层失效，里面的一切都要重算；挂载则允许只复用下载缓存。

真正的收益来自两者叠加：层失效了，但包还躺在挂载目录里，装包过程几乎零下载。

这个差别在改 `requirements.lock` 时会体现得非常明显：层失效，但轮子还在。

### 4.1 构建层与运行层分离

多阶段构建的第一价值不是减体积，而是让构建工具链不进入最终镜像。

```mermaid
flowchart LR
    A[源码上下文] --> B[deps 阶段<br/>装依赖]
    B --> C[build 阶段<br/>编译产物]
    C --> D[runner 阶段<br/>仅运行时]
    B -.-> E[(cache mount<br/>pip / npm)]
    C -.-> E
    D --> F[推送镜像仓库]
```

注意 `deps` 与 `build` 共享同一个挂载点，这样编译阶段的二次下载也被吃掉了。

最后一级镜像里不该出现 `gcc`、`pip`、`git`，它们的体积往往是运行时依赖的三倍。

### 4.2 缓存挂载语法细节

`--mount=type=cache` 是 BuildKit 的语法，必须开启 `DOCKER_BUILDKIT=1` 或使用 `buildx`。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.11-slim AS deps
WORKDIR /app
COPY requirements.lock ./
RUN --mount=type=secret,id=pip_conf,target=/etc/pip.conf \
    --mount=type=cache,id=pip-v2,target=/root/.cache/pip,sharing=locked \
    pip install --require-hashes -r requirements.lock
```

`sharing=locked` 在同一台机器上并发构建时非常关键，它会给挂载目录加锁。

不加这个参数，两个并发构建会同时写 pip 缓存，偶发出现半截文件导致安装失败。

挂载目录不进镜像，这一点常被误解：`RUN --mount=type=cache` 里的写入只在构建期有效。

### 4.3 挂载参数怎么选

`sharing` 有三个取值，选错了要么慢，要么出错，必须按场景定。

| 参数 | 含义 | 适用场景 | 风险 |
|---|---|---|---|
| `shared` | 多构建共享读写 | 单人本地开发 | 并发写冲突 |
| `private` | 每个构建独立副本 | 需要绝对隔离 | 无法复用 |
| `locked` | 加锁串行写 | CI 并发构建 | 略有等待 |
| `id` 自定义 | 跨阶段复用同一目录 | 多阶段共享 | 命名冲突 |

我线上统一用 `sharing=locked` 加自定义 `id`，例如 `id=pip-v2`。

`id` 里带版本号是我的习惯，将来换 Python 大版本时改一处就能强制重建，避免缓存中毒。

缓存中毒这个词不是夸张：旧版本 Python 编译的 `.so` 被新版本复用，报错信息会完全对不上。

## 五、私有源与凭据安全注入

企业环境基本都有私有 PyPI 或 npm 源，凭据怎么进构建是另一个高频事故点。

最糟糕的写法是 `ARG PIP_TOKEN` 后直接 `pip install`，因为 ARG 会留在构建历史里。

### 5.1 不要把密码写进参数

`ARG` 和 `ENV` 都会进入镜像元数据，`docker history` 一敲就能看到明文。

即使你事后 `ENV PIP_TOKEN=` 清空，历史层里那份记录依然在，只是被新层覆盖了。

我做过一次演练：从公共镜像仓库拉回自己的镜像，三条命令就把 token 捞了出来。

更糟的是 `RUN pip config set global.index-url https://user:token@...`，它会把凭据写进配置文件。

这条命令生成的配置会留在镜像里，任何拿到镜像的人都能直接读出 token 和私服地址。

### 5.2 机密挂载的正确写法

BuildKit 的 `--mount=type=secret` 把凭据挂成临时文件，构建结束自动消失，不进任何层。

```bash
set -eu
docker buildx build \
  --secret id=pip_conf,src=$HOME/.pip/pip.conf \
  --secret id=netrc,src=$HOME/.netrc \
  --cache-from type=registry,ref=$REG/app:buildcache \
  --cache-to type=registry,ref=$REG/app:buildcache,mode=max \
  -t $REG/app:$(git rev-parse --short HEAD) --push .
```

Dockerfile 侧用 `RUN --mount=type=secret,id=pip_conf,target=/etc/pip.conf` 引用，用完即弃。

注意 `target` 要写到具体文件路径，写成目录会导致 pip 读不到配置而静默回落到公网源。

静默回落是这类问题里最讨厌的一种：构建成功了，但依赖来自公网，私有包版本对不上。

所以我要求构建日志里必须出现私服域名，不出现就当失败处理，这条规则救过一次线上事故。

那次事故的表现非常温和：构建全绿，镜像也推成功了，只是某个私有包悄悄用了公网上的同名包。

等到灰度阶段接口报字段缺失，才有人回头看装包日志，前后耽误了将近两个小时。

### 5.3 构建后残留检查

光靠自觉不够，我在流水线里加了一个必过的残留扫描，扫不到才算通过。

具体做法是两条命令：先 `docker history --no-trunc` 过滤 `token|password|secret`，再进容器跑一次 `env`。

任何一条命中就直接失败，不给「人工确认」的口子，因为这类问题从来没人愿意承认。

这两条检查上线后，拦下过三次把 token 写进 `ENV` 的提交，都是无心的复制粘贴。

扫描脚本的误报率要压到很低，否则大家会习惯性绕过，我为此专门维护了一份白名单。

白名单只允许出现变量名，不允许出现具体值，这样即使白名单被误加也不会泄露凭据。

## 六、缓存命中率的度量方法

「感觉快了」不能作为交付依据。缓存优化必须有数字，而且要能被人复核。

我们的做法是从构建日志里提取阶段级命中标记，聚合成三个指标，写进看板。

### 6.1 从日志提取命中标记

BuildKit 在命中时会输出 `CACHED`，配合 `--progress=plain` 能拿到逐行记录。

我用 `--progress=plain` 加 `tee` 把日志落盘，再用 `grep -c CACHED` 数命中行，用阶段行数做分母。

两个数字一比，就是这一次构建的阶段级命中率，简单但足够用。

关键是这套提取要跑在 CI 里，而不是本地手动看，否则没人会天天看。

### 6.2 定义三级命中率

只有「整体命中率」一个数会掩盖问题，我拆成了三级，定位效率高很多。

- 基础层命中率：低于 90% 说明镜像标签在漂移，去锁摘要。
- 依赖层命中率：低于 85% 说明上下文被污染，去查 `COPY` 范围。
- 产物层命中率：本来就应该低，它反映真实代码改动量。

判断告警时只看前两级，第三级不要设阈值，否则每次提交都会误报。

三级指标的好处是能直接指向责任面：基础层找运维，依赖层找构建脚本，产物层找开发。

### 6.3 小流量对比实验

改完之后我做了一次对照：同一份代码，旧配置与新配置各跑 20 次，交替执行。

```python
import re, statistics, pathlib
pat = re.compile(r"total\s+([\d.]+)s")
def run(path):
    txt = pathlib.Path(path).read_text(encoding="utf-8-sig")
    return [float(x) for x in pat.findall(txt)]
old, new = run("old.log"), run("new.log")
med = lambda xs: round(statistics.median(xs), 1)
p95 = lambda xs: round(sorted(xs)[int(len(xs) * 0.95) - 1], 1)
print("old", med(old), p95(old), "new", med(new), p95(new))
print("speedup", round(med(old) / med(new), 2))
```

交替执行是为了避开「上午机器闲、下午机器忙」这类时间偏差，否则数据会很好看但不可信。

结果是中位数从 286 秒降到 34 秒，但 95 分位仍有 91 秒，说明偶发冷缓存还在。

那个 91 秒的尾部，最后是靠下一节的 CI 缓存共享解决的。

## 七、持续集成中的缓存共享

本地缓存再快，托管 Runner 一换机器就归零，所以缓存必须落到构建机之外。

我们对比过三种落法，最终选的是镜像仓库内联缓存，因为它不需要额外基础设施。

另外两种是对象存储导出和自建 Registry 缓存服务，前者要维护密钥，后者要维护机器。

对一个三十人的团队来说，「少一个要维护的东西」往往比「快 10%」更有价值。

### 7.1 用镜像仓库做后端

`--cache-to type=registry` 会把缓存元数据推成一个独立 tag，`--cache-from` 再拉回来。

```yaml
- name: Build and push
  run: |
    docker buildx build \
      --cache-from type=registry,ref=$REG/app:buildcache-main \
      --cache-to type=registry,ref=$REG/app:buildcache-main,mode=max \
      --secret id=pip_conf,src=/etc/ci/pip.conf \
      --push -t $REG/app:$GITHUB_SHA .
```

`mode=max` 会缓存所有中间层，`mode=min` 只缓存最终层，前者对多阶段构建收益明显更大。

代价是缓存对象体积变大，我们的 `buildcache` tag 稳定在 1.2GB 左右。

如果仓库有带宽限制，拉缓存的 1.2GB 可能比重新装包还慢，这时要回到 `mode=min`。

### 7.2 分支与 PR 的隔离

所有分支共用一个 `buildcache` tag 会互相污染，PR 的实验性改动会把主分支缓存冲掉。

我的策略是主分支独占一个 tag，PR 读取主分支 tag 但只写自己的临时 tag。

```json
{
  "cache_scope": {
    "main": {"from": "app:buildcache-main", "to": "app:buildcache-main"},
    "pr":   {"from": "app:buildcache-main", "to": "app:buildcache-pr-{sha}"}
  },
  "ttl_days": 7,
  "max_size_gb": 3.0
}
```

PR 的缓存 tag 带 `ttl` 由仓库清理策略回收，实测一周内能省下约 40% 的构建时间。

这样做还有一个副作用好处：主分支缓存变得稳定，命中率曲线终于可以被当成指标看了。

### 7.3 定时预热主分支

最冷的缓存永远出现在早上第一个人提交时，因为夜间清理策略把缓存回收了。

我用一个每天 07:30 的定时任务，在主分支上强制构建一次，把缓存焐热。

预热任务用的提交必须是最新主干，否则它写进去的缓存对当天第一次构建仍然无效。

这一招看起来土，但把「早高峰首次构建」的 95 分位从 91 秒压到了 39 秒。

预热任务的成本几乎可以忽略：它命中缓存后只花十几秒，且不推送任何业务镜像。

如果仓库按存储计费，记得给预热 tag 单独设一条保留策略，别让它无限增长。

## 八、六个坑与上线检查清单

改造跑了一个季度，坑基本都踩过一遍，下面这张表是我给团队的提醒。

### 8.1 六个高频坑复盘

| 坑 | 现象 | 根因 | 处置 |
|---|---|---|---|
| 缓存挂载不加锁 | 偶发半截包安装失败 | 并发写同一目录 | 加 `sharing=locked` |
| 清单与源码同层 | 命中率长期低于 30% | 上下文哈希污染 | 拆成两条 COPY |
| 只用浮动标签 | 每天早上依赖层重建 | 基础镜像重推 | 锁 digest |
| 凭据走 ARG | token 出现在 history | ARG 进元数据 | 改 secret 挂载 |
| 缓存 tag 共用 | 主分支缓存被冲掉 | 分支写同一 ref | 分 scope |
| 迷信 `--no-cache` | 构建稳定 5 分钟以上 | 放弃缓存 | 改预热 + 度量 |

这六条里，前三条是配置问题，后三条全是流程与意识问题，后者更难改。

尤其是最后一条，它往往不是技术决策，而是有人在赶发版时随手加上的「保险」。

### 8.2 上线前检查清单

以下清单我要求每条都能在流水线里自动校验，做不到自动化的就写进 Code Review 模板。

- 依赖清单与锁文件在同一条 `COPY` 指令中，且位于装包指令之前。
- 构建上下文有 `.dockerignore`，至少排除 `.git`、`node_modules`、`.venv`、`dist`。
- 基础镜像使用 digest 或精确小版本，禁止 `latest` 与裸大版本。
- 依赖安装使用 `--mount=type=cache`，并显式指定 `sharing=locked` 与稳定 `id`。
- 所有凭据走 `--mount=type=secret`，禁止出现在 `ARG` / `ENV` / 源码中。
- 流水线包含残留扫描步骤，命中 `token|password|secret` 直接失败。
- 缓存写入使用 registry 后端，主分支与 PR 使用不同 scope。
- 看板上有基础层与依赖层两级命中率，任一低于阈值即告警。

清单落地的顺序建议从第三条开始，锁 digest 的收益最稳定，风险也最低。

我把这份清单做成了一个九行的 `git grep` 检查脚本，跑在 review 阶段，比口头要求管用得多。

真正难坚持的不是技术动作，而是每次发版赶时间时，还愿意多花两分钟看一眼命中率看板。

第二条次之，一个十行的 `.dockerignore` 就能把上下文从 400MB 压到 3MB。

最后一句经验：缓存优化永远不是一次性的项目，它需要度量在持续运转，否则三个月后一定回退。
