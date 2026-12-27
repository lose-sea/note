# LangGraph 人工介入恢复实战：Interrupt 负载设计与超时补偿

> 去年双十一前一次灰度发布里，我们的采购退款 Agent 有 137 条审批线程在 `interrupt()` 处静默挂死了 48 小时。上游网关重试回调还导致 4 笔订单重复退款，单条 Checkpoint 膨胀到 28MB，PostgreSQL 的 Autovacuum 直接滞后了 40 分钟。

那次事故之后，我把整套 LangGraph 人工介入（Human-in-the-Loop）链路重写了一遍。核心结论只有一句话：暂停本身不难，难的是跨小时甚至跨天的状态冻结、精简负载、幂等恢复和超时补偿。

本文将围绕真实生产经验，拆解我们如何用一套可演进的协议与状态机，把审批恢复成功率从 91.4% 提到 99.95%，同时把单条 Checkpoint 体积压到 40KB 以内。

## 一、为什么审批流总卡在半路

很多团队刚用 LangGraph 接入人工审批时，跑通本地 Demo 只需 30 分钟。一旦上线面对真实流量，故障却总是集中在“暂停之后、恢复之前”的空白窗口里。

这并不是框架能力不足，而是工程假设与生产现实错位。内存演示默认审批会在十秒内完成，进程不会重启，网络也不会抖动。

### 1.1 三个真实故障现场

第一个现场是**节点重放触发重复扣款**。研发把“扣款预留”和 `interrupt()` 写进了同一个节点函数，审批通过恢复执行时节点从头跑了一遍，同一张单子被预留了两次额度。

第二个现场是**无约束负载撑爆检查点**。有人为了省去前端二次查询，直接把 16MB 的 PDF OCR 原文塞进 `interrupt(payload)`。高峰期 800 条并发审批瞬间打满数据库连接池，写入 P99 飙到 4.8 秒。

第三个现场是**无超时闭环形成僵尸线程**。审批人出差或群消息折叠后，线程永远停在 `interrupted` 状态。库存锁和预算额度被死死占住，直到客服手工捞库才发现积压了三天。

### 1.2 阻塞点与恢复模型

要把审批流改造成生产可用，必须先建立统一的状态边界。图执行引擎只负责**推进与冻结**，外部业务表负责**待办索引、幂等锁与超时调度**。

下面这张时序图展示了改造后的完整闭环，所有关键交界点都显式落盘，不依赖任何进程内存状态。

```mermaid
sequenceDiagram
    participant U as 业务请求方
    participant G as LangGraph 引擎
    participant DB as Postgres 业务表/检查点
    participant H as 审批前端/IM
    participant S as 超时扫描器
    U->>G: 提交申请(thread_id)
    G->>DB: 写入冻结 Checkpoint 与工单
    G-->>H: 推送精简 Interrupt 负载
    alt 按时审批
        H->>DB: CAS 锁抢占(idempotency_key)
        H->>G: Command(resume=decision)
    else 超时升级/到期
        S->>DB: SKIP LOCKED 扫描到期工单
        S->>G: Command(resume=timeout_action)
    end
    G->>DB: 推进下游节点并归档状态
```

可以看到，审批人不再直接穿透调用工作流内存实例。任何恢复信号都先过一层可审计、可去重的状态闸门，再通过 `thread_id` 唤醒对应的 Checkpoint。

| 风险维度 | 早期直连方案 | 改造后工单化方案 | 线上实测变化 |
| --- | --- | --- | --- |
| 恢复并发控制 | 无锁，依赖前端按钮置灰 | 数据库唯一键加行级 CAS | 重复回调拦截率 100% |
| 单次中断负载 | 直接透传完整上下文 | 精简摘要加外部引用指针 | Checkpoint 均值 12MB 降至 34KB |
| 审批人无响应 | 线程永久挂起无感知 | 三级超时升级与自动补偿 | 僵尸线程清零，平均耗时降 62% |
| 服务发版重启 | 内存态丢失导致 500 | 持久化 Saver 加协议版本 | 发版期间恢复成功率 99.96% |

把图引擎的“计算状态”和业务表的“待办状态”解耦后，排查问题也简单得多。运营看工单表就能定位卡在哪一环，不用去解析二进制序列化后的检查点Blob。

## 二、断点恢复与节点重放机制

理解 LangGraph 的恢复本质，是写出无副作用节点的前提。如果只把 `interrupt()` 当成一个普通的异步等待函数来看，上线后一定会踩中重放陷阱。

### 2.1 重放副作用的边界

在 LangGraph 内部，当节点执行到 `interrupt(payload)` 时，运行时会抛出控制流信号并挂起当前图状态，同时把已完成节点的输出持久化到 Checkpointer。

等到外部调用 `graph.invoke(Command(resume=val), config)` 恢复执行时，引擎**并不会从 `interrupt()` 的下一行继续**，而是**从该节点函数的第一行重新执行**。

当代码再次运行到同一个 `interrupt()` 位置时，框架从状态里取出 `val` 作为返回值返回，节点才继续往下走。这个机制有两个直接工程后果。

第一，**禁止在 `interrupt()` 之前放置任何不可逆副作用**。比如调用支付接口、发送短信通知、递增流水号，甚至生成每次不同的 `uuid4()`，都会在恢复时再执行一遍。

第二，**同一节点内多个 `interrupt()` 依赖调用顺序匹配**。如果节点前半段有随时间或外部数据变化的 `if/else` 分支，导致恢复时少调用或多调用了一次中断，返回值就会彻底错位。

```python
from langgraph.types import interrupt

def approve_refund_node(state: dict) -> dict:
    # 纯内存摘要组装，严禁写库或扣款
    req = {
        "schema_ver": "1.2",
        "ticket_id": state["ticket_id"],
        "amount_fen": state["amount_fen"],
        "evidence_ref": state["ocr_oss_key"],
    }
    decision = interrupt(req)
    return {
        "approved": decision["action"] == "approve",
        "reviewer": decision["operator_id"],
    }
```

我们的规范是把“准备审批材料”“等待人工拍板”“执行资金动作”拆成三个独立节点。哪怕审批节点被重放十次，它也只是一段可预测的纯函数。

此外，节点代码里**绝不能用宽泛的 `except Exception:` 吞掉异常**。如果外部 SDK 调用和 `interrupt()` 混在同一个 `try` 块里，控制流异常被捕获后会直接把中断吃掉，导致图继续错误往下跑。

### 2.2 静态与动态中断选型

LangGraph 提供了编译期静态断点（`interrupt_before` / `interrupt_after`）和节点内动态中断（`interrupt()`）两种模式。很多人混用之后，调试和灰度成本直线上升。

静态断点适合**固定流程节点**的统一拦截，例如“任何高风险 SQL 节点执行前一律停下来”。它的优点是节点代码干净，缺点是无法按金额、租户或置信度灵活决定是否拦截。

动态中断 `interrupt()` 则适合**条件触发型审批**。比如退款金额超过 500 元才触发人工介入，小额请求直接毫秒级放行，不需要多余的暂停恢复开销。

| 选型维度 | 静态断点 `interrupt_before` | 动态中断 `interrupt()` | 我们的生产建议 |
| --- | --- | --- | --- |
| 触发灵活性 | 每次经过该节点必停 | 可按金额/风险分动态判断 | 业务审批优先用动态中断 |
| 负载传递能力 | 需外部自行读取整份 State | 可显式构造精简 JSON 负载 | 动态中断更易控体积 |
| 返回值语义 | 通常靠 `update_state` 改写 | 直接以函数返回值接收 | 动态中断代码更易读 |
| 节点重放风险 | 恢复时从目标节点入口开始 | 恢复时从当前节点入口开始 | 均须把副作用后置到独立节点 |
| 适用场景 | 运维调试、全局硬卡点 | 分级审批、信息补全、二次确认 | 生产核心链路统一规范动态中断 |

我们现在只保留 `interrupt_before` 用于预发环境排障。所有线上业务审批、用户澄清和多级签核，全部统一走动态 `interrupt()` 加版本化负载协议。

## 三、精简负载与版本化协议设计

线上审批流往往要跑好几个月，期间前端卡片迭代、风控字段增减都在持续发生。如果没有严格的负载契约，一次普通发版就能让半个月前的挂起线程全部反序列化失败。

### 3.1 负载字段白名单约束

设计 `interrupt(payload)` 时，我给自己立了一条硬规矩：**负载里只放审批人做决策必需的最小信息集**，其余一律留给外部存储按需拉取。

在采购退款场景里，真正影响审批人点“同意”还是“驳回”的字段不超过 12 个：工单号、申请类型、金额（整型分）、收款方脱敏摘要、风险等级、命中的规则标签、过期时间、允许的动作枚举、以及详情页外链。

把完整对话历史、LLM 思维链原文、几十KB的工具返回结果都塞进负载，不仅浪费检查点存储，还会把内部调试信息意外暴露给审批前端，带来合规风险。

下面是一份我们线上的标准中断负载样例，序列化后仅 460 字节左右。

```json
{
  "schema_version": "1.2",
  "interrupt_type": "refund_approval",
  "action_id": "act_20261201_98f2",
  "thread_id": "thr_ord_8841290",
  "amount_fen": 128500,
  "risk_level": "HIGH",
  "summary": "订单8841290命中7天内二次退款规则",
  "allowed_actions": ["approve", "reject"],
  "evidence_ref": "oss://audit/202612/8841290.json",
  "expires_at": "2026-12-02T10:30:00Z"
}
```

注意金额一律用**整型分**而不是浮点数，时间一律用 **UTC ISO-8601** 格式。跨时区团队协作时，省略 `Z` 后缀的本地时间很容易把 4 小时超时算成 12 小时。

### 3.2 结构校验与协议演进

前端展示卡片和后端超时补偿器都依赖这套结构，所以我们在节点入口加了一层强校验。只要负载超出 4KB 或缺关键字段，在挂起之前就立即失败告警，不让脏数据进库。

```python
import json
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, Field

class ApprovalPayload(BaseModel):
    schema_version: str = "1.2"
    interrupt_type: Literal["refund_approval", "po_approval"]
    action_id: str
    amount_fen: int = Field(gt=0)
    risk_level: Literal["LOW", "MEDIUM", "HIGH"]
    summary: str = Field(max_length=200)
    allowed_actions: list[str]
    evidence_ref: str
    expires_at: datetime

def build_safe_payload(data: dict) -> dict:
    raw = ApprovalPayload(**data).model_dump(mode="json")
    assert len(json.dumps(raw, ensure_ascii=False)) <= 4096
    return raw
```

版本演进坚持两条纪律：**只增不删、新增字段必带默认值**。若必须做破坏性变更，直接新建 `2.0` 处理器并保留 `1.x` 路由，等老工单超过最长审批 TTL 加 7 天缓冲后清零再下线旧代码。

### 3.3 大字段外置与引用策略

Workflow 只把摘要 SHA-256 与 `evidence_ref` 放进负载，审批页按权限签发 15 分钟临时预览链接。改造后日均 3 万条审批的检查点增量从 18GB/天降到 45MB/天，主从同步延迟从 1.2 秒回到 15 毫秒内。

## 四、幂等恢复与并发锁控制方案

如果说负载设计解决的是“存得稳”，那幂等恢复解决的就是“醒得准”。线上环境里，飞书/钉钉卡片回调重推、用户手抖连点两次按钮、超时扫描器与人工审批擦肩而过，这三件事每天都会发生。

### 4.1 防重复提交与请求键

我们的第一道防线是**业务工单表**，而不是在内存里加 `threading.Lock`。工作流部署在多副本 K8s 集群上，进程内锁连跨 Pod 重试都拦不住。

下面这张 PostgreSQL 表专门管理所有处于人工介入期的挂起工单，核心是唯一索引和到期部分索引。

```sql
CREATE TABLE lg_interrupt_tickets (
  id              BIGSERIAL PRIMARY KEY,
  thread_id       VARCHAR(64) NOT NULL,
  interrupt_id    VARCHAR(64) NOT NULL,
  schema_version  VARCHAR(16) NOT NULL,
  status          VARCHAR(24) NOT NULL,
  idempotency_key VARCHAR(96) UNIQUE,
  decision_json   JSONB,
  retry_count     INT NOT NULL DEFAULT 0,
  expires_at      TIMESTAMPTZ NOT NULL,
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (thread_id, interrupt_id)
);

CREATE INDEX idx_lg_tickets_due
  ON lg_interrupt_tickets (expires_at)
  WHERE status = 'PENDING';
```

这里有三个小细节非常省心。第一，`UNIQUE (thread_id, interrupt_id)` 防止节点重放时插入两张重复待办卡。

第二，`idempotency_key` 由调用方按 `ticket_id:action:operator_id` 生成，哪怕 IM 网关网络超时重发三次回调，第二次直接命中唯一冲突并返回已受理。

第三，部分索引 `WHERE status = 'PENDING'` 让表哪怕积累到几百万历史行，超时扫描器每次查到期工单依然走极小的活跃索引，耗时稳定在 3 毫秒内。

### 4.2 审批结果写回事务

有了表结构还不够，恢复调用的顺序也很讲究。正确的顺序是：**先 CAS 抢占状态为 `RESUMING`，释放数据库事务，再去调用 `graph.invoke(Command(resume=...))`，最后更新为 `RESOLVED`**。

千万不要把漫长的 `graph.invoke()` 包在数据库长事务里。一旦下游节点要调用 LLM 或第三方接口耗时 15 秒，长事务会迅速耗光连接池，还容易触发死锁。

```python
from langgraph.types import Command

SQL_CLAIM = (
    "UPDATE lg_interrupt_tickets SET status='RESUMING', "
    "idempotency_key=%s, decision_json=%s, updated_at=NOW() "
    "WHERE thread_id=%s AND status='PENDING' RETURNING interrupt_id"
)

def handle_resume(conn, graph, tid: str, key: str, dec: dict):
    with conn.transaction():
        row = conn.execute(SQL_CLAIM, (key, json.dumps(dec), tid)).fetchone()
    if not row:
        return {"code": "ALREADY_HANDLED"}
    try:
        out = graph.invoke(Command(resume=dec), {"configurable": {"thread_id": tid}})
        mark_resolved(conn, tid)
        return {"code": "OK", "state": out.get("final_status")}
    except Exception as exc:
        mark_failed_for_retry(conn, tid, str(exc)[:120])
        raise
```

如果 `graph.invoke` 在执行过程中因为网络抖动或 Pod 被驱逐而中断，状态会停留在 `RESUMING`。我们额外配了一个租约超时（默认 5 分钟）：凡是 `status='RESUMING'` 且 `updated_at < NOW() - INTERVAL '5 minutes'` 的工单，会被补偿巡检重置为 `PENDING` 或转入人工排查队列。

这一步配合下游业务接口的幂等键，就能达成端到端的 **Exactly-Once 业务语义**。即使恢复动作被重试，资金和订单状态也不会重复变动。

## 五、超时升级与自动补偿状态机

只解决“人点了按钮怎么办”是不够的。真实办公场景里，大约有 12%～18% 的审批不会在预期窗口内被处理，如果缺乏分级超时与自动补偿，系统很快就会被陈旧挂起态拖垮。

### 5.1 分级超时与动作矩阵

我们把超时拆成三个阶段，而不是一刀切地到期强杀。不同风险等级的审批，超时策略也完全不同。

下面这份 YAML 配置直接挂载在配置中心，支持不重启服务调整提醒节奏。

```yaml
policies:
  refund_approval:
    reminders:
      - {after_minutes: 30, channel: im_ping, target: assignee}
      - {after_minutes: 240, channel: im_urgent, target: manager_backup}
    expire_after_minutes: 1440
    on_timeout:
      low_risk: auto_approve_with_audit
      high_risk: auto_reject_and_compensate
    jitter_seconds: 120
    max_retry: 3
  po_approval:
    expire_after_minutes: 4320
    on_timeout: {default: escalate_to_vp_queue}
```

配置里专门加了 `jitter_seconds: 120`，用来打散集中提交的审批（例如整点批处理生成的 500 笔申请）在同一秒触发提醒和恢复，避免打爆下游通知渠道。

低风险小额退款超时可以自动放行并记审计日志，但高风险大额退款**一律默认安全拒绝（Fail-Safe）并触发补偿**。这个原则必须在上线前和风控、财务白纸黑字确认清楚。

| 阶段 | 触发时间点 | 执行动作 | 对工作流状态影响 | 失败处理 |
| --- | --- | --- | --- | --- |
| T1 温和提醒 | 挂起后 30 分钟 | 原审批人私信重推卡片 | 保持 `PENDING` 不变 | 退避重试 2 次 |
| T2 升级代办 | 挂起后 4 小时 | 抄送备岗主管并开放转签 | 更新 `escalate_level=1` | 记录告警事件 |
| T3 硬超时 | 挂起后 24/72 小时 | 按风险级别注入 `timeout` 决策 | 进入 `RESUMING` 后终态 | 转入死信人工队列 |
| T4 租约回收 | `RESUMING` 超 5 分钟 | 核对下游幂等结果并回滚状态 | 回到 `PENDING` 或 `FAILED` | 钉钉电话告警值班 |

把这套分级矩阵跑起来后，超过 80% 的拖延单在 T1/T2 阶段就被消化掉了，真正走到 T3 自动补偿的比例降到了 2.3%。

### 5.2 扫描任务与死信回捞

超时扫描器是一个独立部署的无状态 Worker，每 30 秒轮询一次到期记录。多副本部署时，关键在于使用 PostgreSQL 的 `FOR UPDATE SKIP LOCKED`，让多个副本自然分片、互不阻塞。

```python
def fetch_and_expire_batch(conn, graph, limit: int = 20):
    with conn.transaction():
        rows = conn.execute(
            """SELECT thread_id, interrupt_id FROM lg_interrupt_tickets
               WHERE status='PENDING' AND expires_at <= NOW()
               ORDER BY expires_at LIMIT %s FOR UPDATE SKIP LOCKED""",
            (limit,),
        ).fetchall()
        ids = [r[0] for r in rows]
        if ids:
            conn.execute(
                "UPDATE lg_interrupt_tickets SET status='RESUMING', updated_at=NOW() WHERE thread_id=ANY(%s)",
                (ids,),
            )
    for tid, iid in rows:
        resume_with_timeout(conn, graph, tid, iid)
```

这里要特别留意批次大小。我们把单批控制在 **20 条**，单轮扫描总预算不超过 25 秒。如果积压突然暴增到几千条，靠增加 Worker 副本横向扩并发，而不是把单个循环写得越来越长。

连续失败达到 `max_retry`（3 次）的工单会被标为 `FAILED`，同时带上完整的 `thread_id` 和最后一次堆栈摘要落入死信视图。值班研发修复依赖故障后，可以直接按单号批量重放回捞。

### 5.3 补偿动作的逆序执行

高风险工单超时拒绝时，光把工作流推进到 `END` 还不够，必须把冻结的前置资源一一释放。例如申请前锁定了优惠券、预占了库存、挂起了预算冻结单。

我们采用 **Saga 逆序补偿模式**：正向节点每成功锁定一项资源，就往 State 的 `compensations` 列表追加一个轻量记录（资源类型 + 业务单号，绝不存对象）。一旦收到 `reject` 或 `timeout` 决策，补偿节点倒序遍历列表并调用对应的幂等释放接口。

这样即使审批走到三级联签才在最后一步超时，前面两级锁定的资源也能按逆序干净收回，不会留下孤儿冻结单。

## 六、生产部署监控与告警阈值

没有观测的人工介入链路就像黑盒。最可怕的不是报错，而是工单安静地躺在表里没人点、也没人知道。

### 6.1 核心观测指标口径

我们围绕“挂起量、推进速度、超时率、存储健康”四个维度配置了 Prometheus 指标，并设定了清晰的告警阈值。

| 指标名称 | 计算口径 | 预警阈值 | 紧急阈值 | 排查方向 |
| --- | --- | --- | --- | --- |
| `lg_pending_tickets` | `status=PENDING` 总数 | > 300 | > 1000 | 下游审批积压或通知挂掉 |
| `lg_ticket_age_p95` | 活跃工单已挂起时长 P95 | > 6h | > 18h | 审批路由配错或主管离职 |
| `lg_resume_error_rate` | 近 5 分钟恢复失败占比 | > 1% | > 5% | Checkpointer 故障或协议错配 |
| `lg_resuming_stuck` | `RESUMING` 超 5 分钟条数 | > 3 | > 10 | Worker OOM 或下游接口挂死 |
| `lg_checkpoint_bytes_p99` | 单条检查点序列化大小 | > 128KB | > 512KB | 有人往 State 塞大文本 |
| `lg_timeout_ratio` | 日终超时结束工单占比 | > 8% | > 20% | 业务 SLA 失衡或渠道触达失败 |

上线后日常排障时，下面几条 Shell 命令能在一分钟内完成现场快检和幂等验证。

```bash
# 查看卡在 RESUMING 超 5 分钟的僵尸工单
psql "$PG_DSN" -c "SELECT thread_id, retry_count FROM lg_interrupt_tickets
  WHERE status='RESUMING' AND updated_at < NOW() - INTERVAL '5 minutes' LIMIT 20;"

# 并发重放同一幂等键验证拦截效果
for i in 1 2; do
  curl -sS -X POST "https://agent.internal/api/v1/resume" \
    -d '{"thread_id":"thr_01","idem_key":"k_01","decision":{"action":"reject"}}' &
done; wait
```

这条双发验证脚本也被我们塞进了每次预发冒烟测试里。只要并发两次有一次没返回 `ALREADY_HANDLED` 或 `OK`，发布流水线直接阻断。

### 6.2 压测与灰度验收结果

我们模拟 2,000 条并发审批混跑（含 15% 重复回调、10% 超时触发），期间强杀两次 Worker Pod，验收结果如下：

```text
LoadTest Summary (2000 threads, 2 Pod kills)
interrupt_persist_p99 : 42 ms   (before: 4,820 ms)
checkpoint_avg_size   : 34 KB   (before: 12.6 MB)
duplicate_executions  : 0 / 300 retries
timeout_auto_resolved : 200 / 200 (+90s SLA)
pod_kill_recovery     : 100% resumed after reclaim
final_success_rate    : 99.95% (1 bad mock)
```

压测后数据库 CPU 峰值从 82% 降到 19%，滚动发版期间业务方基本无感。

## 七、六个高频坑与根因定位指南

为了方便团队新人避雷，我把过去一年踩过最疼的六个坑整理成下面这张排查表。几乎每一次线上复盘，都能在这六条里对上号。

| 序号 | 线上故障现象 | 真实根因 | 根治手段 |
| --- | --- | --- | --- |
| 1 | 恢复后扣款或发邮件执行了两次 | 副作用写在 `interrupt()` 之前的同一节点内 | 把副作用拆到中断后的独立节点，重放区保持纯函数 |
| 2 | 审批人点同意，节点却收到上一步参数 | 同节点多个 `interrupt()` 前有动态 `if` 改变调用顺序 | 单节点最多保留一个中断，或把分支逻辑前置拆节点 |
| 3 | `interrupt()` 调用没暂停直接往下跑 | 外部 `try/except Exception` 吞掉了控制流异常 | 缩小 `try` 范围，严禁包裹 `interrupt()` 调用语句 |
| 4 | 发版后老工单恢复报 `ValidationError` | 直接删除或重命名了负载字段，未做向后兼容 | 引入 `schema_version`，新增字段给默认值，旧版保留一个 TTL 周期 |
| 5 | PostgreSQL 表膨胀且查询变慢 | 将对话原文、OCR 全文塞进 State 与中断负载 | 制定 4KB 负载红线，大字段外置 OSS 只传 SHA 与引用键 |
| 6 | 高并发时同一工单被人工和超时同时推进 | 缺少原子状态锁，读到 `PENDING` 后直接调图引擎 | 恢复前必须走 DB `UPDATE ... WHERE status='PENDING'` 的 CAS 抢占 |

踩坑之后我最大的体会是：**别指望框架帮你兜住所有分布式边界**。LangGraph 负责把图暂停得足够优雅，但锁、幂等、大字段隔离和超时补偿，必须由工程侧自己搭扎实。

## 八、上线前检查清单与演练项

在任何带人工介入的 Agent 上线前，我们都会逐项核对下面这张检查表。全绿才允许放开真实用户流量。

| 检查项 | 验收标准 | 验证方式 | 责任人 |
| --- | --- | --- | --- |
| 中断节点纯函数化 | `interrupt()` 前无写库、扣款、随机 ID | 代码评审 + 单测二次重放断言 | 后端研发 |
| 负载体积与协议版本 | 序列化 ≤ 4KB，含 `schema_version` 与 UTC TTL | Pydantic 校验单测 | 后端研发 |
| 大字段外置隔离 | 附件/原文存对象存储，鉴权签发短链 | 抽样查 `checkpoints` 表大小 | 平台架构 |
| 异常捕获隔离 | 无包裹 `interrupt()` 的宽泛 `except` | 静态规则扫描 / AST 检查 | 后端研发 |
| 幂等与 CAS 抢占 | 并发重放 10 次回调仅推进 1 次 | 预发并发 curl 压测脚本 | 测试/QA |
| 分级超时与 Fail-Safe | 高风险超时默认拒绝并执行逆序补偿 | 时钟拨快演练 T1/T2/T3 全链路 | 风控+研发 |
| Pod 强杀恢复演练 | 强杀后 5 分钟租约回收自动续跑 | 预发混沌注入测试 | SRE |
| 监控与死信告警 | 6 大指标看板就绪，死信超阈值响铃 | 手动造 1 条脏单触发告警 | SRE |

这套方案稳定运行四个多月后，再没因审批卡死或重复退款触发凌晨告警。落地时建议先从**精简负载协议**和 **DB 状态闸门**两步切入，收益最快。
