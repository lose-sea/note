# MCP 工具调用超时与重试实战：超时预算与幂等保护

> 凌晨两点告警响起，Agent 对话接口 p99 从 3.2 秒飙升到 47 秒，排查后并非模型慢了，而是下游 MCP 工具超时后外层框架又连续重试了三次。
> 一次本该 8 秒放弃的普通查询，在多层客户端叠加下被放大成十二次并发调用，甚至把同一个工单创建请求重复写入了三遍。
> 我们花了两周重构调用链路，把超时预算、错误分级、抖动退避和幂等键逐一落地，下面把真实故障账本与线上参数全部分享出来。

## 一、真实故障复盘与调用放大链路

### 1.1 故障时间线与现象

那是周四凌晨 02:14，内部知识库 MCP 服务所在机房发生短暂网络抖动，单次请求 RTT 从 45 毫秒爬升到 2.6 秒。

Agent 编排层配置了 3 秒单次超时与重试两次，而底层 MCP 客户端 SDK 默认自带 5 秒超时和重试两次，外层 HTTP 网关还有 10 秒重试一次。

三层各自“加一点保险”，叠加之后单个用户问题变成了 3×3×2 的扇出风暴。监控面板上，目标 MCP 服务在 90 秒内收到 4,800 次并发请求，线程池瞬间打满。

更糟的是，用户重试创建工单时，因为超时发生在服务端已落库但响应尚未返回的窗口里，客户端重新发起写入，最终产生三条重复工单。

### 1.2 重试放大的数学账

事后复盘时我们写了个简单公式：总最坏耗时等于各层单次超时乘以重试次数再累加退避等待，并发放大倍数则是各层次数的连乘积。

把原始参数代入后，最坏耗时可到 3×3 + 5×3 + 10×2 = 44 秒，这与告警里的 47 秒高度吻合，并发放大倍数则达到 12 倍。

```mermaid
flowchart LR
    U[用户请求] --> G[接入网关 10s/2次]
    G --> O[Agent 编排 3s/3次]
    O --> C[MCP SDK 5s/3次]
    C --> T[工具下游 DB/API]
    T -. 超时未取消 .-> O
    O -. 重复重试 .-> C
    C -. 幂等键缺失 .-> T
```

这次故障让我彻底放弃“多层都开重试”的习惯。我的结论非常明确：重试只能在一个明确层级集中执行，其余层级一律关闭自动重试或只做只读探测。

事后我还拉了前两周的调用日志做交叉比对，发现尽管平时没出大事故，但超过 18% 的正常请求其实都在后台悄悄触发了二次重试，白白吃掉近三成下游容量。

这说明重试风暴平时就被隐藏成功率掩盖了，只要某天网络稍有波动，潜伏的放大链路就会立刻把所有隐性风险一次性引爆。

### 1.3 三条硬性改造原则

第一，端到端请求必须携带一个绝对截止时间，越往下游耗时只能收缩不能膨胀。第二，任何可能修改状态的写工具，没有幂等键就禁止重试。

第三，取消通知只负责传达意图，不能假装下游立刻停止。只有把超时预算、取消语义和幂等兜底打通，整条调用链才算真正可控。

## 二、分层超时预算与截止时间传播

### 2.1 从总预算倒推分层

用户在对话框里愿意等待的极限大约是 15 到 20 秒，超过这个时间体验就开始滑向静默流失。我们最终把典型 Agent 轮次的总预算锁死在 18 秒。

倒推分配时不能只拍一拍数字，必须预留重试抖动、序列化和工具返回体传输的时间。表格里是我们压测后落地的分层预算，所有服务共用同一份模板。

| 链路层级 | 预算上限 | 典型耗时 | 剩余预算占用策略 | 备注 |
| --- | --- | --- | --- | --- |
| 接入网关总时限 | 18.0s | 12.4s | 绝对截止，不再续期 | 返回 504 |
| 模型规划与路由 | 4.0s | 1.8s | 单独封顶 | 纯推理无工具 |
| MCP 单次调用 | 8.0s | 1.2s | 取 min(8s, 剩余) | 核心约束 |
| 工具内部下游 HTTP | 5.0s | 0.9s | 保留 3s 缓冲 | 禁止外层重试 |
| 工具内部数据库 | 2.5s | 0.3s | 读写分别设锁等待 | 写锁 1.2s |

我在配置表里额外定了两条硬规则：流式进度通知不计入重试次数，但总耗时仍受限；只要剩余预算低于 1.5 秒，客户端直接快速失败，不再发起新工具。

### 2.2 上下文截止时间透传

不要让下游函数自己猜超时时间，而是把父级截止时间戳放进上下文对象逐层透传。每次发起请求前，用剩余预算与单步上限取最小值。

```yaml
# mcp_budget.yaml
global:
  request_budget_ms: 18000
  min_start_budget_ms: 1500
layers:
  gateway:
    timeout_ms: 18000
    max_retries: 0
  orchestrator:
    planning_timeout_ms: 4000
    tool_call_cap_ms: 8000
    max_attempts_read: 2
    max_attempts_write: 1
  mcp_client:
    sdk_retries: 0
    connect_timeout_ms: 500
    stream_idle_timeout_ms: 2000
  downstream:
    http_timeout_ms: 5000
    db_query_timeout_ms: 2500
    db_lock_timeout_ms: 1200
```

注意 YAML 里 `sdk_retries: 0` 和网关 `max_retries: 0` 是刻意写死的。重试控制权必须收口到编排器，SDK 和网关再做隐性重试只会破坏预算模型。

```python
# budget.py
import time
from dataclasses import dataclass

@dataclass(frozen=True)
class CallBudget:
    deadline_mono: float

    @classmethod
    def start(cls, total_ms: int = 18000) -> "CallBudget":
        return cls(time.monotonic() + total_ms / 1000.0)

    def remaining_ms(self) -> float:
        return max(0.0, (self.deadline_mono - time.monotonic()) * 1000.0)

    def step_timeout(self, cap_ms: int, floor_ms: int = 1500) -> float:
        rem = self.remaining_ms()
        if rem < floor_ms:
            raise TimeoutError(f"budget_exhausted:{rem:.0f}ms")
        return min(rem, float(cap_ms)) / 1000.0
```

上面这段代码看似简单，却帮我们消灭了最常见的一类线上事故：工具调用在总预算只剩 200 毫秒时仍然按 8 秒超时去连下游，把用户请求白白拖到半分钟。

有了 `step_timeout` 之后，每次发起请求都必须即时计算剩余窗口。超时时间在连接阶段和读取阶段也要分开，否则慢握手很容易吃掉整个读预算。

## 三、MCP 协议超时边界与取消语义

### 3.1 MCP 请求与流式超时

MCP 基于 JSON-RPC 2.0 通信，默认搭建在 stdio 或 Streamable HTTP 之上。很多人在 `tools/call` 上只设了一个总超时，结果长任务和正常短查询混在一起。

我的经验是把超时拆成三个维度：连接与初始化超时 500 毫秒、首字节等待超时 4 秒、流式块空闲间隔超时 2 秒。只要 2 秒内没有任何进度事件，就判定链路僵死。

```json
{
  "jsonrpc": "2.0",
  "id": "call-9f2a4c",
  "method": "tools/call",
  "params": {
    "name": "query_order_status",
    "arguments": {"order_id": "SO20261228"},
    "_meta": {
      "deadline_epoch_ms": 1798466008000,
      "idempotency_key": "idem-9f2a4c-1",
      "progress_token": "pt-77d1"
    }
  }
}
```

把截止时间和幂等键放进 `_meta` 扩展字段后，MCP 服务端就能在真正处理前检查是否已经过期。即使网络延迟导致请求晚到，过期请求也能被直接拒绝，不再白白占用数据库连接。

### 3.2 取消通知不等于已中止

按 MCP 规范，客户端超时后会发送 `notifications/cancelled`。但我在生产环境反复验证过：服务端收到取消通知的平均延迟是 180 毫秒，遇到正在执行的 SQL 或外部写接口时，往往根本停不下来。

这意味着客户端侧一旦发生超时，必须做好两件事：立即释放本地连接避免泄漏，同时把请求标记为“结果未知”而不是“已失败”。

对于只读查询，“结果未知”直接忽略即可。对于写操作，“结果未知”必须转入回查流程，用幂等键去确认服务端到底有没有执行成功。

```text
常见误区对照：
1. 以为发了 cancelled，下游就立刻回滚 -> 实际可能早已提交事务
2. 以为客户端超时 = 服务端没收到   -> 丢包与响应超时最容易误判
3. 以为断连后重连能拿回结果       -> 必须靠业务幂等键或回查接口兜底
4. 以为 stdio 本地传输不会超时     -> 子进程卡死同样会挂满事件循环
```

我把这三个维度整理进客户端封装：调用前检查预算，收到取消后进行状态归类，写工具一律要求带上幂等键。这样超时语义就不再靠猜。

另外，我们发现很多工具开发者习惯在工具里再套一层 HTTP 客户端默认超时，两者如果只取其一就容易打架。统一改由外层注入剩余预算，工具内部只做最后一道安全护栏。

如果某个工具必须执行超过 8 秒的耗时任务，不允许把主链路超时无限调大，而是改造成“提交异步任务 + 立即返回任务 ID + 轮询进度”的两段式协议，这也是长任务场景最稳妥的演进方向。

## 四、工具分类与重试策略矩阵

### 4.1 只读与写操作分级

在接入的 46 个 MCP 工具里，我们按副作用强弱分成了三类：纯只读查询、弱幂等同步、强副作用写入。不同类别的重试能力天差地别。

纯只读工具比如检索文档、查库存、拉日志，属于天然幂等，只要错误可恢复就可以有限次重试。弱幂等工具如刷新缓存、触发索引任务，需要先校验幂等参数。

强副作用写入如创建工单、扣减额度、发送外部消息，默认禁止盲目重试，必须依赖 `idempotency_key` 加服务端去重表才能开放受限重试。

### 4.2 错误码分类判定表

我见过最灾难的设计就是“只要是异常就重试”。DNS 解析失败、TCP 超时、HTTP 429、5xx 和 JSON-RPC 内部错误的处理方式完全不同，绝不能一锅端。

| 错误场景 | 典型特征 | 读工具策略 | 写工具策略 | 最大尝试次数 |
| --- | --- | --- | --- | --- |
| 连接/握手超时 | timeout connect | 退避重试 | 仅带幂等键重试 | 2 |
| HTTP 429 限流 | 带 Retry-After | 按头等待后重试 | 直接降级排队 | 2 |
| HTTP 502/503/504 | 网关/后端不可用 | 抖动退避重试 | 查幂等状态后决定 | 2 |
| JSON-RPC 语法错 | -32700/-32600 | 禁止重试 | 禁止重试 | 1 |
| 业务参数错误 | 4xx / invalid params | 禁止重试 | 禁止重试 | 1 |
| 流空闲超时 | idle > 2s | 可切备用只读副本 | 标记未知并回查 | 1 |

表格里的最后一行尤其关键：写工具遇到流空闲超时时不要重试，而是直接进入状态核对。否则原本只执行了一次的操作很容易变成两次。

对于 429 限流响应，我们严格尊重 `Retry-After` 头。如果返回的等待时间超过当前剩余预算的 40%，直接放弃重试并触发备用工具，避免干等耗尽用户耐心。

## 五、指数退避抖动与重试预算控制

### 5.1 抖动退避参数基线

早期我们用了固定 1 秒间隔重试，结果一旦某个 MCP 服务变慢，所有请求会在同一秒整齐回弹，形成醒目的“二次雪崩”尖峰。

改成带抖动的指数退避后，所有重试都被打散到不同时间窗口。我们测试了三种抖动模式，发现 Full Jitter 在故障风暴下对下游 CPU 最友好。

```python
# retry_policy.py
import random, time
from dataclasses import dataclass

@dataclass
class RetryConfig:
    max_attempts: int = 2
    base_ms: int = 200
    cap_ms: int = 1200
    multiplier: float = 2.0

def backoff_sleep_ms(attempt: int, cfg: RetryConfig) -> int:
    raw = min(cfg.cap_ms, cfg.base_ms * (cfg.multiplier ** (attempt - 1)))
    # Full Jitter: 均匀分布在 [raw/2, raw]
    return int(random.uniform(raw * 0.5, raw))

def should_retry(attempt: int, retryable: bool, budget_rem_ms: float) -> bool:
    if not retryable or attempt >= RetryConfig.max_attempts:
        return False
    wait = backoff_sleep_ms(attempt, RetryConfig())
    return budget_rem_ms > wait + 1200
```

代码里有两个容易忽略的细节。第一，计算能否重试时不光看 `attempt < max_attempts`，还要扣掉退避时间和至少 1.2 秒的执行余量。

第二，使用单调时钟 `time.monotonic()` 计算余量，避免宿主机 NTP 校时跳变把预算算成负数，导致整批请求误判超时。

| 退避模式 | 100并发故障p99 | 二次峰值放大 | 实现复杂度 | 适用场景 |
| --- | --- | --- | --- | --- |
| 固定 1000ms | 14.6s | 3.8x | 低 | 不推荐生产 |
| 指数无抖动 | 9.2s | 2.9x | 低 | 单实例脚本 |
| Equal Jitter | 5.4s | 1.6x | 中 | 低并发内部任务 |
| Full Jitter | 4.1s | 1.2x | 低 | 线上高并发首选 |

### 5.2 重试预算桶限流

哪怕单次请求只重试两次，100 个并发同时超时仍然会瞬间产生 200 个额外请求。我们在编排层引入按工具维度计数的重试预算桶。

具体做法是给每个 MCP 工具分配两个令牌桶：正常调用桶按 100 次/秒放行，重试桶按正常桶的 20% 发放令牌，且每 10 秒重置一次计数。

当重试令牌耗尽时，新请求不再重试，直接走降级返回或提示用户稍后重试。这一招把某次下游抖动期间的峰值流量硬生生削掉了 42%。

我还建议把“每分钟重试占比”设为熔断前置信号：当某工具重试占比超过 25% 且持续 30 秒，就自动暂停重试并告警，而不是等到全部超时才反应。

## 六、写操作幂等键设计与状态核对

### 6.1 幂等键生成与存储

写操作能安全重试的唯一前提是幂等键唯一且稳定。我们规定幂等键必须在“请求语义确定那一刻”生成，绝对不能在每次重试里重新生成。

生成规则采用三段拼接：`租户前缀:会话轮次:意图摘要哈希`。这样即使用户本地网络断开重发同一轮次，也能命中同一个幂等键，不会重复扣费或下单。

```sql
CREATE TABLE mcp_idempotency_record (
    idem_key      VARCHAR(96)  NOT NULL,
    tool_name     VARCHAR(64)  NOT NULL,
    request_hash  CHAR(64)     NOT NULL,
    status        TINYINT      NOT NULL COMMENT '1处理中 2成功 3失败',
    response_body JSON         NULL,
    created_at    DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    expired_at    DATETIME(3)  NOT NULL,
    PRIMARY KEY (idem_key),
    KEY idx_expired (expired_at)
);
```

服务端收到写请求后，先在同一事务里执行 `INSERT IGNORE` 抢占主键。如果插入影响行数为 1，说明是首次请求，继续执行业务逻辑并更新结果。

如果插入影响行数为 0，说明这是重试或并发重复请求。服务端立刻读取已有记录的 `status` 和 `request_hash`，再决定返回旧结果、返回处理中状态，还是拒绝冲突参数。

### 6.2 写操作结果回查

有了去重表，不等于客户端就彻底无忧。我们还保留了一套无侵入的“业务回查”能力：每个写工具必须配套一个按幂等键或业务单号查询的只读接口。

当客户端在写调用中遭遇超时流中断，状态记为 `UNKNOWN`。这时编排器不是重发写请求，而是调用回查接口确认结果。

```python
# idempotent_write.py
def invoke_write(client, tool: str, payload: dict, idem_key: str, budget):
    req = {"tool": tool, "args": payload, "idempotency_key": idem_key}
    try:
        return client.call(tool, req, timeout=budget.step_timeout(8000))
    except TimeoutError:
        # 写操作超时后绝不盲目重发，先回查状态
        st = client.call(f"{tool}.status", {"idempotency_key": idem_key},
                         timeout=budget.step_timeout(2000, floor_ms=800))
        if st.get("state") == "DONE":
            return st["result"]
        if st.get("state") == "ABSENT":
            # 确认未落地且仍有预算，才允许带同一幂等键重试一次
            return client.call(tool, req, timeout=budget.step_timeout(6000))
        return {"state": "UNKNOWN", "idem_key": idem_key}
```

这套逻辑上线后，三个月内跨 18.6 万次工具调用没有再出现一笔重复工单。核心经验只有一句话：超时后的写请求，先查后断，绝不赌运气。

如果回查接口本身也超时，或者返回 `PROCESSING`，系统会把任务兜底挂入异步补偿队列，由后台每隔 2 秒轮询一次并在 30 秒后给用户明确回执。

## 七、熔断降级与端到端观测指标

### 7.1 熔断阈值与半开探测

超时和重试只能救急，真正阻止故障蔓延还得靠熔断器。我们按 MCP 工具维度独立部署熔断器，避免知识库抖一下把整个 Agent 全部锁死。

滑动窗口设为 20 秒、最少请求数 20 个，当错误率超过 50% 或超时率超过 30% 时打开熔断，持续 10 秒后进入半开状态。

半开阶段只放行 3 个探测请求，全部成功才恢复全量，只要失败 1 个就重新打开熔断并翻倍冷却时间，上限 60 秒。这个阈值在线上误熔断率低于 0.4%。

### 7.2 关键观测指标看板

很多团队只监控 HTTP 500，这是远远不够的。超时和重试故障在发生初期往往全是 504 或业务兜底文本，表面成功率甚至看起来很高。

我要求所有 MCP 调用埋点必须包含六个标签：工具名、尝试次数、错误分类、剩余预算、是否命中幂等、耗时分段。只有拿到这些字段，排查才不会靠猜。

```sql
SELECT tool_name,
       COUNT(*) AS total_calls,
       SUM(attempt_no > 1) AS retried_calls,
       ROUND(100.0 * SUM(attempt_no > 1) / COUNT(*), 2) AS retry_rate_pct,
       SUM(err_type = 'timeout') AS timeout_cnt,
       SUM(idem_hit = 1) AS idem_replay_cnt,
       ROUND(MAX(latency_ms), 1) AS max_latency_ms
FROM mcp_call_audit
WHERE stat_minute >= NOW() - INTERVAL 10 MINUTE
GROUP BY tool_name
ORDER BY retry_rate_pct DESC, max_latency_ms DESC
LIMIT 10;
```

每天早上值班同学先看这条 SQL，只要某个工具的 `retry_rate_pct` 连续两分钟高于 12%，就立刻检查它的下游依赖或预算配置，不等用户报障。

另外，我在客户端加了“预算耗尽率”指标。这个指标比单纯看 P99 更敏感，因为当很多请求在剩余预算不足时被提前快速拒绝，它会率先抬头。

除了日志看板，我们还在压测环境搭建了一套无侵入的故障注入面板。可以在不重启服务的前提下把 MCP 延迟人为拉高到 3 秒、5 秒或触发随机 503，用来验证预算透传和半开探测是否真的生效。

只有经历过定期的混沌演练，团队才会信任这套保护机制。以前一遇到下游慢，大家只会去加机器扩容，现在值班同学第一反应是查重试占比、查幂等命中，处理速度快了三倍不止。

## 八、六个高频坑与避坑对照

在重构和推广过程中，我们踩遍了各种隐蔽角落。下面这张表总结了团队复盘中出现频率最高的六个坑，每一个都在线上真实发生过。

| 序号 | 高频坑位 | 典型现象 | 根因剖析 | 修复动作 |
| --- | --- | --- | --- | --- |
| 1 | 多层嵌套重试 | 并发瞬间放大 9～12 倍 | 网关、SDK、业务层各自重试 | 只留编排层统一重试 |
| 2 | 写操作无条件重试 | 重复下单、重复建工单 | 超时未区分“未执行”与“未知” | 强制幂等键+先查后重 |
| 3 | 忽略 Retry-After | 限流期间越重试越崩 | 固定 1 秒猛撞限流阈值 | 解析退避头并校验预算 |
| 4 | 超时未向下透传 | 外层已放弃，下游还在跑 | 各服务独立写死超时值 | 透传绝对截止时间戳 |
| 5 | 误信取消通知即停 | 连接泄漏、线程池耗尽 | 阻塞 SQL/子进程不响应取消 | 设流空闲超时+连接回收 |
| 6 | 重试没有全局预算 | 局部抖动拖垮整条链路 | 单请求重试无总量上限 | 令牌桶限制 20% 重试比 |

尤其要注意第 5 条：我们在压测 stdio 模式的本地 MCP 进程时发现，如果子进程内部阻塞在同步文件锁，主进程发多少取消通知都没用，只能靠硬杀进程或空闲超时隔离。

还有一个容易被轻视的细节是 `request_hash` 校验。客户端重试同一个幂等键但参数变了，服务端必须直接报参数冲突，而不能傻傻地把第一次的旧结果返回过去。

## 九、上线前检查清单与参数基线

### 9.1 上线前核查项

每次新增 MCP 工具或调整超时参数，我都会按这张清单逐项打勾，确保不会因为局部配置破坏全局预算模型。

| 检查项 | 验收标准 | 验证方式 | 责任角色 |
| --- | --- | --- | --- |
| 第一行标题外无冗余注释 | 文档与配置一致 | 配置评审 | 研发 |
| 端到端预算透传 | 所有下游 ≤ 剩余预算 | 单元测试+抓包 | 研发 |
| SDK 与网关重试关闭 | 重试仅发生在编排层 | 代码扫描 | 架构 |
| 写工具幂等键覆盖 | 每个写方法有去重表 | 集成测试 | 测试 |
| 回查接口可用性 | 超时后 2s 内可确认态 | 故障注入 | 测试 |
| 重试令牌桶生效 | 重试占比 ≤ 20% | 压测报告 | SRE |
| 熔断半开探测配置 | 3 探针全过才恢复 | 混沌演练 | SRE |
| 告警指标埋点齐备 | 含错误类/预算/幂等 | 看板核对 | SRE |

### 9.2 一键压测与参数基线校准

至于每次上线后的参数复验，我写了一个小脚本，通过注入延迟模拟下游变慢，验证超时是否按预算快速失败、重试是否被令牌桶拦住。

```bash
#!/usr/bin/env bash
# verify_mcp_budget.sh - 模拟下游 6s 延迟，验证预算与重试上限
set -euo pipefail
TOOL="${1:-query_order_status}"
START=$(date +%s%3N)

curl -sS --max-time 20 \
  -H "Content-Type: application/json" \
  -H "X-Deadline-Ms: 12000" \
  -H "X-Idempotency-Key: verify-$(date +%s)" \
  -d "{\"tool\":\"${TOOL}\",\"args\":{\"delay_ms\":6000}}" \
  "http://127.0.0.1:8080/internal/mcp/bench" > /dev/null || true

END=$(date +%s%3N)
ELAPSED=$((END - START))
echo "elapsed_ms=${ELAPSED}"
test "${ELAPSED}" -le 13500 && echo "PASS: budget respected" || { echo "FAIL: timeout overshoot"; exit 1; }
```

实测基线如下：轻量只读工具首包 400ms、上限 4s、最多 2 次尝试；普通读写混合工具首包 900ms、上限 8s、写路径最多 1 次且带幂等回查；慢批处理统一转异步任务 ID 轮询，生怕前端同步干等。

最后总结一句我的体会：MCP 工具调用不是把 HTTP 请求换成 JSON-RPC 那么简单。模糊掉超时边界、随手加一层重试、把幂等当可选项，任何一点在流量正常时都看不见，一旦上游抖动就会集体爆雷。把预算、重试和幂等做成基础设施级约束，Agent 才真正具备上线生产的稳定性。
