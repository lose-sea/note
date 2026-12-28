# MCP Server 租户限流与配额实战：防单个 Agent 打爆内部接口

> 凌晨两点，一个失控的 ReAct Agent 在 90 秒内对内部 MCP Server 发起了 4.7 万次工具调用，瞬间打满下游工单库的连接池。
> 更糟的是，同集群另外 37 个正常租户全部跟着超时，而网关当时只配了一个全局单机 QPS 上限，毫无隔离作用。
> 这篇文章完整复盘我们如何落地租户级、工具级双层限流与配额体系，把单租户的爆炸半径圈死在可控范围。

多租户 MCP 平台最怕的不是慢，而是“一颗老鼠屎坏了一锅粥”。当 Agent 进入循环推理、工具返回重试指令或提示词写错时，它产生的高频调用在传统网关看来完全合法：鉴权通过、参数合规、JSON-RPC 协议无错。

我们自己踩过三次坑之后才明白，MCP 场景的限流不能照抄普通 HTTP API 的模板。Agent 流量有几个鲜明特征：突发性强、调用链深、工具耗时差异极大、重试往往由模型自主触发而非网络层重发。

下面按事故复盘、链路架构、算法选型、双层配额、原子脚本、避坑清单六个阶段展开，所有参数均来自我们在 12 个生产租户、日均 680 万次工具调用上的实测。

需要提前说清楚的是，租户限流并不只是给网关加一道“超了返回 429”的开关。它涉及配额模型如何定义、拒绝时如何把退避信号准确传递给模型、Redis 抖动时选拒绝还是放行，以及慢工具如何避免拖垮共享连接池。每个决定都会在故障时被放大检验。

## 一、事故复盘与根因定位分析

### 1.1 凌晨告警现场还原

那晚 02:14，监控面板上 `mcp_tool_duration_p99` 从 180ms 直线拉升到 14 秒，紧接着工单库报 `too many connections`。值班同学第一反应是数据库打满，于是先扩容连接池从 200 提到 500，结果 3 分钟后新连接又被吃光。

### 1.2 失控 Agent 的调用画像

拉取网关日志后才发现，罪魁祸首是一个循环调用 `ticket_query` 的规划 Agent。它因为拿到空结果，误判为查询失败，连续发了 4.7 万次请求，单租户峰值 QPS 达到 520，而其余租户正常峰值只有 6 到 12 QPS。

### 1.3 三个被忽略的致命缺口

复盘下来，问题不在模型本身，而在于我们的防护体系存在三个缺口：一是网关只做了全局每秒 2000 次的总量阀值，单租户可以独吞全部额度；二是工具维度没有独立配额，慢查询和快查询共用同一个桶；三是重试风暴没有任何退避信号，Agent 收到 429 也直接进入下一轮。

从时间线看，故障在第 18 秒开始出现零星 504，第 42 秒数据库连接池告警，第 90 秒整个集群进入雪崩。这意味着留给网关拦截的窗口其实非常短，靠人工盯监控去手动封禁租户根本来不及，必须把配额判断做成毫秒级自动动作。

### 1.4 爆炸半径与业务损失

这次事故持续了 23 分钟，影响 37 个租户，累计超时请求 1.1 万次，两个核心客服机器人中断服务。更隐蔽的代价是，事发后两周内所有租户都把重试超时调高了，导致正常流量也变得更脆弱。

事后我们又翻了几十份线上慢调用样本，发现除了失控 Agent 之外，还有三类隐患同样危险：批量脚本误把测试租户当生产用、客户端并发重试没设上限、以及单个工具被热点事件瞬间放量。限流体系必须把这些场景一并兜住。

## 二、MCP 请求链路限流架构

### 2.1 从 Agent 到内部接口

MCP 流量通常经过“Agent 运行时 → 统一 MCP 网关 → 具体 MCP Server → 内部业务接口”四段链路。很多团队只在 MCP Server 进程内加一个计数器，结果多副本部署时总量直接乘以副本数，限流失效。

网关层还要解决一个现实问题：有些租户直连了内部 MCP Server 的老地址。我们通过 DNS 切流和出口白名单逐步收口，只给网关容器放行内部工具的端口，花了三周时间把灰度租户全部迁完，确保没有旁路流量能绕过限流判断。

### 2.2 统一网关作为唯一入口

我们后来把限流判断全部前移到 MCP 网关，并强制 Agent 只能通过网关地址访问。网关负责鉴权、识别租户身份、双维度配额校验和指标上报，MCP Server 只保留极小的并发保护作为兜底。

### 2.3 请求身份证与租户标签

每条 MCP 请求在网关入口都会补齐三个标签：`tenant_id`、`tool_name` 和 `agent_id`。少了任何一个标签，后续的配额统计都会退化成糊涂账，排查时根本分不清是哪个业务方在狂刷。

请求进入网关后的处理顺序也很讲究：先鉴权再限流，避免伪造租户刷爆 Redis；先检查租户总桶再检查工具桶，因为总桶命中率更高、判断一次就能快速拒绝；限流放行后才扣并发信号量，防止被拒绝的请求占着执行名额不放。

```mermaid
flowchart LR
    A[Agent 运行时] --> B[鉴权与租户识别]
    B --> C{租户总桶校验}
    C -- 超限 --> R[返回 429 与 Retry-After]
    C -- 放行 --> D{工具级桶校验}
    D -- 超限 --> R
    D -- 放行 --> E[信号量并发保护]
    E --> F[MCP Server 执行]
    F --> G[异步回写用量与延迟]
    G --> A
```

上图就是我们最终落地的链路：租户总桶控制“这家客户能用多少”，工具级桶控制“哪个慢接口能被刷多少次”，并发信号量控制“同时有多少在跑”。

## 三、单机限流为何守不住边界

### 3.1 副本漂移带来的隐性放大

网关线上部署了 8 个副本。如果每个副本本地令牌桶配置 50 QPS，理论上总上限是 400 QPS，但流量分布受长连接和负载均衡策略影响，实际可能 60% 集中到两个副本，单租户仍然能把它们打穿。

### 3.2 重启清零与突发穿透

本地内存桶在滚动发布时会全部重置。一次 8 副本逐个重启的过程中，失控 Agent 每次都能在新副本上重新拿到满桶令牌，短短两分钟额外放行了近万次慢查询，数据库照旧扛不住。

### 3.3 观测数据无法聚合对齐

本地桶的状态分散在各个进程里，做租户配额账单和告警阈值时没有统一口径。财务想核对某租户当月调用量，运维要从 8 台机器的日志里拼数，误差经常超过 5%。

### 3.4 为什么不让服务自己限

有人会问，MCP Server 最了解自己能扛多少，直接让它在进程内做限流行不行？我们的实践是不行，因为同一个 Server 往往被多个网关实例访问，而工具实际的瓶颈在它们共享的数据库或第三方接口上。真正的瓶颈不在单机 CPU，而在下游共享资源，必须在入口统一做全局视角的配额控制。

### 3.5 慢工具的堆积效应

还有一个隐蔽问题：不同工具的耗时差异极大，快工具 20ms 完成，慢工具 1.8 秒还在排队。如果只在 Server 侧按 QPS 拒绝，慢工具 backlog 已经堆在连接队列里，网关看到的还是“已放行”。只有在网关入口就把慢工具配额压下来，才能真正阻断雪崩传导。

## 四、令牌桶与滑动窗口对比选型

### 4.1 常见限流算法横向对比

我们对比了单机令牌桶、Redis 全局令牌桶、Redis 滑动窗口、固定窗口和 Redis 并发信号量五种方案，综合突发放行能力、原子正确性、实现复杂度和 Redis 开销后做了取舍。

| 方案 | 突发控制 | 集群一致性 | 单次 Redis 耗时 | 适用场景 | 我们的结论 |
|---|---|---|---|---|---|
| 单机令牌桶 | 强 | 弱，副本叠加 | 0ms | 单进程或代理兜底 | 仅作最后防线 |
| Redis 令牌桶 | 强 | 强 | 1.8ms | 租户总配额 | 生产采用 |
| Redis 滑动窗口 | 中 | 强 | 2.4ms | 精确短时统计 | 用于月度配额 |
| 固定窗口计数 | 差，边界翻倍 | 强 | 0.9ms | 粗略统计 | 弃用 |
| Redis 全局信号量 | 控制并发 | 强 | 1.5ms | 慢工具并发上限 | 生产采用 |

比较算法不能只看纸面复杂度，要结合 Redis 单核开销和网络往返。我们用生产流量的 5 倍做回放，测出单次 Lua 调用在集群模式下包含网络往返约 1.8ms，8 副本叠加约每秒 4,400 次配额校验，Redis CPU 使用率仍在 22% 以下，余量充足。

### 4.2 为什么选择全局令牌桶

我们的核心诉求是允许租户在短时间有 2 到 3 倍的合理突发，同时长期平均速率严格可控。令牌桶天然满足这个语义：桶容量决定瞬时突发峰值，补充速率决定长期吞吐基线。

另外要提醒的是令牌桶的精度问题。Redis 的 `TIME` 命令在部分托管集群上不可用，我们在应用层取毫秒时间戳并传给脚本，同时容忍 50ms 以内的时钟漂移，对长期速率的影响可以忽略，也避免了在脚本里误用 `TIME` 导致执行失败。

### 4.3 容量与速率参数怎么定

以默认租户为例，我们给普通租户配置速率 `20 token/s`、桶容量 `60`，允许最多 3 秒的突发积累；对 VIP 租户放宽到 `80 token/s` 与容量 `200`，但任何租户都不允许突破工具级慢接口配额。

除了速率与容量，租户等级的划分也要留出升级通道。新接入的试点租户一律从普通等级起步，连续两周稳定且无超限记录后，才允许业务方提单申请调整到高配阈值，这样避免一上来就给足额度把风险留在内部接口。

## 五、租户与工具双层配额模型

### 5.1 双层配额的职责划分

租户级配额解决公平性，防止一个大客户挤占集群；工具级配额解决安全性，防止慢 SQL 工具、外部写接口被高频调用。两层同时通过才允许请求进入执行阶段，任何一层超限都立即拒绝。

双层模型还有一个好处是账单透明。租户能清楚看到自己哪个工具消耗了多少配额，遇到被限流时不需要找运维翻日志，直接在控制台就能定位是总配额打满还是某个慢工具被单独收紧，沟通成本降了一大截。

### 5.2 配额维度与默认阈值

我们在配置中心维护了一套按租户等级和工具危险等级交叉定义的默认表，新租户开通时自动继承，特殊需求再走审批覆盖。

| 维度 | 普通租户 | VIP 租户 | 慢工具折扣 | 超限动作 |
|---|---|---|---|---|
| 全局 QPS | 20/s | 80/s | 0.25 倍 | 429 + Retry-After |
| 突发容量 | 60 | 200 | 固定 10 | 429 拒绝 |
| 单工具并发 | 8 | 32 | 最大 4 | 排队最多 2s |
| 日调用额度 | 50 万 | 300 万 | 计入总额 | 降级只读 |
| 慢查询分钟配额 | 120/min | 480/min | 不适用 | 熔断 60s |

配额表不能写死在代码里，否则每来一个大客户就要发版。我们的做法是把默认等级模板与租户差异项分层存储，配置中心推送变更后网关每 10 秒对齐一次，变更记录保留审计日志，谁在什么时候调高了哪个租户的阈值都查得到。

### 5.3 慢工具的二级保护

对于平均耗时超过 800ms、或者会写外部系统的工具，我们在配置里打上 `slow: true` 标签。这类工具除了共用租户总桶外，还要单独扣减每分钟配额，并发信号量也被压缩到最多 4。

慢工具的判定也不是一成不变的。我们每周根据过去七天的 P95 耗时自动重新扫描一遍工具清单，新冒出来的慢接口会在评审后补上 `slow: true` 标记。靠人工维护标签迟早会漏，自动扫描让配额表跟得上业务演进。

### 5.4 配置与工具的映射

所有策略放在独立的 YAML 配置里，网关启动加载并支持热更新，改阈值不需要重启进程，避免配置错误导致全量限流。

还有一个容易被忽略的维度是“按工具族的总额”。某些分析类工具单看每个都不慢，但组合起来会让下游报表库负载飙升。我们额外支持给一组工具打同一个族标签，族内共享一个总额度，避免租户换着工具名绕过单工具限制。

```yaml
mcp_quota:
  redis_ref: quota_redis_cluster
  default_tenant:
    rate_per_sec: 20
    burst: 60
    daily_limit: 500000
    max_concurrency: 8
  tool_overrides:
    ticket_query:
      rate_per_sec: 5
      burst: 10
      minute_limit: 120
      max_concurrency: 4
      retry_after_sec: 3
    crm_update_contact:
      rate_per_sec: 2
      burst: 4
      max_concurrency: 2
      retry_after_sec: 5
  fail_mode: fail_closed
  fail_open_tenants: ["internal_ops"]
```

## 六、Redis 原子限流脚本实现

### 6.1 为什么用 Lua 保证原子性

令牌桶需要读取上次时间戳、计算补充令牌、扣减并写回，如果用 Python 分多条命令执行，高并发下会出现竞态导致超额放行。用 Redis Lua 脚本可以把整套计算封装成单次原子操作。

脚本设计上我们刻意返回三个值：是否放行、扣减后剩余令牌、建议等待毫秒数。网关拿到后直接拼装响应，不再二次查询 Redis，把一次限流判断压到单次往返，高并发下少了一半延迟开销。

### 6.2 Redis 令牌桶脚本

脚本采用毫秒时间戳，所有数值用整数运算避免浮点误差，同时返回剩余令牌和下一次可用等待时间，方便网关生成标准的 `Retry-After` 头。

有一点必须强调：Lua 脚本里所有时间计算都使用调用方传入的毫秒值，禁止写 `redis.call('TIME')`。因为部分云托管 Redis 在只读副本或代理模式下禁止 `TIME`，脚本会直接报错导致全量拒绝。

```lua
local key = KEYS[1]
local rate = tonumber(ARGV[1])
local burst = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local cost = tonumber(ARGV[4])
local ttl = tonumber(ARGV[5])

local data = redis.call('HMGET', key, 'tokens', 'ts')
local tokens = tonumber(data[1]) or burst
local last_ts = tonumber(data[2]) or now
local delta = math.max(0, now - last_ts)

tokens = math.min(burst, tokens + delta * rate / 1000)
local allowed = 0
local wait_ms = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
else
  wait_ms = math.ceil((cost - tokens) * 1000 / rate)
end

redis.call('HSET', key, 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', key, ttl)
return {allowed, math.floor(tokens), wait_ms}
```

### 6.3 Python 网关侧调用封装

Python 侧封装强调两件事：统一传入毫秒时间，以及把脚本的等待时间转成标准的 429 响应头。遇到 Redis 超时则按配置走 `fail_closed`，宁可拒绝也不把内部接口暴露给失控 Agent。

关于 `cost` 参数，我们并不是每个请求都扣 1。带大参数、批量写入或查询多页的工具按权重扣 2 到 5 个令牌，防止调用方把批量操作伪装成单次小请求绕过速率限制。

```python
import time, redis

SCRIPT = """
-- 与上文一致的 Lua 令牌桶脚本，通过 register_script 加载
"""

class TenantGuard:
    def __init__(self, r: redis.Redis):
        self._fn = r.register_script(SCRIPT)

    def allow(self, tenant_id: str, tool: str, cost: int = 1) -> tuple[bool, int]:
        key = f"mcp:q:{tenant_id}:{tool}"
        now = int(time.time() * 1000)
        try:
            ok, left, wait_ms = self._fn(keys=[key], args=[5, 10, now, cost, 12000])
            return bool(ok), wait_ms
        except redis.RedisError:
            # fail_closed：上游 Redis 异常时直接拒绝，保护内部数据库
            return False, 2000
```

灰度上线时我们采用影子模式跑了一周：新脚本只计算不拒绝，把“本应被拒”的请求数量与真实放行量并列打点。对比日志后确认误杀率低于 0.2% 才正式切到拦截模式，这一步帮我们提前抓到了两个工具阈值配得过紧的问题。

### 6.4 慢工具并发信号量

QPS 限住了请求频率，但挡不住慢接口把连接池占满。我们给慢工具再叠一层基于 Redis 的并发信号量：进入执行区先占一个名额，执行完在 `finally` 里释放，并给名额设 15 秒过期，防止进程崩溃后名额永远不归还。

```python
import uuid
SLOT_KEY = "mcp:slot:{tenant}:{tool}"
LUA_ACQ = """
local now = tonumber(ARGV[1])
local maxc = tonumber(ARGV[2])
local token = ARGV[3]
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', now - 15000)
if redis.call('ZCARD', KEYS[1]) >= maxc then return 0 end
redis.call('ZADD', KEYS[1], now, token)
redis.call('PEXPIRE', KEYS[1], 30000)
return 1
"""
async def run_with_slot(guard, tenant, tool, coro):
    token = uuid.uuid4().hex
    key = SLOT_KEY.format(tenant=tenant, tool=tool)
    if not guard.acquire(key, token, maxc=4):
        raise RuntimeError("slow tool concurrency limit")
    try:
        return await coro
    finally:
        guard.release(key, token)
```

## 七、六个高频坑与避坑指南

### 7.1 坑位背后的事故教训

限流上线并不等于万事大吉。真正的麻烦往往出在边界条件、指标口径和多层组件配合上。下面六个坑全部是我们压测和生产灰度中真实撞出来的，每个都附上了对应修法。

| 高频坑 | 典型现象 | 根因定位 | 避坑方案 |
|---|---|---|---|
| 按副本数配置本地限流 | 总流量超限数倍 | 多副本桶互相独立 | 统一切换到 Redis 全局桶 |
| 用秒级字符串键做窗口 | 跨秒瞬间双倍放行 | 固定窗口边界效应 | 改令牌桶或滑动窗口 |
| 重试不带退避直接重发 | 429 后流量反而暴涨 | Agent 未解析 Retry-After | 网关强制附带退避头并拒绝无间隔重试 |
| 慢工具与快工具共用阈值 | 慢 SQL 拖垮连接池 | 未按耗时分级配额 | 给慢工具打标并单独压低并发 |
| 限流失败默认放行 | Redis 抖动时全量穿透 | fail_open 配置太乐观 | 核心链路用 fail_closed |
| 只限流不记录用量 | 财务对账差 10% 以上 | 指标异步丢失未补记 | 双写本地缓冲与持久化流水 |

### 7.2 关于 429 响应格式

我们的 MCP 错误响应采用标准 JSON-RPC 错误体，并在 `data` 里明确指出是租户桶还是工具桶限流。Agent 侧看到 `retry_after_ms` 后会自动等待，而不是盲目再试，仅这一项就把重试风暴压掉了 70%。

```json
{
  "jsonrpc": "2.0",
  "id": "req-9f2a",
  "error": {
    "code": -32029,
    "message": "tenant rate limit exceeded",
    "data": {
      "scope": "tool",
      "tool_name": "ticket_query",
      "limit_per_sec": 5,
      "retry_after_ms": 1840,
      "request_id": "mcp-20261228-0021"
    }
  }
}
```

每个 429 响应都会基于租户和请求 ID 打点，告警规则只看被拒租户数是否突增、单个租户拒绝率是否超过 30%，避免正常限流触发误报。

## 八、降级熔断与上线检查清单

### 8.1 租户用量流水与聚合查询

限流放行之后，网关通过异步队列把每次调用的租户、工具、耗时和令牌消耗写入明细表。按小时聚合可以对账，也可以在租户接近日额度 80% 时提前预警。

```sql
CREATE TABLE mcp_usage_log (
  id BIGINT PRIMARY KEY,
  tenant_id VARCHAR(64) NOT NULL,
  tool_name VARCHAR(64) NOT NULL,
  allowed TINYINT NOT NULL,
  cost_tokens INT NOT NULL DEFAULT 1,
  latency_ms INT NOT NULL,
  created_at TIMESTAMP NOT NULL
);

SELECT tenant_id,
       COUNT(*) AS total_calls,
       SUM(allowed = 0) AS rejected_calls,
       SUM(cost_tokens) AS used_tokens,
       ROUND(AVG(latency_ms), 1) AS avg_latency
FROM mcp_usage_log
WHERE created_at >= NOW() - INTERVAL 1 HOUR
GROUP BY tenant_id
ORDER BY rejected_calls DESC
LIMIT 20;
```

### 8.2 压测验证与观测指标

上线前必须用演练租户回放真实流量，并观察三个核心指标：受限租户的拒绝率是否稳定、正常租户的 P99 是否劣化、Redis Lua 单次耗时是否低于 3ms。

```bash
# 以 150 QPS 压测演练租户，验证限流阈值与重试退避行为
hey -z 60s -c 50 -q 3 \
  -H "Authorization: Bearer $TENANT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"1","method":"tools/call","params":{"name":"ticket_query","arguments":{"id":1}}}' \
  http://mcp-gateway.internal/rpc | tee /tmp/quota_bench.txt

grep -E "Status code distribution|429" /tmp/quota_bench.txt
```

对于租户等级的调整，我们要求必须留存历史对比数据：调整前后各观察 24 小时的 P99 延迟和拒绝率，确认没有把压力转移给下游数据库。另外每季度会做一次“失控 Agent 红蓝演练”，随机挑一个测试租户模拟 500 QPS 狂刷，检查拦截是否在 5 秒内生效。

### 8.3 上线前检查清单

最后这张清单是我们每次接入新租户或新增 MCP 工具时的必查项，逐条勾选完再放流量，基本不会重演凌晨两点的事故。

| 检查项 | 验证方式 | 通过标准 |
|---|---|---|
| 租户身份必传 | 抓包核对网关入口标签 | 100% 请求含 tenant_id |
| 全局桶生效 | 多副本并发压测 | 集群总量不超配置值 |
| 工具级配额生效 | 单刷慢工具接口 | 并发被压到 4 以内 |
| 429 带退避头 | 检查响应体与 Header | retry_after_ms 合法 |
| Redis 故障演练 | 主动断开 quota 实例 | 按 fail_closed 拒绝 |
| 用量流水可对账 | 抽样核对明细与聚合 | 误差小于 0.5% |
| 告警与值班联动 | 触发演练租户限流 | 5 分钟内收到告警 |

做完这一整套改造后，同样的失控 Agent 演练在我们环境里只用了 40 秒就被圈住，其余租户的 P99 延迟波动不超过 6ms。限流不是给系统添麻烦，而是让多租户平台能放心把内部工具开放给模型使用的底气。

最后提醒一点：配额体系上线之后要持续盯紧误杀率。任何限流规则都可能把合理的峰值请求误当成异常，我们每周固定抽查被拒样本，累计误杀超过 0.5% 就回看阈值配置，做到既不纵容失控，也不误伤正常业务。
