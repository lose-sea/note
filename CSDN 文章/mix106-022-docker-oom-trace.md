# Docker 容器 OOM 排查实战：dmesg 与 cgroup 内存事件

> 服务上线第 3 天，一个内存需求只有 512MB 的 Java 容器突然每 40 分钟就重启一次，`docker ps` 显示状态里却只写了 `Exited (137)`。
> 应用日志干干净净，GC 日志里也没有 `OutOfMemoryError`，差点被当成宿主机硬件故障去换机器。
> 直到把 `dmesg` 时间戳和 cgroup 内存事件逐行对齐，才锁定是容器限制触发内核 OOM Killer，而真正的元凶藏在 JVM 堆外内存与页缓存叠加里。

## 一、故障复盘：容器反复重启排查

那天早上 9 点 20 分，监控平台接连弹出三条告警：订单聚合服务容器 30 分钟内重启 4 次，期间通过客户端请求超时率冲到 28%。运维第一反应是应用代码内存泄漏，但拉出业务日志后发现最后一条正常日志离容器退出只有 700 毫秒，根本来不及打印异常栈。

当时的部署规格是宿主机 64GB 内存、容器上限设置为 `mem_limit: 1g`，服务本身是一个带本地缓存与批处理的 Java 微服务，平时进程 RSS 稳定在 650MB 左右。表面上看，1GB 限制留了 350MB 余量，怎么看都不该连续被杀。

实际到宿主机执行 `docker inspect` 后才发现端倪：容器的 `OOMKilled` 字段为 `true`，退出码 137 对应 `SIGKILL`。这说明进程不是自己抛出 Java 异常退出的，而是被 Linux 内核的 OOM Killer 强行终结了。

```bash
# 1. 查看最近三次退出详情，确认是否 OOMKilled
docker inspect order-agg-7f9 --format '{{json .State}}' | jq '{Status,OOMKilled,ExitCode,FinishedAt,Memory}'

# 2. 从内核日志提取 OOM 事件，并按容器 PID 关联
sudo dmesg -T | grep -E "oom-kill|invoked oom-killer|Killed process" | tail -n 20

# 3. 查看 kubelet/journald 中与容器重启对应的系统记录
journalctl -k --since "2026-12-20 09:00:00" | grep -i "Memory cgroup out of memory"
```

### 1.1 现场现象与业务影响

从业务侧看，容器刚好卡在凌晨定时报表与整点活动预热重叠的窗口重启。JVM 刚启动时元空间和线程池占用较低，随着 40 分钟内缓存预热，进程的匿名内存与文件页缓存同时爬坡。

更麻烦的是，这个服务没有优雅关闭钩子，被 `SIGKILL` 瞬间杀掉后，一批正在投递到下游的消息被重复消费，虽然下游做了幂等兜底，但短时间内还是造成了 12 万次重复校验。

### 1.2 首轮排查踩过的弯路

复盘时我发现，第一次排查之所以卡了两个小时，是因为只盯着 `docker stats` 看的瞬时内存。`docker stats` 刷新间隔是 1 秒，且把页缓存也单独列了出来，峰值瞬间常常抹过去，看不出来到底是堆内存爆了还是别的内存超了。

第二个误区是看到应用日志里没有 `java.lang.OutOfMemoryError` 就排除了内存问题。容器级 OOM 和 JVM 堆内 OOM 是两套完全不同的机制，前者由内核根据 cgroup 记账直接杀进程，JVM 根本没有机会捕获和写 heap dump。

第三个弯路是直接用 `docker logs` 查报错，其实容器被 OOM Killer 杀死时往往只打印一行重启提示，真正的死因永远记录在宿主机内核环形缓冲区 `dmesg` 以及 cgroup 的 `memory.events` 文件里。

## 二、容器退出码与内核日志甄别

容器无故退出时，第一步不是猜测，而是把退出码与内核信号对上号。容器主进程收到不同信号或退出码，背后对应的排查路径完全不同，混为一谈只会浪费时间。

在 Linux 信号体系里，`128 + 信号编号` 是最常见的退出现象：`SIGKILL` 是 9，对应 137；`SIGTERM` 是 15，对应 143；`SIGSEGV` 是 11，对应 139 或 134 等。看到 137 就要立刻把怀疑重点放到 OOM Killer 或人为强杀上。

| 退出码 | 常见原因 | 是否可能为 OOM | 核心排查入口 |
| --- | --- | --- | --- |
| 137 | `SIGKILL`，内核 OOM Killer 或外部 `kill -9` | 高概率，优先排查 | `docker inspect`、`dmesg`、cgroup 事件 |
| 139 | `SIGSEGV` 段错误，空指针或本地库越界 | 偶尔伴随内存越界 | 核心转储文件、`dmesg` 段错误记录 |
| 134 | `SIGABRT` 主动中止，如 glibc 断言或 MALLOC 异常 | 中等可能，主进程主动退出 | 应用 stderr 日志、崩溃栈 |
| 143 | `SIGTERM` 正常终止请求 | 偶发超时清理超窗 | 编排平台事件、应用关闭日志 |
| 1 | 应用自身退出码，如未捕获异常或配置错误 | 低概率 | 容器主进程标准输出与错误日志 |

### 2.1 退出码 137 与信号含义

需要特别警惕的是，137 并不百分之百等于 OOM。我曾经排查过一起“伪 OOM”事故，最后发现是宿主机某条定时清理脚本误匹配了进程名，直接发 `kill -9` 把业务容器干掉了。

区分两者的关键看内核日志里有没有 `Memory cgroup out of memory` 或 `Killed process ... (oom-kill)`。如果只有 `docker inspect` 里 `OOMKilled=true`，但 `dmesg` 完全空白，就要去查宿主机审计日志或编排平台的驱逐记录。

### 2.2 间歇重启与服务假死

还有一种比直接重启更折磨人的现象，就是容器没有退出，但存活探针请求超时、接口响应变成两秒以上。这种情况通常发生在容器达到内存高水位但还没彻底触顶的阶段。

内核和 cgroup 会先频繁进入直接回收 `direct reclaim`，同步把干净的页缓存刷回磁盘或回收映射页。回收期间应用线程会被阻塞在缺页分配上，表现为 CPU 不高、日志卡顿、GC 耗时反而正常，非常容易被误判成下游慢。

## 三、cgroup 内存指标文件对照解读

容器内存限制本质上是靠 Linux cgroup 实现的记账与强制回收。不同内核版本的宿主机，cgroup v1 和 cgroup v2 暴露的文件路径与字段差异很大，看错文件往往得出完全相反的结论。

### 3.1 cgroup v1 关键指标

在 cgroup v1 环境里，容器内存信息通常挂在宿主机 `/sys/fs/cgroup/memory/docker/<container-id>/` 目录下。最关键的文件是 `memory.stat`、`memory.usage_in_bytes`、`memory.limit_in_bytes` 和 `memory.failcnt`。

其中 `memory.failcnt` 非常值得关注，它统计的是达到内存限制并触发分配失败的累计次数。如果这个数字在容器启动后持续增长，即便服务还没被杀，也说明已经在反复碰上限，只是暂时靠回收苟活。

另外 `memory.stat` 里的 `cache`、`rss`、`rss_huge`、`active_file`、`inactive_file` 要分开看。页缓存 `cache` 统计在总用量里，但大多数文件页在内存紧张时可以被内核回收，并非真正的应用泄漏。

### 3.2 cgroup v2 迁移差异

升级到 cgroup v2 后，路径变为 `/sys/fs/cgroup/system.slice/docker-<id>.scope` 或 K8s 下的 `kubepods/burstable/...`，文件结构更清爽，核心文件是 `memory.current`、`memory.max`、`memory.events` 和 `memory.pressure`。

`memory.events` 里的字段比 v1 的 `failcnt` 更全，除了 `max` 撞顶次数，还有 `oom`、`oom_kill` 以及 `high` 水位触发次数。很多时候还没撞到 `max`，只要频繁撞 `high`，就会明显拖慢应用延迟。

| 指标维度 | cgroup v1 文件与字段 | cgroup v2 文件与字段 | 排查意义 |
| --- | --- | --- | --- |
| 当前总用量 | `memory.usage_in_bytes` | `memory.current` | 含匿名页、页缓存、内核内核栈与共享内存 |
| 上限配置 | `memory.limit_in_bytes` | `memory.max` | 限制值为机器字长最大值时表示未设限 |
| 应用匿名内存 | `memory.stat` 中 `rss` + `rss_huge` | `memory.stat` 中 `anon` + `file` | 区分堆/堆外泄漏与可回收文件缓存 |
| 触顶与 OOM 计数 | `memory.failcnt`、`oom_control` | `memory.events` 中 `max/oom_kill` | 快速确认是否发生真实 OOM 与回收压力 |
| 内存压力与水位 | `memory.stat` 的 `pgmajfault` | `memory.pressure`、`memory.high` | 识别未 OOM 但已抖动导致延迟飙升的假死 |

```bash
# 统一巡检脚本：自动兼容 cgroup v1 与 cgroup v2 读取容器内存现场
CID=$(docker inspect -f '{{.Id}}' order-agg-7f9)
CG_DIR="/sys/fs/cgroup"

if [[ -f "$CG_DIR/memory.max" ]]; then
  echo "[cgroup v2] path=$(readlink -f /proc/1/cgroup)"
  CUR=$(cat "$CG_DIR/memory.current")
  MAX=$(cat "$CG_DIR/memory.max")
  echo "current_bytes=$CUR max_bytes=$MAX"
  grep -E "^(anon|file|file_mapped|kernel|slab) " "$CG_DIR/memory.stat"
  cat "$CG_DIR/memory.events"
else
  V1="$CG_DIR/memory/docker/$CID"
  echo "[cgroup v1] path=$V1"
  cat "$V1/memory.usage_in_bytes" "$V1/memory.limit_in_bytes" "$V1/memory.failcnt"
  grep -E "^(cache|rss|mapped_file|total_rss) " "$V1/memory.stat"
fi
```

## 四、dmesg 与内核事件链路还原

cgroup 文件告诉我们“碰到了上限”，`dmesg` 则告诉我们“是谁、在什么时候、因为哪块内存被谁杀掉的”。还原内核 OOM 事件时，一定要带着时间偏移和容器 PID 命名空间一起看。

### 4.1 时间线关联 PID 与容器

很多新手在 `dmesg` 里搜容器短 ID 搜不到，原因在于内核日志里打印的是宿主机侧 PID，也就是 `ns_pid`，而不是容器内部看到的 PID 1。解决办法是先通过 `docker inspect` 拿到宿主机 PID，或者按进程名与内存节点信息匹配。

同时要注意 `dmesg -T` 的本地时间可能和容器日志存在时区或 NTP 漂移。我们在故障复盘时直接用了 `journalctl -k -o short-iso` 并打印 UTC 时间，和 Prometheus 的 ISO 时间戳严格对齐，误差控制在了 200ms 内。

### 4.2 oom_kill 日志拆解

把事故现场抓到的 `dmesg` 片段拿出来看，关键信息藏得并不深。最核心的三行分别是触发者 `Task in ... killed as a result of limit of ...`、内存节点统计 `anon-rss / file-rss` 以及最终被杀进程的 `total-vm / anon-rss`。

只要对照这三行，就能一眼看出究竟是堆内存暴涨，还是页缓存把容器顶穿。我们在事故日志里看到 `anon-rss:846520kB`、`file-rss:112860kB`，总和几乎贴着 1GB 限制（约 959600kB），而其中匿名内存已经高达 826MB。

```text
[582914.233112] Memory cgroup out of memory: Killed process 24817 (java) total-vm:6841200kB, anon-rss:846520kB, file-rss:112860kB, shmem-rss:0kB, UID:1000 pgtables:1892kB oom_score_adj:999
[582914.233488] oom_reaper: reaped process 24817 (java), now anon-rss:0kB, file-rss:0kB, shmem-rss:0kB
[582914.234010] Tasks state (memory values in pages):
[582914.234010] [  pid  ]   uid  tgid total_vm      rss pgtables_bytes swapents oom_score_adj name
[582914.234011] [  24817]  1000 24817  1710300   239870     773632         0           999 java
[582914.234012] Memory cgroup stats for /system.slice/docker-8f21c9a4e77d.scope:
[582914.234013] anon 212992000 file 28672000 kernel_stack 1638400 slab 18432000 sock 2048000
```

### 4.3 区分宿主机与容器级内存压力

从日志里的路径 `/system.slice/docker-8f21c9a4e77d.scope` 就能确认，这次是 cgroup 级 OOM，而不是宿主机全局内存耗尽。如果是宿主机级 OOM，日志里不会出现具体的 `Memory cgroup out of memory`，而是直接在全局节点上打印 `Out of memory: Killed process`。

这两者的治理思路截然不同：宿主机级需要扩容或限制所有容器的总配额总和不超过物理内存的 80%；容器级则说明宿主机还有空闲内存，但该容器的内部预算分配不合理。

```mermaid
flowchart TD
    A["容器异常退出或延迟飙升"] --> B["docker inspect 查 ExitCode 与 OOMKilled"]
    B -->|"ExitCode=137 / OOMKilled=true"| C["journalctl -k / dmesg 检索 Memory cgroup"]
    B -->|"ExitCode 正常但响应变慢"| D["读取 memory.pressure 与 direct reclaim 指标"]
    C --> E{"日志是否含 cgroup 路径"}
    E -->|"包含 docker-xxx.scope"| F["容器级 OOM：核对 anon-rss 与 file-rss"]
    E -->|"无 cgroup 路径"| G["宿主机级 OOM：排查超卖与系统进程"]
    F --> H{"anon-rss 占比是否超 80%"}
    H -->|"是"| I["堆/堆外/线程栈或内存泄漏分析"]
    H -->|"否，file-rss 高"| J["日志与临时文件写入过大，限制 tmpfs/挂载"]
    D --> K["提高 memory.high 或排查同步回收阻塞点"]
```

## 五、区分宿主机与容器级内存压力

很多团队做内存告警时，只给宿主机建了 `memory.available` 告警，忽略了对容器维度的指标采集。结果宿主机看起来还剩 28GB 空闲内存，业务容器却因为撞到了自己的 `1g` 限制而反复被杀。

### 5.1 宿主机总内存与回收水位

在 Linux 内核里，虽然文件页缓存会优先被回收，但当容器内存在大量匿名内存叠加 tmpfs 共享内存时，内核无法通过刷脏页把它们释放。一旦匿名内存逼近 limit，内核只能杀掉占用最大的进程来释放页面。

因此我们要求所有宿主机都配置 `vm.min_free_kbytes`（8C 机器设 512MB，避免回收线程饥饿），并明确禁止在生产容器中默认挂载大容量 `/dev/shm`，防止 Java 或 Python 多进程共享内存直接吃满容器限额。

### 5.2 嵌套容器与子进程统计

另一个常见盲区是容器内的子进程和 Worker 进程。比如容器入口是 `bash` 启动脚本，里面又启动了 Supervisor、Nginx 和 Java 三个进程，cgroup 会把它们的总内存算在同一个桶里。

如果只看 `ps aux` 里的主进程 RSS，很容易漏掉僵尸子进程或缓存目录占用的页内存。排查时必须把 `memory.stat` 里的 `anon`、`file` 和 `kernel` 三项相加核对是否接近 `memory.current`，避免漏账。

## 六、内存限制与 JVM 堆参数协同

回到我们这次的真实事故，根因就在这节内容里。复盘发现容器里配置了 `-Xmx768m`，而容器 `mem_limit` 只有 1GB，看似留了 256MB，实际上根本不够 JVM 运行时的非堆开销。

### 6.1 JVM 容器感知开关验证

首先，老版本 JDK 8（8u191 以前）不会自动感知容器 cgroup 限制，默认按宿主机 64GB 物理内存去估算堆和线程数，极易直接把容器顶爆。即便是较新版本，也建议显式配置 `-XX:MaxRAMPercentage=65 -XX:InitialRAMPercentage=65`，不要在生产依赖隐式探测。

其次，如果用了 `-XX:+UseParallelGC` 或 G1GC，每个 GC 线程都需要栈内存，加上 Metaspace、CodeCache、DirectByteBuffer、本地库和线程栈，768MB 的堆很容易叠加出 180MB 到 260MB 的额外开销。

### 6.2 非堆内存与本地缓存预算

我们的服务还加载了本地文件缓存与压缩字典，运行 30 分钟后文件页缓存涨了 112MB，加上堆内对象 768MB 和元空间与直接内存 90MB，总占用直逼 970MB，终于撞上了 1GB 的天花板。

清楚了真实占用分布后，我们把容器内存上限从 1GB 提升到 1.5GB，同时把 `-Xmx` 调整为 900MB，并显式设置 `-XX:MaxDirectMemorySize=128m` 和 `-XX:MaxMetaspaceSize=192m`，把最坏峰值压在了 1.28GB 以内。

| 内存分段 | 事故前配置 | 实际峰值占用 | 事故后预算 | 管控要点 |
| --- | --- | --- | --- | --- |
| 容器整体 Limit | 1024MB | 1024MB（撞顶） | 1536MB | 预留至少 20% 非堆与页缓存余量 |
| JVM 堆 `-Xmx` | 768MB | 764MB | 900MB | 占容器 Limit 约 58% 至 65% |
| Direct + 线程栈 + CodeCache | 未显式限制 | 约 165MB | 限额 240MB | 显式设置 `MaxDirectMemorySize` 防止无节制申请 |
| Metaspace 与本地库 | 未限额 | 约 78MB | 限额 160MB | 开启 `MaxMetaspaceSize` 尽早暴露动态类膨胀 |
| 文件页缓存与临时文件 | 无管控 | 约 112MB | 预算 120MB | 日志轮转与本地缓存目录设上限并定期清理 |

## 七、根因根治：限流与内存治理策略

调大限制和收紧堆参数只是止血，要让长期运行稳定，还必须建立内存趋势巡检和防抖保护。我们在修复这次事故后，顺手给全部核心容器补齐了一套自动巡检脚本和运行约束。

### 7.1 内存上限留白与压测标定

这条铁律现在写进了部署规范：任何容器上线前，都需要用生产等比例数据跑满 2 小时压测，记录下 `anon` 稳定值与最高峰，再额外留出 25% 的安全缓冲来确定 `mem_limit`。

对于 Java 服务，统一采用“Limit = 堆上限 / 0.6”的经验公式做初值，再结合实际压测微调；对于 Python 或 Go 这类非 JVM 容器，要重点警惕 `mmap` 大文件映射、多线程栈扩张与 C 扩展库泄漏，同样需要预留至少 20% 的安全余量，切忌照搬开发环境的宽松配置。

下面是我们在运维巡检工具里落地的容器现场采集片段，把容器状态、cgroup 事件与内核日志串在一起核对，避免单看某一个来源得出片面结论。

```python
import json, subprocess

def inspect_container_state(container: str) -> dict:
    raw = subprocess.check_output(["docker", "inspect", container], text=True)
    info = json.loads(raw)[0]
    state = info["State"]
    return {
        "cid": info["Id"][:12],
        "state": state.get("Status"),
        "oom_killed": state.get("OOMKilled", False),
        "exit_code": state.get("ExitCode"),
        "memory_bytes": state.get("Memory") or 0,
    }
```

只有把退出状态拿全之后，再继续读取宿主机侧 cgroup 计数，才能判断这次重启是刚刚发生的容器级 OOM，还是历史累计计数导致的误报。

```python
import re, subprocess

def collect_cgroup_and_dmesg(cid: str, full_id: str) -> dict:
    events_path = f"/sys/fs/cgroup/system.slice/docker-{full_id}.scope/memory.events"
    try:
        kv = dict(line.split() for line in open(events_path, encoding="utf-8"))
        oom_kills, max_hits = int(kv.get("oom_kill", 0)), int(kv.get("max", 0))
    except FileNotFoundError:
        oom_kills, max_hits = -1, -1
    dmesg = subprocess.check_output(["dmesg", "-T"], text=True, stderr=subprocess.DEVNULL)
    hits = re.findall(rf"Killed process.*{cid[:8]}", dmesg)
    return {"cg_oom_kill": oom_kills, "cg_max_hits": max_hits, "dmesg_refs": len(hits)}
```

### 7.2 页缓存回收与 OOM 告警

生产容器里，我们把日志和临时文件目录全部改成了宿主机绑定卷并加上了 logrotate，避免容器可写层被大量临时文件撑满，进而把有限的容器内存额度浪费在不可取回的脏页上。

告警规则也从“事后发现容器已经重启”升级为“提前预警”。当 `memory.current / memory.max` 连续 3 分钟超过 0.85，或者 `memory.events` 的 `high` 计数 5 分钟内增长超过 50，就直接通知值班同学介入排查。

```yaml
groups:
  - name: container_memory_oom_rules
    rules:
      - alert: ContainerMemoryNearLimit
        expr: container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.85
        for: 3m
        labels: { severity: warning }
      - alert: ContainerOOMKilled
        expr: increase(container_memory_oom_events_total[5m]) > 0
        for: 1m
        labels: { severity: critical }
      - alert: ContainerHighPressure
        expr: rate(container_memory_high_events_total[5m]) > 0.2
        for: 2m
        labels: { severity: warning }
```

```yaml
# Docker Compose 生产内存约束与 JVM 参数协同基线
services:
  order-agg:
    image: registry.internal/order-agg:2.8.4
    deploy:
      resources:
        limits:
          memory: 1536M
          cpus: "2.0"
        reservations:
          memory: 1024M
    memswap_limit: 1536M
    shm_size: "64m"
    environment:
      JAVA_TOOL_OPTIONS: >-
        -XX:MaxRAMPercentage=58
        -XX:InitialRAMPercentage=58
        -XX:MaxMetaspaceSize=192m
        -XX:MaxDirectMemorySize=128m
        -XX:+ExitOnOutOfMemoryError
```

需要特别提醒的一行配置是 `memswap_limit: 1536M`。当它和 `memory` 相等时，意味着禁用 Swap，避免容器在极限状态下疯狂换页把宿主机 IO 拖死；把它写死在编排文件里，比指望宿主机全局 `vm.swappiness` 更可控。

至于镜像构建侧，我们也在基础镜像里统一加上了健康探针与信号透传，确保 Java 进程作为 PID 1 能正确响应 `SIGTERM` 做优雅停机，避免升级发布时也出现类似 137 的伪 OOM 误报。

```dockerfile
FROM eclipse-temurin:17-jre-jammy
RUN groupadd -r app && useradd -r -g app -u 1000 app
WORKDIR /opt/app
COPY --chown=app:app target/order-agg.jar /opt/app/order-agg.jar
USER 1000
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=58 -XX:MaxDirectMemorySize=128m -XX:+ExitOnOutOfMemoryError"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/opt/app/order-agg.jar"]
```

## 八、六个高频坑与上线前检查清单

容器 OOM 排查最大的误区就是把“Java 堆内 OOM”和“Linux cgroup OOM”混作一谈。一通排查下来，我认为只要建立正确的日志甄别路径和内存预算意识，九成以上的容器重启都能在 15 分钟定位。

### 8.1 六个高频坑一览

下面六个坑是我们在多套生产集群里反复遇到的真实案例，按出现频率从高到低排序：

| 序号 | 高频坑点 | 典型现象 | 正确治理方法 |
| --- | --- | --- | --- |
| 1 | 只看应用日志找 OOM 报错 | 无 `OutOfMemoryError`，误以为不是内存问题 | 查 `docker inspect` 与宿主机 `dmesg`、`memory.events` |
| 2 | JVM 堆设太满，忽略非堆内存 | `-Xmx` 接近 Limit，40 分钟后必被 137 杀 | 堆占比控制在 55% 至 65%，显式限额 Direct 与 Metaspace |
| 3 | 只看 `docker stats` 瞬时值 | 错过峰值，误把页缓存当泄漏 | 采集 cgroup `memory.stat` 与 `memory.events` 时序数据 |
| 4 | 默认开启容器 Swap | OOM 前疯狂换页，阈值判定失灵且引发抖动 | 设置 `memswap_limit` 等于内存上限，禁用容器 Swap |
| 5 | 忽略 `/dev/shm` 与共享内存 | tmpfs 写满直接吃掉容器匿名内存配额 | 显式限制 `shm_size`，清理无用共享映射 |
| 6 | 不区分宿主机级与容器级 OOM | 盲目扩容机器，成本上升且问题复现 | 核对日志是否带 `Memory cgroup` 路径与容器 scope |

### 8.2 上线前检查清单

为了不让整套流程只停留在个人经验里，我们整理了一份上线前检查清单，纳入 CI 与发布审核流程：

| 检查项 | 验收标准 | 验证方式 |
| --- | --- | --- |
| 容器内存上限留白 | 压测峰值低于 Limit 的 80% | 压测 2 小时核对 `memory.current` 峰值 |
| JVM 感知与堆占比 | 堆上限占 Limit 不超过 65% | 启动日志验证容器内存感知值 |
| 非堆内存硬限额 | DirectMemory、Metaspace、线程栈有显式上限 | 核对 `JAVA_TOOL_OPTIONS` 与启动参数 |
| Swap 与共享内存 | 禁用容器 Swap，`/dev/shm` 不超过 64MB | 检查编排文件与运行时挂载信息 |
| cgroup 指标采集 | 已采集 `memory.current`、`memory.events`、`memory.pressure` | 在监控面板抽查曲线与告警 |
| 内核日志留存与演练 | `journalctl -k` 未丢失，OOM 场景已做故障注入演练 | 预发环境模拟越界触发并走通排查手册 |
