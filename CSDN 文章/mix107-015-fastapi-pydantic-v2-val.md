# FastAPI 与 Pydantic v2 校验器解析：字段校验、模型校验与序列化

> 在 FastAPI 服务中，入参解析、业务规则拦截与响应裁剪高度依赖 Pydantic v2。随着核心校验引擎下沉至 Rust 编写的 `pydantic-core`，校验器与序列化器的执行顺序、上下文传递及性能边界均出现变化。本文从执行链路、模式差异、注解复用、序列化与集成陷阱展开拆解。

## 一、请求校验链路与核心架构解析

FastAPI 处理请求时，数据并非直接进入路由函数，而是依次经过类型解析、核心校验与异常转换。厘清框架层与内核层的边界，是设计可靠模型的基础。

### 1.1 接口层与内核层协作机制

应用启动时，FastAPI 会扫描路由签名与 `response_model`，将路径、查询及请求头参数封装为 `TypeAdapter`，而 `BaseModel` 子类则直接复用已编译的模式树。

当 JSON 请求体到达时，Starlette 先调用 `await request.json()` 将字节流解码为 Python 字典，随后 FastAPI 触发 `TypeAdapter.validate_python()` 执行校验。

这一默认路径带来一个关键差异：接口层走的是 `validate_python` 而非 `validate_json`。因此在 `strict=True` 模式下，JSON 内的日期字符串不会自动转为 `datetime` 对象，开发时需明确该行为。

以下流程图展示了从 HTTP 请求入站到 JSON 响应输出之间，各校验与序列化节点的先后顺序。

```mermaid
flowchart TD
    A["HTTP JSON 请求入站"] --> B["Starlette 解析为字典"]
    B --> C["model_validator(before)"]
    C --> D["field_validator(before)"]
    D --> E["pydantic-core Rust 校验"]
    E --> F["field_validator(after)"]
    F --> G["model_validator(after)"]
    G --> H["FastAPI 路由处理"]
    H --> I["field/model_serializer"]
    I --> J["JSON 响应输出"]
```

如图所示，整条链路呈洋葱结构。越靠近内层 Rust 引擎，执行成本越低；越靠近外层 Python 回调，业务表达越强，但伴随跨边界开销。

### 1.2 核心校验树构建与执行阶段

Pydantic v2 在类定义完成时，将类型注解、`Field` 约束与装饰器编译为不可变的 `CoreSchema` 树并缓存。运行期校验无需重复反射，而是由 Rust 状态机直接遍历。

单次校验按字段声明顺序推进，每项依次经历前置校验、类型转换、内置约束检查与后置校验。若某字段报错，内核仍会收集其余兄弟字段错误并合并为 `ValidationError`。

不过，只要任意字段失败，模型级后置校验器就不会执行。这种分段策略既能一次性暴露全部入参错误，又能确保模型后置阶段读取的属性全部合法。

## 二、字段校验器四种执行模式详解

Pydantic v2 使用 `@field_validator` 取代旧版 `@validator`，并通过显式 `mode` 参数替代 `pre=True`，精准区分清洗、验证、接管与环绕四类场景。

### 2.1 四类模式触发时机与差异

不同 `mode` 决定了回调挂载位置与入参类型保证。选错模式不仅可能触发类型异常，还会导致重复转换开销。

| 模式 | 执行时机 | 接收值类型 | 是否执行内核校验 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| `before` | 内核校验之前 | 原始输入 `Any` | 是，接收返回值 | 去空白、逗号串转列表、兼容旧格式 |
| `after` | 内核校验之后 | 目标强类型 | 已完成内核校验 | 业务规则判断、范围与白名单检查 |
| `plain` | 完全替代内核 | 原始输入 `Any` | 否，跳过后续校验 | 自定义二进制或非标准协议解析 |
| `wrap` | 包裹内核执行 | 原始值与 `handler` | 由回调主动触发 | 异常兜底、错误改写、审计记录 |

使用 `before` 模式时，输入可能是 `None` 或错类型标量，必须先做 `isinstance` 守卫再转换；使用 `after` 模式则最安全，此时类型与 `Field` 约束均已成立。

使用 `plain` 模式需格外谨慎，它会短路 `Field(gt=0)` 等声明式约束。除非解析逻辑脱离标准类型体系，否则应优先使用 `before` 或 `wrap`。

### 2.2 校验信息上下文与多字段复用

字段校验器可声明第二个参数 `info: ValidationInfo` 获取运行期上下文。它提供 `field_name`、`data`（前序已通过校验字段）、`context` 与 `mode` 四个核心属性。

以下示例演示在单模型中组合 `before`、`after` 与 `wrap` 模式，并安全读取前序字段上下文。

```python
from pydantic import BaseModel, Field, ValidationInfo, field_validator

class CouponOrder(BaseModel):
    ccy: str = Field(default="CNY", min_length=3, max_length=3)
    code: str
    amount: int = Field(gt=0)

    @field_validator("code", mode="before")
    @classmethod
    def clean_code(cls, v: object) -> object:
        return v.strip().upper() if isinstance(v, str) else v

    @field_validator("amount", mode="after")
    @classmethod
    def check_limit(cls, v: int, info: ValidationInfo) -> int:
        if info.data.get("ccy") == "CNY" and v > 100000:
            raise ValueError("CNY单笔限额100000")
        return v

    @field_validator("ccy", mode="wrap")
    @classmethod
    def wrap_ccy(cls, v: object, handler):
        return handler(v).upper()
```

访问 `info.data` 时务必使用 `.get("ccy")` 而非直接下标访问。若前置字段校验失败，该键不会进入 `info.data`，直接索引将抛出 `KeyError` 并使接口返回 HTTP 500。

此外，在装饰器下显式保留 `@classmethod` 可让 mypy 与 pyright 准确推导 `cls` 类型。若多个字段共用清洗规则，可传入多个字段名，尽量慎用 `"*"` 通配符以免对所有字段触发 Python 回调。

## 三、模型校验器与跨字段约束设计

当规则涉及多个字段联合判断，或需在解析前重塑原始字典结构时，字段校验器会受限于声明顺序。此时应将逻辑上移至 `@model_validator`。

### 3.1 前置与后置模型校验语义

模型校验器支持 `before`、`after` 与 `wrap` 三种模式。`before` 为类方法，在全部字段校验前执行，适合兼容历史字段名或拆解外层冗余包裹键。

编写 `before` 校验器前必须校验 `isinstance(data, dict)`。当客户端发送非字典 JSON（如数组或字符串）时，直接调用字典方法会抛出未捕获的 `AttributeError`。

`after` 为实例方法，接收已完成字段校验的 `self` 并必须返回 `self`。它只在全部字段有效时执行，可直接安全访问所有强类型属性。

### 3.2 跨字段业务约束与错误定位

对于起止时间顺序、互斥字段与条件必填等规则，`model_validator(mode="after")` 可彻底解除对字段定义顺序的依赖，降低重构风险。

以下示例结合前置兼容与后置约束，并使用 `PydanticCustomError` 输出稳定的自定义错误类型标识。

```python
from datetime import datetime
from pydantic import BaseModel, model_validator
from pydantic_core import PydanticCustomError

class WindowReq(BaseModel):
    start_at: datetime
    end_at: datetime
    email: str | None = None
    notify: bool = False

    @model_validator(mode="before")
    @classmethod
    def compat(cls, data: object):
        if isinstance(data, dict) and "begin_time" in data:
            return {**data, "start_at": data.get("start_at", data["begin_time"])}
        return data

    @model_validator(mode="after")
    def verify(self):
        if self.end_at <= self.start_at:
            raise PydanticCustomError("time_range", "结束须晚于开始")
        if self.notify and not self.email:
            raise ValueError("须提供邮箱")
        return self
```

示例中通过 `{**data, ...}` 构造新字典而非原地改写，避免影响调用方原始入参。相比泛化的 `ValueError`，`PydanticCustomError` 能输出固定 `type` 字段，便于前端做国际化映射。

需注意，模型后置校验抛出的错误默认将 `loc` 定位在模型根节点（如 `["body"]`）。若需精确绑定表单项，前后端应约定依据自定义错误码 `type` 进行映射。

## 四、注解式复用校验与类型组合

在多模块服务中，去空白字符串、标准编码与正整数金额往往跨模型重复出现。单纯依赖类内装饰器会导致代码拷贝或基类臃肿。

### 4.1 注解组合校验器的声明范式

Pydantic v2 深度集成 `typing.Annotated`，提供 `BeforeValidator`、`AfterValidator`、`PlainValidator` 与 `WrapValidator` 四个函数式包装器，可将规则绑定为独立类型别名。

此类类型别名既能用于 `BaseModel` 字段，也能直接标注在 FastAPI 的 `Query`、`Path` 与 `Header` 参数上，实现请求体与查询参数校验规则统一。

当单个 `Annotated` 叠加多个校验器时，执行顺序遵循严格规则：多个 `BeforeValidator` 从右向左执行，多个 `AfterValidator` 从左向右执行。

### 4.2 嵌套容器与判别联合体解析

注解类型可无缝嵌套于 `list[CleanCode]` 等泛型容器，自动对每个元素应用清洗与校验，无需手写遍历代码。

针对多态请求体，推荐结合 `Literal` 与 `Field(discriminator="...")` 构建判别联合体。普通联合体会逐分支试错并输出冗长报错，而判别联合体直接按标签键 O(1) 锁定分支。

以下示例将可复用 `Annotated` 类型与判别联合体结合，实现清晰的多渠道支付模型。

```python
from typing import Annotated, Literal, Union
from pydantic import AfterValidator, BaseModel, BeforeValidator, Field

def strip_str(v: object) -> object:
    return v.strip() if isinstance(v, str) else v

def upper_alnum(v: str) -> str:
    if not v.isalnum():
        raise ValueError("仅允许字母与数字")
    return v.upper()

CleanCode = Annotated[str, BeforeValidator(strip_str), AfterValidator(upper_alnum)]

class CardPay(BaseModel):
    channel: Literal["card"]
    auth_code: CleanCode

class WalletPay(BaseModel):
    channel: Literal["wallet"]
    wallet_id: CleanCode

PayItem = Annotated[Union[CardPay, WalletPay], Field(discriminator="channel")]

class PayReq(BaseModel):
    items: list[PayItem] = Field(min_length=1, max_length=20)
```

该设计中，`CleanCode` 在不同支付分支间零继承复用，且 `items` 列表长度限制由 Rust 内核直接拦截，有效防御空批次或超大数组载荷。

当分支无法由单一静态字段区分时，还可使用 `Discriminator(callable_fn)` 配合 `Tag` 动态提取路由键，在保持 O(1) 分发的同时兼顾复杂协议。

## 五、字段与模型自定义序列化机制

校验器保障“入站可信”，而序列化器保障“出站可控”。Pydantic v2 提供 `@field_serializer`、`@model_serializer` 与 `@computed_field`，将格式规范与脱敏内聚在模型层。

### 5.1 两种序列化器的覆盖规则

`@field_serializer` 用于定制字段输出格式，例如统一 UTC 时间格式或掩码手机号。其 `when_used` 参数支持 `'always'`、`'unless-none'`、`'json'` 与 `'json-unless-none'`。

将 `when_used` 设为 `"json"` 或 `"json-unless-none"` 是常见实践：内部调用 `model_dump()` 仍保留原始 Python 对象与明文，仅在生成 HTTP JSON 响应时执行格式转换或脱敏。

`@model_serializer` 作用于整个模型。必须警惕的是，默认 `mode="plain"` 会完全接管导出过程，导致字段序列化器及 `exclude_none` 等参数失效。

若只需在标准字段序列化结果之上补充元数据或裁剪空键，应优先使用 `mode="wrap"` 并先调用 `handler(self)` 获取标准字典。

下表对比五类常见出站机制的作用粒度与 OpenAPI 文档影响。

| 机制 | 作用粒度 | 是否参与反序列化 | OpenAPI Schema 影响 | 典型用途 |
| --- | --- | --- | --- | --- |
| `field_serializer(plain)` | 单或多字段 | 否 | 按返回注解更新序列化 Schema | 时间格式化、金额转串、字段脱敏 |
| `field_serializer(wrap)` | 单或多字段 | 否 | 保留或按注解更新类型定义 | 在默认输出基础上附加包装 |
| `model_serializer(wrap)` | 整个模型 | 否 | 需关注与字段声明一致性 | 注入版本号、统一剔除空键 |
| `@computed_field` | 派生属性 | 否（只读输出） | 自动写入响应 OpenAPI Schema | 动态计算总额或展示标签 |
| FastAPI `response_model` | 路由响应 | 触发目标模型校验 | 决定响应文档与字段白名单 | 隔离内部字段、解耦存储模型 |

### 5.2 计算属性与输出模式控制

普通 `@property` 不会被 `model_dump()` 导出，而 `@computed_field` 标记的属性在入站时被忽略、在出站时自动参与序列化，并同步体现在 OpenAPI 响应文档中。

以下示例展示 `field_serializer`、`@computed_field` 与 `model_serializer(mode="wrap")` 的协同写法。

```python
from datetime import datetime, timezone
from pydantic import BaseModel, computed_field, field_serializer, model_serializer

class Receipt(BaseModel):
    phone: str
    price: int
    qty: int
    created_at: datetime

    @field_serializer("phone", when_used="json")
    def mask_phone(self, v: str) -> str:
        return f"{v[:3]}****{v[-4:]}" if len(v) >= 7 else "***"

    @field_serializer("created_at", when_used="json")
    def fmt_utc(self, v: datetime) -> str:
        return v.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%MZ")

    @computed_field
    @property
    def total(self) -> int:
        return self.price * self.qty

    @model_serializer(mode="wrap")
    def wrap_dump(self, h):
        return {**h(self), "ver": "v2"}
```

执行 `model_dump(mode="json")` 时，`mask_phone` 与 `fmt_utc` 仅作用于 JSON 输出，派生字段 `total` 自动并入结果，最后由 `wrap_dump` 追加协议版本号 `ver`。

若计算属性耗时较高，可替换为 `functools.cached_property` 避免重复求值；但该写法建议配合 `ConfigDict(frozen=True)` 使用，防止字段变更后缓存脏读。

## 六、接口集成场景下的边界与陷阱

将模型接入 FastAPI 路由后，响应过滤、别名映射与全局异常处理器会直接与校验器交互。忽略这些集成细节容易引发性能回退或意外 500 报错。

### 6.1 响应过滤与重复校验开销

在路由上声明 `response_model` 是防止数据库敏感列泄露的关键防线，FastAPI 会借此对返回值重新校验并裁剪未声明字段。

需注意两类边界：其一，返回值不满足 `response_model` 会触发 `ResponseValidationError` 并返回 HTTP 500，属于服务端缺陷而非客户端 422。

其二，若路由返回的模型实例类型与 `response_model` 不一致，框架会执行完整二次校验。更优做法是在服务层直接构造目标响应模型，使返回类型与 `response_model` 对齐。

此外，若路由既未声明 `response_model` 也未返回 `BaseModel`，而是直接返回含 `datetime` 的普通字典，FastAPI 将退化至纯 Python 的 `jsonable_encoder`，放大序列化耗时。

### 6.2 异常统一格式化与别名映射

前后端常存在下划线与小驼峰命名差异。Pydantic v2 可通过 `ConfigDict(alias_generator=to_camel, populate_by_name=True)` 配合 `response_model_by_alias=True` 统一转换。

同时应区分三种别名：`alias` 双向生效；`validation_alias` 仅用于入站（支持 `AliasPath` 与 `AliasChoices`）；`serialization_alias` 仅控制出站键名。

自定义 `RequestValidationError` 处理器时有一高频陷阱：当校验器抛出 `ValueError` 时，`err["ctx"]["error"]` 存放的是异常对象实例，直接序列化会报 `TypeError`。

以下示例演示驼峰别名模型与安全的 422 全局异常格式化实现。

```python
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel, ConfigDict, Field
from pydantic.alias_generators import to_camel

app = FastAPI()

class ProfileOut(BaseModel):
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    user_id: int = Field(gt=0)
    display_name: str

@app.exception_handler(RequestValidationError)
async def on_err(_req: Request, exc: RequestValidationError):
    errs = [
        {"loc": list(e["loc"]), "type": e["type"], "msg": e["msg"],
         "ctx": {k: str(v) for k, v in e.get("ctx", {}).items()}}
        for e in exc.errors()
    ]
    return JSONResponse(422, {"code": "INVALID_PARAMS", "errors": errs})
```

当客户端传入非法 `userId` 时，上述处理器会输出清洗了 `ctx` 且屏蔽原始敏感 `input` 的标准 422 JSON 响应，结构如下。

```json
{
  "code": "INVALID_PARAMS",
  "errors": [
    {
      "loc": ["body", "userId"],
      "type": "greater_than",
      "msg": "Input should be greater than 0",
      "ctx": {
        "gt": "0"
      }
    }
  ]
}
```

可以看到，错误路径 `loc` 自动映射为小驼峰 `"userId"`，且未反射原始输入内容，在保证联调清晰度的同时避免敏感凭据回显。

## 七、配置策略与性能开销估算模型

Pydantic v2 通过强类型 `ConfigDict` 统一管控模型行为。合理选择配置开关，既能收紧接口契约，又能将高频校验留在 Rust 内核完成。

### 7.1 严格模式与模型配置项权衡

在账务或权限写入接口中，隐式类型转换可能掩盖上游契约漂移。开启 `strict=True` 可拒绝字符串到整型或布尔值的隐式强制转换。

另一个核心安全开关是 `extra`（可选 `"ignore"`、`"forbid"`、`"allow"`）。公开写接口建议配置 `extra="forbid"`，防止调用方拼错可选参数被静默吞掉。

服务可将多环境校验策略收口至声明式配置文件，在应用初始化阶段统一注入基础模型配置与响应策略。

```yaml
validation_policy:
  default_extra: forbid
  strict_financial_models: true
  expose_raw_input_in_422: false
  max_batch_items: 50
  serializer:
    response_by_alias: true
    exclude_none: true
    datetime_format: utc_iso8601
  observability:
    log_response_validation_500: true
    slow_validation_warn_ms: 15
```

使用配置项时还需权衡两点：`validate_assignment=True` 会在每次属性赋值时重跑校验，高频修改场景建议改用 `frozen=True` 搭配 `model_copy`；大型服务可评估 `defer_build=True` 降低冷启动开销，并在预热阶段触发核心模型编译。

### 7.2 校验路径耗时估算推导演示

为量化“Rust 声明式约束”与“Python 回调叠加二次校验”的开销差异，以下使用一组明确标注的**假设输入**进行推导演示（数值仅用于模型分析，不代表真实线上实测结果）。

假设某列表接口单次响应包含 `N = 200` 条记录，忽略网络与数据库耗时，进程内校验与序列化 CPU 耗时模型为：`T_total = T_parse + N * (t_core + t_py_cb + t_reval + t_ser)`。

- **假设方案 A（高频回调 + 二次校验 + 退化编码）**：设 `T_parse = 0.20 ms`，单条 `t_core = 0.004 ms`、`t_py_cb = 0.015 ms`、`t_reval = 0.012 ms`、`t_ser = 0.018 ms`，得 `T_total_A = 0.20 + 200 * 0.049 = 10.00 ms`。
- **假设方案 B（声明式约束 + 对齐响应 + 原生序列化）**：设 `T_parse = 0.20 ms`，单条 `t_core = 0.005 ms`、`t_py_cb = 0.003 ms`、`t_reval = 0.000 ms`、`t_ser = 0.004 ms`，得 `T_total_B = 0.20 + 200 * 0.012 = 2.60 ms`。

在该假设推导下，方案 B 相比方案 A 单次请求的 CPU 耗时由 `10.00 ms` 降至 `2.60 ms`。由于校验在事件循环线程执行，单请求耗时缩减可直接缓解高并发排队延迟。

开发阶段可通过以下本地命令行脚本，在固定 Python 与 `pydantic-core` 版本下复现并对比不同模型写法的校验开销。

```bash
python -c "
import timeit
from pydantic import BaseModel, Field

class FastItem(BaseModel):
    code: str = Field(min_length=4, max_length=16)
    price: int = Field(gt=0)

raw = {'code': 'SKU1001', 'price': 9900}
t = timeit.timeit(lambda: FastItem.model_validate(raw), number=50000)
print(f'50000 validations elapsed: {t:.4f}s')
"
```

对于高吞吐只读接口，若上游输出已受控，还可评估直接返回 `Response(content=model.model_dump_json(), media_type="application/json")`，省去中间字典构造环节。

## 八、核心技术要点与上线检查清单

将 Pydantic v2 校验与序列化能力落地到 FastAPI 服务时，应始终遵循“声明式优先、边界清晰、出站可控”的分层原则。

### 8.1 关键设计原则与常见误区

代码评审阶段应重点排查以下五类高频反模式：

- **在校验器内执行同步 I/O**：校验器运行在同步内核路径，查库或调 RPC 会阻塞事件循环；依赖外部状态的校验必须迁至异步路由或 `Depends`。
- **用校验器替代 `Field` 约束**：数值上下界、长度与正则应尽量留在 `Field(...)` 由 Rust 执行，避免无谓 Python 回调。
- **`before` 校验器缺少类型守卫**：未判断 `isinstance` 即操作输入，容易把非法入参从 422 放大为 500 崩溃。
- **误用 `model_serializer(mode="plain")`**：全量接管会绕过字段脱敏器与 `exclude_none`，增量加工应优先选 `mode="wrap"`。
- **混淆 422 与 500 校验异常**：`RequestValidationError` 对应入参错误，`ResponseValidationError` 属服务端契约破坏，须独立告警。

### 8.2 接口上线前核查清单汇总

核心接口合入主干并上线前，建议对照下表完成静态检查与自动化测试验证。

| 检查维度 | 推荐配置或策略 | 风险隐患 | 验证手段 |
| --- | --- | --- | --- |
| 字段约束下沉 | 范围、长度与正则优先写进 `Field` | Python 回调过多拉高 CPU 耗时 | 代码审查与本地 `timeit` 对比 |
| 多字段上下文读取 | 访问 `info.data` 一律用 `.get()` | 前序字段失败触发 `KeyError` 报 500 | 构造缺失或非法前置字段单测 |
| 跨字段与多态设计 | 采用 `model_validator(after)` 与判别联合体 | 顺序重构失效或联合报错冗长 | 调换字段顺序与异常分支测试 |
| 敏感字段出站防线 | 声明 `response_model` 与 `when_used="json"` | 泄露内部字段或污染 Python 对象 | 断言响应键集合与掩码格式 |
| 异常响应安全治理 | 统一捕获 422 并清洗 `ctx` 与 `input` | 异常对象无法序列化或反射敏感值 | 非法载荷集成测试校验响应体 |
| 未知字段与别名契约 | 写接口配 `extra="forbid"` 与 `to_camel` | 拼错参数名被静默忽略 | OpenAPI Schema 与契约测试 |

此外，在跨模块协作中，可以将通用业务字段的序列化器一并抽离到共享基类或 `PlainSerializer` 注解中，保证全站时间格式、金额精度与脱敏策略完全一致，减少重复维护成本。

通过清晰拆分字段校验、模型校验、注解复用与出站序列化职责，FastAPI 服务既能充分利用 `pydantic-core` 的性能与类型安全优势，也能在持续演进中维持接口契约的稳定与可维护性。
