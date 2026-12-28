# Docker cgroup v2 磁盘 IO 限流实战：防日志与备份拖垮宿主机

> 凌晨两点，核心订单接口的延迟突然从 12 毫秒飙升到 3.8 秒，报警群炸成一片。
> 我们排查了 CPU 使用率只有 35%，内存还剩一半，唯独宿主机 NVMe 盘的 `iowait` 飙到了 89%。
> 凶手并不是业务库，而是同台宿主机上一个定时跑全量日志压缩与数据库备份的普通容器——我们给它限了 CPU 和内存，却忘了管住磁盘 IO。

## 一、日志与备份如何一夜拖垮宿主机

在容器混部场景里，“邻居吵闹（Noisy Neighbor）”几乎是每个运维和后端团队都会撞上的经典故障。

多数工程师上线容器时，会非常熟练地配置 `--cpus` 和 `--memory`，但对块设备 IO 却往往完全放开，默认让所有容器自由争抢同一块物理盘。

### 1.1 混部节点的邻居吵闹故障

我曾遇到过一次典型的连环雪崩。一台 16 核 64 GB 的宿主机上同时跑着 8 个核心业务容器和 1 个夜间归档容器。

凌晨两点，归档任务开始把当天 60 GB 的访问日志逐行读取、压缩并落盘到备份目录。瞬间打出了接近 1.1 GB/s 的顺序吞吐和剧烈的脏页回写。

虽然宿主机挂的是企业级 NVMe 盘，但当队列深度（Queue Depth）被大块顺序写塞满时，核心容器的日志追加、本地 SQLite/RocksDB 元数据落盘乃至 SSH 登录命令都会被迫排队，延迟直接放大几十倍。

### 1.2 仅限CPU和内存为何不管用

磁盘 IO 压力来自**内核异步回写和共享块设备队列**。哪怕单线程只占 20% CPU，疯狂写 Page Cache 也会逼着 `flush` 线程持续刷盘。

CPU 管时间片，内存管驻留集上限，两者都不会削减每秒写盘字节数（BPS）或 IOPS。

### 1.3 块设备IO隔离的核心收益

引入 cgroup v2 的 IO 控制器后，核心业务拿高权重保障低延迟，备份与归档任务上硬上限（BPS/IOPS），故障半径被锁死在自身 cgroup 内。

## 二、二代cgroup与IO底层机制

要让限流配置真正生效而不踩“配了没用”的暗坑，必须先理清 Linux cgroup v1 到 v2 在 IO 控制上的核心变化。

### 2.1 v1与v2层级结构的根本差异

在老旧的 cgroup v1 时代，IO 控制器叫 `blkio`，而且和内存控制器（`memory`）是完全割裂的两棵树。

这导致了一个著名的历史缺陷：v1 的 `blkio` 只能精准限制 **Direct IO（绕过页缓存的直接读写）**，对业务最常用的 Buffered IO（先写 Page Cache、再由内核异步刷盘）几乎无能为力。

而在 cgroup v2 中，所有控制器统一挂载在单一层级树（Unified Hierarchy）下。内核把 `io` 和 `memory` 关联起来，追踪每一页脏数据究竟是哪个 cgroup 写入的（Writeback Accounting），从而让异步回写限流成为可能。

下表对比了两代机制在日常运维中最关键的差异：

| 对比维度 | cgroup v1 (`blkio`) | cgroup v2 (`io`) |
| :--- | :--- | :--- |
| 层级结构 | 多棵独立控制器树 | 单一统一层级树 |
| Buffered IO 限流 | 基本失效，仅限 Direct IO | 原生支持（依赖文件系统配合） |
| 硬限速接口文件 | `blkio.throttle.write_bps_device` | `io.max`（单文件统一描述） |
| 权重范围定义 | `100` ～ `1000`（旧接口） | `1` ～ `10000`（`io.weight`） |
| IO 压力可观测 | 缺少原生统一指标 | 内置 PSI (`/proc/pressure/io`) |
| Docker 支持度 | 历史兼容模式 | 现代发行版默认推荐模式 |

### 2.2 限速与权重控制接口

在 cgroup v2 里，日常用得最多的控制文件只有两个，都在容器对应的 cgroup 目录（通常位于 `/sys/fs/cgroup/system.slice/docker-<容器ID>.scope/`）下：

1. **`io.max`（绝对硬上限）**：按块设备主次号（`MAJ:MIN`）分别限制读/写字节速率（`rbps` / `wbps`）和读/写 IOPS（`riops` / `wiops`）。只要达到阈值，内核就会直接挂起该 cgroup 的 IO 提交。
2. **`io.weight`（相对权重）**：取值 `1` 到 `10000`（默认 `100`）。它只在多个 cgroup **发生磁盘竞争**时生效；如果盘很闲，低权重任务依然可以跑满整块盘，利用率不会浪费。

这里隐藏着一个极容易忽略的细节：Docker CLI 的 `--blkio-weight` 参数范围依然沿用 `10..1000`，底层落到 cgroup v2 时，Docker 会将其线性映射为 `1..10000`（例如默认值 `500` 大约对应 `io.weight` 的 `4950` 左右）。

### 2.3 缓存写回与异步刷盘的盲区

下图完整展示了容器内一次写入操作如何经过 OverlayFS、页缓存、cgroup v2 控制器，最终抵达物理块设备：

```mermaid
flowchart TB
    A["容器进程 write() / fsync()"] --> B["OverlayFS / Volume 挂载点"]
    B --> C{"是否 O_DIRECT?"}
    C -->|"是 (Direct IO)"| E["cgroup v2 io.max / io.weight"]
    C -->|"否 (Buffered IO)"| D["Page Cache 脏页标记归属 cgroup"]
    D -->|"后台 flush / fsync 触发"| E
    E --> F["块设备 IO 调度器 (BFQ / Kyber / none)"]
    F --> G["物理磁盘 (NVMe / SSD / HDD)"]
    H["容器 stdout / stderr 日志"] -.->|"由 dockerd 写入宿主机"| D
```

请特别留意图中最底部那条虚线！**容器的标准输出日志并不是由容器进程自己直接写到磁盘的**，而是经过管道交给宿主机的 `dockerd` 守护进程落盘到 `/var/lib/docker/containers/...json.log`。

这意味着：即使你把容器的 `io.max` 锁死在 10 MB/s，只要容器代码疯狂 `print` 日志，真正打爆磁盘 IO 的其实是位于 `system.slice/docker.service` 下的 `dockerd` 进程。这是无数人排查时百思不得其解的头号盲区。

## 三、宿主机环境核查与设备主次号定位

动手配置限流之前，务必先花两分钟核查宿主机的内核、文件系统、cgroup 版本以及块设备主次号（`MAJ:MIN`）。直接照抄网上的 `/dev/sda` 在 NVMe 机器上不仅不报错，有时还会悄悄失效。

### 3.1 确认系统启用新架构

绝大多数较新的发行版（Ubuntu 22.04+、Debian 11+、RHEL/Rocky 9+、CentOS Stream 9）已经默认开启 cgroup v2。

可以用下面一组命令一次性确认宿主机环境、Docker 识别状态以及当前磁盘使用的 IO 调度器：

```bash
# 1. 输出 cgroup2fs 表示已启用 cgroup v2（tmpfs 表示仍在 v1 或 hybrid）
stat -fc %T /sys/fs/cgroup

# 2. 确认 Docker 使用的 Cgroup Driver 与 Version
docker info --format '{{.CgroupDriver}} | v{{.CgroupVersion}}'

# 3. 查看 docker 数据目录所在底层块设备及主次号 (MAJ:MIN)
findmnt -n -o SOURCE,FSTYPE /var/lib/docker
lsblk -o NAME,MAJ:MIN,SIZE,TYPE,ROTA,MOUNTPOINT

# 4. 查看目标 NVMe/SSD 当前启用的 IO 调度器
cat /sys/block/nvme0n1/queue/scheduler
```

如果你看到第四条命令输出的是 `[none] mq-deadline`，说明该 NVMe 盘当前运行在 `none`（直通无调度）模式下。在这种状态下，`io.max` 绝对限流会立即生效，但基于权重的 `io.weight`（竞争按比例分配）往往不会生效，必须切到支持权重的调度器或使用 `io.max` 硬限流。

### 3.2 查询Docker数据盘主次号

Linux cgroup 的底层认的是主次设备号（例如 `259:0`），而不是 `/dev/nvme0n1p1` 这样的路径名。

有一处高频陷阱是**误填分区号而非整盘设备号**。在 Docker 与内核 cgroup v2 中，限流规则通常要作用在整块物理磁盘（`TYPE=disk`，如 `/dev/nvme0n1` 或 `/dev/sdb`）上，填分区号（如 `/dev/nvme0n1p1`）在部分内核版本中会直接触发 `invalid argument` 或无法正确统计吞吐。

若服务器使用 LVM 或 RAID（如 `/dev/mapper/vg0-data`），需要沿 `lsblk` 确认真正的底层物理设备或 dm 设备节点，避免在虚拟层设错目标。

### 3.3 区分系统盘与业务数据盘

在做整机容量规划时，我习惯先用 `findmnt` 确认三类关键路径各自落在哪块盘上：

- `/var/lib/docker`（容器镜像层、OverlayFS 读写层、默认 `json-file` 日志）
- `/data/db` 或业务持久化卷（数据库文件、消息队列日志、本地缓存）
- `/data/backup`（备份归档临时目录、压缩输出目录）

如果三者全挤在同一块单盘上，那么再精妙的限流也只能“拆东墙补西墙”，上线后要尽早规划数据盘拆分。

## 四、容器与Compose限流落地实战

搞清楚设备号和调度器后，我们来看看如何在 Docker CLI、Docker Compose 以及运行中容器三个层面精准下发限流规则。

### 4.1 命令行设置读写上限

启动一次性备份或数据导出容器时，可以直接通过 `--device-write-bps`、`--device-read-bps`、`--device-write-iops` 和 `--device-read-iops` 锁死上限。

下面的例子演示如何把一个备份容器限制在**读 100 MB/s、写 50 MB/s、写 800 IOPS**，并立刻回读内核的 `io.max` 文件验证配置真正生效：

```bash
# 启动带 IO 硬上限的备份容器（注意使用整盘设备路径）
docker run -d --name nightly-backup \
  --cpus="1.0" --memory="1g" \
  --blkio-weight=100 \
  --device-read-bps /dev/nvme0n1:100mb \
  --device-write-bps /dev/nvme0n1:50mb \
  --device-write-iops /dev/nvme0n1:800 \
  -v /data/backup:/backup \
  my-backup:latest

# 验证内核层真实写入的 io.max 与 io.weight
CID=$(docker inspect --format '{{.Id}}' nightly-backup)
cat /sys/fs/cgroup/system.slice/docker-${CID}.scope/io.max
cat /sys/fs/cgroup/system.slice/docker-${CID}.scope/io.weight
```

正常情况下，`io.max` 会打印类似 `259:0 rbps=104857600 wbps=52428800 riops=max wiops=800` 的内容。只要你看到了具体的字节数而不是全 `max`，就说明内核已经接管限流。

顺带提一个容量经验值：给备份或日志压缩任务设定上限时，不要拍脑袋填 `10mb` 导致备份跑不完，也不要填 `500mb` 毫无保护。**建议控制在宿主机实测稳态随机写/顺序写带宽的 20%～30%**，既不耽误凌晨窗口内跑完，又能为在线业务留出充足的安全裕量。

### 4.2 Compose与日志轮转协同

日常生产服务大多使用 Docker Compose 管理。要把 IO 限流和日志大小轮转写在一起，防止两个维度各自失控：

```yaml
services:
  order-api:
    image: registry.internal/order-api:2.4
    blkio_config:
      weight: 800
    logging:
      driver: json-file
      options:
        max-size: "100m"
        max-file: "5"
        mode: "non-blocking"
  backup-worker:
    image: registry.internal/backup-worker:1.2
    blkio_config:
      weight: 100
      device_read_bps:
        - { path: /dev/nvme0n1, rate: "100mb" }
      device_write_bps:
        - { path: /dev/nvme0n1, rate: "40mb" }
      device_write_iops:
        - { path: /dev/nvme0n1, rate: 500 }
```

注意 `order-api` 的日志配置里加了 `mode: "non-blocking"` 和 `max-buffer-size: "4m"`。当磁盘突发高延迟时，它可以避免 `dockerd` 写日志阻塞反过来把业务容器的 `stdout` 管道堵死，代价是极端情况下允许丢弃极少量非关键日志。

### 4.3 运行中容器动态调整限流

如果白天线上突然发现某个容器正在猛写临时文件，不想重启服务怎么应急？

需要注意一个 Docker 工具链的限制：`docker update` 支持动态修改 `--blkio-weight`，但**目前不直接支持在线修改 `--device-write-bps` / `--device-write-iops`**。

应急时，你可以直接向该容器对应的 cgroup v2 `io.max` 文件写入新规则（秒级生效、无需重启容器），事后再把变更固化进 Compose 文件：

```text
# 格式：<MAJ>:<MIN> rbps=<值|max> wbps=<值|max> riops=<值|max> wiops=<值|max>
# 应急：将容器写带宽瞬间压制到 20 MB/s、写 IOPS 压到 300
echo "259:0 wbps=20971520 wiops=300" > /sys/fs/cgroup/system.slice/docker-<CID>.scope/io.max

# 恢复：重新放开写上限
echo "259:0 wbps=max wiops=max" > /sys/fs/cgroup/system.slice/docker-<CID>.scope/io.max
```

这种方式属于热修补，如果容器重建，`io.max` 会回到启动时的配置，所以处理完故障务必记得同步更新编排模板。

## 五、日志写入与备份任务的隔离方案

只限住容器进程本身，并不能根治所有磁盘 IO 事故。在真实生产节点上，日志落盘与宿主机侧的定时备份脚本同样是“隐形杀手”，必须配套三层隔离策略。

### 5.1 容器标准日志的限速与切割

前文提到，`json-file` 日志由 `dockerd` 写入。因此必须在 `/etc/docker/daemon.json` 里做好全局默认切割，并确保 Docker 使用 `systemd` cgroup 驱动，方便统一通过 systemd 管理 `docker.service` 与容器 slice：

```json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3",
    "mode": "non-blocking",
    "max-buffer-size": "4m"
  },
  "storage-driver": "overlay2"
}
```

如果某类高吞吐服务的日志量实在惊人（每秒数万行），不要继续让 `dockerd` 用同步 `json-file` 硬扛磁盘，而是应该把日志写入独立挂载的轮转文件，或者切到 `fluentd` / `journald` / 内存队列采集器，把序列化与批量刷盘彻底卸载出核心业务链路。

### 5.2 离线备份任务的权重降级

很多团队的数据库备份、日志打包并不是跑在 Docker 容器里，而是直接挂在宿主机的 `crontab` 或 `systemd timer` 上。

这种宿主机脚本同样可以被 cgroup v2 管住！只要用 `systemd` unit 或 `systemd-run --scope` 拉起，就能丝滑限制它的读写带宽与权重：

```ini
# /etc/systemd/system/nightly-backup.service
[Unit]
Description=Throttled Nightly Backup Job

[Service]
Type=oneshot
ExecStart=/usr/local/bin/run-backup.sh
IOAccounting=yes
IOWeight=10
IOReadBandwidthMax=/dev/nvme0n1 100M
IOWriteBandwidthMax=/dev/nvme0n1 40M
IOWriteIOPSMax=/dev/nvme0n1 500
```

而如果备份任务本身打成容器镜像运行，可以在 `Dockerfile` 中把 `ionice` / 限速压缩工具（如 `pv` 或 `gzip` 低级别压缩 `-1`）默认封装进入口脚本，避免高压缩率既耗 CPU 又憋出大块突发落盘：

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache util-linux tar zstd pv bash
RUN adduser -D -u 10001 backup
COPY --chmod=755 run-backup.sh /usr/local/bin/run-backup.sh
USER backup
# 默认以 idle IO 优先级运行，配合容器 cgroup io.max 双保险
ENTRYPOINT ["ionice", "-c", "3", "/usr/local/bin/run-backup.sh"]
```

这种“镜像内 `ionice` + 编排层 `io.max`”的双保险非常稳妥，哪怕有人临时忘了传限流参数，`ionice -c 3`（Idle 级别）也会尽量在盘空闲时才发 IO。

### 5.3 数据库与业务盘物理拆盘

软件层面的 IO 限流再精细，也有一个绕不开的物理底线：**当核心数据库（MySQL/PostgreSQL/Elasticsearch）和日志备份共享同一块物理盘时，写入放大与磁头/Flash 垃圾回收（GC）仍会互相拖累**。

在资源预算允许的前提下，建议按“优先级与读写形态”拆分独立云盘或物理盘：

| 数据类别 | 推荐磁盘介质 | 限流策略 | 核心关注指标 |
| :--- | :--- | :--- | :--- |
| 核心数据库数据目录 | 独占高性能 SSD / NVMe | 不设硬上限，高权重隔离 | 写延迟 P99、IOPS 利用率 |
| 业务容器镜像与根目录 | 系统盘或常规 SSD | 配合 `daemon.json` 限日志 | 剩余空间、`dockerd` IO |
| 访问日志与归档备份 | 独立低成本盘 / 对象存储 | `io.max` 硬限 20%～30% | 吞吐上限、PSI `full` |
| 临时计算与导出目录 | 独立本地盘或 `tmpfs` | 严格限制大小与写带宽 | 防止撑满宿主机根分区 |

拆盘配合 cgroup 限流，才是彻底告别半夜 `iowait` 报警的治本方案。

## 六、压测验证方法与监控指标体系搭建

IO 限流配上去之后，绝对不能凭感觉觉得“应该生效了”。你必须亲手在测试环境做一次压测，确认内核确实按设定阈值踩下了刹车，同时把监控指标接进告警平台。

### 6.1 用fio复现IO抢占与限流

验证 `io.max` 是否有效，最靠谱的工具是 `fio`。注意测试时加上 `--direct=1` 验证直通限流，再去掉它（或加 `--fsync=1`）验证 Buffered IO 写回限流：

```text
# 场景 A：不加限流，大块顺序写打满测试盘
write: IOPS=2140, BW=535MiB/s (561MB/s), slat/clat avg=18.4ms, p99=62.1ms

# 场景 B：挂载 --device-write-bps /dev/nvme0n1:50mb --device-write-iops /dev/nvme0n1:800
write: IOPS=199, BW=49.8MiB/s (52.2MB/s), clat avg=201ms (容器内部受限排队)
# 同时观察宿主机核心业务容器延迟：p99 从 62ms 回落并稳定在 3.4ms

# 场景 C：读取 cgroup v2 io.stat 核对实际累计字节数与操作数
259:0 rbytes=12582912 wbytes=2147483648 rios=384 wios=8192 dbytes=0 dios=0
```

从压测结果可以清晰地看到一个现象：启用限流后，**被限流容器内部的 `clat` 延迟会升高**（这是正常现象，因为内核在替宿主机拦截它的超额请求），而**同节点核心业务容器的 P99 延迟则大幅回落**。

千万不要看到备份容器自己变慢就误以为出了故障——变慢正是限流生效的证明。

### 6.2 读取统计判断限流

在生产节点上，相比用 `iostat` 只看整块盘的宏观数字，读取每个容器的 `io.stat` 以及系统级 PSI（Pressure Stall Information）文件更有诊断价值。

下面这段轻量 Python 采集脚本无需任何第三方依赖，直接从 `/proc` 和 `/sys/fs/cgroup` 读取关键指标并输出结构化 JSON，非常适合挂进运维巡检或自定义 Exporter：

```python
import json, pathlib

def read_psi():
    out, p = {}, pathlib.Path("/proc/pressure/io")
    if p.exists():
        for ln in p.read_text().splitlines():
            ps = ln.split()
            out[ps[0]] = {k: float(v) for s in ps[1:] if "=" in s for k, v in [s.split("=")]}
    return out

def read_io(cid):
    b = pathlib.Path(f"/sys/fs/cgroup/system.slice/docker-{cid}.scope")
    return {
        "stat": (b / "io.stat").read_text().strip() if (b / "io.stat").exists() else "",
        "max": (b / "io.max").read_text().strip() if (b / "io.max").exists() else "",
    }

if __name__ == "__main__":
    print(json.dumps({"psi_io": read_psi()}, ensure_ascii=False))
```

如果你使用的是 cAdvisor + Prometheus，在开启 cgroup v2 后可以直接关注容器级别的读写字节增量指标，以及宿主机节点导出器 `node_exporter` 暴露的 PSI 指标（`node_pressure_io_waiting_seconds_total`）。

### 6.3 宿主机IO延迟与PSI告警

传统的 `%util` 在多队列 NVMe 盘上经常失真（盘显示 100% 忙，其实远没跑满；或者延迟已飙高，但 `%util` 只有 50%）。

结合 PSI 指标和实际读写延迟配置告警，误报率会低很多：

| 告警指标 | 采集路径 | 健康参考 | 严重告警阈值 |
| :--- | :--- | :--- | :--- |
| PSI `some avg10` | `/proc/pressure/io` | < 2% | > 15%（持续 3 分钟） |
| PSI `full avg10` | `/proc/pressure/io` | < 0.5% | > 5%（持续 2 分钟） |
| NVMe 写延迟 P99 | `iostat -xz` / exporter | < 5 ms | > 25 ms（持续 3 分钟） |
| 脏页总量 `Dirty` | `/proc/meminfo` | < 100 MB | > `dirty_bytes` 的 80% |
| `dockerd` 写速率 | `docker.service` `io.stat` | < 10 MB/s | > 60 MB/s（疑似日志风暴） |

其中 `full avg10` 最具杀伤力：它表示过去 10 秒内，有百分之多少的时间**所有非空闲任务都在等待 IO 而无法推进**。一旦它超过 5%，用户通常已经开始感知到明显的接口卡顿了。

## 七、页缓存回写与文件系统边界

很多运维朋友配完 `--device-write-bps` 后兴冲冲跑了个 `dd if=/dev/zero of=test.bin bs=1M count=2048`，结果发现 `dd` 居然 1 秒不到就“成功返回”，速度高达 2 GB/s！然后怀疑限流失效。

其实，这正是 Buffered IO 和文件系统边界最容易让人误解的地方。

### 7.1 为何限速后写盘依然卡顿

原因在于 `dd` 默认不带 `oflag=direct` 或 `conv=fsync`。它写进的是内核的 **Page Cache（内存页缓存）**，只要内存够大，前端 `write()` 系统调用会瞬间完成。

真正的限流发生在**内核脏页到达阈值开始向物理盘刷盘（Writeback）的那一刻**。如果你想在测试中立刻看到限速效果，必须加上 `conv=fdatasync` 或 `oflag=direct`。

反过来，如果某个备份容器疯狂写大文件且从不 `fsync`，虽然最终落盘速度被 `io.max` 压住了，但海量脏页可能迅速撑高容器内存水位，并在 `dirty_ratio` 触顶时触发全局同步回写（Direct Reclaim / Throttle），依然可能短时拖慢同节点其他进程。

### 7.2 不同文件系统回写差异

cgroup v2 对 Buffered IO 的异步回写记账，高度依赖内核配置（`CONFIG_CGROUP_WRITEBACK=y`）以及底层文件系统支持：

- **ext4 和 btrfs**：对 cgroup v2 异步回写支持最为成熟，绝大多数 4.15+ / 5.x 内核都默认良好工作。
- **XFS**：早期 4.x 内核对 cgroup writeback 支持不完整，升级到 5.10+ / 5.15+ 内核后表现已经稳定很多。但要注意 XFS 日志（journal）元数据提交属于共享路径，极端小文件狂写仍可能产生局部锁竞争。
- **tmpfs / 某些网络文件系统**：不走常规块设备回写路径，`io.max` 对它们基本无效；如果挂载了 NFS 或本地 tmpfs，必须改用配额或应用层限速。

### 7.3 直通读写与同步取舍

对于不同特征的业务容器，我通常建议按写入模式做针对性取舍：

- **备份、日志打包、离线归档**：尽量在应用层采用低速流式写入，或者挂载 `io.max` 限制并搭配较低的内核脏页比例（例如调小 `vm.dirty_background_bytes` 与 `vm.dirty_bytes`），防止一次攒出几个 GB 的脏页洪峰。
- **MySQL / PostgreSQL 等核心库**：通常自身使用 Direct IO 或严格控制 `fsync` 频率，不建议对其随意加过紧的 `io.max` 硬上限（容易卡死 Checkpoint 导致主从延迟暴增），更适合靠独立磁盘或高 `io.weight` 保障优先级。

## 八、六个高频坑与上线前检查清单汇总

最后把我们在容器生产节点落地 cgroup v2 IO 限流时踩过的六个高频坑，以及变更前必须逐项核对的清单整理出来，方便团队直接复用。

### 8.1 线上踩过的六个高频坑

下面六类问题几乎涵盖了 90% 的“配了限流却还是被拖垮”事故：

| 序号 | 高频坑表现 | 根本原因 | 正确做法 |
| :--- | :--- | :--- | :--- |
| 1 | 限流后容器疯狂打日志仍爆盘 | `stdout/stderr` 由 `dockerd` 写入，不归容器 `io.max` 管 | 配合 `daemon.json` 轮转、`non-blocking` 或换采集器 |
| 2 | 设置 `blkio-weight` 完全没效果 | NVMe 默认调度器为 `none`，不支持权重抢占分配 | 切用 `io.max` 硬限速，或评估开启支持的调度器 |
| 3 | 指定 `/dev/nvme0n1p1` 报错或失效 | cgroup 需填写整盘设备节点而非具体分区 | 用 `lsblk` 查 `TYPE=disk` 的整盘路径与 `MAJ:MIN` |
| 4 | `dd` 测速远超配置的 BPS 上限 | 普通写入先落 Page Cache，未触发异步回写或直通 | 测试加 `oflag=direct` 或 `conv=fsync` 验证真落盘 |
| 5 | `docker update` 改 BPS 报不支持 | CLI 目前不支持热更新 `--device-write-bps` | 应急直接写 `io.max` 文件，事后固化至 Compose |
| 6 | 混部单盘限死备份仍卡核心库 | 元数据/Journal/SSD GC 共享物理盘通道 | 核心库与归档备份物理拆盘，软件限流做双保险 |

### 8.2 灰度与上线前检查清单

向生产节点推广磁盘 IO 限流之前，建议按以下七项逐一过检：

| 类别 | 检查项 | 验收标准 |
| :--- | :--- | :--- |
| 环境确认 | cgroup v2 与内核版本 | `stat -fc %T /sys/fs/cgroup` 返回 `cgroup2fs` |
| 驱动一致 | Docker Cgroup Driver | 与 systemd 保持一致（`native.cgroupdriver=systemd`） |
| 设备定位 | 数据盘整盘设备号 | 核对 `/var/lib/docker` 与数据卷对应的 `MAJ:MIN` |
| 调度策略 | 块设备 IO 调度器 | 确认当前是 `none`、`mq-deadline` 还是 `bfq` |
| 日志保护 | 全局 `daemon.json` 配置 | 已配置 `max-size`、`max-file` 与 `mode: non-blocking` |
| 实测验收 | `fio` 压测与 `io.stat` 核对 | 被限容器稳压在目标阈值，同节点业务延迟平稳 |
| 观测告警 | PSI 与宿主机脏页水位 | 接入 `some/full avg10`、P99 写延迟和 `dockerd` 速率 |

### 8.3 突发故障时的应急解除步骤

若参数过紧影响批处理窗口，无需重启节点。直接向容器 `io.max` 写入 `259:0 rbps=max wbps=max riops=max wiops=max` 即可秒级解除，零中断恢复。

事后结合 `io.stat` 和 PSI 曲线将上限回调至实测吞吐的 20%～30%，并固化回 Compose 配置。把 `io.max`、日志轮转与物理拆盘做好，才能彻底告别半夜 `iowait` 报警。
