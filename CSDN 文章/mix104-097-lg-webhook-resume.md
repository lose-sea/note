# LangGraph 事件驱动工作流实战：Webhook 唤醒与异步续跑

> 我们的审批与外呼型 Agent 最初把 HTTP 连接挂死在工具调用里等回调，结果凌晨一次上游抖动打满 200 个 Worker，整条业务线超时雪崩 43 分钟。后来我们把 LangGraph 改成「`interrupt()` 挂起落库 + Webhook 验签入队 + `Command(resume=...)` 异步续跑」，资源占用直接降了 87%，再也没出现过一次线程饥饿。

做企业级 Agent 工作流时，真正难的从来不是串联几个大模型节点，而是**处理那些耗时长达几分钟甚至几天的外部动作**。比如财务人工审批、第三方 KYC 核验、异步视频转码、供应商报价回传、以及工单系统里的跨部门会签。

这篇文章复盘我们把一套日均 18 万次调用的 LangGraph 业务图改造成事件驱动架构的完整过程。我会按真实落地顺序讲清状态机建模、幂等表结构、验签防重放、并发锁续跑、乱序缓冲和超时兜底，也会把上线后踩过的六个深坑原原本本摆出来。

## 一、长任务为何必须走向事件驱动

### 1.1 同步等待的两类致命故障

早期版本里，我们在 LangGraph 节点里直接用 `httpx.AsyncClient` 轮询上游任务状态，每 3 秒查一次，最多等 15 分钟。演示环境跑得挺顺，一上生产立刻暴露两个致命问题。

第一个问题是**内存与连接被空转吞噬**。每个挂起中的协程虽然不占 CPU，但会长期持有上下文对象、数据库连接和 HTTP 连接池槽位。当某天第三方核验接口延迟从 4 秒飙到 9 分钟时，集群并发实例瞬间顶到 1,200 个，Pod 连续 OOM。

第二个问题是**发版即断流**。只要 Kubernetes 做一次滚动发布或节点抢占，正在内存中睡眠等待轮询结果的图实例全部归零，上游稍后回调时我们已经找不到对应的执行现场，只能靠运维人工补账。

### 1.2 三种等待模式的工程对比

下面是一张对比表，算清三种常见等待方式的总账。

| 维度 | 节点内轮询 | 长连接阻塞等待 | Webhook 事件驱动续跑 |
| --- | --- | --- | --- |
| 资源占用 | 占用协程与连接 | 占用网关连接与内存 | 挂起后近乎零内存 |
| 发版抗毁性 | 重启丢现场 | 断连触发重传 | 检查点永久恢复 |
| 跨天任务 | 几乎不可行 | 网关超时掐断 | 原生支持月级等待 |
| 上游压力 | 随并发放大 | 维持长连接句柄 | 仅状态变更推送一次 |
| 排查难度 | 日志分散循环 | 抓包成本高 | 独立事件流水可追溯 |

算完这笔账结论很清晰：只要外部等待超过 **10 秒**，就不该让图实例留在内存里“干等”。正确的姿势是让图把状态写进持久化检查点后彻底退出，等外部事件通过 Webhook 回来，再从检查点把对应线程唤醒。

### 1.3 改造前后的核心指标变化

切换上线满 30 天后，我们对同一批风控复核工作流做了前后对照。核心业务指标的变化非常直观：

- **常驻 Worker 数量**：从峰值 48 个降到 6 个，月度容器成本下降 74%。
- **P99 端到端唤醒延迟**：从轮询周期决定的 3,800ms 降到 Webhook 驱动的 **410ms**。
- **发布期间任务失败率**：从 0.62% 降到 0%，滚动更新不再需要选凌晨低峰窗口。
- **重复扣费/重复审批事故**：改造后上线 6 个月保持零事故，全靠幂等表与状态锁兜底。

## 二、整体架构拆解与状态流转设计

### 2.1 一条回调的完整生命线

我们没有让外部 Webhook 直接调用 LangGraph 的 `ainvoke()`。那是线上最常见的反模式——一旦 LLM 推理耗时 6 秒，上游 Webhook 超时判定失败就会疯狂重试，把同一条图执行 3 到 5 遍。

正确的做法是在网关和执行引擎之间插入**两道缓冲**：一是只做验签与落库的 FastAPI 接收层（必须在 150ms 内返回 `202 Accepted`），二是按 `thread_id` 串行消费的异步 Worker 池。

```mermaid
flowchart LR
  A[外部系统回调] --> B[Webhook网关]
  B -->|HMAC验签与去重| C[(PostgreSQL)]
  C -->|写入Outbox/队列| D[Redis Stream]
  D --> E[异步Worker池]
  E -->|获取thread锁| F[LangGraph引擎]
  F -->|读检查点续跑| G[(Checkpointer)]
  F -->|遇新等待挂起| C
```

这张图里最关键的一条边界是：Webhook 接收层**不碰 LLM、不读检查点、不执行业务逻辑**。它只负责确认“你是合法上游、这条事件我没见过、我已安全落盘”，其余所有耗时的事全部交给 Worker 异步推进。

### 2.2 为什么必须拆分接收入口与续跑

有同学问过：多一层队列会不会让架构变复杂？我们压测过直连方案，结论是只要下游接了大模型或外部工具，直连就一定会被上游重试策略拖垮。

绝大多数 SaaS 与支付渠道的 Webhook 超时阈值在 **3～5 秒**，重试间隔为 15s、60s、5m。而一次 LangGraph 续跑往往包含读检查点、调用 1～2 次 LLM、再调一个外部写入接口，P95 耗时很容易超过 **8 秒**。解耦后，即使 LLM 供应商抖动 30 秒，Webhook 接收端依然稳稳返回 202，事件一个都不会丢。

### 2.3 线程编号与工单编号要解耦

早期设计里我们直接把 `thread_id` 暴露给外部系统当作回调标识，很快踩了一个大坑：同一条业务流程里先后会等待**三次不同的外部回调**（比如初审、补件、复审）。

如果只用 `thread_id` 做关联，当上游把第一次初审的重试回调延迟送到时，图已经走到第三次复审阶段，旧回调会直接把新节点误唤醒。因此我们引入了独立的 `ticket_id`（挂起工单号）和 `step_seq`（阶段序号），每次调用外部系统前生成唯一 `ticket_id`，回调必须携带它并校验当前仍处于 `WAITING` 状态。

## 三、幂等表设计与挂起工单模型

### 3.1 两张核心表扛起可靠投递

我们没有引入复杂的分布式事务框架，而是在与 LangGraph Checkpointer 同一套 PostgreSQL 实例里建了两张表：`webhook_events` 负责入站事件去重与审计，`workflow_wait_tickets` 负责表达“哪个线程正在等哪一张外部工单”。

放在同一库的最大好处是可以把“写入事件”“更新工单状态”和“标记待消费”包在一个本地 ACID 事务里，彻底消除双写不一致。

```sql
CREATE TABLE workflow_wait_tickets (
  ticket_id   VARCHAR(64) PRIMARY KEY,
  thread_id   VARCHAR(64) NOT NULL,
  node_name   VARCHAR(64) NOT NULL,
  step_seq    INT NOT NULL,
  status      VARCHAR(24) NOT NULL,
  expire_at   TIMESTAMPTZ NOT NULL,
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhook_events (
  event_id    VARCHAR(96) PRIMARY KEY,
  ticket_id   VARCHAR(64) NOT NULL,
  provider    VARCHAR(32) NOT NULL,
  payload     JSONB NOT NULL,
  proc_status VARCHAR(24) NOT NULL,
  retry_count INT NOT NULL DEFAULT 0,
  received_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_wh_pending ON webhook_events (proc_status, received_at);
```

注意 `event_id` 必须是主键。我们优先取上游全局唯一的事件 ID；若上游没有提供，则用 `provider + ticket_id + event_type + payload_sha256` 拼出确定性指纹，靠数据库唯一约束直接拦住并发重复请求。

### 3.2 为什么还要给工单建唯一约束

同一条 `thread_id` 在任意时刻通常只应该有一个“激活中的同步等待点”，如果是并行分支（`Send` / fan-out），则需要用 `(thread_id, node_name, step_seq)` 做组合约束。

我们上线第二周发现：某个下游重试异常时，同一条线程的并行分支因为网络闪断多生成了一张相同阶段的工单。加上部分唯一索引 `CREATE UNIQUE INDEX uk_active_ticket ON workflow_wait_tickets(thread_id, node_name, step_seq) WHERE status = 'WAITING'` 后，这类脏数据再也没出现过。

### 3.3 数据归档与检查点生命周期

PostgreSQL 长期存检查点和 Webhook 原始 JSONB 会膨胀得很快。我们实测 18 万/日流量下，若不清理，30 天后 `checkpoints` 表和 `checkpoint_writes` 表合计涨到 **142 GB**，真空回收开始影响写入延迟。

我们的保留策略是分级冷热分离：

- **`webhook_events.payload`**：保留 30 天热数据，超期按日分区导出到对象存储 Parquet。
- **`workflow_wait_tickets`**：已终结（`RESUMED`/`EXPIRED`）工单保留 90 天，供客诉对账。
- **LangGraph 检查点**：仅保留最近 14 天活跃线程的全量历史，完结线程只留最终状态快照。

## 四、可靠挂起等待与检查点配置

### 4.1 挂起原语的使用边界原则

LangGraph 提供原生的 `interrupt()` 原语来暂停当前节点并等待外部输入。但很多工程师第一次用时会掉进一个隐蔽陷阱：**续跑时节点会从头重新执行一遍，直到再次碰到 `interrupt()` 才拿到恢复值**。

这意味着 `interrupt()` 之前的任何副作用代码（比如发短信、扣库存、调外部创建工单接口）在唤醒时会再跑一次！我们曾经因此在测试环境里给同一位客户连发了 3 条催审短信。

```python
from langgraph.types import interrupt
from langgraph.graph import StateGraph

def await_kyc_node(state: dict) -> dict:
    # 幂等创建：若 state 已有 ticket_id，直接跳过外部发单
    ticket_id = state.get("kyc_ticket_id")
    if not ticket_id:
        ticket_id = create_external_kyc_once(
            biz_no=state["biz_no"],
            idem_key=f"kyc:{state['thread_id']}:{state['step_seq']}",
        )
    # 挂起并把 ticket_id 暴露给外部调度/审计
    decision = interrupt({
        "ticket_id": ticket_id,
        "node": "await_kyc",
        "step_seq": state["step_seq"],
    })
    return {"kyc_ticket_id": ticket_id, "kyc_result": decision}
```

更好的工程习惯是**把“发起外部请求并落库工单”和“调用 `interrupt()` 等待回调”拆成两个独立节点**。前置节点 `submit_kyc_node` 只负责发单并把 `ticket_id` 写入 state 落盘，后置节点 `await_kyc_node` 纯粹只做 `interrupt()` 和字段映射，从结构上杜绝副作用重放。

### 4.2 标准化事件载荷契约

为了不让每种上游回调都写一套解析逻辑，我们在入口层把不同供应商的报文统一转换成本系统内部的标准事件信封。

```json
{
  "event_id": "evt_kyc_20261225_98a7c1",
  "provider": "kyc_vendor_a",
  "event_type": "kyc.completed",
  "ticket_id": "tkt_7f3d9a1204b8",
  "thread_id": "thr_90218c44",
  "step_seq": 2,
  "occurred_at": "2026-12-25T08:15:32Z",
  "trace_id": "tr_4c8810de291a",
  "data": {
    "verdict": "PASS",
    "risk_score": 18,
    "reason_codes": []
  }
}
```

这个信封里有三个字段是绝对不能省的：`event_id` 负责端到端幂等，`occurred_at` 负责判断乱序事件的先后次序，`trace_id` 则把发起请求、上游回调和异步续跑串联进同一条分布式追踪链路里。

### 4.3 检查点连接池与并发配置

生产环境千万别用 `MemorySaver` 或 `SqliteSaver`，务必使用 `AsyncPostgresSaver` 并在启动阶段调好连接池上限。在异步 Worker 场景下，连接池配置不当会导致续跑高峰期出现大量 `PoolTimeout`。

我们把 Worker 的进程级参数收口在编排配置里，明确限制单 Pod 并发度与数据库连接预算的乘积，防止横向扩容时把数据库打挂。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lg-resume-worker
spec:
  replicas: 6
  template:
    spec:
      containers:
        - name: worker
          image: registry.internal/lg-agent:2.4.1
          env:
            - name: WORKER_CONCURRENCY
              value: "8"
            - name: PG_POOL_MIN
              value: "2"
            - name: PG_POOL_MAX
              value: "10"
            - name: THREAD_LOCK_TTL_SEC
              value: "45"
            - name: RESUME_SOFT_TIMEOUT_SEC
              value: "25"
```

算一笔简单的账：6 个副本 × 最大 10 条连接 = 60 条长连接，留给 Postgres `max_connections=200` 非常宽裕，同时单 Pod 8 并发与连接池留有 2 条余量给心跳和锁续期查询。

## 五、回调验签防重放与快速落库

### 5.1 五步校验保证入口零信任

公网暴露的 Webhook 端点天然是攻击面。任何没有做签名与时间窗校验的回调接口，都等于把状态机的方向盘交给了互联网。我们在 FastAPI 接收层严格执行五步校验：

1. **读取原始字节流**：用 `await request.body()` 拿原始 bytes 计算签名，严禁先 `json.loads()` 再重新序列化（键顺序和空格变化会导致验签失败）。
2. **时间戳窗口校验**：要求 `X-Webhook-Timestamp` 与本机 UTC 时间偏差在 **±300 秒**以内，挡住历史抓包重放。
3. **恒定时间 HMAC 比对**：用 `hmac.compare_digest` 防止时序侧信道攻击，同时支持双密钥滚动（主密钥 + 过渡密钥）。
4. **字段与载荷大小限制**：单次 body 限制不超过 256 KB，校验必需字段存在且 `event_type` 在白名单内。
5. **落库即返回 202**：依赖 `ON CONFLICT DO NOTHING` 实现幂等，重复事件同样返回 `202`（切勿返回 409 或 500，否则上游会继续疯狂重试）。

```python
import hashlib, hmac, time
from fastapi import APIRouter, Header, HTTPException, Request

router = APIRouter()

def verify_sig(raw: bytes, ts: str, sig: str, sec: str) -> bool:
    if abs(time.time() - int(ts)) > 300:
        return False
    exp = hmac.new(sec.encode(), f"{ts}.".encode() + raw, hashlib.sha256).hexdigest()
    return hmac.compare_digest(exp, sig)

@router.post("/webhooks/{p}", status_code=202)
async def ingest(p: str, req: Request, x_ts: str = Header(), x_sig: str = Header()):
    raw = await req.body()
    if len(raw) > 262144 or not verify_sig(raw, x_ts, x_sig, get_sec(p)):
        raise HTTPException(401, "bad sig")
    ok = await store_and_enqueue(normalize(p, raw))
    return {"accepted": True, "dup": not ok}
```

### 5.2 重复回调必须返回两零二

不少团队在数据库捕获唯一键冲突后习惯性抛 `409 Conflict` 或 `400 Bad Request`。这在面向人的前端接口里是对的，但在 Webhook 场景里往往是灾难。

上游 Webhook 投递器的逻辑极其简单：**只要没收到 2xx，我就认为你没处理好，隔一会儿再重推**。所以对于合法签名但已落库的重复事件，正确响应是 `202 Accepted` 并带上 `"duplicate": true` 供排障观察，让上游立刻停止重试。

### 5.3 密钥轮换不能引起业务中断

每季度轮换一次 Webhook 密钥是安全合规要求。为了避免“上游刚切新密钥、我们还是旧密钥”造成的几分钟全量 401，我们的 `get_secret` 实际上返回候选密钥列表 `[current_secret, previous_secret]`，验签时任一匹配即放行，并记录使用的是哪一代密钥以便确认旧密钥流量归零后下线。

## 六、异步续跑引擎与并发锁控制

### 6.1 分布式锁与状态机原子迁移

当两条不同回调（例如“审核通过”和“超时取消”）在 10 毫秒内同时到达同一个 `thread_id` 时，如果两个 Worker 并行调用 `graph.ainvoke(Command(resume=...))`，后写入的检查点会把前一个分支的状态悄悄覆盖掉。

所以我们用两层防线彻底消灭竞态：第一层是 Redis 按 `thread_id` 加分布式锁（配合 watchdog 自动续期或合理 TTL），第二层是数据库对工单执行条件更新 `UPDATE ... SET status='RESUMING' WHERE ticket_id=$1 AND status='WAITING'`，只有影响行数为 1 的 Worker 才有权唤醒图。

```python
from langgraph.types import Command

async def process_event(ev: dict, graph, rds, db):
    tid, tkt = ev["thread_id"], ev["ticket_id"]
    key = f"lg:lock:{tid}"
    tok = await acquire_lock(rds, key, ttl_sec=45)
    if not tok:
        raise RetryableBusyError(tid)
    try:
        if not await db.claim_ticket(tkt, ev["event_id"]):
            await db.mark_ignored(ev["event_id"], "not_waiting")
            return
        cfg = {"configurable": {"thread_id": tid}}
        await graph.ainvoke(Command(resume=ev["data"]), config=cfg)
        await db.mark_resumed(tkt, ev["event_id"])
    finally:
        await release_lock(rds, key, tok)
```

这段代码里有个极容易忽略的细节：`release_lock` 必须使用 Lua 脚本比对 `token` 再删除，绝不能直接 `redis.delete(lock_key)`。否则一旦某个 Worker GC 卡顿超过 45 秒、锁被别人抢走，旧 Worker 醒来会把别人的锁误删掉。

### 6.2 异常分类决定了重试还是进死信

续跑失败后不能无脑重试，我们把异常严格分成三类：

- **可重试瞬态异常**：拿到锁失败、Redis/PG 网络抖动、LLM 返回 429 或 503。直接回退队列并按指数退避重试，最多 5 次（1s、3s、10s、30s、120s）。
- **业务终态不匹配**：工单已是 `RESUMED`、`EXPIRED` 或 `CANCELLED`。标记为 `IGNORED` 并记录原因，绝不重试。
- **不可重试代码/数据异常**：Schema 反序列化失败、图节点抛出 `KeyError` 或 `ValueError`。立刻打入死信队列 `DEAD` 并触发飞书告警，等待修复代码后人工批量重放。

### 6.3 写一段压测脚本验证幂等与乱序

每次改完续跑逻辑，上线前我们都会在预发环境跑一遍重放脚本：同时往网关发 5 个相同 `event_id`、1 个过期时间戳、以及 1 个乱序旧阶段事件，确认数据库里只有 1 次有效状态迁移。

```bash
#!/usr/bin/env bash
set -euo pipefail
URL="https://staging.internal/webhooks/kyc_a"
TS="$(date +%s)"
BODY='{"event_id":"evt_01","ticket_id":"tkt_01","verdict":"PASS"}'
sign(){ printf '%s.%s' "$1" "$BODY" | openssl dgst -sha256 -hmac "$WH_SECRET" -hex | awk '{print $2}'; }
SIG="$(sign "$TS")"

# 并发 5 次重复事件，期望全部 202 且仅执行一次
seq 1 5 | xargs -I{} -P5 curl -sS -o /dev/null -w "%{http_code}\n" \
  -X POST "$URL" -H "X-Webhook-Timestamp: $TS" -H "X-Webhook-Signature: $SIG" -d "$BODY"

# 过期 10 分钟时间戳应返回 401
OLD="$((TS - 600))"
curl -sS -o /dev/null -w "exp=%{http_code}\n" -X POST "$URL" \
  -H "X-Webhook-Timestamp: $OLD" -H "X-Webhook-Signature: $(sign "$OLD")" -d "$BODY"
```

用这个 15 行脚本就能在 CI/预发阶段把签名绕过、重放窗口失效和并发双跑三个最危险的问题当场揪出来。

## 七、超时兜底乱序缓冲与可观测

### 7.1 六类异常场景的处理矩阵

真实世界里的上游回调从来不是教科书里的顺序到达。下面这张表总结了我们生产环境里长期运行的异常处置矩阵。

| 异常场景 | 典型诱因 | 系统行为 | 告警级别 |
| --- | --- | --- | --- |
| 重复回调 | 上游超时重试或网路抖动 | 唯一键拦截，返回 202 并标 duplicate | 不告警（仅统计率） |
| 先到后发（抢跑） | 上游比我们事务提交快 50ms | 工单未落盘时延迟 2s 重试，最多 3 次 | 仅连续 3 次未找到告警 |
| 乱序旧回调 | 重试延迟送到已推进阶段 | 核对 `ticket_id` 与 `step_seq` 后忽略 | P3 信息日志 |
| 验签失败 | 密钥轮换失误或恶意探测 | 返回 401，不入队，记录来源 IP | 5 分钟超 20 次触发 P2 |
| 挂起永不回调 | 人工审批忘记点或上游丢单 | 定时扫描 `expire_at`，主动唤醒超时分支 | 按业务 SLA 升级 P1 |
| Worker 续跑崩溃 | OOM、代码 bug、上游 500 | 重试满 5 次入 `DEAD`，保留现场载荷 | 立即 P1 告警 |

这张表里最容易被忽略的是第二行：**抢跑（Webhook 比发起方事务先回来）**。我们上线第一周就撞到了：调完上游 KYC 接口后上游在 **18ms** 内就发回了同步结果回调，而我们本地写 `workflow_wait_tickets` 的事务还没 commit，导致回调查不到工单误丢。解决办法很简单——若 `ticket_id` 暂未查到，不要立刻判死，先延迟 2 秒重投队列，3 次仍找不到再转人工排查。

### 7.2 定时扫描实现超时自动唤醒

外部回调永远有“石沉大海”的可能。因此每个 `WAITING` 工单都必须有明确的 `expire_at`。我们用独立定时任务每 30 秒扫一批过期工单，向同一条 Redis Stream 投递一个系统合成事件 `event_type: "ticket.timeout"`。

复用同一套续跑管道非常干净：超时分支走的和正常回调完全是同一把 `thread_id` 锁和同一套 `claim_ticket` 原子抢占。即便“用户最后一秒点通过”和“超时定时器触发”同时发生，也只有一个会赢，绝对不会两边同时跑。

### 7.3 排障时的状态对照速查

值班同学半夜接到告警时，最需要的不是翻几百行代码，而是一张一眼看清该怎么动作的状态处置速查单。

```text
[症状] 工单长期停在 WAITING 且超过 SLA
  -> 查 webhook_events 是否有该 ticket_id 记录
     - 无记录: 上游未发出或被网关 401 拦下 -> 查网关 401 日志与密钥版本
     - 状态 PENDING 堆积: Worker 消费慢或被锁阻塞 -> 查 Redis 锁与副本数
     - 状态 IGNORED: 看 ignored_reason -> 核对 step_seq 是否已被旧事件抢占
     - 状态 DEAD: 查异常栈 -> 修复后改回 PENDING 触发受控重放

[症状] 同一笔业务出现两次下游副作用
  -> 核查 interrupt() 前是否残留未幂等化的外部写入
  -> 核查 claim_ticket 条件更新与 Redis 锁 token Lua 释放是否生效
```

### 7.4 核心生产参数与阈值建议

下面这组数值是我们从 18 万/日流量调优半年后沉淀出来的稳态基线，新项目可以直接照抄起步，再按自身业务延迟微调。

| 参数名 | 推荐起步值 | 调优依据 | 设错的典型后果 |
| --- | --- | --- | --- |
| Webhook 验签时间窗 | `±300s` | 兼容轻度时钟漂移 | 过严误杀合法请求，过宽削弱防重放 |
| 网关接收超时 SLA | `≤150ms` | 远低于上游 3～5s 超时 | 触发上游重试风暴 |
| 抢跑缓冲重投延迟 | `2s × 3 次` | 覆盖事务提交与主从延迟 | 误丢极速同步回调 |
| `thread_id` 锁 TTL | `45s`（带续期） | 略大于单节点 P99 耗时 | 锁过短引发并发重入覆盖 |
| 单事件最大重试次数 | `5 次` 指数退避 | 过滤瞬态抖动而不堵队列 | 毒丸事件反复占满 Worker |
| 热检查点保留周期 | `14 天` | 平衡回溯需求与存储膨胀 | 半年后 Postgres 查询陡降 |

## 八、六个高频坑与上线前检查清单

### 8.1 上线后踩过的六个高频坑

这六个坑每一个都让我们在测试或生产环境付过真金白银的学费，列出来希望能帮你省下几周排查时间。

1. **在 `interrupt()` 同节点前写非幂等副作用**：续跑时 LangGraph 会重跑节点开头代码，导致短信/扣款/发单重复执行；务必拆成“提交节点”和“纯挂起节点”。
2. **先解析 JSON 再验 HMAC 签名**：键序、浮点精度和空格变化会让签名比对全量失败，必须基于 `await request.body()` 原始字节算哈希。
3. **重复事件返回 409 或 500**：上游投递器把非 2xx 当失败持续重推，把本已正常的抖动放大成流量雪崩；合法重复必须返回 202。
4. **Redis 锁释放不校验持有者 Token**：Worker 停顿超 TTL 后误删新持有者的锁，造成同线程双跑；必须用 Lua `GET+DEL` 原子脚本释放。
5. **忘记处理上游“抢跑”回调**：第三方秒回时本地工单事务尚未提交，查不到直接丢弃导致流程永久卡死；必须做 2s 延迟重投。
6. **把 `thread_id` 当成唯一回调键**：多阶段等待场景下旧重试回调会误唤醒新阶段；必须绑定独立 `ticket_id` 和 `step_seq` 并在恢复前校验。

### 8.2 上线前逐项核对清单

把这套架构推上生产前，我们要求每次版本评审都逐条勾选以下检查项，任意一条未闭环都不放行。

| 序号 | 检查领域 | 核对内容 | 验收标准 |
| --- | --- | --- | --- |
| 1 | 节点幂等 | `interrupt()` 前是否有外部写入副作用 | 已拆分为独立前置节点且带 `idem_key` |
| 2 | 入口安全 | HMAC 验签、时间窗、包大小限制与双密钥轮换 | 伪造/过期/超大包均返回 401/413 |
| 3 | 响应语义 | Webhook 入口 SLA 与重复事件状态码 | P99 < 150ms，重复合法事件返回 202 |
| 4 | 状态约束 | `workflow_wait_tickets` 激活工单唯一索引 | 并发插入同阶段工单不会产生双记录 |
| 5 | 并发控制 | Redis 锁 TTL + Lua token 释放 + 条件 UPDATE | 压测 5 并发同事件仅 1 次图恢复 |
| 6 | 乱序抢跑 | 查无工单时的延迟重投与 `step_seq` 校验 | 模拟提前 50ms 回调可正常续跑 |
| 7 | 超时兜底 | 扫描 `expire_at` 合成超时事件走同锁通道 | 与正常回调并发到达时不双跑 |
| 8 | 死信重放 | 异常分三级处理并支持后台安全重放 | 死信堆积 1 分钟内触达值班告警 |
| 9 | 可观测性 | `trace_id` 贯穿发起、回调与续跑全链路 | 任一工单可 30 秒内查清卡在哪一步 |
| 10 | 数据治理 | 检查点与事件载荷冷热分区清理任务已挂载 | 预估 90 天存储增速可控且不阻塞真空 |

这套架构让 Agent 具备企业级韧性：允许上游抖动、允许随时发版、允许人工审批等上三天，回来依旧精准落在断点。把 LangGraph 推向生产时，不妨先拆分接收层并建好这两张表。
