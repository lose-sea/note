# FastAPI OpenAPI 文档定制实战

> 上线三个月后，前端同事在群里问我：这个 `POST /v1/orders` 的 `biz_code` 到底传什么值？
> 我打开 `/docs`，看到的是自动生成的 `string`、`any`、`additionalProp1`。
> 那一刻我承认：框架能自动生成结构，业务语义一个字都没帮你写。

我们交易中台有 47 个 HTTP 接口，全部跑在 FastAPI 上，`/docs` 从第一天就存在。

但真正的联调成本没有下降，前端该问的问题一个没少，只是从接口清单变成了 IM 消息。

这篇文章是我把文档当产品做的一年半里，踩坑、返工、最后收敛成流水线过程的完整记录。

## 一、默认文档为什么不够用

先说结论：默认文档是一个"结构说明书"，不是"使用说明书"。

两者差的那部分，恰好是联调里最贵的部分——取值、约束、失败路径。

我把这部分缺失归成三类空白，每一类都对应过真实的线上事故。

### 1.1 默认文档的三处空白

第一处是语义空白。`status: integer` 告诉你有这个字段，没告诉你 1 到 7 分别是什么状态。

第二处是约束空白。长度上限、正则格式、唯一性要求，这些约束都写在业务代码里，不在 schema 里。

第三处是错误空白。默认只声明 200，422 是框架兜底，业务错误码和 500 完全不在文档里。

三处空白叠加，文档就从"参考"退化成"目录"，没人会真的去查。

### 1.2 业务字段全靠猜

`amount` 是分还是元？`currency` 传 `CNY` 还是数字 `156`？`biz_code` 有没有格式要求？

这类问题不回答，前端只能猜，而猜错的代价由后端承担。

我们最严重的一次事故，是 `amount` 传了元、后端按分处理，一个 199 元的订单只扣了 1.99 元。

三小时里出了 2,300 多单，最后靠对账脚本逐笔补差，财务那边排了两周。

### 1.3 前端联调的真实成本

我拿一个 8 个接口的模块做过对比：文档补全前后，平均联调轮次从 4.5 轮降到 1.8 轮。

按每个接口前后端各 1.5 人天算，8 个接口省下的沟通成本约 6 人天。

这个数字比任何"提升可维护性"的说法都更能说服排期。

| 空白类型 | 典型表现 | 联调多花 | 修法 |
| --- | --- | --- | --- |
| 语义空白 | 枚举值靠猜 | 1.5 轮 | 补 `enum` 与 `description` |
| 约束空白 | 长度超限才报错 | 1 轮 | 补 `Field` 约束参数 |
| 错误空白 | 只知 422 不知错误码 | 2 轮 | 补 `responses` 与错误模型 |
| 示例空白 | 不知道传什么值 | 1 轮 | 补 `examples` |

一张表把三类空白换成三行修法，后面七章就是逐条落实，不玩概念。

补法有一个前提：文档改动必须能被量化，否则你永远说不清到底补完了没有。

我用的量化口径是三个数：必填字段的示例覆盖率、错误码覆盖率、枚举字段的 `enum` 覆盖率，三个都要求 100%。

不达标就当作 bug 处理，挂在同一个看板上，比口头强调有用得多。

覆盖率统计本身不复杂，一次反射遍历就能算出来，难的是让它每天自动跑、每天自动报数。

## 二、从应用元信息开始改造

改造文档不要从接口开始，要从 `FastAPI()` 构造函数开始，因为那是文档的第一屏。

第一屏写错的直接后果是：SDK 生成的基址指向 `localhost`，所有人都得手改。

### 2.1 应用标题与版本号

`title` 不要写 Python 包名，写业务名，比如"订单中心 API"，因为文档站标题直接取它。

`version` 必须与 git tag 对齐，不能停在默认的 `0.1.0`，否则第五章按版本生成文档无从下手。

`summary` 是一句话定位，控制在 30 字内，它会出现在文档站的副标题位置。

### 2.2 标签分组要按业务切

`openapi_tags` 的顺序决定侧边栏顺序。按"用户 → 商品 → 订单 → 支付"的业务流排，比按代码模块排更好找。

每个 tag 都必须有 `description`，这是唯一能在分组层级写说明的地方，也是写"错误码见 4.2 节"这类跳转的唯一机会。

不要用 `default` 标签兜底，没有 tag 的接口会被塞进一个叫 `default` 的垃圾桶里，找起来最费劲。

### 2.3 多服务器与根路径

网关部署时，`servers` 必须写真实域名。我们的实践是生产、预发、沙箱三个都列出来。

如果服务挂在 `/api/v1` 前缀下，用 `root_path` 而不是在每个路由上重复写前缀。

这两个参数漏一个，生成的 SDK 就需要人手改基址，而手改的代码在下次生成时会被覆盖。

还有一个容易忽略的细节：`openapi_url` 默认是 `/openapi.json`，如果你打算把它暴露给公网，务必确认网关没有拦这个路径。

我们曾经因为网关只放行 `/api/*`，导致文档站一直 404，排查了两个下午才发现是路由规则的问题。

```python
from fastapi import FastAPI

app = FastAPI(
    title="订单中心 API",
    version="2.4.0",
    summary="下单、改单、退单的统一入口",
    servers=[{"url": "https://api.example.com", "description": "生产"},
             {"url": "https://api-stg.example.com", "description": "预发"}],
    openapi_tags=[
        {"name": "orders", "description": "订单主流程，错误码见错误码表"},
        {"name": "payments", "description": "支付与退款回调"},
    ],
    contact={"name": "交易中台", "email": "trade@example.com"},
    license_info={"name": "internal"},
)
```

## 三、数据模型的示例与多语言描述

文档里最值钱的两个字是"示例"。一个真实示例顶得上一段 200 字的解释。

多语言描述在国际化团队里也不是加分项，而是必需项——同一个字段要中英两份说明。

### 3.1 字段示例值的三种写法

第一种用 `Field(examples=[...])`，最直观，文档与 SDK 都会带上。

第二种用 `model_config = {"json_schema_extra": {"example": {...}}}`，写在模型级，适合整体请求体示例。

第三种用 `openapi_extra` 挂在路由上，适合手写整段 JSON，代价是失去与模型的联动。

我的选择是：字段级用第一种，请求体级用第二种，只有极特殊的第三方兼容接口才用第三种。

### 3.2 多语言描述的落地方式

Pydantic 的 `description` 只有一个字符串，官方没有 i18n 字段。

我们的做法是在 `description` 里用 ` / ` 分隔中英，同时在 `json_schema_extra` 里挂一个 `x-i18n` 扩展。

这样文档站只显示主描述，而内部的多语言渲染器读 `x-i18n`，两边都不将就。

扩展字段以 `x-` 开头是 OpenAPI 规范允许的，不会被校验器判为非法。

### 3.3 枚举与日期格式约束

枚举一律用 `Literal` 或 `Enum`，不要用 `str` 加注释，因为只有前者会生成 `enum` 列表。

日期时间统一用 `datetime`，并在描述里写清时区，我们约定一律 UTC，前端负责本地化。

金额一律用整数分，字段描述第一句就是"单位：分"，这一句救过我们两次。

还有一个细节：可选字段的默认值要显式写出来，尤其是 `None` 与空字符串的语义差别。

文档里写 `"default": null` 和完全不写，前端理解出来的行为是不同的，前者代表可以不传且结果为 null。

```python
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, Field

class OrderCreate(BaseModel):
    amount: int = Field(..., gt=0, le=10_000_000,
                        description="金额，单位：分 / Amount in cents",
                        examples=[19900])
    currency: Literal["CNY", "USD"] = Field("CNY", description="币种")
    biz_code: str = Field(..., pattern=r"^[A-Z]{2}\d{4}$",
                          description="业务线编码，如 TR0001",
                          examples=["TR0001"])
    paid_at: datetime | None = Field(None, description="支付时间，UTC")
```

上面这段代码生成出来的 schema，前端看一眼就知道该传 `19900` 而不是 `199`。

```json
{
  "OrderCreate": {
    "properties": {
      "amount": {"type": "integer", "minimum": 1,
        "description": "金额，单位：分 / Amount in cents",
        "x-i18n": {"en": "Amount in cents, never yuan"}},
      "biz_code": {"type": "string", "pattern": "^[A-Z]{2}\\d{4}$"}
    },
    "required": ["amount", "biz_code"]
  }
}
```

## 四、鉴权与错误响应文档化

安全和错误是文档里最容易被跳过的两块，也是接第三方时最先被追问的两块。

默认文档在这两块几乎是空白，需要手动补全。

### 4.1 安全方案要声明清楚

用 `HTTPBearer` 而不是裸 `Header`，前者会在文档里生成一个可点击的 Authorize 按钮。

`scheme_name` 要起名字，比如 `BearerAuth`，因为多套鉴权并存时它是唯一区分符。

如果同时有内部 JWT 和第三方 AppKey，声明两个 security scheme，并在路由上用 `Security` 指定具体用哪个。

### 4.2 统一错误响应模型

错误信封我坚持四个字段：`code`、`message`、`trace_id`、`details`。

`code` 是给程序判断的，用大写蛇形；`message` 是给人看的，可以直接展示；`trace_id` 是排查的入口。

`details` 可选，用来放字段级校验错误，结构固定为 `{"field": ..., "reason": ...}`。

有了统一信封，前端只需要写一次错误处理，不用每个接口单独适配。

要注意 FastAPI 的 422 是框架自己抛的，走的是 `RequestValidationError`，默认返回的结构是 `detail` 数组，和我们的信封完全不同。

必须注册一个异常处理器把它改写成统一结构，否则前端会在 422 上写一堆判断分支，这就是坑表里的第三条。

### 4.3 把状态码写进文档

我们的约定是：400 参数错、401 未认证、403 无权限、404 不存在、409 状态冲突、429 限流、500 内部错误。

每个状态码都要配 `description`，写清"什么情况下会返回它"，而不是复述状态码名称。

| 状态码 | 触发条件 | `code` 示例 | 是否可重试 |
| --- | --- | --- | --- |
| 400 | 字段格式或业务校验失败 | `INVALID_AMOUNT` | 否 |
| 401 | token 缺失或过期 | `TOKEN_EXPIRED` | 换 token 后重试 |
| 403 | 越权访问他人订单 | `ORDER_FORBIDDEN` | 否 |
| 404 | 订单号不存在 | `ORDER_NOT_FOUND` | 否 |
| 409 | 幂等键冲突 | `DUPLICATE_REQUEST` | 读原结果 |
| 429 | 超过租户配额 | `RATE_LIMITED` | 退避重试 |
| 500 | 未捕获异常 | `INTERNAL_ERROR` | 有限重试 |

这张表同时是我们对外承诺的一部分，写进文档就等于写进合同。

```python
class ErrorBody(BaseModel):
    code: str = Field(..., examples=["ORDER_NOT_FOUND"])
    message: str = Field(..., examples=["订单不存在或已删除"])
    trace_id: str = Field(..., examples=["7f3a9c1e"])
    details: list[dict] | None = None

ERR = {400: {"model": ErrorBody}, 401: {"model": ErrorBody},
       403: {"model": ErrorBody}, 500: {"model": ErrorBody}}
```

`responses=ERR` 一挂，四个错误响应就都带上了 schema，前端可以据此生成类型。

下面这个处理器补的就是 422 这块缺口，它把校验错误转成 `code=INVALID_FIELD` 并带上字段名。

写到这一步，400 家族的响应结构才算真正统一，SDK 生成的错误类型也只有一个。

```python
from fastapi import Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

@app.exception_handler(RequestValidationError)
async def on_invalid(req: Request, exc: RequestValidationError):
    first = exc.errors()[0]
    body = ErrorBody(
        code="INVALID_FIELD",
        message=f"字段 {first['loc'][-1]} 校验失败",
        trace_id=req.state.trace_id,
    )
    return JSONResponse(status_code=400, content=body.model_dump())
```

## 五、按版本拆分的文档流水线

文档最大的风险不是写得差，是悄悄变了没人知道。

我们把每次发布生成的 `openapi.json` 当成不可变产物，按版本冻结，靠 diff 发现问题。

### 5.1 按版本冻结快照

每次打 tag，CI 导出一份 `<version>.json` 和它的 sha256，一起进制品库。

文件名里的版本号必须与 `FastAPI(version=...)` 一致，不一致就报错中断。

冻结的意义是：线上跑的是哪个版本，就能拿到那一刻的准确文档，而不是被覆盖后的最新版。

整条链路只有四步，任何一步失败都会中断发布，不存在"先生效后补文档"的窗口。

```mermaid
flowchart LR
    A["路由与模型"] --> B["openapi() 生成"]
    B --> C["冻结快照 + hash"]
    C --> D{"diff 检查"}
    D -- 破坏性 --> E["主版本 +1 人工评审"]
    D -- 兼容 --> F["次版本发布"]
    E --> G["生成 SDK 与文档站"]
    F --> G
```

图里那条走"主版本 +1"的分支，是唯一允许人工介入的地方，其余全部自动化。

### 5.2 差异比对与破坏性判定

破坏性变更我定义为四类：删除字段、改字段类型、新增必填字段、收紧校验范围。

这四类都必须在主版本号上体现，否则下游 SDK 会在运行时炸。

非破坏性的（新增可选字段、放宽校验、补描述）走次版本，自动放行。

判定表我们写在 CI 脚本的注释里，评审时有争议就翻这一张，比争论谁的理解更对快得多。

| 变更类型 | 判定 | 版本位 | 通知期 |
| --- | --- | --- | --- |
| 删除字段或接口 | 破坏性 | 主版本 | 30 天 |
| 修改字段类型 | 破坏性 | 主版本 | 30 天 |
| 新增必填字段 | 破坏性 | 主版本 | 30 天 |
| 收紧校验范围 | 破坏性 | 主版本 | 30 天 |
| 新增可选字段 | 兼容 | 次版本 | 7 天 |
| 补描述与示例 | 兼容 | 次版本 | 无需 |

### 5.3 文档产物的存放策略

`docs/openapi/` 只放"已发布"的冻结快照，`base.json` 是上一个正式版。

CI 里生成的临时文件不进 git，避免每次提交都产生巨大的 JSON diff。

历史快照保留最近 12 个版本即可，更早的归档到对象存储，需要用的时候能取回。

```bash
#!/usr/bin/env bash
set -euo pipefail
VER=$(python -c "import app; print(app.app.version)")
mkdir -p docs/openapi
python - <<'PY' > "docs/openapi/${VER}.json"
import json, app
print(json.dumps(app.app.openapi(), ensure_ascii=False, indent=2))
PY
sha256sum "docs/openapi/${VER}.json" > "docs/openapi/${VER}.sha256"
```

```yaml
openapi-guard:
  image: python:3.11-slim
  script:
    - pip install openapi-diff-checker==0.4.2
    - python -m openapi_diff docs/openapi/base.json \
        "docs/openapi/${CI_COMMIT_TAG}.json" --fail-on breaking
  rules:
    - if: $CI_COMMIT_TAG
      when: always
```

## 六、从文档生成并校验客户端

文档写对了，SDK 就是免费赠品；文档写错了，SDK 会把错误放大到每个调用点。

所以生成不是终点，生成后的回归校验才是。

### 6.1 选生成器还是手写

TypeScript 用 `@hey-api/openapi-ts`，Python 用 `openapi-python-client`，这两个对 `oneOf` 和 `enum` 支持较好。

Go 那边我们试过三个生成器，最终选了 `oapi-codegen`，因为它的 `strict` 模式能暴露 schema 里的歧义。

手写 SDK 只在接口少于 10 个且变更极慢时成立，超过这个量级一定会与文档脱节。

选型时我只看一个指标：生成器遇到 `oneOf` 时是报错还是默默退化成一个宽泛类型。

默默退化的那些必须排除，因为它会把 schema 的不严谨藏起来，等你发现时已经在生产上了。

### 6.2 生成结果的回归校验

校验做三件事：生成不报错、类型能编译、关键字段的必填性符合预期。

第三件事最容易被忽略。曾经有个 `amount` 从必填改成可选，SDK 里悄悄变成了 `Optional[int]`，前端一路 `undefined`。

我们在生成脚本里加了一条断言：核心模型的必填字段数量必须与白名单一致，少一个就失败。

### 6.3 契约测试的最小集

契约测试不追求覆盖全部接口，只覆盖"被三个以上下游依赖"的那些。

这些接口用生成的 SDK 发真实请求到沙箱，断言状态码与错误信封结构。

选"被三个以上下游依赖"作为门槛，是为了避免测试集无限膨胀——全部覆盖的维护成本会压垮小团队。

每季度复盘一次依赖关系，掉出门槛的接口就移出测试集，保持在一个能跑完的规模。

跑一次大约 4 分钟，放在合并前，比事后对账便宜得多。

```bash
npx --yes @hey-api/openapi-ts -i docs/openapi/2.4.0.json -o sdk/ts
openapi-python-client generate --path docs/openapi/2.4.0.json \
  --output-path sdk/py --meta none
python -c "
from sdk.py.models.order_create import OrderCreate
assert 'amount' in OrderCreate.__required_keys__
print('sdk contract ok')"
```

## 七、把文档当作接口契约来管

文档一旦被下游依赖，它就升级成契约，修改权限和评审流程必须跟着升级。

这一章讲的是流程，不讲代码，但它决定了前面六章的成果能维持多久。

### 7.1 谁有权修改文档

规则很简单：文档与代码同仓、同 PR、同评审人。

不允许单独提"只改文档"的 PR，也不允许文档落后于代码超过一个发布周期。

这条规则刚推的时候阻力很大，大家觉得多一道手续。半年后没人再提，因为返工确实变少了。

我们设了一个 `CODEOWNERS` 条目，`schemas/` 目录下的改动必须由接口负责人 review。

### 7.2 评审流程怎么落地

评审看三件事，不看格式：新字段有没有示例、新错误有没有状态码、新枚举有没有说明。

我把这三条做成 PR 模板里的勾选项，不勾完不能合并。

配合 CI 的 diff 检查，破坏性变更会直接标红，评审人不可能漏看。

### 7.3 变更通知与版本窗口

破坏性变更提前 30 天通知，非破坏性变更提前 7 天。

通知不是发邮件就完事，要给出迁移示例——把旧调用和新调用并排写出来。

我们维护了一张 `api_contract` 表，每次发布插一条记录，出事时能快速定位"哪个版本改的"。

这张表还有一个用法：把 `spec_hash` 与线上服务的 `/openapi.json` 做比对，能验证"部署的版本和宣发的版本一致"。

不对齐就说明发布流程漏了一步，这个检查我们做成了每天一次的巡检任务。

```sql
CREATE TABLE api_contract (
  version     text PRIMARY KEY,
  spec_hash   text NOT NULL,
  released_at timestamptz NOT NULL,
  breaking    boolean NOT NULL,
  reviewer    text NOT NULL
);

SELECT version, breaking, released_at
FROM   api_contract
ORDER  BY released_at DESC
LIMIT  5;
```

## 八、六个高频坑与上线检查

前面七章是做法，这一章是踩坑清单，按发生频率排序。

清单里的坑有一个共同特征：本地跑得好好的，一进 CI 或者一到联调就暴露。

原因不复杂——文档的正确性依赖运行时反射，而反射的结果很容易被环境变量、导入顺序、甚至 Python 版本悄悄影响。

每个坑都能吃掉半天到两天，而且没有一个是"技术难题"，全是漏项。

### 8.1 六个高频坑复盘

| 坑 | 现象 | 根因 | 处理 |
| --- | --- | --- | --- |
| `version` 没改 | 文档版本与 tag 不一致 | 手写常量忘了升 | 从 tag 注入环境变量 |
| 示例是假数据 | 前端照着传，直接 400 | 示例没跑过校验 | 示例值进单测断言 |
| 422 被当业务错 | 前端解析不到 `code` | 未注册校验异常处理器 | 覆盖 `RequestValidationError` |
| 多个 tag 并存 | 侧边栏顺序乱跳 | `openapi_tags` 未排序 | 按业务流固定顺序 |
| 枚举用 `str` | 生成 SDK 里是 `string` | 未用 `Literal` | 全部改 `Literal`/`Enum` |
| 网关改写路径 | 生成的 SDK 全部 404 | `servers` 写的是内网地址 | 用公网域名 + `root_path` |

第一条和第三条我各踩过两次，都属于"文档看起来对、实际不能用"的假成功，最难排查。

### 8.2 上线前检查清单

清单我会贴在 PR 描述里，逐项打勾，评审人只看没勾的那几行。

- `FastAPI(version=...)` 与本次 tag 完全一致，未硬编码旧值
- `openapi_tags` 覆盖全部路由，无接口落进 `default` 分组
- 所有枚举字段使用 `Literal` 或 `Enum`，生成物中可见 `enum` 列表
- 每个必填字段都有 `examples`，且示例能通过模型校验
- `responses` 覆盖 400/401/403/404/500，统一引用 `ErrorBody`
- `RequestValidationError` 已覆盖，422 也返回统一错误信封
- `servers` 写公网域名，`root_path` 与网关前缀一致
- `docs/openapi/<version>.json` 已冻结，sha256 已归档
- diff 检查无破坏性变更，或有主版本号提升与评审记录
- SDK 生成成功、可编译，核心模型必填字段断言通过

清单不长，但每一行都对应过一次真实的返工。

文档定制这件事，本质是把"口头约定"搬进机器可读的文件里：示例写对、错误写全、版本写死。

做完这些，`/docs` 才从装饰品变成真正的接口说明书。
