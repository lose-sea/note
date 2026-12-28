# MCP 服务端自动化测试实战：协议契约校验与故障注入演练

> 凌晨三点十四分，Agent 网关监控突然告警：单个排障工具调用耗时从 240ms 飙到 14 秒，重试队列堆积了 1,800 条请求。  
> 排查日志发现根因并不是模型幻觉，而是上游取数接口抖动后，我们的 MCP 服务端返回了一段非标准错误对象，客户端居然把它当成正常结果继续往下跑。  
> 从那天起我下定决心，把 MCP 服务端纳入像微服务一样的契约测试和故障注入体系，而不是上线前手工点几下就算过。

去年我们陆续把 14 个内部排障工具包装成了 MCP（Model Context Protocol）服务端，通过 STDIO 和 Streamable HTTP 两种传输方式接入自研 Agent 调度器。早期团队觉得 MCP 只是把现有 API 套一层壳，测试全靠写几条单测验证函数返回值，结果真正对联时各种协议边界问题集中爆发。

有一次工具描述里少写了一个必填字段，模型连续生成 6 轮非法参数；还有一次上游数据库抖动 4 秒，服务端直接挂死导致整个会话通道阻塞。这些教训让我意识到，MCP 服务端测试的核心根本不在业务函数本身，而在协议契约、传输边界和故障退化三条战线。

## 一、从一次线上工具调用雪崩说起

### 1.1 MCP 测试底座缺失

那次事故发生后我回放了完整抓包，问题链路非常清晰：客户端在 `initialize` 之后没有等待 `notifications/initialized` 就并发发出了 `tools/call`，我们的服务端没有做状态拦截，直接放行进入业务层。

业务层里查 SQLite 的连接池此时已被另一个慢查询占满，请求等了 30 秒直到 HTTP 网关超时。客户端认定是瞬态网络问题，按指数退避重试了 9 次，最终把单点故障放大成了整条调度链路雪崩。

复盘时我们翻遍了仓库，只有 12 个针对 Python 处理函数的普通单测，没有任何测试覆盖 JSON-RPC 帧格式、错误码规范、握手顺序和并发重入。换句话说，我们测的是一个普通库，而不是一个协议服务端。

### 1.2 测试金字塔重构

我重新设计了 MCP 服务端四层测试体系，核心原则是把协议层和业务层彻底解耦，82% 的用例跑在无网络环境中，把完整的端到端联调压缩到 10 分钟以内。

第一层是字段与 Schema 契约校验，校验 `tools/list` 输出的每一个工具定义和响应结构；第二层是无状态 Mock，把所有外部依赖替换成内存实现；第三层是全链路故障注入；第四层才是 STDIO 与 HTTP 真实传输验收。

```mermaid
flowchart LR
    A["工具清单快照"] --> B["契约校验层"]
    B --> C["内存Mock传输"]
    C --> D["故障注入演练"]
    D --> E["STDIO/HTTP联调"]
    E --> F["发布门禁"]
    G["上游DB/HTTP"] -.->|"协议隔离"| C
```

| 测试层级 | 触发方式 | 覆盖重点 | 单次耗时 | 缺陷拦截率 |
| --- | --- | --- | --- | --- |
| 单元测试 | 函数直调 | 参数解析与业务逻辑 | 0.4s | 22% |
| 契约测试 | JSON-RPC 回放 | Schema、错误码、握手状态 | 2.1s | 46% |
| 故障注入 | 混沌规则注入 | 超时、断连、并发锁冲突 | 18s | 24% |
| 端到端联调 | STDIO / HTTP | 跨进程帧边界与鉴权头 | 65s | 8% |

这套分层落地后，我们统计过去三个季度的线上故障，有 38 起属于协议或参数契约问题，其中 35 起都在合入主分支前被第二层拦住，平均修复成本从线上回滚的 4.5 人时降到了开发期 15 分钟。

## 二、协议握手与元数据契约校验

### 2.1 初始化状态机校验

MCP 基于 JSON-RPC 2.0 构建，但不同协议版本对能力协商的要求存在细微差异。我要求服务端在收到非 `initialize` 请求前，必须强制返回 JSON-RPC 错误码 `-32002`（Server not initialized），并且明确拒绝未协商就启用的采样或日志能力。

在测试用例里，我们重点校验 `protocolVersion` 协商逻辑，当前主版本对齐 `2025-03-26`，同时向下兼容 `2024-11-05`。若客户端请求了未知版本，服务端必须在 `initialize` 结果中返回自己支持的最高版本号，而不是直接抛 500 断开连接。

此外，每次握手完成后的能力对象必须显式声明 `tools`、`resources` 与 `logging` 开关。过去我们曾因为漏写 `tools.listChanged: false`，导致一个严格模式的客户端每 30 秒重复拉取一次工具清单，白白浪费了 12% 的本地 CPU。

### 2.2 工具清单 Schema 快照

MCP 服务端最脆弱的环节其实是工具描述本身。模型完全依赖 `name`、`description` 和 `inputSchema` 决定要不要调用以及怎么填参，一旦 schema 含有模糊类型或未限制 `additionalProperties`，模型就会胡编字段名。

我把 `tools/list` 的完整返回体落成 Git 受管的黄金快照文件。每次构建时比对字段结构：删除工具、改名、收窄枚举值或把可选参数改成必填，统统判定为破坏性变更并阻断合并；仅新增可选参数则生成告警提醒评审。

下面这段 pytest 用例同时校验 `initialize` 协商结果、工具命名规范和 JSON Schema 合法性，并检查描述长度不能超过 240 个字符，防止上下文膨胀。

```python
import re, jsonschema
from mcp_harness import spawn_in_memory_server

RE = re.compile(r"^[a-z][a-z0-9_]{2,63}$")

def test_contract():
    c = spawn_in_memory_server(protocol_version="2025-03-26")
    init = c.request("initialize", {"clientInfo": {"name": "ci"}, "capabilities": {}})
    assert init["result"]["protocolVersion"] == "2025-03-26" and "tools" in init["result"]["capabilities"]

    tools = c.request("tools/list", {})["result"]["tools"]
    assert 1 <= len(tools) <= 40
    for t in tools:
        assert RE.match(t["name"]), t["name"]
        assert 12 <= len(t["description"]) <= 240
        assert t["inputSchema"].get("additionalProperties") is False
        jsonschema.Draft202012Validator.check_schema(t["inputSchema"])
```

为了避免规则散落在脚本里，我把元数据准入条件沉淀成一份独立契约配置，供本地开发、CI 校验和发布流水线共享。所有阈值都来自近半年来 14 个 MCP 服务的线上踩坑统计，而不是拍脑袋拍出来的。

```yaml
# contracts/mcp_spec_rules.yaml
protocol:
  preferred: "2025-03-26"
  supported: ["2025-03-26", "2024-11-05"]
  reject_uninitialized_code: -32002
tools:
  name_pattern: "^[a-z][a-z0-9_]{2,63}$"
  max_description_chars: 240
  require_additional_properties_false: true
  max_output_schema_bytes: 8192
  forbidden_fields: ["__proto__", "constructor"]
timeouts:
  default_tool_ms: 15000
  hard_cap_ms: 45000
```

| 协议版本 | 协商策略 | 新增字段 | 兼容处理 |
| --- | --- | --- | --- |
| 2024-11-05 | 基础兼容 | 标准 tools/call | 完整支持 |
| 2025-03-26 | 默认首选 | 结构化输出、音频内容 | 默认返回新版本 |
| 未知未来版本 | 降级协商 | 忽略扩展项 | 返回最高支持版本 |
| 缺失版本字段 | 直接拒绝 | 无 | 返回 -32602 错误 |

## 三、无状态 Mock 与传输层隔离

### 3.1 伪造上游依赖边界

要让协议测试跑得又快又稳，第一步是把所有外部依赖挡在服务边界之外。我们为数据库查询、日志检索和配置中心统一抽出 Repository 接口，在测试进程里注入内存字典实现。

针对每条用例，Mock 层返回固定结构的假数据，并记录调用次数与入参快照。这样不仅能验证 MCP 协议封装是否正确，还能在断言里确认服务端有没有重复查库，避免出现一次工具调用触发 5 次全表扫描的隐蔽缺陷。

具体做法是在测试夹具里把上游响应延迟和行数写成可调参数。单测阶段统一设为 12ms 和 3 行，只有故障注入阶段才动态改成 3,000ms 或抛出连接异常，保证绝大多数用例在毫秒级完成。

### 3.2 内存传输零网络压测

很多团队测试 MCP 服务端喜欢起一个真实子进程再通过管道收发数据，这种方式启动慢、日志混杂，而且很难在并发用例里稳定控制时序。我改用双向内存队列直接拼接读写流，完全绕过网络栈和进程调度。

在内存传输模式下，我可以一边注入延迟，一边精确记录每一个 JSON-RPC 帧到达和返回的时间戳，误差控制在 0.2ms 以内。只有到了最后一层端到端阶段，才切到真实的 STDIO 与 HTTP 通道做帧边界回归。

下面这段测试夹具展示了如何用内存通道装配 MCP 服务端，并在测试内部直接对上游工具处理器打入受控延迟和错误。

```python
import asyncio as aio, time

class MockClient:
    def __init__(self, server, handler, delay=0.0):
        self.server, self.handler, self.delay = server, handler, delay
        self.seq, self.frames = 0, []

    async def call_tool(self, name, arguments, timeout=2.0):
        self.seq += 1
        req = {"jsonrpc": "2.0", "id": self.seq, "method": "tools/call",
        "params": {"name": name, "arguments": arguments}}
        self.frames.append(req)
        await aio.sleep(self.delay)
        t0 = time.perf_counter()
        try:
            data = await aio.wait_for(self.server.dispatch(req), timeout)
            return data, time.perf_counter() - t0
        except TimeoutError:
            return {"error": {"code": -32001}}, timeout
```

协议契约还必须固定响应体的信封格式。早期我们有个工具出错时直接把字符串塞进 `result`，模型误以为工具成功执行。后来统一强制约定：业务失败必须返回 `isError: true`，同时在 `content` 中给出机器可读的错误码和修复建议。

```json
{
  "jsonrpc": "2.0",
  "id": 17,
  "result": {
    "isError": true,
    "content": [
      {"type": "text", "text": "UPSTREAM_TIMEOUT: topology query exceeded 3000ms"}
    ],
    "structuredContent": {
      "error_code": "UPSTREAM_TIMEOUT",
      "retryable": true,
      "retry_after_ms": 800,
      "request_id": "req-9f2a41"
    }
  }
}
```

## 四、故障注入场景与混沌演练

### 4.1 延迟抖动与超时熔断

契约测试只能证明格式正确，真正决定系统韧性的是异常情况下的退化行为。我们在服务端引入了轻量级故障注入中间件，通过环境变量或测试专用 Header 启用，生产默认彻底关闭。

最常见的演练项是延迟抖动：我分别在 300ms、2.5s 和 8s 三个档位向上游注入延迟，观察 MCP 服务端的超时熔断是否准时触发。默认单次工具执行预算设为 3,000ms，超过后返回可重试的结构化错误，而不是让底层连接一直悬着。

还有一个容易忽略的细节是取消传播。当客户端发出 `notifications/cancelled` 时，服务端必须在 200ms 内中止下游查询并释放连接，否则 50 个并发取消就能把数据库连接池彻底打穿。

### 4.2 畸形载荷与断连恢复

除了慢故障，我们专门构造了一批畸形数据包：截断一半的 JSON 字符串、非法 UTF-8 字节序列、缺少 `id` 的通知消息、以及字段类型多套一层数组的入参。

服务端必须按 JSON-RPC 规范返回 `-32700` 解析错误或 `-32602` 参数无效错误，且无论收到什么垃圾字节，都不能抛未捕获异常导致进程退出。我们曾经因为一个未处理的 `UnicodeDecodeError`，让整个 STDIO 进程在收到含损坏字节的抓包日志时直接崩溃。

断连恢复演练同样重要。测试脚本会在服务端回传第 3 个流式内容块后注入 EOF 并杀死子进程，验证客户端不会把残缺 JSON 拼接进上下文，重新拉起连接后仍能正常完成新一轮握手。

```yaml
# chaos/fault_matrix.yaml
rules:
  - name: slow_upstream
    target: tools/call:query_topology
    inject: delay_ms:2500
    expect: {isError: true, error_code: "UPSTREAM_TIMEOUT"}
  - name: db_lock_storm
    target: tools/call:save_incident_note
    inject: sqlite_lock_ms:4200
    expect: {isError: true, error_code: "STORAGE_BUSY", retryable: true}
  - name: truncated_stream
    target: transport:stdio
    inject: drop_after_bytes:192
    expect: {rpc_error: -32700, process_alive: true}
  - name: cancel_propagation
    target: tools/call:export_audit
    inject: client_cancel_after_ms:150
    expect: {upstream_aborted_within_ms:200}
```

下面是一段极简的 STDIO 混沌脚本，用来向真实子进程喂入畸形 JSON 帧并确认进程存活，同时校验错误码是否严格符合 JSON-RPC 规范。

```bash
#!/usr/bin/env bash
set -euo pipefail

# 向真实 MCP STDIO 子进程发送截断帧并验证存活
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list"\n' \
  | timeout 5s ./bin/mcp-server --transport stdio > /tmp/mcp_out.json 2>/tmp/mcp_err.log || true

python3 - <<'PY'
import json
lines = [ln for ln in open("/tmp/mcp_out.json", encoding="utf-8") if ln.strip()]
assert lines, "server produced no error frame"
resp = json.loads(lines[0])
assert resp["jsonrpc"] == "2.0"
assert resp["error"]["code"] == -32700
print("OK: malformed frame rejected with -32700")
PY

grep -q "server ready" /tmp/mcp_err.log || true
```

| 故障类型 | 注入点 | 触发阈值 | 预期错误码 | 验收标准 |
| --- | --- | --- | --- | --- |
| 上游慢查询 | 工具处理器 | 延迟 2.5s | UPSTREAM_TIMEOUT | 3s 内返回且可重试 |
| SQLite 锁等待 | 存储层 | 持锁 4.2s | STORAGE_BUSY | 不阻塞其他只读工具 |
| 截断 JSON 帧 | STDIO 输入 | 192 字节截断 | -32700 | 进程存活且能继续握手 |
| 客户端取消 | 流式下载 | 150ms 后取消 | CANCELLED | 上游中止 ≤200ms |
| 超大参数载荷 | tools/call | 入参 >256KB | -32602 | 直接拒绝不分配大内存 |

## 五、数据层联调与并发锁测试

### 5.1 SQLite 写锁冲突演练

我们有几个偏轻量的 MCP 服务端用 SQLite 保存工单备注、操作审计和短时缓存，平时单请求完全没问题，问题出在 Agent 触发并发工具调用时。

一次压测里，8 个并发会话同时执行写入工具，SQLite 立刻抛出 `database is locked`，而原代码没有设置 `busy_timeout`，导致其中 5 个请求在 50ms 内直接失败。后来我统一开启 WAL 模式并把 `busy_timeout` 设为 5000ms，同时在测试里固化 8 路并发写入的压测用例。

并发测试的验收标准有两条：第一，8 路并发下零 `OperationalError` 泄露到协议层；第二，单次写入 P99 延迟不超过 180ms。一旦数据库确实在超时时间内拿不到锁，必须转换成 `STORAGE_BUSY` 的结构化错误返回给客户端。

### 5.2 幂等键与脏读验证

Agent 遇到网络抖动经常重试同一个 `tools/call`，如果服务端没有幂等保护，同一个工单会被写入三条重复记录。我们在工具入参契约里约定可选的 `idempotency_key`，并在测试中模拟前一次响应丢包后的重发。

验证方式很直接：同一个幂等键连续调用三次，断言数据库只落一条记录，且三次返回的 `structuredContent` 完全一致。同时检查并发重入时，第二次请求是否拿到了未提交的中间态数据，避免脏读污染模型判断。

为了在持续集成里快速定位锁竞争和重复写入，我们写了一条审计巡检 SQL，直接从影子库的审计表里筛出未按幂等键去重或等待超标的异常调用。

```sql
-- 检查影子测试库中重复执行与锁等待异常
SELECT tool_name,
       idempotency_key,
       COUNT(*) AS exec_count,
       MAX(lock_wait_ms) AS max_wait_ms,
       MAX(duration_ms) AS max_cost_ms
FROM mcp_call_audit
WHERE created_at >= datetime('now', '-10 minutes')
GROUP BY tool_name, idempotency_key
HAVING exec_count > 1
    OR max_wait_ms > 500
    OR max_cost_ms > 3000
ORDER BY max_wait_ms DESC
LIMIT 20;
```

## 六、契约漂移门禁与持续集成

### 6.1 快照基线自动比对

线上最隐蔽的回归往往不是报错，而是工具语义悄悄漂移。比如开发同学把 `limit` 字段默认值从 50 改成 200，所有单元测试照样通过，但接入后模型上下文被一次拉取直接撑爆。

为了抓住这类变更，我们在 CI 中对比当前 `tools/list` 与仓库里的黄金快照，按字段维度区分破坏性变更和兼容变更。只要新增了必填字段、修改了枚举集合或删除了原有工具，流水线直接红灯并附上具体 JSONPath 差异。

对于新增可选字段或放宽描述长度这类兼容改动，流水线允许通过但会生成评审提醒。过去两个月这套门禁累计拦截了 11 次高风险 schema 漂移，其中 3 次是开发误删了错误分支说明。

### 6.2 容器内隔离回归流水线

为了避免“我本地是好的”类问题，故障注入和契约测试全部跑在固定版本的测试容器里。镜像基于精简 Python 3.12 基础层，预安装 `jsonschema`、`pytest-asyncio` 和自研的 MCP 测试夹具，禁止在测试阶段访问公网。

整条流水线分为三关：第一关跑 2 秒级契约测试，失败立即短路；第二关跑 18 秒级故障注入和并发锁压测；第三关拉起真实 STDIO 子进程做 1 次完整生命周期冒烟。全流程控制在 90 秒以内，开发提交后 3 分钟内就能拿到反馈。

```dockerfile
# docker/mcp-test.Dockerfile
FROM python:3.12-slim-bookworm
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MCP_CHAOS_ENABLED=1 \
    MCP_TEST_TZ=UTC
WORKDIR /app
COPY requirements-test.txt .
RUN pip install --no-cache-dir -r requirements-test.txt \
    && useradd -m -u 10001 runner
COPY contracts ./contracts
COPY tests ./tests
COPY mcp_harness.py ./mcp_harness.py
USER runner
CMD ["pytest", "-q", "tests/", "--maxfail=1", "--timeout=30"]
```

| 变更类型 | 示例场景 | 严重级别 | 门禁动作 | 处理要求 |
| --- | --- | --- | --- | --- |
| 删除工具或字段 | 移除 `trace_id` 输出 | 阻断 | CI 失败 | 必须升主版本并通知调用方 |
| 收紧枚举或类型 | `env` 仅限 dev/prod | 阻断 | CI 失败 | 补充兼容映射或分段灰度 |
| 新增必填入参 | `tenant_id` 改必填 | 阻断 | CI 失败 | 改为可选并提供默认值 |
| 新增可选参数 | 增加 `page_size` | 告警 | 允许合并 | 需同步更新快照与文档 |

## 七、观测指标与回归验收基线

### 7.1 观测数据采集口径

测试本身如果不带观测，就只能知道“过没过”，不知道“退化多少”。我们在 MCP 协议入口统一埋入四类指标：握手耗时、工具调用耗时（区分业务执行与协议序列化）、JSON-RPC 错误码分布、以及取消传播延迟。

这里有个小坑，最初我们把工具业务耗时和 JSON 序列化耗时混在一起，排查时总以为是 SQL 慢，实测才发现一个 8MB 的返回对象在 Pydantic 校验和序列化阶段就吃了 410ms。

把指标拆开之后，问题立刻一目了然：序列化超过 15KB 的结果时，改用直接内存流式输出并裁剪冗余字段，协议层开销从 410ms 降到了 28ms。

### 7.2 验收基线与门禁阈值

每次发布前，流水线会把当前压测结果与最近 7 天基线做对比。如果工具 P99 耗时回退超过 15%，或者错误码 `-32603` 内部异常出现任意一条，都触发阻断。这样做虽然偶尔会挡住紧急发布，但通过热修绕过前必须留痕说明。

对于我们这套 14 个工具的战区，我最终把验收基线定为：契约快照零差异、故障注入 100% 按预期退化、8 并发写锁零异常、协议层序列化 P99 低于 60ms。

```mermaid
flowchart TD
    S["提交PR"] --> C1["契约快照比对"]
    C1 -->|"破坏性变更"| X["阻断合并"]
    C1 -->|"通过"| C2["故障注入演练"]
    C2 -->|"超时或崩溃"| X
    C2 -->|"全部通过"| C3["并发锁与幂等压测"]
    C3 -->|"P99超标"| X
    C3 -->|"通过"| OK["允许发布"]
```

| 观测指标 | 采集位置 | 告警阈值 | 阻断阈值 | 统计窗口 |
| --- | --- | --- | --- | --- |
| 握手 RTT | 传输层 | P99 > 120ms | P99 > 250ms | 5 分钟 |
| 协议序列化开销 | 编解码层 | P99 > 60ms | P99 > 120ms | 5 分钟 |
| 工具内部异常率 | JSON-RPC 错误码 | > 0.5% | > 2% | 3 分钟 |
| 取消传播延迟 | 调度器 | P95 > 150ms | P95 > 250ms | 5 分钟 |
| Schema 校验失败率 | 入参校验中间件 | > 1% | > 5% | 3 分钟 |

## 八、六个高频坑与上线检查清单

### 8.1 六个高频坑避雷

折腾完 14 个 MCP 服务后，我发现最容易反复踩坑的其实就集中在下面六个地方。很多故障不是不会写代码，而是对协议边界和客户端行为想当然。

| 高频坑 | 典型表现 | 触发原因 | 规避手段 |
| --- | --- | --- | --- |
| 未校验握手顺序 | 提前调用返回 500 断开 | 未实现未初始化状态拦截 | 强制状态机返回 -32002 |
| 错误包成正常结果 | 模型误判成功继续执行 | 异常未写入 `isError: true` | 统一错误信封与错误码枚举 |
| 描述过长或无约束 | 模型传错参、上下文暴涨 | Schema 缺少 `additionalProperties` | 快照门禁校验描述与类型 |
| 忘记取消传播 | 客户端取消但 DB 查询不退 | 后台任务未绑定取消令牌 | 400ms 级取消传播演练 |
| 重试缺少幂等键 | 同一工单被写多条记录 | 未去重直接执行写工具 | 幂等键唯一索引与回放校验 |
| 测试依赖真实网络 | CI 偶发失败、压测失真 | Mock 边界不清直连上游 | 全量内存传输加离线夹具 |

### 8.2 上线前检查清单

每次新 MCP 服务端准备接流量前，我都会按下面这份清单逐项打勾，任何一项没过就不允许挂到生产 Agent 调度器上。

- [ ] `tools/list` 已生成黄金快照，并确认所有工具名称匹配 `^[a-z][a-z0-9_]{2,63}$`。
- [ ] 所有工具 `inputSchema` 均已设置 `additionalProperties: false`，且通过 Draft 2020-12 校验。
- [ ] 已覆盖未握手请求、未知版本协商、畸形 JSON 帧、`notifications/cancelled` 四类协议用例。
- [ ] 故障注入覆盖上游超时、数据库锁等待、流式截断与超大入参，且全部返回规范错误码。
- [ ] 8 路并发写入压测通过，SQLite 开启 WAL、`busy_timeout=5000`，写工具具备幂等保护。
- [ ] 测试镜像内无外网依赖，契约与混沌回归总耗时低于 90 秒，可稳定接入 CI 门禁。

真正跑通这套体系后，我们线上由 MCP 协议边界引发的故障从季度 11 起降到了连续两个月为零。工具本身的质量固然重要，但把协议契约与异常退化变成可重复执行的自动化测试，才是 Agent 系统敢放心上生产的底气。
