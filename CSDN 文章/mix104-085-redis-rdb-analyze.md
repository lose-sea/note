# Redis 离线 RDB 深度分析实战：大 Key 扫描与过期分布画像

> 凌晨三点，订单集群一台 64GB 的 Redis 主节点内存飙到 94%，业务侧不断抛出 OOM 告警，值班同学直接跑了 `KEYS *` 想找元凶，结果主线程卡死 18 秒，超时雪崩瞬间拉响了整条交易链路。
> 其实面对内存暴涨，最稳妥的做法从来不是往线上打命令，而是把快照摘下来做离线 RDB 深度分析。
> 这篇文章复盘我用离线链路完成大 Key 扫描、TTL 过期分布画像、编码退化排查与自动化体检闭环的全过程。

## 一、线上内存告急为何选离线分析

很多团队平时只在监控大盘上看 `used_memory` 一条曲线，真到内存逼近 `maxmemory` 时才想起查里边装了什么。一旦用错排查手段，本来只是容量告警，往往会被自己亲手升级成 P0 事故。

### 1.1 大流量下扫描的风险

线上 Redis 是单线程模型，高峰期哪怕跑 `SCAN` 也会抬高尾延迟，`MEMORY USAGE` 遇到百万级 Hash 或 ZSet 还会拉高 CPU 抖动。

我接手过一次大促压测事故，研发用 `SCAN 1000` 配 `TYPE` 遍历 4,200 万键，跑到第 6 分钟实例 P99 从 1.2ms 涨到 43ms。若误敲 `BIGKEYS`，遇到超 500 万元素的 Set 同样会打出明显尖刺。

### 1.2 离线分析的收益边界

离线 RDB 分析只读静态快照，解析、聚合和分桶全在独立分析机完成，对线上零入侵。它的边界是只能反映快照时刻的截面数据，且已过期但尚未惰性淘汰的键仍会出现，需要单独剥离。

容量规划、大 Key 治理、过期风暴预警这几类任务用几小时前的快照完全够用；毫秒级热点键仍需交给 `--hotkeys` 或代理层统计。

## 二、无损获取生产快照的操作路径

离线分析的第一步不是写代码，而是安全地拿到一份完整、未损坏且不会拖垮主库的 RDB 文件。拿快照这一步如果没做好，后面所有统计都会建立在风险甚至脏数据之上。

### 2.1 从节点摘取快照流程

生产环境严禁在高负载主节点直接 `BGSAVE`，64GB 实例 fork 拷贝页表可能阻塞数十到数百毫秒。最稳妥的来源是只读从节点或备份系统的定时快照，同时确认宿主机空闲内存达到实例已用内存的 1.3 倍以上。

执行前先查从节点 `INFO persistence` 的 `rdb_last_bgsave_status` 与耗时。若开启混合持久化，需确认解析器兼容前缀 RDB 加尾部 AOF 的格式。

### 2.2 校验文件与带宽限流

拿到 `dump.rdb` 后拉到独立分析机，用 `rsync --bwlimit=80000` 限速 80MB/s 避免打满主从复制网卡；12GB 文件约需 2 分半钟。完成后立刻用 `redis-check-rdb` 校验 CRC，确保文件未截断。

分析机建议独立挂载 100GB 以上 SSD，避免临时 CSV 把 Kubernetes 节点根分区或业务盘写满。

## 三、全量解析流程与工具链选型

拿到合法的 RDB 文件后，接下来要把二进制字节流还原成可查询的结构化明细。整个离线链路可以拆解成快照获取、格式校验、流式解析、聚合画像、报告告警五个阶段。

```mermaid
flowchart LR
    A[只读从节点] -->|BGSAVE 或定时备份| B[dump.rdb 快照]
    B -->|rsync 限速 + CRC 校验| C[独立分析机]
    C -->|rdb / redis-rdb-cli| D[流式 CSV 明细]
    D -->|Python 前缀聚合| E[大 Key 与内存画像]
    D -->|SQL 分桶统计| F[TTL 过期分布与峰值]
    E --> G[钉钉/企微周报告警]
    F --> G
```

### 3.1 常见解析工具横向对比

市面上能解析 RDB 的工具有好几套，底层语言和适用规模差异很大。小集群图省事可以用 Python 生态，但面对几十 GB 以上的二进制快照，语言本身的吞吐差距会直接决定你是要等 4 分钟还是等 4 小时。

| 工具名称 | 开发语言 | 10GB 文件耗时 | 内存占用估算 | 高版本 RDB 兼容 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| `rdbtools` | Python | 约 140～220 分钟 | 500MB～2GB | 需跟进社区补丁 | 小型实例（< 1GB）快速抽查 |
| `redis-rdb-cli` (rct) | Java | 约 6～12 分钟 | 1GB～3GB | 兼容至 RDB v11 | 中大型生产集群主力推荐 |
| `rdb` (Go 版) | Go | 约 3～6 分钟 | 200MB～600MB | 需确认版本矩阵 | 自动化流水线与高并发解析 |
| `redis-check-rdb` | C | 约 1～2 分钟 | < 200MB | 与服务端版本一致 | 仅做文件完整性与基础统计 |

我在超过 5GB 的 Redis 实例上都已淘汰纯 Python 的 `rdbtools`，主力使用 Go 解析器或 `redis-rdb-cli`，再将扁平 CSV 交给 Python/SQL 做二次画像。临时看 300MB 小快照时，记得加 `--bytes 10240` 过滤小键。

### 3.2 高版本兼容与提速策略

Redis 6.2 到 7.2 把底层紧凑编码从 ziplist 演进为 listpack，RDB 版本升至 10 和 11，老脚本会直接报 `Unsupported RDB version`。建议先用 `redis-check-rdb` 读版本号再路由对应解析器，并将中间结果管道压缩为 `.csv.gz`，磁盘占用可压到 25%。

```bash
#!/usr/bin/env bash
set -euo pipefail

RDB_FILE="/data/rdb/order-6379-20261224.rdb"
OUT_DIR="/data/rdb/report-20261224"
mkdir -p "${OUT_DIR}"

# 1. 先校验快照完整性与 RDB 版本
redis-check-rdb "${RDB_FILE}" | tee "${OUT_DIR}/check.log"

# 2. 使用 rct 解析出大 Key（前 200）与内存明细 CSV
rct -f mem -s "${RDB_FILE}" -o "${OUT_DIR}/memory.csv" -b 1024
rct -f bigkey -s "${RDB_FILE}" -o "${OUT_DIR}/bigkeys.csv" -l 200

# 3. 校验输出行数并压平临时体积
wc -l "${OUT_DIR}/memory.csv" "${OUT_DIR}/bigkeys.csv"
gzip -9 "${OUT_DIR}/memory.csv"
```

这段脚本加了 `-b 1024` 忽略大量几十字节小键，避免 CSV 膨胀到几十 GB。要做全量前缀占比或过期统计时，去掉 `-b` 即可。

## 四、大 Key 扫描与内存口径对齐

解析出 CSV 之后，大家最爱问的第一个问题是：到底多大的键才算大 Key？其实并没有放之四海而皆准的单一数值，String 看字节数，集合类既要看总内存，更要看元素个数。

### 4.1 四类结构的大体量阈值

不同数据结构对主线程的伤害方式不同。一个 5MB 的 String 主要消耗网卡带宽和序列化工夫，而一个包含 10 万个字段的 Hash 虽然总内存可能只有 3MB，但一次 `HGETALL` 就足以让业务请求原地卡顿。

| 数据类型 | 告警阈值（黄色） | 严重阈值（红色） | 典型业务误用 | 推荐拆分方案 |
| --- | --- | --- | --- | --- |
| `String` | > 100KB | > 1MB | 整页 JSON、序列化大对象 | 压缩（zstd/gzip）或拆为 Hash |
| `Hash` | > 5,000 个字段 | > 20,000 个字段 | 整个活动维度的用户映射 | 按用户 ID 尾号分桶成 64/256 个槽 |
| `List` | > 5,000 个元素 | > 20,000 个元素 | 无界队列、未截断动态流 | `LTRIM` 定长截断或迁入 Stream/MQ |
| `Set` | > 5,000 个成员 | > 20,000 个成员 | 全局签到用户池、黑名单全集 | 按日期分片或改用 RoaringBitmap |
| `ZSet` | > 5,000 个成员 | > 20,000 个成员 | 全站总排行榜未清理历史数据 | 只留 TopN 榜单并定期裁剪尾部 |

上面这套阈值是我在电商和内容社区两个业务线反复调出来的经验值。如果你们实例的单线程 QPS 已经超过 8 万，建议把严重阈值再收紧一倍；反之如果是低频后台统计库，可以适当放宽减少噪音告警。

### 4.2 估算值与实际值差异

每次把离线报告发给业务方，总会有人质疑：为什么你算出来的总内存是 48GB，但监控大盘 `used_memory` 写着 62GB，差的那 14GB 去哪了？这其实不是解析工具算错了，而是口径本身存在三层差额。

第一层是 `jemalloc` 对齐与内存碎片，第二层是复制缓冲、客户端缓冲及 Lua 缓存（不进 RDB），第三层是不同版本对 `robj`/`sds` 的估算偏差。汇报时务必同时标注「净数据估算值」、「实际 `used_memory`」及 `mem_fragmentation_ratio`。

下面这段 Python 流式聚合器边读压缩 CSV 边统计前缀内存与无过期占比，并用最小堆维护 Top N 大 Key：

```python
import csv, gzip, heapq, re
from collections import defaultdict

PRE_RE = re.compile(r"^([^:]+:[^:]+):")

def analyze(path, top_n=20):
    st = defaultdict(lambda: [0, 0, 0])  # cnt, bytes, no_ttl
    top = []
    with gzip.open(path, "rt", encoding="utf-8") as f:
        for r in csv.DictReader(f):
            sz = int(r["size_in_bytes"])
            m = PRE_RE.match(r["key"])
            s = st[m.group(1) if m else "other"]
            s[0] += 1; s[1] += sz
            if not r.get("expiry", "").strip():
                s[2] += 1
            it = (sz, r["key"], r["type"])
            if len(top) < top_n:
                heapq.heappush(top, it)
            elif sz > top[0][0]:
                heapq.heapreplace(top, it)
    return st, sorted(top, reverse=True)
```

遇到含数字 ID 或 UUID 的键名，先归一成 `{id}` 再聚合，避免产生几万个碎片前缀。下面是脱敏后的真实故障 JSON 摘要，正是那个 38MB 集合反复打抖主从同步带宽：

```json
{
  "instance": "order-prod-6379",
  "snapshot_time": "2026-12-24T03:00:00+08:00",
  "estimated_data_gb": 47.6,
  "used_memory_gb": 61.2,
  "frag_ratio": 1.29,
  "top_bigkeys": [
    {
      "key": "act:202612:sign_users",
      "type": "set",
      "bytes": 39845888,
      "elements": 2145390,
      "encoding": "hashtable",
      "ttl_days": -1
    },
    {
      "key": "cart:snapshot:{uid_991204}",
      "type": "string",
      "bytes": 4521984,
      "elements": 1,
      "encoding": "raw",
      "ttl_days": 30
    }
  ]
}
```

看到 `ttl_days: -1` 的那一刻基本就破案了：活动早已结束，但这套签到集合既没拆片又没设过期时间，一直在主节点里白白躺了四个多月。类似的问题单靠线上看监控大盘几乎永远发现不了，只有在离线大 Key 和前缀画像并排摆出来时才一目了然。

## 五、过期时间分布与雪崩风险画像

除了大 Key，线上内存长期居高不下和周期性毛刺的另一个头号凶手是过期策略失控。通过离线 RDB 拿到全量键的过期时间戳 `expiry`，我们能一次性画清整个实例的「生命周期地图」。

### 5.1 永不过期键的隐形膨胀

在很多微服务代码里，开发者调 `SET` 时图省事漏传了 TTL 参数，或者在后续 `SET` 覆盖旧值时忘了加 `KEEPTTL`，导致原本带 7 天有效期的缓存变成了永久垃圾。日积月累下来，实例里 60% 以上的内存可能都被这些再也不会被访问的僵尸键霸占。

去年我们在一个 40GB 的用户画像实例上排查，2,800 万个键里有 1,920 万个永不过期，占总内存 68%，源头是两年前重构的推荐模块写入后忘设 TTL。排查时把无过期键和前缀做交叉表，找 Top 10 责任人通常一周能释放 20%～40% 内存。

### 5.2 集中过期峰值的识别法

另一类更隐蔽的风险是「集中过期风暴」。比如每天凌晨 0 点批量刷入 500 万条营销券缓存，所有键都整齐划一地设成 `EX 86400`，或者把 TTL 统一对齐到次日 23:59:59。等第二天同一秒到来，Redis 后台主动过期采样线程和业务回源流量同时拉满，数据库瞬间就被打穿。

| TTL 分桶区间 | 典型来源 | 内存风险等级 | 治理建议 |
| --- | --- | --- | --- |
| 无 TTL（永久键） | 配置字典、漏设过期的历史缓存 | 高（长期泄漏） | 逐前缀排查，补齐默认 TTL 或迁往 DB |
| `< 1 小时` | 验证码、短时限流计数、锁键 | 低（代谢快） | 确认高并发下无热点回源击穿 |
| `1 ～ 24 小时` | 日报汇总、当日活跃态、会话 | 中（易整点扎堆） | 写入时叠加 5%～15% 随机抖动 |
| `1 ～ 7 天` | 热点详情页缓存、推荐快照 | 中（大促膨胀） | 评估业务命中率，适当缩短至 2 天 |
| `7 ～ 30 天` | 用户偏好、历史订单摘要 | 高（冷数据滞留） | 核对是否有低成本冷存储可替代 |
| `> 30 天` | 误设毫秒/秒单位、长周期活动 | 极高（疑为 Bug） | 检查是否多写了 3 个零（误乘 1000） |

在表里我专门点出了 `> 30 天` 这一桶，因为我真抓到过不止一次单位写错的 Bug：Java 代码里本来想设 1 小时（3,600 秒），结果误传成 `TimeUnit.DAYS` 或者把毫秒数塞进秒级接口，导致这批缓存有效期变成了 41 天甚至 114 年。

为了快速定位某几分钟内的过期尖峰，我通常会把导出的 CSV 灌进 DuckDB 或 SQLite，直接跑一段 SQL 按 5 分钟窗口做分桶聚合。比起自己手写一堆 Python 循环，SQL 的表达力和执行速度都要舒服得多。

```sql
WITH base AS (
  SELECT size_in_bytes, CAST(expiry_ts AS BIGINT) AS exp,
         1766516400 AS snap
  FROM read_csv_auto('/data/rdb/report/ttl.csv.gz')
)
SELECT
  CASE
    WHEN exp = 0 THEN '00_NO_TTL'
    WHEN exp < snap THEN '01_STALE'
    WHEN exp - snap < 3600 THEN '02_LT_1H'
    WHEN exp - snap < 86400 THEN '03_1H_24H'
    WHEN exp - snap < 604800 THEN '04_1D_7D'
    WHEN exp - snap < 2592000 THEN '05_7D_30D'
    ELSE '06_GT_30D'
  END AS bucket,
  COUNT(*) AS cnt,
  ROUND(SUM(size_in_bytes) / 1048576.0, 1) AS mb
FROM base GROUP BY bucket ORDER BY bucket;
```

若 `01_STALE`（逻辑过期但仍留内存）占比超过 5%，说明主动清理跟不上写入压力。下面再用 Python 按 5 分钟窗口扫描未来 48 小时的集中过期波峰：

```python
import csv, gzip
from collections import Counter
from datetime import datetime

def find_spikes(path, snap, win=300, min_cnt=50000):
    cnt = Counter()
    with gzip.open(path, "rt", encoding="utf-8") as f:
        for r in csv.DictReader(f):
            e = int(r.get("expiry_ts") or 0)
            if snap <= e <= snap + 172800:
                cnt[(e // win) * win] += 1
    for s, c in cnt.most_common(10):
        if c >= min_cnt:
            t = datetime.fromtimestamp(s).strftime("%m-%d %H:%M")
            print(f"SPIKE {t} keys={c}")
```

之前在一次双十一备战演练里，这段不到 15 行的小脚本立了大功。它直接揪出了次日 `00:00` 到 `00:05` 窗口内堆积着 142 万个即将同时失效的商品详情键，我们连夜给写入逻辑加上了 0～900 秒的随机打散，才避免了零点流量峰值叠加缓存雪崩。

## 六、编码退化与碎片来源深度排查

很多时候实例内存并不只是因为数据量多，而是底层对象编码从紧凑结构退化成了松散的指针结构，导致同样一份业务数据平白无故多吃了 3 到 5 倍内存。离线 RDB 天生记录了每个键的内部编码类型，非常适合拿来做编码体检。

### 6.1 编码晋升的临界触发点

Redis 为了兼顾省内存和高性能，给 Hash、List、Set、ZSet 都设计了紧凑编码与通用编码双轨制。只要元素个数或单个元素字节数跨过临界阈值，键就会单向不可逆地晋升为 `hashtable` 或 `skiplist`——就算你后面删到只剩 1 个元素，它也再不会退回紧凑编码。

| 数据类型 | 紧凑编码 | 通用编码 | 默认晋升阈值 | 实测内存膨胀倍数 |
| --- | --- | --- | --- | --- |
| `String` | `int` / `embstr` | `raw` | 非整数或长度 > 44 字节 | 约 1.2～1.8 倍 |
| `Hash` | `listpack` | `hashtable` | > 512 字段或值 > 64 字节 | 约 3.5～5.2 倍 |
| `List` | `listpack` / `quicklist` | 拆分节点 | 单节点默认 8KB | 约 1.3～2.0 倍 |
| `Set` | `intset` / `listpack` | `hashtable` | > 512 整数或含非整数 | 约 3.0～4.8 倍 |
| `ZSet` | `listpack` | `skiplist` | > 128 成员或值 > 64 字节 | 约 3.2～4.5 倍 |

之前一个存储浏览记录的 Hash 每键只有 40 个字段，但某个 JSON 值长 72 字节，略超默认 64 字节阈值，导致全库 600 万个 Hash 全部退化成 `hashtable`。

压测确认 CPU 可接受后，我们将 `hash-max-listpack-value` 调到 128 字节并重写旧键，单实例省下 11.4GB 内存。

另外别忘了 `String` 里的 `embstr` 边界：长度不超过 44 字节的短字符串会和 `robj` 头连在一起一次分配，超过 45 字节就会触发两次内存分配并多出指针开销。如果业务里有一批固定 48 字节的 Trace ID 或冗余状态串，精简掉几个无意义前缀就能带来肉眼可见的收益。

### 6.2 空洞键与前缀倾斜诊断

除了编码退化，分析报告里还有两类数字值得紧盯：一是元素数为 0 或极少的僵尸外壳键，二是单前缀占比超过 40% 的严重倾斜。如果某个 Hash 的键名已经存在但里边只有 1 个 20 字节的字段，单单 `dictEntry` 和键名本身就可能占掉 120 字节以上，元数据开销高达 85%。

另一个高频误区是把海量小字符串直接存成独立顶层 Key，例如 `user:1001:vip=1`。在 1,000 万用户规模下，仅键名与全局字典哈希表开销就能吃掉超过 1.2GB。如果把每 100 个用户聚合成一个 Hash 分桶 `user:b:10` 字段 `1001:vip`，既满足紧凑编码阈值，又能让这部分内存直接打三折。

在自动化审计策略里，我把编码退化、僵尸比例、TTL 异常、大 Key 阈值全部抽成了一张 YAML 策略文件。这样不同业务线的实例可以按体量套用不同告警等级，不用每次改阈值都去动 Python 脚本。

```yaml
audit_policy:
  version: "2.1"
  instance_group: "core-trade-redis"
  thresholds:
    bigkey_string_bytes: 1048576
    bigkey_collection_elems: 20000
    no_ttl_ratio_warn: 0.35
    expired_stale_ratio_warn: 0.05
    expiry_spike_5m_keys: 50000
    frag_ratio_warn: 1.50
  encoding_check:
    hash_listpack_max_elems: 512
    hash_listpack_max_value: 64
    zset_listpack_max_elems: 128
  ignore_prefixes:
    - "cfg:global:"
    - "dict:static:"
```

配置文件里专门留了 `ignore_prefixes`，用来放行那些本来就该永久驻留的全局配置字典和静态码表。做好白名单降噪非常关键，否则值班同学每周都被同样的 10 个合法配置键告警轰炸，用不了两周就会把周报直接拖进回收站。

## 七、定期体检闭环与安全治理方案

把离线分析做一次救火并不难，真正能体现工程价值的，是把它固化成每周自动运行的健康体检，并且在发现问题后有一套不伤业务的渐进治理流程。

### 7.1 自动化巡检任务编排

我目前的做法是在凌晨 04:00 业务低谷期，通过定时任务自动拉取前一天备份好的从节点 RDB，顺序执行校验、解析、聚合、对比上周基线四步操作。只要某项指标触发 YAML 策略阈值，或者某个业务前缀一周内存净增长超过 15%，系统就会自动推一张带责任人标签的卡片到运维群。

下面是我线上的调度包装脚本核心逻辑，包含了磁盘预检、任务超时控制、历史文件清理和状态码回传。

```bash
#!/usr/bin/env bash
set -euo pipefail

INSTANCE="${1:?usage: run_rdb_audit.sh <instance_name>}"
DATE_TAG="$(date +%Y%m%d)"
WORK="/data/rdb_audit/${INSTANCE}/${DATE_TAG}"
mkdir -p "${WORK}"

# 磁盘剩余低于 40GB 直接拒绝启动，防止打满分析机
FREE_GB="$(df -BG /data | awk 'NR==2{gsub("G","",$4); print $4}')"
if (( FREE_GB < 40 )); then
  echo "ERROR: low disk ${FREE_GB}G < 40G" >&2
  exit 2
fi

timeout 3600 rsync --bwlimit=80000 -av \
  "backup-node:/redis/${INSTANCE}/dump.rdb" "${WORK}/dump.rdb"

/opt/rdb/analyze_pipeline.sh "${WORK}/dump.rdb" "${WORK}"
find "/data/rdb_audit/${INSTANCE}" -maxdepth 1 -mtime +7 -exec rm -rf {} +
```

有了这份 `find ... -mtime +7` 自动清理逻辑，分析机磁盘就能长期维持在一个稳定的水位，再也不用担心隔两个月被历史几十份大快照悄无声息撑爆。同时也建议只把聚合后的 JSON 摘要和 Top 200 报告永久入库，方便按月画趋势对比图。

### 7.2 治理灰度与回滚预案

发现大 Key 和过期隐患之后，千万不能直接跑 `DEL bigkey` 一刀切。在 Redis 里同步释放一个包含 200 万元素的 Set，会瞬间阻塞主线程数百毫秒甚至数秒；哪怕打开了 `lazyfree`，对于未开启该特性的老版本或特殊命令路径也要格外小心。

标准的删除手法是先用 `UNLINK` 异步解绑，或者用 `SSCAN` / `HSCAN` 每次取 500 个元素分批 `SREM` / `HDEL` 并休眠 10ms，直到集合变空后再清理外壳键。如果是业务仍在读写的核心键，还要采用「双写新分片 + 读灰度切流 + 对比一致 + 下线老键」的四步法。

为了让大家直观看到治理效果，下面是我保存的一次真实 64GB 订单实例治理前后的内存分布字符图。核心手段是清理 3 个无过期僵尸前缀、拆分 1 个千万级签到 Set、并给凌晨零点过期的营销键加上随机打散。

```text
[治理前 净内存: 47.6GB | 实际: 61.2GB | 碎片率: 1.29]
  no_ttl 僵尸前缀   |████████████████████  | 18.4GB (38.7%)
  大 Key 集合未拆分 |██████████████        | 12.1GB (25.4%)
  正常短期缓存      |██████████            |  9.3GB (19.5%)
  其他业务数据      |████████              |  7.8GB (16.4%)

[治理后 净内存: 23.8GB | 实际: 26.9GB | 碎片率: 1.13]
  正常短期缓存      |██████████            |  9.6GB (40.3%)
  其他业务数据      |████████              |  7.9GB (33.2%)
  拆片后活动数据    |██████                |  5.2GB (21.8%)
  合法永久字典      |█                     |  1.1GB ( 4.7%)
```

治理完成两周后，实例内存水位从 94% 压回 42%，还省下了两台高配实例的扩容预算。

## 八、六个高频坑与上线前检查清单

总结完流程和脚本，最后把我自己在多次线上排查中实实在在踩过的坑整理成两张速查表。建议团队每次搭离线分析流水线或做大 Key 清理前，先对着核对一遍。

### 8.1 排查中踩过的六个高频坑

| 编号 | 高频坑现象 | 底层根因 | 正确规避方案 |
| --- | --- | --- | --- |
| 1 | 线上主节点拉快照触发阻塞告警 | 在高负载主节点直接 `BGSAVE` 引发 fork 页表拷贝停顿 | 改从只读从节点或定时备份文件拉取，留足 1.3 倍空闲内存 |
| 2 | 解析大 RDB 时工具崩溃或跑数小时 | 误用纯 Python `rdbtools` 全量解析 20GB 以上快照 | 改用 `redis-rdb-cli` 或 Go 版解析器，按需过滤小键 |
| 3 | 报错 `Unsupported RDB version` | Redis 7.x 的 RDB 版本升级并引入 listpack 编码 | 提前跑 `redis-check-rdb` 识别版本号，升级匹配解析器 |
| 4 | 解析总内存比监控 `used_memory` 少 20% | 未计入 `jemalloc` 碎片、复制缓冲区与客户端缓冲 | 汇报时同时列出净数据估算值与实际内存及碎片率 |
| 5 | `UNLINK` 或 `DEL` 时主线程卡死 | 老版本或未开启异步删除时同步释放超大集合 | 用 `HSCAN`/`SSCAN` 分批删除（每批 500 项，间隔 10ms） |
| 6 | 过期分布图误判存在大量「过期键」 | 忽略了快照时刻尚未被惰性淘汰的已过期键 | 按快照时间戳单独划出 `EXPIRED_STALE` 桶并重点观察比例 |

### 8.2 落地前必须核对的清单

| 序号 | 检查项 | 合格标准 | 责任角色 |
| --- | --- | --- | --- |
| 1 | 快照来源确认 | 来自从节点或备份系统，未在主节点临时触发 `BGSAVE` | 运维/DBA |
| 2 | 传输带宽限速 | `rsync` 开启 `--bwlimit`，未冲击主从复制网卡 | 运维/DBA |
| 3 | 文件完整性校验 | `redis-check-rdb` 返回校验通过，无截断报错 | 运维/DBA |
| 4 | 分析机独立资源 | 独立挂载 SSD，剩余空间至少为 RDB 压缩体积的 5 倍 | 运维/平台 |
| 5 | 业务前缀归一规则 | 正则已屏蔽随机 ID 和时间戳段，白名单含静态字典 | 研发/运维 |
| 6 | TTL 时间戳对齐 | 分桶基准时间使用快照生成时间，而非脚本运行时间 | 研发/运维 |
| 7 | 敏感数据脱敏 | 报告若含键名样本，确认未泄露手机号、Token 等隐私字段 | 安全/研发 |
| 8 | 清理与回滚方案 | 大 Key 清理采用分批脚本或双写灰度，严禁直接删业务热键 | 研发/DBA |

把离线 RDB 深度分析跑顺之后，它就像给你的 Redis 集群装了一台定期做 CT 扫描的体检仪。平时提前把 10% 的内存隐患消灭在周报里，远比凌晨三点对着满屏红色告警手忙脚乱从容得多。
