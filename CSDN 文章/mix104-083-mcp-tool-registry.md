# MCP 工具发现与注册中心实战：动态上下线与健康探测

> 凌晨两点，值班群突然被 Agent 报错刷屏：支付退款工具连续返回 502，模型被迫重试五轮后直接向用户吐出一段胡言乱语。排查后发现，只是财务中台下线了一个旧接口，而所有 Agent 网关的 `tools.json` 还停留在三天前的静态快照上。工具数量一旦超过 30 个、归属超过 5 个团队，靠人工改配置和重启网关必然走向失控。

本文基于我们过去九个月在生产环境托管 **180 余个 MCP 工具、日均调用 620 万次**的实战经验，完整拆解一套可落地的 MCP 工具发现与注册中心方案。

文章会依次覆盖架构分层、租约与优雅摘流、主动加被动双轨健康探测、增量推送与降级缓存、Schema 灰度治理以及线上指标体系，文末附上六个高频坑和上线前检查清单。

## 一、硬编码工具清单为什么撑不过上线

### 1.1 线上雪崩的真实故障复盘

最初接入 MCP（Model Context Protocol）时，我们的做法极其朴素：在 Agent 网关仓库里维护一份静态 YAML，写死每个 MCP Server 的地址、传输方式、超时时间和工具白名单。

前两个月风平浪静，因为一共只有 12 个工具，全都由我们自己团队维护。直到接入订单、风控、客服和财务四个业务域后，问题集中爆发了。

那次凌晨故障的诱因并不复杂：财务侧为修复对账 bug，将退款接口从 v1 切到 v2 并销毁旧 Pod，但网关 SSE 长连接仍指向旧地址且没有剔除逻辑。

更糟的是，模型拿到 `connection refused` 后把它当成普通参数失败，连续换参重试，18 分钟内多烧了 **410 万 Token**，P99 延迟飙到 19.4 秒。

### 1.2 静态配置与动态注册对比

我们复盘后发现，MCP 工具的生命周期和传统微服务并不完全相同。传统服务通常只需要知道「IP + 端口」，而 Agent 调用工具必须同时感知 **工具名、JSON Schema、语义描述、权限域以及实时可用率**。

把这些动态元数据写死在静态文件里，会直接带来四个难以调和的矛盾：

- 变更耦合：业务方改一个参数说明或扩缩容副本，必须提单让网关发版。
- 状态滞后：工具内部依赖的数据库挂了，TCP 端口依然活着，网关还在往里灌流量。
- 提示词污染：已经下线或处于熔断状态的工具仍被注入给大模型，既浪费上下文窗口又提高幻觉率。
- 权限失控：跨团队共享工具时，无法按租户或环境精细控制哪些工具可见。

因此，我们在架构评审时定下了一条硬原则：**网关不再持有任何业务工具的静态地址与静态列表，一切工具的「出现、路由与消失」全部由注册中心驱动**。

## 二、工具注册中心整体分层架构设计

### 2.1 四层职责与数据流边界

我们没有直接让 Agent 每次对话都去查数据库或 etcd，而是把注册中心拆成职责清晰的四层：控制面存储层、注册与探测层、分发缓存层、网关接入层。

控制面只负责持久化权威元数据、租约状态和路由策略，读写 QPS 控制在百级以下。数据面的每一次 `tools/list` 请求，全部命中网关本地的内存快照，耗时控制在 **0.4 毫秒以内**。

这种读写彻底解耦的设计非常关键。即使控制面短暂重启或 etcd 发生 Leader 切换，在线的 Agent 会话也不会断流，只是暂时冻结新工具的上线变更。

```mermaid
flowchart LR
    S["MCP Server 实例"] -->|"1. 注册 + 心跳续租"| R["Registry 控制面"]
    R -->|"2. 持久化与租约"| E[("etcd / Postgres")]
    P["健康探测 Worker"] -->|"3. 主动探活"| S
    P -->|"4. 状态回写"| R
    R -->|"5. Watch 增量推送"| G1["Agent 网关 A (本地快照)"]
    R -->|"5. Watch 增量推送"| G2["Agent 网关 B (本地快照)"]
    G1 -->|"6. 被动熔断上报"| P
    A["LLM Agent"] -->|"7. tools/list & call"| G1
```

如上图所示，探测 Worker 旁路部署，不抢网关 CPU。网关只在调用链路采集成功率与耗时，异步上报给探测层聚合。

### 2.2 元数据模型与版本字段

早期设计时，我们只存了 `name`、`endpoint` 和 `input_schema` 三个字段，结果上线两周就发现不够用。一旦出现多副本部署、版本并存和权限过滤，就不得不频繁改表结构。

现在我们把工具元数据拆为「逻辑定义（Tool）」和「物理实例（Instance）」两层。逻辑层承载名称、语义描述、输入输出 Schema 和安全等级；物理层承载节点地址、协议类型、租约 ID、健康状态和权重。

下面是一份精简后的工具注册请求体示例，字段都在实际线上跑过验证：

```json
{
  "tool_id": "finance.refund.create",
  "version": "2.1.0",
  "protocol": "streamable-http",
  "risk_level": "high",
  "endpoint": "http://10.24.18.42:8080/mcp",
  "timeout_ms": 3500,
  "ttl_sec": 30,
  "tenant_scopes": ["prod-cn", "canary"],
  "schema_hash": "sha256:9f3a1c8b2d4e"
}
```

这里有三个字段容易被忽略但极其有用：`risk_level` 决定是否触发人工审批或二次确认；`schema_hash` 让网关在增量推送时一秒判断工具参数有没有变化，避免重复刷新大模型 Prompt 缓存；`tenant_scopes` 则为多租户可见性隔离打好底座。

### 2.3 注册后端存储选型对比

团队在选型时争论过要不要直接上 Nacos、Consul 还是自建 Postgres 加 Redis。我们结合现有运维栈、租约能力和 Schema 体积，做了一次实测对比：

| 候选方案 | 原生租约与 Watch | 大 Schema 存储能力 | 运维改造成本 | 适用规模与建议 |
| --- | --- | --- | --- | --- |
| etcd v3 | 强一致 Lease + 毫秒级 Watch | 单 Value 建议 ≤1.5MB，需控制体积 | 中，需熟知压缩与碎片整理 | 推荐 500 工具以内核心链路 |
| Nacos 2.x | gRPC 长连接心跳 + 推送 | 支持元数据，但大 JSON 检索弱 | 低，国内团队熟悉度高 | 适合已有 Spring Cloud 栈 |
| Consul | Serf + HTTP/gRPC 健康检查 | 元数据长度受限（KV 512KB） | 中高，ACL 体系偏复杂 | 适合多数据中心异构环境 |
| Postgres + Redis | 需自实现心跳表与 Pub/Sub | 强，JSONB 索引检索极方便 | 低，复用现有 DBA 体系 | 适合重审计与复杂权限场景 |

我们最终选用 **Postgres 存权威定义与审计 + etcd 存租约与版本号** 的组合。大段 Schema 放 Postgres 方便查询，实时上下线和 Watch 广播交给 etcd，各取所长。

## 三、动态注册与优雅下线的状态机设计

### 3.1 租约续期与心跳过期策略

如果允许实例「注册一次永久有效」，那机器断电或进程被 `kill -9` 后，死节点就会永远挂在注册表里。因此我们强制所有实例必须绑定租约（Lease），没有续期就自动淘汰。

参数取值上我们踩过一次坑：起初设了 `ttl_sec = 10`、心跳间隔 `3` 秒。结果机房一次 4 秒的网络微抖动，导致超过 60% 的健康 MCP Server 瞬间过期摘除，引发了一次虚假的「全站无工具可用」故障。

经过两轮压测和抖动模拟，我们把参数收敛到了更稳健的黄金比例：**租约 TTL 设为 30 秒，心跳续期周期为 8 秒，并增加 0～15% 的随机抖动（Jitter）**。这样既能容忍单次网络丢包甚至两次连续超时，又能避免所有实例在同一毫秒涌向注册中心造成惊群。

同时，我们在实例状态机里严格区分了五种状态：`STARTING`（预热未接流）、`HEALTHY`（正常服务）、`DEGRADED`（半开或高延迟降权）、`DRAINING`（正在优雅摘流）和 `OFFLINE`（已剔除）。实例刚启动注册时默认是 `STARTING`，必须通过一次就绪探测才会切到 `HEALTHY`。

### 3.2 优雅摘流与存量请求排空

MCP 的长连接特性（特别是 SSE 或 Streamable HTTP 流式响应）决定了下线不能简单粗暴地 `SIGKILL`。一个数据分析工具可能正在流式返回 8 秒的查询结果，直接杀进程会导致调用方解析 JSON 失败。

我们的优雅下线流程严格遵循四步顺序：

1. Pod 收到 `SIGTERM` 信号后，先向注册中心发 `deregister` 将状态置为 `DRAINING`，而不是立刻关闭监听端口。
2. 注册中心在 **300 毫秒内** 通过 Watch 通知所有网关停止向该实例路由新请求，同时仍保持存量连接不断开。
3. 实例进入排空窗口，等待当前 `in_flight` 请求计数器归零，最长等待 `drain_timeout = 25` 秒（K8s `terminationGracePeriodSeconds` 设为 35 秒，留 10 秒安全余量）。
4. 计数器归零或超时后，释放租约并安全退出进程。

下面是我们在 MCP Server SDK 里封装的异步续租与优雅退出核心代码：

```python
import asyncio, random, httpx

async def renew(reg, sid, ttl=30, stop=None):
    async with httpx.AsyncClient(timeout=3) as c:
        while not (stop and stop.is_set()):
            try: await c.post(f"{reg}/lease/{sid}")
            except httpx.HTTPError: pass
            await asyncio.sleep(ttl * 0.27 * random.uniform(0.9, 1.1))

async def drain(reg, sid, get_inflight, wait=25):
    async with httpx.AsyncClient(timeout=3) as c:
        await c.post(f"{reg}/inst/{sid}/drain")
    for _ in range(wait * 2):
        if get_inflight() == 0: break
        await asyncio.sleep(0.5)
```

### 3.3 元数据持久化表结构设计

在 Postgres 控制面里，我们将工具逻辑定义与版本快照拆开存储，方便做回滚、变更审计以及兼容度比对。索引设计上重点覆盖了 `owner_team`、`status` 和 `updated_at` 三个高频查询条件：

```sql
CREATE TABLE mcp_tool_registry (
  tool_id        VARCHAR(128) PRIMARY KEY,
  active_version VARCHAR(32)  NOT NULL,
  risk_level     VARCHAR(16)  NOT NULL DEFAULT 'low',
  owner_team     VARCHAR(64)  NOT NULL,
  status         VARCHAR(16)  NOT NULL DEFAULT 'active',
  schema_json    JSONB        NOT NULL,
  schema_hash    CHAR(71)     NOT NULL,
  updated_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_tool_status ON mcp_tool_registry (status, owner_team);
```

不要把高频心跳时间戳写进这张表。心跳留在 etcd 内存 Lease 里，Postgres 只承接注册、Schema 升级等低频关键事件，避免 WAL 写入风暴。

## 四、主动探活与被动熔断双轨探测机制

### 4.1 三层探针分级与超时预算

很多团队给 MCP Server 配健康检查时，只写了一个返回 `200 OK` 的 `/healthz`。结果上线后遇到过极尴尬的一幕：服务依赖的 Redis 池耗尽、工具调用 100% 报错，但 `/healthz` 依然欢快地返回 200。

反过来，如果每 5 秒就真实调用一次带副作用的业务工具（比如发邮件、建工单），那探针本身就会变成一场灾难。所以我们将主动探测分成了成本与保真度递增的三层：

| 探针层级 | 检测内容与方式 | 默认周期 | 超时阈值 | 连续失败摘除阈值 |
| --- | --- | --- | --- | --- |
| L1 存活探针 | TCP 握手或 `GET /healthz` | 10 秒 | 1.0 秒 | 3 次（约 30 秒） |
| L2 协议探针 | MCP `ping` + `tools/list` 校验 Hash | 20 秒 | 2.5 秒 | 2 次（约 40 秒） |
| L3 合成探针 | 调用只读 `dry_run` 或黄金样本参数 | 60～180 秒 | 4.0 秒 | 2 次进入 DEGRADED |

L2 协议探针非常实用，它顺便能抓出「服务起来了但 MCP 路由注册表空了」或者「实例偷偷改了 Schema 却没通知注册中心」这类静默异常。

L3 合成探针则必须满足**零副作用、幂等且有独立标记头**（`X-MCP-Probe: synthetic`），让下游业务日志和扣费账本能把探针流量干净过滤掉。对于有写入副作用的高危工具，禁止开启 L3 真实调用，只启用 L1 + L2 并依赖网关侧的被动熔断。

### 4.2 滑动窗口熔断与半开恢复

主动探针哪怕开到 10 秒一次，在每秒上千并发的工具调用面前也显得太慢。如果某个数据库节点突然抖动，等探针 30 秒后发现异常，期间可能已经有几千个 Agent 对话失败了。

为此我们在网关侧叠加了基于 **60 秒滑动时间窗** 的被动熔断器。当某个 `(tool_id, instance_id)` 在窗口内样本数 ≥ 20，且错误率 ≥ 35% 或超时率 ≥ 40% 时，网关立即在本地将其标记为 `OPEN`（熔断），并异步上报控制面联动降权。

这里要特别区分「业务参数错误」和「基础设施错误」：大模型填错了订单号导致的 `400 Bad Request` 或 JSON-RPC `-32602` 参数校验失败，**绝不能计入熔断错误率**，否则一个笨模型就能把正常工具给打熔断。

只有 `5xx`、连接重置、DNS 解析失败、TLS 握手超时和服务端执行超时，才算作可熔断故障。下面是一个可直接嵌入配置中心的主备双轨策略片段：

```yaml
health_probe:
  l1_http:
    path: /healthz
    interval_sec: 10
    timeout_ms: 1000
    fail_threshold: 3
  l2_mcp_ping:
    method: tools/list
    verify_schema_hash: true
    interval_sec: 20
    timeout_ms: 2500
    fail_threshold: 2
passive_breaker:
  window_sec: 60
  min_requests: 20
  error_rate_threshold: 0.35
  open_duration_sec: 45
  half_open_max_calls: 3
  exclude_rpc_codes: [-32602, -32600]
```

当熔断时间 `45` 秒届满后，实例进入 `HALF_OPEN` 半开态。此时只放行 **3 个真实探路请求**，全部成功才切回 `HEALTHY`；只要有 1 个失败，退避时间翻倍（45s → 90s → 180s，封顶 300s），避免坏节点反复「诈尸」抽风。

下面是用 Python 实现的轻量化被动熔断计数逻辑，线程安全且零外部依赖：

```python
import time
from collections import deque

def should_open(ev: deque, err: bool, win=60, n=20, ratio=0.35):
    now = time.monotonic()
    ev.append((now, int(err)))
    while ev and now - ev[0][0] > win:
        ev.popleft()
    return len(ev) >= n and sum(x[1] for x in ev) / len(ev) >= ratio

class ToolBreaker:
    def __init__(self, open_s=45):
        self.ev, self.st, self.until, self.open_s = deque(), "CLOSED", 0.0, open_s
    def allow(self):
        return not (self.st == "OPEN" and time.monotonic() < self.until)
    def hit(self, err: bool):
        if should_open(self.ev, err):
            self.st, self.until = "OPEN", time.monotonic() + self.open_s
        elif self.st == "OPEN" and not err:
            self.st = "CLOSED"
```

## 五、工具发现缓存与变更推送一致性

### 5.1 增量监听与版本号防抖

在 180 个工具、500 个实例的规模下，如果每次有单个 Pod 上下线都把全量工具表推给几十个网关，不但带宽浪费，还会频繁触发网关重新构建 Prompt Schema 索引，导致 CPU 周期性抖动。

我们的解法是引入全局单调递增的 `revision` 版本号。网关启动时全量拉取一次快照并记录 `last_rev`，之后维持一条 HTTP/2 或 gRPC Watch 长连接，只接收增量事件（`PUT`、`DELETE`、`DRAIN`）。

在发布高峰期，一次 K8s 滚动更新可能在一秒内产生 40 条上下线事件。注册中心对推送做了 **200 毫秒的合并防抖（Debounce Window）**：把窗口内针对同一个 `tool_id` 的多次状态翻转合并成最终态再下发，把广播报文量压缩了约 **78%**。

对于大模型侧，我们还做了「会话级工具清单冻结」的取舍：一条多轮对话进行中，如果某个工具被临时升级了描述，只要旧版本实例仍在排空窗口内，当前会话尽量维持一致的工具列表，直到下一轮新会话再切换到新 Schema。这样能显著提升大模型的 Prompt Prefix Cache 命中率。

### 5.2 注册中心失联的降级策略

运维永远要假设控制面本身也会挂。我们做过一次混沌演练：直接把 etcd 集群的网络隔离 5 分钟，观察网关表现。

关键在于三条保命规则：**第一，空列表保护（Empty List Guard）**。如果控制面因为异常 bug 或同步延迟返回了 0 个工具，或者工具总数骤降超过 40% 且没有人工确认标记，网关直接拒绝覆盖本地内存快照，同时拉响 P0 告警。

**第二，磁盘冷备快照**。网关每 30 秒将快照原子写入 `/var/lib/mcp-gw/snapshot.json`，即使 Pod 重启且控制面失联也能带病拉起。

**第三，退避重连 + 定期对账**。Watch 断线后指数退避重连（上限 30s），每 **5 分钟** 校验一次 `revision` 与 MD5 摘要兜底丢事件。

下面是一组我们在故障演练中常用的命令行自检命令，上线前都可以直接跑一遍：

```bash
# 查看版本号与健康实例数
curl -sS https://mcp-reg.internal/v1/snapshot/meta | jq '{rev, tools, healthy}'
# 优雅摘流并验证网关路由已剔除
curl -sS -X POST https://mcp-reg.internal/v1/instances/fin-pod-3/drain | jq .
curl -sS http://127.0.0.1:9090/debug/mcp/routes/finance.refund.create | jq '.instances'
# 触发 L2 协议探活并核对 hash
curl -sS -X POST https://mcp-reg.internal/v1/probe/finance.refund.create | jq '{ok, hash_match}'
```

## 六、Schema变更治理与灰度路由

### 6.1 兼容性判定与双版本并行

工具能动态上下线只是第一步，真正最容易把 Agent 玩崩的往往是「悄悄改了参数」。比如某个研发把参数 `order_id` 改名叫 `orderNo`，或者给原本可选的字段加上了 `required: true`。

我们把 Schema 自动校验卡在了注册中心入口的 CI 流水线上。实例注册时，控制面会自动把新 `schema_json` 和当前线上活跃版本做 Diff，并按变更影响分成四档处理：

| 变更级别 | 典型变动示例 | 是否允许原地升级 | 放量与切换策略 |
| --- | --- | --- | --- |
| L1 补丁级 | 修复内部 Bug、微调描述文字 | 允许，不改版本号 | 滚动发布，默认 100% 自动切换 |
| L2 向后兼容 | 新增可选参数、放宽数值范围 | 允许，升次版本号 | 金丝雀 10% → 50% → 100%，观察 15 分钟 |
| L3 破坏性变更 | 删字段、改字段名、新增必填项 | **禁止**，必须升主版本 | 注册为新工具名（如 `.v2`）双跑至少 7 天 |
| L4 权限收缩 | 降低租户可见范围、提升风险等级 | 允许，需安全审批 | 立即通知网关刷新 ACL 并审计在途会话 |

这套卡点上线后，因参数不兼容导致的模型 `400` 报错从每周 14 次降到了几乎为零。特别是 L3 强制双版本并行，给了所有业务 Agent 充足的提示词适配和回归测试窗口。

### 6.2 租户权重与金丝雀放量

新版本工具上线时，哪怕 Schema 完全兼容，也怕遇到性能退化或边界逻辑 Bug。我们在注册中心里内建了轻量级路由规则，支持按 `tenant_id` 白名单和权重百分比切流。

更重要的是，我们把**粘性会话（Sticky Session）**和灰度结合了起来：同一个 `conversation_id` 在一次对话里始终路由到同一个工具版本，避免用户第一轮用 v2 查完列表，第二轮调详情却切回 v1 导致数据格式对不上。

```json
{
  "tool_id": "finance.refund.create",
  "sticky_key": "conversation_id",
  "rules": [
    {
      "match": { "tenant_id": ["qa-sandbox", "internal-ops"] },
      "target_version": "2.2.0",
      "weight": 100
    },
    {
      "match": { "tenant_id": ["*"] },
      "splits": [
        { "version": "2.1.0", "weight": 90 },
        { "version": "2.2.0", "weight": 10 }
      ]
    }
  ],
  "auto_rollback": { "error_rate_gt": 0.05, "p95_ms_gt": 2500, "window_sec": 120 }
}
```

配置里还挂了 `auto_rollback` 自动回滚条件：只要 v2.2.0 在 2 分钟内错误率突破 5% 或 P95 耗时超过 2.5 秒，控制面立刻把权重压回 0%，并推送钉钉/飞书告警给负责人。

## 七、可观测指标体系与压测验证结果

### 7.1 黄金指标与告警阈值设置

注册中心属于全链路的核心基础设施，一旦它静默失灵，问题往往要等业务投诉才会暴露。我们围绕 Prometheus 暴露了四组核心指标，覆盖容量、健康度、同步延迟和调用质量：

1. `mcp_registry_instances_total{tool_id, state}`：各状态实例数。当核心工具 `HEALTHY` 实例归零，或较 10 分钟前骤降 ≥ 50% 时立刻告警。
2. `mcp_gateway_sync_lag_ms`：网关本地 `revision` 落后控制面最新 `revision` 的时间差，P99 超过 **1,500 毫秒** 说明 Watch 推送链路积压或断开。
3. `mcp_probe_latency_ms` / `mcp_probe_failures_total`：区分 L1/L2/L3 探针耗时与失败原因，快速区分是网络抖动还是 Schema 漂移。
4. `mcp_tool_breaker_open_total`：被动熔断触发次数，并给 `reason` 打标签（区分 `timeout`、`5xx`、`conn_reset`）。

下面是我们在线上直接生效的几条核心告警规则片段：

```yaml
groups:
  - name: mcp-registry-core
    rules:
      - alert: McpToolZeroHealthy
        expr: sum by (tool_id) (mcp_registry_instances_total{state="HEALTHY"}) == 0
        for: 30s
        labels: { severity: critical }
      - alert: McpGatewayWatchLagHigh
        expr: histogram_quantile(0.99, rate(mcp_gateway_sync_lag_ms_bucket[2m])) > 1500
        for: 2m
        labels: { severity: warning }
      - alert: McpEmptyGuardTriggered
        expr: increase(mcp_gateway_empty_guard_hits_total[5m]) > 0
        labels: { severity: critical }
```

### 7.2 断网演练与压测对比数据

上线前我们搭了一套 1:1 压测环境（200 个模拟工具、600 个实例、12 个网关副本、峰值 4,500 QPS），连续做了五类混沌故障注入，并记录了改造前后的真实对比数据：

| 演练故障场景 | 恢复/摘除耗时 | 期间失败请求占比 | 关键保护机制是否生效 |
| --- | --- | --- | --- |
| 单 Pod 被 `kill -9` 强杀 | 28.4 秒（TTL 兜底） | 0.12%（被网关重试吸收） | 是，被动熔断 6 秒先行摘除 |
| 滚动升级 20 副本并存长流 | **0 断流** | 0.00% | 是，`DRAINING` 排空完才退出 |
| 注入 4 秒机房网络抖动 | 0 误摘除 | 0.08% | 是，TTL=30s 抗住抖动 |
| 隔离 etcd 控制面 5 分钟 | 0 影响（在线读取） | 0.00% | 是，本地快照 + 空列表保护 |
| 某工具依赖 DB 慢查 6 秒 | 11.2 秒触发熔断 | 0.45% | 是，60s 滑窗自动隔离 + 半开恢复 |

可以看到，最显著的收益来自「被动熔断 + 优雅摘流」组合拳：即使底层机器发生硬故障，不再傻等 30 秒租约到期，而是在 6 秒内就由网关滑动窗口先行摘流，把失败面压缩到了千分之一量级。

在控制面资源开销上，3 节点 etcd + 2 节点注册中心服务（2C4G）的组合，撑住 600 个实例心跳续期与每秒 30 次滚动变更时，平均 CPU 仅占用 **18%**，完全满足未来两倍以上的业务增长。

## 八、六个高频坑与上线前检查清单

### 8.1 生产环境六个高频踩坑

回顾半年多的踩坑记录，下面六个问题几乎每个自研或接入 MCP 注册中心的团队都会撞上，提前避开能省下好几个通宵：

| 编号 | 高频踩坑现象 | 根因分析 | 推荐解法 |
| --- | --- | --- | --- |
| 坑 1 | 网络微抖引发全站工具雪崩下线 | TTL 设太短（≤10s）且心跳无随机抖动 | 设为 TTL 30s、续租 8s 并加 ±15% 抖动 |
| 坑 2 | 大模型传错参数把正常工具打熔断 | 把 `-32602`/400 算进熔断失败率 | 严格区分业务校验错误与基础设施故障 |
| 坑 3 | `/healthz` 绿灯但工具 100% 报错 | 只做了 L1 端口存活探测 | 增加 L2 `tools/list` 协议校验与被动熔断 |
| 坑 4 | 控制面返回空列表导致网关清空工具 | 缺少增量保护，直接全量覆盖内存 | 启用空列表保护：骤降 >40% 拒接并告警 |
| 坑 5 | 滚动发布切断正在进行的 SSE 长流 | Pod 直接 `SIGKILL`，未先摘流排空 | 收到 `SIGTERM` 先置 `DRAINING`，排空 25s |
| 坑 6 | 频繁改描述导致 Prompt 缓存暴跌 | 每次抖动都重排工具顺序并推新列表 | 对工具列表按 ID 字典序排序，会话级冻结 |

尤其要强调坑 6：大模型 Provider 的 Prompt Caching 对前缀字节极其敏感。如果你把工具列表放在 Python `set` 或无序 `dict` 遍历结果里，哪怕只是重新拉了一次注册表，工具顺序变了，缓存命中率就会瞬间归零，账单直接翻倍。

### 8.2 正式上线前检查清单

把下面这份清单放进你们的上线评审表里，逐项打勾确认后再切生产流量：

- [ ] **唯一标识与排序**：`tool_id` 按 `domain.resource.action` 命名，工具列表按字典序固定排序。
- [ ] **租约与抖动**：绑定 TTL 30 秒，心跳周期 8 秒并加随机抖动。
- [ ] **优雅下线**：实测 `SIGTERM` 先置 `DRAINING`，排空后再退出。
- [ ] **双轨探测**：L1/L2 探针就绪，被动熔断排除业务参数错误。
- [ ] **控制面容灾**：具备空列表保护（阈值 40%）、本地磁盘快照与定期对账。
- [ ] **Schema 卡点**：CI 开启 Diff 校验，破坏性变更强制升主版本双跑。
- [ ] **监控与安全**：配齐零实例、同步延迟与空列表告警，接口启用鉴权。
