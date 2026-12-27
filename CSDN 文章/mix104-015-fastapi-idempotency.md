# FastAPI 幂等接口设计实战：Idempotency-Key 与并发重放防护

> 去年双十一前一次压测后的灰度夜里，我们的支付回调和下单接口在 12 秒网络抖动窗口里被网关重试了 3 次，短短两分钟多扣了 17 笔订单，其中 3 笔还是大额年费单。事后复盘发现，问题并不在金额计算，而在于接口只做了前端按钮置灰，后端完全没有 `Idempotency-Key` 与并发占位防护。

很多同学做 FastAPI 业务接口时，习惯默认“客户端点一次就只会来一次”。但在真实公网、弱网移动端、多级网关和异步消息投递的组合下，重复请求不是异常，而是常态。

这篇文章结合我们后来在订单、余额扣减与发券三个核心链路上的重构经验，完整拆解一套可落地的 FastAPI 幂等架构：从协议约定、状态机流转、Redis 原子预占、MySQL 唯一索引兜底，到请求指纹校验与线上排障。

## 一、为什么扣款和下单会重复执行

在讨论技术方案之前，先要把“重复请求到底从哪来”以及“为什么简单的先查后插一定会漏”这两件事说清楚。很多线上事故，根源都是误判了并发窗口。

### 1.1 三类最常见的重放来源

我们在过去一年里排查过二十多起重复写入工单，归类下来基本集中在三个入口，而且彼此经常叠加触发。

- **客户端弱网重发**：用户在地铁里点下提交，服务端已处理 400ms 但回包丢了，客户端超时 3s 后自动重试或用户连点。
- **网关与代理重试**：Nginx、`Envoy` 或云负载均衡在收到上游 `502`/`504` 或连接重置时，默认会对部分链路重放请求。
- **异步投递重复**：消息队列和定时任务遵循至少一次投递语义，Worker 重启或消费超时未 ack，同一业务事件必然再进来一次。

这三类重放有个共同特点：它们携带的业务意图完全一致，但到达服务端的时间差可能只有几毫秒，也可能隔了几个小时。

因此，幂等设计必须同时覆盖**同毫秒并发重入**与**跨分钟延迟重放**两个时间维度，只防其中一个都会留隐患。

### 1.2 读改写竞态怎么发生

不少团队的第一版防重代码长这样：进接口先 `SELECT` 订单表看有没有存在，没查到就扣余额并 `INSERT`。单线程自测 100% 正常，一上并发就穿孔。

原因很简单：两个完全相同的请求 A 和 B 在相差 3ms 内抵达不同 Worker，两者执行 `SELECT` 时记录都还没提交，于是双双判定“这是新请求”。

接下来两个事务各自开启扣减逻辑，如果没有数据库唯一索引或原子锁挡在前面，余额就会被连扣两次，或者生成两条金额一模一样的支付单。

我们在本地用 50 并发压测那个老接口时，平均每 100 次并发重放就有 31 次出现双写，比例高得吓人。

## 二、幂等协议设计与状态机流转

想让前后端、网关和排查同学对同一套行为达成一致，先把协议和状态机画清楚，比急着堆代码更重要。

### 2.1 四种幂等方案横向对比

工程上常见的防重路线有四种，它们在性能、强一致性和运维成本上的取舍差异很大。下表是我们做技术选型时的实测对照。

| 方案路线 | 并发防穿透 | 跨天重放防护 | 典型 P99 额外耗时 | 核心短板 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 仅前端置灰或内存锁 | 弱（多实例失效） | 无 | <1ms | 重启丢失、无法防重试 | 内部低频表单 |
| 纯 Redis `SET NX` | 强 | 弱（TTL/淘汰） | 1～3ms | 切主丢键、非同库事务 | 短信/非账务提醒 |
| 纯 MySQL 唯一索引 | 极强 | 强（随业务落盘） | 6～15ms | 重复流量直打 DB 锁竞争 | 低频后台操作 |
| Redis 预占 + MySQL 兜底 | 极强 | 强（7～30 天） | 2～5ms | 实现与对账稍复杂 | 支付/下单/发券 |

我们最终选了第四种双层方案：Redis 挡掉 90% 以上的并发重放与热点重复查询，MySQL 的联合唯一索引和事务表负责“哪怕 Redis 整集群挂了，也不能多扣一分钱”。

这套分工也让压测曲线非常稳，在突发 5 倍重试流量下，数据库 CPU 几乎没有明显抬头。

### 2.2 状态机的五态流转约定

只把 `Idempotency-Key` 存成布尔值远远不够，因为必须区分“正在处理中”“已经成功”“业务失败可重试”“参数被篡改”这几种截然不同的状态。

```mermaid
flowchart TD
    A["收到写请求 + Idempotency-Key"] --> B{"校验Key格式与请求指纹"}
    B -->|指纹不一致| C["返回 422 拒绝篡改"]
    B -->|校验通过| D{"Redis原子占位"}
    D -->|占位成功| E["写入PROCESSING并执行事务"]
    D -->|已存在PROCESSING| F["返回 409 请求处理中"]
    D -->|已存在SUCCEEDED| G["直接回放缓存状态码与响应体"]
    D -->|已存在FAILED_RETRYABLE| H["允许接管重试并更新版本"]
    E -->|事务提交成功| I["落库SUCCEEDED与快照并回写Redis"]
    E -->|可重试异常| J["标记FAILED_RETRYABLE并释放短锁"]
    E -->|不可逆业务拒绝| K["落库FAILED_FINAL并缓存拒绝结果"]
```

这张流程图对应五个清晰的状态，我们把每个状态的对外行为、重试策略和清理周期都固化成了契约，写进接口文档里。

| 状态值 | 触发条件 | 再次收到同 Key 请求时行为 | HTTP 状态码 | 是否允许自动重试 |
| --- | --- | --- | --- | --- |
| `PROCESSING` | 刚完成占位，事务未返回 | 立即拒绝并提示稍后查询 | `409 Conflict` | 否（退避轮询） |
| `SUCCEEDED` | 业务事务已提交且结果落库 | 原样回放首次响应体与响应头 | 原首次状态码（如 `200`/`201`） | 否（已生效） |
| `FAILED_RETRYABLE` | 上游超时、死锁、网络抖动 | 按版本号接管并重新执行 | 重新执行结果 | 是（带退避） |
| `FAILED_FINAL` | 余额不足、券已过期等确定拒绝 | 原样回放首次拒绝结论 | 原首次状态码（如 `400`/`422`） | 否（换新业务单） |
| `EXPIRED` | 超过保留期（如 7 天或 30 天） | 归档后视情况拒绝或当新键 | `410` 或按协议 | 视业务账期而定 |

这里有一个很容易被忽略的细节：**`FAILED_FINAL` 也要缓存并回放**。否则客户端拿同一个 Key 反复撞一个确定失败的请求，每次都会重走一遍风控和余额校验逻辑。

而对于 `FAILED_RETRYABLE`，必须让客户端知道“上一次没落地，你可以安全地用同一个 Key 再试一次”，这才是真正的无痛容错。

## 三、Redis预占与并发锁防重放

Redis 在这套架构里充当“快速守门人”。它要做的不是替代数据库事务，而是用极低延迟把并发冲突挡在门外，并给成功请求提供毫秒级响应回放。

### 3.1 原子占位与过期时间

千万不要在 Python 里先 `redis.get(key)` 判断空，再调用 `redis.set(key, ...)`。这种非原子两步操作在高并发下同样存在竞态窗口。

我们把“读状态、校验指纹、未命中则占位、命中 `FAILED_RETRYABLE` 则允许接管”四步逻辑合并进一段轻量 Lua 脚本，保证在 Redis 单线程里一次性执行完。

```lua
-- KEYS[1]: idem:{tenant}:{scope}:{key}
-- ARGV[1]: req_hash  ARGV[2]: ttl_sec  ARGV[3]: lease_sec  ARGV[4]: now_ts
local raw = redis.call('GET', KEYS[1])
if not raw then
  local v = cjson.encode({s='PROCESSING', h=ARGV[1], t=tonumber(ARGV[4])})
  redis.call('SET', KEYS[1], v, 'EX', tonumber(ARGV[3]))
  return {'ACQUIRED', v}
end
local obj = cjson.decode(raw)
if obj.h ~= ARGV[1] then return {'HASH_MISMATCH', raw} end
if obj.s == 'FAILED_RETRYABLE' then
  obj.s = 'PROCESSING'; obj.t = tonumber(ARGV[4])
  local v = cjson.encode(obj)
  redis.call('SET', KEYS[1], v, 'EX', tonumber(ARGV[3]))
  return {'ACQUIRED', v}
end
return {obj.s, raw}
```

注意 script 里传了两个不同的时间参数：`lease_sec` 和 `ttl_sec`。`lease_sec` 是处理中租约，用来防 Worker 突然 OOM 崩溃导致锁死，我们通常设为接口超时上限的 3 倍，比如 `30s` 到 `60s`。

`ttl_sec` 则是已完成结果的保留时间，支付类设 `86400s`（24 小时）在 Redis 热存，更久的历史重放交给 MySQL 兜底，这样既不爆内存又不丢保护。

如果一个接口平时执行需要 15 秒，却把 `lease_sec` 设成 5 秒，那第一个请求还没执行完，锁就自动过期放进了第二个请求，直接酿成并发双写。

### 3.2 并发冲突返回哪组码

面对同 Key 并发打进来的第二个请求，业界通常有两种做法：一种是原地阻塞等第一个请求出结果，另一种是立刻返回 `409 Conflict` 并附带 `Retry-After`。

我们早期试过“原地短轮询等待 2 秒”，结果上游一旦慢下来，大量请求把 FastAPI 的连接池和 Gunicorn Worker 全部占满，引发连锁雪崩。

后来统一改成**快失败语义**：命中 `PROCESSING` 直接返回 `409`，带上 `Retry-After: 1` 头和 `X-Idempotency-Status: processing`。这样连接瞬间释放，调用方按策略退避 200ms～1s 再查，整条链路稳得多。

同时，我们在成功回放时额外加上响应头 `X-Idempotency-Replayed: true`，方便前端、网关和日志排查一眼分辨这是“首次落账”还是“幂等回放”。

## 四、MySQL唯一索引做最终兜底

Redis 永远可能抖动、主从切换、被误删或者内存淘汰，所以涉及到资金、库存和权益发放的写接口，最后一道闸门必须是关系型数据库。

### 4.1 幂等表结构与索引设计

我们没有在业务订单表上乱加一堆和业务无关的字段，而是单独建了一张 `idempotency_records` 表，和订单表、流水表放在**同一个 MySQL 实例和同一个库**里，以便共享本地 ACID 事务。

```sql
CREATE TABLE idempotency_records (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  tenant_id VARCHAR(32) NOT NULL,
  scope VARCHAR(64) NOT NULL,
  idem_key VARCHAR(128) NOT NULL,
  req_hash CHAR(64) NOT NULL,
  status VARCHAR(24) NOT NULL,
  http_status SMALLINT NULL,
  response_body MEDIUMTEXT NULL,
  biz_id VARCHAR(64) NULL,
  created_at DATETIME(3) DEFAULT CURRENT_TIMESTAMP(3),
  updated_at DATETIME(3) DEFAULT CURRENT_TIMESTAMP(3)
             ON UPDATE CURRENT_TIMESTAMP(3),
  expire_at DATETIME(3) NOT NULL,
  UNIQUE KEY uk_tenant_scope_key (tenant_id, scope, idem_key),
  KEY idx_expire_status (expire_at, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

特别注意唯一索引的三个维度：`tenant_id`、`scope` 和 `idem_key`。绝对不要只给 `idem_key` 建全局唯一索引！

我们曾经遇到过两个不同业务方刚好都用 `order-1001` 当幂等键，或者同一用户先后用同一个 UUID 去调“创建订单”和“发起退款”，少了 `scope` 维度就会互相误伤。

另外一个实用建议是给 `response_body` 设上限保护，比如只存必要摘要字段（控制在 4KB～16KB 以内），避免大列表返回把 InnoDB 数据页撑爆。

### 4.2 业务事务同库原子提交

核心原则只有一句话：**先插入占位记录与业务写入必须处于同一个数据库事务里，或者先插占位再由唯一约束拦死并发。**

```python
async def execute_idempotent_tx(db, ctx: dict, biz_fn):
    try:
        async with db.begin():
            rec = IdempotencyRecord(
                tenant_id=ctx["tenant_id"], scope=ctx["scope"],
                idem_key=ctx["idem_key"], req_hash=ctx["req_hash"],
                status="PROCESSING", expire_at=utcnow() + timedelta(days=7),
            )
            db.add(rec)
            await db.flush()  # 唯一索引兜底并发冲突
            code, payload, biz_id = await biz_fn(db)
            rec.status, rec.http_status, rec.biz_id = "SUCCEEDED", code, biz_id
            rec.response_body = json.dumps(payload, ensure_ascii=False)
        return code, payload, False
    except IntegrityError:
        return await replay_or_conflict(db, ctx)
```

这段代码的妙处在于 `await db.flush()` 的位置。如果两个请求真的穿透了 Redis（例如 Redis 刚刚发生故障切换），它们在 `flush()` 这一步会因为 `uk_tenant_scope_key` 发生行级冲突。

后到的事务会立刻抛 `IntegrityError` 并回滚，完全不会执行 `biz_fn(db)` 里的扣款或库存扣减语句；而在 `except` 分支里，我们再反查数据库已有记录：如果指纹匹配且已成功，就直接回放；如果仍在处理中，就返回 `409`。

哪怕中间发生机器断电，因为业务表更新和 `rec.status = "SUCCEEDED"` 同属一个本地事务，不存在“钱扣了但幂等表没记录”的中间态。

## 五、请求指纹校验与结果快照回放

只校验 `Idempotency-Key` 字符串是否相同，而不校验请求内容，会留下一个极其隐蔽的安全和资金漏洞：同一个 Key 第一次传 10 元，第二次误传或被恶意改传 100 元。

### 5.1 规范化计算请求体摘要

JSON 对象的键顺序不固定，空格换行也可能因客户端序列化库而异。如果直接对原始字节流做哈希，两个语义完全相同的请求会算出不同的摘要，引发误报 `422`。

因此必须先做 **Canonical JSON 规范化**：剔除无意义的瞬时字段（如请求时间戳 `client_ts`、追踪 ID `trace_id`），再按 `sort_keys=True` 序列化并做 `SHA-256`。

```python
import hashlib, json
from typing import Any

VOLATILE_FIELDS = {"trace_id", "client_ts", "request_time", "nonce"}

def calc_request_hash(method: str, path: str, body: dict[str, Any]) -> str:
    cleaned = {k: v for k, v in body.items() if k not in VOLATILE_FIELDS}
    canonical = json.dumps(
        {"m": method.upper(), "p": path, "b": cleaned},
        sort_keys=True,
        separators=(",", ":"),
        ensure_ascii=False,
    )
    return hashlib.sha256(canonical.encode("utf-8")).hexdigest()
```

在实际工程里，还有个细节要注意浮点数：比如 `100.0` 和 `100` 或者 `"100.00"`。我们要求所有涉及金额和数量的写接口，在 Pydantic 模型层统一转成整数“分”或定长字符串后再参与指纹计算，彻底消灭序列化差异。

下面这张表整理了我们在不同字段上的指纹处理规则与对应错误响应，研发自查时可以直接对照。

| 字段类型 | 是否纳入指纹 | 处理方式 | 校验不通过响应 |
| --- | --- | --- | --- |
| 金额、数量、商品 SKU | 必须纳入 | Pydantic 标准化为整数分/定长串 | `422` `IDEMPOTENCY_PAYLOAD_MISMATCH` |
| HTTP Method 与路径 | 必须纳入 | 大写方法名 + 模板路径 | `422` `IDEMPOTENCY_PAYLOAD_MISMATCH` |
| `trace_id` / `client_ts` | 排除 | 顶层与嵌套白名单剔除 | 不触发冲突 |
| 认证用户 / `tenant_id` | 放入 Key 命名空间 | 拼入 Redis Key 与唯一索引 | 隔离不互串 |
| 缺失或过短 `Idempotency-Key` | 前置格式校验 | 强制 16～128 位安全字符 | `400` `IDEMPOTENCY_KEY_INVALID` |

### 5.2 FastAPI依赖注入实现

为了让业务路由保持干净，我们不希望每个接口都粘贴五六十行防重样板代码，而是把前置校验封成一个 FastAPI 依赖项（`Depends`），业务函数只关注核心领域逻辑。

```python
async def require_idempotency(
    req: Request,
    key: str = Header(..., alias="Idempotency-Key", min_length=16, max_length=128),
):
    if not key.replace("-", "").replace("_", "").isalnum():
        raise HTTPException(400, "KEY_INVALID")
    tenant, scope = req.state.tenant_id, f"{req.method}:{req.url.path}"
    req_hash = calc_request_hash(req.method, req.url.path, await req.json())
    state, cached = await acquire_slot(f"idem:{tenant}:{scope}:{key}", req_hash)
    if state == "HASH_MISMATCH":
        raise HTTPException(422, "PAYLOAD_MISMATCH")
    if state == "PROCESSING":
        raise HTTPException(409, "IN_PROGRESS", headers={"Retry-After": "1"})
    return {"key": key, "hash": req_hash, "state": state, "cached": cached}
```

这里有一个 FastAPI 实战小技巧：在依赖里调用 `await request.json()` 会缓存请求体到 `request._body`，后面的路由参数 Pydantic 解析依然能正常读取，不会消费空流。

但如果你的项目里同时挂了读取原始流做 HMAC 签名的 Middleware，就要确保签名中间件里用 `await request.body()` 并回放，否则会出现偶发的 `Stream consumed` 报错。

另外，对于三类典型拦截情况，我们统一了 JSON 响应体结构，前端和网关直接依据 `code` 与 `retryable` 字段做决策，避免靠中文提示语做正则匹配。

```json
{
  "code": "REQUEST_IN_PROGRESS",
  "message": "相同幂等键的请求正在处理中，请稍后重试",
  "retryable": true,
  "retry_after_ms": 1000,
  "idempotency_key": "ord-20261225-9f8a7c6b5d4e",
  "replayed": false
}
```

## 六、超时重试与补偿对账闭环设计

即使服务端把幂等表做到了铜墙铁壁，如果上游网关、下游支付通道和巡检任务没有配合好，依然可能出现“记录长期卡在 `PROCESSING`”或“误把新单当重复单”的麻烦。

### 6.1 网关与客户端重试配合

我们在项目配置中把各业务域的保留时间、租约窗口、重试开关和告警阈值集中声明在一份 YAML 里，杜绝每个开发在代码里拍脑袋写 `86400` 或 `30`。

```yaml
idempotency:
  header_name: "Idempotency-Key"
  require_on_scopes:
    - "POST:/api/v1/orders"
    - "POST:/api/v1/payments/charge"
    - "POST:/api/v1/coupons/issue"
  redis_lease_sec: 45
  redis_ttl_sec: 86400
  mysql_retention_days: 30
  max_snapshot_bytes: 16384
  alerts:
    conflict_ratio_warn: 0.05
    mismatch_count_crit: 1
    stuck_processing_sec: 120
```

在客户端约定方面，只有“发起同一次用户意图”的自动或手动重试才复用同一个 Key（推荐 UUIDv4 或 `业务前缀 + 雪花ID`）；一旦用户返回修改了金额或换了一张优惠券重新点提交，前端必须重新生成新 Key，否则必然命中 `422`。

另外提醒一句：**Nginx 默认不要给非幂等写接口配置 `proxy_next_upstream http_504` 自动切节点重试**，除非你已经确认全量写接口都上线了本套防重机制且经过演练。

### 6.2 异常挂起记录定时巡检

Redis 和 MySQL 双层架构里，有一种极端情况：请求在 MySQL 提交成功后、进程还没来得及把结果回写 Redis 就被 K8s 强杀了。

这种情况**并不会导致业务重复执行**，因为下次重试穿透 Redis 后，会在 MySQL 唯一索引处撞见已有的 `SUCCEEDED` 记录并直接回放。我们在代码里顺便做了“回源 DB 命中后异步回填 Redis”，把后续查询拉回 2ms。

真正需要人工或任务关注的是**外部 RPC 超时导致的长时间 `PROCESSING`**。我们配了一个每 2 分钟运行一次的轻量巡检任务：扫描 `status = 'PROCESSING'` 且 `updated_at < NOW() - 120s` 的记录，主动去下游查单对账，确认未落账的改为 `FAILED_RETRYABLE`，已落账的补全快照为 `SUCCEEDED`。

同时对 `expire_at < NOW()` 的历史数据按批 `DELETE ... LIMIT 500`（带 50ms 间隔），千万别在白天业务高峰一条 `DELETE` 删几百万行，避免引发主从延迟飙升。

## 七、压测观测指标与线上六个高频坑

方案上线前，我们专门用与生产同规格的预发环境（4C8G FastAPI × 4 实例 + 4C16G MySQL 8.0 + 2C4G Redis 7）跑了两轮并发重放压测，对比老接口与新架构的表现。

### 7.1 压测结果与关键阈值

我们模拟了最恶劣的“同 Key 100 并发轰炸 + 正常下单 300 RPS 混合流量”，用下面两条命令直接复现现场。

```bash
# 1. 同 Key 并发重放验证：期望仅 1 笔真实落库
hey -n 200 -c 100 -m POST \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: test-replay-0001" \
  -d '{"sku_id":1001,"amount_cent":9900}' \
  http://127.0.0.1:8000/api/v1/orders

# 2. 核对库表记录：两表 COUNT(*) 均应等于 1
mysql -e "SELECT COUNT(*) FROM orders WHERE idem_key='test-replay-0001';"
mysql -e "SELECT COUNT(*) FROM idempotency_records WHERE idem_key='test-replay-0001';"
```

压测数据非常直观，下面表格汇总了 5 分钟持续混合压测下的核心对比指标和我们配置的线上告警阈值。

| 观测指标 | 老接口（先查后插） | 新架构（双层幂等） | 线上告警阈值 | 说明 |
| --- | --- | --- | --- | --- |
| 重复扣单 / 双写笔数 | 31 笔 / 百次并发 | **0 笔** | > 0 立即 P0 告警 | MySQL 唯一索引兜底 |
| 混合流量 P95 耗时 | 48ms | 53ms（+5ms） | > 180ms 告警 | 额外开销主要在指纹与占位 |
| 混合流量 P99 耗时 | 112ms | 119ms（+7ms） | > 350ms 告警 | 尾延迟稳定无毛刺 |
| 重放请求回放耗时 | 无法回放 | 3.2ms（命中 Redis） | > 50ms 告警 | 不再消耗 DB 事务资源 |
| `422` 指纹冲突次数 | 无检测 | 0（篡改单 100% 拦截） | ≥ 1 次安全告警 | 可能存在异常调用或前端复用 Bug |
| 卡死 `PROCESSING` 数量 | 无状态 | 0 | > 5 条且超 120s | 触发对账补偿与值班排查 |

可以看到，整个双层防重架构只带来了 **5ms 左右的 P95 额外开销**，换来的是并发重放场景下绝对的“零双写”，以及重放流量对数据库零穿透的稳定性收益。

### 7.2 线上排障的六个高频坑

这套机制跑了大半年，我们踩过也帮隔壁组排查过不少隐蔽坑。整理出最容易翻车的六个高频坑，上线前务必逐条避开。

| 序号 | 高频坑描述 | 真实后果 | 正确修复做法 |
| --- | --- | --- | --- |
| 1 | 唯一索引缺租户与 `scope` | 不同接口或租户复用 UUID 互串 | 固定联合索引 `(tenant_id, scope, idem_key)` |
| 2 | 先调外部扣款 RPC 再插幂等表 | RPC 后崩溃重试导致二次扣款 | 先落 `PROCESSING` 占位，再透传业务单号调下游 |
| 3 | Redis `lease_sec` 小于接口超时 | 慢请求未结束锁过期放进并发请求 | 租约设为超时 3 倍以上（45～60s） |
| 4 | 异常吞错返回 `200` 缓存为成功 | 后续重试一直回放错误结果 | 明确区分 `FAILED_RETRYABLE` 与不可逆拒绝 |
| 5 | 指纹未剔除 `trace_id` 或浮点差异 | 网关重放误报 `422` 冲突 | 剔除瞬时字段，金额转整数分做规范化哈希 |
| 6 | 整包大 JSON 塞进 `response_body` | 单行几 MB 撑爆 Redis 和数据页 | 限制快照 ≤16KB；大响应只存单号摘要 |

这六个坑里，**第 2 个和第 4 个最容易直接引发资损或工单投诉**。建议在 Code Review 阶段就把“占位必须在外部 IO 之前”和“状态分类不允许笼统 catch Exception”列为必查红线。

## 八、上线前检查清单与落地路线

如果你准备在自己的 FastAPI 项目里把幂等防重从零补齐，不建议一次性把全站 80 个写接口全改了，按风险等级分批切入更稳妥。

### 8.1 上线前核对清单

下面这张上线前检查清单，是我们每次新增资金类或权益类写接口时的合并前必过项，建议直接贴到 PR 模板里。

| 类别 | 检查项 | 验收标准 | 是否通过 |
| --- | --- | --- | --- |
| 协议层 | Header 名与格式校验 | 强制 `Idempotency-Key`，长度 16～128 位 | 待核对 |
| 协议层 | 响应头可观测性 | 回放时返回 `X-Idempotency-Replayed: true`，`409` 带 `Retry-After` | 待核对 |
| 并发层 | Redis 脚本原子性 | 使用 Lua 单步执行读+比哈希+占位，禁止 `GET`+`SET` | 待核对 |
| 数据层 | 联合唯一索引与同库事务 | 包含 `(tenant_id, scope, idem_key)`，与业务表同库同事务 | 待核对 |
| 安全层 | Canonical JSON 指纹 | 剔除 `trace_id`/`client_ts`，金额转分，篡改稳定返回 `422` | 待核对 |
| 容错层 | Redis 降级演练 | 演练关闭或阻断 Redis 后，并发重放仍由 MySQL 拦截无双写 | 待核对 |
| 运维层 | 归档清理与监控告警 | 分批清理过期行，已配 `422` 冲突与 `PROCESSING` 超时告警 | 待核对 |

### 8.2 分阶段灰度推进建议

实际落地时，可以按三步走，既控制回归风险，又能最快消除最高危的资损隐患。

第一步（第 1 周）：挑 2～3 个最痛的核心写接口（比如创建订单、发起支付、发放优惠券），上线 MySQL 幂等表与双层依赖，先在**观察模式**运行：只记录缺 Key 或指纹差异日志，不拦截老客户端。

第二步（第 2 周）：推动前端与 App 在所有写操作触发时生成稳定 `Idempotency-Key`，同时在预发完成 `hey` 100 并发重放测试和“拔掉 Redis”故障演练，确认 0 双写。

第三步（第 3～4 周）：对新版本路由强制开启校验，关闭观察模式，接入监控大盘与每 2 分钟对账巡检；其余非核心写接口按同样依赖模板逐步推广。

总结一句话：**幂等不是给接口贴一个去重锁，而是围绕唯一业务意图建立“可占位、可比对、可回放、可对账”的完整契约。** 真正遇到半夜网络抖动的那一刻，你会庆幸自己在上线前多写了这几百行稳如磐石的底座代码。
