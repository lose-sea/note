# FastAPI 请求校验与错误码规范实战

> 我们的开放平台上线第二周，前端同事在群里甩了一张截图：用户点了「保存」，弹窗只有一行 `value is not a valid email address`。
> 那是 FastAPI 默认的 422，字段没中文、没有错误码、`detail` 还是个数组，前端只能把 `msg` 原样丢给用户看。
> 后来我们花两周把校验失败、业务失败、系统失败收敛成一套错误体，这篇记录字段设计、字段定位、多语言与契约测试的完整落地过程。

## 一、422 默认结构带来的三起事故

默认的错误响应不是「不能用」，而是「只能撑到第一个前端接入为止」。一旦有第二个团队来对接，问题会集中爆发。

我们在三种场景里各踩了一次，每次的修复成本都比前一次高，因为改动面从后端一路蔓延到客户端。

### 1.1 前端只拿到一句英文

先看 FastAPI 返回的原样结构，这是所有麻烦的起点：

```json
{
  "detail": [
    {
      "loc": ["body", "user", "email"],
      "msg": "value is not a valid email address",
      "type": "value_error.email"
    }
  ]
}
```

`msg` 是英文，`loc` 里还混着 `body` 这种传输层前缀，`type` 是 `value_error.email` 这种下划线串。

第一个前端团队的做法是直接取 `detail[0].msg` 展示。三个月后我们发现，三个仓库里一共有 7 份各自实现的解析逻辑。

改一句文案要动三个仓库，漏改的那一端直接把英文错误弹给了用户。这类问题不致命，但会持续消耗协作耐心。

我们后来统计过，这 7 份解析逻辑里有 4 份没处理 `detail` 为空数组的情况。请求体整个缺失时 `detail` 就是空数组，前端直接抛 `Cannot read properties of undefined`。

更省事的做法是让后端保证「结构恒定」。一旦响应形状固定，前端只写一次解析，剩下的都只是文案问题。

### 1.2 两种错误体并存

更麻烦的是形态不一致。手动抛的 `HTTPException`，`detail` 是字符串；校验失败，`detail` 是数组。

前端写 `detail.map` 时遇到字符串就白屏，写 `detail.msg` 时遇到数组就拿到 `undefined`。

有一次线上白屏持续了 11 分钟，根因是某个接口从「手动校验」改成了「Pydantic 校验」，返回体从字符串变成了数组。

后端觉得这是一次等价重构，前端却崩了。错误体的结构变化必须被当成接口变更来管理。

我们一度在前端加了兼容层：先判断 `detail` 是不是数组，再分支取字段。兼容层写了 40 行，两个月后没人敢删。

这次之后我们定了一条规矩：错误体的形状变更走接口版本流程，兼容期不超过一个季度，到期必须清理。

### 1.3 错误码缺失的代价

没有错误码，客户端只能靠 HTTP 状态码分支。可 422 覆盖了「邮箱格式错」「昵称太长」「地址不存在」十几类完全不同的原因。

客服拿到一条「提交失败」的工单，无法判断该让用户改哪里；运营想看「哪类失败最多」，日志里只有状态码，没有原因。

这也是我们决定引入 `code` 的直接原因。状态码描述的是协议层的结果，业务层的原因必须单独编码。

| 事故 | 现象 | 根因 | 处置 |
|---|---|---|---|
| 英文文案外泄 | 用户看到 `value is not a valid email` | 直接透传 `msg` | 按原因码查词条 |
| 白屏 11 分钟 | 前端 `detail.map` 报错 | 错误体两种形态 | 统一为对象结构 |
| 客服无法定位 | 工单只有「提交失败」 | 无业务错误码 | 引入 `code` 字段 |

## 二、统一错误体的字段设计与约束

设计错误体时最容易犯的错是「什么都想放」。字段一多，前端不知道该读哪个，后端也不敢删。

我们的约束是：顶层只有四个字段，全部必填，不允许出现 `null`，不允许按接口定制。

### 2.1 四个必填顶层字段

`code` 是业务错误码，稳定、可枚举、进文档；`message` 是可以直接展示的中文兜底；`request_id` 用于串联日志；`errors` 是字段级明细。

`request_id` 看起来最没用，但它是排障时唯一能把用户截图和后端日志对上的线索。我们要求它在响应头里也出现一次。

`errors` 恒为数组，成功时不存在，失败时至少有一个元素。字段校验失败给它多个元素，业务失败给一个空数组。

`message` 不允许为空串，这是硬约束。空串在界面上等于一个没有内容的红框，比一句英文还糟。

还有一条隐规则：顶层字段名不再增加。要放新信息就加到 `errors[]` 里，让老的解析逻辑继续可用。

```python
from pydantic import BaseModel, Field

class FieldError(BaseModel):
    field: str = Field(description="点号路径，如 data.user.email")
    reason: str = Field(description="稳定的原因码，如 EMAIL_FORMAT")
    message: str

class ErrorBody(BaseModel):
    code: str          # 业务错误码，如 USER_EMAIL_TAKEN
    message: str       # 可直接展示的中文兜底
    request_id: str
    errors: list[FieldError] = []
```

### 2.2 errors 数组的最小集合

每个元素必须包含三个键：`field`、`reason`、`message`。少一个就会有人来问。

`field` 用点号路径，不用数组形式。前端拿它去匹配表单控件的 `name` 属性，改一个 `["data","user","email"]` 到 `data.user.email` 能省掉大量胶水代码。

`reason` 是机器读的，`message` 是人读的。两者必须同时存在，因为多语言场景下 `reason` 稳定而 `message` 会变。

我明确禁止在 `errors` 里放 `input`（用户填的原值）。曾经有个接口把用户输入的手机号回显在错误体里，被安全扫描判成敏感信息泄露。

同理，`field` 也只放字段名，不回显用户填的值。日志里记值就够了，响应里没必要。

### 2.3 禁止把异常文本外泄

`str(exc)` 一律不允许进入响应。数据库连接串、内部分表名、SQL 片段都从这里面漏出去过。

统一处理器里只做三件事：给异常打 `request_id`、写一条结构化日志、返回固定文案。

真正的堆栈只进日志，不进响应。这条规则在我们做等保测评时被明确要求过，事后看也确实该这么做。

实现上我们只留一个 `make_error()` 工厂，所有异常处理器都调它。绕开工厂直接返回 `JSONResponse` 的代码，评审一律打回。

## 三、业务错误码与 HTTP 状态映射

状态码告诉基础设施「这次请求怎么了」，错误码告诉业务「具体哪里不对」。两层信息缺一不可。

我们的做法是：HTTP 状态码只用于网关、监控、重试策略；业务错误码用于客户端分支和文案。

### 3.1 编码规则与号段划分

错误码统一 `大写下划线`，前缀表示域，中间表示对象，后面表示原因。长度控制在 8 到 32 字符。

号段按域划分，避免两个团队撞码。域名段一旦分配就不再回收。

| 号段 | 域 | 示例 | 归属团队 |
|---|---|---|---|
| `AUTH_*` | 认证授权 | `AUTH_TOKEN_EXPIRED` | 账号组 |
| `USER_*` | 用户资料 | `USER_EMAIL_TAKEN` | 账号组 |
| `ORDER_*` | 订单 | `ORDER_STOCK_SHORT` | 交易组 |
| `VALIDATION_*` | 请求校验 | `VALIDATION_EMAIL_FORMAT` | 平台组 |
| `SYS_*` | 系统级 | `SYS_INTERNAL_ERROR` | 平台组 |

码表我们放在 `app/errors/codes.py`，用枚举定义。业务代码里禁止出现错误码字面量，重命名时 IDE 能全量替换。

新增一个码要走三步：枚举登记、词条补齐、OpenAPI 声明。漏任何一步 CI 都会拦，这是唯一能防住漂移的办法。

### 3.2 一码一状态的原则

一个错误码只能对应一个 HTTP 状态。反过来一个状态可以对应多个码。

原因很实际：网关的重试规则是按状态码配的。如果 `USER_EMAIL_TAKEN` 有时返回 409、有时返回 422，重试策略就会误判。

我们把这张映射表写进 YAML 配置，服务启动时加载并做一致性断言，重复映射直接启动失败。

启动失败比线上行为不一致好得多。这类配置错误在本地就能暴露，不该留到灰度。

加载时还会做双向断言：每个码有且仅有一个状态，每个状态至少对应一个码。空状态意味着有分支没被覆盖。

### 3.3 重试语义写进状态码

客户端最关心的不是「错在哪」，而是「要不要重试」。所以状态码的选择必须体现重试语义。

`400/422` 不要重试，改参数；`409` 不要重试，先刷新再决定；`429` 要退避重试，读 `Retry-After`；`503` 可重试，但要有上限。

这里有个坑：`Retry-After` 的单位是秒，我们有个网关按毫秒读，退避直接变成 0.5 秒打一次。后来在响应头里显式写了单位。

```mermaid
flowchart TD
    A[请求进入] --> B{Pydantic 校验}
    B -- 失败 --> C[RequestValidationError]
    B -- 通过 --> D[业务逻辑]
    D -- 抛 BusinessError --> E[查错误码表]
    D -- 抛未知异常 --> F[SYS_INTERNAL_ERROR]
    C --> G[组装统一错误体]
    E --> G
    F --> G
    G --> H[按 code 定 HTTP 状态]
    H --> I[写结构化日志]
```

这张图我们直接印在了接入文档第一页。新团队对接时，先看这张图能省掉一半沟通。

## 四、把校验错误精确定位到字段

统一的错误体只解决了「形状」问题，「定位」问题得单独处理，因为 `loc` 元组的信息量和表单需要的路径并不一致。

我们在这上面返工过两次，第一次是因为数组下标，第二次是因为字段别名。

### 4.1 把 loc 转成字段路径

`loc` 的第一个元素是位置来源：`body`、`query`、`path`、`header`、`cookie`。前端要的是业务路径，这一层必须剥掉。

剩下的元素可能是字符串（字段名），也可能是整数（数组下标）。拼接规则不同，混在一起就会拼出 `items.0.name` 这种谁都不认的路径。

```python
from fastapi.exceptions import RequestValidationError

PREFIXES = {"body", "query", "path", "header", "cookie"}

def loc_to_field(loc: tuple) -> str:
    parts = list(loc)
    if parts and parts[0] in PREFIXES:
        parts = parts[1:]
    out: list[str] = []
    for p in parts:
        if isinstance(p, int):
            out.append(f"[{p}]") if out else out.append(str(p))
        else:
            out.append(f".{p}" if out else p)
    return "".join(out) or "__root__"
```

输出是 `data.user.email` 或 `items[0].sku`，正好能对上绝大多数前端表单库的字段命名。

解析时要留个心：`loc` 里可能混入 `__root__`，也可能因为用了 `Annotated` 多出一层。我们用长度兜底，异常情况统一走根级错误。

### 4.2 数组下标与别名的处理

批量提交时 `loc` 形如 `("body", "items", 3, "sku")`，转成 `items[3].sku`，前端才能定位到第 4 行。

这里有个反直觉的点：数组下标从 0 开始，但界面上的「第 4 行」是从 1 数的。我们最后选择把下标作为独立字段 `index` 一起回传。

字段别名更要小心。Pydantic 的 `alias` 让入参叫 `user_email`、内部叫 `email`，`loc` 里出现的通常是外部名字。

如果前端按内部名字找控件，永远找不到。我们的规则是：`loc` 里的名字一律使用客户端可见的名字，不做内部映射。

别名还有个连带问题：错误提示里的字段名要和界面标签一致。我们让前端按 `field` 找控件，标签文案由前端维护，后端不掺和。

### 4.3 只回传用户可改的字段

`__root__` 和跨字段校验（如「结束时间必须晚于开始时间」）产生的错误，`loc` 往往只到模型层级。

这种错误挂到具体字段上是错的，用户会看到一个红框却不知道改哪个。我们让这类错误走 `errors[0].field = ""`，由前端渲染在表单底部。

还有一类是服务端配置错误，比如枚举值表没同步。这类错误不该暴露给用户，统一降级成 `SYS_INTERNAL_ERROR`。

我的判断标准很简单：如果 `message` 没法写成一句「请把 X 改成 Y」，它就不该出现在字段级错误里。

反过来，凡是能写成「请把 X 改成 Y」的，都必须挂到具体字段上。挂不上去说明校验粒度设计有问题，该回去改模型，而不是改文案。

## 五、多语言错误信息的落地方式

多语言不是把中文文案翻译一遍就完事。真正的难点是「哪个字段该翻译」「翻译缺失时返回什么」。

我们的结论是：`message` 可以翻译，`code` 和 `reason` 永远不翻译。

### 5.1 语言协商的优先级顺序

优先级从高到低：请求头 `Accept-Language` → 用户偏好（登录态里的 `locale`）→ 租户默认语言 → 服务端默认。

很多实现只看 `Accept-Language`，结果用户在设置页选了「繁體中文」，接口仍按浏览器语言返回简体。

`Accept-Language` 还带权重，`zh-CN;q=0.9,en;q=0.8` 必须解析 `q` 值再排序，不能直接取第一个。

`q` 缺省按 1.0 处理，最大值也是 1.0。别图省事用 `split(",")[0]`，我们真见过把 `en` 排在前面导致整站变英文的排查过程。

解析失败时不要报错，直接退到租户默认语言。头部格式脏是常态，为一个畸形头返回 400 不值得。

### 5.2 词条表与参数占位

词条按错误码组织，一个码一条，带 `status` 和 `message`。占位符用花括号，参数名与 `errors[].params` 对齐。

```yaml
# locales/errors.zh-CN.yaml
USER_EMAIL_TAKEN:
  status: 409
  message: "该邮箱已被注册"
VALIDATION_EMAIL_FORMAT:
  status: 422
  message: "邮箱格式不正确，请检查 @ 前后是否完整"
VALIDATION_REQUIRED:
  status: 422
  message: "{field} 不能为空"
RATE_LIMITED:
  status: 429
  message: "操作过于频繁，请 {retry_after} 秒后再试"
```

插值时一律用转义后的固定模板，不做字符串拼接。曾经有个词条把用户昵称拼进 `message`，昵称里带 HTML 标签，直接打穿了客服后台。

参数缺失时不回退到空串，而是把整条词条降级成中文兜底。宁可文案不完整，也不要出现「不能为空」前面缺主语的句子。

### 5.3 缺词条时的兜底链路

兜底顺序是：目标语言 → 简体中文 → `code` 本身。任何一层都不能返回空串。

我们在 CI 里加了一个校验：所有 `code` 必须在 `zh-CN` 词条表里存在，新增码漏建词条直接构建失败。

灰度期统计过，缺词条导致的「只显示错误码」占比从 1.7% 降到 0.02%，剩下的都是新加的码还没走完发布流程。

词条表我们只维护 `zh-CN` 和 `en-US` 两套。其余语种交给翻译平台按周同步，避免词条和代码版本脱节。

## 六、客户端契约测试与回归防线

错误体的结构是最容易被无意改坏的东西。因为它不进正常业务流程，单测覆盖率通常极低。

我们的做法是把错误体当契约来测：结构、状态码、字段路径三层都断言。

### 6.1 错误体做快照断言

每个错误码至少一条用例，断言状态码、顶层四个键、以及 `errors[0].field` 的值。

快照的意义在于「结构变化必须显式确认」。有人给错误体加了个 `trace` 字段，快照会红，他必须手动更新并说明原因。

快照文件进版本库，diff 里能直接看到字段的增删。这条比任何文档都有效，评审时没人会漏看一个 JSON 的差异。

```python
import pathlib
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)
FIELDS = {"code", "message", "request_id", "errors"}

def test_validation_error_shape():
    r = client.post("/users", json={"email": "not-an-email"})
    assert r.status_code == 422
    body = r.json()
    assert set(body) == FIELDS
    assert body["code"] == "VALIDATION_EMAIL_FORMAT"
    assert body["errors"][0]["field"] == "email"
    assert body["errors"][0]["reason"] == "EMAIL_FORMAT"
```

### 6.2 OpenAPI 里的错误模型

默认的 422 在 OpenAPI 里只有一句 `HTTPValidationError`。客户端用代码生成器生成的类型是没有 `code` 字段的。

修复方式是给路由显式声明 `responses`，把 `ErrorBody` 挂上去。生成器才会为错误分支产出正确类型。

存量接口有 60 多个，我们写了个脚本扫一遍 `openapi.json`，找出 422 仍指向默认模型的路径，逐个补声明。

顺手统一了 `responses` 的写法，四个通用错误码（400/422/429/500）做成常量复用，避免每个路由抄一遍。

### 6.3 用契约测试卡回归

契约测试放在独立目录，跑得比单测慢，但比 E2E 快得多。我们把三个命令固定在 CI 里。

```bash
# 全量契约测试：对 37 个错误码逐一断言状态码与字段
.venv/Scripts/python.exe -m pytest tests/contract -q

# 只跑错误体快照，改了结构必须显式更新
pytest tests/contract/test_error_shape.py --snapshot-update

# 校验 OpenAPI 里 422 引用的模型没有退化成默认 detail
python scripts/check_openapi_errors.py --schema openapi.json
```

| 检查项 | 覆盖对象 | 失败后果 | 频率 |
|---|---|---|---|
| 错误体快照 | 37 个错误码 | 前端分支失效 | 每次提交 |
| 状态码映射 | 码表 1:1 关系 | 网关误重试 | 每次提交 |
| OpenAPI 模型 | 62 个路由 | 客户端类型缺字段 | 每日 |
| 词条完整性 | `zh-CN` 全量 | 界面只剩错误码 | 每次提交 |

## 七、灰度上线与观测口径调整

错误体一改，所有客户端的错误分支都会动。所以这次上线我们按接口变更处理，不敢一把梭。

灰度分三步：只写日志不改响应、响应里加新字段、彻底替换旧结构。

### 7.1 双写期与兼容开关

第一周只做一件事：把新结构的错误体写进日志，响应保持原样。目的是看真实流量里到底有哪些 `loc` 形态是我们没覆盖的。

结果发现 3 类漏网：`header` 里的 token 校验错误、`path` 参数类型错误、以及文件上传的 `multipart` 字段错误。

第二周加开关 `ERROR_ENVELOPE_MODE`，取值 `legacy`、`both`、`strict`，按路由分组推进，而不是全局打开。

`both` 模式下响应同时带 `detail` 和 `code` 等新字段，老客户端读旧字段，新客户端读新字段。

双写期的成本是响应体大了一圈，平均增加 180 字节。按日均 400 万次请求算，带宽多花一点，但换来的回退能力值这个价。

### 7.2 三个必须新增的指标

原来的监控只看 5xx 比例，改了错误体之后这个指标完全不够用。我们补了三个：

按 `code` 维度的错误率、`errors` 数组平均长度、以及「只显示错误码」的响应占比。

第三个指标最能说明问题。它升高意味着词条缺失或语言协商失败，用户看到的是 `VALIDATION_EMAIL_FORMAT` 这种机器串。

这三个指标都按 `code` 打标签，基数控制在 40 以内。标签太多会把时序库写爆，我们为此交过一次学费。

### 7.3 灰度数据的一次复盘

灰度 30% 流量那周，`VALIDATION_REQUIRED` 的占比从 12% 涨到 31%，看起来像回归。

查下来是好事：以前这类错误在 `detail` 里排第二位，前端只展示第一条，用户看不到；现在全量返回，统计口径变了。

这提醒我一件事：错误体改造会同时改变「观测口径」和「用户体验」，两件事的变化必须分开看。

复盘时我们把「口径变化」单独记了一页，和「功能变化」分开。下次有人问「为什么错误率涨了」，答案在那一页上。

```sql
-- 错误码落地表，按天聚合，用于灰度期对比
CREATE TABLE api_error_daily (
  day         date     NOT NULL,
  code        text     NOT NULL,
  http_status smallint NOT NULL,
  hits        bigint   NOT NULL DEFAULT 0,
  PRIMARY KEY (day, code)
);

SELECT code, http_status, sum(hits) AS hits
FROM api_error_daily
WHERE day >= current_date - 7
GROUP BY code, http_status
ORDER BY hits DESC
LIMIT 20;
```

## 八、六个高频坑与上线前检查清单

这套东西做完，回头看真正花时间的不是设计，而是那些「以为写对了」的细节。

下面六条我们全踩过，每条都能在半天内修好，前提是你知道它存在。

### 8.1 六个高频坑与对策

| 坑 | 现象 | 根因 | 处置 |
|---|---|---|---|
| 处理器注册顺序错 | 自定义处理器不生效 | `RequestValidationError` 被默认接管 | 用 `@app.exception_handler` 精确注册 |
| `errors` 返回 `null` | 前端 `.length` 报错 | 默认值写成了 `None` | 模型里用 `default_factory=list` |
| 状态码与码表不一致 | 网关反复重试 | 两处各写一份映射 | 码表唯一来源 + 启动断言 |
| 校验器吞掉原错误 | 只返回一条自定义文案 | `raise ValueError` 覆盖了全部 | 抛 `PydanticCustomError` 带原因码 |
| 中间件短路响应 | 错误体缺 `request_id` | 中间件直接返回 JSONResponse | 统一走 `make_error()` 工厂 |
| 异常顺序覆盖 | 业务错误被包成 500 | `except Exception` 在前 | 具体异常写在前面 |

表格按踩坑频率排序。第一条最常见：处理器注册了却仍返回默认结构，八成是被 `StarletteHTTPException` 的默认处理器抢了先，得用更具体的异常类注册。

### 8.2 上线前必查清单

- 所有错误响应都由同一个工厂函数产出，日志里抽样 20 条确认结构一致
- 37 个错误码在码表、词条表、OpenAPI 三处都存在，无孤儿码
- 每个码只映射一个 HTTP 状态，启动断言通过
- `errors[].field` 抽检 30 条边界样本：嵌套对象、数组下标、跨字段校验
- 响应中不含 `str(exc)`、SQL、连接串，安全扫描零告警
- `request_id` 同时出现在响应体和响应头
- 契约测试在 CI 里为必过项，快照变更需两人确认
- 灰度按路由分组推进，`ERROR_ENVELOPE_MODE` 可 5 分钟内回退到 `legacy`
- 监控新增按 `code` 的错误率面板，告警阈值按上周基线浮动 30%

清单里最容易被跳过的是最后一条。阈值不定，灰度期的正常波动就会被当成故障，半夜被叫起来看一个其实没坏的接口。

最后补一句判断标准：一个好的错误响应，应该让用户知道「改哪里」，让客服知道「查什么」，让开发知道「谁的问题」。

三条同时满足，这套规范才算真正落地，否则它只是换了种格式的英文报错。
