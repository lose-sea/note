# Redis 内存碎片治理实战：jemalloc 机制与 activedefrag 调优

> 监控报 Redis 容器内存飙到 94%，业务数据 `used_memory` 才 18.2 GB，物理占用 `used_memory_rss` 却高达 31.6 GB，碎片率突破 1.73。重启能救急一时，三天后曲线又爬回红线——摸清 jemalloc 分配逻辑与 `activedefrag` 边界，才能根治碎片告警。

## 一、从一次夜间告警看清碎片真相

### 1.1 告警现场与反常指标

上个月一个周五凌晨两点，我们核心电商会话集群的 Redis 7.0 主节点触发了容器 OOM 预警。该实例配置了 `maxmemory 24gb`，容器硬限制设在 `36gb`，平时业务高峰也稳稳停在 25 GB 左右。

登录跳板机后，我第一反应是有人上线了大批量缓存回填任务。但翻看 QPS 曲线和 `INFO commandstats`，写入量相比前一周只涨了 4%，连接数也没有异常抖动。

真正刺眼的是 `INFO memory` 里的两个数字：`used_memory_human` 显示 `18.21G`，`used_memory_rss_human` 却停在 `31.64G`。两者之间多出来的 13.4 GB 内存既没有存业务键值对，也没有被操作系统自动回收。

### 1.2 为什么逻辑内存只有一半

在 Redis 的视角里，`used_memory` 是应用层向内存分配器申请并正在使用的字节总数。只要业务把某个键删掉或过期清理，Redis 就会调用释放函数把地址交还给分配器。

但操作系统内核认的不是应用层的账本，而是进程实际占用的物理内存页，也就是常驻内存集 `RSS`。Linux 以 4 KB 为基本内存页向进程分配和回收，只要一个页里还躺着哪怕一个 32 字节的存活对象，整个物理页就无法直接归还内核。

对于我们那台节点而言，业务里刚好有大量用户会话和风控标签在持续更新。旧对象释放留下的空洞被零散切割在成千上万个物理页内部，最终导致“账面用了一半，容器快被撑爆”的反常局面。

### 1.3 碎片率指标的正确算法

排查内存问题时，很多同学习惯只盯 `mem_fragmentation_ratio` 这一项。它等于 `used_memory_rss / used_memory`，但在生产环境里这个比值很容易误导判断。

因为 `RSS` 除了真正的业务碎片，还包含 Redis 进程自身代码段、输出缓冲区、主从复制积压缓冲区 `repl-backlog-buffer`，以及 RDB/AOF 子进程产生的写时复制页。

在 Redis 4.0 之后，官方在 `INFO memory` 中补充了更精确的 `allocator_frag_ratio` 和 `allocator_frag_bytes`。前者计算公式是 `allocator_active / allocator_allocated`，剥离了进程开销和操作系统页缓存噪音，能更纯粹地反映分配器内部的空洞严重程度。

当节点同时出现 `mem_fragmentation_ratio > 1.5` 且 `allocator_frag_ratio > 1.3`，同时 `allocator_frag_bytes` 超过数 GB 时，才真正进入了需要介入治理的区间。

## 二、jemalloc 分配机制与碎片成因

### 2.1 分级桶位与页面映射原理

Redis 在 Linux 上默认编译并启用 `jemalloc` 作为内存分配器。为了兼顾多线程并发性能与低碎片率，jemalloc 没有每次申请都找内核要字节，而是预先向系统切出大块连续虚拟内存，再按固定档位（size class）分发给业务对象。

当 Redis 请求写入一个 520 字节的字符串时，jemalloc 会向上取整到最接近的桶位（例如 640 字节），多出来的 120 字节就形成了典型的**内部碎片**。而在对象被大量释放后，原本装满同一档位对象的内存页（slab）变得稀稀拉拉，就演变成了更棘手的**外部碎片**。

```mermaid
flowchart TD
    A["Redis 写入/更新键"] --> B["jemalloc 分级桶取整"]
    B --> C["分配 Slab 页"]
    C --> D{"释放类型"}
    D -- "部分释放" --> E["残留存活对象"]
    E --> F["整页难归还 → RSS 涨"]
    D -- "整页清空" --> G["dirty/muzzy"]
    G --> H["purge 归还内核"]
    F --> I{"activedefrag"}
    I -- "开" --> J["搬迁并释放原页"]
    I -- "关" --> K["重启/切主止损"]
```

这种分级策略在稳定长度的数据分布下表现非常优异，通常能把碎片率压在 1.05～1.15。但一旦线上写入长度发生剧烈漂移，旧桶位页面的利用率就会快速下滑。

| 申请大小 | 匹配桶位 | 内部浪费 | 典型对象 | 敏感度 |
| --- | --- | --- | --- | --- |
| 1～8 B | 8 B | 0～7 B | 布尔标志 | 低 |
| 33～48 B | 48 B | 0～15 B | 字典指针 | 中低 |
| 97～128 B | 128 B | 0～31 B | 短期 Token | 中 |
| 257～320 B | 320 B | 0～63 B | 商品摘要 | 中高 |
| 513～640 B | 640 B | 0～127 B | 订单快照 | 高 |
| 1025～1280 B | 1280 B | 0～255 B | 会话文本 | 高 |

### 2.2 高频变长写入引发空洞

复盘那次凌晨告警，真正的导火索是三天前上线的一个灰度功能。研发同学把用户最近浏览轨迹以 JSON 字符串形式塞进会话键里，每次点击都在原串末尾追加一条记录。

最初每个键只有 400 多字节，稳稳落在 512 字节以下的桶位里。随着用户浏览深度增加，键体积从 500 字节一路涨到 1.8 KB，甚至 3.5 KB，Redis 每次覆写都不得不释放旧桶位，再去更大桶位申请新空间。

偏偏老用户的活跃度参差不齐。同一个 4 KB 物理页里，有的会话已经扩容搬走了，有的沉默用户会话却永远赖在原地。结果就是旧档位里堆积了大量“入住率”不到 20% 的半空页面，内存总量看起来涨得不多，物理页却一页也退不掉。

### 2.3 过期删除与写时复制叠加

除了变长覆写，大量集中过期的键同样会制造锯齿状碎片。Redis 默认采用惰性删除加定期抽样删除，当同一批活动缓存分批失效时，每个页面都会留下几个尚未被访问到或 TTL 更长的“钉子户”。

另一个经常被忽略的放大器是持久化子进程。执行 `BGSAVE` 或 `AOF rewrite` 时，内核通过 `fork()` 共享父进程页表。一旦主线程在这期间高频修改数据，就会触发写时复制（Copy-on-Write），把原本合并整齐的页面重新拆散拷贝。

如果节点本身内存水位已经超过 70%，RDB 落盘期间叠加 CoW 峰值，很容易在几分钟内把容器顶到 cgroup 的 OOM Killer 枪口上。

## 三、精准定位碎片源头的排查路径

### 3.1 读取关键内存与分配器指标

遇到碎片告警，千万别急着拍脑袋重启。第一步是用只读命令把内存账本彻底拉清楚，重点核对 `allocator_*`、`mem_fragmentation_*` 以及缓冲区占比，整个过程对主线程几乎没有抖动。

```bash
redis-cli -a "$REDIS_PASS" --no-auth-warning INFO memory | grep -E "used_memory|rss|allocator_frag|mem_fragmentation|active_defrag"
redis-cli -a "$REDIS_PASS" --no-auth-warning MEMORY DOCTOR
redis-cli -a "$REDIS_PASS" --no-auth-warning MEMORY STATS | head -n 30
```

在排查现场，`INFO memory` 显示 `mem_fragmentation_ratio:1.73`，而更关键的佐证是 `allocator_frag_ratio:1.58`。

同时 `allocator_resident_bytes` 比 `allocator_active_bytes` 多出 2.1 GB 空闲页，直接证明问题出在内部页空洞，而不是业务突然多写了数据。

### 3.2 区分真碎片与外部页缓存

并不是所有高于 1.5 的碎片率都要开 `activedefrag`。我曾遇到过一个新集群刚启动时 `mem_fragmentation_ratio` 高达 4.2，值班同学差点吓得立刻切主，结果一看 `used_memory` 才 12 MB，进程自身底噪就占了 50 MB。

还有一种常见假象是 `mem_fragmentation_ratio < 1.0`。这通常意味着物理内存不够用，内核已经把 Redis 的冷页面换出到 Swap 磁盘分区，此时延迟会从亚毫秒级瞬间飙升到几十毫秒，必须第一时间扩容或排查 Swap 配置。

| `mem_fragmentation_ratio` | `allocator_frag_ratio` | 最可能根因 | 推荐处置动作 |
| --- | --- | --- | --- |
| `< 1.0` | 任意 | 物理内存不足触发 Swap | 立即扩容或禁用 Swap，避免雪崩 |
| `1.0 ～ 1.15` | `1.0 ～ 1.08` | 健康稳态 | 无需干预，持续观察基线 |
| `1.15 ～ 1.45` | `1.08 ～ 1.25` | 轻度变长写入或缓冲开销 | 检查大键与输出缓冲，暂不强制整理 |
| `> 1.5`（且逻辑内存 < 100 MB） | `< 1.15` | 进程固定底噪放大比值 | 属正常现象，忽略告警 |
| `> 1.5`（且碎片 > 1 GB） | `> 1.3` | 严重 jemalloc 外部空洞 | 评估开启 `activedefrag` 或滚动切主 |

为了避免人工目测漏看字段，我们运维团队日常会把下面的 Python 诊断脚本挂在巡检任务里，一键输出内存拆解和处置建议。

```python
import redis

def diagnose(host="127.0.0.1", port=6379, pwd=None):
    r = redis.Redis(host=host, port=port, password=pwd)
    m = r.info("memory")
    gb = 1024 ** 3
    used, rss = m["used_memory"] / gb, m["used_memory_rss"] / gb
    fr = m.get("mem_fragmentation_ratio", 0.0)
    af = m.get("allocator_frag_ratio", 0.0)
    fg = m.get("allocator_frag_bytes", 0) / gb
    print(f"used={used:.2f}G rss={rss:.2f}G fr={fr:.2f} af={af:.2f} frag={fg:.2f}G")
    if fr < 1.0:
        return "CRITICAL: swap"
    if used < 0.2:
        return "OK: small noise"
    if fg >= 1.0 and af >= 1.3:
        return "ACTION: tune activedefrag"
    return "OK"
```

### 3.3 抓取高风险大键与热键

指标定位只是前半程，真正能根治碎片还得知道是谁在不停地申请又释放。线上绝对禁止直接跑 `KEYS *`，我们通常在从节点用带限速的 `--bigkeys` 或 `--memkeys` 做抽样扫描，必要时结合 `MEMORY USAGE` 确认单键真实字节占用。

当怀疑存在频繁扩容的 JSON 键时，我会拉取 `slowlog` 和 `commandstats` 里 `SET`、`HSET`、`APPEND` 的平均耗时。往往只要定位出那 2～3 个每秒更新上千次、长度来回跳动的业务前缀，就能在架构评审会上拿出无可辩驳的证据。

## 四、activedefrag 在线整理

### 4.1 主动碎片整理的搬迁逻辑

从 Redis 4.0 开始，官方联合 jemalloc 提供了 `activedefrag`（主动碎片整理）机制。它的核心思想非常朴素：既然半空物理页无法归还内核，那就把页里残存的少量活跃对象重新申请一块更紧凑的新内存拷贝过去，然后释放旧指针。

一旦旧页面里的最后一个存活对象被搬空，这个 slab 就会被 jemalloc 标记为可回收空闲页，随后在 `purge` 周期内通过 `madvise(MADV_DONTNEED)` 归还给操作系统内核。整个过程完全在线完成，对客户端透明，不需要断开任何业务连接。

需要注意的是，`activedefrag` 强依赖 Redis 自带的 jemalloc 版本（含 `je_get_defrag_hint` 扩展符号）。如果用的是系统包管理器动态链接的通用 jemalloc，配置开关根本不会生效，`CONFIG SET activedefrag yes` 会直接报错拒绝。

### 4.2 触发阈值与字节上限解耦

很多团队打开 `activedefrag` 之后发现“要么根本不跑，要么一跑就拖慢延迟”，根源在于没搞清两组触发阈值是**同时满足（AND）**的关系。

第一组是 `active-defrag-ignore-bytes` 和 `active-defrag-threshold-lower`。只有当估算碎片字节数超过 `ignore-bytes` **且**碎片率超过 `threshold-lower` 时，整理任务才会启动。这样可以避免几百兆的小实例白白浪费 CPU。

第二组是 `active-defrag-threshold-upper` 和 CPU 预算区间。随着碎片率从下限爬升到上限，整理任务占用的主线程 CPU 时间百分比会在 `active-defrag-cycle-min` 和 `active-defrag-cycle-max` 之间线性插值放大。

### 4.3 与主线程延迟的动态博弈

`activedefrag` 跑在 Redis 的 `serverCron` 主线程事件循环里，而不是独立后台线程。这意味着它搬迁的每一微秒，都在实打实地抢占读写命令的 CPU 时间片。

我在压测中把 `cycle-max` 直接拉到 `75` 做过极限测试，结果 `p99` 延迟从 0.8 ms 瞬间飙到了 14 ms，部分短超时客户端开始密集报错。把 `cycle-max` 收敛到 `25` 并且限制单次大键扫描长度 `active-defrag-max-scan-fields 1000` 之后，延迟抖动立刻回落到 1.6 ms 以内。

| 配置参数 | 默认值 | 推荐值 | 作用与意图 |
| --- | --- | --- | --- |
| `activedefrag` | `no` | `yes` | 在线整理总开关 |
| `active-defrag-ignore-bytes` | `100mb` | `500mb` | 低于此值不触发 |
| `active-defrag-threshold-lower` | `10` | `15` | 触发碎片率下限 |
| `active-defrag-threshold-upper` | `100` | `50` | 最大力度碎片率上限 |
| `active-defrag-cycle-min` | `1` | `2` | 最小 CPU 占比 |
| `active-defrag-cycle-max` | `25` | `15～25` | 最高 CPU 占比 |
| `active-defrag-max-scan-fields` | `1000` | `1000` | 单轮扫描字段上限 |

下面是我在线上会话集群固化下来的 `redis.conf` 调优片段。这套参数兼顾了回收速度和尾延迟安全线，适合 8 GB～64 GB 的常规在线集群。

```ini
activedefrag yes
active-defrag-ignore-bytes 512mb
active-defrag-threshold-lower 15
active-defrag-threshold-upper 50
active-defrag-cycle-min 2
active-defrag-cycle-max 20
active-defrag-max-scan-fields 1000
lazyfree-lazy-eviction yes
lazyfree-lazy-expire yes
lazyfree-lazy-server-del yes
```

此外，如果你用的是较新版本的 Redis 6.2+/7.x，记得顺手把 `lazyfree-*` 三个开关打开。这样删除或过期释放大对象时会丢给后台 BIO 线程异步回收，减少整理与释放叠加时对主线程的毛刺冲击。

## 五、业务侧数据结构与过期策略优化

### 5.1 规避变长值频繁覆写扩张

只靠底层调优就像一边漏水一边开大水泵。真正把那次夜间告警彻底按下去的，还是我们联合业务研发改造了数据写入模型。

我们要求业务不再把不断追加的浏览轨迹打包成一个巨型 String 反复 `SET` 覆写，而是改成独立 `LIST` 搭配 `LTRIM` 保留最近 20 条记录。每次更新只操作一个短节点，不再触发整串旧桶位作废和重新分配。

如果业务确实需要存储不断增长的结构化状态，且更新频率很高，建议在序列化前把字段按固定宽度或独立 Hash field 拆开。相比动辄整包序列化成 JSON 再覆盖写入，只改单字段的碎片增量能下降一个数量级。

### 5.2 用紧凑编码替代散落小键

反过来，大量生命周期各异的小型 String 键同样容易把 slab 打成筛子。每个顶层键除了数据本身，还要额外背负一个 `redisObject` 和 `dictEntry` 元数据头，内存利用率本就不高。

把属于同一用户的 10～50 个小属性收拢到同一个 `Hash` 里，并合理设置 `hash-max-listpack-entries 512` 与 `hash-max-listpack-value 64`，能让 Redis 优先采用连续紧凑的 `listpack` 编码。连续内存不仅省掉 40%～60% 的空间，还天然消灭了大量指针散落造成的外部碎片。

### 5.3 打散批量过期与大键删除

大促或定时批处理任务最爱干的一件事，就是给十万个键统一设成“第二天凌晨零点过期”。到了整点，集中失效加上业务同时回源重建，既制造 CPU 尖峰，又把原本紧凑的内存页瞬间挖得千疮百孔。

我们在网关封装的缓存写入工具里统一强制加上随机抖动（jitter）。下面的 Lua 脚本既能原子更新 Hash 字段，又能为未设置过期时间的键打散 TTL，避免同秒雪崩过期。

```lua
redis.call('HSET', KEYS[1], ARGV[1], ARGV[2])
if redis.call('TTL', KEYS[1]) == -1 then
    local base = tonumber(ARGV[3]) or 3600
    local jitter = tonumber(ARGV[4]) or 300
    math.randomseed(tonumber(redis.call('TIME')[2]))
    redis.call('EXPIRE', KEYS[1], base + math.random(0, jitter))
end
return 1
```

对于存量需要淘汰的百万级临时前缀，我们也会定期导出基线报告供研发评审。一份规范的碎片审计 JSON 记录应当固化关键阈值和责任人信息，方便追踪治理前后是否反弹。

```json
{
  "cluster": "ecom-session-01",
  "used_gb": 18.21,
  "rss_gb": 31.64,
  "frag_ratio": 1.73,
  "alloc_frag_ratio": 1.58,
  "churn_prefix": "sess:trace:*",
  "action": "list_refactor_and_defrag"
}
```

## 六、极端场景下的兜底与无损重启

### 6.1 主动整理失效的常见边界

在实际运维里，`activedefrag` 并不是万能解药。我遇到过两种最典型的“开了开关但 RSS 纹丝不动”的情况。

第一种是节点里存在少量巨型聚合键（例如单键超过 200 MB 的 Hash 或 Set）。因为 `active-defrag-max-scan-fields` 限制了单次扫描进度，而且巨型对象自身占用的大块连续页本来就难找到同样大小的新空隙，搬迁效率会非常低下。

第二种是 `active_defrag_hits` 一直在涨，但 `used_memory_rss` 就是降不下来。这通常说明分配器把页面清空后缓存到了 `jemalloc` 的 dirty/muzzy 链表里，尚未触发系统归还动作，或者是业务新写入速度压过了整理释放速度。

### 6.2 内存清理与主从切换方案

当上述情况出现且容器逼近硬限制时，可以先尝试手动执行一次 `MEMORY PURGE`。它会直接通知 jemalloc 把所有已释放但仍挂在缓存区的脏页立刻归还操作系统，我在好几台节点上实测一秒钟就吐回了 3～5 GB 物理内存。

如果 `MEMORY PURGE` 也无济于事，最稳妥的工程兜底仍然是**滚动主从切换**：先重启一台低流量的从节点，利用全量加载 RDB 天然实现内存页紧凑重排；待其 `RSS` 恢复健康且主从延迟归零后，再执行 `FAILOVER` 无损切换主从，最后重启原主节点。

### 6.3 透明大页与内核参数配合

底层 Linux 内核配置如果没调对，同样会让碎片治理事倍功半。最典型的是**透明大页（THP）**，Linux 把原本 4 KB 的内存页合并成 2 MB 大页，一旦触发 RDB `fork()` 写时复制，改 1 个字节就会拷贝整整 2 MB，内存放大 512 倍。

```bash
# 关闭透明大页并开启过量分配
echo never > /sys/kernel/mm/transparent_hugepage/enabled
sysctl -w vm.overcommit_memory=1

# 通知 jemalloc 归还脏页并核对主从偏移
redis-cli -a "$REDIS_PASS" --no-auth-warning MEMORY PURGE
redis-cli -a "$REDIS_PASS" --no-auth-warning INFO replication
```

同时把 Prometheus 告警规则升级一下，不再只盯单一 `mem_fragmentation_ratio`。加入逻辑内存下限过滤和 `allocator_frag_ratio` 联合判断，能把 80% 以上的误报噪音直接过滤掉。

```yaml
groups:
  - name: redis-frag
    rules:
      - alert: RedisHighFrag
        expr: redis_memory_used_bytes > 536870912 and redis_mem_fragmentation_ratio > 1.5 and redis_allocator_frag_ratio > 1.3
        for: 30m
        labels:
          severity: warning
```

## 七、压测验证与生产灰度回放记录

### 7.1 模拟变长覆写的压测方法

在给线上集群批量推送 `activedefrag yes` 之前，我习惯在同规格预发节点跑一次复现压测。思路很简单：先灌入 20 万个定长键把内存撑起来，再随机抽样把一部分键覆写成 3～6 倍长度，另一部分直接删除，精准制造大量半空 slab。

```python
import random, redis

def repro(host="127.0.0.1", port=6380, n=200000):
    r = redis.Redis(host=host, port=port)
    p = r.pipeline(transaction=False)
    for i in range(n):
        p.set(f"k:{i}", "x" * 380, ex=3600)
        if i % 1000 == 0: p.execute()
    p.execute()
    for i in range(n):
        if i % 3 == 0: r.delete(f"k:{i}")
        elif i % 3 == 1: r.set(f"k:{i}", "y" * random.choice([900, 1400, 2200]))
    print(r.info("memory")["mem_fragmentation_ratio"])
```

压测跑完不到 5 分钟，预发节点 `mem_fragmentation_ratio` 就从 1.06 爬升到了 1.68，`allocator_frag_ratio` 达到 1.51，完美复刻了生产告警曲线。随后我们在线下开启 `cycle-max 20`，观察整理耗时与 `redis-benchmark` 尾延迟变化。

### 7.2 调优前后核心指标对比

确认预发 `p99` 抖动可控后，我们先挑了一组流量最低的从节点开启 `activedefrag`，观察 24 小时后再推主节点。下面是那组生产集群连续 72 小时灰度前后的真实核心指标对比：

| 核心指标 | 治理前（T-0） | 仅开整理（T+24h） | 重构后（T+72h） | 变化 |
| --- | --- | --- | --- | --- |
| `used_memory` | 18.21 GB | 18.14 GB | 16.05 GB | -11.9% |
| `used_memory_rss` | 31.64 GB | 22.85 GB | 18.12 GB | -42.7% |
| `mem_fragmentation_ratio` | 1.73 | 1.26 | 1.13 | -0.60 |
| `allocator_frag_ratio` | 1.58 | 1.17 | 1.07 | -0.51 |
| 读写 `p99` | 0.92 ms | 1.28 ms | 0.85 ms | -7.6% |
| CPU 峰值 | 31% | 44% | 29% | -2% |

最直观的变化是 `INFO memory` 和 `MEMORY DOCTOR` 的诊断结果。把关键字段留档对比，能直观验证整理任务是否真的把内存页退回了内核，而不是停留在数字游戏上。

```text
BEFORE: used=18.21G rss=31.64G frag=1.73 alloc_frag=1.58 hits=0
DOCTOR: High fragmentation (1.73).
AFTER:  used=16.05G rss=18.12G frag=1.13 alloc_frag=1.07 hits=4829130
DOCTOR: Sam, I have no memory problems
```

### 7.3 分批灰度与回滚触发线

生产变更从来不是一脚油门到底。我们把回滚红线直接写进了变更单，避免值班同学临场犹豫。

一旦连续 5 分钟出现 `p99` 超过基线 2 倍、CPU 持续破 70%，或 `misses` 远高于 `hits`，立刻执行 `CONFIG SET activedefrag no` 止血。

由于该开关完全支持热更新，回滚操作毫秒级生效，不会影响任何存量数据。待定位出异常大键或收紧 `cycle-max` 到 `10` 后，再选择业务低谷窗口重新放量。

## 八、六个高频坑与上线前检查清单

### 8.1 线上治理踩过的六个高频坑

回头看过去两年处理过的十几起 Redis 碎片事故，真正让人翻车的往往不是参数背不熟，而是下面这六个细节陷阱。

| 编号 | 常见踩坑现象 | 真正根因 | 止损方案 | 长期预防措施 |
| --- | --- | --- | --- | --- |
| 1 | 开了 `activedefrag yes` 报错或无反应 | 编译时未使用 Redis 内置 jemalloc | 改用官方源码/标准镜像重启 | 入库基线校验 `mem_allocator` 字段 |
| 2 | 碎片率 3.5 被误判严重告警紧急重启 | 逻辑内存仅几十 MB，被进程底噪放大 | 取消操作，核对绝对字节差 | 告警表达式加 `used_memory > 512MB` |
| 3 | 整理一启动业务接口大面积超时 | `cycle-max` 设过高（>50）抢占主线程 | 立即调回 `15～20` 或临时关闭 | 变更前必须在压测环境观测 `p99` |
| 4 | `MEMORY PURGE` 与整理均无效 | 存在超大聚合键或 Swap/CoW 干扰 | 从节点预热重排后滚动切主 | 定期扫描大键并关闭透明大页 THP |
| 5 | 只盯 `mem_fragmentation_ratio` 误调优 | 未区分 `rss_overhead` 与内部分配空洞 | 补采 `allocator_frag_ratio` 复核 | 监控大盘同时展示三组核心比值 |
| 6 | 调优完三天后碎片再次原路反弹 | 业务仍在高频变长覆写与集中过期 | 临时提升整理周期缓解水位 | 推动业务改用 `LIST/Hash` 并加抖动 |

### 8.2 生产变更上线前检查清单

每次在生产集群调整 Redis 内存和碎片策略前，建议对照下表逐项打勾确认，能避开绝大部分人为事故。

| 检查项 | 验收标准 | 核查方式 |
| --- | --- | --- |
| 分配器类型 | `mem_allocator` 为 `jemalloc-5.x` | `INFO server` |
| 真实碎片率 | `used_memory > 512MB` 且 `allocator_frag_ratio > 1.3` | `INFO memory` |
| Swap 风险 | `mem_fragmentation_ratio >= 1.0` 无抖动 | `free -m` |
| 透明大页 | `transparent_hugepage/enabled` 为 `[never]` | `cat` 系统文件 |
| 过量分配 | `vm.overcommit_memory = 1` 已固化 | `sysctl` |
| 整理预算 | `cycle-min<=5`、`cycle-max<=25`、`ignore>=500mb` | `CONFIG GET` |
| 异步释放 | 三个 `lazyfree-*` 均为 `yes` | `CONFIG GET` |
| 回滚预案 | 值班熟悉热关闭指令与从节点状态 | 双人复核 |

内存碎片治理说到底是一场“底层分配器 + 参数预算 + 业务建模”的配合战。把 `jemalloc` 的账算清楚，用保守的 `activedefrag` 兜住底盘，再把高频变长写入改造成紧凑结构，深夜 OOM 告警自然就会从你的手机里彻底消失。
