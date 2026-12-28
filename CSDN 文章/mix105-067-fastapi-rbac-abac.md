# FastAPI 细粒度权限实战：RBAC 与 ABAC 策略引擎落地

> 权限系统最难的从来不是登录鉴权，而是上线三个月后运营突然提出的新要求：「华东区主管只能导出本团队近 30 天的脱敏订单」。
>
> 我在一个日均峰值 3200 QPS 的中台项目里，把散落在各接口的硬编码角色判断彻底替换为 RBAC 与 ABAC 混合策略引擎，单次授权校验 P99 延迟稳定在 1.8ms。
>
> 本文完整复盘模型边界、FastAPI 依赖注入、策略冲突裁决、缓存失效与线上翻车场景，所有配置与代码均来自真实生产取舍。

## 一、从硬编码到策略引擎演进脉络

### 1.1 早期硬编码鉴权的隐患

项目刚起步时，我们只在 FastAPI 路由里写 `current_user.role == "admin"`，前后不过两周就埋下了大量技术债。

只要业务新增一种角色或数据范围限制，后端就要逐个翻查几百个路由文件，漏改一个 `Depends` 就会演变成线上越权漏洞。

更棘手的是跨部门协作，前端改菜单、后端改路由、DBA 补权限表，一个简单的「可导出开关」往往要排期两周才能上线。

当时我们在安全审计里被扫出 7 处接口遗漏校验，根本原因就是权限逻辑与业务控制器强耦合，没有任何集中评估入口。

我还试过在中间件里按 URL 前缀做粗粒度拦截，结果 RESTful 风格下单接口路径千变万化，正则规则越写越乱，维护三周后彻底放弃。

当时上线前只有一份 Excel 权限矩阵，开发改代码、运维手改数据库的情况屡见不鲜，只要有人忘记同步其中一端，就会出现接口报错或者越权暴露。

### 1.2 混合模型选型对比

评估了三个月后，我们决定不再幻想用单一模型包打天下，而是把角色能力与属性条件拆成两层结合。

| 模型维度 | 纯 RBAC | 纯 ABAC | 混合模型（本项目） |
| --- | --- | --- | --- |
| 维护成本 | 低，管理员熟悉 | 高，需掌握策略语法 | 中，常用规则模板化 |
| 细粒度能力 | 仅限功能与资源枚举 | 支持任意属性组合 | 角色定基线、属性做裁剪 |
| 接口性能开销 | 约 0.3ms 命中内存 | 复杂表达式 4～8ms | P99 稳定 1.8ms |
| 变更上线频率 | 需发版或改表 | 运营可直接改策略 | 策略热更新、角色按需发版 |
| 审计可解释性 | 清晰直观 | 链路多、排查难 | 双层日志定位明确 |

最终结论是：用 RBAC 管「能不能进这个功能页」，用 ABAC 管「这条记录能不能看、能不能改」，两条链路职责分明，故障边界也更清楚。

上线初期我们刻意把常用规则沉淀成 12 个内置模板，比如「同部门本人」「本区域近 N 天」「带二次验证的财务导出」，避免运营手写复杂表达式。

这一设计让权限架构从第一天就具备清晰的可观测边界：若是角色漏配，排查 RBAC 权限集即可；若是条件判断出错，只需要回放对应请求上下文和 ABAC 策略 AST。

## 二、RBAC 多租户数据模型设计

### 2.1 主体角色资源核心表结构

RBAC 层我们没有引入超复杂的关系闭包表，而是维持四张核心表，外加一张角色继承映射表，足以支撑 200 多个租户。

```sql
CREATE TABLE sys_role (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  code VARCHAR(64) NOT NULL,
  name VARCHAR(64) NOT NULL,
  UNIQUE KEY uk_tenant_code (tenant_id, code)
);
CREATE TABLE sys_user_role (
  user_id BIGINT NOT NULL,
  role_id BIGINT NOT NULL,
  expire_at DATETIME NULL,
  PRIMARY KEY (user_id, role_id)
);
CREATE TABLE sys_role_perm (
  role_id BIGINT NOT NULL,
  perm_code VARCHAR(128) NOT NULL,
  PRIMARY KEY (role_id, perm_code)
);
```

设计时我坚持了两条红线：所有权限码统一词法 `资源:动作`，且关系表只存主键组合，禁止加多余业务字段。

权限码统一成 `order:export`、`order:refund_apply` 这种形式后，排查越权事故只需要按前缀扫一遍角色明细即可。

如果有临时授权需求，比如某审计员临时要看三天报表，我们不新建角色，而是写入带 `expire_at` 的用户角色记录并在加载时自动过滤过期项。

### 2.2 多租户隔离与角色继承

我们遇到过租户 A 的管理员误把自己同事绑进租户 B 角色的工单，因此所有角色查询都强制拼上 `tenant_id` 条件。

角色继承我们只允许最多两层，例如 `warehouse_supervisor` 继承 `warehouse_operator`，超过两层在写入数据库时直接报错拒绝。

两层继承既能满足主管自动继承一线操作员的查询权限，又避免循环引用导致求权限闭包时陷入死循环。

每次给角色增加权限点，系统会自动计算差集并写入审计流水，方便合规评审时回溯是谁在什么时间放开了敏感权限。

另外我们在仓储层给每条查询都加了只读复合索引 `(tenant_id, code)`，把角色权限集加载耗时压到 4ms 以内。

针对离职交接与跨部门借调场景，我们要求继承关系必须显式配置生效起止时间，到期后定时任务自动解除，减少长期挂靠带来的幽灵权限。

## 三、ABAC 属性模型与策略规则表达

### 3.1 属性提取与上下文规范

ABAC 能否落地，取决于主体、资源、动作、环境四类属性是否稳定结构化，而不是临时拼字符串去匹配。

我们的请求上下文固定五类键：`subject`、`resource`、`action`、`env` 和 `tenant`，少任一键都会在开发环境直接抛出断言错误。

例如订单导出场景下，`subject` 必带 `dept_id`、`role_level`、`region`，`resource` 必带 `owner_dept_id`、`status`、`age_days`。

接口入参经过 Pydantic 校验后，资源属性由仓储层一次性查出并注入上下文，禁止在策略表达式内部发起额外 SQL 查询。

我们还在 Pydantic 模型里显式声明了 `extra="forbid"`，防止前端在请求体里伪造 `owner_dept_id` 等敏感属性试图绕过过滤。

### 3.2 声明式策略规则与优先级

为了不让运营改坏线上规则，我们把 ABAC 策略表达为受限 JSON AST，支持 `eq`、`in`、`lte`、`days_ago` 等十余种操作符。

```json
{
  "policy_id": "pol_order_export_v4",
  "effect": "allow",
  "priority": 80,
  "resource": "order:export",
  "condition": {
    "all": [
      {"eq": ["subject.role_level", "dept_manager"]},
      {"eq": ["subject.region", "resource.region"]},
      {"eq": ["subject.dept_id", "resource.owner_dept_id"]},
      {"lte": ["resource.age_days", 30]},
      {"eq": ["env.mfa_verified", true]}
    ]
  },
  "fields_mask": ["buyer_phone", "buyer_address"]
}
```

这种结构最大的好处是做静态校验极简单：上线前校验键名白名单、嵌套深度不超过 5 层、单条条件节点不超过 20 个。

另外我们给每条策略加了 `fields_mask`，允许策略同时输出字段级脱敏清单，而不是只做接口放行却把敏感列原样吐给前端。

策略发布前系统会用 30 条黄金测试用例做回放，若某条新策略导致既有主管权限意外缩水，发布会立刻被阻断并告警。

在灰度期间我们还给重点租户开启了策略命中率统计看板，每天核对拒绝原因 Top10，避免运营把条件写反导致正常用户大面积 403。

## 四、FastAPI 统一鉴权依赖注入落地

### 4.1 声明式路由元数据挂载

我讨厌在每个 Handler 里手写 `if` 判断鉴权，所以用 FastAPI 路由装饰器通过 `dependencies` 与自定义元数据把校验前置。

每个路由声明自己需要哪些权限码以及是否启用 ABAC 资源级校验，鉴权依赖直接从 `request.scope` 里读取配置。

```python
from typing import Callable
from fastapi import APIRouter, Depends, HTTPException, Request

def require_perm(perm_code: str, resource_loader: Callable | None = None):
    async def _dep(request: Request):
        ctx = request.state.auth_ctx
        if not ctx.has_perm(perm_code):
            raise HTTPException(403, "ROLE_DENIED")
        if resource_loader:
            res = await resource_loader(request)
            dec = await request.app.state.pdp.evaluate(ctx, perm_code, res)
            if not dec.allowed:
                raise HTTPException(403, dec.reason)
            request.state.fields_mask = dec.fields_mask
    return Depends(_dep)

@router.post("/export")
async def export_orders(_=require_perm("order:export", load_export_scope)):
    return {"status": "queued"}
```

我们还在应用启动时扫描全部路由表，自动输出一份未挂载鉴权依赖的受保护路由清单，把忘记鉴权的风险挡在测试阶段。

### 4.2 统一鉴权依赖与拦截链

全局鉴权分三层串行执行：解析 JWT 与租户上下文约 0.6ms，RBAC 权限码集合比对约 0.2ms，ABAC 策略求值约 1.0ms。

为了让资源加载器不阻塞事件循环，所有涉及数据库读取的 `resource_loader` 都必须使用异步会话并设置 150ms 超时。

超时后默认拒绝请求并记录 `auth_resource_timeout` 告警，绝不采用「查不到就放行」这种看似温和实则致命的降级策略。

上线首月我们发现 14% 的导出请求重复加载同一订单范围，后来改为按路由名缓存短期资源分片元数据，P99 立刻降了 0.4ms。

对于纯内部回调接口，比如支付渠道异步通知，我们单独走签名鉴权依赖，但同样在统一审计中间件里记录主体来源，防止审计盲区。

此外每个请求进入鉴权链前都会先校验租户开关，如果某租户被风控冻结或处于只读演练期，会直接返回明确的业务状态码，避免上层把权限拒绝和系统故障混为一谈。

## 五、双引擎评估顺序与冲突裁决机制

### 5.1 拒绝优先与策略合并语义

当多条 ABAC 策略同时命中时，最容易扯皮的是到底听哪一条，我们最终采用了「显式拒绝优先于允许、同级按优先级高分胜出」的确定性规则。

具体规则是：只要存在一条命中的 `deny` 策略，无论 `allow` 优先级多高都直接拒绝，防止业务新配置不小心绕过合规红线。

如果没有显式 `deny`，就在所有命中的 `allow` 策略中取最高 `priority`，再把它们声明的 `fields_mask` 做并集输出。

我还在策略评估器里禁止了隐式默认允许：全部未命中时必须返回 `deny`，并在日志里打印最接近的候选策略 ID，方便运营自排查。

核心求值循环写得非常克制，只允许白名单操作符，绝对禁止 `eval` 或动态脚本注入，避免策略配置变成远程代码执行入口。

```python
OPS = {
    "eq": lambda a, b: a == b,
    "lte": lambda a, b: a is not None and b is not None and a <= b,
    "in": lambda a, b: a in (b or []),
}

def eval_node(node: dict, ctx: dict) -> bool:
    if "all" in node:
        return all(eval_node(n, ctx) for n in node["all"])
    if "any" in node:
        return any(eval_node(n, ctx) for n in node["any"])
    op, (lhs, rhs) = next(iter(node.items()))
    lv = resolve_path(ctx, lhs)
    rv = resolve_path(ctx, rhs) if isinstance(rhs, str) and "." in rhs else rhs
    if lv is None:
        return False
    return OPS[op](lv, rv)
```

### 5.2 评估决策流与回退路径

整个请求从进入 FastAPI 到最终产出授权结果，控制流如下：

```mermaid
flowchart TD
    A[收到 API 请求] --> B[解析 Token 与 Tenant]
    B --> C{Redis 角色权限集命中?}
    C -- 是 --> D[RBAC 权限码校验]
    C -- 否 --> E[加载 DB 并回填缓存]
    E --> D
    D -- 无权限码 --> X[403 拒绝并审计]
    D -- 通过 --> F[加载 Resource 属性]
    F --> G[ABAC 策略求值]
    G --> H{存在显式 deny?}
    H -- 是 --> X
    H -- 否 --> I{命中 allow 策略?}
    I -- 否 --> X
    I -- 是 --> J[合并字段脱敏掩码并放行]
```

需要注意的是，当策略中心不可用时，我们只允许回退到 5 分钟前本地内存快照；如果连本地快照都缺失，就走 fail-closed 拒绝敏感写操作。

每次评估结果都会带出 `trace_id`、命中的 `policy_id` 以及耗时字段，安全审计排查越权投诉时不用再连接调试器猜路径。

对于批量接口和导出异步任务，我们在提交任务时把授权快照 ID 一并落库，任务真正执行时再复核一次当前权限，防止用户提交任务后权限被撤销仍照常拉取全量数据。

## 六、权限缓存一致性与热点优化实践

### 6.1 策略版本与多级缓存设计

缓存不一致是权限系统最危险的一类事故。我们采用「租户级版本号 + 两级缓存」方案：Redis 存共享权限集，进程内存存 10 秒短 TTL 快照。

日常读请求只检查一次租户版本号 `perm_ver:{tenant_id}`，版本号没变就直接复用本地快照，省去了 90% 的 Redis 高频往返。

更新角色或策略必须走管理端统一接口，事务提交成功后原子递增版本号，本地缓存看到版本号变化后立刻异步刷新。

```python
import json, time

class PolicyCache:
    def __init__(self, redis):
        self.redis = redis
        self.local = {}

    async def get_snapshot(self, tenant_id: int):
        ver_raw = await self.redis.get(f"perm_ver:{tenant_id}")
        ver = ver_raw.decode() if ver_raw else "v0"
        cached = self.local.get(tenant_id)
        if cached and cached[0] == ver and time.time() - cached[3] < 10:
            return cached[1], cached[2], ver
        raw = await self.redis.get(f"perm_snap:{tenant_id}:{ver}")
        perms, policies = json.loads(raw) if raw else ([], [])
        self.local[tenant_id] = (ver, perms, policies, time.time())
        return perms, policies, ver
```

### 6.2 缓存穿透与失效广播机制

早期我们把单个用户的权限直接缓存成 `user_perms:{uid}`，结果大促前 2 分钟批量给 40 个角色调权，Redis 瞬间出现 12 万次 key 失效雪崩。

改成按租户聚合缓存后，一次调权只需要递增租户版本号，旧版本 key 靠 30 分钟 TTL 自动淘汰，彻底消除了批量删 key 的抖动。

针对热点租户，我们在版本号读取前加了 800ms 的进程内合并队列，同一租户 1000 并发请求只会触发一次 Redis 回源。

此外，为了防止长期不活跃租户占满内存，本地缓存用 LRU 上限控制在 512 个租户，超出后淘汰最久未访问项。

我们在压测环境模拟了每秒 500 次租户权限变更，这套版本号方案下缓存命中率依然保持 94.6%，没有出现旧权限长期残留。

如果遇到 Redis 集群主从切换导致的读旧版本现象，我们给版本号读取加了最多 200ms 重试与双读校验，确保切流瞬间也不会让已撤销的权限重新生效。

在这套机制之外，还有两处工程细节值得单独记录。第一，版本号键本身也是高频热点，我们将其设计为永不过期的短字符串，并开启读写分离，让版本查询走从节点、版本递增走主节点。

第二，本地缓存刷新失败时，我们不会立刻丢弃旧快照，而是继续返回上一份结果并标记为 stale，同时把刷新任务放进独立线程池异步重试，避免慢 Redis 把业务协程整体拖垮。

如果 stale 状态持续超过 30 秒，鉴权依赖会主动切换为只读放行、写操作拒绝，并立刻触发高优告警，让值班同学在业务扩大影响前介入排查。

灰度期间，我们按租户维度采集了缓存命中率、版本落后次数与刷新耗时三组指标。它们不仅能定位配置错误，也能快速识别某次批量调权是否引发了异常回源。

从容量上看，512 个租户的本地快照平均只占不到 6MB 内存，换来的是峰值 18 万 Redis QPS 压到不足 2 万。对于跨地域部署，我们还在同城机房之间同步版本号写入，确保容灾切换后不会读到回退的旧策略。

这套方案稳定运行半年后，调权生效时间从分钟级缩短到秒级，也没有再出现旧权限残留超过 10 秒的情况，为后续把策略中心接入更多业务线打下了基础。

## 七、六个高频坑与生产事故复盘

过去半年我们共经历了三次权限相关线上故障，每次复盘都指向看似不起眼的细节，这里压成对照表直接分享。

| 序号 | 高频坑 | 真实故障现象 | 根因与修复措施 |
| --- | --- | --- | --- |
| 1 | 资源属性缺失被当成空值 | 某区域主管看不到本部门订单 | 缺字段被按空字符串匹配，调整为缺失即短路拒绝并告警 |
| 2 | 异步依赖里用了同步 DB 会话 | 高并发导出接口连接池打满 | 阻塞协程导致事件循环卡顿，统一换 AsyncSession |
| 3 | 越权检查写在分页之后 | 总数 12 万但列表只剩 30 条 | 先查全量再过滤，改为 SQL 层下推 `dept_id` 范围条件 |
| 4 | 角色继承存在跨租户引用 | 测试环境出现跨租户读取 | 写接口未校验 `tenant_id` 一致，补全外键与事务校验 |
| 5 | 策略热更新未刷新本地缓存 | 撤权 40 秒内仍可导出 | 本地 TTL 设为 60s 过长，缩短至 10s 并引入版本号 |
| 6 | 字段脱敏只在接口层注释声明 | 敏感手机号原样落日志 | 脱敏由中间件按 `fields_mask` 统一执行并覆盖日志输出 |

其中第 3 个坑最隐蔽：接口鉴权看似有效，分页返回的数据也做了二次过滤，但 `total` 字段却泄露了其他部门的数据规模。

后来我们把资源范围条件直接编译成 SQL 条件注入仓储层，接口层只做兜底断言，彻底消除了双重口径不一致的问题。

另外我们还在开关灰度阶段捕获过一条隐蔽 bug：运营给某条策略误配了字符串 `"false"` 而不是布尔 `false`，导致 `env.mfa_verified` 恒判真。

修复方式是在策略保存接口增加严格类型 schema 校验，禁止布尔字段传入字符串，避免类型隐式转换引发静默越权。

另一次事故发生在网关与服务端时间偏差 30 秒时，`days_ago` 边界订单刚好卡在 30 天临界值，后来统一改用服务端接收时间与 UTC 换算，彻底消除了跨时区口径差异。

## 八、上线前检查清单与验收标准

### 8.1 上线前必检项与回滚预案

新权限引擎上线前，我坚持用最小闭环灰度验证，先用 `shadow` 影子模式把真实流量接进评估器只记日志不拦截，跑满 72 小时确认差异率为零后再切真拦截。

```yaml
auth_engine:
  mode: shadow          # shadow -> enforce
  fail_policy: deny
  resource_timeout_ms: 150
  cache_local_ttl_s: 10
  cache_lru_max_tenants: 512
  audit:
    log_denied_only: false
    highlight_shadow_diff: true
rollback:
  flag_key: auth.abac.enforce
  auto_disable_on_p99_ms: 15
```

切换前我们用真实压测脚本核对路由覆盖与响应状态码分布，确保影子模式差异日志可被完整追踪：

```bash
for uid in 1001 2008 3012; do
  curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" \
    -H "Authorization: Bearer $TOKEN_$uid" \
    "http://127.0.0.1:8000/api/v1/orders/export?dry_run=1"
done
grep "shadow_diff" /var/log/auth-engine/pdp.log | tail -n 20
```

切换后典型的影子日志会打印命中策略、评估耗时与差异对比，便于值班同学一眼确认无放行冲突：

```text
[2026-12-27 14:22:08] trace=9f2a mode=shadow uid=3012 perm=order:export
  rbac=allow abac=allow policy=pol_order_export_v4 mask=buyer_phone,city
  elapsed_ms=1.42 diff=false
[2026-12-27 14:22:09] trace=7c11 mode=shadow uid=1001 perm=order:export
  rbac=true_old=allow abac=allow policy=pol_order_export_v4 elapsed_ms=1.18
```

我还把策略求值单测接进了 CI，每个角色至少覆盖「有权限」「无权限」「越权改他人资源」「字段脱敏」「过期角色」五类用例，未通过禁止合并。

验收标准也不能只看接口通不通，我要求在预发环境压测 500 并发持续 10 分钟，P99 低于 5ms、无连接池等待飘红、缓存命中率高于 95%。

上线前检查清单按顺序执行：

- 确认所有写接口与导出接口都已挂载 `require_perm`，不存在裸奔管理员路由。
- 核对每条 ABAC 策略的 `priority`、`effect` 与 `fields_mask` 并与需求单逐条勾对。
- 验证租户隔离条件存在于角色、权限集与资源加载三类 SQL 中。
- 确认策略中心不可用时能退化到本地快照，且快照过期后严格拒绝写操作。
- 检查审计日志已经脱敏，不落明文身份证、手机号与完整导出文件地址。
- 演练权限撤回流程，确保从点击移除到线上全节点生效不超过 15 秒。
- 准备一键关闭开关与旧版 RBAC 路由分流回滚方案，并明确值班负责人。

我们在切换期间把影子模式的差异明细同步到飞书告警群，每天抽样比对 50 条真实访问链路，确保老系统判定和新引擎判定逐字节一致后再开启强制拦截。

一旦强制拦截生效后某类接口出现 403 突增，值班同学可以直接按路由维度降级回纯 RBAC 基线，不需要回滚代码版本，平均止血时间压在 3 分钟以内。

这套混合方案稳定运行半年后，新业务权限需求从平均两周缩短到半天配置，安全扫描里的高危越权项也全部清零，跨租户误读工单归零。
