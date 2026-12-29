# MCP 服务端异步任务实战：长时间作业提交与轮询

> 上线第三周，一个原本在本地跑得飞快的音视频质检 MCP 工具突然在 Agent 里频繁报读超时。
>
> 单次转码加抽帧要跑 85 秒，而客户端默认 30 秒就把请求掐断，重试逻辑又把同一个任务重复提交了三遍。
>
> 这篇文章记录我如何把 MCP 工具改造成「提交拿句柄、轮询查进度、支持取消与续读」的异步任务体系，以及踩过的六个生产坑。

## 一、同步阻塞调用的超时困局

### 1.1 一次转码超时引发的重放

事故发生在灰度第二天的下午两点。Agent 调用 `video_audit` 工具处理一段 1.8GB 的会议录像，后端依次做 FFmpeg 抽帧、OCR 识别与摘要生成，正常耗时 45 到 110 秒。

问题在于 MCP 客户端默认读超时只有 30 秒。第一次请求在第 30 秒被强制断开，Agent 框架判定网络抖动并自动重试 2 次，服务端瞬间起了 3 个 FFmpeg 子进程。

宿主机 CPU 直接打满 100%，磁盘顺序写飙到 420MB/s，三次请求全部超时。更糟的是客户端拿不到 task_id，重试时也无法去重，白白浪费了整台机器的算力。

这次事故让我定下一条硬规矩：**任何 P95 耗时超过 10 秒的 MCP 工具，都不应该同步返回结果**。异步化不是锦上添花，而是防止级联雪崩的底线。

### 1.2 为什么不用长连接硬撑

团队里第一时间有人提议：把客户端 read timeout 调到 300 秒不就行了？或者干脆用 SSE 保持长连接推送进度。我分别压测了两小时，结论是这些方案治标不治本。

Nginx 与云负载均衡默认 60 秒空闲断连，超过 300 秒的接口很容易被运维中间件一刀切掉。Agent 往往并发发起十几个工具调用，长连接会把连接池占死。

真正致命的是断线恢复。客户端进程崩溃后，服务端感知不到会话已经结束，后台作业继续吃满内存；反过来客户端重连又得从头查询，缺少统一任务句柄。

| 方案 | 首次响应耗时 | 断线恢复能力 | 网关超时敏感度 | 服务端资源占用 | 适用场景 |
|---|---|---|---|---|---|
| 同步直连 | 与作业同长 | 无，只能重跑 | 极高 | 单请求占满工作线程 | 10 秒内轻量计算 |
| 异步提交+轮询 | 小于 200ms | 凭 task_id 续查 | 低 | 短暂持有，可过期回收 | 30 秒到 30 分钟批处理 |
| HTTP 长轮询 | 最长 25 秒 | 较好 | 中 | 挂起工作线程等待 | 交互式中等延迟查询 |
| SSE 服务端推送 | 小于 500ms | 需 Last-Event-ID | 高，60 秒空闲断 | 长连接驻留内存 | 实时增量日志流 |
| 回调 Webhook | 立即 | 需签名与去重 | 低 | 无驻留进程 | 跨系统异步通知 |

### 1.3 异步改造的三条硬约束

最终我给异步任务协议定了三条硬约束，后续所有接口都围着它们转。

第一，提交接口必须在 200ms 内返回任务句柄，且响应体控制在 2KB 以内。第二，任务句柄必须持久化，服务重启后仍能按 task_id 查到最新状态与结果位置。

第三，客户端断开连接不得导致后台作业被误杀，只有显式调用取消接口才会停止执行。这三条把长耗时计算从请求生命周期里彻底解耦了出来。

在落地形态上，我们把工具契约拆成了 `submit_video_audit`、`get_job`、`cancel_job` 三个独立工具，而不是塞进一个带 `action` 字段的大工具里。实测拆开后，模型选错参数的概率下降了约四成，调用链也更容易在日志里追踪。

提交成功时除了 task_id，我们还会在文本提示里明确告诉 Agent「2 秒后再调用 get_job」，相当于在工具描述里替模型写好下一步动作，避免它当场连续重试三次把配额打空。

```mermaid
sequenceDiagram
    participant A as Agent客户端
    participant G as MCP网关
    participant W as 任务执行器
    participant R as Redis状态库
    A->>G: submit_job(指纹+幂等键)
    G->>R: SETNX 幂等槽并写任务记录
    G-->>A: 202 task_id + poll_after_ms
    W->>R: 拉取待执行任务并续租
    W-->>R: 心跳 + progress 0~100
    loop 指数退避轮询
        A->>G: get_job(task_id, cursor)
        G->>R: 读状态与增量日志
        G-->>A: running + 进度片段
    end
    W-->>R: succeeded + result_uri
    A->>G: get_job(task_id)
    G-->>A: result_uri + 结果摘要
```

## 二、异步作业协议与状态模型

### 2.1 任务生命周期状态定义

协议设计的第一步不是写接口，而是把状态枚举定死。我们的任务只有六个状态，每个状态都有明确的进入条件和退出动作。

我坚持保留 `cancelling` 这个中间态。原因很实际：FFmpeg 子进程收到 SIGTERM 到真正退出并删完临时分片，需要 2 到 5 秒，直接把状态标成 `cancelled` 会让调用方过早释放共享目录。

| 状态码 | 含义 | 是否终态 | 允许迁移 | 推荐 retryable |
|---|---|---|---|---|
| queued | 已受理待调度 | 否 | running, cancelled | 否 |
| running | 执行中并上报心跳 | 否 | succeeded, failed, cancelling | 否 |
| cancelling | 已发取消待回收 | 否 | cancelled, failed | 否 |
| succeeded | 正常完成并产出结果 | 是 | 无 | 否 |
| failed | 异常终止含错误码 | 是 | 无，新建任务重跑 | true |
| cancelled | 人工取消且清理完毕 | 是 | 无 | 否 |

失败任务一律不可原地改回 `queued`，这一点吃过亏。早期为了省事做过原地重排，结果同一个 task_id 的日志混在一起，排查时根本分不清第一次死在抽帧还是第二次死在 OCR。

### 2.2 响应结构的最小字段集

轮询响应我刻意保持扁平精简，只保留 Agent 判断下一步动作真正需要的字段。

```json
{
  "task_id": "job_9f3a2c8e4b10",
  "status": "running",
  "idempotency_hit": false,
  "progress": 47,
  "stage": "frame_extract",
  "poll_after_ms": 2000,
  "lease_expire_at": "2026-12-28T12:30:00Z",
  "log_cursor": "c_0042",
  "result_uri": null
}
```

我们没有把完整结果塞进轮询响应。实测超过 16KB 的 JSON 会被部分 Agent 框架截断，导致工具调用参数解析失败。完成后的产物统一放对象存储，通过 `result_uri` 返回带签名的短链。

另一个容易被忽略的字段是 `poll_after_ms`。它把轮询节奏的控制权从客户端收回到服务端，后面第五节会讲它如何把 Redis 读 QPS 压下来近九成。

错误码体系同样需要提前约定。我们只用四个业务错误码：`TASK_NOT_FOUND` 表示句柄无效或已过期，调用方不应重试；`RESULT_PENDING` 表示终态尚未落盘，允许 2 秒后复查；`INVALID_CURSOR` 表示游标超期，需要带空游标重读最近日志；`RATE_LIMITED` 表示查询过频，必须遵循下发的退避时间。

这样约定的好处是 Agent 不必解析一长串人类可读报错。模型只要看到错误码就能决定是等一会还是直接终止，极大减少了「无限试错」导致的额外 Token 消耗。

## 三、任务提交接口的幂等设计

### 3.1 幂等键与任务指纹生成

光有异步协议还不够，如果客户端超时重试仍然会建出两条重复任务。所以提交接口必须带幂等键，并且服务端要校验请求内容是否一致。

我们的做法是客户端传 `Idempotency-Key`，服务端再根据租户、工具名和规范化后的参数算出一个 24 位任务指纹，两者共同决定是否命中旧任务。

```python
import hashlib, json

def build_fingerprint(tenant_id: str, tool: str, payload: dict) -> str:
    canon = json.dumps(payload, sort_keys=True, separators=(",", ":"))
    raw = f"{tenant_id}|{tool}|{canon}".encode("utf-8")
    return hashlib.sha256(raw).hexdigest()[:24]

def acquire_task_key(redis, idem_key: str, fingerprint: str, ttl: int = 86400):
    slot = f"idem:{idem_key}"
    if redis.set(slot, fingerprint, nx=True, ex=ttl):
        return fingerprint, True
    existing = redis.get(slot)
    if existing and existing.decode() != fingerprint:
        raise ValueError("IDEMPOTENCY_CONFLICT")
    return existing.decode(), False
```

注意 `json.dumps` 必须带 `sort_keys=True` 且去掉多余空格。早期有客户端把字段顺序换了一下，指纹就算出两个不同值，幂等形同虚设。

### 3.2 重复提交的冲突处理策略

当幂等键命中且指纹完全一致时，服务端直接返回原来的 task_id，并在响应里标出 `idempotency_hit: true`，不新建作业。

当幂等键相同但指纹不一致时，必须返回 409 冲突，提示调用方重新生成幂等键。如果服务端心软覆盖旧任务，就可能导致原本正在跑的大作业被人无感知顶掉。

幂等键的过期时间设为 24 小时，比我们允许的最长单任务生命周期 2 小时高出整整一个数量级。这个倍数为的是覆盖客户端离线重试与人工补查的窗口。

## 四、任务存储与状态机持久化

### 4.1 Redis 轻量任务表设计

早期我们拿进程内字典存任务进度，结果每次滚动发布都会丢失正在运行的任务句柄。统计下来一天发版 4 次，大约 18% 的查询在发布后返回「任务不存在」。

后来改成 Redis Hash 存热状态，每个任务一个 `job:<task_id>` 键，TTL 设为 2 小时，同时把完整审计落库、大产物落对象存储。这样一次轮询就是一次 O(1) 的 HGETALL，延迟稳定在 0.6ms 以内。

为什么不用业务数据库直接顶轮询？压测显示每秒 600 次查询时，关系库连接池先告急，P99 从 4ms 恶化到 180ms。Redis 顶住 3000 QPS 时单核占用才 35%。

### 4.2 原子状态跃迁脚本设计

多 Worker 并发抢单时，先 GET 再 SET 的写法一定会出问题。两个执行器同时读到 `queued`，就会把同一个视频跑两遍，造成 CPU 翻倍与结果互相覆盖。

所有状态变更我们都收敛到一份 Lua 脚本里，靠 Redis 单线程执行保证比较并交换的原子性。

```lua
-- 原子检查任务归属并推进状态
local key = KEYS[1]
local expect = ARGV[1]
local target = ARGV[2]
local worker = ARGV[3]
local cur = redis.call('HGET', key, 'status')
if not cur then
  return -1
elseif cur ~= expect then
  return 0
end
redis.call('HSET', key, 'status', target, 'worker', worker, 'updated_at', ARGV[4])
redis.call('EXPIRE', key, 7200)
return 1
```

脚本返回三种结果：-1 表示任务记录不存在，0 表示当前状态与期望不符，1 表示迁移成功。执行器抢单用 `queued` 迁到 `running`，取消用 `running` 迁到 `cancelling`。

踩过的唯一坑是脚本里不能出现随机数与本地时间，否则主从复制或脚本缓存会出现行为不一致。时间戳必须由调用方作为 `ARGV` 传入。

Redis 内存治理也不能掉以轻心。我们单个任务 Hash 含状态、阶段、心跳、游标等十几个字段，平均约 1.1KB，稳态 10 万条任务会吃掉 110MB。如果集群误配了 `allkeys-lru` 淘汰策略，压力上来时正在查询的任务键会被静默驱逐，表现为随机返回任务不存在。

所以线上集群单独划了任务逻辑库并锁定 `noeviction` 策略，同时把完整任务快照异步写入 MySQL 审计表，Redis 只做两小时热缓存。真发生驱逐或重启，网关也能从审计表回源重建热状态，保证查询链路不断档。

## 五、轮询策略与退避参数调优

### 5.1 指数退避与随机抖动参数

固定 1 秒轮询看似简单，但面对 20 分钟的任务会白打 1200 次空查询。全部任务共用同一节奏还会在整点出现尖峰，因为大量客户端几乎同时启动。

我们改用分级指数退避，并给每次等待加 ±25% 的随机抖动，把同步流量打散到不同时间槽。

```yaml
poll_policy:
  initial_ms: 1000
  multiplier: 1.8
  cap_ms: 15000
  jitter_ratio: 0.25
  max_wait_sec: 1800
  terminal_on_timeout: false
  server_hint_override: true
```

| 作业预计时长 | 初始间隔 | 退避倍率 | 间隔上限 | 抖动比例 |
|---|---|---|---|---|
| 30 秒以内 | 500ms | 1.5 | 3 秒 | ±20% |
| 30 秒到 3 分钟 | 1000ms | 1.8 | 15 秒 | ±25% |
| 3 分钟到 30 分钟 | 2000ms | 2.0 | 30 秒 | ±30% |
| 超过 30 分钟 | 5000ms | 2.0 | 60 秒 | ±30% |

实测改成这套策略后，单任务平均轮询次数从 412 次降到 68 次，集群整体查询 QPS 下降约 74%。`terminal_on_timeout: false` 也很关键，客户端等满 1800 秒只报等待超时，绝不发取消，避免误杀仍在正常转码的作业。

### 5.2 长轮询与短轮询的取舍

如果完全不做长轮询，交互式场景下 1 秒一次查询带来的等待感仍然偏明显。我们在网关加了一个可选参数 `wait_sec`，允许客户端最多挂起 15 秒。

但上限绝不能超过 25 秒。Nginx 默认 `proxy_read_timeout` 是 60 秒，可云上七层网关常在 30 秒就回收空闲连接，设 25 秒能留出 5 秒余量，避免网关先断而应用层还在组装响应。

客户端轮询循环也要做好异常兜底，网络短暂抖动时按退避继续重试，遇到终态立即返回，不把无限循环写死在业务代码里。

```python
import random, time

def poll_until_done(client, task_id, cfg=None):
    cfg = cfg or {"initial_ms": 1000, "multiplier": 1.8, "cap_ms": 15000, "jitter": 0.25}
    delay = cfg["initial_ms"]
    deadline = time.monotonic() + 1800
    while time.monotonic() < deadline:
        resp = client.get_job(task_id)
        if resp["status"] in ("succeeded", "failed", "cancelled"):
            return resp
        wait_ms = resp.get("poll_after_ms") or delay
        wait_ms = min(wait_ms, cfg["cap_ms"])
        time.sleep(wait_ms * (1 + random.uniform(-cfg["jitter"], cfg["jitter"])) / 1000)
        delay = min(delay * cfg["multiplier"], cfg["cap_ms"])
    raise TimeoutError(f"job {task_id} still running after 1800s")
```

这段代码有个细节容易写错：先用服务端下发的 `poll_after_ms`，再用本地上限兜底。反过来会让服务端控速失效，遇到大任务时客户端又退化成高频猛打。

## 六、进度上报与流式断点续传

### 6.1 细粒度进度字段与阶段定义

只返回 0 到 100 的百分比几乎没用。我们的抽帧阶段从 0% 走到 80% 可能一口气卡 40 秒，界面上的 80% 一动不动，用户以为任务假死就手动重试。

解决方案是引入 `stage` 阶段名和阶段内子进度。我们把整条链路拆成 `probe`、`frame_extract`、`ocr`、`summarize` 四个阶段，每个阶段独立计权，总进度单调不减。

执行器每完成 50 帧或每隔 1 秒上报一次进度，写入 Redis 时只允许更大的值覆盖旧值，防止并发回调导致进度条倒退。

### 6.2 日志偏移量的续读协议

长任务的排查价值一半在日志。最初每次轮询都把全量日志数组带回来，单任务日志涨到 1.2MB 后，光序列化就耗掉网关 90ms。

改成基于 `log_cursor` 的增量拉取后，每次只返回游标之后的若干行，热数据保留最近 200 行，更早的日志异步归档到对象存储。

```text
GET get_job?task_id=job_9f3a2c8e4b10&cursor=c_0042&log_limit=64
HTTP/1.1 200 OK
{
  "task_id": "job_9f3a2c8e4b10",
  "status": "running",
  "stage": "ocr",
  "progress": 82,
  "log_delta": [
    "[12:01:14] frame 1840/2000 extracted",
    "[12:01:17] ocr batch 12 ok, avg 1.4s"
  ],
  "log_cursor": "c_0056",
  "poll_after_ms": 2000
}
```

游标采用「起始序号+行数」编码，比如 `c_0042` 代表下一次从第 42 行读起。会话重连时只要带上上次游标，就能无缝接上，不会重复刷出大段旧日志。

如果任务运行超过 2 小时，热日志 List 已经滚动淘汰了早期行，旧游标会命中 `INVALID_CURSOR`。客户端收到后应切换到对象存储归档接口，按 `task_id` 与起始行号拉取完整日志，而不是从头重刷一遍把响应撑爆。

大产物同样需要防卡顿处理。超过 50MB 的质检报告不直接通过 MCP 工具正文返回，而是签发有效期 15 分钟的预签名分片下载链接，Agent 按需取摘要，人工复核时再到网页端下载完整报告。

## 七、任务取消与超时清理机制

### 7.1 协作式取消与信号传递

早期取消接口直接对进程组发 `SIGKILL`，结果 `/tmp` 目录下堆了 37GB 半截视频分片，三天就把磁盘写满告警。强杀虽然快，但留给系统的只有烂摊子。

现在改成协作式取消：客户端调用 `cancel_job`，状态经 Lua 迁移到 `cancelling`，执行器每处理 500ms 检查一次取消标记。

检查到标记后，执行器先向 FFmpeg 发 `SIGTERM`，等待最多 5 秒完成收尾，再删除本次任务的工作目录，最后把状态置为 `cancelled` 并回报清理耗时。

500ms 的检查周期是权衡后的结果：每帧都查 Redis 会增加 20% 的额外 RTT，500ms 则能让取消延迟稳定在 1 秒以内，用户完全无感。

### 7.2 僵尸任务的超时补偿回收

如果 Worker 发生 OOM 被杀，任务会一直僵在 `running`，客户端轮询到天亮也等不到终态。所以我们引入租约心跳机制，执行器每 15 秒续租一次，租约有效期 45 秒。

回收巡检每隔 30 秒扫描一次过期任务，但必须加防误杀保护：连续两次巡检都确认心跳未更新，才允许把任务翻转为 `failed`。

```bash
#!/usr/bin/env bash
set -euo pipefail
NOW=$(date -u +%s)
# 单批最多扫 500 个 key，避免长时间阻塞 Redis
for tid in $(redis-cli --scan --pattern 'job:*' --count 200 | head -n 500); do
  status=$(redis-cli HGET "$tid" status)
  beat=$(redis-cli HGET "$tid" heartbeat_ts || echo 0)
  if [[ "$status" == "running" && $((NOW - beat)) -gt 45 ]]; then
    redis-cli EVAL "$REAP_LUA" 1 "$tid" running failed >/dev/null
    echo "reaped zombie task: $tid idle=$((NOW - beat))s"
  fi
done
```

这里特别提醒：`SCAN` 一定要带 `COUNT` 并限制循环出口。曾经有版巡检脚本用 `KEYS job:*`，在 18 万 key 时直接卡死 Redis 单核 4.2 秒，所有线上轮询同时超时。

另外，当交互式 AI 调用和夜间批量质检共用同一任务池时，短的交互任务经常被几十个长任务堵在队尾。后来我们拆出高优先与低优先两条执行队列，执行器每处理 4 个长任务就强制切去消费一次高优队列，交互任务的排队延迟从 76 秒回落到了 3 秒以内。

## 八、线上故障复盘与监控体系

### 8.1 一次轮询风暴的现场复盘

上线第四周遇到一次典型的轮询风暴。某客户端版本把 `poll_after_ms` 写死成 200ms，运维又一次性扩容到 80 个 Agent 实例。

当时运行中的长任务有 40 个，轮询 QPS 一路冲到 5800，Redis 单核飙到 98%。心跳写入被排队拖慢，回收巡检误把 14 个健康任务标成僵尸。

治本花了三步：第一，网关按租户与 task_id 限制查询 5 QPS；第二，服务端强制最小间隔 500ms，客户端传再小也按 500ms 下发；第三，僵尸判定改为连续两次确认。之后再没复现。

### 8.2 必须监控的四个核心指标

故障不能只靠投诉发现。我们把异步任务的观测收敛到四个核心指标，全部上大屏并配 PagerDuty 告警。

第一个是提交到开始调度的延迟，P95 必须低于 2 秒；第二个是作业成功率，低于 97% 立即告警；第三个是轮询放大倍数，即实际查询数除以理想退避次数，超过 3 倍说明客户端控速异常。

第四个是僵尸重排率，也就是因租约过期被标失败的任务占比，超过 0.5% 就要查宿主机内存与容器重启记录。下面是一条每小时跑的审计查询。

```sql
SELECT task_type,
       COUNT(*) AS total_jobs,
       ROUND(AVG(poll_count), 1) AS avg_polls,
       MAX(poll_count) AS max_polls,
       SUM(CASE WHEN status = 'failed' THEN 1 ELSE 0 END) AS failed_jobs,
       ROUND(AVG(duration_ms) / 1000.0, 1) AS avg_sec
FROM mcp_job_audit
WHERE created_at >= NOW() - INTERVAL '1 hour'
GROUP BY task_type
ORDER BY avg_polls DESC;
```

这条 SQL 帮我们抓到过一类隐蔽问题：某工具的 `avg_polls` 一直只有 2，看似很快，其实是因为每次提交都报错失败，轮询根本走不到两步。所以看板必须把成功率与轮询数并排看，不能单吊一个指标。

### 8.3 六个高频坑与检查清单

回过头看，异步 MCP 任务并没有高深算法，真正让人熬夜的几乎都是边界情况与并发时序。我把踩过的坑整理成下表，供后来者逐条核对。

| 高频坑 | 典型表现 | 根因 | 规避做法 |
|---|---|---|---|
| 同步硬扛长耗时 | 30 秒断连并重放 | 未拆提交与查询 | P95 超 10 秒强制异步化 |
| 幂等键只放内存 | 重启后重复建单 | 无持久化去重 | Redis 存 24 小时幂等键加指纹 |
| 进度只给百分比 | 80% 卡死无反馈 | 缺阶段名与心跳 | stage 加子进度单调上报 |
| 取消直接发强杀 | 临时文件泄漏满盘 | SIGKILL 无清理动作 | cancelling 中间态协作退出 |
| 忽略 poll_after_ms | 轮询风暴打满 Redis | 客户端自定固定间隔 | 服务端设 500ms 下限加网关限流 |
| 僵尸判定只查一次 | 健康任务被误标失败 | 单次读到旧心跳 | 连续两次确认后再回收 |

上线前检查清单：

- [ ] 所有 P95 超过 10 秒的 MCP 工具已拆分为提交与查询两个接口。
- [ ] 提交接口 200ms 内返回，响应体小于 2KB 且不含大产物正文。
- [ ] 幂等键结合租户、工具名与规范化参数指纹，有效期覆盖最长作业周期。
- [ ] 所有状态迁移均走 Lua 或条件更新做 CAS，禁止先读后写裸 SET。
- [ ] 轮询响应统一下发 poll_after_ms，服务端强制 500ms 下限并带随机抖动。
- [ ] 心跳租约 15 秒续租、45 秒过期，且回收前连续两次确认。
- [ ] 取消流程走 cancelling 中间态，子进程 5 秒内释放临时目录。
- [ ] 热日志仅保留最近 200 行，完整日志归档对象存储并按游标续读。
- [ ] 监控看板覆盖调度延迟、成功率、轮询放大倍数、僵尸重排率四项指标。
- [ ] 上线前演练 Worker 崩溃与 Redis 重启，验证凭 task_id 可恢复查询。
