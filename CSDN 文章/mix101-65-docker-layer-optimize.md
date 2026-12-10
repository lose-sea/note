# Docker 镜像分层优化实战：层数与体积

> 上周把一个 Java 服务的镜像从 1.9GB 压到 268MB，构建时间也从 6 分 40 秒降到 4 分 10 秒。
> 但第一次我只把所有 RUN 合并成一条，体积只掉了 40MB，构建反而慢了 2 分钟。
> 分层优化从来不是"合并就完事"，它是一笔关于层数、层内残留、构建缓存三者的账。这篇把账摊开算。

## 一、一条指令一层到底贵在哪

先说一个反直觉的结论：层数本身不贵，层里的残留才贵。

在 overlay2 存储驱动下，每一层就是一组元数据加一个 diff 目录，容器启动时把它们叠成联合挂载。层数从 12 降到 5，启动时间差别通常在 100 毫秒以内，肉眼根本看不出来。

真正的成本在另外三处：拉取时要下载所有层的总和，推送时要上传每一层的差异，每层的元数据还会拖慢首次构建。

### 1.1 层是增量快照

Dockerfile 里每条 RUN、COPY、ADD 都会生成一个新层，层内只记录相对上一层的文件变化，新增、修改、删除各留各的标记。

所以 `RUN apt-get install -y build-essential` 写一条，就产出一个 812MB 的 diff。紧接着再写一条 `RUN apt-get purge` 把它删掉，只是多了一个白障文件（whiteout）。

上一层那 812MB 依然完整地躺在镜像里，永远不会被回收。这就是"删除不等于变瘦"的物理原因。

还要区分两个概念：层数和层大小。有的团队看到只有 5 个层就放心了，但其中一层独占 800MB，问题一点没解决。要盯的是层内的字节数，而不是 `docker history` 的行数。

### 1.2 删除不等于变瘦

这是我在一个 Python 项目上实测出来的教训：在同一条 RUN 里装完即删，镜像 340MB；拆成两条 RUN，同样装完再删，镜像 1.2GB。

两条指令的文本几乎一样，只差一个换行符，体积差了 860MB。当时我盯着两个镜像的 digest 看了十分钟才想明白。

```text
# 一条链式 RUN 的失败现场（层内残留）
Step 5/9 : RUN apt-get install -y build-essential
 ---> 812MB
Step 6/9 : RUN apt-get purge -y build-essential && rm -rf /var/lib/apt/lists/*
 ---> 1.1MB   # 这一层只是"标记删除"，上层 812MB 依然在
```

### 1.3 层数带来的真实成本

当层数降到 5 以内，收益开始边际递减。我压测过一个 60 层的镜像和一个 8 层的镜像，冷启动分别是 1.9 秒和 1.7 秒，差距在健康检查的容错窗口里可以忽略。

但层数对构建缓存的意义完全不同：层越多，可复用的缓存粒度越细；层越少，改一行代码就要重跑更长的链路。

所以我的做法是分开对待——运行镜像的层数控制在 5 到 8 之间，构建阶段（builder）允许 12 层以上，让它充分吃缓存。

举个具体例子：跨地域拉一个 1.9GB 的镜像，实测 7 分 50 秒，折合约 4MB/s。压到 268MB 之后，同一条链路只要 1 分 10 秒。

弹性扩容场景的收益最大，因为新节点起来的第一件事就是拉镜像，这段时间会直接算进扩容耗时。缩容再扩容时的服务抖动，往往就是在这里被放大的。

## 二、合并指令与清理的先后顺序

合并是手段，不是目的。我见过把所有 RUN 合成一条巨型指令的写法，体积没降多少，构建时间翻倍，还彻底失去了缓存。

我的判断标准是：一条 RUN 只负责一件事，这件事的产物和清理必须原子完成。装系统包是一件事，装语言依赖是另一件事，两者之间可以分层，因为它们的变化频率本来就不同。

### 2.1 为什么必须先装后删

Linux 的包管理器在安装时会写两处东西：`/var/lib/apt/lists` 里的索引缓存，以及 `/var/cache/apt/archives` 里的 deb 包。

这两个目录在很多基础镜像里能占到 80 到 150MB。它们和"装了什么"绑在同一次 apt 调用里，必须在同一个 RUN 内清理，否则下一个层删掉只是加白障。

顺序也不能反：先 `rm -rf /var/lib/apt/lists/*` 再 `apt-get install`，索引又会被重新写回来，清理等于白做。

```dockerfile
# 反例：每条指令一层，中间产物全部留在最终镜像里
FROM ubuntu:22.04
RUN apt-get update
RUN apt-get install -y python3 python3-pip build-essential
COPY requirements.txt /app/
RUN pip3 install -r /app/requirements.txt
COPY . /app
RUN rm -rf /var/lib/apt/lists/*
WORKDIR /app
CMD ["python3", "app.py"]
```

上面这份 Dockerfile 有 8 层，其中第 2 到第 4 层的产物全部无法回收。实测 1.24GB。

顺便说清 `apt-get clean` 和 `rm -rf /var/cache/apt/archives/*` 的关系：前者在部分基础镜像里是空实现，后者才是硬删。两个都写上，成本几乎为零。

### 2.2 把安装和清理写进一条

改法很朴素：用 `&&` 把更新、安装、清理串成一条 RUN，再加 `--no-install-recommends` 砍掉推荐包。

`DEBIAN_FRONTEND=noninteractive` 必须提前设，否则某些包会在构建时弹交互界面把流水线卡死，这个坑我遇过两次都是超时才发现。

```dockerfile
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
WORKDIR /app
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 python3-pip \
 && rm -rf /var/lib/apt/lists/* /root/.cache /tmp/* \
 && apt-get clean
COPY requirements.txt .
RUN pip3 install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python3", "app.py"]
```

层数从 8 降到 5，体积从 1.24GB 降到 620MB。注意 `pip install` 单独留了一层，它依赖 requirements.txt 的哈希，这是有意为之。

还有一个常被漏掉的：`pip install` 产生的 `.whl` 会落在 `/tmp` 下，`--no-cache-dir` 管不到它，得显式删掉 `/tmp/*`，否则镜像能白胖 60MB。

### 2.3 清理缓存的三件套

不同语言的缓存位置不一样，但清理时机永远一致：和产生它的指令放在同一个 RUN 里。

pip 用 `--no-cache-dir`，npm 用 `--omit=dev` 加 `npm cache clean --force`，yum 用 `yum clean all && rm -rf /var/cache/yum`，Go 用 `GOCACHE=/tmp/gocache` 再删临时目录。

一条铁律：凡是能被 `du -sh /* | sort -h` 排进前三的临时目录，都要在这条 RUN 结束前消失。

清理也讲究连接符。我习惯把清理写在 RUN 末尾并用 `&&` 串联，不要用 `;`。分号会让前一条失败后继续执行，构建能过但镜像残缺，这种问题最难排查。

## 三、多阶段构建的边界在哪里

多阶段构建是体积优化里最有效的一刀，但它的边界常被误解。它不是"把用不到的东西扔掉"，而是"只把声明过的路径搬进最终镜像"。

一个直观的检验方法：如果最终镜像里还能找到 gcc、make 或者一堆 `.h` 文件，说明多阶段没做对，或者中途把整个目录 COPY 了进去。

### 3.1 把编译和运行切开

builder 阶段可以任性：装编译器、装头文件、装测试框架，随便占几个 GB。最终阶段只 COPY 产物。

关键点在于最终阶段的 `FROM` 要换成一个极小镜像，而不是沿用 builder 的基础镜像，否则前面白干。

```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath \
    -ldflags="-s -w" -o /out/server ./cmd/server

FROM gcr.io/distroless/static:nonroot
COPY --from=builder /out/server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

`-ldflags="-s -w"` 去掉符号表和调试信息，一个 42MB 的 Go 二进制能掉到 28MB。`CGO_ENABLED=0` 让产物静态链接，才能塞进 distroless/static。

### 3.2 哪些路径能安全丢弃

判断标准只有一条：运行期是否需要读它。编译产物之外的一切，都可以丢。

常见的可丢弃项包括源码目录、`node_modules` 里的 devDependencies、`/root/.cache`、`.git` 目录、测试夹具和 `.env.example`。

我见过 `.git` 占了 180MB 的情况，那是仓库历史太长，`COPY . .` 直接把它带进去了。加一个 `.dockerignore` 五秒钟解决。

`COPY` 的来源也要收紧。`COPY --from=builder /src /app` 会把整个构建目录搬进去，包括 `.git` 和临时产物。只 COPY 明确路径，不要图省事。

### 3.3 边界之外的三类例外

有三类东西不能简单丢：动态链接库、时区数据、根证书。它们运行时才被加载，编译期看不出来。

动态库缺失的典型现象是 `standard_init_linux.go:228: exec user process caused: no such file or directory`，容器起不来但不报具体缺哪个文件。

```mermaid
flowchart LR
    A["源码与依赖清单"] --> B["builder 阶段<br/>编译工具链"]
    B --> C{"产物是否自包含"}
    C -->|是| D["COPY 二进制到 distroless"]
    C -->|否| E["COPY 运行时依赖到 slim"]
    D --> F["最终层数 3 到 5"]
    E --> F
```

遇到这种情况用 `ldd ./binary` 查依赖列表，再把缺的库按路径原样 COPY 进最终阶段。这条路径看着土，但比换基础镜像可靠。

多阶段能砍的部分做完之后，剩下的体积基本由基础镜像决定。这一步的差距能到十倍，比后面任何刀法都管用。

## 四、基础镜像该按哪三档来选

基础镜像决定了优化的天花板。选错了档位，后面再怎么合并指令都是在 1GB 里省 100MB。

基础镜像选错的代价是全局性的。同一份代码，画像从 130MB 到 1.1GB 都可能，差别只在 `FROM` 那一行。

### 4.1 精简镜像的兼容代价

alpine 只有 5MB，代价是 musl libc。用 glibc 编译的二进制放进去会直接跑不起来，Python 的某些 C 扩展要现场编译。

更隐蔽的是 DNS 解析行为差异：musl 的 `getaddrinfo` 对 `/etc/nsswitch.conf` 的处理和 glibc 不同，偶发的解析超时会让人怀疑是网络问题。

我的经验是：Go、Rust 这类静态编译语言放心用 alpine；Python、Node 的复杂依赖树建议用 slim 系列。

还有个小细节：`apk add` 支持 `--no-cache`，直接跳过索引落盘，比事后清理更彻底。这是 alpine 少数让人觉得省心的地方。

### 4.2 发行版精简与静态镜像

debian-slim 砍掉了文档、man page 和非必要 locale，比完整版小约 60%，兼容性和完整版基本一致，是"稳"字当头的默认选择。

distroless 更进一步，连 shell 和包管理器都没有。好处是攻击面极小，坏处是出问题没法 `exec` 进去排查，只能靠日志。

python:3.12-slim 大约 130MB，python:3.12-alpine 大约 50MB，debian:12-slim 大约 75MB。这三个数字值得记在备忘录里。

distroless 有个副作用：镜像里没有 `sh`，所有 shell 形式的 `RUN` 都失效，只能写 exec 形式。习惯 `RUN apt-get` 的写法迁移时会有明显的阵痛。

### 4.3 选档的判断表

| 档位 | 典型镜像 | 压缩后体积 | 适用场景 | 主要风险 |
| --- | --- | --- | --- | --- |
| 极简静态 | distroless/static | 2 到 20MB | 静态编译的服务 | 无法交互排查 |
| 精简发行版 | debian:slim | 75 到 130MB | 大多数通用服务 | 需自行装常用工具 |
| 兼容优先 | ubuntu、debian 完整版 | 200 到 400MB | 依赖系统库的老项目 | 体积与 CVE 面积大 |
| 语言专用 | python:3.12-slim | 130MB | 语言运行时为主 | 版本锁定需跟进 |

选档顺序建议：先看产物是否静态自包含，能就上 distroless；不能就看依赖是否需要 glibc，需要就 slim；实在跑不起来才回退到完整版。

选完档位，还有一个绕不开的矛盾：把镜像做小，常常意味着构建变慢、缓存更脆。这两件事必须一起算账，分开看就容易自欺。

## 五、体积与构建时间的真实权衡

这两个指标经常打架。把镜像压到最小，往往意味着构建链路更长、缓存更容易失效。

### 5.1 两者冲突的典型场景

第一个场景是单条巨型 RUN。合并后任何一处改动（哪怕只改一行 apt 包名）都会让整条链路重跑，缓存全废。

第二个场景是过度裁剪。为了省 30MB 把调试工具全删掉，结果每次线上排查要重新构建一个带工具的临时镜像，一次故障多花两小时。

第三个场景是层数过少。层少意味着 COPY 源码和 COPY 依赖挤在同一层，改一行业务代码就让依赖重装，一次构建从 40 秒变成 4 分钟。

还有一类隐形成本：裁掉某些依赖之后，问题要到启动时才暴露，回滚还得重新构建一次。这种风险在灰度环境里出现得最晚，也最贵。

### 5.2 缓存命中比压缩更重要

我给团队的排序是：先保证缓存稳定，再考虑体积，最后才谈压缩比。

镜像层的缓存键是父层 ID 加指令文本，所以 `COPY requirements.txt .` 单独成层，只要依赖清单没变，这一层就永远命中。

反过来，`COPY . .` 放在依赖安装之前，等于把源码哈希混进了依赖层，改任何文件都会触发重装。这是最常见也最贵的一个顺序错误。

验证层顺序是否正确的方法很土：改一行注释再构建一次。如果重跑了依赖安装，说明顺序有问题；如果只跑最后一层，顺序就是对的。

### 5.3 我用的取舍阈值

| 场景 | 体积上限 | 可接受构建时长 | 默认做法 |
| --- | --- | --- | --- |
| 高频发布的服务 | 300MB | 5 分钟 | 多阶段加 slim 基础镜像 |
| 边缘节点部署 | 120MB | 8 分钟 | distroless 加静态产物 |
| 内部工具 | 800MB | 3 分钟 | 不优化，保住缓存即可 |
| 离线交付 | 500MB | 15 分钟 | 允许慢，必须小 |

阈值的作用是止争。超过上限才动手优化，没超过就别为了好看去改 Dockerfile，改坏缓存的代价远大于省下的 80MB。

阈值定下来之后，下一个问题是：哪一层超了？没有数据就只能凭感觉改 Dockerfile，改完也不知道有没有用。所以分析工具是必需品，不是锦上添花。

## 六、镜像分析工具的三种用法

优化要有数据。我常用三种视角：层内文件变化、指令历史成本、大文件清单。

工具本身不难学，难的是把「哪一层吃掉了空间」变成可以对齐的数字。我们团队的做法是每次构建都留一份报告，存进流水线产物里。

### 6.1 交互式工具看层内变化

dive 是最顺手的一个，它能按层展开文件树，并单独标出 wasted space，也就是"这一层加进来又在上层被删掉"的空间。

CI 里可以用 `--ci` 模式跑，配合 `--json` 输出报告，把浪费字节数做成门禁指标，超过阈值就失败。

```bash
# 看每一层新增/删除了什么，重点关注 wasted space 那一栏
dive myapp:1.4.2 --ci --json report.json

# 不用交互界面，只输出层大小排序
docker history myapp:1.4.2 --no-trunc --format \
  '{{.Size}}\t{{.CreatedBy}}' | sort -hr | head -8
```

它还能对比两个镜像的层差异，配合 tag 使用，能看出某次提交具体加了什么。追查「昨天还好、今天胖了 200MB」这类问题时特别有效。

### 6.2 指令历史里的成本

`docker history` 的 `CreatedBy` 字段会带上完整指令文本，配合 `--no-trunc` 就能定位"哪一行吃掉了 400MB"。

看的时候注意 `<missing>` 标记，那表示该层来自另一个镜像的历史（比如基础镜像自带的层），不属于你的 Dockerfile。

排序后如果前三层都是你的指令，优化空间就在那里；如果前三层全是 `<missing>`，说明该换基础镜像了。

`docker history` 里的 Size 是层大小而不是文件大小。显示 0B 的层通常只有元数据，比如 ENV、WORKDIR、CMD，这些不用管，也别拿它们当优化目标。

### 6.3 自写脚本查大文件

工具看的是层，脚本看的是文件。有些膨胀来自单个大文件（比如一个 200MB 的模型权重），层视图里反而不明显。

```python
import subprocess, json
img = "myapp:1.4.2"
raw = subprocess.run(["docker", "image", "inspect", img],
                     capture_output=True, text=True, check=True).stdout
layers = json.loads(raw)[0]["RootFS"]["Layers"]
print("layer count:", len(layers))
# 结合 overlay2 目录可定位每层占用，再 du -sh 排序找大文件
```

`docker image inspect` 只给层 ID，不给大小，真正的尺寸要用 `docker history` 或直接读 `/var/lib/docker/overlay2`。

```json
{
  "image": "myapp:1.4.2",
  "size_mb": 268,
  "layers": 5,
  "largest_layer": {"id": "sha256:9f2c...", "size_mb": 121, "hint": "python 运行时"},
  "wasted_mb": 6,
  "build_seconds": 250
}
```

这份 JSON 是我们内部镜像看板的输入格式，五个字段就够做趋势图。`wasted_mb` 一旦超过 30MB，基本可以确定有层内残留。

把 `size_mb` 和 `build_seconds` 画在同一条曲线上，两者的拐点往往对得上：体积忽然下降的那次提交，构建时间通常会上升。这就是权衡的直接证据。

## 七、缓存分层与构建顺序设计

Dockerfile 的书写顺序直接决定缓存命中率，比任何压缩技巧都值钱。

很多人把 Dockerfile 当配置文件随手追加，顺序越写越乱，缓存命中率一点点掉光，最后只能靠 `--no-cache` 硬撑，那是另一种灾难。

### 7.1 依赖先于源码

通用原则是：变化频率低的放前面，变化频率高的放后面。依赖清单几个月才改一次，业务代码天天改。

所以顺序永远是 基础镜像 → 系统依赖 → 语言依赖清单 → 依赖安装 → 源码 → 构建。

这条顺序能让日常改代码的构建只重跑最后两层，耗时从 4 分钟回到 40 秒。我在三个项目上验证过，收益稳定。

注意 `COPY` 和 `ADD` 的差别：`ADD` 会自动解压 tar，也支持远程 URL，行为依赖外部网络，缓存键不稳定。除非确实要解压，一律用 `COPY`。

### 7.2 缓存挂载的用法

BuildKit 提供 `--mount=type=cache`，把包管理器的缓存目录挂到构建缓存里，跨构建复用但不进镜像。

这是唯一能做到"缓存留着、体积不涨"的手段，前提是构建器换成 BuildKit（Docker 23 之后默认就是）。

```yaml
- name: Build and push
  uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    tags: registry.local/app:${{ github.sha }}
    cache-from: type=registry,ref=registry.local/app:buildcache
    cache-to: type=registry,ref=registry.local/app:buildcache,mode=max
    provenance: false
```

`mode=max` 会缓存所有中间阶段，包括 builder，代价是缓存镜像本身可能有几百 MB。只在 CI 里用，别在生产 registry 长期留着。

缓存挂载的写法是 `RUN --mount=type=cache,target=/root/.cache/pip pip install ...`，和普通 RUN 几乎一样，前提是构建器已经启用了 BuildKit。

### 7.3 流水线里的复用策略

`cache-from` 指向一个专门的缓存 tag，每次构建覆盖它，比指望 runner 本地缓存可靠得多，因为托管 runner 每次都是新机器。

`provenance: false` 关掉的是 SBOM 附加层，它不影响功能但会让 manifest 变复杂，混用旧版 registry 时容易推失败。

如果 CI 支持 matrix 并行构建多个架构，记得给每个架构单独的 cache ref，否则两个架构互相覆盖缓存，命中率会掉到接近零。

缓存 ref 建议带分支名，例如 `app:buildcache-main`。功能分支各用各的，合并之后把旧 ref 删掉，registry 才不会越积越胖。

## 八、六个高频坑与上线清单

下面这些坑我都真实踩过，每条后面是当时的修法。

下面两张表建议直接抄进团队规范，评审 Dockerfile 时逐条对照，比口头约定有效得多。

### 8.1 六个高频踩坑点

| 坑 | 现象 | 根因 | 修法 |
| --- | --- | --- | --- |
| 拆分清理指令 | 体积只降几 MB | 上层残留未回收 | 装删同条 RUN |
| 先删索引后安装 | 索引反复重建 | 顺序颠倒 | 清理放在最后 |
| COPY 早于依赖安装 | 改代码触发重装 | 缓存键混入源码 | 清单单独成层 |
| 用 alpine 跑 glibc 产物 | 启动即退出 | libc 不兼容 | 换 slim 或静态编译 |
| 忘记 dockerignore | 体积莫名多 180MB | .git 被打包 | 补忽略文件 |
| 过度裁剪 | 排查时无法 exec | 无 shell | 保留 busybox 或 debug 镜像 |

第六个坑值得多说一句：生产用 distroless，同时构建一个带 shell 的 `debug` tag 指向同一份产物，出问题用 debug tag 起一个临时容器排查。

坑二到坑四其实是同一个问题的三种长相：没想清楚「这一层的产物和它的清理是不是原子的」。把这一点想透，大部分坑会自动消失。

### 8.2 上线前检查清单

| 检查项 | 看什么 | 通过标准 |
| --- | --- | --- |
| 层数 | `docker history` 行数 | 5 到 8 层 |
| 浪费空间 | dive 的 wasted space | 小于 10MB |
| 最大层 | 层大小排序第一 | 小于总大小 50% |
| 基础镜像 | FROM 行 | 已锁定具体 tag 加 digest |
| 构建缓存 | 连跑两次耗时 | 第二次快 3 倍以上 |
| 非 root 运行 | `USER` 指令 | 存在且非 root |
| 时区与证书 | 容器内 date 与 curl | 正常，不报证书错误 |
| 冒烟测试 | 拉起后访问健康检查 | 200 且耗时小于 2 秒 |

清单的执行成本大概 20 分钟，比一次回滚便宜得多。我们把它挂在流水线最后一个 gate 上，不通过就不允许打生产 tag。

清单里最容易漏的是"基础镜像锁定 digest"。用 `ubuntu:22.04` 这种浮动 tag，某天上游更新会悄悄改变你的镜像，复现性问题会变得非常难查。

最后补一条经验：优化完成后把前后两份 `docker history` 输出存进 commit message，半年后回头看，能立刻知道当初为什么这么写。
