# Docker overlay2 存储驱动原理解析：层级合并与 inode 耗尽治理

> 宿主机磁盘剩余空间充足时，容器仍可能抛出 `No space left on device` 错误，常见根因是底层文件系统的索引节点（inode）耗尽。
> `overlay2` 作为 Docker 默认存储驱动，其联合挂载、写时复制与白名单遮罩机制会显著改变宿主机的 inode 分配形态。
> 下文从内核机制出发，拆解 `overlay2` 的读写路径、底层文件系统要求、inode 耗尽成因及可落地的治理方案。

## 一、overlay2联合挂载核心原理

Docker 镜像与容器文件系统的分层复用，建立在 Linux 内核原生的 OverlayFS 联合文件系统之上。

自 Linux 内核 4.0 起，OverlayFS 原生支持串联多个只读下层目录。Docker 据此实现了 `overlay2` 驱动，取代了早期容易耗尽硬链接配额的 `overlay` 驱动。

与块设备映射类驱动不同，`overlay2` 直接运行在宿主机常规文件系统（如 `XFS` 或 `ext4`）之上，以文件级粒度管理镜像与容器差异层，因此容器文件操作会直接映射为宿主机 inode 消耗。

### 1.1 四类目录角色与合并视图

OverlayFS 通过单次 `mount -t overlay` 系统调用，将四类目录组合为容器内可见的统一根文件系统视图，各类目录职责边界清晰。

- `lowerdir`（只读下层）：对应镜像的只读分层，支持冒号分隔串联最多 128 层，优先级自左向右递减。
- `upperdir`（可写上层）：单个容器专属的可写层，运行期的新增文件、修改副本与删除标记全部落盘于此。
- `workdir`（内部工作目录）：内核专用的临时中转区，用于保障写时复制的原子重命名，必须与 `upperdir` 同分区。
- `merged`（合并挂载点）：暴露给容器进程的统一根视图，融合了 `upperdir` 与全部 `lowerdir` 的命名空间。

```mermaid
flowchart TD
    App["容器进程读写请求 (/app/data)"] --> Merged["merged 统一视图"]
    Merged --> Check{"目标是否在 upperdir"}
    Check -- "存在" --> Upper["upperdir (容器可写层)"]
    Check -- "不存在且只读" --> Lower["lowerdir (镜像只读层)"]
    Check -- "不存在且写入" --> Work["workdir (原子中转)"]
    Work --> CopyUp["触发 copy-up 拷贝"]
    CopyUp --> Upper
    Lower -. "读取源文件" .-> CopyUp
```

多容器基于同一镜像启动时，共享相同的 `lowerdir` 目录链，仅各自维护独立的 `upperdir`、`workdir` 与 `merged` 目录。

### 1.2 宿主机目录结构映射关系

在 `/var/lib/docker/overlay2` 目录下，每个镜像层与容器可写层均以 64 位哈希目录存放。

由于单次 `mount` 系统调用的参数长度受限于 Linux 内核单页大小（4096 字节），直接拼接数十个 64 位路径名会触发参数超长错误。

为此，`overlay2` 在根目录维护了 `l` 短链接目录。每层目录内含 `link` 文件记录 26 位短随机名，挂载时 `lowerdir` 仅拼接 `l/<短标识>`，从而在 4096 字节内稳定挂载上百层镜像。

```text
/var/lib/docker/overlay2/
├── l/
│   ├── 4KQ7Z2... -> ../<layer-a>/diff
│   └── 9MX1P8... -> ../<layer-b>/diff
├── <image-layer-hash>/
│   ├── diff/        # 该镜像层实际文件树
│   ├── link         # 26 位短链接标识
│   └── lower        # 父层短链接链
└── <container-layer-hash>/
    ├── diff/        # 对应 upperdir
    ├── work/        # 对应 workdir
    ├── merged/      # 统一根挂载点
    ├── link         # 容器层短链接名
    └── lower        # 指向底层镜像链
```

从结构可见，每个只读镜像层不仅包含自身文件树，还会生成 `l/` 符号链接与元数据文件，层数庞大时同样计入宿主机 inode 开销。

## 二、读写路径与写时复制机制剖析

掌握 `overlay2` 的磁盘与 inode 消耗规律，核心在于区分只读穿透、写时复制与删除遮罩三类内核路径。

### 2.1 只读穿透与页缓存共享

容器读取未修改的镜像文件时，OverlayFS 先检索 `upperdir` 目录项缓存；未命中后按顺序扫描 `lowerdir`，定位首个匹配项后直接返回底层文件句柄。

该路径具备零拷贝与页缓存共享两项优势：读取性能接近原生宿主文件系统，且多个同镜像容器共享 Linux Page Cache，内存不会随副本数线性膨胀。

### 2.2 写时复制与元数据开销

容器修改仅存在于 `lowerdir` 中的文件时，内核无法改写只读层，因而触发写时复制（`copy-up`）。

内核先在 `workdir` 创建临时副本，将下层完整文件与扩展属性复制过去，再原子重命名到 `upperdir`，随后在副本上执行写入。

`copy-up` 属于文件级操作而非块级操作。即便仅向 500 MiB 下层文件追加 1 字节，或仅执行 `chown`、`chmod`，默认行为下也会复制整文件并消耗新的块与 inode。

> 说明：Linux 4.19 引入了 `metacopy=on` 特性，允许纯元数据变更时延迟复制数据块；但该选项受内核与守护进程配置约束，且仍需在 `upperdir` 创建新 inode。

### 2.3 删除操作与白名单文件

由于 `lowerdir` 不可写入，容器删除镜像内置文件时，宿主机并不会回收下层块空间与 inode。

OverlayFS 会在 `upperdir` 相同相对路径下创建一个主次设备号为 `0, 0` 的字符设备文件，称为白名单文件（`whiteout`），用于向联合视图屏蔽下层同名文件。

若删除下层目录并在原路径重建同名目录，内核会在 `upperdir` 新目录上设置扩展属性 `trusted.overlay.opaque="y"`，标记为不透明目录，截断对下层子项的穿透遍历。

| 文件操作类型 | 底层执行路径 | 新增 inode | 磁盘空间变化 | 典型影响 |
| --- | --- | --- | --- | --- |
| 读取未修改文件 | 直接穿透至 `lowerdir` | 0 个 | 无新增占用 | 近原生性能，共享页缓存 |
| 新建文件或目录 | 直接写入 `upperdir` | 每对象 1 个 | 按文件体积增长 | 与原生宿主机写入一致 |
| 修改下层文件 | 触发全文件 `copy-up` | 每文件 1 个 | 增加完整文件体积 | 首次写入延迟随体积增大 |
| 修改下层属主 | 默认触发全文件 `copy-up` | 每文件 1 个 | 增加完整文件体积 | `chown -R` 易引发 I/O 尖峰 |
| 删除下层文件 | `upperdir` 建 `0, 0` 设备 | 每项新增 1 个 | 不释放下层空间 | 批量删除反推高 inode 占用 |
| 删除重建目录 | 标记 `opaque="y"` 属性 | 新目录及子项 | 不释放下层空间 | 截断下层目录扫描 |

通过宿主机命令行可直接观察运行容器的挂载参数、白名单字符设备以及不透明目录扩展属性。

```bash
# 查看容器 overlay 挂载参数（lowerdir/upperdir/workdir）
CID=$(docker inspect -f '{{.Id}}' app-demo)
mount | grep "${CID:0:12}"

# 定位 upperdir 并列出其中的 whiteout 字符设备
UPPER=$(docker inspect -f '{{.GraphDriver.Data.UpperDir}}' app-demo)
find "$UPPER" -type c -ls

# 检查 upperdir 中标记为 opaque 的目录扩展属性
find "$UPPER" -type d -exec getfattr -n trusted.overlay.opaque {} + 2>/dev/null
```

由此可见，在容器运行期通过 `rm -rf` 删除镜像内置的大量旧文件，既无法释放磁盘块，反而会在 `upperdir` 瞬时生成等量 `whiteout` 字符设备，直接推高节点 inode 占用。

## 三、d_type依赖与底层文件系统要求

`overlay2` 高度依赖底层文件系统在目录项中提供的 `d_type` 元数据。忽视底层格式化参数，容易导致删除异常或存储驱动拒绝启动。

### 3.1 ftype参数与目录遍历行为

Linux 的 `getdents64` 系统调用读取目录项时会返回 `d_type` 字段，用以直接区分普通文件、目录与字符设备。

OverlayFS 合并层视图时依赖 `d_type` 快速识别 `whiteout` 字符设备与目录边界，避免对每个条目额外发起昂贵的 `stat` 调用。

在 `ext4` 上 `filetype` 默认开启，`d_type` 始终有效。但在 `XFS` 上需在格式化时确保 `-n ftype=1`；若误用 `ftype=0`，目录遍历返回 `DT_UNKNOWN`，会导致 `overlay2` 删除语义失效或被 Docker 拒绝加载。

### 3.2 常见底层文件系统对比

宿主机数据盘文件系统同时决定了 `d_type` 兼容性、inode 弹性上限与单容器容量配额能力。

| 底层文件系统 | `d_type` 支持 | inode 分配机制 | `overlay2.size` 配额 | 宿主机适配评价 |
| --- | --- | --- | --- | --- |
| `XFS (ftype=1)` | 原生支持 | 动态分配（受 `imaxpct` 约束） | 原生支持（需 `pquota`） | 生产首选，弹性与配额兼备 |
| `XFS (ftype=0)` | 不支持 | 动态分配 | 不建议配合使用 | 禁止使用，须重格式化 |
| `ext4` | 默认开启 | 格式化固定总数，不可在线扩容 | 配置较复杂 | 稳定但小文件场景易触顶 |
| `btrfs` | 原生支持 | 动态分配 | 不建议叠加 `overlay2` | 避免嵌套，宜评估原生驱动 |
| `NFS` | 兼容性不一 | 依赖远端存储 | 不支持 | 禁止作为 `upperdir` 后端 |

纳管容器宿主机前，可通过以下只读命令核验存储驱动、底层 `ftype` 状态、`pquota` 挂载选项及 `ext4` 的 inode 总量。

```bash
# 核验 Docker 存储驱动与 d_type 状态
docker info --format '{{.Driver}} | {{json .DriverStatus}}'

# 检查 XFS 的 ftype=1 与挂载参数中的 pquota
xfs_info /var/lib/docker | grep -E 'ftype|naming'
findmnt -n -o SOURCE,FSTYPE,OPTIONS /var/lib/docker

# 检查 ext4 的 inode 总数与剩余量
DEV=$(findmnt -n -o SOURCE /var/lib/docker)
dumpe2fs -h "$DEV" 2>/dev/null | grep -E 'Inode count|Free inodes'
```

在 `ext4` 上总 inode 数由格式化参数一次锁定；而 `XFS` 只要仍有可用空间且未触及 `imaxpct` 占比上限，便可按需动态分配 inode 区块，在高密度小文件场景下具备明显优势。

## 四、容器场景下inode耗尽根因拆解

磁盘剩余数十 GiB 却抛出 `No space left on device`，核心矛盾通常指向 inode 资源的叠加放大消耗。

### 4.1 镜像分层叠加与文件放大

现代应用镜像常含数万个碎小文件，例如 `site-packages`、`node_modules` 或前端构建产物。

若 `Dockerfile` 拆分过多 `RUN` 指令，并在后续层执行 `chown -R`、`chmod -R` 或删除前层缓存，下层 inode 不会被释放，新层还会因 `copy-up` 与 `whiteout` 成倍复制 inode。

以下通过假设输入演示 `ext4` 数据盘上的 inode 消耗放大模型（数值仅用于公式推导演示）：

- 假设数据盘容量 200 GiB，采用 `ext4` 默认 `bytes-per-inode = 16384`，总 inode 上限约为 $200 \times 1024^3 / 16384 = 13{,}107{,}200$ 个（约 1310 万）。
- 假设节点存放 40 个应用镜像，平均每镜像含 35,000 个小文件，层间去重率 50%，静态占用约 $40 \times 35{,}000 \times 0.5 = 700{,}000$ 个 inode。
- 假设 60 个容器在启动脚本中对 15,000 个下层文件执行 `chown -R`，触发全量 `copy-up`，初始化即消耗 $60 \times 15{,}000 = 900{,}000$ 个 inode。
- 若 10 个容器每分钟在 `/tmp` 生成 800 个 2 KiB 临时文件且无清理，每日新增 $10 \times 800 \times 1440 = 11{,}520{,}000$ 个 inode，而对应磁盘空间仅约 22 GiB。

在该假设模型下，仅运行约 1 天，磁盘容量占用率尚不足 20%，总 inode 需求便会击穿 1310 万上限，导致节点调度与容器写入全面失败。

### 4.2 容器可写层小文件堆积

运行期业务落盘是消耗 `upperdir` inode 的首要来源，典型场景包括无过期淘汰的本地文件缓存、Web 会话文件、批处理中间碎片以及高频切分且无保留份数上限的本地日志。

此外，部分监控或安全代理会高频创建短期套接字与锁文件。一旦进程异常退出导致锁文件遗留，或删除底层镜像文件产生 `whiteout`，可写层 inode 占用就会持续单调攀升。

### 4.3 孤立层与未清理构建缓存

在构建机或频繁发布的节点上，未加 `--rm` 的已退出容器（`Exited`）会长期保留其 `overlay2` 可写层目录。

同时，悬空镜像（`<none>:<none>`）与 BuildKit 本地构建缓存会随每日构建持续累积，其中间层文件树与 `l/` 短链接共同吞噬节点 inode 配额。

通过多阶段构建与 `COPY --chown` 合并属主设置，可从源头压缩层数并杜绝跨层 `copy-up`。

```dockerfile
# 构建阶段：在独立层完成依赖安装，编译产物不污染运行镜像
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# 运行阶段：直接通过 --chown 赋权，避免后续 RUN chown -R 触发 copy-up
FROM python:3.12-slim
RUN useradd -r -u 10001 -s /sbin/nologin appuser
WORKDIR /app
COPY --from=builder --chown=10001:10001 /install /usr/local
COPY --chown=10001:10001 src/ /app/src/
USER appuser
CMD ["python", "-m", "src.main"]
```

上述写法将权限归属固化在文件写入瞬间，消除了独立 `chown` 层带来的双倍文件树与额外 inode 消耗。

## 五、inode耗尽现象定位与排查链路

收到 `ENOSPC`（`No space left on device`）报错时，不应盲目重启守护进程，而应按四条独立分支快速定位根因。

```mermaid
flowchart LR
    Err["节点或容器报 ENOSPC"] --> S1{"df -h 检查块空间"}
    S1 -- "Use% 近 100%" --> BFull["定位大文件与日志膨胀"]
    S1 -- "容量充足" --> S2{"df -hi 检查 inode"}
    S2 -- "IUse% 近 100%" --> IFull["定位高密度小文件目录"]
    S2 -- "inode 充足" --> S3{"检查 lsof 与配额"}
    S3 -- "存在 deleted 句柄" --> OpenFD["进程持已删句柄未释放"]
    S3 -- "无残留句柄" --> Quota["核查 overlay2.size 限额"]
```

### 5.1 磁盘容量与索引节点核验

排查首步是并行核对宿主机块使用率（`df -h`）与 inode 使用率（`df -hi`），重点关注 `/var/lib/docker` 与根分区 `/` 的 `IUse%` 指标。

若 `df -h` 显示已满但 `du -sh` 统计偏小，通常是进程持续持有已删除大文件句柄，需用 `lsof +L1` 排查；若 `df -hi` 逼近 100%，即可锁定 inode 耗尽故障。

### 5.2 高密度目录逐级下钻定位

确认分区 inode 触顶后，在百万级小文件目录中切忌直接运行无界 `ls` 或 `find`，建议优先借助 `du --inodes` 逐层下钻定位热点目录。

统计 `/var/lib/docker/overlay2` 时需格外注意：每个运行容器的 `merged` 目录均为联合挂载视图，直接全目录统计会造成重复计数。应限定只统计各哈希子目录下的 `diff` 目录。

### 5.3 容器哈希与宿主目录映射

锁定高占用 `/var/lib/docker/overlay2/<hash>/diff` 后，需将其精准反查回具体容器或镜像对象，以明确业务影响面与清理策略。

```bash
# 1. 核验块容量与 inode 使用率
df -h /var/lib/docker && df -hi /var/lib/docker

# 2. 查看镜像、容器、卷与构建缓存汇总
docker system df -v | head -n 30

# 3. 统计 overlay2 各层 diff 的 inode Top 10（避开 merged）
du --inodes -s /var/lib/docker/overlay2/*/diff 2>/dev/null | sort -rn | head -n 10

# 4. 将目标层哈希反查回归属容器
TARGET_HASH="替换为高占用层哈希"
docker ps -a -q | xargs -r docker inspect \
  --format '{{.Name}} {{.State.Status}} {{.GraphDriver.Data.UpperDir}}' \
  | grep "$TARGET_HASH"
```

若 `docker ps -a` 未命中目标哈希，说明该目录属于静态镜像层或孤立残留层，可继续通过 `docker image inspect` 或构建缓存状态进一步核对。

## 六、存储配额隔离与守护进程配置

根治 inode 耗尽依赖事前隔离，需要从守护进程配置、容器挂载规范与数据盘格式化三层协同加固。

### 6.1 守护进程核心参数配置

生产节点应在 `/etc/docker/daemon.json` 中显式锁定 `overlay2` 驱动，并将 `data-root` 指向独立数据盘，防止容器存储写满导致宿主机根分区瘫痪。

当底层为 `XFS (ftype=1)` 且挂载了 `pquota` 时，可通过 `overlay2.size` 为单容器可写层设置容量硬上限，同时为 `json-file` 日志配置 `max-size` 与 `max-file` 轮转上限。

```json
{
  "data-root": "/data/docker",
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.size=20G"
  ],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "5"
  },
  "live-restore": true
}
```

需注意 `overlay2.size` 基于 XFS 项目配额限制字节容量；若单个异常容器在配额内写入海量 0 字节空文件，仍会消耗全局 inode，因此还需配合卷剥离与巡检告警。

### 6.2 数据卷剥离与日志轮转

凡涉及高频创建临时文件、缓存分片或业务日志的目录，均应从 `overlay2` 可写层剥离。

- 短期临时目录（如 `/tmp`）优先挂载定额 `tmpfs`（如 `--mount type=tmpfs,destination=/tmp,tmpfs-size=512m`），完全不占用磁盘 inode。
- 持久化业务数据挂载独立 Volume 或宿主机专用卷，规避 `copy-up` 与层级膨胀。
- 无状态服务可启用 `--read-only` 只读根文件系统，仅对明确需要的路径挂载可写卷或 `tmpfs`，从源头阻断意外落盘。

### 6.3 独立数据盘格式化方案

新建容器节点应优先采用独立数据盘并格式化为 `XFS`（显式指定 `-n ftype=1`），在 `/etc/fstab` 中挂载 `defaults,pquota` 选项。

若受历史环境约束仍需使用 `ext4`，且集群以小文件负载为主，应在格式化时通过 `mkfs.ext4 -i 8192` 缩小 `bytes-per-inode` 比例。按前述 200 GiB 假设输入计算，该参数可将总 inode 上限由约 1310 万翻倍至约 2621 万，显著抬升安全水位。

| 治理手段 | 防 inode 耗尽效果 | 前置条件 | 运维注意事项 |
| --- | --- | --- | --- |
| 独立数据盘 + `XFS (ftype=1)` | 支持动态 inode，隔离根分区 | 初始化阶段独立划盘 | 关注 `imaxpct` 占比与碎片 |
| 启用 `overlay2.size` 配额 | 限制单容器写盘，间接限流 | `XFS (ftype=1)` 且挂载 `pquota` | 对海量 0 字节空文件约束有限 |
| `--read-only` + `tmpfs`/Volume | 从源头阻断业务写入 `upperdir` | 梳理清楚应用可写路径 | 评估 `tmpfs` 内存上限防 OOM |
| 定时 `prune` 与镜像瘦身 | 回收孤立层、缓存并减少 `copy-up` | 统一 CI 规范与维护窗口 | 清理时避开正在构建的镜像 |

## 七、自动化巡检脚本与监控告警体系

依赖故障后人工执行 `df -hi` 响应过慢，需要将分区 inode 水位、消耗斜率与高密度目录巡检纳入自动化观测闭环。

### 7.1 节点索引节点指标采集

在 Prometheus 与 Node Exporter 体系中，核心指标为 `node_filesystem_files_free` 与 `node_filesystem_files`。除配置静态使用率阈值外，建议结合 `predict_linear` 预测剩余耗尽时间，在突发小文件泄漏早期即触发告警。

```yaml
groups:
  - name: overlay2_inode_alerts
    rules:
      - alert: HostInodeUsageHigh
        expr: |
          (1 - node_filesystem_files_free{mountpoint=~"/|/data/docker"}
          / node_filesystem_files{mountpoint=~"/|/data/docker"}) * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "节点 {{ $labels.instance }} 分区 {{ $labels.mountpoint }} inode 过高"
      - alert: HostInodeWillExhaust
        expr: |
          predict_linear(node_filesystem_files_free{mountpoint="/data/docker"}[1h], 14400) <= 0
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "节点 {{ $labels.instance }} 预计 4 小时内耗尽 inode"
```

由于 `XFS` 的 inode 总量随已用空间动态变化，建议将 inode 指标与分区剩余块容量、单层目录增长趋势联动观测。

### 7.2 定时巡检与安全清理编排

日常巡检可通过只读 Python 脚本扫描 `overlay2` 各层 `diff` 目录，借助 `os.scandir` 与早停阈值快速筛出异常膨胀层，避免在坏目录上长时间阻塞。

```python
import os
from pathlib import Path

BASE = Path("/var/lib/docker/overlay2")
LIMIT = 50000

def count_entries(root: Path, limit: int) -> int:
    total, stack = 0, [root]
    while stack:
        try:
            with os.scandir(stack.pop()) as it:
                for e in it:
                    total += 1
                    if e.is_dir(follow_symlinks=False):
                        stack.append(Path(e.path))
                    if total >= limit:
                        return total
        except OSError:
            continue
    return total

for d in BASE.iterdir():
    diff = d / "diff"
    if d.name != "l" and diff.is_dir() and count_entries(diff, LIMIT) >= LIMIT:
        print(f"[WARN] layer={d.name[:12]} files>={LIMIT}")
```

结合只读巡检结果，定时维护任务可按时间窗口安全清理历史残留，例如周期执行 `docker container prune --filter "until=24h"` 与 `docker builder prune --filter "until=72h"`，既回收孤立层又保护近期活跃缓存。

## 八、技术要点总结与上线检查清单

### 8.1 核心机制与治理要点总结

- **联合挂载机制**：`overlay2` 组合 `lowerdir`、`upperdir`、`workdir` 与 `merged` 构建容器根视图，并通过 `l/` 短链接规避 4096 字节挂载参数上限。
- **写入与删除代价**：修改下层文件触发完整文件级 `copy-up`；删除下层文件不会释放空间，而是生成占用 inode 的 `0, 0` 白名单字符设备。
- **底层存储选型**：`overlay2` 依赖 `d_type` 元数据；生产节点优先采用独立 `XFS (ftype=1)` 数据盘并挂载 `pquota`，兼顾动态 inode 与配额隔离。
- **纵深防御闭环**：通过多阶段 `Dockerfile`、`--read-only`、`tmpfs`/Volume 剥离与 Prometheus 趋势告警协同治理，避免单点小文件泄漏拖垮整机。

### 8.2 生产环境上线检查清单

新节点交付或核心容器上线前，可参照下表逐项核验存储层基线。

| 检查维度 | 核验项目 | 合格配置要求 | 核验命令或方式 |
| --- | --- | --- | --- |
| 底层文件系统 | 格式与 `d_type` | `XFS` 且 `ftype=1`（或 `ext4` 合理配比） | `xfs_info` / `docker info` |
| 分区隔离 | `data-root` 路径 | 独立数据盘挂载，与根分区 `/` 隔离 | `findmnt` / `daemon.json` |
| 配额与日志 | `overlay2.size` 与轮转 | 启用 `pquota` 限额及日志 `max-size` | `cat /etc/docker/daemon.json` |
| 镜像构建 | 分层与权限修改 | 多阶段构建与 `COPY --chown`，无冗余层 | 审查 `Dockerfile` / `docker history` |
| 运行时写入 | 临时与业务目录 | 高频写路径挂载 `tmpfs` 或 Volume | 检查编排清单 / `docker inspect` |
| 监控与回收 | inode 告警与清理 | 接入阈值与 `predict_linear` 告警及 `prune` | 核验告警规则与定时任务 |
