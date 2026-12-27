# Docker 磁盘空间暴涨排查实战：悬空镜像、构建缓存与定时清理

> 周五晚上十点，测试与预发集群接连报错：`no space left on device`。值班同事慌忙登机清理了十几个停止的容器，结果 `df -h` 一看，根目录可用空间只挤出了 300MB，新版本镜像依然拉不下来。
>
> 这是我在运维中见过最典型的「伪清理」现场。Docker 的磁盘占用远不止你看到的容器和镜像列表，真正吃掉上百 GB 空间的，往往藏在 BuildKit 构建缓存、共享层引用、失控日志以及未关闭句柄里。这篇文章把一次 200GB 磁盘打满的完整排查路径、原理差异与安全定时清理方案全部拆解给你。

## 一、半夜宿主机磁盘打满的故障复盘

### 1.1 发布失败牵出磁盘告警

去年下半年，我们一台承载 CI 构建与预发部署的宿主机（数据盘 200GB）在周五发版期间突然挂起。Jenkins 流水线连续三次在 `docker build` 阶段中断，报错都是熟悉的 `write ...: no space left on device`。

值班同学第一时间敲了 `docker ps -a`，删掉一批已经退出多天的调试容器，又用 `docker rmi` 移除了几个旧标签镜像。没想到再看磁盘使用率，依然卡在 **99%**（剩余不到 1.2GB），紧接着连宿主机上的 MySQL 测试容器也因无法写入 binlog 崩溃退出。

### 1.2 常规命令为何对不上账

接手后我分别跑了 `df -h`、`docker images` 和 `docker ps -s`，发现一个让人困惑的差值：`docker images` 显示所有镜像逻辑体积加起来才 38GB，运行中的容器可写层加起来不到 4GB，但 `/var/lib/docker` 目录却实打实地占掉了 **186GB**。

那失踪的 **144GB** 去哪了？很多人卡在这一步就会手抖，甚至想直接重装 Docker 或手动 `rm -rf /var/lib/docker/overlay2`——千万别这么干，一旦暴力删除底层目录，镜像数据库索引会彻底损坏，连正在运行的容器都会跟着异常。

## 二、快速定位磁盘空间大户的排查路径

### 2.1 一条命令看清全局占用

排查 Docker 磁盘暴涨的第一步，永远不要直接进目录盲翻，而是先用官方内置的 `docker system df -v` 把四大块空间（镜像、容器、本地卷、构建缓存）一次性拉出来对账。

```bash
# 1. 先看宿主机挂载点与 inode 是否打满
df -h / /var/lib/docker
df -i / /var/lib/docker

# 2. 查看 Docker 四大类对象的真实空间与可回收量
docker system df
docker system df -v | head -n 60

# 3. 逐层定位 /var/lib/docker 下的大目录
du -sh /var/lib/docker/* 2>/dev/null | sort -hr
du -sh /var/lib/docker/containers/* 2>/dev/null | sort -hr | head -n 10
```

这里顺带提一句，`df -i` 同样不能漏掉。有时磁盘容量还剩 40GB，但因为某个程序往挂载卷里写了上百万个零字节临时文件，把 `inode` 耗尽了，Linux 同样会报 `no space left on device`。

### 2.2 深入数据目录逐层定位

跑完上述命令后，我那台 200GB 宿主机的真相瞬间水落石出，真实账单如下：

```text
=== 故障宿主机 /var/lib/docker (186G) 明细 ===
TYPE            TOTAL   ACTIVE   SIZE      RECLAIMABLE
Images          94      12       38.4GB    29.1GB (75%)
Containers      19      12       3.2GB     0.8GB  (25%)
Local Volumes   41      9        26.7GB    19.4GB (72%)
Build Cache     1824    0        89.3GB    89.3GB (100%)

--- 非 docker system df 统计的隐藏占用 ---
/var/lib/docker/containers/*/*-json.log  : 28.4GB
```

看懂了这张账单，逻辑就完全清楚了：整整 **89.3GB** 是无人清理的 BuildKit 构建缓存，**28.4GB** 是没配轮转的容器标准输出日志，还有 **19.4GB** 是遗留的匿名本地卷。把整个排查流程沉淀下来，就是下面这张排查树。

```mermaid
flowchart TD
    A["报错 no space left on device"] --> B{"df -h 与 df -i 检查"}
    B -->|"inode 耗尽"| C["定位海量小文件目录并归档清理"]
    B -->|"空间耗尽"| D["运行 docker system df -v"]
    D --> E["Build Cache 异常大 → builder prune"]
    D --> F["Images/Containers 大 → 核对悬空与未用"]
    D --> G["Local Volumes 大 → 先备份再清理孤儿卷"]
    D --> H["总数仍对不上 → 查 containers 日志与 lsof deleted"]
```

为了方便日常值班时快速判断哪些目录能动、哪些绝对不能手删，我整理了 `/var/lib/docker` 下各核心子目录的特征与风险表。

| 目录路径 | 存放内容 | 典型膨胀原因 | 能否手动 `rm` | 正确回收方式 |
| --- | --- | --- | --- | --- |
| `overlay2/` | 镜像层与容器可写层 | 悬空镜像、容器内写大文件 | 严禁手动删 | `image/container prune` |
| `buildkit/` | BuildKit 构建缓存与元数据 | CI 反复构建无 GC 限额 | 严禁手动删 | `docker builder prune` |
| `containers/` | 容器配置与 `json.log` 日志 | 未配置 `max-size` 轮转 | 禁止删目录，可 `truncate` | 配置日志轮转策略 |
| `volumes/` | 具名卷与匿名卷数据 | `docker run` 忘加 `--rm` | 严禁直接删 | 确认无业务后 `volume prune` |
| `tmp/` | 下载解压中转临时文件 | 拉镜像意外中断残留 | 确认无拉取后可审 | 重启 daemon 自动清理 |
| `image/` | 镜像层关系与元数据索引 | 通常很小（数十 MB） | 严禁手动删 | 随镜像管理自动维护 |

## 三、悬空镜像与分层存储回收原理

### 3.1 悬空镜像与无用镜像区别

很多人执行 `docker image prune` 后抱怨「只释放了几百兆」，其实是因为没搞清**悬空镜像（dangling）**和**未被引用镜像（unused）**的区别。

悬空镜像是指那些在 `docker images` 中仓库名和标签都显示为 `<none>:<none>` 的镜像。它通常是你反复用同一个标签（比如 `app:latest`）构建或拉取新版本时，旧版本失去了标签指针而被「挤下来」的孤儿。

这类镜像在持续集成环境中产生得最快，尤其是流水线每次发布都固定往同一个标签推送时。虽然它们没有名字，却仍然完整占据着历史差异层的磁盘空间，必须依靠定期清理策略才能顺利回收。

而「未被引用镜像」范围大得多：它包含所有虽然有正常标签（比如 `app:v1.2.3`、`python:3.10-slim`），但当前没有任何容器（包括已停止容器）引用它的镜像。日常清理默认只动悬空镜像，加了 `-a` 参数才会动所有未引用镜像。

### 3.2 共享层导致删不掉容量

理解 Docker 存储的另一个关键是 **Overlay2 分层共享机制**。假设你本地有 10 个微服务的镜像，它们都基于 `ubuntu:22.04`（约 78MB）构建，那么底层那 78MB 在磁盘上其实只存了一物理份，被 10 个镜像共同指向。

因此，当你删掉其中 9 个旧镜像时，释放的空间只包含各自顶层的业务代码差异层；直到最后一个依赖该基础层的镜像和容器也被移除，底层的物理空间才会真正归还给操作系统。

| 对象类型 | `docker images` 显示特征 | 默认 `prune` 是否删除 | 加 `-a` 是否删除 | 物理空间释放条件 |
| --- | --- | --- | --- | --- |
| 悬空镜像 | `<none>:<none>` | 是 | 是 | 无其他镜像/容器共享其层 |
| 已停容器关联旧镜像 | 有正常标签或 `<none>` | 否 | 否 | 需先删除对应已停容器 |
| 历史版本无容器镜像 | 有标签如 `app:v1.0.2` | 否 | 是 | 无活跃容器及子层依赖 |
| 共享基础镜像 | `alpine`、`python:3.11` | 否 | 若无容器引用则删 | 引用计数降为 0 时释放 |

还要注意一个细节：哪怕镜像层已经删除，只要你曾经用 `docker save` 或旧版构建工具导出过 tar 包留在宿主机的 `/tmp` 或构建工作区里，那些体积不会出现在 `docker system df` 的统计中，必须配合 `du -sh /*` 一起查。

## 四、构建缓存暴涨的成因与限额配置

### 4.1 缓存膨胀的三大典型写法

回到前面那台机器，占了 **89.3GB** 的头号杀手就是 BuildKit 构建缓存。从 Docker 18.09 开始，启用 BuildKit 后默认不会自动回收历史构建缓存，只要 CI 每天跑几十次构建、拉新依赖、编新产物，缓存就会像滚雪球一样无限膨胀。

很多团队直到宿主机报警，才发现自己一直把「构建速度快」建立在无上限吞噬磁盘空间的基础上。更麻烦的是，旧版 `docker rmi` 和 `docker image prune` 对构建缓存完全无能为力，必须专门调用 `builder prune` 或配置守护进程回收规则。

日常研发里最容易把构建缓存撑爆的写法有三种：第一是把 `COPY . .` 写在 `pip install` 或 `npm install` 前面，随便改一行注释就导致整个依赖安装层失效重建；第二是在 `RUN` 命令里下载了大体积安装包却没有在同一层删除；第三是多阶段构建虽然让最终镜像变小了，但中间构建阶段的缓存依然静静躺在 `buildkit/` 目录里。

下面给出一段典型的反例与优化写法对比，既能把构建缓存增量压低一半以上，也能加快 CI 打包速度。

```dockerfile
# 反例：改任意代码都触发全量重装，且缓存堆积 apt 索引
FROM python:3.11-slim
COPY . /app
RUN apt-get update && apt-get install -y gcc libpq-dev
RUN pip install -r /app/requirements.txt

# 优化：先拷依赖文件 + 使用 cache mount + 清理索引
FROM python:3.11-slim AS builder
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/install -r requirements.txt

FROM python:3.11-slim
COPY --from=builder /install /usr/local
COPY src/ /app/src/
```

使用 `--mount=type=cache` 时虽然能大幅复用包下载缓存，但也要留意定期用 `docker builder prune --filter "until=168h"` 限制年龄，否则长期累积的缓存包依然会吃掉不少磁盘。

### 4.2 守护进程 gc 回收策略

最治本的做法不是天天跑脚本删缓存，而是直接在 Docker 守护进程的 `/etc/docker/daemon.json` 里打开 BuildKit 自动垃圾回收（GC）策略，同时顺手把容器日志轮转一次配齐。

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3"
  },
  "builder": {
    "gc": {
      "enabled": true,
      "defaultKeepStorage": "20GB",
      "policy": [
        { "keepStorage": "10GB", "filter": ["unused-for=168h"] },
        { "keepStorage": "30GB", "all": true }
      ]
    }
  }
}
```

这套配置非常稳妥：单容器日志封顶 `50MB × 3 = 150MB`，再也不会写出几十 GB 的超级日志文件；BuildKit 缓存超过 7 天未使用的部分最多保留 10GB，总缓存硬上限锁死在 30GB。修改完之后记得先验证 JSON 语法正确（`jq . /etc/docker/daemon.json`），再在维护窗口执行 `systemctl restart docker`（注：`log-opts` 只对新建容器生效，已有容器需要重建）。

## 五、容器日志与匿名卷隐蔽膨胀分析

### 5.1 容器日志轮转缺失的后果

在我们的 200GB 案例里，另一个隐蔽大户是 `/var/lib/docker/containers/` 下那 **28.4GB** 的 `json.log`。Docker 默认的 `json-file` 日志驱动压根没有大小上限，只要某个业务容器开了 `DEBUG` 级别或者陷入死循环疯狂打异常堆栈，一晚上就能写出几十 GB 日志把根分区打爆。

紧急止血时，**千万不要直接 `rm` 正在写入的 `*-json.log` 文件**。因为容器进程还持有该文件描述符，文件删了名字但空间不会释放；正确的做法是先查出 Top 10 大日志，确认无需保留历史排查信息后，用截断命令 `truncate -s 0` 原地清空。

### 5.2 匿名卷与已删文件句柄

还有一种更刁钻的「幽灵占用」：你明明 `df -h` 看到用了 98%，但用 `du -sh` 怎么统计都只加出 100GB。这十有八九是某个运行中的进程删除了一个大文件，却没有关闭文件句柄，导致内核不敢真正释放磁盘块。

此外，数据库、Redis 或自建脚本在启动容器时如果忘记命名卷（或者测试脚本反复 `docker run` 没加 `--rm`），会在 `volumes/` 下留下一堆 64 位哈希命名的匿名卷。下面这组命令可以一键揪出超大日志文件、孤儿句柄和异常体积的匿名卷。

```bash
# 1. 查找大于 500MB 的容器 json 日志
find /var/lib/docker/containers/ -name "*-json.log" -size +500M -exec ls -lh {} +

# 2. 应急原地清空单个超大日志（勿用 rm！）
# truncate -s 0 /var/lib/docker/containers/<cid>/<cid>-json.log

# 3. 排查被删除但仍被进程占用的“幽灵文件”
lsof +L1 2>/dev/null | awk 'NR==1 || $7 > 104857600' | head -n 20

# 4. 查看未挂载的悬空卷清单（清理前必须人工确认）
docker volume ls -f dangling=true | head -n 20
```

在生产环境里，对于 `lsof +L1` 查出来的幽灵文件，通常只需要平滑重启对应容器或给进程发重载信号（如 Nginx 的 `reload`），空间就会在几秒内瞬间归还。

如果排查后发现确有大量匿名卷，切忌直接按名称猜用途。建议先通过 `docker volume inspect` 查出挂载路径和创建时间，再配合 `du -sh` 确认目录体积与最新修改时间，最后与相关业务负责人核对无误后，才逐个执行删除操作并做好必要备份。

## 六、不同清理命令的风险与边界对比

### 6.1 四类清理命令横向对比

到了动手清理阶段，最忌讳无脑敲一条 `docker system prune -a --volumes -f`。这条命令在研发笔记本上很爽，在生产节点上却极易引发灾难——它可能顺手把你刚停机维护但里面存着数据的数据库匿名卷永久抹掉，或者把所有回滚用的历史镜像清空。

我把日常最常用的四类清理命令及其杀伤力整理成下表，清理前务必先确认自己处在哪个风险等级。

| 命令 | 清理对象范围 | 是否动数据卷 | 生产可用性 | 推荐附加参数 |
| --- | --- | --- | --- | --- |
| `docker container prune` | 所有已停止的容器 | 否 | 谨慎（防误删现场容器） | `--filter "until=72h"` |
| `docker image prune` | 仅 `<none>` 悬空镜像 | 否 | 安全 | `--filter "until=24h"` |
| `docker image prune -a` | 所有无容器引用的镜像 | 否 | 低峰可用（保留回滚版） | `--filter "until=168h"` |
| `docker builder prune` | BuildKit 构建缓存 | 否 | 安全 | `--keep-storage 20GB` |
| `docker volume prune` | 未被任何容器挂载的卷 | **是（不可逆）** | **高危，禁止盲跑自动** | 仅手工核对后执行 |

### 6.2 业务高峰期的清理禁忌

除了选错命令，清理的**时机**同样决定安危。我有过一次教训：在晚高峰流量 80% 的节点上批量删掉了几十个 GB 的旧镜像与构建缓存，结果 Overlay2/ext4 集中释放 inode 与元数据触发了短暂的 IO wait 飙升（从 2% 冲到 45%），导致同一台宿主机上对外服务的 API 容器出现了一波 1.5 秒以上的长尾抖动。

因此，清理工作必须遵守三条铁律：第一，**永远不自动执行 `volume prune`**，数据卷一旦误删没有回收站；第二，清理镜像尽量加上 `--filter "until=168h"`（保留 7 天内镜像），确保线上紧急回滚时不必重新跨公网拉取；第三，批量清理统一放在凌晨业务低峰期执行，并加上并发锁避免多个任务同时踩踏 IO。

## 七、安全自动清理与容量告警落地

### 7.1 定时清理脚本与锁保护

搞定应急恢复后，不能指望每次都靠人半夜爬起来救火。我在所有构建机和部署节点上都部署了一套幂等、安全、带 `flock` 排他锁的定时清理脚本，通过 `systemd timer` 或 `cron` 每天凌晨 03:30 自动跑一次。

注意脚本里刻意避开了 `volume prune`，并且对不同对象设置了差异化保留时间窗口，把日志完整写进 `/var/log/docker-clean.log` 方便审计。

```bash
#!/usr/bin/env bash
set -euo pipefail
LOCK=/var/run/docker-safe-clean.lock
exec 9>"$LOCK"
flock -n 9 || { echo "already running, exit"; exit 0; }

echo "=== $(date '+%F %T') start ==="
# 1. 清理停止超过 72 小时的临时容器（跳过带 keep=true 标签）
docker container prune -f --filter "until=72h" --filter "label!=keep=true"
# 2. 清理悬空镜像与超过 14 天未使用的旧镜像
docker image prune -f --filter "until=24h"
docker image prune -a -f --filter "until=336h" --filter "label!=keep=true"
# 3. BuildKit 缓存保留最近 20GB
docker builder prune -f --keep-storage 20GB --filter "until=168h"
# 注意：绝不在此自动清理 volume！
df -h /var/lib/docker | tail -n 1
```

如果有些宿主机上跑着定期压测任务或需要保留某份排查现场，只要在启动时加上 `--label keep=true`，就能优雅地避开凌晨自动清理，不需要临时停掉定时任务。

另外建议把清理脚本本身也纳入配置管理工具（比如 Ansible 或镜像初始化脚本）统一分发，避免每台构建机的保留天数、锁路径和日志位置各不相同。每次脚本执行完毕后，记得保留前后剩余空间差异记录，方便月底复盘容量趋势并决定是否需要给数据盘提前扩容。

### 7.2 节点级监控与告警阈值

光靠被动定时清理还不够，万一某个服务白天突发异常打日志，撑不到凌晨三点半就会再次爆盘。因此必须在 Prometheus + Alertmanager 里配好分层水位告警，把被动救火变成提前介入。

下面是我现在通用的两级节点磁盘告警规则（同时覆盖空间与 inode），结合自动清理策略效果非常稳定。

```yaml
groups:
  - name: docker-node-disk
    rules:
      - alert: NodeDiskUsageWarning
        expr: (1 - node_filesystem_avail_bytes{mountpoint=~"/|/var/lib/docker"}
               / node_filesystem_size_bytes{mountpoint=~"/|/var/lib/docker"}) > 0.75
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "节点 {{ $labels.instance }} 磁盘使用率超过 75%"
      - alert: NodeInodeUsageCritical
        expr: (1 - node_filesystem_files_free{mountpoint=~"/|/var/lib/docker"}
               / node_filesystem_files{mountpoint=~"/|/var/lib/docker"}) > 0.85
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "节点 {{ $labels.instance }} inode 耗尽风险超过 85%"
```

配套的响应策略我也整理成下面这张简洁的矩阵表，团队里任何人接到告警都能照着 SOP 推进，不用现场拍脑袋。

| 水位阈值 | 告警级别 | 触发动作 | 预期处理时限 |
| --- | --- | --- | --- |
| 磁盘 ≥ 75% | Warning | 企业微信通知值班人，观察是否为 CI 高峰期 | 工作时间 4 小时内 |
| 磁盘 ≥ 85% | Critical | 触发排查并手动执行安全 `image/builder prune` | 立即响应（15 分钟） |
| 磁盘 ≥ 92% | Emergency | 暂停该节点新发布任务，查大日志与 `lsof +L1` | 立即止血 |
| inode ≥ 85% | Critical | 排查海量小文件目录与异常临时缓存 | 立即响应 |

那台 200GB 的故障宿主机在执行完上述治理方案后，清理效果立竿见影，并且连续观察了一个月都没有再发生磁盘越界。以下是真实治理前后的对比记录。

```text
=== 治理前后空间与 CI 构建耗时对比 ===
项目                      治理前       治理后       变化
/var/lib/docker 总占用    186.0 GB     44.2 GB     -141.8 GB (-76%)
BuildKit 构建缓存          89.3 GB     18.6 GB     -70.7 GB
容器 json.log 日志总量     28.4 GB      0.9 GB     -27.5 GB
日常盘水位稳态              78%~99%     28%~42%    稳定可控
常规微服务镜像构建 P50       54 s        41 s      更快（层复用更干净）
```

## 八、六个高频坑与上线前检查清单

### 8.1 生产六个高频坑总结

整理排查记录时，我发现大家在清理 Docker 磁盘时经常重复踩下面六个坑，轻则白忙活一场，重则直接删掉生产数据。

| 序号 | 高频坑描述 | 真实后果 | 正确规避姿势 |
| --- | --- | --- | --- |
| 1 | 手动 `rm -rf /var/lib/docker/overlay2` | 损坏镜像索引库，宿主机 Docker 彻底瘫痪 | 只能通过 `docker * prune` 接口回收 |
| 2 | 定时任务盲跑 `system prune --volumes` | 误删未挂载的数据库或业务匿名卷，数据归零 | 自动脚本严禁带 `--volumes` |
| 3 | 直接 `rm` 正在写入的 `*-json.log` | 句柄未释放，磁盘空间依然满载不下降 | 使用 `truncate -s 0` 原地截断 |
| 4 | 只看 `df -h` 忘了查 `df -i` | inode 耗尽同样报空间不足，排查走弯路 | 容量与 inode 必须同步检查和告警 |
| 5 | 配置 `daemon.json` 后忘记重建旧容器 | 仅新容器享受日志轮转，老容器继续疯长 | 按批次滚动重建历史长周期容器 |
| 6 | 不加 `until` 过滤器清空所有历史镜像 | 紧急故障回滚时无本地镜像可用，拉取耗时久 | 至少保留 7～14 天历史镜像与 `keep=true` 标签 |

### 8.2 上线前检查清单

新机器接入构建或部署集群之前，建议对照下面 8 项做一次初始化基线检查，能把 90% 的磁盘暴涨事故提前挡在门外。

| 序号 | 检查项 | 验收标准 | 是否通过 |
| --- | --- | --- | --- |
| 1 | 独立数据盘挂载 | `/var/lib/docker` 已挂载独立盘，不与 `/` 混用 | [ ] |
| 2 | 日志轮转配置 | `daemon.json` 已配 `max-size: 50m`、`max-file: 3` | [ ] |
| 3 | BuildKit 自动 GC | 已开启 `builder.gc` 并设置 `defaultKeepStorage` | [ ] |
| 4 | 定时安全清理任务 | 已部署带 `flock` 的低峰清理脚本且不含 `volume` | [ ] |
| 5 | 重要容器保护标签 | 需保留现场或慢启动容器已打 `keep=true` 标签 | [ ] |
| 6 | 空间与 inode 告警 | 75%/85% 水位告警及 inode 告警已配置生效 | [ ] |
| 7 | Dockerfile 缓存优化 | 依赖安装层与源码层分离，APT 清理同层完成 | [ ] |
| 8 | 应急手册验证 | 值班同学已熟悉 `system df -v`、`lsof +L1` 与 `truncate` | [ ] |

运维里的磁盘打满看似都是小问题，但一旦发生在周五夜里，它往往能精准引爆连锁故障。花半小时把日志轮转、BuildKit GC、安全定时脚本和水位告警配齐，就能让宿主机安安静静跑上好几年。
