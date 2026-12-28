# Redis 布谷鸟过滤器实战：支持删除的亿级去重与扩容取舍

> 广告风控链路日增 1.2 亿条待去重 URL，早期用布隆过滤器扛住了查询压力，却在「撤销误报记录」时彻底卡壳。
> 换成计数布隆后内存暴涨 4 倍，宿主机直接 OOM；最终切到 RedisBloom 布谷鸟过滤器才稳住场面。
> 但布谷鸟并非银弹：单实例无法平滑扩容、重复写入会抬高误判率、满载还会直接报错。
> 这篇文章复盘我经手的亿级去重改造，把容量精算、分片迁移与六个踩过的坑完整摊开。

## 一、从布隆过滤器删除难题说起

### 1.1 一次误删引发的血案

去年双十一预热期间，风控侧有一条规则误判了 32 万条正规推广链接。业务方要求两小时内从去重集合里剔除这批记录，否则重复曝光会触发客诉。

棘手的是当时底层用的是标准 Redis 布隆过滤器。布隆通过多个哈希函数把元素映射到同一个 bit 数组，某一位往往同时被 5 到 8 个不同元素置为 1。

如果直接把这批 URL 对应哈希位置回写为 0，其余命中同一位置的正常 URL 会瞬间变成漏网之鱼。更隐蔽的是，部分元素被误删后，布隆过滤器会出现假阴性，原本该拦住的重复请求直接穿透进下游计费系统。

我们当时试图用主从切换或重建快照绕开，但 1.2 亿条历史全量数据从离线数仓回灌需要将近 50 分钟。在限流高压窗口期，50 分钟的重灌窗口根本无法接受，最终只能临时给这批 URL 打业务黑名单补丁。

这笔临时补丁在第二天又暴露了新问题：黑名单查询走独立 MySQL 表，百万级并发下连接池很快打满。我们意识到临时外挂挡不住长期流量，必须从底层选型上换掉不可删除的方案。

### 1.2 计数变体为何仍不划算

事后第一反应是改用计数布隆过滤器，把每个 bit 扩成 4 位或 1 字节计数器，删除时把计数器减一即可。理论可行，实际成本却让人望而却步。

标准布隆按 1% 误判率计算，每条元素大约占 9.6 bit；若改用 8 bit 计数器，内存直接膨胀到原来的 8 倍。即便压缩成 4 bit 饱和计数器，一旦某个槽位被高频元素刷到 15 上限，后续减一仍会丢失准确基数。

更麻烦的是饱和上限引发的隐性漏洞：高频元素把计数器打满后，后续删除无法反映真实减少量，之后再删该元素的其他副本，会把相邻元素的共享位减成 0，反而放大假阴性。

另外，计数布隆在 Redis 原生环境里少有成熟模块支持，绝大多数团队只能在应用层造轮子，跨节点并发递减很容易出现竞态。相比之下，布谷鸟过滤器把元素压缩成短指纹放进独立桶槽内，天生支持删除，且空间利用率更高。

| 方案 | 亿级元素内存占用 | 支持安全删除 | 1% 误判率实测 | 动态扩容能力 | 运维接入成本 |
| --- | --- | --- | --- | --- | --- |
| 标准布隆过滤器 | 约 115 MB | 不支持 | 0.98% | 仅支持追加扩容 | 低，原生命令 |
| 计数布隆过滤器 | 约 920 MB | 支持（需防下溢） | 0.95% | 差，迁移慢 | 中，需自写脚本 |
| 布谷鸟过滤器 | 约 168 MB | 支持原生命令 | 0.72% | 不支持原地平滑扩 | 中，RedisBloom 模块 |
| Cuckoo+分片架构 | 8 分片约 210 MB | 支持且可局部重建 | 0.65% | 支持整分片横向扩 | 中高，需路由层 |

## 二、布谷鸟过滤器的底层原理拆解

### 2.1 双桶定位与踢出机制

布谷鸟过滤器把哈希表划分为若干桶，每个桶通常放 2 个或 4 个槽位，每个槽只存一个固定位宽的指纹而非完整字符串。新元素到来时只映射到两个候选桶：第一个桶由主哈希决定，第二个桶由指纹再哈希后与主桶异或得到。

这个异或技巧是布谷鸟过滤器的精髓：无论元素被踢出去多少次，只要手里拿着指纹，就能反复算回自己的另一只备用桶，不需要保存原元素明文。

如果两个候选桶里还有空槽，直接写入结束；若两个桶都满了，就随机挑选一个已有指纹踢出去，被踢出的指纹按同样规则寻找自己的备用桶，形成链式搬移。

为了防止死循环，过滤器维护一个最大踢出次数上限，默认通常是 500 次。一旦超过上限仍找不到空位，就会判定当前过滤器过载或桶布局恶化，直接返回写入失败。

我们在压测中观察过装填率从 60% 往上爬的过程：60% 以下链式搬移平均不到 2 步，超过 85% 后单次写入平均要搬移 18 步，p99 延迟开始明显抬头。

```mermaid
flowchart TD
    A[接收元素] --> B[计算主桶 i1 与指纹 fp]
    B --> C[备用桶 i2 = i1 XOR hash fp]
    C --> D{i1 或 i2 有空槽}
    D -- 有 --> E[写入指纹成功]
    D -- 无 --> F[随机踢出一个旧指纹]
    F --> G[沿备用桶连锁搬移]
    G --> H{搬移次数 > maxIterations}
    H -- 否 --> E
    H -- 是 --> I[报错 Filter Full 并告警]
```

### 2.2 指纹长度与误判率权衡

布谷鸟过滤器的误判率主要取决于指纹位宽 f 和桶中槽位数 b。按经典论文估算，桶宽为 4 时，8 位指纹的误判率约为 `2b / 2^f` 附近，实际在 1% 到 3% 区间波动；把指纹提到 12 位，误判率能压到 0.05% 以下。

指纹越宽意味着内存线性上升。在 RedisBloom 中，`CF.RESERVE` 接收 `error_rate` 参数，模块会根据目标容量与误判率自动反推所需指纹位数并向上取整到字节边界。

需要特别留意装填率上限。布隆可以塞满 90% 以上，布谷鸟过滤器在负载超过 85% 到 90% 时，踢出链长度会呈指数级拉长，单次写入延迟从几十微秒飙升到毫秒级。

还要理解桶宽的作用。桶宽设为 4 相比桶宽 1 能显著提高空间效率，但 RedisBloom 在某些版本中默认按粗略容量推导桶宽，如果不显式传 `BUCKETSIZE 4`，实际占用可能比估算高出两成左右。

因此我在线上永远给容量预留 1.5 倍到 2 倍冗余，宁可多花几十兆内存，也不愿在高峰期看到 `maxkicks` 频繁飙高或直接报满载错误。

## 三、布谷鸟过滤器部署与容量规划

### 3.1 容量与桶宽参数精算

团队当时的目标规模是 1.2 亿条 URL 去重，考虑到未来半年增长，预留到 2 亿条容量，目标误判率设为 `0.001`（千分之一）。注意 `CF.RESERVE` 的容量参数指的是预估最大元素数，不是字节数。

自建申请云主机内存切片时，必须把 Redis 进程自身元数据、客户端缓冲区和主从复制缓冲区一并计入。我们按过滤器净内存的 1.25 倍估算宿主机内存，外加每个节点 1 GB 固定余量。

我写了一段本地估算脚本，在采购内存规格前先用它把不同规模下的字节开销算清楚，避免上线后深夜紧急扩容。脚本采用 1.5 倍装填冗余与 4 槽桶模型，结果与线上实测误差控制在 10% 以内。

```python
import math

def estimate_mb(cap: int, err: float = 0.001, bucket_size: int = 4) -> dict:
    fp_bits = max(6, math.ceil(-math.log2(err)))
    buckets = math.ceil(cap * 1.5 / bucket_size)
    raw_mb = buckets * bucket_size * fp_bits / 8 / (1024 * 1024)
    return {"cap": cap, "fp_bits": fp_bits, "mem_mb": round(raw_mb * 1.25, 1)}

for cap in (10_000_000, 80_000_000, 200_000_000):
    print(estimate_mb(cap))
```

### 3.2 模块加载与镜像构建

生产环境不推荐在已有在线 Redis 上混装业务数据与过滤器，因为 `CF.RESERVE` 预分配大块内存和后台 RDB 持久化会抢占主线程。我们单独划出一组 8 分片专用节点专门承载布谷鸟过滤器。

构建镜像时优先选择官方 Redis 模块生态镜像并显式锁定版本，避免最新版引入未验证的序列化变更。下面是我们定制的精简 Dockerfile，固定模块版本并关闭无关示例配置。

```dockerfile
FROM redis/redis-stack-server:7.2.0-v10
COPY redis.conf /usr/local/etc/redis/redis.conf
COPY redisbloom.so /opt/redis/modules/redisbloom.so
RUN chmod 755 /opt/redis/modules/redisbloom.so && chown -R redis:redis /data
USER redis
EXPOSE 6379
CMD ["redis-server", "/usr/local/etc/redis/redis.conf"]
```

配置文件里重点设置 `protected-mode no` 仅绑定内网网卡、`maxmemory-policy noeviction` 防止过滤器键被静默淘汰，同时限制单个过滤器实例不超过 8000 万容量。

此外务必把 `save` 持久化策略调成按波峰之后的低峰期触发，并开启 `no-appendfsync-on-rewrite yes` 降低磁盘抖动。我们有一次因为白天触发全量 RDB 重写，单节点主线程卡顿 1.8 秒，差点引发健康检查摘流。

| 单实例规划容量 | 目标误判率 | 桶宽 | 约需指纹位数 | 估算内存 | 适用业务场景 |
| --- | --- | --- | --- | --- | --- |
| 1000 万 | 0.001 | 4 | 10 位 | 29.5 MB | 单接口短周期防重放 |
| 3000 万 | 0.001 | 4 | 10 位 | 88.5 MB | 营销活动参与去重 |
| 8000 万 | 0.001 | 4 | 10 位 | 236.0 MB | 核心域单分片上限 |
| 8000 万 | 0.0001 | 4 | 14 位 | 330.5 MB | 支付幂等高敏去重 |
| 2 亿（8 分片合计） | 0.001 | 4 | 10 位 | 约 590 MB | 全局 URL 去重集群 |

## 四、核心增删查接口与原子化封装

### 4.1 单条写入去重命令选择

RedisBloom 提供了一组 `CF.*` 原生命令，接口看似简单，但 `CF.ADD` 和 `CF.ADDS` 的语义差异直接决定误判率会不会悄悄恶化。

`CF.ADD` 每次调用都会往桶里写入一个新指纹，哪怕同一个元素已经存在。如果上游重试逻辑把同一条记录写了五次，过滤器里就躺着五个完全一样的指纹，既浪费桶空间又拉高假阳性。

`CF.ADDS` 才是幂等语义：先检查元素是否已在集合中，存在则保持数量 1 不改写，不存在才插入。经验上凡是上游可能存在重试的场景，一律优先使用 `CF.ADDS`。

再来看看查询与删除。`CF.EXISTS` 返回 0 或 1 判定存在性，`CF.COUNT` 返回估算副本数量，`CF.DEL` 删除时只移除一个匹配指纹，不会把同元素的多份副本一次清空。

这意味着如果历史上用 `CF.ADD` 写入了三份副本，只调用一次 `CF.DEL` 后 `CF.EXISTS` 仍然返回 1。所以删数逻辑必须配合幂等写入规范，或者通过业务表记录写次数逐次扣减。

```bash
# 预分配 8000 万容量、桶宽 4、误判率 0.001 的过滤器
CF.RESERVE dedup:url:d0 80000000 BUCKETSIZE 4 MAXITERATIONS 500

# 幂等写入并核对计数，避免重试写入重复指纹
CF.ADDS dedup:url:d0 "https://trace.example.com/item/9981"
CF.EXISTS dedup:url:d0 "https://trace.example.com/item/9981"
CF.COUNT dedup:url:d0 "https://trace.example.com/item/9981"

# 删除误判元素（仅移除一个匹配指纹）
CF.DEL dedup:url:d0 "https://trace.example.com/item/9981"
CF.INFO dedup:url:d0
```

### 4.2 批量去重与异常捕获

业务侧单次请求往往携带 50 到 200 条候选 URL，逐条发网络 RTT 会让吞吐惨不忍睹。我们在客户端使用 Pipeline 合并执行，并把 `CF.ADDS` 拆分到按分片分组后的批量请求中。

同时必须区分三类返回结果：正常写入返回 1，已有重复返回 0，底层满载或参数错误会抛出异常。很多团队用默认异常吞掉日志，结果过滤器满载后整条风控链路静默失效。

我们的封装要求所有写操作都按哈希槽聚合后再发 Pipeline，捕获到 `filter is full` 时立即打点上报告警并切走降级开关，而不是把异常原样抛给上游反复重试雪上加霜。

```python
import hashlib
from redis.exceptions import ResponseError

def filter_batch(r, items, shards=8):
    groups = {}
    for it in items:
        s = int(hashlib.md5(it.encode()).hexdigest()[:8], 16) % shards
        groups.setdefault(s, []).append(it)
    new_items, dups = [], []
    for s, batch in groups.items():
        key = f"dedup:url:d{s}"
        pipe = r.pipeline(transaction=False)
        for it in batch:
            pipe.execute_command("CF.ADDS", key, it)
        try:
            res = pipe.execute()
        except ResponseError as e:
            raise RuntimeError(f"full:{key}") from e
        new_items += [it for it, ok in zip(batch, res) if ok]
        dups += [it for it, ok in zip(batch, res) if not ok]
    return new_items, dups
```

## 五、亿级去重架构与分片扩容策略

### 5.1 客户端路由与槽位设计

布谷鸟过滤器一旦扩容，本质上需要新建更大容量的过滤器并把旧指纹重新打散写入，无法原地扩桶。这种特性决定了它不能像普通 Redis Hash 那样在大 key 上持续追加。

我们的做法是从第一天就按业务维度做客户端一致性分片：先把业务线与前缀确定哈希槽位，单分片容量严格封顶在 5000 万到 8000 万。这样扩容时只需新增分片，单次迁移影响面控制在 1/8 以内。

如果使用 Redis Cluster，需要保证所有 `CF.*` 命令只操作单个 key，避免跨槽报错 `CROSSSLOT`。由于我们按客户端路由并按 key 独立迁移，天然规避了 Cluster 跨槽问题，同时还能在路由层做灰度切流。

为了防止扩容期间新老分片路由信息不一致，我们把「分片数与槽位映射表」收口到配置中心，并在客户端缓存带版本号的热更新。新分片就绪前先预置只读拒绝标记，等迁移完成再把写标记打开。

### 5.2 在线分片数据迁移方案

当某个分片使用率超过 65% 时，必须触发扩分片迁移。RedisBloom 提供了 `CF.SCANDUMP` 和 `CF.LOADCHUNK` 这一对游标迭代命令，可以把旧过滤器按块导出并灌入新过滤器，期间不阻塞读取。

迁移核心原则是「双写开路、只读验证、切流旧读、静默清理」四步走。先让应用层向新旧两个分片同时写入并返回旧分片结果；待增量追平后抽样比对 `CF.INFO` 中 `size` 与 `number_of_items`，再切换读流量到新分片。

```mermaid
sequenceDiagram
    participant App as 路由层
    participant Old as 旧分片 CF-0
    participant Job as 迁移任务
    participant New as 新分片 CF-8
    App->>Old: 阶段1 双写 CF.ADDS
    App->>New: 阶段1 双写 CF.ADDS
    Job->>Old: CF.SCANDUMP iter=0
    Old-->>Job: 返回游标与二进制块
    Job->>New: CF.LOADCHUNK iter chunk
    loop 直到游标归零
        Job->>Old: 续调 SCANDUMP
        Job->>New: 续传 LOADCHUNK
    end
    App->>New: 阶段3 校验后切读新分片
    App->>Old: 阶段4 观察24h后下线
```

实际跑迁移时，`CF.SCANDUMP` 返回的块数据在 Python 客户端里是 bytes 类型，必须保持原始二进制透传给 `CF.LOADCHUNK`，绝不能转成 UTF-8 字符串，否则会破坏指纹位图。

```python
def migrate_cuckoo(src, dst, src_key: str, dst_key: str, cap: int):
    try:
        dst.execute_command("CF.RESERVE", dst_key, cap,
                            "BUCKETSIZE", 4, "MAXITERATIONS", 500)
    except Exception:
        pass  # 目标桶已存在时跳过创建
    cur, chunks = 0, 0
    while True:
        cur, data = src.execute_command("CF.SCANDUMP", src_key, cur)
        if cur == 0 and not data:
            break
        dst.execute_command("CF.LOADCHUNK", dst_key, cur, data)
        chunks += 1
    print(f"migrated chunks={chunks} src={src.execute_command('CF.INFO', src_key)}")
```

对于 8000 万容量、约 236 MB 的分片，实测 `SCANDUMP` 全程约 18 秒完成，期间单核 CPU 占用稳定在 35% 以下，完全不影响线上主读流量。

| 迁移阶段 | 读写开关配置 | 校验指标 | 回滚动作 | 预计窗口 |
| --- | --- | --- | --- | --- |
| 预热建桶 | 仅读旧分片 | 新键 `CF.INFO` 存在 | 删除新键重来 | 30 秒 |
| 双写追平 | 双写+仅读旧 | 写成功率 >=99.99% | 关闭双写开关 | 2 分钟 |
| 快照灌数 | 双写+读旧 | 灌块进度每 200 块打印 | 重建新键 | 20 秒 |
| 对账切读 | 双写+灰度读新 | 命中率偏差 <=0.1% | 路由切回旧分片 | 15 分钟 |
| 清理下线 | 写新+读新 | RDB 稳定快照完成 | 恢复双写 | 24 小时后 |

## 六、高并发压测与内存占用实测

### 6.1 实测吞吐与延迟基线

我们在 1.2 亿存量数据基础上补压到 2 亿条容量，用 8 分片集群承载，每台节点分配 8 GB 内存、强绑 4 核 CPU 跑 RedisBloom。压测脚本模拟 80% 历史重复键与 20% 新增键混合负载。

压测结果比预想更漂亮：`CF.ADDS` 吞吐稳定在 11.4 万 QPS/节点，p99 延迟 0.62 ms。相比之下，同规模计数布隆如果落在应用层做 Lua 原子加减，因为脚本解释与字符串哈希开销，p99 冲到 2.8 ms 以上。

我们也顺带测了短时突发写入。当单分片 QPS 瞬时翻到 20 万且全是新元素时，踢出链变长让 p99 升到 2.1 ms，但未出现丢包或超时；随后 30 秒流量回落后延迟立刻恢复基线。

```json
{
  "cluster": "cuckoo-url-dedup-8shard",
  "total_items": 120000000,
  "reserved_capacity_per_shard": 25000000,
  "metrics": {
    "qps_per_node": 114200,
    "p99_latency_ms": 0.62,
    "false_positive_rate": 0.00068,
    "max_kicks_peak": 41,
    "memory_rss_mb_per_shard": 312
  }
}
```

### 6.2 误判率监控告警规则

布谷鸟过滤器最怕的不是单点误判，而是「静默劣化」。一旦某分片连续被重复写入导致指纹堆积，或者动态扩容触发过多小过滤器，`expansion_rate` 和 `maxkicks` 会悄悄爬升，直到撞上满载阈值。

我们通过采集 `CF.INFO` 的关键字段转成 Prometheus 指标，重点盯住元素占比、过滤器个数与风险踢出次数三个维度。只要元素数超过预留容量的 78%，或单次统计窗口内 `maxkicks` 超过 80，立即触发扩分片工单。

在值班告警上还要防误报：维护窗口重建过滤器期间会短暂触发指标空值，告警规则里加了 `for: 2m` 持续窗口，并让采集器在缺失指标时输出 `-1` 而不是直接断链。

```yaml
groups:
  - name: redisbloom-cuckoo-alerts
    rules:
      - alert: CuckooFilterLoadHigh
        expr: cuckoo_items / cuckoo_capacity > 0.78
        for: 5m
        labels: { severity: warning }
      - alert: CuckooFilterFull
        expr: increase(cuckoo_full_errors[5m]) > 0
        labels: { severity: critical }
      - alert: CuckooMaxKicksHigh
        expr: cuckoo_max_kicks > 120
        for: 2m
        labels: { severity: warning }
```

| 监控指标字段 | 含义说明 | 正常基线 | 告警阈值 | 异常根因定位 |
| --- | --- | --- | --- | --- |
| `number_of_items` | 当前估算元素总数 | 对应已有去重数 | 达容量 78% | 业务流量突增或重试写 |
| `capacity` | 预留总槽位容量 | 预分配固定值 | 不应变更 | 误触发动态扩容 |
| `number_of_filters` | 内部层叠过滤器数 | 恒为 1 | >=2 | 未预分配导致自动倍增 |
| `maxkicks` | 最大连锁踢出轮数 | <30 | >=120 | 装填率过高或重复写入 |
| `bytes_per_fp` | 每指纹所占字节 | 1~2 字节 | >3 字节 | 误判率配置过严 |

## 七、六个高频坑与排障实录

上线前半年我们在测试和生产一共踩了六个典型坑，几乎全部来自对布谷鸟数据结构特性的误判。下面逐条给出真实现象、根因定位与落地修复手段，供大家排雷。

| 高频坑 | 故障现象与报错 | 根因分析 | 工程修复方案 |
| --- | --- | --- | --- |
| 重复写入堆指纹 | 同 key 多次 `CF.ADD` 后误判率翻 3 倍 | 每次写入新增独立指纹占用桶槽 | 统一改 `CF.ADDS`，严禁依赖 `ADD` |
| 误用 `CF.DEL` 删重复 | 删除一次后仍命中，或误删合法项 | 元素被写多份时 `DEL` 仅删一个；对不存在项删可致假阴性 | 业务侧禁重复写，删前核对来源 |
| 未预分配导致倍增 | `number_of_filters` 持续增长、内存碎片 | 动态 `CF.INSERT` 触发倍增，旧层无法回收 | 启动前 `CF.RESERVE` 且监控 `EXPANSION` |
| 满载抛错未处理 | 高峰期写请求批量失败，下游重复计费 | 装填率超 85% 踢出超 `MAXITERATIONS` | 显式捕获 `filter is full` 并触发扩容 |
| 多 key 混批跨槽 | Cluster 报 `CROSSSLOT Keys in request` | 在同一 Pipeline 操作不同哈希槽键 | 客户端按槽位聚合或加 `{hash_tag}` |
| 单大 Key 阻塞主线程 | 8000万以上实例 RDB 与 FSYNC 超时 | `CF.RESERVE` 大块分配与全量序列化卡顿 | 单分片控制在 8000 万以内，拆分 8 槽 |

其中最容易复发的其实是第一条。早期部分老服务直接调用 `CF.ADD`，平时流量平稳看不出差别，直到某次下游超时引发上游三次重试风暴，同一个 URL 瞬间被写了三遍，风控误判率从 0.07% 飙到 0.9%，差点把正常曝光拦掉。

第二条同样狡猾：某次运营要求撤掉一批误标记录，脚本连续调了两次 `CF.DEL`，由于该元素在历史日志里曾被重复写入，实际只删掉一份指纹，结果第二天灰度巡检又报重复命中。

排障时别急着猜代码，先在目标实例上连跑三条自检命令：看 `CF.INFO` 的 `number_of_items` 与 `capacity` 比值是否失真，看 `SLOWLOG GET 20` 有没有出现 `CF.ADDS` 变慢，再查 `MEMORY USAGE` 是否高于预算。

## 八、上线前检查清单与验收规范

无数踩坑经验告诉我们，去重组件最怕「表象可用、边界爆炸」。每次新建布谷鸟过滤器集群或升级业务接入，我都会按下面清单逐项打勾，全部通过才允许挂生产流量。

| 检查维度 | 检查项 | 验收标准 | 验证手段 |
| --- | --- | --- | --- |
| 容量规划 | 预留容量与单槽上限 | 预留 >=1.5 倍日活，单 key <=8000 万 | 跑估算脚本并核对 `CF.INFO` |
| 命令规范 | 写入接口统一幂等 | 全链路禁用裸 `CF.ADD` | 代码扫描与压测抓包核对 |
| 容错降级 | 满载与超时处理 | 捕获 `filter is full`，降级走数据库兜底 | 故障注入模拟满载报错 |
| 持久化安全 | 内存淘汰策略 | `maxmemory-policy=noeviction` | 校验 `CONFIG GET` 输出 |
| 迁移演练 | 分片迁移回滚 | 迁移 20 秒内完成、切读可秒级回退 | 预发环境全链路演练两次 |
| 监控告警 | 指标采集与阈值 | 装填率 78% 告警，满载零容忍 | 触发测试告警并演练值班响应 |

总结下来，布谷鸟过滤器最适合「需要频繁删除、允许千分之一级微弱误判、且数据规模可切分」的去重场景。一旦你能守住单分片容量红线，配齐 `CF.ADDS` 幂等写入与 `SCANDUMP` 迁移方案，它就能用布隆不到两倍的内存换来源生可删的稳定体验，在亿级风控去重里非常划算。
