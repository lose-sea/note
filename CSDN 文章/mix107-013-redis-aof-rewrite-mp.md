# Redis 7.0 Multi-Part AOF 持久化解析：清单文件与重写机制

> Redis 7.0 对 AOF 持久化进行了底层重构，将单一 `appendonly.aof` 文件演进为基线文件、增量文件与清单文件协同管理的 Multi-Part AOF 模型。本文从单文件架构瓶颈出发，系统解析目录结构、Manifest 状态机、并发重写流程、空间估算模型、崩溃恢复语义及升级实践。

## 一、单文件 AOF 架构的演进背景

在 Redis 7.0 之前，AOF 持久化将全部写命令追加到单个文件 `appendonly.aof` 中。随着数据持续更新，文件体积不断膨胀，系统必须周期性执行 `BGREWRITEAOF` 进行压缩重写。

单文件模型在重写期间面临根本矛盾：子进程正在基于内存快照生成新文件，主进程仍在持续处理外部写请求。为避免丢失重写窗口期的新增写入，旧架构引入了内存重写缓冲区与管道传输，进而衍生出三类典型瓶颈。

### 1.1 重写缓冲区的内存放大

在单文件重写期间，主进程执行每条写命令时，除写入常规 `aof_buf` 以刷入旧文件外，还须额外拷贝一份到 `aof_rewrite_buf` 重写缓冲区。

在高写入吞吐或大数据集重写场景下，`aof_rewrite_buf` 会在内存中持续堆积。该开销与操作系统的写时复制（COW）开销叠加，极易推高实例内存水位，甚至触发 OOM 机制导致进程被终止。

### 1.2 磁盘写入与同步争用

单文件架构在重写窗口期存在显著的磁盘写放大。主进程不断将新增命令写入旧的 `appendonly.aof`，子进程同时向临时重写文件全量写入内存数据快照。

子进程写完快照后，主进程还需通过管道将 `aof_rewrite_buf` 中的增量数据发送给子进程再次落盘。同一份增量命令被重复写入磁盘两次，在高并发场景下会加剧磁盘 I/O 队列争用，拖慢后台 `fsync` 线程并引发主线程阻塞。

### 1.3 崩溃恢复的原子性局限

单文件重写收尾阶段，子进程退出后，主进程必须同步将剩余的 `aof_rewrite_buf` 数据追加至新文件，随后执行 `fsync` 并通过 `rename` 覆盖旧文件。

当末尾残留缓冲区较大或磁盘延迟抖动时，该同步收尾动作会直接导致主进程卡顿。此外，单文件结构难以区分历史基线与阶段增量，也不利于细粒度校验与增量备份。

| 对比维度 | Redis 6.x 单文件 AOF | Redis 7.0 Multi-Part AOF |
| --- | --- | --- |
| 持久化文件形态 | 单一 `appendonly.aof` 文件 | 基线、增量与清单多文件协同 |
| 重写增量隔离 | 依赖 `aof_rewrite_buf` 与管道传输 | 切换新序列号增量文件直接落盘 |
| 重写额外内存 | 写时复制与重写缓冲区双重叠加 | 取消重写缓冲区，仅留写时复制 |
| 增量磁盘写入 | 写入旧文件与新文件，存在双倍写放大 | 仅写新增量文件，消除重复写盘 |
| 重写收尾阻塞 | 主进程同步刷入残余缓冲，易卡顿 | 仅原子替换清单文件，开销极低 |
| 历史文件清理 | 覆盖即销毁，缺乏状态过渡管理 | 清单标为 `h` 后由后台异步删除 |

## 二、多文件 AOF 目录与文件分类

Redis 7.0 的核心改进在于将原本耦合在单一文件内的“全量基线”与“实时增量”在物理文件层面彻底解耦，并引入清单文件统一维护逻辑顺序与生命周期。

通过文件拆分，重写子进程只需专注生成新的基线文件，主进程只需将新增命令追加到新的增量文件。父子进程不再需要通过内存缓冲区或管道传递增量数据。

### 2.1 三类持久化文件职责

Multi-Part AOF 将持久化数据划分为基线文件（BASE）、增量文件（INCR）与清单文件（MANIFEST）三类，各自职责边界清晰：

- **基线文件（BASE）**：记录某一时刻全量数据集的压缩快照。开启 `aof-use-rdb-preamble yes`（默认）时为 RDB 格式；关闭时为纯 RESP 命令格式。
- **增量文件（INCR）**：顺序记录自基线创建以来的增量写命令。同一时刻只有一个活跃增量文件处于可写状态，但清单允许按序挂载多个增量文件。
- **清单文件（MANIFEST）**：纯文本元数据索引，记录当前有效的基线文件、有序增量文件列表以及待清理历史文件，是恢复与状态切换的唯一依据。

### 2.2 独立目录与命名规则

为避免多个持久化文件散落在数据根目录中，Redis 7.0 新增 `appenddirname` 参数（默认 `appendonlydir`），将全部 AOF 文件集中存放在 `dir` 下的子目录中。

内部文件命名遵循 `<appendfilename>.<seq>.<type>.<format>` 规范，其中 `<seq>` 为单调递增整数。默认配置下，基线命名为 `appendonly.aof.1.base.rdb`（或 `.base.aof`），增量命名为 `appendonly.aof.1.incr.aof`，清单固定为 `appendonly.aof.manifest`。

```mermaid
flowchart TB
    Dir["数据目录 dir/appendonlydir"] --> Manifest["清单 appendonly.aof.manifest"]
    Manifest -->|"type b (有效基线)"| Base["appendonly.aof.2.base.rdb"]
    Manifest -->|"type i (活跃增量)"| Incr["appendonly.aof.3.incr.aof"]
    Manifest -->|"type h (历史待删)"| HistB["appendonly.aof.1.base.rdb"]
    Manifest -->|"type h (历史待删)"| HistI["appendonly.aof.1.incr.aof"]
    Bio["后台 BIO 线程"] -.->|"异步 unlink"| HistB
    Bio -.->|"异步 unlink"| HistI
```

### 2.3 历史文件与状态流转

在 Multi-Part AOF 中，旧文件不会在重写结束瞬间由主线程同步执行 `unlink`。删除数 GB 级大文件可能触发文件系统块回收与元数据锁等待，从而阻塞主事件循环。

为此，Redis 7.0 引入历史类型（HISTORY）作为过渡状态。重写提交后，旧基线与旧增量在清单中被改写为 `type h`，由后台 BIO 线程异步删除物理文件，随后再清理清单中的历史条目。

## 三、清单文件格式与核心字段解析

清单文件 `appendonly.aof.manifest` 是多文件体系的元数据中枢。实例重启加载、后台重写状态提交以及损坏排查工具，均以清单文件作为入口。

清单文件体积通常仅有数百字节，完整写入、调用 `fsync` 并原子替换的系统开销极低，这使得跨多文件的状态切换具备强原子性。

### 3.1 清单条目语法与类型

清单文件为按行组织的纯文本格式，每行通过空格分隔文件名、序列号与类型三个属性，标准格式为 `file <filename> seq <seq> type <b|i|h>`。

其中 `type` 仅含三种合法值：`b` 代表当前唯一有效的基线文件；`i` 代表需要按序重放的增量文件；`h` 代表已被新基线覆盖、等待后台清理的历史文件。

```text
# 稳态下的清单内容
file appendonly.aof.1.base.rdb seq 1 type b
file appendonly.aof.1.incr.aof seq 1 type i

# 触发重写打开新增量后、子进程完成前
file appendonly.aof.1.base.rdb seq 1 type b
file appendonly.aof.1.incr.aof seq 1 type i
file appendonly.aof.2.incr.aof seq 2 type i

# 新基线原子提交后、历史清理前
file appendonly.aof.1.base.rdb seq 1 type h
file appendonly.aof.1.incr.aof seq 1 type h
file appendonly.aof.2.base.rdb seq 2 type b
file appendonly.aof.2.incr.aof seq 2 type i
```

### 3.2 序列号单调递增约束

在 Redis 源码 `aofManifest` 结构中，分别维护 `curr_base_file_seq` 与 `curr_incr_file_seq` 两个独立递增计数器。

每次打开新增量文件，增量序列号加 1；每次重写生成新基线，基线序列号加 1。若某次重写中途失败，已打开的新增量文件会继续生效，因此增量序列号大于基线序列号属于正常现象。

### 3.3 原子替换与加载校验

Redis 从不原地改写 `appendonly.aof.manifest`，以免中途断电造成元数据损坏。更新清单时，主进程先将新状态写入临时文件 `temp-appendonly.aof.manifest`。

随后，系统对临时清单执行 `fsync` 刷盘，再通过 POSIX `rename` 原子覆盖正式清单文件。无论何时崩溃，磁盘清单都处于完整的旧态或完整的新态，不会出现半截撕裂内容。

| 文件类型与状态 | 文件名示例 | 磁盘存储格式 | 重启加载行为 | 物理清理时机 |
| --- | --- | --- | --- | --- |
| 有效基线（`type b`） | `*.2.base.rdb` | RDB 快照或 RESP 全量 | 首位加载重建基线数据 | 被替代并转为 `h` 后 |
| 活跃增量（`type i`） | `*.2.incr.aof` | RESP 增量命令流 | 按清单顺序依次重放 | 重写提交后转为 `h` |
| 历史基线（`type h`） | `*.1.base.rdb` | 过期全量快照 | 直接跳过不加载 | BIO 线程或重启清理 |
| 历史增量（`type h`） | `*.1.incr.aof` | 过期增量日志 | 直接跳过不加载 | BIO 线程或重启清理 |
| 重写临时文件 | `temp-rewriteaof-bg-*` | 子进程半成品基线 | 不在清单内，直接忽略 | 失败时或重启清理 |

## 四、AOF 后台重写并发流程解析

Multi-Part AOF 的关键突破体现在 `BGREWRITEAOF` 阶段的零缓冲与零管道设计。系统将切换增量文件的动作前置至 `fork()` 之前，从而解除父子进程运行期的数据同步耦合。

### 4.1 触发条件与预检逻辑

后台重写可由 `BGREWRITEAOF` 手动触发，或由 `serverCron` 自动触发。自动触发需同时满足：当前增量总大小达到 `auto-aof-rewrite-min-size`，且相对 `aof_base_size` 的增长比例达到 `auto-aof-rewrite-percentage`。

进入重写入口后，内核首先检测是否存在运行中的 `BGSAVE` 或 AOF 重写子进程。若已有后台持久化任务运行，本次请求将被标记为 `aof_rewrite_scheduled` 并延后执行，防止并发磁盘争用。

### 4.2 切换增量文件与子进程生成

预检通过后，主进程在 `fork()` 之前关闭对当前旧增量（序列号 `N`）的写入，创建 `N+1` 号新增量文件，并立即以 `type i` 写入清单完成持久化提交。

随后主进程调用 `fork()` 派生子进程。此时子进程看到的内存状态恰好对应“旧基线 + 至 `N` 号为止的旧增量”。子进程只需将内存快照写入临时文件 `temp-rewriteaof-bg-<pid>.aof`，而主进程收到的所有新写命令直接写入 `N+1` 号增量文件。

```mermaid
sequenceDiagram
    participant M as "主进程 (Main)"
    participant I as "新增量 (Incr N+1)"
    participant C as "子进程 (Child)"
    participant MF as "清单 (Manifest)"

    M->>I: "1. 创建 seq=N+1 文件并切换写入"
    M->>MF: "2. 原子更新清单 (加入 i N+1)"
    M->>C: "3. fork() 派生重写子进程"
    par 并发执行
        M->>I: "持续追加外部新写命令"
    and
        C->>C: "输出内存快照至临时基线"
    end
    C-->>M: "4. fsync 完成并正常退出"
    M->>M: "5. 临时基线重命名为 seq=B+1"
    M->>MF: "6. 原子替换清单 (旧置 h, 新 b 生效)"
    M->>M: "7. BIO 线程异步删除 h 文件"
```

### 4.3 临时清单提交与文件清理

当主进程通过 `waitpid` 捕获子进程成功退出后，立即进入轻量提交阶段：将临时基线文件重命名为正式基线文件（如 `appendonly.aof.2.base.rdb`）。

接着构造新版清单：将旧基线及序列号不超过 `N` 的旧增量全部标记为 `type h`，登记新基线为 `type b`，保留 `N+1` 号文件为 `type i`。清单原子替换后，主进程将 `type h` 文件投递给 BIO 线程异步 `unlink`，并在清理完成后精简清单。

## 五、写时复制开销与空间增长估算

尽管 Multi-Part AOF 取消了 `aof_rewrite_buf` 内存开销，但重写仍依赖 `fork()` 机制。容量规划阶段需同步评估写时复制内存上限与重写窗口期的峰值磁盘占用。

### 5.1 内存写时复制边界分析

调用 `fork()` 时，内核仅复制页表并将共享物理页置为只读。主进程在重写窗口期修改数据时才会触发缺页中断，由内核按 4 KB 页粒度分配新物理页。

因此，额外内存消耗取决于重写耗时与被修改独立内存页的比例。若写入集中在少量热点 Key 上，COW 开销可控；若大面积随机修改离散 Key，或宿主机误开透明大页（2 MB），物理内存占用将成倍放大。

### 5.2 重写窗口期空间估算模型

重写提交前的一刻是磁盘占用的最高水位点。此时磁盘同时保存旧基线、旧增量集合、刚生成的新基线以及重写窗口期写入的新增量文件。

以下 Python 脚本基于明确标注的假设输入参数，演示单实例在一次完整重写周期内的峰值磁盘占用与建议配额推导过程。

```python
# 推导演示：假设输入参数（GB、MB/s、秒）
base_old_gb = 12.0      # 假设旧基线 12 GB
incr_old_gb = 12.5      # 假设旧增量 12.5 GB
base_new_gb = 13.0      # 假设新基线 13 GB
write_mb_s = 40.0       # 假设窗口期写入速率 40 MB/s
rewrite_sec = 90        # 假设重写耗时 90 秒
safety_factor = 1.25    # 假设预留 25% 缓冲

incr_new_gb = (write_mb_s * rewrite_sec) / 1024.0
peak_gb = base_old_gb + incr_old_gb + base_new_gb + incr_new_gb
steady_gb = base_new_gb + incr_new_gb

print(f"窗口新增量: {incr_new_gb:.2f} GB")
print(f"提交前峰值: {peak_gb:.2f} GB")
print(f"清理后稳态: {steady_gb:.2f} GB")
print(f"建议配额:   {peak_gb * safety_factor:.2f} GB")
```

在该假设输入下，重写窗口期新增量约 3.52 GB，提交瞬间峰值磁盘达 41.02 GB，约为稳态体积（16.52 GB）的 2.48 倍。叠加 1.25 安全系数后，磁盘最小配额应不低于 51.3 GB。

### 5.3 重写失败与限流重试机制

若磁盘写满或子进程被终止导致重写失败，主进程仅需删除残缺临时基线。因 `N+1` 号增量文件已在 `fork()` 前记入清单，历史与新增数据链条保持完整，不会发生数据丢失。

为防止底层故障期间频繁重试不断制造碎片化 `incr` 文件，Redis 7.0 内置了失败限流机制：当连续重写失败达到默认上限（3 次）后，系统自动进入 60 秒冷却退避期并记录警告日志，避免无休止生成空增量文件。

## 六、崩溃恢复机制与数据一致性保障

持久化设计的根本目标是在异常断电或进程崩溃后准确重建状态。Multi-Part AOF 借助清单原子替换机制，使多文件启动恢复成为可预测的确定性过程。

### 6.1 启动加载顺序与校验流程

开启 `appendonly yes` 的 Redis 7.0 实例启动时，首先读取 `dir/appenddirname` 下的 `appendonly.aof.manifest`。若目录与清单均不存在且无旧单文件可升级，则初始化空白基线与初始增量。

解析清单后，启动流程按以下固定顺序执行恢复：

1. 校验清单语法、序列号连续性及全部 `type b`、`type i` 对应物理文件的存在性。
2. 优先加载 `type b` 基线文件。若文件头为 `REDIS` 魔数则调用 RDB 解析器高速载入，否则按 RESP 命令逐条重放。
3. 严格按清单出现顺序，依次打开并重放所有 `type i` 增量文件，还原基线之后的全部写入。
4. 数据加载完成后，清理清单残留的 `type h` 条目及目录内孤立的 `temp-rewriteaof-*` 临时文件。

### 6.2 异常断电场景下的恢复路径

按重写周期内不同时间切点分析断电后的恢复一致性：

- **切换新增量并提交清单前断电**：磁盘保持原有稳态，重启加载旧基线与旧增量，数据无损。
- **子进程写临时基线期间断电**：临时基线未进清单，但 `N+1` 号增量已在清单中。重启按“旧基线 -> 旧增量 `N` -> 新增量 `N+1`”完整恢复，同时清理临时基线。
- **新基线重命名后、新清单替换前断电**：正式清单仍指向旧态，重启仍沿旧链条恢复，孤立新基线被忽略。
- **新清单替换后、历史文件删除前断电**：正式清单已切换至新基线并标旧文件为 `h`，重启直接跳过 `h` 文件并在加载后补齐清理。

### 6.3 损坏截断与修复工具用法

宿主机异常掉电可能导致活跃增量文件末尾出现残缺命令。`aof-load-truncated yes`（默认）模式下，Redis 启动时自动截断末尾半截命令并告警；若文件中间字节损坏，则需借助 `redis-check-aof` 修复。

Redis 7.0 升级后的 `redis-check-aof` 支持直接指定清单文件执行全链校验。若配置开启 `aof-timestamp-enabled yes`，还支持通过 `--truncate-to-timestamp` 按秒级时间戳回档。

```bash
# 1. 校验清单关联的全部基线与增量文件
redis-check-aof /var/lib/redis/appendonlydir/appendonly.aof.manifest

# 2. 对末尾截断或异常链条执行修复（操作前先备份整个目录）
redis-check-aof --fix /var/lib/redis/appendonlydir/appendonly.aof.manifest

# 3. 单独校验某一份增量文件
redis-check-aof /var/lib/redis/appendonlydir/appendonly.aof.3.incr.aof

# 4. 开启时间戳后，按指定 Unix 时间戳执行截断演示
redis-check-aof --truncate-to-timestamp 1767000000 \
  /var/lib/redis/appendonlydir/appendonly.aof.manifest
```

执行 `--fix` 前务必冷备整个 `appendonlydir` 目录，避免直接截断导致原本可人工抢救的后续日志永久丢失。

## 七、版本升级迁移与关键参数配置

从 Redis 6.x 升级至 7.0 时，Multi-Part AOF 提供了自动原地迁移能力，但在回滚兼容性、核心参数调优与容器卷挂载方面存在明确约束边界。

### 7.1 旧版单文件平滑升级

当 Redis 7.0 启动并发现 `dir` 根目录存在旧版单一 `appendonly.aof`，且 `appendonlydir` 尚不存在时，内核会自动触发原地升级流程。

服务端会自动创建 `appendonlydir` 目录，将旧单文件迁入并重命名为首个基线文件（依头部格式定为 `.1.base.rdb` 或 `.1.base.aof`），随后自动生成 `appendonly.aof.manifest` 并新建 `1` 号增量文件承接新写入。

需要重点关注**版本降级不兼容**问题。Redis 6.x 无法解析多文件目录与清单结构，若升级后需回退至 6.x，不能直接挂载该目录，而应通过 `BGSAVE` 导出兼容 RDB 或借主从同步重建旧版持久化文件。

### 7.2 持久化核心参数调优参考

生产环境中应根据数据一致性等级、内存规模与磁盘 I/O 能力组合配置核心参数，以下为典型配置参考：

```text
# 启用 Multi-Part AOF 及目录命名
appendonly yes
appenddirname "appendonlydir"
appendfilename "appendonly.aof"

# 兼顾吞吐与安全的每秒刷盘模式
appendfsync everysec
no-appendfsync-on-rewrite no

# 开启 RDB 混合基线以加速重启加载
aof-use-rdb-preamble yes

# 自动重写触发阈值
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 256mb

# 截断容忍与时间戳注解开关
aof-load-truncated yes
aof-timestamp-enabled no
```

关键参数的默认值与选型边界汇总如下表：

| 配置参数 | 默认值 | 核心作用 | 生产调优与边界参考 |
| --- | --- | --- | --- |
| `appenddirname` | `appendonlydir` | 多文件专属子目录名 | 保持默认，避免与备份临时目录重名 |
| `appendfsync` | `everysec` | 增量文件刷盘频率 | 常规用 `everysec`；强一致选 `always` 但吞吐受限 |
| `no-appendfsync-on-rewrite` | `no` | 重写时是否跳过刷盘 | 磁盘 I/O 充裕时保持 `no`；极端抖动可权衡 `yes` |
| `aof-use-rdb-preamble` | `yes` | 基线是否用 RDB 格式 | 推荐保持 `yes`，兼顾压缩率与加载速度 |
| `auto-aof-rewrite-percentage` | `100` | 增量增长触发比例 | 默认 100%；磁盘紧张可下调至 60～80 |
| `auto-aof-rewrite-min-size` | `64mb` | 触发重写最小增量 | 中大型实例建议调至 `256mb`～`512mb` |
| `aof-timestamp-enabled` | `no` | 写入 `#TS:` 时间戳 | 有按秒回档需求时开启，需确认解析工具兼容 |

### 7.3 容器化部署目录挂载规范

在 Docker 或 Kubernetes 环境中部署 Redis 7.0 时，持久化存储卷必须挂载至 `dir` 根目录（如 `/data`），切勿使用单文件绑定挂载去映射原先的 `/data/appendonly.aof`。

Multi-Part AOF 会在 `dir` 下动态创建 `appendonlydir` 并高频执行原子重命名与文件增删。单文件挂载既无法持久化子目录，也会在原子 `rename` 时触发跨文件系统 `EXDEV` 报错。

```yaml
services:
  redis-master:
    image: redis:7.2-alpine
    container_name: redis-mp-aof
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    ports:
      - "6379:6379"
    volumes:
      - ./conf/redis.conf:/usr/local/etc/redis/redis.conf:ro
      - redis_data:/data
    restart: unless-stopped

volumes:
  redis_data:
```

此外，宿主机应禁用 Linux 透明大页（THP）并配置 `vm.overcommit_memory=1`，降低重写期间写时复制内存放大及 `fork()` 分配失败风险。

## 八、运维监控指标与上线检查清单

上线运行后，需围绕重写成功率、刷盘延迟、目录文件数与写时复制内存占比建立完整观测机制，及时发现磁盘瓶颈或连续重写失败隐患。

### 8.1 关键运行指标采集与告警

日常巡检可通过 `redis-cli INFO persistence` 获取持久化实时状态，并配合目录命令核查物理文件与清单条目的一致性。

```bash
# 1. 查询持久化核心状态、重写耗时与写时复制体积
redis-cli INFO persistence | grep -E \
  "aof_enabled|aof_rewrite|aof_last|aof_current_size|aof_base_size|aof_delayed_fsync"

# 2. 核查多文件目录内文件体积与数量
ls -lh /var/lib/redis/appendonlydir/

# 3. 查看清单内容，确认 type b / type i 条目正常收敛
cat /var/lib/redis/appendonlydir/appendonly.aof.manifest
```

在接入 Prometheus 与 Redis Exporter 监控时，可参考以下 JSON 结构配置核心告警规则（下列阈值为通用假设输入，部署时需按硬件磁盘性能校准）：

```json
{
  "alert_group": "redis_multipart_aof",
  "rules": [
    {
      "name": "RedisAofBgrewriteFailed",
      "metric": "redis_aof_last_bgrewrite_status",
      "condition": "== 0",
      "severity": "critical"
    },
    {
      "name": "RedisAofDelayedFsyncSpike",
      "metric": "increase(redis_aof_delayed_fsync_total[5m])",
      "condition": "> 5",
      "severity": "warning"
    },
    {
      "name": "RedisAofCowMemoryHigh",
      "metric": "redis_aof_last_cow_size_bytes / redis_memory_max_bytes",
      "condition": "> 0.25",
      "severity": "warning"
    }
  ]
}
```

若监控发现清单内长期堆积多个 `type i` 增量文件未收敛，通常表明后台重写连续失败并触发了限流退避，需立即检查服务端日志、磁盘剩余空间与目录权限。

### 8.2 核心技术要点回顾总结

Redis 7.0 Multi-Part AOF 的架构演进可归纳为四项核心技术要点：

- **基线与增量物理隔离**：通过前置切换新增量文件，彻底移除 `aof_rewrite_buf` 与跨进程管道传输，消除重写期额外内存放大与磁盘双写。
- **清单驱动原子切换**：借助极小体积的 `appendonly.aof.manifest` 配合临时文件 `fsync` 与 `rename`，以极低主线程成本实现多文件状态原子提交。
- **历史状态异步回收**：通过 `type h` 过渡态与后台 BIO 线程异步 `unlink`，避免大文件删除阻塞主线程事件循环。
- **全切点崩溃容错**：重写任意阶段异常断电均能依据清单重建完整数据链条，配套 `redis-check-aof` 支持全链校验与时间戳级截断恢复。

### 8.3 生产环境上线检查清单

在启用或升级至 Redis 7.0 Multi-Part AOF 前，可对照以下检查项完成验收：

- [ ] **存储卷挂载核验**：容器持久化卷已挂载至 `dir` 根目录而非单文件，运行账号对 `appendonlydir` 具备创建、重命名与删除权限。
- [ ] **峰值磁盘空间预留**：数据盘容量已按“旧基线 + 旧增量 + 新基线 + 窗口新增量”峰值模型核算，并留有安全余量。
- [ ] **内核参数核对**：宿主机已关闭透明大页（THP），`vm.overcommit_memory` 已设为 `1`，保障 `fork()` 稳定执行。
- [ ] **混合基线与阈值配置**：已确认 `aof-use-rdb-preamble yes` 开启，并结合实例规模适当调大 `auto-aof-rewrite-min-size`。
- [ ] **备份与降级预案**：冷备脚本已改造为同步备份整个 `appendonlydir` 目录；已明确 7.0 降级回 6.x 需经 RDB 或复制链路中转。
- [ ] **监控告警与修复演练**：已配置重写状态、延迟刷盘、COW 占比与磁盘水位告警，并在测试环境验证过 `redis-check-aof` 清单校验流程。
