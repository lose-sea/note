# MCP 进度通知与请求取消协议解析：progressToken 与异步中止语义

> 在 Model Context Protocol（MCP）架构中，工具调用与资源索引往往跨越数秒甚至数分钟。若缺乏标准化的进度反馈与异步中止通道，客户端在等待期间既无法感知任务推进状态，也难以在用户中断或超时发生时及时释放服务端算力。

## 一、MCP 异步通信模型与协议定位

MCP 以 JSON-RPC 2.0 作为核心消息交换格式，运行于 `stdio` 与 Streamable HTTP 等双向或全双工传输层之上。协议将交互报文严格划分为带标识的请求、对应响应以及无须应答的单向通知。

在 Streamable HTTP 传输模式下，会话通过 `Mcp-Session-Id` 请求头绑定上下文。服务端可在工具调用的响应 SSE 流中持续推送通知，而客户端的异步控制请求则通过独立 HTTP POST 并发投递。

标准请求依赖 `id` 字段完成请求与响应的精确配对，而状态上报与中止指令则通过 Notification（通知）报文独立流动。这种分离设计使控制信令能够穿透阻塞中的长耗时任务。

### 1.1 请求与通知的传输差异

在 JSON-RPC 2.0 语义下，普通请求在服务端返回 `result` 或 `error` 之前会持续占用调用方的等待上下文。若单次任务耗时超出固定超时阈值，单纯依赖传输层断连不仅丢失中间进度，还可能引发服务端孤儿进程残留。

为此，MCP 在基础协议之上引入了两个关键控制原语：`progressToken` 进度追踪机制与 `notifications/cancelled` 取消通知机制。两者均以单向通知形式投递，不额外产生往返确认延迟。

| 协议元素 | 报文类型 | 核心关联字段 | 期望应答 | 典型触发方 |
| --- | --- | --- | --- | --- |
| 请求元数据 `_meta` | Request | `progressToken` | 是（随主请求） | 调用方（Client/Server） |
| 进度通知 `notifications/progress` | Notification | `progressToken` | 否 | 执行方（Server/Client） |
| 取消通知 `notifications/cancelled` | Notification | `requestId` | 否 | 调用方（Client/Server） |
| 连通性探测 `ping` | Request | `id` | 是（空对象） | 任意一端 |

### 1.2 长耗时调用的阻塞困境

以大型代码仓静态分析或跨库检索工具为例，调用方发出 `tools/call` 后若长时间收不到任何字节回传，网关与客户端很难区分“后台正常计算”与“下游进程死锁”。

引入进度通知后，执行方可以在计算循环中周期性推送阶段性指标与状态摘要。同时，当调用方决定提前终止任务时，无需粗暴切断底层连接，而是通过异步取消协议显式宣告意图。

## 二、进度令牌分配与通知报文规范

MCP 进度机制采用“调用方声明令牌、执行方回传进度”的订阅模式。调用方在发起任意支持进度反馈的请求时，通过 `params._meta.progressToken` 注入唯一标识，建立跨异步帧的关联纽带。

并非所有请求都强制附带进度令牌。当请求未包含 `_meta.progressToken` 时，执行方应仅执行业务逻辑，不得主动发送无归属的进度通知。

### 2.1 令牌生成与唯一性约束

协议规范要求 `progressToken` 必须为字符串或整数类型，且在同一会话周期的所有活跃请求中保持全局唯一。若不同并发请求复用了相同的令牌值，前端界面将出现进度条回跳或状态文本错乱。

工程实现中通常采用单调递增整型序列或结合请求编号的短字符串作为令牌，例如 `tok-42-idx`。以下为携带进度令牌的请求报文以及对应的进度通知报文格式示例：

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "tools/call",
  "params": {
    "name": "index_repository",
    "arguments": {"repo": "core-engine"},
    "_meta": {"progressToken": "tok-42-idx"}
  }
}
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "tok-42-idx",
    "progress": 120,
    "total": 400,
    "message": "已完成 120/400 个源文件语法树解析"
  }
}
```

### 2.2 进度字段与单调递增要求

在 `notifications/progress` 报文参数中，`progress` 字段为必填数值（支持整数或浮点数），协议强制要求同一 `progressToken` 下的后续 `progress` 值必须严格大于前序值。单调递增约束使接收端能够直接丢弃或告警乱序帧。

`total` 字段属于可选数值，用于表达任务已知的总体工作量。当执行方在动态分页检索或流式生成场景中无法预知总量时，应当省略 `total` 字段，仅持续递增 `progress` 并配合 `message` 字段描述当前阶段。

若上游工具内部包含多个异构子阶段（例如先拉取文件再执行向量切分），可采用归一化浮点进度（如 `0.0` 到 `1.0`）或按阶段分配固定权重区间，保证跨阶段切换时进度数值依然严格递增。

需要注意的是，MCP 的进度通知具有双向适用性。不仅客户端调用工具时可接收服务端进度，当服务端反向发起 `sampling/createMessage` 采样请求时，同样可以携带令牌接收客户端的上报进度。

## 三、请求取消报文与中止边界条件

当用户主动点击停止生成、上游会话关闭或客户端等待超时时，调用方需要向执行方发送 `notifications/cancelled` 通知，通知方法名与参数结构在协议层高度精简。

请求取消属于尽力而为（Best-Effort）的异步语义。协议并不保证执行方在收到取消通知的瞬间立即停止所有指令，而是要求执行方尽快中断后续计算并回收关联子任务。

### 3.1 取消通知格式与禁用范围

`notifications/cancelled` 的 `params` 对象包含必填字段 `requestId` 与可选字段 `reason`。其中 `requestId` 必须与待中止请求的 JSON-RPC `id` 类型和取值完全一致，不得发生整型与字符串隐式错配。

以下为合法取消通知及参数校验失败时的典型协议结构对照，同时展示需避免混用的错误状态结构：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/cancelled",
  "params": {
    "requestId": 42,
    "reason": "upstream_timeout_exceeded"
  }
}
{
  "jsonrpc": "2.0",
  "id": 42,
  "error": {
    "code": -32602,
    "message": "Invalid progressToken or requestId type"
  }
}
```

在协议边界上，MCP 明确规定客户端不得对 `initialize` 握手请求发送取消通知。握手阶段负责协商协议版本与双方能力集，若在握手未完成前取消该请求，会话将直接进入不可恢复状态，应直接关闭传输通道。

此外，取消语义与批量请求（Batching）结合时需保持粒度隔离。若一个 JSON-RPC 批处理数组包含多条请求，每条独立子请求仍拥有各自的 `id`，`notifications/cancelled` 仅能针对单个具体 `requestId` 生效。

### 3.2 未知请求与幂等忽略原则

由于网络延迟或并发调度，执行方收到 `notifications/cancelled` 时，对应 `requestId` 的任务可能早已执行完毕，甚至根本不存在于当前活跃表中。

协议要求执行方在遇到未知或已完成 `requestId` 时必须静默忽略该取消通知，严禁向调用方返回 JSON-RPC 错误报文。将取消通知设计为幂等且无应答的机制，可以从根本上消除双方为确认取消结果而陷入二次交互死锁的风险。

## 四、并发状态机与消息竞态处理

在全双工通信链路中，“执行方发出最终结果”与“调用方发出取消通知”两个动作可能同时在传输管道中相向而行。理解状态流转与竞态窗口是实现高可靠 MCP 运行时的关键。

若状态机缺少竞态兜底逻辑，调用方在发出取消指令后仍收到延迟抵达的成功响应，可能会错误地将已作废的工具输出注入后续大模型上下文。

### 4.1 任务全生命周期状态流转

在标准运行时实现中，一个支持进度与取消的请求需要同时维护执行态与控制态。执行方内部至少区分排队待处理、运行中、正常完成与已中止四种核心状态，并在状态切换点设置原子检查。

以下状态流程图描述了请求从发起、进度上报到取消触发及竞态分支的完整流转路径：

```mermaid
flowchart TD
    A["发起请求 (含 progressToken)"] --> B["任务入队与注册 (Pending)"]
    B --> C["执行阶段 (Running)"]
    C -->|周期推进| D["发送 notifications/progress"]
    D --> C
    C -->|正常结束| E["生成 JSON-RPC Response"]
    C -->|收到 notifications/cancelled| F["触发中止信号 (Cancelling)"]
    F -->|清理子资源| G["进入 Cancelled 终态并抑制响应"]
    E -->|与取消报文交叉抵达| H["调用方丢弃滞后响应 (Race)"]
```

### 4.2 双向传输与竞态丢弃机制

一旦调用方在本地发出 `notifications/cancelled`，本地请求挂起表应立即将对应 `requestId` 标记为已中止或直接移除等待 Future。此后即便传输层读取到该 `requestId` 的响应报文，也应直接丢弃而不触发业务回调。

如果调用方框架在发出取消后仍需要记录指标，可将已注销的 `requestId` 短期保留在带过期时间的环形缓存（例如 TTL 30 秒）中，以便将迟到的响应识别为“取消后抵达”而非“未知 ID 异常”。

同样地，执行方在真正写入正常响应前，应先原子检查任务是否已被标记为取消。若取消标志已置位，执行方应当放弃发送响应报文，避免冗余载荷占用传输带宽。

| 竞态场景 | 触发时序特征 | 调用方合规动作 | 执行方合规动作 |
| --- | --- | --- | --- |
| 调度前取消 | 任务尚在队列未启动 | 清理等待 Future 与令牌 | 移出队列并跳过执行 |
| 执行中取消 | 正在运行 I/O 或子进程 | 停止接收后续进度帧 | 触发异步信号并抑制响应 |
| 响应交叉竞态 | 响应发出同时收到取消 | 丢弃迟到响应并释放上下文 | 静默忽略已完成 ID 的取消 |
| 重复取消投递 | 同一 ID 收到多次通知 | 保持幂等清理逻辑 | 仅首次生效后续直接忽略 |

在 `stdio` 管道模式下，所有控制通知与业务响应共享同一标准输出流。任何写入线程或协程必须通过互斥锁保证单条完整 JSON 换行输出，防止进度帧与响应帧交织引发对端 JSON 解析崩溃。

## 五、服务端任务注册与协作式取消

服务端是进度通知的生产者与取消通知的消费者。在 Python `asyncio` 等协程运行时中，实现可靠中止的核心在于维护一张线程或协程安全的活跃任务注册表，并将取消信号层层透传至底层阻塞操作。

仅捕获外层异常而不清理子进程或网络连接，会导致服务端在收到取消请求后依然持续消耗 CPU 与外部 API 配额。

### 5.1 活跃任务表与信号传播

当服务端分派请求处理函数时，应将当前 `asyncio.Task` 以 `request_id` 为键存入注册字典，并在 `finally` 块中无条件剔除该条目。收到 `notifications/cancelled` 时，调度器依据 `requestId` 查表并调用 `task.cancel()`。

以下 Python 示例展示了具备异常隔离与自动注销能力的活跃任务注册器：

```python
import asyncio
from typing import Dict

class InflightRegistry:
    def __init__(self) -> None:
        self._tasks: Dict[str | int, asyncio.Task] = {}

    def register(self, req_id: str | int, task: asyncio.Task) -> None:
        self._tasks[req_id] = task
        task.add_done_callback(lambda _: self._tasks.pop(req_id, None))

    def cancel(self, req_id: str | int) -> bool:
        task = self._tasks.get(req_id)
        if task is None or task.done():
            return False
        task.cancel()
        return True
```

当工具内部调用 `subprocess` 或第三方 HTTP SDK 时，任务协程在捕获 `asyncio.CancelledError` 后，需显式终止子进程树（例如发送 `SIGTERM`）并关闭连接池句柄，随后直接结束协程而不向协议层返回常规结果。

在涉及外部数据库或向量库的长查询工具中，单纯取消 Python 协程并不会自动中断远端数据库引擎的扫描线程。服务端需要在清理钩子中调用驱动层的中断接口（如 `connection.cancel()`）或预先绑定语句级超时上限。

对于派生了外部 CLI 工具的子进程场景，建议在创建进程时启用独立进程组（`start_new_session=True`），这样在收到取消信号时可以通过 `os.killpg` 一次性回收父子全部派生进程，杜绝孤儿进程长期驻留内存。

### 5.2 进度节流与锁保护写入

在密集计算循环中若每处理一条记录都触发一次 `notifications/progress`，高频 JSON 序列化与管道写入将迅速拖垮事件循环。服务端应当在进度发送器内建节流阀与单调性校验器。

以下示例实现了一个结合时间窗口节流、单调递增检查与写锁保护的进度上报器：

```python
import asyncio, json, time

class ProgressThrottler:
    def __init__(self, tok, send_fn, gap=0.2):
        self.tok, self._send, self._gap = tok, send_fn, gap
        self._ts, self._val, self._lock = 0.0, -1.0, asyncio.Lock()

    async def report(self, val, total=None, msg=""):
        now = time.monotonic()
        if val <= self._val or (now - self._ts < self._gap and val != total):
            return
        async with self._lock:
            self._val, self._ts = val, now
            p = {"progressToken": self.tok, "progress": val}
            if total is not None: p["total"] = total
            if msg: p["message"] = msg
            await self._send(json.dumps({"jsonrpc": "2.0", "method": "notifications/progress", "params": p}))
```

该节流逻辑对终点进度 `val == total` 放行豁免，确保调用方在任务完成前总能收到 `100%` 的收尾通知，同时避免中间帧泛滥。

## 六、客户端超时联动与令牌回收

对于 MCP 客户端（Host 或 Agent 编排器）而言，`progressToken` 不仅服务于前端进度渲染，更承担着“活性探针”的职责。合理结合进度回调与超时控制，可以显著降低长链路工具调用的误杀率。

若客户端缺乏独立的超时分层策略，要么将全局超时设得过大导致故障感知迟钝，要么设得过小造成正常大模型或数据管道任务频繁中断。

### 6.1 动态重置超时与上限熔断

成熟的客户端通常采用双层超时模型：第一层为“静默空闲超时（Inactivity Timeout）”，每当收到关联 `progressToken` 的合法进度通知且数值有效递增时，即刷新该计时器；第二层为“绝对上限超时（Hard Deadline）”，防止陷入死循环的任务无限续期。

如果执行方只持续发送相同 `progress` 数值的伪心跳，客户端应当在校验单调性失败后拒绝重置空闲计时器，从而准确识别假活故障。

对于确需维持长连接但阶段内无法量化内部步数的后台计算任务，服务端应使用基于空对象的 `ping` 心跳探测链路存活，而不应通过伪造重复 `progress` 数值来欺骗空闲超时器。

### 6.2 回调路由与资源清理闭环

客户端在发出请求前需同时注册两个路由表项：基于 `id` 的响应 `Future` 表与基于 `progressToken` 的进度回调函数表。无论请求最终正常完成、抛出异常还是被外部协程取消，都必须在 `finally` 块中清理两张表。

以下 Python 示例演示了客户端如何将取消传播、通知发送与令牌回收整合为安全闭环：

```python
import asyncio, uuid

async def invoke_mcp(send, wait, cbs, method, params, cb):
    rid = uuid.uuid4().hex[:8]
    tok = f"pt-{rid}"
    fut = asyncio.get_running_loop().create_future()
    wait[rid], cbs[tok] = fut, cb
    params.setdefault("_meta", {})["progressToken"] = tok
    try:
        await send({"jsonrpc": "2.0", "id": rid, "method": method, "params": params})
        return await fut
    except asyncio.CancelledError:
        await send({"jsonrpc": "2.0", "method": "notifications/cancelled", "params": {"requestId": rid}})
        raise
    finally:
        wait.pop(rid, None)
        cbs.pop(tok, None)
```

在 `except asyncio.CancelledError` 分支中，若发送取消通知本身需要短暂异步 I/O，在高并发关键路径上可配合 `asyncio.shield` 或短超时保护，防止取消通知发送阻塞外层任务回收。

同时，当传输底层因对端进程意外崩溃而断开时，客户端读循环应遍历当前 `wait` 字典，对所有尚未完成的 `Future` 统一注入连接断开异常，避免上层调用协程发生永久挂起。

## 七、节流计算模型与网关传输配置

在评估进度通知对链路吞吐与网关缓冲的影响时，需要结合具体参数建立定量边界，同时确保中间网络组件不会将流式通知缓存至连接结束。

以下以假设输入进行推导演示，用于说明未节流与节流策略在带宽和事件循环唤醒次数上的量级差异。

### 7.1 假设场景的节流开销推导

假设一个批处理工具需遍历 `N = 10,000` 个数据分片，总耗时为 `T = 20 秒`（即平均处理速率为 `500 分片/秒`），且假设单条 `notifications/progress` 报文经过 UTF-8 JSON 序列化与换行封装后平均大小为 `S = 180 字节`。

在完全不设节流的策略下，任务将发出 `10,000` 条通知，产生总控制流量 `10,000 * 180 = 1,800,000 字节`（约 `1.72 MB`），并触发 `10,000` 次异步写唤醒。

若改用 `200 毫秒` 固定时间窗口节流，在 `20 秒` 内最多发出 `20 / 0.2 = 100` 条通知，总控制流量降至 `100 * 180 = 18,000 字节`（约 `17.6 KB`），开销降低至原方案的 `1%`。

| 节流策略（基于假设输入演示） | 20秒通知总帧数 | 序列化总载荷 | 写入唤醒次数 | 适用任务特征 |
| --- | --- | --- | --- | --- |
| 无节流逐项上报 | 10,000 帧 | 1,800,000 B | 10,000 次 | 仅限总步数极小任务 |
| 200ms 固定时间窗口 | 100 帧 | 18,000 B | 100 次 | 步数庞大且耗时均匀 |
| 5% 步长或 500ms 兜底 | 20~40 帧 | 3,600~7,200 B | 20~40 次 | 需兼顾离散阶段与活性 |

### 7.2 反向代理与审计日志存储

当 MCP 服务通过 Streamable HTTP 或 SSE 协议经由反向代理暴露时，代理服务器默认的响应缓冲（Buffering）会截留服务端推送的 `notifications/progress` 帧，导致客户端长期收不到任何进度更新直至空闲超时触发 `notifications/cancelled`。

以下 Nginx 配置片段演示了针对 MCP 流式端点的无缓冲透传参数与长读取超时设置：

```nginx
location /mcp/ {
    proxy_pass http://mcp_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    add_header X-Accel-Buffering no;
    chunked_transfer_encoding on;
    proxy_read_timeout 300s;
}
```

此外，为了事后分析工具调用被取消的根本原因与进度延迟分布，服务端可将每次请求的控制事件写入结构化审计表。以下 SQL 示例定义了追踪表结构及高频取消原因统计查询：

```sql
CREATE TABLE mcp_rpc_audit (
    request_id VARCHAR(64) PRIMARY KEY,
    progress_token VARCHAR(64),
    method_name VARCHAR(64) NOT NULL,
    status VARCHAR(24) NOT NULL,
    cancel_reason VARCHAR(128),
    progress_frames INT DEFAULT 0,
    duration_ms INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

SELECT method_name, cancel_reason, COUNT(*) AS cancel_cnt
FROM mcp_rpc_audit
WHERE status = 'cancelled'
GROUP BY method_name, cancel_reason
ORDER BY cancel_cnt DESC;
```

在本地联调或回归验证阶段，可以通过标准输入管道向基于 `stdio` 的 MCP 服务端连续投喂初始化请求、带令牌的工具调用以及取消通知，观察输出流中是否在取消到达后立刻停止产生进度帧：

```bash
cat <<'EOF' | python -m mcp_demo_server
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"cli","version":"1.0"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"long_scan","arguments":{},"_meta":{"progressToken":"t-2"}}}
{"jsonrpc":"2.0","method":"notifications/cancelled","params":{"requestId":2,"reason":"verify_abort"}}
EOF
```

通过观测输出流是否出现 `id=2` 的结果帧以及进度通知是否随之截断，即可在无复杂 UI 环境下确定性验证取消通道的有效性。

在自动化回归测试套件中，建议将“取消后响应静默时间”与“进程退出后残留文件句柄数”纳入断言指标，确保异步中止机制在迭代升级过程中不会出现资源泄漏退化。

## 八、核心要点总结与上线检查清单

MCP 的 `progressToken` 与 `notifications/cancelled` 共同构成了异步长耗时任务的双向控制平面。正确理解两者的单向通知本质、单调性要求与竞态边界，是保障 Agent 工具调用体系稳定运行的基础。

### 8.1 协议机制核心技术要点

1. 进度订阅由调用方在 `params._meta.progressToken` 发起，令牌必须在活跃会话内唯一，服务端不可对未携带令牌的请求主动推送进度。
2. 进度通知 `notifications/progress` 必须保证同一令牌下 `progress` 严格单调递增，未知总量时省略 `total` 字段而非填入估算负值。
3. 取消通知 `notifications/cancelled` 仅适用于已发出的普通请求，严禁用于 `initialize` 阶段，且执行方对未知或已完成 `requestId` 必须保持静默幂等忽略。
4. 竞态窗口下，调用方发出取消后应立刻废弃本地等待句柄并丢弃迟到响应，执行方确认取消后应中断子资源并抑制正常结果回写。

### 8.2 生产环境上线检查清单

1. 传输序列化校验：确认 `stdio` 管道写入已加互斥锁，不会发生进度帧与响应帧拼接损坏 JSON 格式；HTTP/SSE 网关已关闭 `proxy_buffering`。
2. 节流与配额保护：确认服务端进度通知已配置时间或步长节流，避免高频迭代打满消息通道；确认接收端仅在 `progress` 严格递增时刷新空闲超时。
3. 内存与进程防泄漏：确认客户端在 `finally` 块中无条件注销 `progressToken` 与 `requestId` 映射；确认服务端捕获 `CancelledError` 后能级联终止子进程与外部连接。
4. 审计与可观测性：确认已记录 `request_id`、`progress_token`、`cancel_reason` 与取消前后的帧数变化，便于定位上游主动中断与网关超时问题。
