# FastAPI 数据校验实战：Pydantic v2 自定义校验器与错误标准化

> 接口上线后最怕的不是校验失败，而是失败得千奇百怪：同一类错误今天返回 `detail`，明天返回字段路径，前端每次都要猜。把 Pydantic v2 的校验能力与统一错误契约组合起来，FastAPI 项目才能既快又稳。

很多团队把数据校验理解成“类型对不上就报 422”，这其实只覆盖了最浅的一层。真实业务里，一个创建订单接口要处理大小写不一致的 SKU、前端误传的空字符串、优惠券门槛、跨字段金额关系、别名兼容、响应字段裁剪，以及给移动端和后台管理系统看的差异化文案。若把这些判断散落在路由函数里，代码很快会变成一串嵌套 `if`，错误格式也会随着开发人数增加逐渐失控。

本文从一个可落地的工程视角展开：不追求把 Pydantic v2 的所有 API 都讲一遍，而是聚焦“怎么把校验器写对、把错误返回统一、把性能成本控住”。文中的例子都围绕订单创建场景，既包含字段级规则，也包含模型级规则，最后给出一份能直接用于代码评审的检查清单。

## 一、Pydantic v2迁移的价值与风险

Pydantic v2 最重要的变化不是新增了几个装饰器，而是校验内核被重写为 `pydantic-core`。核心逻辑以 Rust 实现，Python 层更多承担模型定义与调度。对 FastAPI 项目来说，这意味着同一份请求体在路由进入业务代码之前，类型解析、约束检查、默认值填充会走一条更短、更确定的路径。单个请求的差距可能不明显，但在列表导入、批量下单、高频查询等场景中，累积收益非常可观。

### 1.1 内核变化带来的收益

先说速度。`pydantic-core` 把重复的字段遍历、类型转换和错误收集放到编译后的核心中，Python 回调只在自定义校验器等必要位置发生。模型定义完成后，Pydantic 会编译出可复用的 core schema，后续同类请求不必每次重新推导字段规则。FastAPI 又在依赖解析层做了缓存，所以常见写法下，“模型构建”成本主要发生在应用启动或首次声明阶段，而不是每个请求都重来一遍。

再说可维护性。v2 把“校验输入”与“输出序列化”拆得更清楚：`model_validate` 负责入参，`model_dump`、`model_dump_json` 负责出参；`response_model` 则让 FastAPI 按响应模型过滤和转换数据。v1 时代常见的 `parse_obj`、`dict`、`json` 仍在兼容层里，但如果新项目继续混用，警告会越来越多，行为也容易和文档示例对不上。

### 1.2 旧接口迁移的风险

迁移时最容易踩的坑，是以为把 import 改掉就完成了。实际上 `@validator` 对应 `@field_validator`，`@root_validator` 对应 `@model_validator`，而且模式参数从 `pre=True` / `pre=False` 变成了 `mode='before'` / `mode='after'`。如果只改装饰器、不改参数，校验器可能在你以为“已经清洗过”的字符串上执行，结果拿到的还是原始对象。

另一个风险是错误对象结构变化。v1 项目里有人习惯直接把 `exc.errors()` 原样返回，v2 的错误里可能带有更丰富的上下文和输入片段。直接外吐不仅格式不统一，还可能把用户密码、令牌或内部字段名带到响应里。迁移到 v2 的最好时机，就是顺手把错误响应契约固定下来。

下面这张图描述的是一条典型的 FastAPI 校验链路。把它记在心里，后面讨论 `before`、`after` 和异常标准化时就不容易混乱：

```text
Input --> Field(before) --> Core checks --> Field(after) --> Model --> API
```

## 二、字段校验器与模型校验器的分工

字段校验器解决“单个值是否合法”，模型校验器解决“多个值组合起来是否合法”。这个分工看起来简单，却是代码能否长期保持清晰的关键。不要在字段校验器里访问另一个字段的完整状态，也不要为了一个只依赖 `qty` 的规则去写模型校验器。越早把职责边界画清楚，后面排查错误时越容易定位。

### 2.1 字段校验器的适用范围

字段校验器最适合做两件事：一是把外部输入整理成内部想要的形态，例如去除首尾空白、统一大小写、把空字符串归一成 `None`；二是在类型已经确定后做语义判断，例如优惠码前缀、日期区间、枚举组合。对应到 v2，就是 `@field_validator("sku", mode="before")` 和 `@field_validator("coupon", mode="after")`。

`mode='before'` 拿到的是 Pydantic 类型转换之前的值，可能是 `str`、 `int`，也可能是 `None` 或一个奇怪的列表。它的优势是有机会“抢救”脏数据，例如把全角空格删掉；代价是你必须自己防御各种类型。`mode='after'` 拿到的是已经通过基础类型检查的值，代码更短，也更安全，但不能再处理“字符串转整数”这类前置转换。若输入里混入全角数字或非字符串对象，`before` 阶段要能安全兜底。

### 2.2 模型校验器的取舍

模型校验器常见的写法是 `@model_validator(mode="after")`，它接收已经构造好的模型实例，适合比较 `start_at` 与 `end_at`、检查 `password` 与 `confirm_password`，或者判断金额字段之间的倍数关系。若你确实需要在字段校验之前读取原始字典，可以用 `mode='before'`，但这类逻辑要谨慎，因为它绕过了部分字段级规整。

v1 的 `@root_validator` 在 v2 中被 `@model_validator` 取代。迁移时不要简单搜索替换：旧版 `values` 字典在新版 `after` 模式中变成了模型自身属性，访问方式从 `values.get("qty")` 变成了 `self.qty`。此外，模型校验器失败时抛出的错误也应该有稳定 code，别只写一句无法被前端识别的中文描述。

### 2.3 前后模式的执行时机

理解执行时机，才能解释“为什么我的校验器没生效”。一条字段上的执行顺序大致是：基础类型解析与约束检查、`before` 校验器、再次类型解析、`after` 校验器、模型级校验。若 `before` 阶段抛错，后面的 `after` 不会执行；若某个字段已经失败，依赖该字段的跨字段规则通常也不应继续假设它存在。

下面的示例把三种写法放进同一个模型。注意 `info.data` 只能读取在该字段之前已经校验完成的字段，顺序敏感时就该考虑改用模型校验器，而不是在字段校验器里硬猜：

```python
from pydantic import BaseModel, Field, ValidationInfo, field_validator, model_validator, PydanticCustomError

class OrderCreate(BaseModel):
    sku: str
    qty: int = Field(gt=0, le=99)
    coupon: str | None = None

    @field_validator("sku", mode="before")
    @classmethod
    def trim_sku(cls, v: object) -> object:
        return v.strip().upper() if isinstance(v, str) else v

    @field_validator("coupon", mode="after")
    @classmethod
    def check_coupon(cls, v: str | None, info: ValidationInfo) -> str | None:
        if v and v.startswith("VIP") and info.data.get("qty", 0) < 2:
            raise PydanticCustomError("coupon.rule", "VIP coupon needs qty >= 2")
        return v

    @model_validator(mode="after")
    def cross_check(self) -> "OrderCreate":
        if self.coupon and self.qty * 10 < 50:
            raise ValueError("coupon amount below threshold")
        return self
```

这段代码有一个细节：`trim_sku` 用 `object` 作为入参类型，是在提醒自己 `before` 阶段不可信；`check_coupon` 用 `ValidationInfo` 拿到了已校验字段；而 `cross_check` 只依赖模型自身，逻辑稳定。若把 `coupon` 的门槛判断放到 `model_validator` 里，代码会更集中，但字段错误信息会少一层定位能力，取舍要看前端是否需要精确到字段。

## 三、可复用约束类型的声明与别名

当同一个字段在多个模型里重复出现时，不要每次复制 `Field(gt=0, le=99)`。Pydantic v2 推荐用 `Annotated` 把约束打包成类型别名：约束跟着类型走，模型里只写字段名。这样订单创建、订单查询、后台导入三处代码共享同一套规则，修改时只动一处。

### 3.1 约束类型的组合

`Annotated` 的强大之处在于可组合。`Ge(1)` 和 `Le(99)` 描述数值范围，`StringConstraints` 则把 `strip_whitespace`、`min_length`、`max_length`、`pattern` 集中起来。相比在每个模型里重复写 `Field`，类型别名更像领域词汇：`Sku` 就是 SKU，`Qty` 就是数量，读代码的人不需要逐条解析约束。

需要注意，`Annotated` 中的约束和字段上的 `Field` 可以共存，但不要写成互相矛盾的两套规则。例如类型里已经声明 `Ge(1)`，字段上又写 `gt=2`，最终行为取决于规则叠加顺序，排查起来很费时间。团队约定最好固定：通用约束放 `Annotated`，单个接口特有的默认值或别名放 `Field`。

### 3.2 别名的复用策略

外部系统常传 `totalAmount`，内部代码却希望统一叫 `amount`。此时用 `Field(alias="totalAmount")` 接收，再配合 `populate_by_name=True`，就能同时兼容别名和内部字段名。若响应也需要别名，可再声明 `serialization_alias`，把入参与出参策略分开。

别名不是越多越好。每多一个别名，错误定位、文档生成和前端联调就多一层映射。比较稳妥的做法是：对外契约只保留一个规范名，只有在对接历史系统时才添加兼容别名，并在模型配置中明确允许按字段名填充，避免“明明传了 amount 却说缺少 totalAmount”的尴尬：

```python
from typing import Annotated
from pydantic import BaseModel, ConfigDict, Field, StringConstraints, Ge, Le

Sku = Annotated[str, StringConstraints(strip_whitespace=True, min_length=3, max_length=32, pattern=r"^[A-Z0-9-]+$")]
Qty = Annotated[int, Ge(1), Le(99)]
Price = Annotated[float, Ge(0), Le(999999)]

class OrderQuery(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True, populate_by_name=True, extra="forbid")
    sku: Sku
    qty: Qty = 1
    amount: Price = Field(alias="totalAmount")

    @property
    def total(self) -> float:
        return self.qty * self.amount
```

这里 `extra="forbid"` 是个偏严格的选项。内部接口建议开启，能尽早发现调用方拼错字段；开放给第三方或未完全迁移的老客户端时，可以先保持默认值，等调用日志足够干净再收紧。

## 四、统一错误响应的落地方案

校验失败本身不是问题，格式不一致才是。前端真正需要的是三样东西：一个稳定的业务码、一句能展示给用户的话、以及精确到字段的错误列表。至于 Pydantic 内部错误类型、模型类名、原始输入对象，都不应该出现在生产响应里。推荐的响应骨架就是 `{code, message, fields}`。

### 4.1 错误结构的契约

先和前端约定字段含义。`code` 表示错误大类，例如 `422` 代表请求结构或字段校验失败；`message` 用于顶部提示，不能承载具体字段细节；`fields` 是数组，每一项包含 `field`、`code` 和 `message`。这样前端既能整体弹提示，也能把错误贴到对应输入框下面。

字段路径要做归一化。Pydantic 的 `loc` 通常是 `('body', 'coupon')` 或 `('query', 'qty')`，拼接时最好去掉 `body` 这类容器前缀，只保留业务字段名。嵌套对象可以用点号连接，例如 `address.zipcode`。更重要的是，不要返回 `input` 字段：它里面可能有用户刚输入的手机号、身份证号甚至密码。

### 4.2 处理器实现要点

FastAPI 默认把 `RequestValidationError` 转成 `detail` 列表。要做标准化，只需注册自己的异常处理器，在里面对 `exc.errors()` 做白名单映射。下面代码刻意保持紧凑：没有打印日志栈，没有回传原始输入，也没有把异常对象塞进响应：

```python
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

I18N = {
    "zh-CN": {"invalid": "字段值不合法", "missing": "缺少必填字段", "coupon.rule": "优惠券不满足使用条件"},
    "en-US": {"invalid": "invalid value", "missing": "missing field", "coupon.rule": "coupon rule violated"},
}

def lang(req: Request) -> str:
    return "zh-CN" if req.headers.get("accept-language", "").startswith("zh") else "en-US"

async def validation_handler(req: Request, exc: RequestValidationError):
    lc = lang(req)
    text = I18N[lc]
    fields = []
    for err in exc.errors():
        head, *tail = err.get("loc", ())
        path = tail if head == "body" else ([head] + tail)
        code = err.get("type", "invalid")
        fields.append({"field": ".".join(map(str, path)), "code": code, "message": text.get(code, text["invalid"])})
    return JSONResponse(status_code=422, content={"code": 422, "message": text["invalid"], "fields": fields})

app = FastAPI()
app.add_exception_handler(RequestValidationError, validation_handler)
```

注册顺序也有讲究：如果项目里还有全局 `Exception` 处理器，确保它不会先吞掉 `RequestValidationError`。另外，这个处理器只负责“输入结构错误”，不要在里面判断库存不足、余额不够这类业务状态。

### 4.3 多语言文案组织

多语言不一定要引入完整 i18n 框架。把高频错误码映射成字典，先覆盖中文和英文，已经能解决大多数接口联调问题。关键是错误码必须来自校验器本身：用 `PydanticCustomError("coupon.rule", ...)` 抛出，就能在处理器里精确匹配；如果所有失败都只写 `ValueError("不合法")`，映射表最终会退化成一句万能文案。

文案还要注意语气。面向用户的提示应该说“优惠券不满足使用条件”，而不是“coupon.rule violated”；面向开发调试的日志可以保留 code 和字段名。两者分开后，前端不必解析后端异常文本，后端也不必为了展示效果改 error type。

## 五、跨字段规则与业务错误的边界

校验器和业务逻辑之间最容易出现“谁来做”的争议。一个简单判断标准是：如果规则只依赖请求数据本身，且失败时请求无论何时重发都不可能通过，就放在模型校验里；如果规则依赖数据库、库存、账户余额或时间窗口，就放在服务层。把后者塞进校验器，会让模型变得难以单元测试，也会让 422 这个状态码失去意义。

### 5.1 业务错误的分层

拿优惠券举例：“VIP  coupon 至少购买两件”是请求内部规则，适合 `model_validator`；“这张券已被别人使用”需要查询数据库，属于业务冲突，应该返回 `409` 或带明确业务码的 `400`。两者都失败的响应可以保持外层结构一致，但 `code` 和 HTTP 状态码要分开，前端才能决定是引导用户改表单，还是刷新优惠券列表。

更稳妥的分层是：Pydantic 负责结构与静态规则，路由层负责解析身份和上下文，服务层负责状态判断与事务，异常层负责统一输出。这样模型可以脱离 FastAPI 单独测试，服务函数也不必关心错误 JSON 长什么样。

### 5.2 何时不要写校验器

有些开发者喜欢在校验器里查数据库，理由是“这样进入路由的数据绝对合法”。听起来很美，实际会带来三个问题：一是每次校验都可能产生 I/O，接口延迟不可控；二是校验器没有请求上下文，难以做权限过滤；三是批量导入时会产生 N 次查询，轻松拖垮数据库。

正确做法是把外部状态检查放到依赖或服务函数里，并用事务保证最终结果一致。校验器只保留纯函数式判断：输入相同，输出一定相同，不读时钟以外的外部资源。这样的校验器跑得快、容易测，也更符合 Pydantic v2 的性能模型。

## 六、响应模型与配置的最佳实践

数据校验不只发生在入口。一个成熟的接口还应该明确“哪些字段能出去”。`response_model` 会按声明的响应模型过滤字段、执行序列化别名、处理日期格式。若返回值里不小心带了 `cost_price`、`internal_id`，响应模型能挡住大部分泄露风险。

### 6.1 输出模型的裁剪

建议为对外接口单独定义响应模型，而不是直接复用数据库模型或创建请求模型。请求模型里的密码、验证码字段不应出现在响应里；数据库模型里的内部审计字段也不应被默认序列化。响应模型可以只声明前端需要的字段，未声明的字段会被丢弃，这比事后写过滤器更可靠。

如果确实需要把 ORM 对象转成响应模型，可在模型配置里使用 `from_attributes=True`。但要注意，属性访问不等于免费：懒加载关系字段可能在序列化阶段触发查询。列表接口尤其要检查 SQL 是否提前加载了必要字段。

### 6.2 配置项的实用组合

`str_strip_whitespace=True` 能统一去掉字符串首尾空白，减少“用户明明输入了却说格式错”的工单；`populate_by_name=True` 让别名和字段名都能入参；`extra="forbid"` 适合收紧内部接口。把它们写进 `model_config`，比在每个字段上重复声明更清晰。

还有一个容易忽略的点：Pydantic v2 默认不会像 v1 那样对所有字符串做强制类型转换。数字字符串能否转整数，取决于宽松模式配置。若你依赖老行为，应该显式评估，而不是等前端投诉才补配置。

## 七、校验性能与缓存的设计取舍

Pydantic v2 的性能优势是真实存在的，但前提是你别在热路径上做重复劳动。模型类定义时的 core schema 编译会被复用，FastAPI 也会缓存路由依赖；真正拖慢请求的，往往是自定义校验器里的重操作，以及在循环里动态创建模型。

### 7.1 构建缓存的成本

不要在路由函数内部调用 `create_model`，也不要每次请求都新建 `TypeAdapter`。如果必须使用动态模型，把生成结果放到模块级缓存，只在启动或配置变更时重建。批量导入时，尽量用同一个模型类处理所有条目，让 Pydantic 的核心校验器保持热态。

监控上可以关注两个指标：单请求校验耗时与批量任务总耗时。若后者增长远高于条目数，通常意味着某些校验器里藏了 I/O，或者模型被反复构建。把校验器写成纯函数，性能曲线一般会平滑很多。

### 7.2 重型校验的边界

所谓重型校验，包括调用第三方接口验证税号、查询数据库判断唯一性、读取大文件计算哈希等。这些操作不适合放在字段校验器里。可以改成异步依赖或服务层批处理：先让 Pydantic 做低成本结构检查，再对通过的数据做一次批量查询，把 N 次 I/O 压成一次。

compact code 在这里也有价值。短小、单一职责的校验器更容易被内联理解，也更容易被后续维护者判断“这里有没有隐藏成本”。不要为了少写几行代码，把三个业务规则塞进一个巨型 `model_validator`；看似紧凑，实则让错误定位和性能优化都无从下手。

## 八、常见陷阱与上线检查清单

最后这一节适合在提测前快速过一遍。很多线上问题并不是 Pydantic v2 本身能力不足，而是迁移期 API 混用、错误透传和职责边界模糊叠加造成的。把下面六项逐条排除，接口质量会稳定很多。

### 8.1 六个高频陷阱

1. **v1 与 v2 API 混用。** `@validator`、`@root_validator`、`parse_obj` 与 `@field_validator`、`model_validate` 同时存在，容易触发弃用警告并造成行为差异。新项目统一使用 v2 风格，老项目按模型逐个迁移。

2. **错误地在 `before` 与 `after` 之间切换。** `before` 看到的是原始值，`after` 看到的是已转换值。若把字符串清洗写在 `after`，脏数据早就可能在类型转换阶段失败；若把语义判断写在 `before`，则可能拿到非预期类型。

3. **`ValueError` 与 `AssertionError` 用法不稳。** v2 会捕获校验器里的这两类异常，但 `assert` 在 `python -O` 下可能被移除，消息也不适合作为契约。生产代码优先抛 `ValueError` 或 `PydanticCustomError`，让错误码可映射。

4. **在校验器里做数据库或网络调用。** 这会让模型失去纯函数特性，批量场景还会放大延迟。外部状态判断请放到服务层，并用事务保证一致性。

5. **把内部错误原文直接返回。** `exc.errors()` 可能包含输入片段、字段名和上下文。所有对外响应必须经过白名单映射，日志里再保留细节。

6. **忽略配置与响应模型。** 忘记 `populate_by_name` 会导致别名/字段名兼容失败；忘记 `response_model` 可能把内部字段带出去。配置不是装饰，而是接口契约的一部分。

### 8.2 上线检查清单

提交前建议按这份清单自查：模型是否全部使用 v2 装饰器；`before`/`after` 是否与数据形态匹配；自定义错误是否带稳定 code；`RequestValidationError` 处理器是否只输出 `{code,message,fields}`；错误文案是否按语言映射且不含内部信息；跨字段规则是否只依赖请求数据；外部状态判断是否留在服务层；`response_model`、`model_config` 是否与接口文档一致；批量场景是否避免了动态建类和逐条 I/O。

团队层面还可以加两条硬性约定：一是所有 422 响应必须由统一处理器产出，路由里不再手写散落的字段错误；二是新增 `Annotated` 约束别名时，必须同步更新错误码映射表和接口文档。这样前端拿到的错误结构长期稳定，后端也能放心地把校验逻辑拆到独立模块中。

Pydantic v2 带来的不只是速度。它把“输入规整、语义校验、跨字段约束、响应序列化”组织成了一条清晰的流水线。真正发挥价值的方式，是把校验器写短、把错误码写稳、把外部状态留在业务层，再用统一异常处理器把 422 变成前端可消费的契约。做到这些，FastAPI 项目的校验代码会从散落的防御性判断，变成可读、可测、可演进的基础设施。
