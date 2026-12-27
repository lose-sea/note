# LangChain 多模态输入封装实战：图文音频统一消息协议设计

> 去年冬天我们把客服质检、工单附件分析和语音回访三条线统一接到大模型网关，上线第三天就撞上了连环事故：前端上传的一张 6.4 MB 截图把网关内存打满，同一段 8 分钟录音在 OpenAI 与 Qwen 接口之间反复报错，排查半天才发现三端对图片、音频的字段拼法根本不统一。折腾两周后，我把所有输入收束成一套与厂商解耦的统一消息协议，并在 LangChain 外包了一层轻量适配器，这篇把设计细节、代码骨架和压测数据一次摊开。

## 一、为什么多模态消息总会在线上翻车

纯文本时代，消息对象很简单，一条 `HumanMessage` 塞个字符串就能走遍天下。可一旦业务接入截图、拍照表单、录音切片和 PDF 截图，原本的“字符串契约”瞬间崩盘。

最先暴露的是前端与后端之间的字段分叉。iOS 同学传的是 `image_base64`，Web 端传的是 `data_url`，小程序端干脆直接塞了一个需要鉴权的 OSS 签名链接。

到了模型调用层，差异更让人头疼。OpenAI Chat 兼容接口要的是 `{"type": "image_url", "image_url": {"url": "..."}}`，Anthropic 原生协议要的是 `source.type = "base64"`，而部分国内多模态接口既不接受 WebP 也不接受带前缀的 Data URI。

### 1.1 三类最典型的故障现场

第一类是体积雪崩。某次大促后，客服在工单系统里批量拖入手机原图，单张 4K 截图动辄 5 MB～9 MB，转成 Base64 后再膨胀约 33%，三条并发就把单机 Python 进程的 RSS 推到了 3.2 GB，直接触发容器 OOMKilled。

第二类是音频盲区。很多团队以为多模态模型原生吃得下长音频，结果直接把 12 分钟的 `.m4a` 录音丢进对话接口，要么返回 `400 Unsupported media type`，要么超时 60 秒后静默失败，用户只能面对空白回复。

第三类是重试放大。上游接口因为单张坏图返回 400，但网关重试中间件没有区分“可重试网络错误”和“不可重试协议错误”，同一条 8 MB 载荷在 10 秒内重放 3 次，出网带宽直接飙到平时 7 倍。

### 1.2 统一协议要解决的核心边界

我给这套协议定了三条硬边界，宁可少做花活，也不能让脏数据穿进推理层。

- **输入解耦**：业务方只认识我们的 `UnifiedMessage`，不许直接拼接任何模型厂商的私有 JSON 结构。
- **媒体前置处理**：大图压缩、EXIF 旋转、音频归一化、转写和哈希去重全部在协议层完成，推理层只收“干净载荷”。
- **可审计与可降级**：每个媒体分片必须带来源 ID、内容哈希、MIME 类型和大小元数据；视觉或语音通道异常时，能明确退回 OCR 或 ASR 文本链路。

```mermaid
flowchart LR
    A["客户端输入"] --> B["Schema校验与限流"]
    B --> C{"模态分流"}
    C -->|文本| D["TextPart"]
    C -->|图片| E["纠偏压缩+缓存"]
    C -->|音频| F["16k+VAD+ASR"]
    D --> G["UnifiedMessage"]
    E --> G
    F --> G
    G --> H{"适配器路由"}
    H -->|主通道| I["多模态模型"]
    H -->|降级| J["OCR+ASR文本模型"]
    I --> K["响应与埋点"]
    J --> K
```

这张链路图后来救了我们好几次。只要新增一家模型供应商，业务代码一行不用改，只需在适配器注册表里多加一个转换器即可。

## 二、统一消息协议的数据模型与字段边界

协议设计最怕“什么都想往里塞”，最后变成一堆没人看得懂的 `extra: dict`。我采用了“信封 + 有序分片”的结构，所有模态共享同一个外层容器。

外层信封只保留链路追踪和策略控制字段，例如 `message_id`、`tenant_id`、`role`、`trace_id`、`created_at` 和 `degrade_policy`。真正的业务内容全部放进 `parts` 数组，每个元素都是有明确判别字段 `kind` 的强类型分片。

### 2.1 四种标准分片设计

我们线上跑得最稳的是四种分片：`text`、`image`、`audio` 和 `transcript`。之所以把 `transcript` 单独拎出来而不是覆盖原音频，是为了保留“原始声音指针 + 转写文本 + 时间戳”三份证据，质检回溯时非常省心。

下面是一个脱敏后的生产载荷示例，注意里面没有任何厂商私有字段：

```json
{
  "message_id": "msg_01JFQ7K9",
  "trace_id": "tr_99382a10",
  "role": "user",
  "parts": [
    {"kind": "text", "text": "核对截图金额与录音报价"},
    {
      "kind": "image",
      "asset_id": "img_77a1",
      "uri": "s3://mm/77a1.jpg",
      "sha256": "9c2e8f...4b1",
      "mime": "image/jpeg",
      "width": 1280, "height": 720
    },
    {
      "kind": "audio",
      "asset_id": "aud_31b4",
      "uri": "s3://mm/31b4.wav",
      "duration_ms": 48200
    }
  ]
}
```

### 2.2 用强类型守住运行时契约

Schema 光写在文档里没用，必须让它在入口直接拦住非法请求。我选了 Pydantic v2 的判别联合（Discriminated Union），校验失败时返回带具体字段路径的 422 错误，前端同学看一眼就知道自己传错了什么。

```python
from typing import Literal
from pydantic import BaseModel, Field, field_validator

ALLOWED_IMG = {"image/jpeg", "image/png", "image/webp"}

class TextPart(BaseModel):
    kind: Literal["text"] = "text"
    text: str = Field(min_length=1, max_length=16000)

class ImagePart(BaseModel):
    kind: Literal["image"] = "image"
    asset_id: str
    uri: str
    sha256: str = Field(min_length=16, max_length=64)
    mime: str
    width: int = Field(gt=0, le=8192)
    height: int = Field(gt=0, le=8192)
    size_bytes: int = Field(gt=0, le=4 * 1024 * 1024)

    @field_validator("mime")
    @classmethod
    def check_mime(cls, v: str) -> str:
        if v not in ALLOWED_IMG:
            raise ValueError(v)
        return v
```

实际部署时，我把单条消息的图片上限卡在 6 张，音频总时长上限卡在 15 分钟。这样就算遇到极端恶意请求，网关也能在反序列化阶段快速拒绝，根本不会消耗后面的 GPU 或对象存储流量。

### 2.3 主流模型协议差异对照

很多人觉得“兼容 OpenAI 格式不就行了吗”，真切到生产多模型路由时就会踩坑。下面是我们上线前实测整理的四家协议差异表：

| 对比维度 | OpenAI 兼容接口 | Anthropic 原生 | Gemini 原生 | 国内部分 VL 接口 |
| :--- | :--- | :--- | :--- | :--- |
| 图片载体字段 | `image_url.url` | `source.data` | `inline_data.data` | `image` 或 `image_url` |
| 支持远程 URL | 支持（受防盗链影响） | 需显式配置或转 Base64 | 仅支持自家 File URI | 多数支持公网直链 |
| Base64 前缀要求 | 必须带 `data:image/...;base64,` | 严禁带前缀，只要纯串 | 严禁带前缀，MIME 另传 | 各家不一，JPEG 最稳 |
| WebP 兼容性 | 支持 | 支持 | 支持 | 部分老版本报 400 |
| 音频原生输入 | 仅特定 audio 模型支持 | 默认不支持，需先转写 | 支持多格式音频分片 | 多数需走独立 ASR |
| 图片顺序语义 | 按数组顺序理解 | 官方建议图前文后 | 按 parts 顺序理解 | 图文混排长文易漂移 |

这张表说明了一件事：永远不要让业务层背下厂商脾气。统一协议内部一律保存“纯净对象存储 URI + 内容哈希 + 规范元数据”，只有发请求那一刻才按目标模型现场渲染。

## 三、图片压缩与载荷体积控流策略

多模态项目里，80% 的延迟和 70% 的意外账单都来自没管住的图片。很多开发者直接把 3024×4032 的手机原图原样编码，既拉高了上传耗时，也浪费了大量视觉 Token。

更隐蔽的坑是手机拍照的 EXIF 方向标签。原图像素其实是横着存的，只是靠 `Orientation=6` 告诉相册旋转 90 度；如果我们用 Pillow 缩放时忘了调 `exif_transpose`，发给模型看的图片就是歪的，文字识别准确率会从 95% 跌到 60% 以下。

### 3.1 分场景定分辨率而不是一刀切

图片不能一律压成 512×512，否则发票和报错截图上的小字全糊成马赛克。我把业务图片拆成三档，在 YAML 策略文件里按场景路由：

```yaml
media_policy:
  image:
    chat_general: {max_edge: 1280, format: jpeg, quality: 82, max_kb: 350}
    doc_screenshot: {max_edge: 1920, format: jpeg, quality: 88, max_kb: 900}
    thumb: {max_edge: 512, format: jpeg, quality: 75, max_kb: 100}
  limits:
    max_images_per_msg: 6
    max_total_base64_mb: 4.0
    download_timeout_sec: 5
```

这套档位上线后效果立竿见影。日常聊天截图压到 1280 长边后，体积平均下降 84%，但按钮文字和数字依然清晰；只有表单、合同、代码报错截图才走 1920 高清档。

### 3.2 自适应压缩与透明背景处理

从 PNG 转 JPEG 时最容易翻车的是透明通道（RGBA）。直接 `save(..., "JPEG")` 会抛出 `OSError: cannot write mode RGBA as JPEG`，所以必须先铺一层白底再合成，否则黑色透明背景上的黑字直接隐身。

```python
import io, hashlib
from PIL import Image, ImageOps

def normalize_image(raw: bytes, max_edge: int = 1280, q: int = 82):
    img = ImageOps.exif_transpose(Image.open(io.BytesIO(raw)))
    if img.mode in ("RGBA", "LA", "P"):
        bg = Image.new("RGB", img.size, (255, 255, 255))
        rgba = img.convert("RGBA")
        bg.paste(rgba, mask=rgba.split()[-1])
        img = bg
    else:
        img = img.convert("RGB")
    img.thumbnail((max_edge, max_edge), Image.Resampling.LANCZOS)
    buf = io.BytesIO()
    img.save(buf, format="JPEG", quality=q, optimize=True)
    out = buf.getvalue()
    return out, hashlib.sha256(out).hexdigest(), img.size
```

这里还有个小细节：哈希是对压缩后的 `out` 计算的，还是对原图 `raw` 计算的？我建议两份都留，缓存“原图预处理结果”查 `raw_sha256`，缓存“模型视觉响应”查 `norm_sha256`，这样不同客户端上传同一张图即使压缩参数微调也能命中。

### 3.3 实测压缩参数与视觉成本对照

我在 200 张真实工单截图（含表单、App 报错、微信聊天记录）上做过一组对照实验，模型使用支持高细节切片的视觉接口，结果如下：

| 策略档位 | 长边上限 | 平均文件大小 | 单图平均 Base64 | 关键字段识别率 | 单图延迟 P95 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 原图直传 | 3840 px | 3.4 MB | 4.53 MB | 97.5% | 4.8 s |
| 高清文档档 | 1920 px | 420 KB | 560 KB | 97.0% | 1.9 s |
| 通用对话档 | 1280 px | 155 KB | 207 KB | 95.8% | 1.1 s |
| 缩略快检档 | 768 px | 68 KB | 91 KB | 84.2% | 0.7 s |

数据很诚实：从原图降到 1920 px，关键字段识别率只掉了 0.5 个百分点，但体积砍掉了 87%，P95 延迟从 4.8 秒降到 1.9 秒。再往下压到 768 px 就明显伤及小字，只适合做“是不是发票/是不是空白图”的前置分类。

## 四、音频分片转写与时间轴回填链路设计

相比图片，音频才是多模态网关里最容易拖垮吞吐的硬骨头。客户端上传的格式五花八门：微信语音是 `.silk` 或 `.amr`，苹果录音是 `.m4a`，网页录音是 `.webm/opus`，电话系统导出的是 8kHz `.wav`。

我的经验非常明确：**除了超短语音实时对话场景，企业级后台链路一律先做音频归一化 + VAD 分片 + ASR 转写，再把带时间戳的 `transcript` 分片挂回 `UnifiedMessage`。** 这么做既绕开了多数模型不支持音频输入的限制，也方便检索、脱敏和人工复核。

### 4.1 音频归一化与单声道处理

几乎所有主流 ASR 引擎（Whisper、SenseVoice、Paraformer 以及云厂商语音接口）最舒服的输入都是 16kHz、16-bit、单声道 WAV 或 FLAC。提前在异步 Worker 里洗一遍，能消灭 90% 的“采样率异常/双声道串音”怪问题。

```bash
# 统一 16kHz 单声道 WAV + 响度归一化
ffmpeg -y -hide_banner -loglevel error -i input.m4a \
  -ac 1 -ar 16000 -sample_fmt s16 \
  -af "loudnorm=I=-16:TP=-1.5:LRA=11" norm.wav

# 兜底硬切（生产建议优先 VAD）
ffmpeg -y -hide_banner -loglevel error -i norm.wav \
  -f segment -segment_time 180 -c copy chunk_%03d.wav
```

如果录音是客服双声道（左声道客户、右声道坐席），千万不要直接 `-ac 1` 混音！正确做法是用 `-map_channel` 拆成两条单声道分别转写，这样说话人区分准确率直接接近 100%，根本不用靠 diarization 模型猜谁在说话。

### 4.2 VAD 分片与重叠窗口取舍

硬切 180 秒有个经典瑕疵：刚好把一句关键金额劈在两段之间，前半段变成“总共是三”，后半段变成“千八百块”。

因此我们实际采用的是“Silero VAD 静音切分 + 最大段长兜底”策略：停顿超过 600 ms 就切一刀，单段超过 45 秒还没停顿才强切，并保留 1.5 秒上下文重叠，合并时用词级时间戳去重。

| 音频处理方案 | 说话人准确度 | 跨段断句风险 | 5 分钟音频耗时 | 成本特征 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 整段直传多模态模型 | 中（易混淆角色） | 低 | 12～28 s | 极高，按音频 Token 计费 | 30 秒内短语音、情绪判断 |
| 固定时长硬切片 | 低 | 高（劈句频繁） | 4～7 s | 低 | 快速原型、粗糙摘要 |
| VAD 静音切分 + ASR | 高（配合双轨最优） | 极低 | 3～6 s | 最低，可自托管 | 客服质检、会议纪要 |
| 流式 ASR + 实时增量 | 高 | 低（尾部修正） | 首字 < 500 ms | 中 | 语音助手、实时字幕 |

### 4.3 时间轴回填与幻觉过滤

用 Whisper 类模型转写静音段时，有个臭名昭著的现象叫“幻觉复读”——对着 30 秒纯噪音输出一连串“谢谢观看”“字幕由社区提供”。

我们在回填 `transcript` 分片时加了两道小闸门：一是 VAD 判定为纯静音（语音占比 < 5%）的分片根本不送 ASR；二是检查结果里的压缩率与无语音概率，命中典型幻觉黑名单正则就直接丢弃，并标记 `quality_flag = "low_snr"`。

## 五、多模型适配层与消息格式转换器

很多项目之所以不敢换模型，是因为业务代码里到处散落着 `{"type": "image_url", ...}` 这样的硬编码字典。我们的做法是在 `UnifiedMessage` 和 LangChain `BaseMessage` 之间放一层无状态的 `Adapter`。

适配层只干三件事：渲染目标厂商认可的 `content` 列表、决定图片传 URL 还是 Base64、以及把 `transcript` 和 `text` 按明确边界拼装成防注入的提示结构。

### 5.1 轻量适配器实现骨架

注意一个很容易忽略的细节：我们把 `transcript` 放进 `<audio_transcript>` 包裹标签里，并在系统提示里说明其中内容属于不可信用户输入，防止录音里的恶意话术触发提示词注入。

```python
from langchain_core.messages import HumanMessage

def to_lc_human(msg, prov="openai"):
    out = []
    for p in msg["parts"]:
        k = p["kind"]
        if k == "text":
            out.append({"type": "text", "text": p["text"]})
        elif k == "transcript":
            out.append({"type": "text", "text": f"<asr>{p['text']}</asr>"})
        elif k == "image":
            out.append(_img_block(p, prov))
    return HumanMessage(content=out)

def _img_block(p, prov):
    if prov == "anthropic":
        return {"type": "image", "source": {"type": "base64",
                "media_type": p["mime"], "data": p["b64"]}}
    return {"type": "image_url", "image_url": {
        "url": f"data:{p['mime']};base64,{p['b64']}"}}
```

这里刻意没有在协议层直接存 `b64_raw`，而是由调用前的一步 `hydrate_media()` 按需从内网对象存储拉取并填进临时上下文，发完请求立刻释放引用。这样消息队列（Kafka / Redis）和日志系统里永远只躺着几百字节的 URI 与元数据，内存和存储都清爽得多。

### 5.2 框架版本兼容注意事项

LangChain 在 0.3 到 1.x 演进过程中对多模态 content blocks 做了标准块抽象尝试，但线上同时对接 `langchain-openai`、自建 vLLM 和第三方兼容网关时，各家对非标准块的序列化表现并不完全一致。

我的原则是：**适配器内部保持字典契约透明、可单元测试、可抓包比对**，并且为每个 `provider` 写一条离线快照测试，升级依赖包前跑一遍 CI，只要生成的 payload JSON 发生变化就立刻报警。

### 5.3 外链直传与内联编码取舍

这是评审时被问得最多的问题。实测下来没有绝对赢家，我们按网络拓扑做双轨切换：

- **公网模型 + 私网图片**：一律由内网预处理服务拉图压缩后转 Base64 内联，绝不把临时签名链接暴露给公网，避免模型拉图超时或防盗链 403。
- **同 VPC 自建 vLLM**：优先传内网 HTTP 短链接，减少 Base64 的 33% 体积膨胀与编解码 CPU 消耗。
- **高频复用参考图**：例如商品主图、质检标准图，优先走厂商自带的 File Upload API 或上下文缓存，避免每次对话重复计费。

## 六、协议校验、幂等缓存与降级兜底机制

多模态链路比纯文本多出了对象存储、图像解码、ffmpeg 和 ASR 四个外部依赖，任何一环抖动都可能拖死主流程。要把可用性做到 99.9%，靠的不是祈祷下游不挂，而是把缓存和降级写进协议设计里。

### 6.1 用内容哈希做两级幂等缓存

生产里重复图片和重复录音的比例远比想象的高。客服经常把同一张“操作指引截图”反复贴进几十个工单，如果每次都重新缩放、重新调视觉模型，白白烧钱。

我们在 PostgreSQL 里建了一张轻量的媒体缓存表，以规范化后的 `norm_sha256` 和处理版本 `pipeline_ver` 做联合主键：

```sql
CREATE TABLE media_artifact_cache (
  norm_sha256  CHAR(64)    NOT NULL,
  pipeline_ver VARCHAR(16) NOT NULL,
  media_kind   VARCHAR(16) NOT NULL,
  object_uri   TEXT        NOT NULL,
  ocr_text     TEXT,
  transcript   TEXT,
  meta_json    JSONB       NOT NULL DEFAULT '{}'::jsonb,
  hit_count    BIGINT      NOT NULL DEFAULT 0,
  expires_at   TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (norm_sha256, pipeline_ver)
);
CREATE INDEX idx_cache_exp ON media_artifact_cache (expires_at);
```

带上 `pipeline_ver` 非常关键。每次我们调大截图分辨率或升级 ASR 模型版本，只需把版本号从 `v2` 提到 `v3`，旧缓存自然失效又不用全表删数据，还能随时回滚。

### 6.2 多模态失败时的分级降级路由

如果主视觉模型超时、返回 429 或明确拒绝某类图片格式，千万别直接把错误甩给用户。我们做了一套确定性的降级路由器：主通道最多重试 1 次（仅限 5xx/超时），仍失败则把图片送 OCR、把已转写的音频文本保留，降级为纯文本大模型回答，并在响应头里打上 `x-degraded: ocr_fallback`。

```python
async def invoke_fallback(msg, primary, ocr_fn, text_llm):
    try:
        m = to_lc_human(msg, provider=primary.provider)
        return await primary.ainvoke([m]), "primary"
    except Exception as exc:
        if not is_retryable_or_vision_err(exc):
            raise
        chunks = [p["text"] for p in msg["parts"]
                  if p["kind"] in ("text", "transcript")]
        for img in (p for p in msg["parts"] if p["kind"] == "image"):
            chunks.append(f"[OCR:{img['asset_id']}]\n{await ocr_fn(img['uri'])}")
        resp = await text_llm.ainvoke([HumanMessage(content="\n\n".join(chunks))])
        return resp, "ocr_fallback"
```

上线后的两个月里，视觉主通道有 3 次短时抖动（最长约 9 分钟），期间大约 91% 的图文咨询靠 OCR 降级保住了可用性，用户几乎没有感知到中断。当然，对于依赖色彩、印章真伪或 UI 布局错位的纯视觉问题，我们会在元数据里标记 `allow_ocr_fallback=false`，宁可提示“图片分析暂时繁忙，请稍后重试”，也不让模型看着干瘪文字瞎编。

## 七、压测数据、成本账本与可观测指标

协议改造不能只停留在“代码看起来更整洁”，必须拿线上数字说话。我们在预发环境按生产流量回放（70% 单图+短文、20% 多图工单、10% 图文+2 分钟录音），持续压测 30 分钟，对比改造前后表现。

改造前最大的问题不是单次慢，而是长尾尖峰把连接池堵死。统一压缩、异步音频转写和哈希缓存叠加后，整体吞吐几乎翻倍，月度账单直接省出了一大半。

### 7.1 可观测日志必须打齐的五个维度

排查多模态慢请求时，只记一条 `model_latency_ms` 根本没用，你永远不知道时间是花在拉图、压图、Base64 编码还是模型首字上。我要求网关对每条请求输出一条结构化拆分日志：

```text
ts=2026-12-18T14:22:09Z trace=tr_99382a10 tenant=t_cs_01
stage_ms download=142 img_norm=68 cache_lookup=4 asr=0 encode=11 llm_ttft=890 llm_total=2140
media imgs=2 raw_kb=5120 norm_kb=318 audio_sec=0 cache_hit=1
route provider=openai_compat model=vl-prod-v2 degraded=none status=ok
```

看这一行就能瞬间定位瓶颈：比如 `download=142ms`、`img_norm=68ms`，两张 5 MB 原图压到 318 KB 后，真正花时间的是模型本身的首字 890 ms。哪天告警响了，把 P95 按字段排个序，三分钟内就能抓到凶手。

### 7.2 改造前后核心指标与成本变化

这组数字来自我们连续四周的线上大盘统计（日均约 8.5 万条多模态消息）：

- **单机 RSS 内存峰值**：从 3.2 GB 降到 840 MB，容器 OOM 归零。
- **网关端到端延迟 P95**：从 7.4 s 降到 2.6 s（纯图文场景稳定在 2.1 s 内）。
- **媒体缓存命中率**：图片 31.4%，复用录音 18.2%，直接省掉对应预处理和调用费。
- **4xx 协议报错率**：从 2.8% 降到 0.19%，剩下主要是用户误传损坏文件。
- **月度视觉 Token 成本**：较原图直传下降约 58%，同时未出现业务方投诉识别质量下滑。

## 八、六个高频坑与上线前检查清单汇总

最后把我们踩过、流过泪的六个高频坑浓缩成表格，免得大家再走一遍弯路。

| 序号 | 故障现象 | 真实根因 | 根治方案 |
| :--- | :--- | :--- | :--- |
| 1 | 手机竖拍照片识别率暴跌 | Pillow 缩放丢失 EXIF `Orientation` 标签 | 解码后第一时间执行 `ImageOps.exif_transpose()` |
| 2 | 透明 PNG 转 JPEG 后文字消失 | 未处理 RGBA 透明通道直接丢弃或变黑底 | 先铺白底 `(255,255,255)` 用 alpha 通道合成再转 RGB |
| 3 | 同一张大图打爆出网带宽 | 网关对 400 协议错误也触发自动重试 | 严格区分可重试错误与 schema/格式错误，仅对 429/5xx 重试 |
| 4 | 双声道客服录音串话严重 | ffmpeg 用 `-ac 1` 直接把双方声音混成一轨 | 先拆左右声道分别转写，按时间戳合并带角色标签文本 |
| 5 | 静音音频输出“谢谢观看”幻觉 | ASR 对低信噪比静音段出现循环解码 | VAD 过滤静音段（占比 < 5% 跳过），并加正则黑名单与置信度闸门 |
| 6 | 消息队列/日志体积突然暴涨 | 直接把 Base64 序列化进 Kafka 或打进 INFO 日志 | 协议存储层只留 `uri + sha256`，发请求前按需 hydrate 并脱敏打印 |

如果你正准备把自己的多模态协议推上生产，可以照着下面这张检查清单逐项过一遍，全绿再切流量：

| 分类 | 检查项 | 推荐阈值 / 标准 | 验证方式 |
| :--- | :--- | :--- | :--- |
| 协议边界 | 统一 schema 强制校验 | 拒绝未知 `mime` 与非法 `kind` | 单元测试注入 10 类脏载荷 |
| 载荷限流 | 单消息图片数量与总量 | ≤ 6 张、Base64 总量 ≤ 4 MB | 压测脚本发超限请求确认 413/422 |
| 图像管线 | 方向修正 + 透明底合成 | 竖拍图与透明 PNG 均渲染正常 | 回归测试集逐张抽检 |
| 音频管线 | 统一 16kHz + 双轨/VAD | 超 45 s 自动切分、静音段不送 ASR | 构造 5 分钟含静音双轨样本验证 |
| 适配隔离 | 业务代码无厂商字段 | grep `image_url`/`inline_data` 为 0 | CI 静态扫描规则拦截 |
| 缓存幂等 | 哈希缓存带 `pipeline_ver` | 重复图 100% 命中且支持版本切换 | 连续两次请求比对 `cache_hit` |
| 降级兜底 | 视觉故障自动转 OCR 文本 | 非纯视觉任务可用率 ≥ 99% | 预发环境 Mock 视觉超时演练 |
| 可观测性 | 拆分阶段耗时日志齐全 | 含 download/norm/asr/ttft 四项 | 看板能按租户和模型拉出 P95 |

多模态工程真正的难点，从来不是调通第一个 Demo，而是当用户甩过来一张歪掉的 8 MB 截图、一段 10 分钟的嘈杂录音，再加上模型供应商偶尔抽风时，你的系统依然稳得像一条流水线。把协议层收口做好，后面的模型切换、成本优化和质量评估都会顺滑很多。
