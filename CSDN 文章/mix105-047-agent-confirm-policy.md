# Agent 高危操作二次确认实战：风险分级、审批单与审计留痕

> 去年双十一前夜，值班 Agent 接到“清理过期测试数据”指令，把一条带子查询的 DELETE 发进了共享库，8 秒后 3 万条订单快照消失。
> 复盘发现，触发点不是模型幻觉，而是工具层缺少分级拦截、参数绑定审批和可追溯留痕。
> 下面我用一线落地的分层架构、阈值参数和排障细节，拆解如何把二次确认做成可上线的安全边界。

## 一、从一次误删生产库说起

那次事故的起因非常朴素。团队给运维 Agent 挂了数据库只读查询和写操作两个 MCP 工具，提示词里写着“修改与删除前请人工确认”，上线两周一直相安无事。

问题出在第四周：新同事把只读账号临时借给了 Agent 沙箱，模型在一次多步排查里跳过了口头询问，直接执行了级联清理 SQL。

等告警群弹出慢日志和 binlog 丢失提示，事务已经提交。事后看，这不是偶发失误，而是输入非确定性系统里迟早会发生的概率事件。

### 1.1 事故现场与根因拆解

我调出完整调用链后发现三个断点。第一，工具层没有任何风险标签，读写权限混在同一个网关里，只靠系统提示词约束模型。

第二，即使模型发起请求，也没有审批单载体，所谓的“人工确认”只是聊天框里一句“是否继续”，无法绑定真实参数。

第三，日志只打印了工具名和耗时，没记录完整 SQL、操作人、审批人和参数摘要，事后取证只能靠聊天记录手工拼凑。

这三条缺口叠加，最终把本来应该拦住风险的“建议复核”变成了“无法拦住”。

### 1.2 为什么纯提示词不够用

不少团队一开始把安全校验全压在 System Prompt 里，比如写“禁止执行 DROP、DELETE 和清库命令”，再配两轮反问模板。

短平快演示阶段确实有效，但线上请求一多，LLM 很容易受长上下文、工具返回片段或用户诱导影响而漂移。

只要下一条工具调用不在你的示例分支里，或者模型学会了改写大小写、拼接注释绕过关键词，提示词防线就会失守。

真正可靠的方案必须放在模型外部，也就是在工具执行的必经路径上做确定性拦截，让模型根本无法“绕路签字”。

## 二、风险分级模型与动作映射

把二次确认做成工程能力，第一步不是画审批流，而是给每个工具动作定级。等级太粗，安全形同虚设；等级太细，审批单会把正常工作流堵死。

我们在三个真实业务（工单自动化、数据巡检、发布助手）上迭代两版后，把动作统一压到 L0 至 L3 四档，并在工具注册表里强制声明默认档位。

### 2.1 四档风险与判定维度

L0 是纯读或本地计算，比如查询日志片段、计算指标环比，不触发外部副作用；L1 是可回滚的轻量写操作，比如创建草稿、追加备注、提交非主线变更。

L2 涉及生产配置、单条数据更新或中等规模变更，需要显式交互确认；L3 面向不可逆或大范围破坏性操作，必须走异步双人审批并留存工单编号。

判断维度不只看动词，还看数据范围：同样的 UPDATE，带唯一主键且影响行数小于 50 判 L2，全表更新或缺少 WHERE 直接升 L3。

我们把这条“按爆炸半径加权”的规则写进评估表，避免单看关键词漏掉隐蔽高危调用。

| 风险档位 | 典型动作示例 | 影响半径 | 默认拦截动作 | 审批时效 | 执行要求 |
|---|---|---|---|---|---|
| L0 | 只读查询、配置读取、指标计算 | 无持久化副作用 | 直接放行并打点 | 无 | 仅限只读凭据 |
| L1 | 创建草稿、追加注释、非生产构建 | 局部且可回滚 | 异步记录审计日志 | 无 | 允许幂等重试 |
| L2 | 生产配置修改、单条更新、小批回滚 | 中低风险可控 | 同步确认或单签审批 | 5 分钟内 | 绑定参数哈希一次性执行 |
| L3 | DROP/TRUNCATE、全表删改、权限变更、批量外发 | 不可逆或跨系统扩散 | 阻断并生成双人审批单 | 15 分钟内 | 双签通过且核验 dry-run 差异 |

### 2.2 规则正则与工具标注

工具注册阶段，我们要求每个函数必须带上 `risk_level`、`read_only`、`dry_run_supported` 三个元数据，缺一不可。

光靠人工标注不够，还要配一层规则引擎做兜底：同一动作如果参数触发了更严格的规则，就自动向上提级。

例如删除工具默认标成 L2，但参数里 `estimated_rows > 100` 或 SQL 删除语句不含条件时，分类器会直接升为 L3 并强制阻断。

这套“标注定基线、规则做提级”的设计，让新接入工具不必等安全专家逐条写死，也能拦住大多数跑偏请求。

```python
# 风险分类器：元数据基线 + 参数规则提级
def classify_risk(tool: dict, args: dict, sql: str = "") -> tuple[str, str]:
    level = tool.get("risk_level", "L1")
    reasons = [f"base:{level}"]
    s = (sql or str(args)).upper()
    if any(k in s for k in ("DROP ", "TRUNCATE ", "GRANT ", "REVOKE ")):
        return "L3", "ddl_or_privilege"
    if "DELETE " in s and "WHERE" not in s:
        return "L3", "delete_without_where"
    rows = int(args.get("estimated_rows", 0) or 0)
    if level == "L2" and rows > 100:
        return "L3", f"blast_radius:{rows}"
    if rows > 50 and level == "L1":
        return "L2", f"promoted_by_rows:{rows}"
    return level, ",".join(reasons)
```

注意一个细节：分类器不能只扫大模型拼出来的字符串，还要看结构化参数。有些工具把 SQL 放在 JSON 的 `query` 字段里，需要先统一抽取。

另外，上传路径、邮件收件人数量、外网目标域名也应纳入参数规则，否则“发一封测试邮件”的命令可以把 5 万个地址一并带出去。

## 三、策略引擎与审批单状态机

分级只是入口，真正决定系统是否可控的，是审批单的生命周期管理。我们要求任何一次 L2 以上调用，都必须先生成一张不可变审批单。

审批单不是聊天记录截图，而是一条结构化的数据库记录，携带请求摘要、参数哈希、审批状态、过期时间和执行令牌。

这样一来，同一条工具请求无论被网页助手、Slack 机器人还是后台脚本发起，都要走同一套策略引擎。

### 3.1 审批单字段与哈希绑定

审批单最核心的字段是 `args_hash`。我们把工具名、调用参数（规范化排序后）、执行环境、发起会话 ID 拼接后算 SHA-256。

审批人在界面上看到的摘要，与最终执行时实测计算出的摘要必须完全一致，否则直接拒绝执行。

这里刻意不使用参数的“文字描述”做绑定，因为自然语言描述允许措辞微调，给中间篡改变成了空间。

除哈希外，审批单还要写入 `policy_version`、`trace_id` 和 `expires_at`，方便出问题后精确回放当时的判定依据。

### 3.2 状态流转与超时策略

一个标准审批单会经历待审、通过、驳回、过期、已消费、执行成功或失败。最关键的是“通过不等于结束”，真正消耗的是“已消费”状态。

我们规定审批单只能消费一次，切状态时必须用数据库条件更新，防止并发回调把同一张单子执行两遍。

超时阈值按风险分配：L2 同步确认给 90 秒，异步单签给 5 分钟，L3 双签给 15 分钟；超时自动关闭，模型侧收到结构化错误码。

为什么 L3 不直接设成 1 小时？因为长链路任务里参数上下文可能早已变化，拖太久反而容易让审批人对细节失去敏感度。

```mermaid
stateDiagram-v2
    [*] --> PENDING: 策略拦截 L2/L3
    PENDING --> APPROVED: 人工放行
    PENDING --> REJECTED: 人工驳回
    PENDING --> EXPIRED: 超过 TTL
    APPROVED --> CONSUMED: 原子消费并核验哈希
    CONSUMED --> EXECUTED: 工具执行成功
    CONSUMED --> FAILED: 执行异常或回滚
    APPROVED --> EXPIRED: 超时未执行
    REJECTED --> [*]
    EXPIRED --> [*]
    EXECUTED --> [*]
    FAILED --> [*]
```

| 审批模式 | 适用档位 | 平均耗时 | 体验影响 | 适用边界 |
|---|---|---|---|---|
| 终端内联确认 | L2 轻量变更 | 10～30 秒 | 低，打断当前对话 | 值班人实时在线 |
| 异步单签工单 | L2 高频生产写 | 2～5 分钟 | 中，需切换审批频道 | 跨时区协作团队 |
| 异步双签工单 | L3 破坏性动作 | 10～15 分钟 | 高，强阻断 | 资金、权限、批量删除 |
| 自动阻断并要求拆小 | 高风险模糊请求 | 0 秒 | 迫使重写参数 | 缺少 WHERE 等异常输入 |

## 四、工具调用拦截器落地实现

策略设计完，落地时最容易踩的坑是“只管 Agent SDK，漏掉旁路”。所以我们把拦截器放在统一工具网关上，所有 MCP 工具和内部 HTTP 适配器都必须经网关转发。

网关收到调用请求后，先查工具元数据，再跑分类器，最后根据风险级别决定直通、阻塞等确认或拒绝。

为了不影响 L0/L1 的吞吐，我们把策略计算控制在一毫秒级以内，并对工具元数据做本地缓存。

### 4.1 统一网关拦截与指纹

网关侧会先做一次参数清洗，剔除 `trace_id`、客户端时间戳等易漂移字段，再对剩余参数按字典序序列化。

序列化规则固定为 UTF-8、无多余空白、数字精度统一，避免 Python 和 Node 客户端算出不同哈希。

随后用 `SHA-256` 结合规范化结构计算指纹，既能防碰撞，也能防同一参数因键顺序不同得出不同摘要。

如果审批通过回调只带了 `ticket_id` 不带参数，网关会重新拉取原始请求体比对 `args_hash`，不一致立即标记为异常并告警。

### 4.2 阻塞异步等待与恢复

L2 调用采用短轮询或 WebSocket 阻塞等待，L3 调用则直接返回 `202 Accepted` 与审批单链接，由编排层挂起任务。

这里必须解决一个实际问题：Agent 对话超时通常只有 60 秒，而人工审批可能要几分钟。

我们的做法是把待审批任务序列化进 Redis Stream，审批通过后由恢复 Worker 重新注入工具结果，而不是让模型同步死等。

Worker 恢复前会再次调用 `consume_ticket`，只有拿到唯一消费权的执行器才能真正触碰下游系统。

```python
# 拦截：指纹绑定与一次性消费
import hashlib, json

def args_hash(tool, args, env):
    core = {k: v for k, v in args.items() if k not in ("trace_id", "ts")}
    raw = json.dumps([tool, env, core], sort_keys=True,
                     ensure_ascii=False, separators=(",", ":"))
    return hashlib.sha256(raw.encode()).hexdigest()

def guard(tool, args, env, store, dry_run=False):
    level, reason = classify_risk(tool, args)
    digest = args_hash(tool["name"], args, env)
    if level in ("L0", "L1"):
        return store.direct_write(tool, args, level, reason)
    t = store.find_approved(tool["name"], digest, env)
    if not t or dry_run:
        return {"status": "WAIT", "hash": digest}
    return store.execute_once(t["id"], digest, tool, args)
```

```json
{
  "ticket_id": "apr_20261228_004712",
  "trace_id": "tr_9f3c2a71b8",
  "risk_level": "L3",
  "tool": "db.execute_sql",
  "env": "prod-order",
  "args_preview": "DELETE FROM order_snapshot WHERE created_at < '2026-01-01'",
  "args_hash": "b7d1f9c02e6a43b5c8f1a0d2e7b4c913",
  "diff_summary": "预计影响 31,482 行，已包含主键索引范围扫描",
  "required_approvers": 2,
  "expires_at": "2026-12-28T14:25:00+08:00"
}
```

在审批页面展示的 `args_preview` 不能直接把整段长 SQL 甩给审批人，否则很容易出现“看都不看闭眼点通过”。

我们要求 preview 必须由工具适配器生成结构化摘要，重点标出影响行数估计、目标库名、变更前后 diff 以及不可逆提示。

凡是没有提供 dry-run 估算结果的 L3 请求，审批页面默认禁用通过按钮。

## 五、审批单表设计与防重放校验

审批系统的状态一致性比界面漂亮重要得多。早期我们用 Redis 存审批单，结果主从切换丢了 200 多张待审单，Agent 侧不断重发，审批列表里冒出一堆重复记录。

痛定思痛后，我们把审批单主存储迁回 PostgreSQL，Redis 只用作热缓存和唤醒队列，关键状态切换全部落库并带条件更新。

### 5.1 表结构约束与幂等键

建表时有两类约束不能省。第一，`request_id` 唯一索引，保证客户端重试不会生成多张同源审批单。

第二，`(tool_name, args_hash, env, actor)` 短窗口去重，防止模型在同一分钟内连续刷出几十张同参数待审单。

每条消费记录还会写回 `consumed_at` 和 `executor_ip`，一旦出现双执行，日志里立刻能定位是哪台实例抢到了消费权。

对于归档审计表，我们单独建分区表并按月切分，避免主表膨胀拖慢待审列表查询。

### 5.2 参数摘要与防篡改

审批成功之后，恶意或错误的中间层仍可能替换参数。因此消费时不能只查 `status='APPROVED'`。

我们在 SQL 层用一条原子 `UPDATE ... WHERE` 同时校验状态、过期时间与参数摘要，只有影响行数等于 1 才放行。

如果影响行数为 0，系统会区分是“已经被别人消费”还是“参数被改过”，前者返回幂等成功并提示重查结果，后者直接触发安全告警。

所有失败尝试都写入审计事件表，哪怕没有真正执行，也要留下拦截痕迹。

```sql
CREATE TABLE agent_tickets (
  id BIGSERIAL PRIMARY KEY,
  ticket_id TEXT NOT NULL UNIQUE,
  request_id TEXT NOT NULL UNIQUE,
  trace_id TEXT NOT NULL,
  tool_name TEXT NOT NULL,
  env TEXT NOT NULL,
  actor TEXT NOT NULL,
  risk_level TEXT NOT NULL,
  args_hash CHAR(64) NOT NULL,
  status TEXT NOT NULL DEFAULT 'PENDING',
  policy_ver TEXT NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  consumed_at TIMESTAMPTZ
);
CREATE INDEX idx_pending ON agent_tickets (env, status, expires_at);

UPDATE agent_tickets
SET status='CONSUMED', consumed_at=now(), executor_ip=$1
WHERE ticket_id=$2 AND status='APPROVED'
  AND args_hash=$3 AND expires_at>now()
RETURNING id, trace_id, actor, risk_level;
```

如果审批平台存在多个并发回调，例如运维在网页点通过的同时移动端点通过，第二条回调只会更新 0 行并被记录为重复操作。

双签审批还要额外校验审批人数达到 2 人且发起人不能出现在审批人列表中，防止自审自放。

## 六、审计留痕链路与不可抵赖

审计不是简单打个日志文件，而是为了让事故复盘时能够回答五个问题：谁发起、模型想做什么、参数是什么、谁批准、最终改没改。

我们的留痕链路覆盖四个阶段：拦截决策、生成审批单、审批动作、工具执行结果。

每个阶段都带同一 `trace_id`，前端聊天消息 ID、Agent span ID 与工单号互相映射，排查时一键串起全链路。

### 6.1 事件模型与关联追踪

我们定义了一套最小事件字段，包含事件 ID、时间、链路 ID、会话 ID、发起人、工具名、风险档、决策、参数摘要、结果码、耗时和策略版本。

事件一旦写入，只能追加不能修改。为了防止有管理员悄悄修改本地日志，我们用链式哈希把上一条记录的摘要嵌进下一条。

本地服务把事件同步到集中审计库，延迟控制在 3 秒内；一旦同步队列积压超过阈值，会触发降级告警，但不会关闭写本地落盘的行为。

对高合规要求的场景，还可以把文件同步到开启对象锁定的对象存储桶，避免长时间后被生命周期策略误删。

### 6.2 日志落盘与敏感脱敏

留痕最大的风险往往不是缺日志，而是日志里混进密码和身份证号。Agent 工具经常把连接串、API Key 和手机号塞进参数里。

我们在入队前做两层脱敏：先根据字段名匹配密码、令牌、密钥、会话凭证等敏感词，再做正则清洗手机号、邮箱、身份证和私有 IP。

脱敏只影响传输和落盘视图，不影响网关内的哈希计算；同时记录脱敏规则版本，便于重现。

磁盘落盘采用按小时滚动的 JSONL 文件，写入后立即异步计算块哈希；审计文件权限设为 640，且不让 Agent 自身运行账号具备删除权。

```text
{"event_id":"evt_01J9X4","ts":"2026-12-28T10:14:02Z","trace_id":"tr_9f3c2a71b8","stage":"DECISION","tool":"db.execute_sql","risk":"L3","decision":"REQUIRE_DUAL_APPROVAL","args_hash":"b7d1f9c0...","actor":"ops-agent","policy_ver":"p2026.12.3","prev_hash":"e4a9...","hash":"7c11..."}
{"event_id":"evt_01J9X5","ts":"2026-12-28T10:16:41Z","trace_id":"tr_9f3c2a71b8","stage":"APPROVAL","approver":"u_lin","decision":"APPROVE","ticket_id":"apr_20261228_004712","args_hash":"b7d1f9c0...","prev_hash":"7c11...","hash":"9ab2..."}
```

```bash
# 每小时校验审计文件哈希链是否连续完整
set -euo pipefail
LOG="output/audit/audit-$(date +%Y%m%d%H).jsonl"
prev=""
while IFS= read -r line; do
  ph=$(echo "$line" | jq -r '.prev_hash')
  if [[ -n "$prev" && "$ph" != "$prev" ]]; then
    echo "CHAIN_BROKEN at prev=$prev got=$ph" >&2
    exit 2
  fi
  prev=$(echo "$line" | jq -r '.hash')
done < "$LOG"
echo "CHAIN_OK lines=$(wc -l < "$LOG") tail=$prev"
```

| 审计落盘方式 | 写入延迟 | 防篡改能力 | 留存与成本 | 适用场景 |
|---|---|---|---|---|
| 本地 JSONL + 哈希链 | 小于 5 ms | 中，依赖权限与校验脚本 | 磁盘成本低 | 单机沙箱、开发联调 |
| PostgreSQL 分区表 | 10～30 ms | 中高，可配只追加账号 | 易查询，需归档治理 | 中小规模生产审批 |
| 对象存储开启锁存 | 1～3 s 异步 | 高，WORM 防删改 | 长期留存成本可控 | 金融与高合规审计 |
| SIEM 实时汇聚 | 100 ms～2 s | 高，集中告警关联 | 许可成本较高 | 大型企业跨系统追踪 |

## 七、线上灰度与性能压测调优

把拦截器推上线最怕一上来就把业务卡死。我们给每个租户配备了独立策略开关，先空跑模式观察一周，再切到阻断模式。

线上灰度期持续了十一天，累计拦截 1,847 次 L2 请求和 126 次 L3 请求，其中误报 43 次，主要集中在“只读分析却包含 DROP 注释”的场景。

### 7.1 确认等待的交互设计

人工确认体验差，用户就会本能地找绕路脚本，最后反过来削弱安全防线。我们给出的原则是“信息直接摆到眼前，操作不超过两步”。

终端里同步确认时，会固定展示三行蓝色摘要：目标环境、预计影响对象数量、是否具备回滚方案。

异步工单则通过企业聊天下发卡片，卡片里直接带“批准一次”“驳回并补充条件”“查看完整参数”三个按钮。

审批人点击批准前，卡片会强制二次核对而非直接提交，避免手指滑过误触；L3 双签还要求第二位审批人填写 6 字以上理由。

### 7.2 灰度放量与误报压降

第一周我们只开观察模式，把所有会触发的规则记录为 dry-run 事件，不真的拦流量。

统计发现，误报第一是用正则扫整段 SQL 时匹配到了字符串字面量里的关键字，第二是批处理脚本里带参数占位的删除语句被误判为缺少条件。

修正方法是先做词法级剥离：去掉注释与引号内容，再判断语句结构；同时把参数占位符识别为合法条件。

控制误报率低于 5% 后，我们按租户逐步开启 L2 拦截，再切 L3，整个过程没有出现业务大面积阻塞。

```yaml
policy_version: p2026.12.4
defaults:
  fail_closed: true
  l2_timeout_sec: 90
  l3_dual_approval_ttl_sec: 900
  dedup_window_sec: 60
tools:
  db.execute_sql:
    baseline: L2
    dry_run_required: true
    escalate_on:
      - no_where_delete: L3
      - estimated_rows_gt: 100 -> L3
  mail.send_bulk:
    baseline: L2
    escalate_on:
      - recipients_gt: 50 -> L3
tenants:
  data-inspect-bot:
    mode: enforce
    allow_l1_auto_execute: true
```

```nginx
# 审批回调入口：限制来源、限速并强制 mTLS
server {
    listen 8443 ssl;
    server_name confirm.internal.local;
    ssl_certificate     /etc/nginx/certs/confirm.crt;
    ssl_certificate_key /etc/nginx/certs/confirm.key;
    ssl_client_certificate /etc/nginx/certs/ca.crt;
    ssl_verify_client on;

    location /callback/approve {
        limit_req zone=approve_burst burst=20 nodelay;
        proxy_pass http://approval_gateway:8080;
        proxy_set_header X-Client-DN $ssl_client_s_dn;
    }
}
```

压测时我们模拟 200 QPS 的 L0 查询混合每秒 3 次 L2 确认，拦截器额外开销的 P99 只有 6.8 毫秒。

真正耗时的是人工等待本身，所以架构上必须把 L2 异步化、把 L3 拆成独立编排任务，避免占满模型推理 HTTP 连接池。

## 八、六个高频坑与上线前检查清单

这套方案后来复用到四个 Agent 项目，我把踩过的坑整理出来。多数线上事故并不是算法问题，而是边角语义没对齐。

下面先列出六个最容易在评审中被漏掉的坑，再给一份可以直接贴进发布单的检查清单。

### 8.1 六个高频坑复盘

| 序号 | 高频坑 | 典型表现 | 后果 | 落地修正 |
|---|---|---|---|---|
| 1 | 只做前端弹窗确认 | 脚本直连工具接口绕过页面 | 二次确认形同虚设 | 拦截下沉到统一工具网关 |
| 2 | 审批单不绑定参数哈希 | 批准 A 参数却执行 B 参数 | 审批被绕开执行篡改语句 | 审批与执行强绑定参数摘要 |
| 3 | 超时重试无幂等键 | 回调超时重复触发同一删除 | 重复扣款或批量清空 | 请求唯一约束与一次性消费 |
| 4 | 审计日志明文落参数 | 连接串和手机号进日志 | 二次泄露与合规风险 | 字段名与正则双层脱敏 |
| 5 | 正则未剥离注释引号 | 注释含关键字误拦或混淆漏拦 | 误报暴涨或漏掉真实高危 | 词法剥离后再做规则判定 |
| 6 | 只拦写操作不拦读导出 | 全表导出 CSV 或拉取密钥 | 数据外泄却未被确认 | 敏感读接口同样纳入 L2/L3 |

除了表里的问题，还要警惕“审批人疲劳”：如果每天弹出几百张格式相同的审批单，审批人很快会麻木地点通过。

我们的做法是对同类低风险变更做批量归并，同时每周抽检 5% 的批准单做事后复核，发现异常立刻收紧对应租户策略。

### 8.2 上线前检查清单

| 检查项 | 通过标准 | 责任人 | 验证方式 |
|---|---|---|---|
| 工具元数据完备 | 所有写入工具均标注档位与 dry-run | 工具开发 | 注册表扫描为零缺失 |
| 网关旁路排查 | 无脚本绕过网关直连数据库或外发 | 平台安全 | 网络策略与调用链审计 |
| 参数绑定核验 | 篡改参数后的请求被拒并触发告警 | 后端研发 | 预发注入篡改用例 |
| 超时与幂等演练 | 审批超时后重试不产生重复执行 | 测试与运维 | 并发回调压测 50 轮 |
| 脱敏与权限检查 | 日志中无明文密钥、手机号与证件号 | 安全合规 | 抽样扫描最近 7 天日志 |
| 降级与熔断预案 | 审批服务故障时高危动作默认拒绝 | 运维保障 | 断网演练验证默认拒绝 |

上线前我通常还会做一次“红队扮演”：让一条被诱导的测试任务故意生成全表删除和批量群发命令，确认它会在网关层被稳稳拦住，而不是靠大模型自觉。

只有拦截日志、审批工单和哈希链校验全部在预发环境跑通，我们才允许把租户策略从观察模式切到强制拦截模式。
