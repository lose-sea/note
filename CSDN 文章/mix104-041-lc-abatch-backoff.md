# LangChain 批处理并发实战：abatch 速率控制与 429 退避

> 去年给公司知识库跑 48,000 条工单摘要时，我直接调用了 `chain.abatch(items)`，没有设任何限流参数。结果 9 秒内打出 400 多条并发请求，接口瞬间返回一片 429 Too Many Requests。
>
> 更糟的是，默认重试逻辑触发了同步共振，五分钟后整条任务被上游封禁十分钟，账单还多烧了 18% 的重复 Token。下面把这套踩坑后重构的三级限流与退避方案完整拆解出来。

## 一、为什么默认并发总把接口打成限流

### 1.1 突发流量如何触发双重限流

很多团队初用异步批处理时，只盯着每分钟请求数 RPM，忽略了每分钟 Token 数 TPM。大模型网关的限流桶通常是独立计算的，只要任意一个桶见底，接口就会直接甩出 429 状态码。

在我们的工单摘要场景里，单条提示词加正文平均 2,600 个 Token，输出约 320 个 Token。上游账号给了 500 RPM 和 150,000 TPM 的额度，看着挺宽裕，其实算下来每分钟最多只能跑 51 条。

一旦突发并发达到 40 条，前 4 秒就可能把滑动窗口里的 Token 桶打空。即便此时 RPM 只用了不到十分之一，后续请求依然会被网关持续拦截几十秒。

### 1.2 无界并发带来的排队雪崩

如果调用 `abatch` 时没有显式传入 `max_concurrency`，底层线程池或事件循环会尽可能同时派发全部输入。当批量大小达到数千条时，客户端侧的内存对象、HTTPS 连接和待超时定时器会同时堆积。

连接池打满后，最先失败的往往不是 429，而是客户端本地的读取超时。请求在服务端其实已经开始计费生成，但客户端超时断开后又触发新一轮重试，这就是典型的重复计费黑洞。

更隐蔽的问题在于尾延迟放大。实测在 60 并发冲击下，P50 耗时看似只有 2.8 秒，P99 却飙到了 47 秒，导致整批作业被少量慢请求长期拖尾，吞吐率不升反降。

## 二、整体架构与三级限流协作链路

### 2.1 三层协同限流的核心职责

要让大批量异步任务既跑满吞吐又稳如老狗，单靠一个 `sleep` 或单靠 SDK 默认重试远远不够。我们在生产环境把控制拆成三层：客户端速率整形层、分布式配额预算层、以及异常退避与断点续跑层。

```mermaid
flowchart LR
    A["待处理批次 48,000 条"] --> B["分片读取 200 条/批"]
    B --> C["Redis TPM 预估扣减"]
    C -->|额度充足| D["InMemoryRateLimiter RPM整形"]
    C -->|窗口已满| W["短暂等待 0.5-2s"]
    W --> C
    D --> E["abatch max_concurrency=8"]
    E -->|200 成功| F["落库状态 done"]
    E -->|429/5xx| G["解析 Retry-After 全抖动退避"]
    G -->|重试<=4次| C
    G -->|耗尽次数| H["写入死信队列待人工复核"]
```

第一层放在进程内，用 `InMemoryRateLimiter` 平滑每秒发出的请求间隔，彻底消灭零点几秒内的毛刺流量。第二层放在共享 Redis，按实际 Token 预估值做滑动窗口记账，解决多实例扩缩容时各自为战的问题。

第三层守在最外侧，负责接住上游偶发的 429、502、503 和超时异常。通过 `return_exceptions=True` 把失败单条隔离出来，配合带抖动的指数退避和持久化状态表，确保任何时候中断都能从上次失败位置继续跑。

### 2.2 常见限流方案横向对比表

在敲定最终方案前，我对比了四种常见的批处理控制策略。它们在吞吐利用率、多实例一致性以及改造成本上差异明显，具体选型可以参考下表。

| 方案类型 | 核心控制维度 | 多实例共享 | 抗 429 能力 | 典型吞吐利用率 | 适用任务规模 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 无控制裸跑 `abatch` | 无限制 | 否 | 极差 | 低于 35% | 仅限 20 条内联调 |
| 仅设 `max_concurrency` | 并发连接数 | 否 | 较弱 | 50%～65% | 单机小批量、长度均匀 |
| `RateLimiter` 加退避 | RPM 令牌桶加退避 | 否 | 良好 | 75%～85% | 单机中大型作业 |
| Redis TPM 加抖动加断点 | RPM 加 TPM 双控 | 是 | 优秀 | 88%～94% | 多实例十万级离线批处理 |

如果你的任务只在单台机器上跑几千条，且每条文本长度相差不大，第三种方案已经足够省心。一旦涉及到多副本 Worker 部署或者文档长度跨度从 200 字到 12,000 字，就必须上第四种双控架构。

## 三、abatch核心参数与速率限制器选型

### 3.1 正确配置最大并发与输入

很多人把 `max_concurrency` 和 RPM 混为一谈，实际上前者限制的是同一时刻飞在网络上的在途请求数，遵循经典的利特尔法则：`并发度 = 目标 RPS × 平均耗时`。

举个具体例子，如果目标速率是 4 RPS，单次调用平均耗时 2.5 秒，那么理论最佳并发度在 10 左右。把 `max_concurrency` 设成 8 到 12 就足以吃满带宽，设成 50 只会把多余请求堵在网关排队。

我们还把所有可调参数抽离到一份统一的策略配置文件里，方便按模型档位动态切换，而不用改业务代码重新发版。

```yaml
batch_policy:
  model: "qwen-plus"
  chunk_size: 120
  max_concurrency: 8
  requests_per_second: 6.5
  bucket_size: 10
  tpm_budget: 135000
  tpm_safety_ratio: 0.90
  request_timeout_sec: 45
  retry:
    max_attempts: 5
    base_delay_sec: 1.0
    max_delay_sec: 32.0
    respect_retry_after: true
```

注意配置里的 `tpm_safety_ratio: 0.90`，这是给上游估算误差和系统提示词波动留出的 10% 缓冲带。同时把单次超时收紧到 45 秒，比默认的无限或 600 秒更能防止少数僵死连接占满并发槽位。

### 3.2 接入异步内存速率限制器

新版 `langchain_core` 内置了 `InMemoryRateLimiter`，直接挂载到聊天模型的 `rate_limiter` 参数即可生效。它的好处是无需侵入链的组装逻辑，无论你用 `invoke` 还是 `abatch`，发出前都会先拿令牌。

不过有一点很容易踩空：默认 `max_bucket_size` 如果设得太大，冷启动瞬间仍会一口气放出一批请求。我通常把桶容量压在目标 RPS 的 1.2 到 1.5 倍之间，保证平滑吐出。

```python
from langchain_core.rate_limiters import InMemoryRateLimiter
from langchain_openai import ChatOpenAI

limiter = InMemoryRateLimiter(
    requests_per_second=6.5,
    check_every_n_seconds=0.1,
    max_bucket_size=10,
)

llm = ChatOpenAI(
    model="qwen-plus",
    timeout=45,
    max_retries=0,
    rate_limiter=limiter,
)
chain = prompt | llm | parser
results = await chain.abatch(
    payloads,
    config={"max_concurrency": 8},
    return_exceptions=True,
)
```

上面代码里最关键的一行是 `max_retries=0`。我们必须关掉 SDK 底层默认的隐式重试，否则底层的退避循环会与外层的业务退避叠加，把原本 5 次上限偷偷放大成 25 次，彻底失控。

把 `check_every_n_seconds` 调到 `0.1` 是为了缩短线程或协程轮询令牌的空等延迟。在高频批处理场景下，默认的检查间隔有时会带来不必要的微秒级抖动积压。

## 四、指数退避与抖动策略工程实现

### 4.1 为什么固定重试会引发风暴

当上游在 `T=10s` 返回一批 429 时，如果客户端使用固定的 2 秒退避，所有失败请求就会齐刷刷在 `T=12s` 再次撞门。紧接着它们又会在 `T=16s` 和 `T=24s` 形成周期性尖峰，行业里把这叫作惊群效应。

我曾经在一张监控大盘上看过极具戏剧性的锯齿波：每 4 秒冲高一次然后瞬间归零，整整持续了二十多分钟，有效产出连平时的四分之一都不到。引入随机抖动就是为了把这些同步波峰打散成均匀的小雨。

不同退避算法对集群的压力差距很大，下面这张对比表整理了我们在压测中观察到的表现差异。

| 退避策略 | 计算公式思路 | 请求打散度 | 平均等待时长 | 适合场景 |
| :--- | :--- | :--- | :--- | :--- |
| 固定间隔重试 | `delay = c` | 极低 | 短但易持续失败 | 几乎不推荐生产使用 |
| 纯指数退避 | `min(cap, base * 2^n)` | 低 | 中等 | 仅限单请求同步调用 |
| 等抖动退避 | `cap/2 + rand(0, cap/2)` | 中高 | 偏长 | 对延迟不敏感但求稳 |
| 全抖动退避 | `rand(0, min(cap, base * 2^n))` | 最高 | 最短且最平稳 | 大规模异步批处理首选 |

全抖动退避虽然在极端情况下可能让某次重试等得略长，但从整批作业的维度看，它能用最少的无效请求换取最快的恢复速度。当并发规模超过 5 个 Worker 时，它的优势尤其突出。

### 4.2 解析响应头与全抖动退避

绝大多数合规的模型网关在返回 429 时，会带上 `Retry-After` 响应头，直接告诉你应该歇多少秒。盲目自己猜退避时间不如优先尊重上游指令，再叠加一层微小的随机偏移避免多协程同时醒来。

下面的包装函数同时兼容了 `Retry-After`、标准 HTTP 429 状态码以及常见供应商报错文本里的限流关键词，还顺手记录了结构化的退避审计事件。

```python
import asyncio, random, re

def compute_backoff(attempt: int, err: Exception, base=1.0, cap=32.0) -> float:
    msg = str(err)
    m = re.search(r"retry[-_ ]after[:=\s]+([0-9.]+)", msg, re.I)
    if m:
        return min(cap, float(m.group(1)) + random.uniform(0.2, 0.9))
    upper = min(cap, base * (2 ** attempt))
    return random.uniform(0.1, upper)

async def call_with_retry(chain, item, max_attempts=5):
    for attempt in range(max_attempts):
        try:
            return await chain.ainvoke(item)
        except Exception as exc:
            code = getattr(exc, "status_code", None)
            if code not in (429, 500, 502, 503, 504) or attempt == max_attempts - 1:
                raise
            await asyncio.sleep(compute_backoff(attempt, exc))
```

实际线上对接时，有些 SDK 把状态码藏在 `exc.response.status_code` 或 `exc.__cause__` 里，建议在真实项目中加一段统一的错误分类函数。非重试类错误比如 `400 Bad Request` 或内容风控拦截，必须在第一次捕获时就直接抛出，绝对不能浪费退避时间。

每次触发退避或最终放弃时，我们都会打一条 JSON 日志到采集通道，方便事后快速统计哪个模型的 429 最密集、是哪种错误码占了大头。

```json
{
  "ts": "2026-12-20T09:14:22.418Z",
  "job_id": "ticket-sum-20261220",
  "item_id": "TK-98412",
  "attempt": 3,
  "status_code": 429,
  "reason": "tpm_quota_exceeded",
  "retry_after_sec": 1.8,
  "sleep_sec": 2.34,
  "est_tokens": 3180,
  "worker": "batch-pod-02"
}
```

有了 `reason` 和 `est_tokens` 字段，排查限流问题就再也不用翻原始堆栈了。一次简单的聚合就能看出，究竟是输入文本突然变长触发了 TPM，还是别的服务偷偷共用了同一个 API Key。

## 五、令牌估算与TPM滑动窗口防雪崩

### 5.1 发送前预估输入输出消耗

中文场景下千万不要用「字符数除以 4」的老经验估算 Token。以常见的 Qwen 或 DeepSeek 分词器为例，一段纯中文业务工单大约 1 个汉字对应 0.65 到 0.85 个 Token，而 JSON 键名和 UUID 反而膨胀得更快。

如果每次都调用精确的本地 tokenizer 计算，CPU 开销其实也不算高；如果是十万级批量预处理，提前算好并缓存到任务表里是最划算的做法。估算总预算时，记得把「系统提示词 + 用户输入 + 预期最大输出」三者相加。

对于输出长度不确定、但偶尔会吐出长段落的生成任务，建议在请求参数里明确收紧 `max_tokens`。我在复盘里发现，有 6% 的工单因为模型陷入重复输出，单条耗尽了 4,096 个 Token，白白挤占了同窗口里其他 12 条正常请求的配额。

### 5.2 基于Redis实现全局配额

当任务规模扩大到需要开 3 到 5 个容器并行消化时，进程内的 `InMemoryRateLimiter` 就管不住总流量了。每个容器自以为只用了 6 RPS，五个合起来就是 30 RPS，上游网关照样把整套集群打趴。

最轻量可靠的做法是在 Redis 里写一段 Lua 脚本，把「清理过期秒桶、计算当前窗口用量、判断并原子扣减」合在一次往返内完成，彻底规避并发竞态条件。

```lua
-- KEYS[1]: tpm window key, ARGV[1]: now_sec, ARGV[2]: cost, ARGV[3]: limit
local now = tonumber(ARGV[1])
local cost = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
redis.call("ZREMRANGEBYSCORE", KEYS[1], "-inf", now - 60)
local items = redis.call("ZRANGE", KEYS[1], 0, -1)
local used = 0
for _, v in ipairs(items) do
  local _, tok = string.match(v, "([^:]+):(%d+)")
  used = used + (tonumber(tok) or 0)
end
if used + cost <= limit then
  local member = tostring(now) .. "-" .. tostring(cost) .. ":" .. tostring(cost)
  redis.call("ZADD", KEYS[1], now, member)
  redis.call("EXPIRE", KEYS[1], 75)
  return 1
end
return 0
```

上面为了便于演示用了成员值拼接，生产环境中记得把 `member` 前缀加上随机请求 ID，避免同一秒两笔相同 Token 消耗的记录互相覆盖导致记账偏低。

此外还有一个实用小技巧：等请求真实返回拿到 `usage.total_tokens` 后，可以把预估与实耗的差值补回或修正到下一分钟的统计里。连续跑满三分钟后，本地预估与网关真实计费的偏差可以稳稳控制在 3% 以内。

| 窗口实现方式 | 临界边界毛刺 | 内存占用 | 原子性保障 | 工程推荐度 |
| :--- | :--- | :--- | :--- | :--- |
| 固定分钟计数器 | 跨分瞬间可翻倍 | 极低 | `INCR` 简单 | 仅适合宽松场景 |
| 滑窗 ZSET 集合 | 几乎无边界毛刺 | 中等 | Lua 脚本原子 | 适合 1,000 RPM 以内 |
| 6 格 10 秒分桶 | 误差控制在 15% 内 | 极低 | Lua 脚本原子 | 高并发十万级首选 |

如果你的吞吐量非常高，ZSET 里每分钟存几千条记录会稍微增加遍历开销，这时改成 6 个 10 秒粒度的 Hash 桶会更轻快，也同样能防住整分切换时的双倍脉冲。

## 六、断点续跑与部分失败隔离方案

### 6.1 使用异常不中断保留结果

在 `abatch` 里有一个必须养成的习惯：永远显式传 `return_exceptions=True`。如果不传，第 97 条数据触发了一个不可恢复的报错，前面已经花钱跑完并成功返回的 96 条结果会跟着异常一起丢弃，既浪费成本又拖慢进度。

按 120 条为一个微批推进，每跑完一个微批就立刻遍历返回列表：成功对象提取结果落库，异常对象只记录错误信息和重试次数，绝不让一颗老鼠屎坏掉整锅粥。

同时记得给每条输入绑定唯一稳定的业务主键 `item_id`，并在结果字典里原样透传。千万不要偷懒只靠列表下标对齐，因为一旦开启重排、去重或异步回写，下标错位会带来极难察觉的数据污染。

### 6.2 任务状态持久化与增量重跑

真正上线跑批处理作业，最怕的是跑到 82% 时宿主机重启、网络抖动或额度提前耗尽。没有状态表的脚本只能从第 1 条重新花钱，而有状态表的作业重启后 3 秒就能无缝续接。

下面这张 SQLite 或 PostgreSQL 通用的状态表结构，已经陪我们稳稳跑完了上百万条离线文档任务，字段非常克制但刚好够用。

```sql
CREATE TABLE llm_batch_items (
    job_id       VARCHAR(64)  NOT NULL,
    item_id      VARCHAR(64)  NOT NULL,
    status       VARCHAR(16)  NOT NULL DEFAULT 'pending',
    est_tokens   INT          NOT NULL DEFAULT 0,
    actual_toks  INT          NOT NULL DEFAULT 0,
    attempts     INT          NOT NULL DEFAULT 0,
    last_error   TEXT,
    output_json  TEXT,
    updated_at   TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (job_id, item_id)
);
CREATE INDEX idx_batch_poll ON llm_batch_items (job_id, status, attempts);
```

每次启动 Worker 时，只需查询 `status IN ('pending', 'retryable')` 的批次即可实现天然的增量重跑。另外建议在批处理前加一条租约超时回收逻辑：如果某条记录停留在 `running` 状态超过 180 秒，自动重置回 `pending`，防止容器强杀留下僵尸记录。

当 `attempts` 达到上限仍然失败时，把它标记为 `dead`，并在任务结束汇总里单独导出失败清单。经验上，这类死信里往往混着超长脏文本、非法 UTF-8 字符或触发敏感词拦截的边缘工单，正好单独清洗后再补跑。

## 七、压测对照与线上监控告警口径

### 7.1 三组并发配置的压测实测数据

重构完成后，我用同一批 2,000 条真实工单（平均输入 2,400 Token、输出 310 Token，配额 500 RPM / 150,000 TPM）做了三轮对照压测。结果非常直观，并发度并不是越大越好。

| 配置方案 | 并发数 | 总耗时 | 429 报错数 | 重复 Token 损耗 | P99 单条耗时 | 有效吞吐 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 基线裸跑 `abatch` | 默认无界 | 74 分钟 | 1,412 次 | 21.4% | 58.3 s | 27 条/分 |
| 仅限并发加默认重试 | 20 | 52 分钟 | 389 次 | 9.6% | 29.1 s | 38 条/分 |
| 三级限流加全抖动退避 | 8 | 41 分钟 | 6 次 | 0.3% | 6.8 s | 49 条/分 |

最反直觉的数据往往最有说服力：把并发从 20 降到 8 后，总耗时反而缩短了 11 分钟，429 次数从 389 骤降到 6，P99 延迟更是被压低了四倍多。核心原因只有一个：没有无意义的排队、超时和重发内耗。

下面是我们平时跑压测和复盘日志用的精简命令，可以直接对导出的 JSONL 执行统计，几十秒就能给出是否需要调整 `requests_per_second` 的判断。

```bash
python run_batch.py --job ticket-bench-01 --limit 2000 --config batch_policy.yaml
jq -s '{
  total: length,
  rate_429: ([.[] | select(.status_code==429)] | length),
  avg_sleep: (([.[] | .sleep_sec // 0] | add) / length),
  p99_ms: (sort_by(.latency_ms) | .[((length*0.99)|floor)].latency_ms)
}' output/ticket-bench-01.jsonl
```

压测时不要只挑 50 条短文本走个过场，一定要按线上真实的文本长度分布抽样，特别是混入前 5% 的超长文档。只有经历过长文本突然拉高 TPM 的考验，上线参数才靠得住。

### 7.2 关键可观测指标与告警阈值

离线批处理任务不像在线接口那样有人即时反馈，一旦夜里跑飞，第二天早上才发现不仅耽误交付还烧光预算。我们在 Prometheus 里只盯住五条核心告警口径，宁可少而准，不要搞出告警疲劳。

```text
# 1. 429 限流比例（连续 5 分钟超过 3% 触发警告）
sum(rate(llm_batch_requests_total{code="429"}[5m]))
  / sum(rate(llm_batch_requests_total[5m])) > 0.03

# 2. TPM 配额利用率（持续高于 95% 说明预留缓冲不足）
llm_batch_tpm_used / llm_batch_tpm_limit > 0.95

# 3. 死信率（单批 dead 状态占比 > 2% 通知值班群）
llm_batch_dead_total / llm_batch_processed_total > 0.02

# 4. 重复计费比（重试消耗 Token / 成功消耗 Token > 0.05）
llm_batch_retry_tokens_total / llm_batch_success_tokens_total > 0.05
```

只要这四条规则配齐，再加上一条「任务连续 10 分钟无新 `done` 记录」的心跳告警，基本可以把绝大多数静默卡死、配额打爆和异常死循环扼杀在萌芽状态。

## 八、六个高频坑与上线前检查清单

### 8.1 生产环境最容易踩的六个坑

| 编号 | 高频坑现象 | 根因定位 | 可执行规避动作 |
| :--- | :--- | :--- | :--- |
| 1 | 设了退避仍疯狂打爆接口 | 外层重试与 SDK 内置 `max_retries` 叠加相乘 | 初始化模型强制写 `max_retries=0`，仅由外层统一控制 |
| 2 | RPM 没超却一直报 429 | 中文长文本触发了更低的 TPM 滑动窗口阈值 | 上线前叠加 Redis TPM 预估扣减并留出 10% 安全余量 |
| 3 | 单条报错导致百条结果丢失 | 调用 `abatch` 漏写 `return_exceptions=True` | 强制开启异常捕获并逐条回写 `done` 或 `retryable` |
| 4 | 重试日志形成整齐锯齿波 | 使用固定间隔或无抖动退避引发惊群共振 | 改用全抖动退避并优先解析响应头 `Retry-After` |
| 5 | 客户端超时却产生双倍账单 | `timeout` 过短打断仍在计费的服务端生成 | 超时对齐 P99 耗时放宽至 45 秒，并收紧 `max_tokens` |
| 6 | 容器重启后整批从头重跑 | 只靠内存列表维护进度，没有状态表持久化 | 引入任务明细表加租约回收，重启仅查询未完成行 |

### 8.2 批处理作业上线前检查清单

- **双桶核对**：已同时向网关管理员确认当前 API Key 的 RPM 与 TPM 真实配额，且没有与其他线上服务共用额度池。
- **单层重试**：模型客户端 `max_retries` 已显式置为 `0`，退避逻辑支持 `Retry-After` 响应头与全抖动随机偏移。
- **不可重试隔离**：400、401、403 及内容审核拦截错误已纳入快速失败名单，不会进入无意义退避循环。
- **令牌封顶**：请求已配置合理 `max_tokens` 与 `timeout`，中文输入采用实测分词比例而非字符除以 4 估算。
- **异常与续跑**：`abatch` 已开启 `return_exceptions=True`，微批落库支持幂等更新与 `running` 租约超时回收。
- **小流量压测**：已用真实长度分布的 500～2,000 条样本完成压测，429 占比压低到 1% 以内，告警阈值已生效。

把这套控速、退避、记账和断点机制固化成内部公共模板后，我们后面再接任何十万级清洗、打标或向量化作业，只需要改一份 YAML 就能安心挂在后台跑过夜，再也没被凌晨的限流告警叫醒过。
