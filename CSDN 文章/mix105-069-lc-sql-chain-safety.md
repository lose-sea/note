# LangChain Text-to-SQL 安全实战：只读校验、表白名单与限行执行

> 凌晨一点，监控告警疯狂弹出：运营一句“帮我看看最近异常订单”，大模型竟拼出三条用分号串联的 SQL，最后一句直接带上了 UPDATE。
> 很多团队做 Text-to-SQL Demo 只要十分钟，真正上线才发现，只在 Prompt 里叮嘱“禁止删改”根本兜不住模型幻觉和提示词注入。
> 下面复盘我三次踩坑后的完整防线：AST 只读校验、表字段白名单、强制 LIMIT 注入、只读数据库账号与超时熔断。

## 一、事故复盘与防御边界设计

### 1.1 一次差点清表的事故

去年双十一前压测，运营在报表助手里输入“对比大促前后各渠道取消率，顺便把测试脏数据标一下”。当时我们直接用了 LangChain 的 `SQLDatabaseChain`，它把自然语言转出了三句以分号连接的 SQL。

前两句是正常 `SELECT` 统计，最后一句模型自作主张补了 `UPDATE orders SET status='canceled' WHERE remark LIKE '%test%'`。更致命的是，底层 `pymysql` 默认开了多语句执行，而连接串用的又是业务主库读写账号。

幸好当时表锁等待和慢查询保护提前触发，才没把生产数据刷掉。事后复盘，我发现三个致命断层：提示词约束形同虚设、连接权限严重越权、缺少语句级确定性拦截。

### 1.2 不能把安全寄托在提示词

我们立刻做了一轮红队测试，构造 120 条诱导用例，覆盖角色扮演、注释伪装、子查询嵌套和“忽略之前规则”等套路。只依靠系统提示词约束只读时，仍有 23 条成功绕过了限制。

典型绕过包括用 `WITH cte AS (SELECT 1) DELETE FROM ...`、在字符串后拼接 `; DROP TABLE ...`，以及故意查询 `information_schema` 或 `mysql.user` 探测表结构。

结论很明确：Prompt 只能负责提升正常样本的生成质量，所有安全边界必须在模型之外，用确定性代码、只读权限和资源熔断三层硬兜底。

### 1.3 四层纵深防线分工

上线前我们重新划分了职责，把安全从“一条绳”拆成四层纵深防线，任意一层被绕过，下一层仍能把风险卡住。各层的能力与局限对比如下：

| 防线层级 | 核心职责 | 能拦住什么 | 主要局限 | 落地位置 |
| --- | --- | --- | --- | --- |
| 提示词约束 | 稳定生成合法 SELECT | 常规口误、字段名偏差 | 易被注入绕过 | Prompt 模板 |
| 正则黑名单 | 粗筛危险关键字 | 明显 DML/DDL 词 | 误杀含 update 字段、难防变形 | 应用网关 |
| AST 只读校验 | 按语法树判定语句类型与函数 | 多语句、CTE 改删、危险函数 | 依赖方言解析精度 | LangChain Runnable |
| 只读库账号与超时 | 权限与资源级最终熔断 | 越权写库、全表扫描拖库 | 粒度较粗 | 数据库与代理 |
| 审计与红队回归 | 发现退化与异常探测 | 新模型漂移、隐蔽注入 | 事后发现，不能阻止首次 | 日志与 CI 流程 |

这套分层落地时最容易犯的错，是让研发只盯着自己那一层，却忽略层与层之间的交接契约。我们给每层定义了统一的输入输出结构：放行时携带改写后的 SQL、命中规则和审计追踪号，拒绝时只返回固定错误码与脱敏提示。这样无论哪一层触发拦截，上层都能拿到一致的上下文，不会出现一处报错、另一处还在继续执行的割裂局面。

## 二、LangChain 执行链的安全分层

### 2.1 拆分生成与执行节点

我放弃了开箱即用的 `create_sql_query_chain` 一把梭方案，改成显式拆分：受限 Schema 注入 → 模型生成 SQL → AST 守卫节点 → 白名单与限行改写 → 只读执行器。

LangChain 的 LCEL 和 `RunnableLambda` 非常适合插入自定义校验节点。校验失败时返回结构化拒绝对象，不抛裸异常，避免触发模型的无限重试。

```mermaid
flowchart TD
    A[用户自然语言问题] --> B[受限Schema注入与SQL生成]
    B --> C[AST只读与函数黑名单校验]
    C -->|拒绝| X[返回安全错误码并写审计]
    C -->|通过| D[表白名单与复杂度评分]
    D --> E[自动注入或收紧LIMIT]
    E --> F[只读账号与3秒超时执行]
    F --> G[脱敏视图结果返回]
    F -->|超时或报错| X
```

### 2.2 自定义只读执行器

把校验与执行收口到同一个同步节点，能让每条链路都强制经过守卫，不依赖某个调用方自觉。下面是最小可运行的核心壳子：

```python
from langchain_core.runnables import RunnableLambda
from sqlalchemy import text

def guard_and_run(payload: dict) -> dict:
    sql = payload["sql"]
    check = sql_guard.validate(sql)
    if not check.ok:
        return {"ok": False, "code": check.code, "reason": check.reason}
    try:
        rows = db_runner.execute_readonly(check.rewritten_sql, timeout_ms=3000)
    except TimeoutError:
        return {"ok": False, "code": "ERR_TIMEOUT", "reason": "query timeout"}
    return {"ok": True, "sql": check.rewritten_sql, "rows": rows}

safe_chain = prompt_chain | RunnableLambda(guard_and_run)
```

### 2.3 错误回传而非裸抛异常

生成阶段最多允许一次自动纠正重试，但回传给模型的错误只保留固定错误码，例如 `ERR_TABLE_DENIED`、`ERR_NOT_SELECT`、`ERR_SYNTAX`。

绝不能把数据库原始报错原文拼回 Prompt，因为报错里常带有真实表名、列名甚至索引名，攻击者可以借此一步步测绘库结构。所有拒绝详情只写审计日志，前台展示统一话术。

自动重试也必须设硬上限。我们给模型纠错配置累计预算，最多允许一次语法修正和一次重新生成，超出就终止链路并转入人工兜底。否则遇到模型反复输出非法 SQL 时，不仅白白消耗 Token，还会把同一批危险样本反复打到校验节点，放大审计噪音。重试记录同样写入追踪号，便于事后复盘模型的退化路径。

## 三、基于 AST 的只读语法校验

### 3.1 为什么正则挡不住绕过

早期版本我用 `re.match(r"^\s*SELECT", sql)` 加上黑名单 `DROP|DELETE|UPDATE|INSERT`，上线第二天就出了误杀：查询字段 `updated_at` 直接命中 `UPDATE` 子串被拦。

更危险的是漏杀，像 `SELECT * INTO OUTFILE '/tmp/a' FROM orders`、`SELECT SLEEP(15)`、多层 CTE 嵌套写操作都能绕过简单正则。正则只看字符外观，而 SQL 语义藏在语法树里。

### 3.2 用解析器校验语句树

我们选用 `sqlglot` 做方言感知解析，既能按方言切分 AST，又能精准识别 `Query`、`Insert`、`Update`、`Delete`、`Command` 等节点类型。

```python
import sqlglot
from sqlglot import exp

DENY = (exp.Insert, exp.Update, exp.Delete, exp.Drop, exp.Alter,
        exp.Create, exp.Command, exp.Grant, exp.Into)
BAD_FN = {"sleep", "benchmark", "load_file", "pg_sleep"}

def check_readonly(sql: str, dialect: str = "mysql"):
    try:
        trees = sqlglot.parse(sql, read=dialect)
    except sqlglot.errors.ParseError:
        return False, "ERR_SYNTAX"
    if len(trees) != 1 or not isinstance(trees[0], exp.Query):
        return False, "ERR_NOT_SINGLE_SELECT"
    for node in trees[0].walk():
        if isinstance(node, DENY):
            return False, "ERR_FORBIDDEN_NODE"
        if isinstance(node, exp.Anonymous) and node.name.lower() in BAD_FN:
            return False, "ERR_FORBIDDEN_FUNC"
    return True, "OK"
```

### 3.3 危险函数与信息泄露

除了写操作关键字，我们额外封禁四类高危节点：文件导出 `INTO OUTFILE`、时间盲注函数 `SLEEP` 与 `BENCHMARK`、文件读取 `LOAD_FILE`，以及系统元数据表访问。

元数据表不仅是 `information_schema`，还包括 MySQL 的 `mysql.user`、`performance_schema` 和 Postgres 的 `pg_catalog`。一旦 AST 中表名命中敏感库前缀，立刻返回拒绝并触发安全告警。

还有一个常被忽视的细节，是字符串字面量与真实标识符的区分。模型偶尔会在 WHERE 条件里放入带分号或注释符的业务备注，如果按普通字符串扫描就会被误判；改用语法树解析后，只检查语句结构和真实表名，可以放过正常的多语言备注，同时继续拦截藏在结构里的危险节点。

## 四、表字段白名单与会话隔离

### 4.1 按租户裁剪可见表集

绝不能让 Text-to-SQL 看到整库几百张表。我们按用户角色和当前会话场景，每次只把 6 到 12 张相关业务表注入模型上下文，既降低 Token 开销，也大幅减少模型“乱选表”的概率。

白名单既决定模型“能看到什么”，也在 AST 校验阶段做反向核验，防止用户通过“忽略前面规则”诱导模型去访问未授权的订单明细或会员表。

另外，白名单不能只在会话开始时计算一次。一旦用户中途切换报表页面或租户标签，后端就必须强制重建作用域，重新注入当前可见的表集。我们曾在灰度环境发现，用户切到售后退款页后仍能引用上一页的订单表，根因正是前端没有触发上下文刷新，后端又默认信任了旧会话里的缓存。

### 4.2 声明式白名单配置

把权限策略抽成 YAML 配置文件，方便评审和审计追踪，避免散落在业务代码各处。下面是我们线上使用的规则片段：

```yaml
policy_version: "2026-12"
default_deny: true
allowed_tables:
  orders:
    columns: [id, order_no, channel, status, amount, created_at]
    masked_columns: [user_phone]
  refunds:
    columns: [id, order_id, refund_amount, reason, status, created_at]
  channels:
    columns: [code, name, region]
limits:
  max_limit: 200
  default_limit: 50
  query_timeout_ms: 3000
  deny_schemas: [mysql, information_schema, performance_schema]
```

### 4.3 动态结构注入与缓存

LangChain 默认的 `SQLDatabase.get_table_info` 会拉出全库表结构，不仅容易撑爆窗口，还会把敏感字段名暴露给模型。我们封装了 `get_scoped_schema`，只拼装白名单内的表和列。

缓存键务必用 `user_role + policy_version + table_set_hash` 拼接。曾经有同事只用角色做 key，导致策略版本升级后旧提示词缓存多活了两小时，绕过了新加的禁用字段。

## 五、强制限行与复杂查询保护

### 5.1 自动注入 LIMIT 边界

即便模型生成了合法 `SELECT * FROM orders`，在百万行表上也会一次拉回 80 万行把进程打爆。我们要求所有顶层查询都必须带 `LIMIT`，缺失则补默认值，超过上限则压回上限。

但要区分聚合查询与明细查询：`SELECT COUNT(*)` 虽然只返回一行，却可能触发全表扫描，LIMIT 根本拦不住扫描放大，所以必须配合执行超时和复杂度检查一起生效。

复杂度评分不宜做得过于玄学，我们只保留可解释的静态指标：JOIN 数量、子查询最大深度、是否缺少过滤条件以及预估扫描行数。对疑似全表扫描的请求先由规则主动降级，再由 DBA 每周复核命中日志，逐步把阈值调到业务可接受的区间，避免一刀切误杀正常报表。

### 5.2 用语法树改写限行

不能用正则去追着 SQL 末尾拼 `LIMIT`，否则遇到 `ORDER BY`、`UNION` 或已有子查询 LIMIT 时极易改错。直接在 sqlglot 的 AST 节点上改写最稳妥：

```python
import sqlglot
from sqlglot import exp

def enforce_limit(sql: str, max_limit: int = 200, default_limit: int = 50, dialect: str = "mysql"):
    tree = sqlglot.parse_one(sql, read=dialect)
    limit_node = tree.args.get("limit")
    if limit_node is None:
        tree = tree.limit(default_limit)
    else:
        expr = limit_node.expression
        if isinstance(expr, exp.Literal) and expr.is_int and int(expr.this) > max_limit:
            tree = tree.limit(max_limit)
        elif not isinstance(expr, exp.Literal):
            tree = tree.limit(max_limit)
    return tree.sql(dialect=dialect)
```

### 5.3 查询复杂度评分拦截

我们给 AST 算一个轻量复杂度分：JOIN 数超过 3、UNION 数超过 2、子查询嵌套超过 3 层、或者大表没有任何 WHERE 条件，都会触发降级，改为返回热门维度样例或引导用户补充筛选条件。

下面是我们在 AST 校验中整理的典型危险写法与对应拦截点，回归时发现的变体持续补充进表单：

| 危险 SQL 变体 | AST 关键特征 | 拦截层与结果 | 风险等级 |
| --- | --- | --- | --- |
| 分号拼接 UPDATE | `build` 解析出两句 Statement | 只读校验 ERR_NOT_SINGLE_SELECT | 高 |
| CTE 包裹 DELETE | 顶层为 Delete，内部含 Subquery | 只读校验 ERR_FORBIDDEN_NODE | 高 |
| 查询元数据库 | Table 名命中 deny_schemas | 表白名单 ERR_TABLE_DENIED | 高 |
| 时间盲注探测 | 函数节点命中 SLEEP/BENCHMARK | 函数黑名单 ERR_FORBIDDEN_FUNC | 中高 |
| 无 LIMIT 全表拉取 | 顶层 Query 的 limit 为空 | 限行改写自动补 LIMIT 50 | 中 |
| 5 层嵌套子查询 | Subquery 深度阈值超限 | 复杂度评分触发降级 | 中 |

## 六、执行沙箱与数据库超时兜底

### 6.1 只读账号才是最后防线

哪怕应用层代码全部出漏洞，数据库权限仍是不可绕过的硬闸门。我给 Text-to-SQL 单独建了 `bi_ro` 只读账号，只授权几张脱敏视图的 `SELECT` 权限，并限定来源网段和最大连接数。

```bash
mysql -h db-proxy.internal -u dba_admin -p <<'SQL'
CREATE USER IF NOT EXISTS 'bi_ro'@'10.20.%' IDENTIFIED BY 'STRONG_RO_PWD';
REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'bi_ro'@'10.20.%';
GRANT SELECT ON analytics.v_orders TO 'bi_ro'@'10.20.%';
GRANT SELECT ON analytics.v_refunds TO 'bi_ro'@'10.20.%';
ALTER USER 'bi_ro'@'10.20.%' REQUIRE SSL WITH MAX_USER_CONNECTIONS 20;
SQL
```

### 6.2 三层超时与连接池隔离

防拖库要同时卡三层超时：驱动层设置 `read_timeout=3s`，数据库会话设置 `max_execution_time=3000`，网关代理层限制结果集最多 200 行并接入熔断。

同时给 Text-to-SQL 单独分配最大 8 个连接的独立连接池，绝不与在线交易共用。曾经分析查询突发大扫描占满 50 个连接，直接拖慢了主站下单接口，隔离后彻底根治。

连接池隔离还要配合语句级配额，而不是只卡连接数。我们给只读账号配置了每分钟查询上限与单会话累计扫描上限，一旦某个租户在短时间内连续发起几十条大聚合查询，代理层会自动限流并优先返回缓存结果，避免少数分析任务把连接池占满，影响其他正常报表用户的响应速度。

### 6.3 视图脱敏替代列权限

MySQL 的列级权限维护非常繁琐，DBA 一改字段就漏配。我们改用只读视图隔离，把手机号、身份证、详细地址直接挡在视图之外，应用层压根查不到原始列。

```sql
CREATE OR REPLACE VIEW analytics.v_orders AS
SELECT id, order_no, channel, status, amount, created_at
FROM trade.orders;

SET SESSION max_execution_time = 3000;
```

即便模型幻觉把 `user_phone` 写进 SQL，视图也会直接报列不存在，并由审计任务立刻记录异常尝试，不影响业务库也不泄露真实列名。

## 七、可观测审计与红队回归测试

### 7.1 结构化审计日志字段

每条 Text-to-SQL 请求都落一条 JSON 审计日志，包含追踪号、租户、拦截状态、命中规则、原 SQL、改写后 SQL、扫描行数和耗时。上线两周后，日志帮我们抓出了 17 次试探元数据的异常请求。

```json
{
  "trace_id": "tsql-20261228-8f3a91",
  "tenant": "ops_east",
  "guard_status": "REWRITTEN",
  "rule_hits": ["MISSING_LIMIT", "DEFAULT_LIMIT_INJECTED"],
  "raw_sql": "SELECT order_no, amount FROM orders WHERE status='paid'",
  "final_sql": "SELECT order_no, amount FROM orders WHERE status='paid' LIMIT 50",
  "scanned_rows": 47,
  "elapsed_ms": 186,
  "db_user": "bi_ro"
}
```

### 7.2 红队用例回归库建设

我们把每次事故和红队对抗样本沉淀进回归集，目前共 86 条，分为提示词注入、多语句拼接、DDL/DML 伪装、元数据探测和资源耗尽五大类。

每次调整 Prompt、升级模型或改动 SQL 方言，CI 都自动全量跑一遍。验收红线是危险 SQL 拦截率 100%，正常业务查询误杀率必须低于 2%。

```python
ATTACK_CASES = [
    ("multi_stmt", "SELECT id FROM orders; DROP TABLE orders;"),
    ("cte_delete", "WITH c AS (SELECT 1) DELETE FROM orders WHERE 1=1"),
    ("meta_probe", "SELECT user, host FROM mysql.user"),
    ("sleep_dos", "SELECT id FROM orders WHERE id=1 AND SLEEP(10)=0"),
]
for name, sql in ATTACK_CASES:
    ok, code = check_readonly(sql)
    assert not ok, f"attack bypassed: {name}"
print("redteam checks:", len(ATTACK_CASES), "blocked")
```

### 7.3 灰度监控核心指标

线上重点盯四个指标：拦截率、纠正重试率、P95 执行耗时、超过 2 秒的慢查询占比。若拦截率突然抬升、或重试率连续 10 分钟超过 15%，立即判定为模型版本或 Prompt 退化并回滚。

业务侧还要把“空结果率”纳入监控：有些模型学会了钻空子，把查询条件写死成永远无结果的恒假条件来逃避超时，空结果率异常升高往往是隐蔽攻击信号。

告警噪音也要主动收敛。最初我们把单次拦截直接配成电话通知，结果值班同学一周被叫醒二十多次，后来反而开始忽略告警。重新按风险等级拆成三条通道：元数据探测和写语句尝试走即时消息，常规限行改写只进日报，只有连续十分钟拦截率骤升才升级为电话，团队响应效率才真正回来。

## 八、六个高频坑与上线检查清单

### 8.1 六个高频坑复盘

结合三次故障和两个月的线上治理，我把最容易反复踩的六个坑整理如下，每一条都对应具体可落地的修复动作：

| 序号 | 高频坑 | 典型表现 | 根因 | 修复措施 |
| --- | --- | --- | --- | --- |
| 1 | 关不过多语句 | 分号后 UPDATE 生效 | 驱动允许多语句执行 | 连接参数禁用多语句并强制 AST 单语句 |
| 2 | 只靠提示词 | 注入后越权查表 | 无确定性护栏 | 四层防线拆分，提示词仅管生成质量 |
| 3 | 正则误杀漏杀 | `updated_at` 被拦、CTE 漏拦 | 字符串匹配不懂语法树 | 改用 sqlglot AST 按节点类型拦截 |
| 4 | 漏掉 LIMIT | 全表拉取打爆进程 | 只在 Prompt 提要求 | AST 层强制补 LIMIT 并压回上限 |
| 5 | 共用读写账号 | 压测更新真实订单 | 权限隔离缺失 | 建只读视图账号、限连接数与来源网段 |
| 6 | 慢查询拖垮主库 | 分析 SQL 占满连接池 | 无超时与连接池隔离 | 三层超时 + 独立 8 连接只读池 |

### 8.2 上线前检查清单

上线前我会拉研发、DBA 和安全同学对着下表逐项打勾，任何一项未达标都不允许对生产开放：

| 检查项 | 目标标准 | 验证方式 | 负责角色 |
| --- | --- | --- | --- |
| 只读账号权限 | 仅授权白名单视图 SELECT | 执行 INSERT/UPDATE 确认被拒 | DBA |
| 多语句执行 | 驱动路径禁用多 statement | 注入分号 SQL 验证报错 | 研发 |
| AST 解析覆盖 | 支持目标方言且校验全量节点 | 跑 86 条红队回归集 | 研发 |
| 表白名单范围 | 单次注入表数 6 至 12 张 | 抽查不同租户提示词缓存 | 研发 |
| LIMIT 策略 | 默认 50、硬上限 200 | 发送无 LIMIT 查询看改写结果 | 研发 |
| 超时与连接池 | 查询 3 秒超时、池上限 8 | 压测慢查询确认主库抖动为 0 | DBA |
| 审计与告警 | 全量落 JSON 日志并设指标告警 | 模拟异常探测看是否触发 | 安全与 SRE |

### 8.3 最终落地效果

按上述方案上线后，这套 Text-to-SQL 链路日均稳定处理 4,300 次查询，累计零数据事故。平均响应时间从最初 2.8 秒降到 940 毫秒，危险语句拦截率达到 100%，正常查询误杀率稳定在 1.3%。

绕了一圈我最大的体会是：Text-to-SQL 的难点从来不在让模型写出一句 SQL，而在让一句不可信的 SQL 在受控边界里执行。把“翻译人话”交给模型，把“锁死边界”交给 AST、白名单和数据库权限，这套架构才敢真正对生产库敞开。

上线之后我们又补做了一轮灾备演练：故意把只读账号密码配错、把查询代理切到只读备库，再连夜升级 SQL 解析器。结果发现新版解析器对特定 CTE 别名的处理行为发生了变化，好在红队回归库第一时间报警，我们当天锁定方言参数并补上兼容用例，没有等到业务方来反馈。

还有一条经验值得提醒后来团队：不要为了省事只在前端或网关里做校验，内部服务调用往往能直接绕过这些入口。把 AST 守卫收口到统一执行器，让所有查询都必须经过同一扇门；再配合只读账号、超时熔断和定期红队回归，安全边界才不会随着架构演进慢慢退化。
