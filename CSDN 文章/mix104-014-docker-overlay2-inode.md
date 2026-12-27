# Docker 存储驱动深度实战：Overlay2 写时复制与 inode 耗尽排查

> 上周五凌晨两点，值班群突然炸出一条诡异报警：某台生产宿主机上运行的十几个微服务容器全部报 `No space left on device`，可我登上去敲下 `df -h`，发现 `/var/lib/docker` 还有 180GB 空闲，磁盘使用率才 42%。直到我顺手补了一条 `df -i`，才看到那个刺眼的 `100%`——几百万个隐藏在 Overlay2 可写层里的碎文件把 inode 表彻底啃光了。这篇实战记录从底层目录原理、五步精准定位、零中断清理到配额改造，完整复盘一次 Overlay2 排查与治理全流程。

## 一、半夜告警实录：磁盘还有一半却无法写

面对“磁盘还空着却写不进去”的假象，新手运维第一反应往往是怀疑内核故障或者磁盘变只读，甚至直接重启节点。事实上在容器集群里，九成以上的同类报警都指向同一件事：`inode` 耗尽，或者进程持有了已删除大文件的句柄导致空间不一致。

### 1.1 现场症状与误判时间线

那天最早抛出异常的是网关容器，Nginx 尝试写入临时请求体失败并返回 502。紧接着 Java 服务无法滚动打印新日志、Kubernetes Kubelet 报 `DiskPressure` 驱逐 Pod，连在宿主机上按 `Tab` 键做路径补全都开始报错，提示无法创建 `/tmp` 临时文件。

值班同学最初只看了 `df -h` 看到可用空间高达 180GB，误以为是云盘挂载抖动，试着重启了两个故障容器。结果容器不仅没起来，还因为 Docker 守护进程无法在 `overlay2` 下新建层元数据，彻底卡死在 `Created` 状态。

### 1.2 inode耗尽的连锁故障

在 Linux 文件系统（ext4/XFS 等）里，每个文件或目录无论大小哪怕只有 10 字节，都要占用一个 `inode` 节点记录权限、属主和数据块指针。一旦 `inode` 池归零，哪怕硬盘上还躺着几百 GB 的空数据块，系统也无法再创建哪怕一个空文件、一个硬链接或一个 Socket 句柄。

更雪上加霜的是，`Overlay2` 的每一次写时复制（Copy-Up）或创建删除标记（whiteout）同样要消耗新 `inode`。这意味着当 `inode` 触及 100% 时，甚至连 `rm` 某些依赖临时文件的运维命令都会异常中断，排查窗口会变得极其逼仄。

## 二、原理：Overlay2分层与挂载机制

不搞清楚 `Overlay2` 的目录结构，直接冲进 `/var/lib/docker/overlay2` 里瞎删东西，十次里有九次会把线上容器直接删瘫。先用两分钟把它的联合挂载模型理顺，后面的清理才敢下手。

```mermaid
flowchart TB
    M["merged 视图 (容器内看到的统一根目录)"]
    U["upperdir / diff (容器可写层: 增量修改与 whiteout)"]
    W["work 工作目录 (原子 rename 与 Copy-Up 中转)"]
    L3["lowerdir 顶层 (镜像层 N, 只读)"]
    L2["lowerdir 中间层 (基础依赖层, 只读)"]
    L1["lowerdir 底层 (OS 基础镜像, 只读)"]
    M --> U
    M --> W
    M --> L3
    L3 --> L2
    L2 --> L1
```

### 2.1 只读层与读写层映射关系

Docker 早期用过 `aufs`、`devicemapper`，如今生产环境几乎清一色切到了 `overlay2`。在主流存储驱动里，它兼顾了页缓存共享、层数上限和内核原生维护性，是目前综合代价最低的方案。

| 存储驱动 | 内核原生支持 | 页缓存共享 | 层数/性能特征 | 当前生产建议 |
| :--- | :--- | :--- | :--- | :--- |
| `overlay2` | Linux `>= 4.0` 原生 | 支持（极省内存） | 最高支持 128 层，读写接近原生 | **默认首选**，配合 XFS `ftype=1` |
| `devicemapper` | 已逐步弃用 | 不共享 | 块级虚拟化，thin pool 易满 | 仅存量 CentOS 7 历史环境 |
| `btrfs` | 原生支持 | 写时复制共享 | 快照强但碎片与内存开销偏大 | 特定快照备份场景慎用 |
| `zfs` | 需独立模块 | 支持 | 校验强、吃内存，配置门槛高 | 非通用容器集群不建议强上 |

在磁盘布局上，镜像每一层都在 `/var/lib/docker/overlay2/<id>/diff` 里保持**只读**，多个同源容器共享完全相同的 `lowerdir` 物理文件与 Linux Page Cache。而每个运行中的容器只额外分到一个专属读写层，存放它启动后改写或新增的数据。

```text
/var/lib/docker/overlay2/
├── l/                          # 短符号链接目录（规避 mount 参数长度限制）
├── 9a8f12c.../                 # 只读镜像层（共享）
│   ├── diff/                   # 该镜像层的实际文件
│   └── link                    # 指向 l/ 下短 ID 的映射名
└── 4d31e7b.../                 # 容器读写层（随容器生命周期）
    ├── diff/                   # 容器内新增/修改文件 + whiteout 删除标记
    ├── lower                   # 列出依赖的所有只读层短 ID
    ├── merged/                 # 联合挂载点（容器视角的 /）
    └── work/                   # 内核 OverlayFS 内部原子操作工作区
```

### 2.2 写时复制与删除标记机制

当容器里某个进程只是**读**一个来自镜像层的文件时，OverlayFS 直接透传到 `lowerdir`，零拷贝且极快。但只要进程尝试**写**这个文件哪怕只改 1 个字节（例如给只读层里的 500MB 配置或日志文件追加一行），内核就会触发 **Copy-Up（写时复制）**：把整个文件从 `lowerdir` 完整拷贝到 `upperdir/diff` 里，再在拷贝副本上完成修改。

删除操作同理：因为 `lowerdir` 只读不能真删，容器内执行 `rm` 实际上是在 `upperdir/diff` 相同相对路径下创建一个主从设备号为 `0/0` 的字符设备文件，也就是 **whiteout** 标记。下面把这几类核心目录和标记的作用归纳一下：

| 目录 / 标记 | 读写属性 | 核心职责与常见误区 |
| :--- | :--- | :--- |
| `lowerdir` | 只读 | 镜像各层物理内容，多容器共享，绝不能手动改删 |
| `upperdir` (`diff`) | 读写 | 容器全部增量变更落盘点，无 Volume 的大文件与碎文件全在这里 |
| `workdir` (`work`) | 内核专用 | 执行原子操作和 Copy-Up 中转，必须与 `upperdir` 处在同一文件系统 |
| `merged` | 统一视图 | 联合挂载后呈现给容器的 `/`；**在这里统计容量会重复计入只读层** |
| `0/0` whiteout 文件 | 标记节点 | 屏蔽下层同名文件实现“删除”，本身同样会消耗 1 个 `inode` |

特别提醒上面加粗的那句话：如果你用 `du -sh` 或 `find` 扫磁盘时不小心同时扫了 `merged` 和 `diff`，不仅会把镜像共享层重复统计一遍，还会得出远大于实际盘容量的虚假数字。精确查增量，永远盯住各容器的 `diff` 目录。

## 三、元凶：inode碎文件与孤儿目录

结合我们过去两年处理的十几次容器节点 `inode` 告急事件，真正把节点打爆的往往不是某个 100GB 的大压缩包，而是下面这三类“蚂蚁搬家式”的碎文件制造机。

### 3.1 日志轮转失控与缓存堆积

最常见的罪魁祸首排第一：PHP/Python/Node 应用在容器内没有挂载 Volume，把 Session 文件、模板编译缓存、或者未压缩的按请求切片日志直接写进 `/tmp` 或 `/app/cache`。某个定时任务忘了配清理脚本，一天攒 15 万个 2KB 的小文件，总容量才 300MB，但两周就把 200 万个 `inode` 啃得干干净净。

另一个隐蔽来源是业务自己写的 `logger` 配合异常重试：某下游接口挂掉后，微服务每秒产生 300 条带独立 UUID 的 dump 快照文件。`df -h` 看着波澜不惊，几个小时就能把整台宿主机拖进瘫痪。

### 3.2 镜像层残留与匿名卷泄漏

CI/CD 构建机和频繁滚动发布的节点，极易在 `/var/lib/docker/overlay2` 里堆积大量不再被任何运行容器引用的悬挂镜像层（dangling layers）和构建缓存（BuildKit cache）。很多老项目 `Dockerfile` 里写死了 `VOLUME ["/data"]`，每次销毁重建容器时如果忘了带 `-v` 参数，就会留下大量孤儿匿名卷，悄悄吃掉几十万个 `inode`。

### 3.3 硬链接与软链接消耗差异

顺带厘清一个常见误区：硬链接和软链接消耗 `inode` 的方式不同。**硬链接**共享原文件的 `inode`，创建多少个都不会额外消耗 `inode`；但**软链接（symlink）**本身是一个独立文件，每一个都会吃掉 1 个 `inode`。Overlay2 的 `l/` 目录为了缩短挂载命令长度，会给每一层镜像建一个短软链接，当宿主机存在成千上万层构建缓存时，这部分开销也不容忽视。

## 四、精准定位SOP：五步锁定吞噬元凶进程

遇到 `No space left on device` 报警时，切忌慌乱重启 Docker 服务或直接执行 `docker system prune -a --volumes`（万一误删正在使用的停止态数据容器就追悔莫及）。我们沉淀了一套稳定可在 3 分钟内精准定位的五步 SOP。

### 4.1 快速确认容器与挂载点

第一步先确认到底是“数据块满了”还是“inode 满了”，同时检查挂载文件系统是否支持 `ftype=1` 和 `pquota`（为后续加配额留依据）。

```bash
# 1. 同时核查块空间与 inode 使用率（重点看 /var/lib/docker 分区）
df -hT /var/lib/docker
df -ih /var/lib/docker

# 2. 查看 Docker 汇总开销（镜像 / 容器 / 卷 / 构建缓存）
docker system df -v | head -n 40

# 3. 检查 XFS 是否开启 d_type（ftype=1 为 overlay2 硬性前提）
xfs_info /var/lib/docker 2>/dev/null | grep -E "ftype|inode"
```

如果 `df -ih` 的 `IUse%` 已经达到 95%～100%，立刻转入第二步锁定目录；如果 `df -h` 和 `df -ih` 都没满，那多半是 `overlay2` 单容器配额打满或磁盘只读，需要看 `dmesg -T` 有无文件系统报错。

### 4.2 逐层扫描小文件热点路径

在 `inode` 接近耗尽的机器上，尽量别用 `find | sort` 把全部文件名吐到临时文件里（`/tmp` 写不了会失败），而是直接用内存管道汇总或按目录层级逐级下钻。下面这段命令能在几十秒内把吞噬最多 `inode` 的 Top 15 容器读写层揪出来：

```bash
# 1. 统计 overlay2 各层 diff 目录的文件总数 Top 15（避开 merged 防重复计数）
for d in /var/lib/docker/overlay2/*/diff; do
  [ -d "$d" ] || continue
  cnt=$(find "$d" -xdev -printf '.' | wc -c)
  echo "$cnt $d"
done | sort -nr | head -n 15

# 2. 根据上面拿到的热点层 ID 反查所属容器名称
LAYER_ID="4d31e7b89c..."
docker ps -a --format '{{.ID}} {{.Names}}' | while read cid name; do
  docker inspect -f '{{.GraphDriver.Data.UpperDir}}' "$cid" 2>/dev/null \
    | grep -q "$LAYER_ID" && echo "HIT: $cid $name"
done
```

找到具体容器名 `HIT: ...` 后，直接进它的 `UpperDir/diff` 子目录再执行一轮按深度 2 的计数汇总，立刻就能看到是不是 `/tmp`、`/var/cache` 还是某个业务 `dump` 目录在狂产小文件。

### 4.3 反查已删未释放文件句柄

有时候 `df -h` 显示占满了，`du -sh` 统计却少了一大半，这通常不是 `inode` 而是经典幽灵文件：进程打开着日志文件写入，运维直接 `rm` 掉了路径，内核因为引用计数不为 0 不会真正释放空间。同时也要检查容器的 json-file 标准输出日志是不是膨胀失控：

```bash
# 1. 排查已被 rm 但仍被进程持有的大文件句柄
lsof +L1 2>/dev/null | awk 'NR==1 || $7 > 104857600' | sort -k7 -nr | head -n 15

# 2. 检查容器 stdout 日志体积 Top 10
du -sh /var/lib/docker/containers/*/*-json.log 2>/dev/null | sort -hr | head -n 10

# 3. 检查 overlay2 之外是否有孤儿卷堆积
docker volume ls -qf dangling=true | wc -l
```

这三行命令组合下来，无论是 `inode` 爆炸、日志狂飙还是幽灵句柄，基本都能在 3 分钟之内把问题钉死到具体的容器 ID、目录路径和 PID。

## 五、在线应急止血：安全清理与空间零中断

找到元凶后，应急期唯一的目标是**不重启业务、不误删数据、先把 `inode` 或空间降回 80% 以下安全水位**。不同的清理动作风险差异巨大，动手前一定对照清楚。

### 5.1 严禁直接删除的三类文件

在慌乱的凌晨值班现场，下面三类动作是绝对红线，哪怕再急也不能碰：

第一，严禁直接 `rm -rf /var/lib/docker/overlay2/<id>`。绕过 Docker 守护进程硬删底层目录，会让 `image` 元数据账目彻底损坏，后续拉起同镜像容器直接报错且极难修复。

第二，严禁在生产节点无条件执行 `rm` 正在写入的容器日志。一方面不会释放已占用的磁盘块，另一方面容易引发业务容器因写句柄异常而挂死；正确的在线截断方式是 `truncate -s 0`。

第三，严禁盲目运行 `docker system prune -a --volumes`。很多离线备份容器或状态数据卷平时处于 `Exited` 状态，这一条命令敲下去直接清库跑路。

### 5.2 分级回收与日志截断流程

推荐严格按“低风险 → 中风险 → 高风险”的顺序逐级释放空间，每做完一步就敲一次 `df -ih` 和 `df -h`，一旦回到 80% 以下立即收手，把根因修复留到白天变更窗口。

| 清理动作 | 风险等级 | 典型释放对象 | 对在线容器影响 | 推荐时机 |
| :--- | :--- | :--- | :--- | :--- |
| `truncate -s 0 <json.log>` | 低 | 失控的容器 stdout 日志 | 零中断，保留句柄 | 应急首选 |
| 删除容器 `diff/tmp` 过期碎片 | 低～中 | 未挂载卷的缓存/dump 小文件 | 仅清过期临时文件 | 确认目录无活跃写后 |
| `docker builder prune --filter until=168h` | 低 | 7 天前的 BuildKit 构建缓存 | 零影响，下次构建略慢 | 应急与定时巡检 |
| `docker image prune` | 低 | 无 tag 的悬挂镜像层 | 零影响 | 应急与定时巡检 |
| `docker volume prune` | 中～高 | 未挂载的匿名/孤儿卷 | **可能误删离线数据卷** | 必先人工核对列表 |

如果是上百万个小文件躺在某个热点目录里，直接 `rm -rf` 往往会卡死很久并飙高磁盘 I/O。此时更稳的做法是分批删除（例如 `find <target> -type f -mtime +3 -delete`），或者用 `ionice -c 3` 把删除 I/O 降到最低空闲优先级，避免抢占线上数据库和业务容器的读写带宽。

## 六、根因治理方案：文件系统与存储配额改造

应急止血只是喘口气，真正防止“半夜两点再响一次”必须靠制度和技术底座：选对文件系统、给每个容器套上存储与日志笼子、从 `Dockerfile` 源头把层做薄。

### 6.1 XFS与ext4选型参数对比

在新建容器宿主机时，如果允许自定义分区格式，我们现在统一选择 **XFS + `ftype=1` + `pquota` 挂载参数**。原因是 ext4 的 `inode` 总数在 `mkfs` 格式化时就基本写死（虽然可以选 `-N` 或 `bytes-per-inode` 调大，但上线后无法在线扩容），而 XFS 支持动态分配 `inode`，只要磁盘还有空间就不会出现“空着 180GB 却写不了文件”的荒诞场面。

| 对比维度 | XFS（推荐参数） | ext4（常见默认参数） | 运维取舍建议 |
| :--- | :--- | :--- | :--- |
| `inode` 分配机制 | 动态分配（默认占盘 25% 可调高） | 格式化时静态固定，不可在线扩 | 大量小文件容器首选 XFS |
| `d_type` 要求 | 必须 `ftype=1`（CentOS 7 早期默认 0） | 默认开启 `filetype` | 格式化务必校验 `xfs_info` |
| 单容器写层配额 | 支持 `overlay2.size`（需 `pquota`） | 不支持 `overlay2.size` 原生限额 | 多租户防单个容器打爆整机必选 XFS |
| 删百万碎文件性能 | 并发 B+ 树表现更稳 | 极易出现目录项锁抖动 | 构建机和日志密集节点优选 XFS |

如果历史存量宿主机已经是 ext4 暂时无法重装，那就务必在上线前用 `dumpe2fs` 核查 `Inode count` 和 `bytes-per-inode` 比例（常规默认 16384 字节一个 inode，小文件场景建议新建盘时改为 4096 字节一个 inode），同时更严格地限制日志和缓存落盘。

### 6.2 存储上限与日志轮转配置

所有新交付的 Docker 节点，必须在 `/etc/docker/daemon.json` 里固化三件套：**显式指定 `overlay2`、限制单个容器可写层大小（如 20GB）、配置 `json-file` 日志轮转上限**。注意 `storage-opts` 里的 `overlay2.size` 依赖宿主机文件系统以 `pquota` 参数挂载，配置前先验证生效。

```json
{
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true",
    "overlay2.size=20G"
  ],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3",
    "compress": "true"
  },
  "data-root": "/data/docker",
  "live-restore": true
}
```

校验 `ftype=1`、`pquota` 挂载参数和单容器配额是否真正生效，跑下面三条命令就能一眼确认：

```bash
# 1. 检查挂载选项是否含 prjquota / pquota
mount | grep /data/docker

# 2. 启动测试容器并查看其根目录容量上限是否显示 20G
docker run --rm --storage-opt size=2G alpine df -h /

# 3. 确认 daemon 实际生效驱动与 Backing Filesystem
docker info | grep -E "Storage Driver|Backing Filesystem|Supports d_type"
```

注意一定要看到 `Backing Filesystem: xfs` 且 `Supports d_type: true`，否则旧版内核或错误格式化选项会迫使 Docker 降级甚至无法正常使用 `whiteout` 特性。

### 6.3 构建阶段多阶段瘦身实践

别忘了源头控制：每一次不规范的 `Dockerfile` 编写都会把 `node_modules` 缓存、`apt` 索引包和编译中间碎文件固化进镜像层里。多阶段构建不仅让镜像缩小 70%，还能直接少带进几万个无用小文件。

```dockerfile
# 错误示范：单阶段保留源码、构建工具与海量 npm 缓存碎文件
# 正确示范：多阶段分离，运行镜像只复制最终产物
FROM node:20-alpine AS builder
WORKDIR /build
COPY package*.json ./
RUN npm ci --prefer-offline --no-audit --no-fund
COPY . .
RUN npm run build && npm prune --production

FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /build/dist ./dist
COPY --from=builder /build/node_modules ./node_modules
CMD ["node", "dist/main.js"]
```

如果是 Python 或 Go 服务同理，尽量把编译依赖锁在 builder 阶段，并在运行层加一条 `pip install --no-cache-dir` 或直接丢进 `distroless`/`scratch` 基础镜像。哪怕每个服务只省下 3 万个小文件，集群里有 500 个节点时就是 1,500 万个 `inode` 的实打实节省。

## 七、监控：预防inode二次打满策略

光靠一次性大扫除撑不过三个月，真正靠谱的容器运维必须把 `inode` 当成和 CPU、内存一样的一等公民来监控，而且要加上**趋势预测（`predict_linear`）**，在彻底打满前至少留出 4～6 小时的白天处置窗口。

### 7.1 核心指标采集与告警分层

在 Prometheus + Node Exporter 体系里，节点级 `inode` 使用率指标现成就有，直接补两条规则：一条看绝对水位，一条看未来 6 小时的耗尽趋势。

```yaml
groups:
  - name: docker_overlay2_inode_rules
    rules:
      - alert: NodeInodeUsageHigh
        expr: |
          (1 - node_filesystem_files_free{fstype!~"tmpfs|overlay"}
             / node_filesystem_files{fstype!~"tmpfs|overlay"}) * 100 > 75
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "宿主机 {{ $labels.instance }} inode 使用率超 75%"
      - alert: NodeInodeWillExhaustIn6h
        expr: |
          predict_linear(node_filesystem_files_free{fstype!~"tmpfs|overlay"}[2h], 6*3600) < 0
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "按近 2h 增速，{{ $labels.mountpoint }} inode 将在 6 小时内耗尽"
```

规则里特意排除了 `tmpfs` 和 `overlay` 伪挂载点，避免重复告警和误报。只要 `NodeInodeWillExhaustIn6h` 一响，哪怕当前使用率才 55%，也能提前发现“刚才发版的新服务正在疯狂吐碎文件”的异常趋势。

### 7.2 定时巡检与自动回收脚本

光报警不够，我们在每台宿主机上还挂了一段轻量的每日低峰巡检脚本：不自动删业务数据，只扫描各个运行中容器的 `UpperDir` 文件总数并上报前 5 名。一旦某个容器可写层单日新增超过 5 万个文件，立刻把负责人和目录名推到巡检日报里。

```python
import json, os, subprocess

def top_overlay_containers(limit: int = 5):
    out = subprocess.check_output(
        ["docker", "ps", "-q"], text=True
    ).splitlines()
    stats = []
    for cid in out:
        raw = subprocess.check_output(["docker", "inspect", cid], text=True)
        info = json.loads(raw)[0]
        upper = info["GraphDriver"]["Data"]["UpperDir"]
        cnt = sum(len(fs) for _, _, fs in os.walk(upper))
        stats.append((cnt, info["Name"].lstrip("/"), upper))
    stats.sort(reverse=True)
    return stats[:limit]

for cnt, name, path in top_overlay_containers():
    print(f"{cnt:>9d} files | {name:<28s} | {path}")
```

这段脚本只有二十来行，在普通节点上跑完只需 2～3 秒。当然如果遇到已经攒了几百万文件的异常容器，`os.walk` 会有短暂 CPU 开销，记得放在 `nice -n 19 ionice -c 3` 下以最低优先级运行，或者加一个 20 万文件的早停上限。

## 八、避坑与验收：六个高频坑与上线前清单

最后照例整理出我们实战踩过的六个高频坑，以及新容器宿主机交付或存储整改上线前的验收清单。对照打勾，基本可以告别半夜爬起来抢救 `No space left on device`。

### 8.1 六个高频踩坑复盘对照

| 序号 | 高频踩坑现象 | 根本原因 | 正确做法与预防手段 |
| :--- | :--- | :--- | :--- |
| 1 | 磁盘剩一半却无法写入 | 只看 `df -h` 漏看 `df -i` inode 耗尽 | 所有节点同时监控块空间与 `inode` 趋势 |
| 2 | 统计容量翻倍虚高 | 扫描 `/var/lib/docker/overlay2` 误入 `merged` | 仅统计各容器 `UpperDir/diff` 目录 |
| 3 | 硬删底层目录搞崩 Docker | 直接 `rm -rf overlay2/<id>` 破坏元数据 | 严禁绕过引擎删层，一律走 `prune`/规范清理 |
| 4 | 重启后 `overlay2` 降级 | XFS 格式化时未开启 `ftype=1` | 建盘前校验 `xfs_info` 确认 `ftype=1` |
| 5 | 误删生产历史数据卷 | 应急慌乱执行 `docker system prune -a --volumes` | 禁止无条件清卷，先核对 `dangling=true` 列表 |
| 6 | 容器日志写爆节点无上限 | 默认 `json-file` 未配 `max-size`/`max-file` | `daemon.json` 全局锁死 `100m × 3` 并压缩 |

### 8.2 上线前核查与回滚清单

| 检查维度 | 检查项 | 验收标准 / 量化阈值 | 负责人 |
| :--- | :--- | :--- | :--- |
| 文件系统 | 确认格式与关键标志位 | XFS 且 `ftype=1`、挂载含 `pquota` | 运维/SRE |
| 驱动与配额 | `daemon.json` 基线配置 | `overlay2` + 单容器上限 `20G` 实测生效 | 运维/SRE |
| 日志轮转 | `json-file` 滚动与压缩 | `max-size=100m`、`max-file=3`、`compress=true` | 运维/SRE |
| 镜像规范 | 多阶段构建与缓存清理 | 运行镜像无编译工具、无 `npm/pip` 缓存 | 开发/CI |
| 挂载分离 | 高频读写与缓存路径 | 日志、临时上传与导出目录均挂独立 Volume | 开发/SRE |
| 告警与巡检 | 水位与趋势告警验证 | `inode > 75%` 及 6h 预测告警联调触发成功 | 运维/值班 |

回头看那次凌晨两点的事故，本质上并不是 `Overlay2` 有多脆弱，而是我们对“空间”的理解还停留在单一的 GB 数字上。把 `inode` 监控补齐、把 `XFS ftype=1 + pquota` 固化成装机模板、再把容器可写层和日志轮转上限锁死，这三个动作成本不高，却能实打实帮团队省掉大半夜的紧急救火。
