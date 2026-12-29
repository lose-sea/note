# FastAPI 多态请求体设计实战：Tagged Union 与向前兼容校验

订单 `O7` 收到一条金额为 990 分的记录。仅凭订单号和金额，既可以解释为支付成功，也可以解释为全额退款。即使两个字段的类型、取值范围都正确，账款变动的方向仍然无法确定。

多态请求体需要回答两个不同的问题：这条记录声明了哪一种事件？记录中的字段是否符合这种事件的约束？Tagged Union（判别联合）用一个明确的标签回答前者，再由选中的模型回答后者。

向前兼容还涉及第三个问题：旧接收端能否保留暂时无法解释的新事件？保留原文与执行退款的前提不同。以下用一份假设的支付通知协议分别说明校验、接收与执行的边界。

## 一、普通联合如何处理重叠字段

### 1.1 构造两种合法解释

以下 Python 片段按顺序组织，示例环境可固定为 Python 3.11、Pydantic 2.10.6 和 FastAPI 0.115.8。先定义两个不含判别字段的模型，模拟只靠字段组合区分事件的协议。

支付可以附带渠道，退款可以附带原因，但两项都不是必填字段。输入字典虽然包含 `event_type`，两个模型却都没有声明这个字段。默认的 `extra="ignore"` 会忽略未声明的键。

```python
from pydantic import BaseModel, TypeAdapter

class LegacyPay(BaseModel):
    order_id: str
    amount_cents: int
    channel: str | None = None

class LegacyRefund(BaseModel):
    order_id: str
    amount_cents: int
    reason: str | None = None

row = dict(order_id="O7", amount_cents=990, event_type="payment.refunded")
a = TypeAdapter(LegacyPay | LegacyRefund).validate_python(row)
b = TypeAdapter(LegacyRefund | LegacyPay).validate_python(row)
assert isinstance(a, LegacyPay)
assert isinstance(b, LegacyRefund)
assert "event_type" not in a.model_dump()
```

这里的两个适配器接收完全相同的字典，唯一的变化是联合成员的声明顺序。直接调用 `LegacyPay(**row)` 只能证明支付模型接受这份输入，无法验证联合究竟选择哪个分支。

### 1.2 分析匹配规则的影响

从 Pydantic 2.8 开始，默认的 smart 模式在比较模型分支时优先考虑成功设置的有效字段数，嵌套模型的有效字段也会计入。数量相同时再考虑类型匹配的精确程度。

示例中两个模型各接收两个显式字段，输入类型也同样精确，平局时保留先匹配的分支。若在字典中补入 `reason="duplicate"`，退款模型多接收一个字段，第一条断言的预期就需要改变。

这项差异并不能证明退款原因适合作为标签。支付记录以后也可能增加同名字段，原有优势随之消失。smart 模式的细节还可能随依赖版本调整，不宜把评分结果写成外部协议。

改用 `left_to_right` 可以固定尝试次序，但含义只是采用首个通过校验的模型。若两个分支都能通过，固定次序只会固定结果，不能补充输入中缺失的业务信息。

### 1.3 分离三种校验职责

标签、额外字段策略和类型转换分别约束不同的问题。以支付和退款都允许正整数金额为例，金额校验再严格，也无法判断一笔正数代表收款还是退款。

| 需要判断的问题 | 对应机制 | 单独使用时的局限 |
| --- | --- | --- |
| 应选择哪种事件 | `Literal` 与 `discriminator` | 不检查订单是否存在 |
| 是否允许多传字段 | `extra="forbid"` | 无法区分字段集合相同的模型 |
| 是否接受字符串金额 | `Field(strict=True)` 配合 `int` | 不限制金额的正负 |
| 金额是否落在协议范围内 | `gt` 与 `le` | 不知道订单的可退余额 |
| 当前交易是否允许退款 | 事务内的状态与余额检查 | 不能代替请求体校验 |

## 二、设计可独立解析的事件信封

### 2.1 确定公共字段的含义

假设一个租户只有一个事件编号分配方，`event_id` 在该租户内唯一，同一事件重试时保持不变。订单号则标识业务对象，一笔订单可以关联支付、部分退款和再次退款等多条事件。

例如订单 `O7` 支付 990 分，随后分两次退回 300 分和 690 分。三条记录需要三个不同的事件编号。若把订单号用作去重键，第一笔退款就可能被误当成支付通知的重复投递。

`event_type` 描述已经发生的事实，采用小写点分名称。`schema_version` 描述该事实的编码规则。两者分开后，退款金额从整数分改为十进制元时，可以保留事件名称并显式调整版本。

```json
{
  "tenant_id": "T1",
  "event_id": "E2",
  "event_type": "payment.refunded",
  "schema_version": 1,
  "occurred_at": "2026-01-02T03:04:05+08:00",
  "data": {
    "order_id": "O7",
    "amount_cents": 300,
    "refund_id": "R1"
  }
}
```

这里的 `refund_id` 标识退款业务单，`event_id` 标识一条通知。若业务单先产生申请通知，随后又产生完成通知，两条通知可以引用同一退款单。事件去重和退款单状态约束因此需要分别建立。

### 2.2 区分外层与内层约束

扁平结构也能使用判别联合。把业务字段集中到 `data` 的主要理由是让旧接收端能够在不知道新业务字段的情况下校验外层结构。代价是字段路径多了一层，已有扁平客户端需要显式转换。

示例约定外层结构跨版本稳定，`data` 始终是对象，版本号始终是正整数。若未来协议把 `data` 改成数组，旧入口连信封都无法确认，需要独立的入口或外层协议版本。

```python
from typing import Annotated, Literal
from pydantic import AwareDatetime, ConfigDict, Field, ValidationError

Key = Annotated[str, Field(pattern=r"^[A-Za-z0-9_-]{1,64}$")]
Tag = Annotated[str, Field(max_length=64, pattern=r"^[a-z]+(\.[a-z]+)+$")]
Version = Annotated[int, Field(strict=True, ge=1, le=2_147_483_647)]
Cents = Annotated[int, Field(strict=True, gt=0, le=100_000_000)]

class Closed(BaseModel):
    model_config = ConfigDict(extra="forbid")

class Header(Closed):
    tenant_id: Key
    event_id: Key
    occurred_at: AwareDatetime
    schema_version: Version

class Envelope(Header):
    event_type: Tag
    data: dict[str, object]
```

`Header` 与 `Envelope` 都继承了禁止额外字段的配置。`data` 在这一层只是字典，因此键名不受外层配置限制。后续业务模型也要继承 `Closed`，才能独立拒绝内层未声明的字段。

`AwareDatetime` 要求解析结果带有时区信息，但并不限定输入只能是示例中的字符串。默认转换还可能接受时间戳。若协议要求固定的日期文本格式，需要在转换前检查原始类型与格式。

事件发生时间与接收时间应分别记录。前者用于还原业务时间线，后者用于计算积压和保留期限。发生时间可能受发送端时钟偏差影响，不能单凭时间先后覆盖订单状态。

### 2.3 明确金额与标识边界

示例限定单一币种，以分为最小单位，最高金额假设为一百万元，换算后是 `100_000_000` 分。正整数约束排除了零值和负值，变动方向由事件类型决定，避免同时用负号和退款标签表达方向。

严格整数还会拒绝 `true`、`300.0` 和 `"300"`。这些值即便在某些语言中可以转换成整数，也不满足此处的输入契约。支持多币种时还需明确币种代码及各自的最小计价单位。

标识符只接受限定字符集合，不做去空格或大小写折叠。若数据库使用不区分大小写的排序规则，`E2` 和 `e2` 可能命中同一唯一键。存储层的相等规则需要与协议保持一致。

## 三、按事件标签建立确定的分支

### 3.1 编写第一版业务模型

第一版只支持支付成功、退款完成和订单取消。前两者共享订单号与金额，但退款还需要退款单号。取消事件只有订单号，不应通过把金额设为可空来复用支付模型。

```python
class V1(Header):
    schema_version: Annotated[Version, Field(le=1)]

class Order(Closed):
    order_id: Key

class PaidData(Order):
    amount_cents: Cents

class RefundData(PaidData):
    refund_id: Key

class Paid(V1):
    event_type: Literal["payment.succeeded"]
    data: PaidData

class Refunded(V1):
    event_type: Literal["payment.refunded"]
    data: RefundData

class Canceled(V1):
    event_type: Literal["order.canceled"]
    data: Order

Variants = Paid | Refunded | Canceled
Event = Annotated[Variants, Field(discriminator="event_type")]
EVENT = TypeAdapter(Event)
```

`Version` 的下界为一，`V1` 又把上界限定为一，两项约束合起来只接受整数版本一。这样即使某个调用方绕过通用信封，直接使用 `EVENT`，第二版也不会被解释成第一版。

判别字段位于联合成员本身，因此 `discriminator` 标注在整个事件联合上。若把联合移到 `data`，解析器会在业务对象内部寻找标签，无法直接读取父对象的 `event_type`。

各个分支的标签没有默认值。解析器必须先从输入提取标签，之后才会进入具体模型。即使某个模型单独构造时能够填入默认标签，也不能据此推断缺少标签的联合输入会自动选择该模型。

### 3.2 验证标签与字段路径

适配器在构建时建立标签到分支的映射。同一层的两个分支不能竞争同一个标签。适配器放在模块级可复用已构建的校验器，也能让映射冲突在初始化阶段暴露。

以下断言使用前述退款样例。每个反例只改变一个条件，便于区分标签提取失败、标签不受支持和分支内部校验失败。

```python
sample = dict(tenant_id="T1", event_id="E2", schema_version=1,
              occurred_at="2026-01-02T03:04:05+08:00",
              event_type="payment.refunded",
              data=dict(order_id="O7", amount_cents=300, refund_id="R1"))
assert isinstance(EVENT.validate_python(sample), Refunded)

def failure(obj):
    try:
        EVENT.validate_python(obj)
    except ValidationError as exc:
        return exc.errors()[0]
    raise AssertionError("expected validation failure")

assert failure(sample | {"event_type": "payment.disputed"})["type"] == "union_tag_invalid"
bad = sample | {"data": sample["data"] | {"amount_cents": 0}}
assert failure(bad)["loc"] == ("payment.refunded", "data", "amount_cents")
```

错误路径最前面的 `payment.refunded` 表示已选中的联合分支，不是 JSON 中实际存在的同名对象。生成表单提示时，金额对应的文档路径是 `/data/amount_cents`，不能机械地把错误路径各段拼成指针。

若删除整个 `event_type` 键，直接校验联合会得到 `union_tag_not_found`。若先校验 `Envelope`，同一输入则会在必填字段检查处得到 `missing`。错误码取决于实际执行的第一道校验。

把标签改为 `payment.succeeded` 而保留退款单号，会触发 `extra_forbidden`。若再删掉退款单号，输入就符合支付模型。此时仅靠结构校验已无法判断发送方是否标错事件，仍需核对可信交易记录。

## 四、区分未知版本与无效请求

### 4.1 建立明确的接收策略

严格入口只接受已声明的事件。兼容入口则允许保存符合公共信封、但尚无对应模型的记录。两者的区别在于是否承担后续保管和重放责任，而不是是否放宽已知金额的校验。

```mermaid
flowchart TD
    A["通过来源认证的请求"] --> B{"公共信封有效？"}
    B -->|否| C["拒绝并报告字段错误"]
    B -->|是| D{"版本和标签均受支持？"}
    D -->|是| E{"业务模型有效？"}
    E -->|否| C
    E -->|是| F["提交待处理记录"]
    D -->|否| G{"允许隔离？"}
    G -->|否| C
    G -->|是| H["提交隔离记录和原文"]
    H --> I{"提交成功？"}
    F --> I
    I -->|是| J["返回接收状态"]
    I -->|否| K["报告存储失败"]
```

图中的来源认证还包括核对租户授权。请求体中的 `tenant_id` 只是声明，不能直接决定记录归属。若签名覆盖原始字节，验签应使用协议指定的原文，不能先把字典重新序列化。

兼容判断可以直接读取模型生成的判别映射，避免手工再写一套标签清单。以下函数只做内存分类，返回值不代表数据已保存，也不表示业务操作已成功。

```python
import json

TAGS = frozenset(EVENT.json_schema()["discriminator"]["mapping"])

def classify(raw: bytes):
    obj = json.loads(raw)
    env = Envelope.model_validate(obj)
    if env.schema_version != 1:
        return "unknown_version", env
    if env.event_type not in TAGS:
        return "unknown_type", env
    return "ready", EVENT.validate_python(obj)

assert classify(json.dumps(sample).encode())[0] == "ready"
future = sample | {"schema_version": 2}
assert classify(json.dumps(future).encode())[0] == "unknown_version"
```

函数只解码一次 JSON，但已知事件的公共字段会校验两次。第二次传入原始字典而非信封的导出结果，可以避免第一次转换改变字段的原始表示。存储隔离记录时还需由调用层保留 `raw`。

示例假设输入为标准 JSON，键名不重复。Python 默认解码器遇到重复键会保留最后一个值。对签名回调，可在统一解码入口通过 `object_pairs_hook` 拒绝重复键，并通过 `parse_constant` 拒绝非标准数值常量。

### 4.2 推导边界输入的结果

以下变化都以同一份合法退款样例为起点，分别应用而不累积。兼容入口按版本优先分类，因此同时出现新版本和新标签时，只记一次未知版本，避免重复统计。

| 样例变化 | 首个决定结果的步骤 | 兼容入口的处理 |
| --- | --- | --- |
| 删除 `event_id` | 信封必填项检查 | 拒绝，缺少去重依据 |
| 标签改成空字符串 | 标签格式检查 | 拒绝，不进入隔离区 |
| 标签改成 `payment.disputed` | 第一版标签查询 | 隔离为未知类型 |
| 版本改成整数 `2` | 版本查询 | 隔离为未知版本 |
| 版本改成字符串 `"2"` | 严格整数检查 | 拒绝，不进行版本推断 |
| 金额改成 `0` | 退款金额下界检查 | 拒绝，不改走其他分支 |
| 新增 `data.memo` | 退款模型额外字段检查 | 拒绝，需明确扩展规则 |

未知版本的 `data` 即使包含名为 `amount_cents` 的键，也不能据此套用第一版金额规则。隔离记录只能表明信封合法，不能作为已验证的金额参与汇总、对账或余额更新。

未知标签还可能是拼写错误。若支持隔离，需记录首次出现时间、来源和出现次数，结合协议登记信息决定补充模型还是联系发送方纠正。无限重试不会使未注册的标签自动生效。

### 4.3 规划新增字段的顺序

给退款增加可选备注时，新模型能读取不带备注的旧请求，但旧模型会拒绝携带备注的新请求。所谓可选，只描述接收端允许缺省，不说明旧端能否接受额外字段。

一种迁移顺序是先更新所有接收端，使其接受缺省和显式备注，再允许发送端写入备注。回退期间若仍可能运行旧模型，发送端还需要能够暂停写入，或按目标端能力选择编码。

对频繁变化且不影响结算的附加信息，可以提前声明独立的 `extensions` 字典，限制键数、键长和值类型。业务处理器只读取明确登记的键，不能让扩展字段覆盖金额、币种或租户标识。

若第二版改变金额单位，则应按版本选择不同适配器，每个适配器内部再按标签分派。这样同一个退款标签可以存在于两个独立联合中，历史记录也能按原始版本重新解释。

## 五、对齐接口响应与文档契约

### 5.1 声明严格校验端点

以下 FastAPI 端点只提供校验预览，不写收件表，也不触发交易。使用 `Body(discriminator=...)` 明确声明请求体的判别字段，分支集合与离线适配器共用 `Variants`。

```python
from fastapi import Body, FastAPI

app = FastAPI()

@app.post("/v1/events/validate")
async def validate_event(
    event: Annotated[Variants, Body(discriminator="event_type")],
):
    return {"valid": True, "event_id": event.event_id}

op = app.openapi()["paths"]["/v1/events/validate"]["post"]
schema = op["requestBody"]["content"]["application/json"]["schema"]
assert schema["discriminator"]["propertyName"] == "event_type"
assert set(schema["discriminator"]["mapping"]) == TAGS
assert len(schema["oneOf"]) == 3
```

`oneOf` 表示实例应当恰好满足一个候选模式。各分支互斥的关键在于必填标签的字面量约束。`discriminator` 提供定位分支的信息，并不能替代各分支自身的字段定义。

仅比较映射键集合还无法发现两个目标引用互换。进一步的契约测试可以沿 `mapping` 的本地引用找到组件，检查 `properties.event_type.const` 是否等于映射键，并核对 `required` 中包含标签。

兼容入口若也声明为上述严格联合，未知事件会在路径函数执行前被拒绝。需要隔离时可以把请求体声明为 `Envelope`，在端点内完成版本分派，并在文档中分别说明已知分支和隔离条件。

### 5.2 控制错误信息的范围

FastAPI 请求参数校验失败通常通过 `RequestValidationError` 生成 422 响应。路径函数内部调用适配器抛出的 `ValidationError` 并不会自动获得同一处理方式，需在输入校验边界显式转换。

不宜把所有 `ValidationError` 全局改成客户端错误。例如数据库读出的记录无法构造响应模型，问题发生在服务端。把它归为输入错误会误导重试策略，也会隐藏数据一致性问题。

公开错误结构可使用稳定的业务码、受控字段路径和关联编号。原始 `input` 可能包含完整请求，`ctx` 可能包含异常对象，错误文本也可能拼入外部输入。对外提示宜从固定错误码映射生成。

额外字段错误的路径可能含有任意键名。即使不返回字段值，也应限制路径长度和错误项数，未知键可以归并为固定占位符。批量错误中的数字索引则应保留为整数，便于定位原始元素。

### 5.3 区分接收与处理完成

校验预览成功可以返回 200。异步接收端若承诺先持久化再确认，则只有在事务提交后才返回 202，并在响应中区分 `queued` 和 `quarantined`。两种状态都不表示退款已经到账。

存储暂时不可用时可以返回 503，并按双方约定提供重试提示。相同编号对应不同内容时可以返回 409，要求核对原始记录。客户端是否重试由投递协议决定，不能仅根据状态码推断行为。

## 六、批量请求的索引与事务边界

### 6.1 复现数组中的单项错误

判别器应标注在列表元素上，因为每个元素可以有不同标签。外层列表负责限制条数，元素适配器负责选择模型。整批校验即使失败，也能从错误位置读取具体的数组下标。

```python
Batch = Annotated[list[Event], Field(min_length=1, max_length=100)]
BATCH = TypeAdapter(Batch)
rows = [sample | {"event_id": f"E{i}",
                  "data": sample["data"] | {"refund_id": f"R{i}"}}
        for i in range(50)]
rows[48]["data"]["amount_cents"] = 0
try:
    BATCH.validate_python(rows)
except ValidationError as exc:
    errors = exc.errors()
    assert len(errors) == 1
    assert errors[0]["loc"] == (48, "payment.refunded", "data", "amount_cents")
else:
    raise AssertionError("zero amount accepted")
```

数组索引从零开始，因此下标 48 对应第 49 条。通过 FastAPI 请求体进入时，路径通常还会带有 `body` 前缀。若错误来自整个列表的长度限制，则可能没有元素索引，需要单独返回批次级错误。

这组输入只用于结构测试。每条记录都引用同一订单，若把合法记录直接当成可执行退款，累计金额为 `49 × 300 = 14,700` 分，远高于假设的订单支付额 990 分。批量通过率不能代替余额校验。

### 6.2 选择回执与提交粒度

整批校验要求所有元素都通过后才返回模型列表，但不负责数据库回滚。若业务也要求整批生效，就需要在同一事务内检查余额、写入业务记录，并在任一操作失败时回滚。

部分接收模式可以在确认容器合法后逐条调用适配器，以原始下标关联结果。若先过滤错误项再重新编号，下标将不再对应发送端数组，尤其在同一订单含多条退款时容易定位错误。

| 处理方式 | 校验失败时的结果 | 持久化边界 | 重试依据 |
| --- | --- | --- | --- |
| 整批拒绝 | 返回全部可报告的错误位置 | 校验失败时不写入 | 修正后重新提交整批 |
| 逐条接收 | 每项返回独立结果 | 每条独立提交 | 只重试暂时失败的项 |
| 异步收件 | 返回批次编号与接收状态 | 先保存原文及处理进度 | 查询批次和事件状态 |

假设一批有 50 条，结构错误 1 条，另外 49 条中有 3 条与历史记录完全重复，其余均成功入库。回执应能核对 `1 + 3 + 46 = 50`。重复项可返回原状态，但不能计为新增记录。

### 6.3 限制解析前的资源消耗

假设单批最多 100 条，请求体上限为 2 MiB。对紧凑编码的数组，两个方括号和 99 个逗号占 101 字节。若每项等长，每项最多可占 `⌊(2,097,152 − 101) / 100⌋ = 20,970` 字节。

这个结果是等长假设下的预算，并非单项硬限制。实际对象长度不同，中文字符、转义符和缩进也会改变编码后的字节数。若需要单项限制，还应约束可变字符串和嵌套集合的规模。

列表长度检查发生在请求内容到达解析层之后。入口应对实际接收的字节累计计数，不能只依赖 `Content-Length`。若接受压缩请求，还需限制解压后的大小，再交给 JSON 解码器。

## 七、隔离记录的去重与安全重放

### 7.1 保留可核对的接收记录

已知事件和未知事件可以共用一张收件表，通过状态区分待处理和隔离。这样某条记录第一次到达时尚不受支持，升级后再次投递时仍会命中原键，不会分别在两张表中产生两份独立任务。

以下 PostgreSQL 示例保留原文字节和分类结果。租户编号来自已认证的上下文，事件编号来自通过信封校验的请求。若一个租户接入多个独立编号来源，主键还需增加来源标识。

```sql
CREATE TABLE event_inbox (
    tenant_id varchar(64) NOT NULL,
    event_id varchar(64) NOT NULL,
    event_type varchar(64) NOT NULL,
    schema_version integer NOT NULL CHECK (schema_version > 0),
    raw_body bytea NOT NULL,
    state text NOT NULL CHECK (state IN
        ('quarantined', 'queued', 'running', 'done', 'failed')),
    reason text,
    attempts integer NOT NULL DEFAULT 0,
    received_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, event_id)
);
CREATE INDEX inbox_replay ON event_inbox
    (schema_version, event_type, received_at)
    WHERE state = 'quarantined';
```

示例表的 `integer` 有正数上界，而 Python 整数的范围更大。公共版本字段因此限制在 `2_147_483_647` 以内，避免超出存储范围的未知版本在提交阶段才失败。

原始字节与解析后的 JSON 有不同用途。前者可以保留空格、键顺序和数值写法，后者适合按字段检索。若回放需要核对签名，还需按协议保留必要的签名元数据和首次验证结果，不能仅靠业务字段还原原文。

### 7.2 处理冲突与重复投递

假设发送方保证重试时正文逐字节一致。插入遇到主键冲突时，接收端可以读取已有正文进行比较。相同则返回原记录状态，不同则报告编号冲突，不覆盖首次保存的内容。

若重试允许改变空白、键顺序或投递时间，需要先定义哪些字段参与业务等价比较。直接比较字节会把格式变化判成冲突，而只比较订单号又可能遗漏金额变化。等价规则应当与签名校验分开。

唯一键只能防止同一事件重复插入。两个不同编号仍可能引用同一退款单，因此业务表还需约束退款单号。余额检查和扣减也要在同一事务中执行，避免并发退款分别读到相同的可退余额。

以剩余可退金额 690 分为例，两笔并发申请各退 400 分，单独比较都能通过，合计却超出 110 分。可以用带余额下界条件的原子更新，检查受影响行数，再决定是否提交对应退款记录。

### 7.3 按版本恢复隔离事件

新增模型后，可按版本和标签筛选隔离记录，并用新适配器重新验证原文。通过后以条件更新把状态从 `quarantined` 改为 `queued`，只有实际更新成功的任务才取得本次转换资格。

若新模型仍拒绝原文，应记录具体原因和校验器版本。对缺少必填字段的记录，重复运行相同校验器不会改变结果；对存储超时等暂时性错误，则可采用有限次数的退避重试。

工作进程领取任务后可能在提交结果前中断。若使用 `running` 状态，需要附加租约到期时间和领取标识，恢复任务时核对标识，避免过期工作进程覆盖新结果。示例表未包含这些调度字段。

业务更新与完成标记若位于同一数据库，可以放入同一事务。涉及外部支付接口时，本地回滚无法撤销已发送的请求，需要使用外部接口支持的幂等键，并在结果不明时查询交易状态。

## 八、用契约测试衡量兼容成本

### 8.1 设计可比较的校验实验

比较普通联合与判别联合时，应保持模型字段、标签字面量和额外字段策略一致。可以分别构建 `TypeAdapter(Variants)` 与 `EVENT`，仅改变选择分支的方式，避免把不同的校验规则误当成性能差异。

测试集可按支付、退款、取消、未知标签和非法金额五类组织。每类生成相同数量的记录，先断言合法记录对应的模型和非法记录的拒绝结果，再分别计时。普通联合与判别联合的错误列表不必完全相同。

对已解码字典使用 `validate_python`，对同一批预先编码的字节使用 `validate_json`。适配器构建与样本生成放在计时区间之外。若要评估兼容入口，还要单独计入信封检查和分类成本。

例如每类准备 200 条记录，共计 1,000 条。若采用最近秩法计算第九十九百分位，将单次耗时升序排列后取第 990 个值。若每次计时覆盖整批，所得分位数描述的是批次延迟，不能直接换算成单项分位数。

### 8.2 区分请求与事件指标

请求级指标用于观察传输和容器错误，事件级指标用于观察各分支的校验结果。无法解码的请求没有可靠的元素数量，应只记请求失败，不应按最大批量猜测失败事件数。

假设四个可解析批次各有 50 条，其中一个批次含两条非法记录。按受影响请求计算是 `1 / 4 = 25%`，按非法事件计算是 `2 / 200 = 1%`。若实行整批拒绝，实际未接收的事件则有 50 条。

监控标签可以使用受控的 `ready`、`unknown_type`、`unknown_version` 和 `invalid`。未经登记的原始标签不直接进入时间序列，避免任意字符串持续增加指标基数。详细样本仅在受权限控制的记录中查询。

隔离量还要结合最早未处理记录的等待时间判断。假设每小时新增 120 条、成功转出 90 条，按固定速率计算，一天净增 720 条。若每条原文为 2 KiB，仅正文就增加约 1.41 MiB，尚未计入索引和存储开销。

### 8.3 核对升级前后的行为

对同一份 `payment.disputed` 原文，旧端应识别为未知类型并保留记录，新端应按新增模型检查业务字段。若新模型发现缺少争议单号，预期结果是明确报告字段缺失，而非仅凭标签已登记就直接执行。

回归测试还应覆盖旧版合法请求、错误金额、缺失标签和重复编号。比较新旧校验器时只运行解析与分类，不重复触发交易。差异应能对应到一项明确的协议变化，例如新增标签或收紧金额上界。

判断向前兼容是否成立，关键在于旧端确认接收后能否交代记录的去向。已知事件有明确的模型和处理结果，未知事件有原文与恢复路径，无效请求有可定位的错误。三类结果分开后，接收成功才不会被误读为交易成功。
