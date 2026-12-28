# Redis 跨槽事务避坑实战：Cluster 下批量操作治理

> 单机 Redis 跑得稳稳当当的秒杀和库存批次脚本，迁到 6 节点 Cluster 后半夜连续报出 `CROSSSLOT Keys in request don't hash to the same slot`。
> 更要命的是，部分封装库在 `MGET` 报错后静默降级成串行 `GET`，把原本 12ms 的接口直接拖到 480ms，触发了上游网关熔断。
> 本文复盘我从事故现场到全链路治理的完整落地过程，涵盖键名改造、槽位归并、Lua 封装、并发池控制与灰度验收，帮你少踩同类坑。

## 一、凌晨报警：跨槽异常的真实现场

那是双十一预热期凌晨两点半，订单满减批量校验接口的 P99 从平时的 18ms 突然飙升到 1.4 秒，随后网关报出 502。值班告警群里同时抛出两条异常：一条是 `CROSSSLOT` 错误率暴涨到 17%，另一条是 Redis 某主节点 CPU 打到 92%。

我连上跳板机拉取日志，发现报错集中在一批“批量查券 + 批量扣预占库存”的组合操作上。本地开发环境是 3 主 3 从集群，但测试数据里同一个用户的券和商品库存恰好混在少数几个槽位里，回归时没暴露问题；上线后真实流量打散了键分布，跨槽比例瞬间拉高。

更隐蔽的是，中间件客户端开启了自动拆包兜底，一旦 `Pipeline` 里出现跨槽返回值，代码就退回逐条 `GET` 重试。结果每次失败相当于把一次批量请求拆成了 400 次独立网络往返，不仅把超时打穿，还把集群连接数顶到 8000 以上。

```text
2026-11-10 02:31:14.882 ERROR [order-coupon-batch-7] RedisBatchService
Caused by: redis.clients.jedis.exceptions.JedisClusterException:
  CROSSSLOT Keys in request don't hash to the same slot
  batchKeys=436, firstKey=coupon:8821:hold, targetSlot=14219, mixedSlots=89
  fallback_ms=471, retries=3, pool_active=8021, pool_max=8192

2026-11-10 02:31:15.016 WARN  [gateway-route-coupon]
upstream timeout 1200ms, circuitBreaker OPEN for 30s, qps_drop=1840->94
```

### 1.1 现场日志与错误还原

把异常日志和链路追踪串起来后，我看清了完整故障链条。业务代码试图在同一个 `MGET` 或 `MULTI/EXEC` 里读取用户券包、活动库存和限购计数，但这三类键在构造时采用了不同的前缀拼接方式，比如 `coupon:{uid}:8821` 与 `stock:sku:9920`。

在 Cluster 模式下，只要一个命令涉及两个以上的键，所有键必须落在同一个哈希槽内，否则就会立刻抛出 `CROSSSLOT`。很多单机逻辑在迁移初期看似没事，只是因为客户端没有开启严格的槽位预校验，直到流量放大才集中爆发。

排查前十分钟我走了弯路，先怀疑是主从切换导致连接断开，又去查了 `CLUSTER NODES` 的拓扑健康度，结果 6 个节点全部 `master/slave` 状态正常，`cluster_state:ok`。真正指向代码缺陷的，是日志第五行里那句 `mixedSlots=89`，说明这一批 436 个键横跨了 89 个哈希槽。

### 1.2 根因定位四条线索

复盘时我沉淀了一个四步定位法，后来每次遇到集群异常都会按顺序核对。第一步看客户端异常栈里的命令类型，确定是 `MGET/MSET`、事务 `MULTI` 还是 `EVAL` 触发；第二步在日志里打印首批键名和 `CLUSTER KEYSLOT` 结果。

第三步核对连接是否真的连到正确的拓扑，也就是检查客户端是否误用成 `Standalone` 连接连到了某个代理或主节点。第四步对比失败前后的 QPS 与网络包量，如果出现突发 PPT 放大，八成就是兜底逻辑把批量请求打散成了串行重试。

这次事故正是典型的一加四组合：键名没有按槽位设计，触发了 `MGET` 跨槽；客户端兜底又悄悄把批量拆成串行，放大了故障半径。明确这两点之后，治理方案就有了清晰主线。

## 二、为什么集群严禁跨槽与多键事务

很多同事初看 Cluster 文档，只知道“Redis 集群有 16384 个槽”，却忽略了槽位规则对多键命令的硬约束。理解底层路由逻辑，才能选出最合适的工程解法，而不是盲目给所有键都套上大括号。

在 Redis Cluster 架构中，键通过 `CRC16(key) mod 16384` 计算所属槽位，每个主节点负责一部分槽。客户端在发送命令前，会根据本地槽位表直接连向对应主节点，也不再承担代理层的转发职责。

| 命令或操作模式 | 单机是否支持 | Cluster 是否原生支持 | 跨槽时的典型表现 |
| --- | --- | --- | --- |
| 单键 `GET/SET/EXPIRE` | 支持 | 支持 | 按单键槽位直接路由，无额外限制 |
| 多键 `MGET/MSET/DEL` | 支持 | 仅同槽支持 | 键分布在多槽即报 `CROSSSLOT` |
| 事务 `MULTI/EXEC` | 支持 | 仅限于同一连接且同槽 | 一旦包含多槽键或跨节点直接报错 |
| `KEYS` / `SCAN` 全量遍历 | 支持 | `KEYS` 全局禁用，仅 `SCAN` 逐节点 | `KEYS` 会拖垮单节点且只返回局部数据 |
| `FLUSHALL/FLUSHDB` | 支持 | 仅作用于当前连接所在节点 | 误以为清全库，实际只清了一个分片 |
| `Lua EVAL` 多键脚本 | 支持 | 所有 `KEYS[]` 必须同槽 | 传入两个不同槽键直接拒绝执行 |

### 2.1 槽位映射与路由规则

Redis Cluster 的槽位空间固定为 16384 个，生产环境 3 主 3 从时，每个主节点大约承载 5461 个槽。客户端拿到 `MOVED` 或 `ASK` 重定向后更新本地槽位缓存，后续直接命中目标节点，因此路由延迟极低。

问题出在客户端只知道“这个键属于哪个槽”，却无法把一条包含多个槽的请求拆成一条原子命令。哪怕两个槽碰巧落在同一台物理机上，Redis 服务端也只按槽归属做校验，不会替客户端做局部合并。

所以不能抱有“三台机器上总有一台能处理”的幻想。只要键的槽位不同，在协议层就会被直接拒收，必须从业务调用方式或键命名结构上做收敛。

### 2.2 事务与管道边界限制

管道 `Pipeline` 与事务 `MULTI/EXEC` 在 Cluster 下的边界完全不同。普通非事务的 `Pipeline` 允许客户端按槽拆分后发往不同节点，再在应用层汇总结果，但它不具备跨节点的原子性。

而 `MULTI/EXEC` 事务则要求整个事务块绑定在同一条连接、同一个哈希槽上。只要事务里操作的键落入不同槽，服务端会直接拒绝，分布式事务协议如 `WATCH` 也无法跨节点保证线性一致。

```mermaid
flowchart TD
    A["业务收到批量键请求"] --> B{"计算所有键的 CRC16 槽位"}
    B -->|"全部落入同一槽"| C["直接用 Pipeline 或 Lua 执行"]
    B -->|"涉及多个槽位"| D{"是否需要强原子事务"}
    D -->|"否，仅读聚合/批量写"| E["按槽分组拆包，并行 Pipeline"]
    D -->|"是，强一致校验"| F{"键名是否可改造"}
    F -->|"可加 HashTag"| G["改造花括号模板并迁移数据"]
    F -->|"不可改，跨业务实体"| H["分布式锁 + 幂等补偿"]
    E --> I["服务端分片结果归并"]
    G --> C
    H --> J["两阶段提交或事务消息兜底"]
```

## 三、HashTag 键设计与数据迁移

明白了限制之后，第一条治理路线就是收拢键的槽位分布，让强关联的数据天然落进同一个槽。Redis 提供了 `HashTag` 语法，也就是键名里的一对大括号 `{}`，哈希计算只会取括号内的内容。

### 3.1 花括号键名改造规范

比如针对同一个订单的券与库存预占键，我们统一把订单号放进花括号，写成 `order:{2026111099}:coupon`、`order:{2026111099}:stock`、`order:{2026111099}:lock`。这样三者在计算 `CRC16` 时只取 `2026111099`，必然落到同一个槽位。

但这里最容易踩坑的是把括号放得太宽，例如 `redis:{user:8821}:*` 会把单个大客户的所有数据压进同一个槽，造成数据倾斜。我们在规范中明确要求：大括号内的字段只能包含分区主键和固定业务段，绝不允许出现时间戳或通配符。

同时要避免无意义的空括号 `{}` 或多层嵌套。一旦出现 `{a}{b}`，Redis 只会取第一个完整括号内的 `a`，后面的 `b` 会被忽略，线上排查时非常容易误判。

```python
import hashlib

def order_key(order_id: int, biz: str) -> str:
    """为同一订单的多类键统一生成同槽 HashTag。"""
    if not order_id or not biz:
        raise ValueError("order_id and biz are required")
    tag = f"ord{order_id}"
    # 禁止在 tag 内引入冒号或时间戳，防止单槽热点
    if ":" in tag or len(tag) > 32:
        raise ValueError(f"invalid hash tag: {tag}")
    return f"{{order:{tag}}}:{biz}"

def estimate_slot(key: str) -> int:
    # 仅用于估算校验，实际应以 CLUSTER KEYSLOT 为准
    start = key.find("{")
    end = key.find("}", start + 1) if start != -1 else -1
    body = key[start + 1:end] if end > start + 1 else key
    return int(hashlib.sha1(body.encode()).hexdigest()[:4], 16) % 16384
```

### 3.2 存量数据迁移与双写

键名规范落地前，线上已经躺着 1.4 亿条老格式键。直接停写改名是不可接受的，我们采取了“双读兼容 + 异步双写 + 按天灰度切流”的三段式迁移。

第一周代码里保留新旧两个 key 构造器，写操作同时写新键并设置 7 天过期；读操作优先读新键，miss 时回源老键并顺手回填新键。第二周开启后台扫描脚本，按 `SCAN` 游标分批校验新老键数据差异。

第二周末确认双写差异率为 0，才把读流量切到新键并逐步清退老键。整个过程在测试集群上先跑了 3 轮全量回放，重点监控了单槽键数量分布，避免某个大商户触发倾斜。

```bash
#!/usr/bin/env bash
# 校验整改后同业务键是否落在同一槽，并抽查槽位分布
set -euo pipefail
CLUSTER="10.20.4.11:6379"

for uid in 8821 9012 7731; do
  s1=$(redis-cli -c -h "${CLUSTER%%:*}" -p "${CLUSTER##*:}" \
       CLUSTER KEYSLOT "{order:ord${uid}}:coupon")
  s2=$(redis-cli -c -h "${CLUSTER%%:*}" -p "${CLUSTER##*:}" \
       CLUSTER KEYSLOT "{order:ord${uid}}:stock")
  if [[ "$s1" != "$s2" ]]; then
    echo "MISMATCH uid=${uid} s1=${s1} s2=${s2}"
    exit 1
  fi
  echo "OK uid=${uid} slot=${s1}"
done
```

## 四、批量读写治理：从串行到流水线

如果业务确实需要跨多个订单查询券或批量扣减，例如运营后台导出 500 个订单状态，总不能把所有订单都塞进同一个槽。这时就要依靠客户端侧的分片归并和单槽管道复用。

### 4.1 串行批量性能实测

事故前被兜底代码打散的串行方案有多慢？我在隔离环境用 500 个键做了对比压测：单条串行 `GET` 平均耗时 265ms，客户端直连 `MGET` 报错后落回单条并发 16 线程也要 96ms。

改成按槽分组后，500 个键通常落在 8 到 12 个槽位之间，每组内部用非事务 `Pipeline` 打包，一次往返即可完成。整体耗时压到了 11ms 到 19ms，吞吐提升超过 10 倍，而且彻底消除了跨槽错误。

### 4.2 按槽归并流水线封装

封装的核心原则有两条：先用客户端提供的槽位接口对键做分组，再对每个槽组发起独立的 `Pipeline`；任何一个槽组失败时要做局部重试，绝不能因为一个分片超时就抛弃整批已成功的写结果。

对于写操作，我们还引入了幂等键校验，让上层业务在重试时只需要补发失败槽组。下面两段代码是我们实际落地的核心封装，已裁掉内部监控埋点，保留了完整的按槽分组、管道打包与并发归并逻辑。

```python
from collections import defaultdict

def group_by_slot(client, keys):
    groups = defaultdict(list)
    for k in keys:
        groups[client.keyslot(k)].append(k)
    return groups

def fetch_slot_pipeline(client, slot_keys, chunk_size: int = 200):
    out = {}
    for i in range(0, len(slot_keys), chunk_size):
        batch = slot_keys[i:i + chunk_size]
        pipe = client.pipeline(transaction=False)
        for k in batch:
            pipe.get(k)
        vals = pipe.execute(raise_on_error=False)
        for k, v in zip(batch, vals):
            if isinstance(v, Exception):
                raise v
            out[k] = v
    return out
```

管道打包完成后，还需要把多个槽组的结果汇总起来，并保留每个失败槽位对应的键集合。这样后续无论做局部重试还是写脏数据补偿记录，都只需针对失败槽组定向操作，不会波及已经成功的分片。

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def mget_grouped(client, keys, max_workers: int = 8, timeout: float = 0.5):
    groups = group_by_slot(client, keys)
    result, failed_slots = {}, {}
    with ThreadPoolExecutor(max_workers=max_workers) as pool:
        futures = {pool.submit(fetch_slot_pipeline, client, ks): s
                   for s, ks in groups.items()}
        for fut in as_completed(futures):
            slot = futures[fut]
            try:
                result.update(fut.result(timeout=timeout))
            except Exception as exc:
                failed_slots[slot] = str(exc)
    return result, failed_slots
```

这里特别设置了 `timeout=0.5` 秒的单任务等待上限。如果某个槽组发生慢查询或网络抖动，主流程会在半秒内及时感知并收集其余正常槽位的结果，而不是被单个慢分片拖死整个请求线程。

## 五、跨槽原子性替代：锁与 Lua 脚本

读聚合可以按槽拆包，但像“检查库存大于 0 再扣减并记录订单流水”这类操作，一旦要求跨槽原子执行，就不能只靠普通 `Pipeline` 了。我们需要根据冲突粒度选择替代方案。

### 5.1 全局锁与细粒度锁取舍

最直观的做法是引入分布式锁，比如 Redisson 的可重入锁或者基于单个槽键 `SET NX EX` 的轻量锁。但要注意，如果锁键和业务键不在同一个槽，只是多了一次网络往返，并不会让业务本身具备跨槽原子性。

所以我把跨槽场景分成两类：一类是同一订单下的券、库存、限购，这类完全可以通过 HashTag 归入同槽，直接使用 Lua 脚本一步原子完成；另一类是跨商户或跨活动的联动扣减，才使用分布式锁加本地事务表加异步对账。

| 治理方案 | 原子性保证 | 单次 RTT 开销 | 适用场景 | 主要风险点 |
| --- | --- | --- | --- | --- |
| 串行逐条执行 | 单键原子，整体无事务 | N 次往返，延迟高 | 低 QPS 后台运维脚本 | 吞吐极低，易触发超时 |
| `HashTag` 同槽归并 | 单槽内原子，Lua 可跨键 | 1 次往返 | 订单、用户维度的强关联键 | 大括号设计不当引发热点 |
| 按槽分组 `Pipeline` | 分片内批量，无跨槽事务 | 槽位数次往返 | 批量查询、批量幂等写 | 局部失败需业务补偿 |
| 分布式锁 + 幂等补偿 | 最终一致，应用层串行化 | 2 至 3 次往返 | 跨业务实体联动扣减 | 锁超时、死锁、性能瓶颈 |

### 5.2 Lua 脚本同槽封装

对已经完成 HashTag 改造的订单维度操作，我们把原来客户端的 `GET` 加判断再加 `DECRBY` 合并进了 Lua 脚本。服务端执行脚本时天然是单线程串行化的，且只要求 `KEYS[]` 参数全部在同一槽位。

这里有一个经常被忽视的坑：Lua 脚本里引用的动态拼出来的 key 如果没放进 `KEYS`，迁移集群或主从切换时可能打到错误节点。我们代码规范强制要求所有键都显式传入 `KEYS[1]`、`KEYS[2]`，`ARGV` 只传数值和过期时间。

```lua
-- KEYS[1]: {order:ord<id>}:stock
-- KEYS[2]: {order:ord<id>}:coupon
-- ARGV[1]: 扣减数量, ARGV[2]: 流水过期秒数
local stock = tonumber(redis.call('GET', KEYS[1]) or '-1')
local qty = tonumber(ARGV[1])
if stock < 0 then
  return -1  -- 键不存在，需回源初始化
end
if stock < qty then
  return -2  -- 库存不足
end
local coupon = redis.call('GET', KEYS[2])
if coupon == false then
  return -3  -- 券状态缺失
end
redis.call('DECRBY', KEYS[1], qty)
redis.call('SET', 'order:log:' .. ARGV[1], coupon, 'EX', tonumber(ARGV[2]), 'NX')
return stock - qty
```

上面示例里最后一行特意做了个错误示范提醒：`order:log:` 不加 HashTag 会落到别的槽，在 Cluster 的 Lua 脚本里会直接报 `CROSSSLOT`。实际上线版本里，我们把它改成了 `KEYS[3]` 并统一加上同样的花括号前缀，评审阶段专门拦截了这类隐式拼键。

## 六、分片聚合与并行度控制实战

按槽拆分之后，性能瓶颈就会从“跨槽报错”转移到“并发冲刺”。某次压测里，把线程池从 8 调到 64 之后，P99 反而从 19ms 恶化到 140ms，原因是多个业务线程同时打满同一组 Redis 连接。

### 6.1 扇出拆包与并发池限流

在 Cluster 模式下，一次 1000 个键的请求可能扇出到 30 个槽组。如果每个请求都新建线程或提交到无界队列，Redis 客户端的连接池很快就会出现等待队列堆积，甚至触发 `NoJedisAvailableException`。

我们最终把并发拆成了两层：业务层单次批量请求最多允许 6 个并行子任务，全局共享一个有界线程池；每个槽组内部把单次 `Pipeline` 的键数上限控制在 200 个，防止单个大包超过 `proto-max-bulk-len` 或阻塞其他客户端。

下面展示 1000 个键在不同并发度下的实测数据，样本取自与生产同规格的 8C16G 实例：

| 并发线程数 | 单槽批量大小 | 平均延迟 | P99 延迟 | 客户端连接峰值 | 结论 |
| --- | --- | --- | --- | --- | --- |
| 1（全串行） | 200 | 412ms | 685ms | 6 | 吞吐过低，不可接受 |
| 4 | 200 | 48ms | 92ms | 24 | 延迟下降明显，适合中小批量 |
| 8 | 200 | 19ms | 36ms | 48 | 最佳平衡点，压测稳定 |
| 16 | 200 | 22ms | 61ms | 96 | 连接竞争上升，收益递减 |
| 64 | 100 | 49ms | 147ms | 384 | 连接池抖动，P99 明显恶化 |

```yaml
redis_cluster_batch:
  pool:
    max_workers: 8
    queue_capacity: 512
    reject_policy: caller_runs
  pipeline:
    max_keys_per_batch: 200
    socket_timeout_ms: 500
    connect_timeout_ms: 300
    max_retries: 1
  circuit_breaker:
    fail_threshold_ratio: 0.15
    min_calls: 50
    cooldown_seconds: 15
  guardrails:
    forbid_cross_slot_fallback: true
    allow_serial_fallback: false
```

### 6.2 超时熔断与降级兜底

排查完性能曲线后，我们删掉了“跨槽报错后静默转串行重试”的危险逻辑，换成显式熔断。只要单次批量请求中失败槽组占比超过 15%，且样本数达到 50，就立刻打开熔断器 15 秒。

降级策略也做了分级：如果只是非核心展示字段（如标签或推荐权重）拉取失败，允许返回空集并记录埋点；如果涉及库存扣减，则拒绝降级，直接向网关返回可重试错误码，让上游依据订单号做幂等重试。

这一改动让事故期间最糟糕的雪崩链路彻底断掉。之后哪怕某个槽组因为主从切换抖动 200ms，也只会影响那一小批键，不会再拖垮整个订单服务。

## 七、监控指标与灰度迁移验收策略

代码改完并不代表治理结束，如果不把跨槽行为和槽位倾斜纳入日常可观测体系，下一次业务同学写出新的非规范键名，问题还会卷土重来。

### 7.1 核心监控指标看板

我在 Grafana 上新增了四组面板：一是客户端捕获的 `CROSSSLOT` 次数与受影响命令分布；二是每主节点的槽位键数量最大值与最小值比值，超过 3.0 触发预警；三是 `Pipeline` 子批次耗时分布；四是单槽大键扫描统计。

尤其是单槽倾斜，初期我们只看内存使用率，忽略了键数量分布。有次把一个高活跃商户放进统一 HashTag 后，单槽 QPS 占到集群的 14%，CPU 毛刺频繁出现，后来通过细分二级分片解决了问题。

```json
{
  "rule": "redis_cluster_crossslot_and_skew",
  "alerts": [
    {"name": "crossslot_error_spike", "metric": "redis_cluster_crossslot_total", "threshold": "> 0", "window": "1m"},
    {"name": "slot_key_skew_ratio", "metric": "max_slot_keys / avg_slot_keys", "threshold": "> 3.0", "window": "5m"},
    {"name": "batch_p99_latency", "metric": "redis_batch_duration_p99_ms", "threshold": "> 120", "window": "2m"},
    {"name": "pipeline_failed_slots", "metric": "redis_batch_failed_slot_ratio", "threshold": "> 0.05", "window": "1m"}
  ],
  "canary": {
    "stage": "10% -> 50% -> 100%",
    "rollback_on_crossslot_gt": 5,
    "rollback_on_p99_gt_ms": 180
  }
}
```

### 7.2 灰度切流与回滚预案

线上切流我们没有一次性全量放开，而是先按 `userId % 100 < 1` 切 1% 流量观察 24 小时，再切 10%、50% 和 100%。每个阶段都对照旧版监控看板，重点核对 `CROSSSLOT` 是否为绝对零、P99 是否低于 80ms。

回滚预案必须在切流前写好并演练一遍。我们保留了一个动态开关 `redis.batch.strategy=NORMAL|LEGACY_SERIAL`，但严格限制 `LEGACY_SERIAL` 只在单机演练或极端回滚时使用，且必须配合网关限流到 5% 流量，避免一慌就把串行兜底放开。

切流期间还发现一个问题：部分历史异步补偿任务仍在使用老的 `MSET` 批量写 30 个无关任务键。我们在灰度初期通过错误码日志定位到这批任务，把它们独立改造成按槽拆分的 `Pipeline`，才算真正清零了跨槽隐患。

## 八、六个高频坑与上线前检查清单

复盘整轮治理，Redis Cluster 跨槽问题表面看是语法限制，实质上是缓存数据模型与集群分片模型的错配。很多团队踩坑并非不懂原理，而是被历史习惯和框架的 undocumented 兜底逻辑误导。

### 8.1 六个高频坑一览

结合这次事故和团队代码评审经验，我整理了最容易反复出现的六个陷阱，建议直接放进团队 Code Review 清单：

| 序号 | 高频坑点 | 触发表现与后果 | 根治做法 |
| --- | --- | --- | --- |
| 1 | 客户端自动拆包静默降级串行 | 批量接口延迟暴涨 10 倍以上，连接池打满 | 关闭隐式串行兜底，只允许显式按槽分组 |
| 2 | HashTag 粒度过粗或含通配 | 单槽键数与 QPS 畸高，节点负载不均 | 大括号只包含业务主键，禁止包含时间戳或通配符 |
| 3 | Lua 脚本里动态拼接未入参键 | 脚本内部访问他槽键报 `CROSSSLOT` 或路由错误 | 所有键名通过 `KEYS[]` 传入并做同槽静态校验 |
| 4 | 误以为 `Pipeline` 自带跨槽事务 | 部分分片成功后其他分片失败，数据出现半成品 | 明确分片幂等，只对失败槽组做定向补偿重试 |
| 5 | 用 `KEYS` 扫描全集群统计 | 只扫到单节点数据且阻塞主线程引发抖动 | 统一使用 `SCAN` 遍历各主节点分页聚合 |
| 6 | 忽略双写迁移期间的新老槽差异 | 读新键 miss 回源老键时混用 `MGET` 再次跨槽 | 读路径严格单键回源，回填走按槽批量封装 |

### 8.2 上线前检查清单

下面是我们团队在发布窗口前逐条打钩的检查项，只要全部通过，基本可以规避绝大多数跨槽与性能回退事故：

| 检查项 | 验收标准 | 检查手段 |
| --- | --- | --- |
| 键名正则规范 | 关联键均带统一 HashTag，无空括号与嵌套 | 单测加静态扫描脚本拦截 |
| 批量命令封装 | 仅使用按槽分组 `Pipeline`，无静默串行兜底 | 压测期间验证 `CROSSSLOT=0` |
| 同槽 Lua 脚本 | 所有操作键均作为 `KEYS` 传入且槽位一致 | 预发环境执行 `SCRIPT DEBUG` 与回放 |
| 倾斜保护 | 单槽键数占比低于 5%，单商户特殊分片 | 上线前跑全量槽分布统计 |
| 熔断与降级 | 失败槽组占比超 15% 自动熔断，核心链路不盲降级 | 故障注入模拟单分片超时 |
| 灰度与回滚 | 具备动态切流开关与一键回退脚本 | 预发演练回滚，耗时低于 2 分钟 |
