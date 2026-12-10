# Redis 持久化底层原理与生产选型：RDB 快照、AOF 重写、混合持久化与 fork 抖动治理

> 很多团队直到大促夜里 Redis 出现 600ms 毛刺、主从断连重同步，甚至进程被 Linux OOM Killer 强杀，才认真翻开 `redis.conf` 的持久化配置。Redis 快在全内存读写，生产最容易踩坑的恰恰是“内存状态如何安全、低抖动地落盘”。

无论是纯缓存，还是分布式锁、限流计数、幂等防重与购物车等准存储场景，持久化都直接决定系统的 RPO、RTO 与 P99 延迟。本文从操作系统内核出发，拆解 RDB 与写时复制（COW）、AOF 刷盘真相、Redis 7.0 Multi-Part AOF、混合持久化结构、fork 抖动与 THP 治理，并给出选型矩阵、配置基线与故障修复 SOP。

## 一、内存数据库的持久化困局：性能、数据安全与恢复速度的“不可能三角”

Redis 是内存型单线程事件循环数据库（6.0 多线程仅处理网络 I/O，命令执行仍串行）。一旦进程崩溃或断电，热数据瞬间归零，即便仅作缓存，冷启动全量击穿也会迅速打垮 MySQL。

单线程主循环下引入磁盘 I/O，天然存在“不可能三角”：

1. **极致延迟（Performance）**：Redis 承诺亚毫秒级 P99，而磁盘 `fsync` 常达数毫秒至数十毫秒，主线程稍有阻塞就会引发上游线程池雪崩；
2. **数据安全（Durability / RPO）**：理想状态是每条写命令落盘确认再返回，但刷盘越密，对 IOPS 与主线程的侵占越重；
3. **恢复速度（Recovery / RTO）**：16GB 实例重启，是花 30 秒载入二进制快照，还是花十几分钟重放数亿条命令？RTO 直接决定故障止损时长。

为此，Redis 演化出三套互补机制：RDB 全量快照、AOF 增量日志，以及 4.0 引入、5.0 默认开启的混合持久化。三者定位对比如下：

| 维度 | RDB 全量快照 | AOF 纯文本日志 | RDB + AOF 混合持久化 |
| :--- | :--- | :--- | :--- |
| **底层形态** | 某时刻内存状态的紧凑二进制压缩文件（`dump.rdb`） | 按 RESP 协议顺序追加的写命令流 | 前半段 RDB 二进制快照 + 后半段增量 RESP 命令 |
| **丢数窗口（RPO）** | 较大，通常丢失分钟级至小时级写入 | 极小，默认 `everysec` 通常丢失 1～2 秒 | 与 AOF 刷盘策略一致，通常 1 秒级 |
| **恢复速度（RTO）** | 极快，直接反序列化重建结构（10GB 约 20～40 秒） | 较慢，需创建伪客户端逐条解析重放 | 很快，先秒级载入 RDB，再重放少量增量 |
| **磁盘体积** | 最小，天然去重并经 LZF 压缩 | 最大，同 Key 高频改写冗余严重，依赖重写瘦身 | 适中，重写后大幅瘦身，仅重写间隔增长 |
| **运行期隐患** | `fork()` 阻塞抖动、COW 内存翻倍 OOM | 磁盘写放大、`fsync` 阻塞主线程、旧版重写缓冲飙升 | 兼有 `fork()` 与 `fsync` 风险，但综合最均衡 |
| **典型定位** | 灾备冷备、跨机房迁移、容忍丢数的缓存热身 | 不支持混合持久化的老版本实例 | **现代生产（Redis 5.0～7.x）默认首选** |

没有放之四海而皆准的开关组合，只有与容灾目标、内存体量、磁盘硬件匹配的工程权衡。

## 二、RDB 快照底层全解析：`SAVE` vs `BGSAVE`、操作系统 `fork()` 与写时复制（COW）机制

RDB（Redis Database）的核心思想，是在某一时间点给内存全量数据拍一张“静态照片”，经 LZF 压缩与 CRC64 校验后序列化成紧凑二进制文件落盘。

### 1. `SAVE` 与 `BGSAVE` 的本质差异

- **`SAVE`**：主线程同步遍历全量内存并写盘，耗时数秒至数十秒期间彻底拒绝对外服务。**生产环境严禁手动执行 `SAVE`**，仅用于停机归档。
- **`BGSAVE`**：主线程调用 `fork()` 派生子进程，由子进程异步生成临时文件 `temp-<pid>.rdb`，写完后原子 `rename()` 替换旧 `dump.rdb`，期间主线程正常处理请求。

除手动调用外，三类隐式场景也会触发 RDB，排障时极易遗漏：① 命中 `save <seconds> <changes>` 规则；② 主从**全量同步**时主库强制执行 `BGSAVE`（即便注释了全部 `save` 规则也会触发 `fork`）；③ 未开 AOF 时执行 `SHUTDOWN` 或 `DEBUG RELOAD`。

### 2. `fork()` 到底拷贝了什么？为什么不是“零耗时”？

常见误区有两个：以为 `fork()` 会拷贝全部物理内存，或以为有 COW 就零开销。两者皆错。

Linux 通过**页表（Page Table）**将虚拟地址映射到 4KB 物理页。调用 `fork()` 时，内核不拷贝物理数据，但必须创建 `task_struct` 并**完整拷贝父进程页表**，同时将共享页表项（PTE）标记为**只读（RO）**。拷贝期间主线程**完全阻塞**，耗时与页表体积正相关：每 1GB 内存（约 26 万个 4KB 页）占约 2MB 页表。若单实例膨胀到 32GB，复制 64MB 页表在物理机即可阻塞 200～400ms，老旧 Xen 虚拟化环境下甚至超 1 秒。

### 3. 写时复制（Copy-On-Write, COW）的页级分裂真相

`fork()` 返回瞬间，父子进程共享同一批只读物理页，几乎不增内存；子进程按原页表遍历即可稳定导出一致性快照。真正的内存增量发生在**父进程执行写命令或过期淘汰**时：

1. 主线程试图改写某共享物理页中的数据；
2. CPU 的 MMU 检测到该页为只读，触发**缺页异常（Page Fault）**陷入内核态；
3. 内核识别为 COW 写入，新分配一个 4KB 物理页，拷贝原页全部内容并更新父进程页表为可读写，父进程再完成修改；
4. 子进程页表仍指向未改动的旧物理页，继续写入 `dump.rdb`。

```text
[fork() 刚完成：共享物理页，页表项均标记为 Read-Only]
  父进程页表          物理内存 (4KB/页)          子进程页表 (BGSAVE)
  Page A (RO) ─────> [ Key1: "old" | Key2 ] <───── Page A (RO)
  Page B (RO) ─────> [ Key3: 100   | Key4 ] <───── Page B (RO)

[主线程 SET Key1 "new"：缺页异常 -> 内核复制 Page A -> 写新页]
  父进程页表          物理内存 (4KB/页)          子进程页表 (BGSAVE)
  Page A'(RW) ─────> [ Key1: "new" | Key2 ]        (子进程不可见)
                     [ Key1: "old" | Key2 ] <───── Page A (RO) ──> 写入 dump.rdb
  Page B (RO) ─────> [ Key3: 100   | Key4 ] <───── Page B (RO) ──> 写入 dump.rdb
```

致命细节在于：**COW 的最小复制粒度是 4KB 内存页，而非单个 Key**。即便只改一个 10 字节计数器，内核也必须拷贝整页 4KB。若 `BGSAVE` 持续 20 秒且恰逢写高峰，随机写入打散到绝大多数活跃页，物理内存占用会在短时间内逼近原来的 **2 倍**。

## 三、AOF 日志深度拆解：写后日志的设计哲学、三种刷盘策略的延迟与丢数真相

RDB 快照间隔短了会因频繁 `fork()` 拖垮性能，间隔长了又会丢数分钟数据。AOF（Append Only File）通过顺序记录每条变更数据的写命令，将 RPO 压缩到秒级。

### 1. 为什么采用“写后日志”而非 MySQL 的 WAL？

MySQL InnoDB 遵循 WAL（写前日志）：先落 Redo Log 再改内存。Redis 反其道采用**写后日志**：先执行内存命令，成功后再按 RESP 协议追加到 AOF 缓冲区。原因很务实：
1. **免除写前语法与类型校验**：仅记录执行成功的合法命令，绝不会把报错的脏命令写进日志污染恢复流程；
2. **不阻塞当前命令执行**：内存微秒级执行完即可推进事件循环，将磁盘 I/O 延迟或异步化；
3. **代价明确**：若命令刚在内存执行完、尚未刷盘便崩溃，已返回客户端 `OK` 的数据仍会丢失。

### 2. 从内存到磁盘的三步链路与 `appendfsync` 真相

写命令落盘分三步：① **Append**：主线程转成 RESP 追加进进程内存 `aof_buf`；② **Write**：每次事件循环前调用 `write()` 拷贝进内核 **Page Cache**（此时仅在 OS 内存，宿主机断电仍丢失）；③ **Sync**：调用 `fsync()` 将 Page Cache 脏页真正刷入物理磁盘。

| 策略 | `fsync()` 时机 | 性能影响 | 理论最大丢数 | 生产评估 |
| :--- | :--- | :--- | :--- | :--- |
| **`always`** | 主线程每次写入后同步 `fsync()` | 极差，QPS 暴跌至数百～数千 | 最多 1 条命令 | 极少使用，仅限超低并发强一致场景 |
| **`everysec`** | 主线程只管 `write()`，后台 `bio_aof_fsync` 线程每秒刷盘 | 很小，延迟平滑 | 通常 1 秒，**高盘压下可达 2 秒** | **99% 生产场景默认首选** |
| **`no`** | 永不主动 `fsync()`，交由 OS 定时回刷（约 30 秒） | 最高 | 数十秒甚至上百 MB 写入 | 仅适合对丢数无感的边缘场景 |

**深度避坑：`everysec` 绝不等于“永不阻塞主线程、最多丢 1 秒”！**
源码 `flushAppendOnlyFile` 中，主线程调用 `write()` 前会检查后台 `bio_aof_fsync` 上次 `fsync()` 是否仍在执行：
- 若仍在执行且耗时**未超 2 秒**：主线程**延迟本次 `write()`**直接返回（`aof_delayed_fsync` 递增）；
- 若已**卡住超过 2 秒**（磁盘正被 `BGSAVE` 或 AOF 重写打满）：主线程为防 `aof_buf` 无限膨胀，会被迫**强行 `write()`**。ext4 等文件系统下，同文件并发 `write()` 与进行中的 `fsync()` 会触发内核 inode 互斥锁——**主线程被磁盘 I/O 彻底拖死**！高盘压下 `everysec` 既可能丢近 2 秒数据，也会造成秒级卡顿。

## 四、AOF 重写（BGREWRITEAOF）与 Redis 7.0 Multi-Part AOF 架构演进

长期运行后，对同一 Key 的 100 万次 `INCR` 会生成数十 MB 冗余命令，实际上内存状态仅等价于一条 `SET`。过期键、被删键同样会留下海量历史垃圾，必须靠 `BGREWRITEAOF` 瘦身。

### 1. 经典 AOF 重写（Redis ≤ 6.2）的双缓冲痛点

AOF 重写不扫描旧日志，而是 `fork()` 子进程直接遍历内存，为每个有效 Key 生成精简重建命令（如多参数 `RPUSH`，默认每条打包最多 64 元素防阻塞）。为保留重写期间的新写入，Redis 6.x 及之前采用“双缓冲”：
1. 主线程继续写 `aof_buf` 落入旧 AOF（防失败断链）；
2. 同时拷贝一份到 `aof_rewrite_buf`，经管道发给子进程；
3. 子进程扫描完内存后追加管道增量，主线程短暂阻塞刷完残留增量并原子 `rename()` 替换旧文件。

高并发写入下，这套老机制存在三大顽疾：
- **内存雪上加霜**：`aof_rewrite_buf` 随写入量与重写时长膨胀，叠加 COW 极易 OOM；
- **双倍磁盘放大**：新写入既落旧 AOF，又经管道写一遍新 AOF，磁盘带宽瞬间吃光；
- **失败成本高**：空间不足中途失败，耗费的 I/O 与内存全部作废。

### 2. Redis 7.0 革命性升级：Multi-Part AOF

Redis 7.0 彻底废除了单一 `appendonly.aof` 与 `aof_rewrite_buf`，在 `appendonlydir` 目录下将 AOF 拆为三类文件：
1. **BASE 文件**（如 `appendonly.aof.1.base.rdb`）：某次重写的全量基础快照，同一时刻最多生效一份；
2. **INCR 文件**（如 `appendonly.aof.1.incr.aof`、`2.incr.aof`）：全量快照之后的增量命令流，重写期可并存多个；
3. **MANIFEST 清单**（`appendonly.aof.manifest`）：纯文本索引，按序记录有效文件的编号与角色（`b` base、`i` incr、`h` 待删 history）。

触发重写时，主线程**不再维护 `aof_rewrite_buf`，也不做任何管道拷贝**！它只需在 `fork()` 前瞬间切换到新的 `2.incr.aof` 继续单次顺序写；子进程专心将 `fork()` 时刻的内存导出为 `2.base.rdb`。完成后，主线程毫秒级原子更新 `manifest`，将新组合标为生效、旧文件标为 `history` 交由后台异步删除。

| 对比项 | 传统单文件 AOF（Redis ≤ 6.2） | Multi-Part AOF（Redis ≥ 7.0） |
| :--- | :--- | :--- |
| **重写期增量处理** | 双写 `aof_buf` + `aof_rewrite_buf` + 管道透传 | 直接切新 `incr.aof`，**单次写入、零管道透传** |
| **重写期额外内存** | 随写入流量与重写耗时剧烈飙升 | **几乎为零**（彻底消灭 `aof_rewrite_buf`） |
| **磁盘写放大** | 新写入落盘两次（旧 AOF + 新 AOF） | 新写入仅落盘一次，大幅缓解 I/O 争抢 |
| **容错与切换** | 失败浪费巨大，切换期需主线程合并尾部 | 失败仅删临时 base，增量无损；`manifest` 原子切换 |

仍在 Redis 6.x 饱受重写期抖动困扰的业务，升级至 Redis 7.0/7.2 是投入产出比极高的底层优化。

## 五、RDB + AOF 混合持久化（`aof-use-rdb-preamble`）：文件结构、加载顺序与故障恢复复盘

开启 `appendonly yes` 与 `aof-use-rdb-preamble yes`（5.0 起默认开启）后，AOF 重写时子进程直接以 RDB 二进制格式写出全量前置段（7.0 对应 `.base.rdb`），重写之后的新命令继续以 RESP 文本追加在尾部（7.0 对应 `.incr.aof`）。

在单文件形态下，混合持久化文件的物理布局如下：

```text
+---------------------------------------------------------------+
|  [RDB 魔数头: "REDIS0009"] + [AUX 元数据]                      |
|  [DB 0 二进制键值数据 (LZF 压缩与紧凑编码)]                     |
|  [EOF 标记 + 8 字节 CRC64 校验和]                               | <-- 全量快照 (秒级加载)
+---------------------------------------------------------------+
|  *3\r\n$3\r\nSET\r\n$7\r\norder:1\r\n$4\r\npaid\r\n           |
|  *2\r\n$4\r\nINCR\r\n$11\r\nstock:10086\r\n                   | <-- 增量 RESP (逐条重放)
+---------------------------------------------------------------+
```

启动加载时，Redis 先读开头 5 字节：若匹配 `REDIS` 魔数，则用 RDB 引擎高速反序列化，读至 EOF 与校验和后无缝切回 RESP 解析器重放尾部增量。

### 重启加载优先级与避坑

运维恢复备份时最常踩的坑是“拷贝了 `dump.rdb` 进目录重启，数据却仍是空的”。原因在于严格的加载优先级：
1. **只要 `appendonly yes`，Redis 启动时只认 AOF，完全忽略同目录的 `dump.rdb`**！哪怕 `appendonly.aof` 是个 0 字节空文件，也会直接加载成空库；
2. **仅当 `appendonly no` 时**，Redis 才加载 `dump.rdb`。

因此，在开启 AOF 的节点上用外部 `dump.rdb` 紧急恢复，正确步骤是：先临时改 `appendonly no` 启动载入 RDB → 校验数据无误后在线执行 `CONFIG SET appendonly yes` 自动重写生成 AOF → 再写回配置文件。

### 真实复盘：大促后重启恢复从 28 分钟压降到 45 秒

某电商核心购物车集群早期运行 Redis 4.0，一个 18GB 主节点开启纯文本 AOF 且重写阈值过松。某夜宿主机网卡故障触发重建，重启面对 52GB 纯文本 AOF（超 4.2 亿条命令），主线程重放足足耗时 **28 分钟**，分片长时间裸奔。事后开启混合持久化、单实例收紧至 10GB 内、重写阈值设为 `100%` / `256mb`。同等数据下文件降至 6.4GB，冷启动实测仅 **45 秒**（41 秒载入 RDB + 4 秒重放增量），RTO 缩短超 35 倍。

## 六、生产事故头号元凶：fork 抖动、COW OOM、THP 与磁盘 IO 争抢全链路治理

线上 Redis 稳定性事故中，持久化隐性抖动常年位居前三。仅盯 QPS 和内存使用率远远不够，必须从内核到磁盘全链路布防。

### 1. `fork()` 耗时抖动治理与单实例内存红线

通过 `INFO stats` 观察 `latest_fork_usec`（微秒）。超过 **100ms** 业务即出现可见超时毛刺；超过 500ms 极易触发客户端重试风暴甚至 Sentinel 误判主库下线。治理四条铁律：
- **严控单实例内存**：单实例 `maxmemory` 控制在 **10GB 以内**（高配物理机不超 16GB），大容量靠 Redis Cluster 水平分片；
- **优选物理机或现代 KVM**：规避老旧 Xen 环境高昂的页表复制开销，容器部署确保 CPU 配额不触发 cgroup throttling；
- **放大复制积压缓冲区**：`repl-backlog-size` 至少设为 `128mb`～`512mb`，防止网络闪断引发主从全量重同步而被迫触发 `fork()`；
- **读写与备份分离**：主库开启混合 AOF 后直接禁用定时 RDB（`save ""`），把定时全量冷备下沉到独立从库。

### 2. COW 内存翻倍与 `vm.overcommit_memory`

若 Linux 内核参数 `vm.overcommit_memory` 保持默认 `0`，32GB 机器上 Redis 用了 18GB 内存时调用 `fork()`，内核会按最坏情况检查剩余 14GB 不足而直接拒绝返回 `ENOMEM`，导致持久化与主从同步全面瘫痪。**生产环境必须将其设为 `1`**，放行 `fork()` 并按需分配 COW 物理页。同时，为防写入高峰期 COW 撑爆内存招致 OOM Killer 杀进程，**宿主机必须为 Redis 预留至少 35%～50% 空闲内存**，并禁止 Redis 使用 Swap。

### 3. THP（透明大页）：把 COW 放大 512 倍的隐形杀手

Linux 默认开启的 THP（Transparent Huge Pages）将 4KB 页合并为 **2MB 大页**。对依赖 COW 的 Redis 而言这是灾难：正常 4KB 页下修改 10 字节只复制 4KB；开启 THP 后修改 1 字节就得拷贝整块 **2MB**，**COW 拷贝耗时与内存膨胀直接放大 512 倍**！叠加 `khugepaged` 后台整理锁，主线程会频发数百毫秒诡异卡顿。所有生产宿主机必须在启动项与运行时彻底禁用 THP。

### 4. 磁盘 IO 争抢与 `no-appendfsync-on-rewrite` 取舍

当子进程重写或做 RDB 打满磁盘时，主线程 `everysec` 刷盘会被拖住。参数 `no-appendfsync-on-rewrite` 决定了取舍：`no`（默认）坚持每秒 `fsync`，最安全但低配盘易卡顿；`yes` 在重写期暂停 `fsync` 消除毛刺，但若恰在重写窗口断电，将丢失整个重写期间的数据。**最佳实践**：独立挂载 NVMe SSD（绝不与 MySQL、Kafka 混盘），开启 `aof-rewrite-incremental-fsync yes` 与 `rdb-save-incremental-fsync yes`（每 4MB 平滑刷盘）；NVMe 环境下保持 `no` 即可兼顾安全与平滑。

上线前必须在宿主机执行的内核加固基线：

```bash
# 1. 关闭透明大页 (THP) 并写入 /etc/rc.local 持久生效
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag

# 2. 允许内存过量提交，避免 fork() 报 ENOMEM
sysctl -w vm.overcommit_memory=1
# 3. 调大 TCP 全连接队列并抑制内存换出至 Swap
sysctl -w net.core.somaxconn=4096
sysctl -w vm.swappiness=1
```

### 5. 真实生产事故复盘：22:00 整点毛刺引发的主从雪崩

某金融业务 24GB Redis 主从每晚 22:00 爆发 3～5 秒超时并伴随从库断连。根因链路极具代表性：① 主库保留默认 `save 300 10`，22:00 缓存集中刷新触发 `BGSAVE`；② 宿主机未关 THP，24GB `fork()` 阻塞 380ms，叠加高频写入触发 2MB 大页剧烈 COW，内存从 24GB 飙至 39GB 引发内核回收抖动；③ 主线程卡顿致心跳超时，从库重连时默认 `repl-backlog-size 1mb` 已溢出，被迫发起全量重同步，逼主库连续第二次 `fork()` 陷入死循环。

根治方案四箭齐发：关闭 THP、拆分为 3 个 8GB Cluster 分片、关主库 `save` 改用混合 AOF、`repl-backlog-size` 扩至 `256mb`。上线后 `latest_fork_usec` 从 380ms 降至 24ms，晚高峰 RT 曲线彻底拉平。

## 七、不同业务场景的持久化选型矩阵与生产 `redis.conf` 推荐基线

结合典型后端业务的容灾诉求，可直接对照下表落地方案：

| 业务场景 | 丢数容忍度 | 推荐持久化策略 | 关键配套措施 |
| :--- | :--- | :--- | :--- |
| **纯热点缓存（DB 加速）** | 高（可从 DB 重建） | **主库全关**，仅从库按小时留 RDB 供热身 | 换取零抖动；做好缓存预热与防击穿 |
| **分布式锁 / 幂等防重** | 极低 | **混合持久化 + `everysec` + 主从架构** | 异步复制仍有极短脑裂丢锁窗口，资金锁须 DB 唯一键兜底 |
| **金融计数 / 限流 / 积分** | 极低 | **混合持久化 + `everysec`（独立 NVMe）+ 异地冷备 RDB** | `no-appendfsync-on-rewrite no`；配 `min-replicas-to-write` 防脑裂 |
| **会话（Session）/ 购物车** | 低（容忍 1 秒回退） | **混合持久化 + `everysec`** | 配合合理 TTL 控内存，优先升级 Redis 7.0 Multi-Part AOF |
| **实时榜单 / 离线特征** | 中（容忍分钟级重算） | **仅从库定时 RDB** | 避免高频 AOF 写入损耗磁盘与 IOPS |

经过线上验证的 **Redis 7.x 混合持久化生产配置基线**：

```conf
# === 主库关闭自动 RDB，全面采用混合 AOF ===
save ""
rdbcompression yes
rdbchecksum yes
rdb-save-incremental-fsync yes
stop-writes-on-bgsave-error yes

# === Redis 7.x Multi-Part AOF + 混合持久化 ===
appendonly yes
appenddirname "appendonlydir"
appendfilename "appendonly.aof"
appendfsync everysec
aof-use-rdb-preamble yes
aof-rewrite-incremental-fsync yes
no-appendfsync-on-rewrite no

# AOF 翻倍且至少达 256MB 触发重写；断电尾部残缺时容错加载并告警
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 256mb
aof-load-truncated yes

# === 内存红线与防全量重同步 ===
maxmemory 10gb
repl-backlog-size 256mb
```

**多实例混部进阶技巧**：若单台宿主机混部了多个 Cluster 分片，各实例极易在同一分钟同时达到 `100%` 重写阈值产生“共振打穿磁盘”。建议将 `auto-aof-rewrite-percentage` 设为 `0` 关闭自动重写，改由凌晨低峰期的运维调度脚本串行错峰执行 `BGREWRITEAOF`，严格保证同宿主机并发重写实例不超过 1 个。

## 八、故障恢复演练、损坏文件修复与线上巡检清单

未经演练的持久化等同于没有备份。异常断电导致的 AOF 尾部残缺或磁盘坏道引发的 RDB 校验失败，常使 Redis 重启直接退出。

### 1. 损坏文件修复 SOP 与避坑

修复前的第一铁律永远是：**先完整备份原始目录，绝不在原文件上裸跑修复！**

```bash
# 1. 修复前先完整备份持久化目录
cp -a /data/redis/appendonlydir /data/redis/appendonlydir.bak.$(date +%F_%H%M)

# 2. 校验 RDB 完整性（只读检查 CRC64 与结构）
redis-check-rdb /data/redis/dump.rdb

# 3. 校验并修复受损 AOF（7.0 针对具体 incr.aof 操作）
redis-check-aof --fix /data/redis/appendonlydir/appendonly.aof.2.incr.aof

# 4. 线上核心巡检：fork 耗时、持久化状态与延迟事件
redis-cli -a "$REDIS_PASS" INFO persistence | grep -E "rdb_last_bgsave_status|aof_last_bgrewrite_status|aof_delayed_fsync|aof_current_size"
redis-cli -a "$REDIS_PASS" INFO stats | grep "latest_fork_usec"
redis-cli -a "$REDIS_PASS" LATENCY LATEST
```

**严防 `redis-check-aof --fix` 暴力截断丢数**：`--fix` 的原理是遇到第一处语法错误后，直接截断丢弃该位置之后的全部内容！若是断电导致的尾部半条命令，截断几乎无损；但若损坏点在文件中部，盲目 `--fix` 会瞬间蒸发后半段全部业务数据。务必先不带 `--fix` 定位偏移量，并用 `diff -u` 对比备份文件确认截断范围后再上线。

### 2. 线上持久化常态化巡检清单

建议将以下 8 条硬核红线接入 Prometheus 监控与季度演练：

1. **`latest_fork_usec`**：超 `100ms` 报 Warning、超 `300ms` 报 Critical，立刻查内存与 THP；
2. **`aof_delayed_fsync`**：持续上涨即说明磁盘 I/O 已拖累主线程；
3. **持久化状态位**：`rdb_last_bgsave_status` 或 `aof_last_bgrewrite_status` 为 `err` 立即发 P1 告警；
4. **内存与 Swap**：宿主机为 COW 预留 35%～50% 余量，Swap 恒为 `0`；
5. **磁盘水位**：剩余空间 ≥ `maxmemory × 2.5`，防重写爆盘触发全库拒写；
6. **月度恢复演练**：抽检冷备文件在隔离实例真实拉起，核验 Key 数与 RTO；
7. **跨版本兼容**：6.x 升 7.x 自动迁入 `appendonlydir`，同步适配备份脚本；
8. **延迟诊断**：开启 `latency-monitor-threshold 100`，抖动时用 `LATENCY DOCTOR` 精准定位根因。

---

Redis 持久化的本质，是在内存的“闪电速度”与磁盘的“物理慢速”之间走钢丝。吃透 `fork()` 页表拷贝、COW 4KB/2MB 页分裂、Page Cache 与 `fsync` 的阻塞边界，再叠加 Redis 7.0 Multi-Part AOF 与混合持久化架构，才能把持久化从随时引爆的定时炸弹，真正锻造成核心业务高可用的定海神针。
