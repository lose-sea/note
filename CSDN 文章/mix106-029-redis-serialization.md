# Redis 缓存序列化格式实战：JSON 与 MessagePack 取舍

> 去年 618 前压测商品详情接口，应用 CPU 才跑到 30%，接口 P99 却从 80ms 飙到了 1.4 秒。
> 查到最后发现，瓶颈不在 Redis 命令执行，而在我们把 18KB 的对象反复用 JSON 序列化后塞进缓存。
> 后来我把核心链路切成 MessagePack，出口流量降了 62%，实例内存降了 41%，也踩过类型精度和版本兼容的坑。
> 这篇笔记完整记录实测数据、编码层封装、灰度迁移和上线验收清单，给正在纠结序列化格式的同行参考。

## 一、一次缓存反序列化故障复盘

事故发生在商品详情接口的压测环节。单实例 QPS 刚到 2000，接口 P99 就出现周期性尖刺，应用服务器 CPU 利用率却只有 30% 左右。

我先怀疑是连接池被打满，检查连接等待队列后否定了这个判断。接着用 `--bigkeys` 扫了一遍实例，发现均值 6KB 的商品 key 里藏着不少 18KB 到 25KB 的超大对象。

真正让我警觉的是网卡监控。Redis 实例所在宿主机出口带宽长期贴着 1.2Gbps 限速线，瞬时重传率升到 3%，客户端读超时开始成批出现。

### 1.1 故障现场的三个信号

第一，Redis 慢日志几乎为空，说明慢的不是某条命令，而是整条网络链路。第二，`instantaneous_ops_per_sec` 只有 9 万，远低于实例 30 万的理论上限。

第三，抓包分析显示，Redis 返回的大包里 78% 的字节来自字段名和重复的嵌套结构。也就是说，我们花了大价钱传输冗余文本。

定位清楚后，方向就很明确了：与其紧急扩容 Redis 集群，不如先把每个 value 的字节成本压下来。序列化格式成了最直接的抓手。

还有一个容易被忽视的放大器：缓存回源时的空值处理。商品下架后我们原本会返回空对象，而空对象序列化后仍带着完整字段名，在热点商品上同样制造了不少无意义流量。

改完格式后，这批空值我统一改成 60 秒短 TTL 的空标记，配合布隆过滤器挡穿透，单这一项又省下了约 8% 的出口带宽。

回头看这次事故，最值得记录的教训是别被表象带偏。Redis 延迟高时，第一反应往往是命令慢或集群不够大，但抓包一算字节账，真正的问题往往藏在数据长什么样。

从那天起我养成了一个习惯：压测前先跑一遍 value 体积分布，把 TOP 20 大 key 的字节数和字段占比列出来，再决定后面是优化结构还是直接扩机器。

```mermaid
flowchart LR
    A[业务服务] -->|dumps| B[Codec 编解码层]
    B -->|JSON 18KB| C[(Redis 实例)]
    B -->|MessagePack 7KB| C
    C -->|网络出口| D[读请求客户端]
    D -->|loads| E[业务对象]
```

上图是改造前后的关键路径。编解码层是唯一需要改动的入口，业务代码只感知对象，不直接接触字节流，这也是后续灰度能够平滑推进的前提。

## 二、两种格式的字节与耗时实测

我没有拍脑袋选格式，而是从线上导出了三档真实样本：小对象 0.8KB、中等对象 8KB、大对象 18KB，每档各 200 个 key。

测试环境是 Python 3.11 应用容器配 Redis 6.2 单实例，对比标准库 `json`、`orjson` 和 `msgpack` 三个实现，每个样本循环 10000 次取中位数。

```python
import json, time, msgpack, orjson

payload = {"id": 9001, "title": "机械键盘", "skus": [{"id": i, "price": "299.00"} for i in range(40)]}

for name, dumps, loads in [
    ("json", lambda x: json.dumps(x, ensure_ascii=False).encode(), json.loads),
    ("orjson", orjson.dumps, orjson.loads),
    ("msgpack", lambda x: msgpack.packb(x, use_bin_type=True), lambda b: msgpack.unpackb(b, raw=False)),
]:
    raw = dumps(payload)
    t0 = time.perf_counter()
    for _ in range(10000):
        loads(raw)
    print(name, len(raw), f"{(time.perf_counter() - t0) * 100:.1f} us/op")
```

实测结果很直观：抛开花哨的性能数字，真正决定成本的是体积。标准 JSON 编码 18KB 对象后达到 18.4KB，MessagePack 只有 6.9KB，体积直接少了 62.5%。

| 格式实现 | 18KB 样本字节数 | 编码耗时 | 解码耗时 | 可读性 | 适用场景 |
|---|---|---|---|---|---|
| json 标准库 | 18432 | 410us | 520us | 极好 | 调试、小对象、跨语言 |
| orjson | 17120 | 85us | 190us | 好 | 必须保留 JSON 的读多场景 |
| msgpack | 6912 | 160us | 240us | 差 | 中大型对象、高吞吐缓存 |
| msgpack+zstd | 3120 | 980us | 1150us | 差 | 20KB 以上、读放大明显 |
| pickle | 7420 | 120us | 220us | 极差 | 仅限单语言内部临时缓存 |

这张表里最容易忽略的是压缩一列。MessagePack 对 18KB 对象压到 3.1KB，但编解码耗时涨了 4 倍，读多写少、网络是瓶颈时才值得上。

另一个细节是 `orjson`。如果团队强依赖 JSON 的可读性，它能把解码耗时从 520us 降到 190us，代价是编码后体积只比标准库少 7%，解决不了带宽瓶颈。

所以我的结论很明确：带宽和内存吃紧时选 MessagePack；需要人工排查、对象很小或者跨很多语言客户端时，JSON 仍然是最省心的选择。

实际压测里我还对比了只做字段裁剪、不做格式替换的方案。把冗余属性从 48 个删到 26 个后，JSON 体积从 18.4KB 降到 11.2KB，成本更低而风险几乎为零。

所以顺序很重要：先做字段瘦身，再考虑压缩，最后才动序列化格式。跳过前面两步直接换 MessagePack，收益往往没有想象中大。

## 三、类型保真与精度边界问题

切 MessagePack 的第一个晚上，测试环境就炸了。订单金额从 `299.00` 变成了 `299.0`，下游对账脚本直接报格式错误。

原因是我为了省事，把 `Decimal` 直接转成了浮点数再交给 MessagePack。浮点本身无法精确表达十进制小数，金额类字段绝对不能这么偷懒。

### 3.1 类型映射的隐藏差异

JSON 的坑在于把所有数字都变成 float 或 int，长整型 ID 超过 `2^53-1` 后在前端 JavaScript 里会丢精度，必须存成字符串。

MessagePack 原生支持 64 位整数和二进制，但 `datetime`、`Decimal`、`set` 这些类型依然需要扩展类型编码。不自定义 ext，就只能退化成字符串或列表。

| 数据类型 | 标准 JSON 表现 | MessagePack 表现 | 我的落地建议 |
|---|---|---|---|
| 64 位雪花 ID | 超 2^53 易丢精度 | int64 原生支持 | 统一转字符串传输 |
| Decimal 金额 | 编码为字符串或浮点 | 需 ExtType 1 自定义 | 固定转字符串，禁止浮点 |
| datetime | 只能 ISO 字符串 | 需 ExtType 2 自定义 | 存 UTC 时间戳毫秒 |
| tuple / set | 变成 list 无标记 | array 同样丢类型 | 读取后显式转换 |
| bytes 二进制 | base64 膨胀 33% | bin 类型原生 | 直接存 bytes |

为了消灭这类踩坑，我在编解码层里加了严格的类型钩子，任何未注册类型直接抛错，不允许悄悄降级。

```python
import datetime, decimal, msgpack

def encode_default(obj):
    if isinstance(obj, decimal.Decimal):
        return msgpack.ExtType(1, str(obj).encode())
    if isinstance(obj, datetime.datetime):
        return msgpack.ExtType(2, obj.isoformat().encode())
    raise TypeError(f"unsupported type: {type(obj)}")

def decode_ext(code, data):
    if code == 1:
        return decimal.Decimal(data.decode())
    if code == 2:
        return datetime.datetime.fromisoformat(data.decode())
    return msgpack.ExtType(code, data)

def pack(obj) -> bytes:
    return msgpack.packb(obj, default=encode_default, use_bin_type=True, strict_types=True)

def unpack(raw: bytes):
    return msgpack.unpackb(raw, ext_hook=decode_ext, raw=False, strict_map_key=True)
```

这段代码有两个开关必须打开：`strict_types=True` 防止 tuple 被静默当 list，`strict_map_key=True` 防止非字符串 key 引发意外解析。上线前我还补了一组 round-trip 单测，覆盖空串、负数、超大整数和时区时间。

浮点也要单独说明。商品评分这类展示字段可以用 float，但库存数量、分页游标、优惠券面额必须用整数或字符串。我见过有人把优惠券 ID 存成科学计数法，排查了整整一下午。

跨语言消费时还要固定字段命名约定。我们的做法是统一小驼峰，且在 proto 层约定可选字段缺省不写出，避免某个语言把 null 序列化成 `nil` 字符串造成解析歧义。

## 四、版本演进与字段兼容策略

缓存最怕的不是格式本身，而是业务迭代时结构悄悄变了。上周还好好的字段，这周有人把 `price` 从字符串改成对象，旧版本实例读到就崩。

### 4.1 信封结构与版本前缀升级

我的做法是在 value 外层统一套一层信封，记录版本号、schema 名、写入时间和校验和。任何反序列化失败都能第一时间区分是数据损坏还是结构不兼容。

```json
{
  "skuId": "900123456789",
  "title": "87 键机械键盘",
  "price": "299.00",
  "stock": 128,
  "attrs": [{"k": "轴体", "v": "红轴"}, {"k": "连接", "v": "Type-C"}],
  "updatedAt": "2026-12-20T10:15:30+08:00"
}
```

上面是旧版 JSON 的典型结构，看起来没什么问题，但 `skuId` 是长数字字符串，`price` 是字符串，`updatedAt` 带时区。如果直接用 MsgPack 打包，必须保证每一项都走同一个类型钩子。

结构升级时我只遵守三条铁律：只加可选字段不改已有类型；新字段读取必须有默认值；破坏性变更直接升级 key 前缀，例如从 `pd:v1:` 切到 `pd:v2:`。

这样做的好处是旧版本实例仍能读旧 key，新版本实例双读双写，过期自然淘汰，完全不需要停机或跑全量刷新脚本。

实践中最难防的是隐式依赖。下游有个统计任务偷偷依赖了 JSON 字段顺序，切 MsgPack 后字段顺序按 map 哈希排列，报表直接错位，后来我们要求所有消费方都按 key 取值。

另外建议在 CI 里加一条规则检查：如果某次提交修改了缓存模型类，但既没改 schema 名也没升 key 前缀，流水线直接拦截并提示评审人确认。

## 五、压测数据与选型决策表

改造完成后我在预发环境做了完整压测。50 万个商品 key，读写比 8:2，应用侧 4 核 8G 容器配一个 16G 内存的 Redis 实例，持续 30 分钟。

| 指标 | JSON 方案 | MessagePack 方案 | 变化幅度 |
|---|---|---|---|
| 单实例内存占用 | 14.8GB | 8.7GB | 下降 41% |
| 出口带宽峰值 | 1.18Gbps | 0.45Gbps | 下降 62% |
| GET P99 延迟 | 14ms | 6ms | 下降 57% |
| SET P99 延迟 | 19ms | 9ms | 下降 53% |
| 应用侧 CPU | 46% | 39% | 下降 7 个点 |

这种提升本质上是把数据搬运的物理成本降下来了，序列化本身并不是魔法。但也不是所有场景都该无脑切 MessagePack。

| 业务场景 | 推荐格式 | 理由 | 注意事项 |
|---|---|---|---|
| 商品详情大对象 | MessagePack | 体积敏感，读多写少 | 固定 schema 与 ext 映射 |
| 登录会话 Session | JSON 或 MsgPack | 体积小，需可视排查 | 统一 TTL，禁止存敏感明文 |
| 排行榜有序集合 | 不用序列化 | ZSET 原生 score 排序 | member 用紧凑短 ID |
| 消息队列缓冲 | MessagePack | 二进制友好，吞吐高 | 消费端版本需同源 |
| 推荐特征向量 | 二进制数组 | 避免浮点文本膨胀 | 固定 dtype 与字节序 |

```bash
# 1. 找出大 key 分布
redis-cli --bigkeys -i 0.05
# 2. 查看单个 key 实际内存
redis-cli MEMORY USAGE "pd:v2:900123456789"
# 3. 检查命中率与网络字节
redis-cli INFO stats | grep -E "keyspace_(hits|misses)|total_net_(input|output)_bytes"
# 4. 隔离实例上的 GET 基准
redis-benchmark -t get -n 100000 -d 4096 -c 50 -q
```

这套命令我固化成压测前必跑的四步，尤其推荐 `MEMORY USAGE`，它比总内存除以 key 数量准确得多，能直接看出大对象改造前后的真实收益。

压测样本也要注意代表性。我们第一次只用了热销的 20 个商品做样本，结果体积偏小，收益被高估了 15 个百分点。后来按价格分布分层抽样 500 个 SKU，数据才和线上吻合。

还有一个反直觉的发现：MessagePack 解码虽然快，但在纯小对象场景下标准 JSON 的 C 实现反而更稳，因为小包省下的字节抵不过 ext 钩子和类型检查的固定开销。

所以我们在方案里做了分流：超过 4KB 的商品详情、配置快照走 MessagePack，1KB 以下的会话和开关走标准 JSON，两条路径共用同一个 Codec 接口，由配置按业务标签选择。

## 六、编解码层的落地代码结构

我见过太多项目在业务代码里到处散落 `json.dumps` 和 `json.loads`，一旦要换格式就得全局搜索五十多处，风险极高。

所以这次改造第一步是收敛入口：所有缓存读写必须经过统一的 Codec 抽象，业务层只调用 `pack` 和 `unpack`，选型由配置决定。

```yaml
cache:
  serializer: msgpack
  compress:
    enabled: true
    algorithm: zstd
    min_bytes: 2048
    level: 3
  envelope:
    version_field: v
    schema_field: schema
  fallback:
    on_decode_error: source_db
    max_value_bytes: 262144
```

配置文件里最容易拍脑袋的是压缩阈值。我的经验值是 2048 字节：低于这个值压缩后反而变大，且白白增加 CPU 开销，超过之后接入 zstd 才有明显收益。

还有一个必须处理的边界是解码异常。遇到损坏或旧格式数据时，我的策略是捕获异常后回源数据库并顺手覆盖缓存，同时打点和告警，绝不允许把半截对象返回给上游。

落地后我统计了一周的数据：编解码层统一后，因缓存结构变更引发的线上故障从每季度 2 到 3 次降到了零，排查时也能直接按 key 定位写入方。

编码层里我还加了一个可选的读取降级开关。遇到线上紧急排障时，运维可以通过配置打开调试明文模式，让新写入的 key 临时带上可读的 JSON 副本，任务结束立即关闭。

这个调试副本不能长期开启，否则会凭空多出一倍内存。我们把它绑定到短期工单开关，4 小时后自动失效，既保留了可观测性，也不破坏平时压下来的成本。

最终看，统一的编解码层只有不到 300 行代码，却把格式选择、压缩开关、版本兼容、异常回源和监控埋点全部收口到了同一处，后续维护成本比预想低得多。

## 七、迁移灰度与双读双写方案

直接全量替换格式风险太大，一旦出现兼容问题，回滚会非常痛苦。我采用了新老 key 并存的双读双写方案，逐步把读流量切到新格式。

### 7.1 双读回填的并发细节

迁移期间旧流量还在写旧 key，新流量写新 key。为了防止多实例同时回填把更新的数据覆盖成旧值，我用一段 Lua 脚本做了版本保护。

```lua
-- KEYS[1]=新 key, ARGV[1]=值, ARGV[2]=TTL 秒, ARGV[3]=版本号
local ver_key = KEYS[1] .. ":ver"
local cur = tonumber(redis.call("GET", ver_key) or "0")
local next_ver = tonumber(ARGV[3])
if next_ver >= cur then
  redis.call("SET", KEYS[1], ARGV[1], "EX", ARGV[2])
  redis.call("SET", ver_key, next_ver, "EX", ARGV[2] + 60)
  return 1
end
return 0
```

双读逻辑本身很简单：先读新 key，命中直接反序列化；未命中再读旧 key，用 JSON 解析成功后写回新 key 并设置 1 小时过期。

```python
def get_product(redis, codec, sku_id):
    new_key = f"pd:v2:{sku_id}"
    raw = redis.get(new_key)
    if raw is not None:
        return codec.unpack(raw)
    old_key = f"product:detail:{sku_id}"
    raw = redis.get(old_key)
    if raw is None:
        return None
    obj = json.loads(raw)
    redis.set(new_key, codec.pack(obj), ex=3600)
    return obj
```

灰度节奏我分了四批：5%、20%、50%、100%，每批至少观察 2 小时，重点看解码错误率、回源比例和 P99 延迟三个指标，任何一个异常立即把配置开关切回 JSON。

第一晚切 5% 流量时，我特意挑在晚高峰前半小时操作，这样一旦出问题还有充足时间回滚，而不是像某些团队那样挑凌晨改完，白天一上来就被流量打懵。

灰度期间老 key 的过期时间统一控制在 24 小时以内，并且把旧写入路径加了埋点。确认旧写入量归零后，我们先停掉写旧格式，观察一天再清理残留 key。

## 八、监控指标与容量规划要点

格式切换完成后，监控不能只看 Redis 自身的 CPU 和内存，我补了三类业务侧指标，才能真正提前发现隐患。

第一类是序列化体积分位数，按业务类型分别统计 P50 和 P99 字节数，异常膨胀往往是有人往缓存里塞了大字段。第二类是解码错误率，阈值设在 0.1%。

第三类是回源放大率，即新 key 未命中后读旧 key 的比例。灰度完成后这个值应该趋近于零，如果长期高于 5%，说明有写入路径漏了双写。

```text
# redis-cli --latency-history -i 2
min: 0, max: 41, avg: 2.17 (120 samples)
min: 0, max: 186, avg: 9.84 (120 samples)
# redis-cli INFO memory | grep used_memory_human
used_memory_human:14.82G
used_memory_peak_human:18.31G
mem_fragmentation_ratio:1.28
```

上面这段是压测期间的延迟和内存输出。`mem_fragmentation_ratio` 超过 1.5 就意味着碎片化严重，大 value 频繁写入删除的场景尤其容易出现，建议定期安排低峰期 `activedefrag`。

容量规划上我按平均 value 4KB、单实例可用内存 20GB、预留 30% 余量来算，大约能承载 360 万个 key。切到 MessagePack 后这个数字直接翻了一倍多。

除了内存，网络预算也要落到单实例维度。我的经验是一条 1Gbps 网卡按 70% 利用率跑，大约能支撑每秒 60MB 的读写流量，按平均 7KB 的 value 折算，单实例安全吞吐在每秒 8000 次左右。

如果热点 key 集中在少数商品上，还要防范单核瓶颈。我会把大对象单独拆到独立实例或加上本地二级缓存，把 80% 的热读挡在应用进程内存里，Redis 只承担 20% 的穿透流量。

最后提醒一句，序列化格式切换不是一次性工程。业务模型每改动一次，就要重新过一遍类型映射和兼容规则，否则半年后字段悄悄变形，当初省下的成本会以故障的形式还回来。

## 九、六个高频坑与上线检查清单

复盘整个项目，真正花时间的不是写代码，而是下面这六个反复出现的坑。我整理成表，发给了团队每个人对照自查。

| 高频坑 | 典型现象 | 根因 | 规避方式 |
|---|---|---|---|
| 浮点金额失真 | 对账脚本报格式错误 | Decimal 被转成 float | 金额统一字符串或 ExtType |
| 长整型 ID 丢精度 | 前端详情页串号 | 超过 2^53 后精度丢失 | ID 一律用字符串字段 |
| 版本不兼容崩溃 | 发布后成批解码报错 | 改字段类型未升 key 前缀 | 破坏性变更必须升级版本 |
| 无脑全量压缩 | CPU 涨 30% 收益很小 | 小对象压缩负收益 | 设 2KB 压缩阈值 |
| 回填覆盖新数据 | 偶发读到旧价格 | 并发回填无版本保护 | Lua 版本号原子写入 |
| 静默降级吞异常 | 脏数据流入下游 | 解码失败返回默认空对象 | 失败回源并打点告警 |

上线前的检查清单我固化成八条，每次变更缓存格式都逐条打勾，缺一条都不允许发版：

- 确认所有读写入口都已收敛到统一 Codec，禁止业务直连序列化库。
- 用真实线上样本跑完 1000 条 round-trip 单测，覆盖空值、负数、大整数、时区和金额。
- 确认大 value 样本的压缩阈值和最大体积上限已经配置生效。
- 新老 key 双读双写与回滚开关演练通过，回滚时间控制在 3 分钟以内。
- 解码错误率、回源率、体积分位数三项监控与告警已经接入值班群。
- 压测报告记录内存、出口带宽、P99 三项指标对比，且不劣于改造前。
- 确认所有消费方客户端都升级到支持相同 ext 类型映射的版本。
- 安排 24 小时观察期，确认回源比例趋近于零后才下线旧 key 清理任务。

所有监控指标都要按旧格式与新格式分别打标签，否则灰度期间混在一起算平均，异常很容易被大盘的平稳曲线掩盖，等全部切完才暴露就来不及了。这套双标签看板后来在另外两个中间件升级项目里也直接复用了。

写到这里，我对序列化选型的理解也更清楚了：它不是某个库的快慢之争，而是字节成本、类型语义、演进兼容三者间的平衡。拿实测数据说话，用双读灰度兜底，基本就不会出大问题。希望这份复盘能给同样在 JSON 与 MessagePack 之间反复权衡的同行节省一些试错时间。
