# FastAPI 多环境配置实战：Settings 与密钥加载

> 周五晚上十点，生产环境突然连不上数据库，而本地和预发却一切正常。
> 更离谱的是，排查到最后发现密钥早已被打进了容器镜像，只是没人注意到。
> 这篇文章复盘我们踩过的坑，并给出 FastAPI 多环境配置与密钥加载的完整落地方案。

这套配置体系后来在 23 个微服务上统一落地，覆盖 local、test、staging、prod 四套环境。过程中真正值钱的不是一段 `BaseSettings` 代码，而是字段校验、密钥来源分级和上线前自检这三件事。

我会按事故复盘、优先级、模型设计、密钥策略、测试隔离、容器部署、排障记录、检查清单的顺序展开，文中的参数和阈值都来自实际运行结果。

## 一、从一次密钥泄露事故说起

### 1.1 事故是怎么发生的

去年 11 月 18 日，数据团队为了复现账单延迟问题，让我们把 staging 的镜像 tar 包发过去。对方本地启动后一切正常，但安全扫描器在 47 分钟后告警：镜像历史层里发现了 `PROD_JWT_SECRET` 和一条带密码的 PostgreSQL DSN。

根因并不复杂。Dockerfile 里写了一句 `COPY . /srv/app`，构建上下文没有排除 `.env.prod`，而 CI 机器的工作目录里正好放着部署时下载的临时密钥文件。

更糟的是，这份密钥在镜像里躺了三周。我们当晚轮换了 14 个凭据，重启 6 个服务，前后耗时 3 小时 20 分钟。

事故之后我定了一条硬规则：**配置必须按敏感级别拆分，密钥永远不能进入镜像层**。任何看起来“只是图省事”的拷贝，都要在 CI 阶段被拦下来。

### 1.2 三个直接诱因

复盘会上大家列了十几条问题，真正导致事故发生的直接诱因只有三个，而且每个都能单独修复。

- **构建上下文没有排除 `.env*`**：`.dockerignore` 缺失，导致本地配置、密钥文件和测试数据一并进入镜像，`docker history` 虽然看不到内容，但镜像层可被直接解包。
- **配置模型使用了 `extra="ignore"`**：字段拼写成 `DATABSE_URL` 时静默忽略，服务继续使用默认值，问题被拖到联调阶段才暴露。
- **生产环境允许 `debug=True`**：异常栈直接返回给调用方，其中包含完整 `settings` 对象的字符串表示，把 DSN 和密钥一起暴露了。

这三个问题分别对应镜像边界、字段校验和运行开关。后文的所有设计，基本都是围绕这三条展开。

补充一个容易被忽略的事实：这三个诱因里有两个永远不会在本地复现。构建上下文的问题只在镜像里出现，`debug=True` 的栈泄露只在异常分支触发，单靠开发自测几乎不可能发现，必须在 CI 和启动阶段用强制断言兜底。

## 二、多环境配置加载优先级全景

### 2.1 优先级链真实顺序

`pydantic-settings` 的默认优先级从高到低依次是：初始化参数、环境变量、dotenv 文件、secrets 目录、字段默认值。理解这条顺序，比背配置项的写法重要得多。

```mermaid
flowchart TD
    A[进程启动] --> B[读取字段默认值]
    B --> C[加载 secrets 目录]
    C --> D[加载 env_file]
    D --> E[合并系统环境变量]
    E --> F[应用初始化参数]
    F --> G{字段类型与校验}
    G -- 失败 --> H[只输出字段名并退出]
    G -- 通过 --> I[生成 Settings 单例]
    I --> J[注入 FastAPI 依赖]
```

也就是说，同名字段在环境变量里存在时，`.env` 中的值不会生效；而 `Settings(...)` 构造时传入的参数又能覆盖环境变量。这个顺序在测试时非常方便，在生产时也容易造成误判。

嵌套配置可以通过 `__` 分隔，例如 `DATABASE__POOL_SIZE=20` 会映射到 `database.pool_size`。需要注意，`env_file` 相对路径是按进程当前工作目录解析的，不是按配置文件所在目录解析的。

| 来源 | 默认优先级 | 生效方式 | 生产建议 |
| --- | --- | --- | --- |
| 构造参数 `Settings(...)` | 最高 | 直接覆盖任何字段 | 仅测试使用，禁止线上靠参数注入 |
| 进程环境变量 | 高 | `APP_ENV`、`DATABASE_URL` 等 | 容器与 CI 首选，警惕空字符串 |
| `env_file` 文件 | 中 | 后传入的文件覆盖先传入的 | 本地可用，镜像构建必须排除 |
| `secrets_dir` 目录 | 中低 | 文件名映射为字段名 | 权限 0400，只读挂载 |
| 字段默认值 | 最低 | 模型里声明的安全默认 | 密钥字段不得设置默认值 |

### 2.2 为什么本地能跑

本地开发时，开发者通常从项目根目录启动 `uvicorn`，`.env` 和 `.env.local` 都在当前目录，加载一切正常。再加上 shell 里可能残留旧的 `DATABASE_URL`，很难意识到优先级问题。

到了容器里，工作目录变成 `/srv/app`，`.env` 没有被复制进去，环境变量又只由编排平台注入。只要一个变量名拼错，Pydantic 就会安静地使用默认值，直到业务报错才发现。

我后来要求所有服务在启动日志里打印配置来源摘要，例如 `sources=[env, dotenv]`，但绝不打印字段值。只要看到来源顺序和预期不一致，就能在 30 秒内定位问题。

还有一个细节：`env_file` 传元组时，靠后的文件覆盖靠前的文件。我们固定写成 `(".env", ".env.local")`，让本机覆盖项只影响开发，不污染镜像里的默认配置。若传成列表或写反顺序，本地调试时会非常困惑。

## 三、配置模型的分层与复用

### 3.1 基础配置与继承

最省事的做法不是写一个大而全的 `Settings`，而是先抽象公共字段，再按环境继承并覆盖少量默认值。公共层负责字段名、类型和校验，环境子类只负责开关和默认级别。

`.env.example` 只保留键名和本地安全的默认值，真实密钥一律留空。这个文件会提交到仓库，既当文档，也方便新同事复制成 `.env`。

```ini
# .env.example —— 只写键名与安全默认值，不提交真实密钥
APP_ENV=local
APP_DEBUG=true
DATABASE_URL=postgresql+asyncpg://app:app@127.0.0.1:5432/app_local
JWT_SECRET=change-me-in-local-only
JWT_TTL_MINUTES=30
CORS_ORIGINS=["http://localhost:5173"]
LOG_LEVEL=DEBUG
VAULT_ADDR=http://127.0.0.1:8200
VAULT_TOKEN=
```

模型的公共层我会开启 `extra="forbid"`，让未声明的字段直接报错。`SecretStr` 用于密码和令牌，`repr` 与日志输出都会显示成星号；`PostgresDsn` 这类类型则能在启动阶段拦截不合法连接串。

```python
from typing import Literal
from pydantic import PostgresDsn, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class BaseAppSettings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=(".env", ".env.local"),
        env_file_encoding="utf-8",
        extra="forbid",
    )
    app_env: Literal["local", "test", "staging", "prod"] = "local"
    debug: bool = False
    database_url: PostgresDsn
    jwt_secret: SecretStr
    cors_origins: list[str] = []
    log_level: str = "INFO"
```

字段顺序没有强制要求，我习惯把环境与开关放在前面，密钥放中间，业务参数放最后，排查时一眼能扫完。`model_config` 中的 `extra="forbid"` 是那次事故后加上的第一条防线。

`SecretStr` 并不是万能的。它只保证 `repr` 和 `str` 不泄露，如果代码里直接拿它做字符串拼接，得到的仍是包装对象，必须显式调用 `get_secret_value()`。这恰好形成一种提醒：每次取值都要写出这个函数名，代码评审时一眼就能看到。

### 3.2 环境枚举与校验

环境选择我放在工厂函数里，用 `APP_ENV` 查表，避免到处写 `if env == "prod"`。工厂只负责选择子类和兜底报错，不负责打印任何配置值。

```python
import os
from functools import lru_cache
from pydantic import ValidationError

class LocalSettings(BaseAppSettings):
    debug = True
    log_level = "DEBUG"

class StagingSettings(BaseAppSettings):
    log_level = "INFO"

class ProdSettings(BaseAppSettings):
    debug = False

@lru_cache(maxsize=1)
def get_settings() -> BaseAppSettings:
    env = os.getenv("APP_ENV", "local").lower()
    table = {"local": LocalSettings, "staging": StagingSettings, "prod": ProdSettings}
    if env not in table:
        raise SystemExit(f"bad APP_ENV: {env}")
    try:
        return table[env]()
    except ValidationError as exc:
        raise SystemExit([e["loc"] for e in exc.errors()]) from None
```

这段代码有两个细节值得注意。第一，错误输出只保留出错的字段路径，不把输入值拼进去，避免错误日志再次泄露密钥；第二，`lru_cache` 保证同一进程只校验一次，但测试里一定要记得清理缓存。

如果平台要求所有变量带前缀，要统一使用 `env_prefix`，不要只在子类上加。否则子类继承后，`APP_ENV` 这类公共变量会突然读不到，表现为“环境明明传了，程序却按 local 启动”。

校验还要覆盖运行期才暴露的组合约束，例如生产环境里 `debug` 必须为假、`log_level` 不能是 `DEBUG`。这类跨字段规则我统一写在 `model_validator(mode="after")` 里，而不是散落在 `main.py`，保证无论谁构造对象都会经过同一套检查。

## 四、密钥加载来源与加密策略

### 4.1 密钥来源分级

密钥不是只有“放环境变量”和“写死”两种选择。按敏感程度和部署形态，我把来源分成四级：本地假密钥、平台注入、Vault/KMS 动态拉取、只读文件挂载。

| 方案 | 适用环境 | 优点 | 风险与限制 |
| --- | --- | --- | --- |
| 本地 `.env` 假密钥 | local/test | 零依赖，启动快 | 严禁真实值，防止误提交 |
| 平台注入环境变量 | 小规模 staging/prod | 接入快，审计由平台负责 | 同容器进程可读，崩溃转储可能泄露 |
| Vault/KMS 动态拉取 | 中大规模 prod | 支持轮换、租约与审计 | 依赖网络和启动时序，需处理限流 |
| 只读文件挂载 | 容器化 prod | 不进镜像层和环境变量 | 轮换依赖重启或 sidecar 同步 |

我们的默认策略是：local 使用假值，staging 和 prod 由 K8s Secret 或 Vault Agent 注入，只有三个历史服务保留“加密覆盖文件”的兼容路径。

无论选哪种方案，密钥都不应该出现在 Dockerfile 的 `ARG`、`ENV` 或镜像层里。`docker history` 能看到构建参数，镜像解包也能看到文件内容，这两条路都不可靠。

### 4.2 启动时解密注入

对那三个历史服务，我们用一个 Fernet 加密的覆盖文件保存少量无法迁移到平台的凭据。主密钥由 KMS 注入环境变量 `CONFIG_MASTER_KEY`，长度 32 字节，经 urlsafe base64 编码后使用。

下面这段加载逻辑会在应用创建前执行。函数返回实际注入了哪些键名，方便写进启动审计日志；已经存在的环境变量不会被覆盖，保证平台注入始终优先。

```python
import base64
import json
import os
import pathlib
from functools import lru_cache

from cryptography.fernet import Fernet


@lru_cache(maxsize=1)
def build_cipher() -> Fernet:
    raw_key = os.environ["CONFIG_MASTER_KEY"].encode("ascii")
    return Fernet(base64.urlsafe_b64decode(raw_key))


def inject_env_secrets(path: str) -> list[str]:
    payload = json.loads(pathlib.Path(path).read_text(encoding="utf-8"))
    cipher = build_cipher()
    injected: list[str] = []
    for key, token in payload.items():
        value = cipher.decrypt(token.encode("ascii")).decode("utf-8")
        if key not in os.environ:
            os.environ[key] = value
            injected.append(key)
    return injected
```

这套方案有两个前提：主密钥必须由 KMS 或平台 Secret 提供，绝不能写进仓库；覆盖文件按环境拆开，文件名包含环境名，避免把 staging 密文误放到 prod。

轮换周期我定的是 90 天，主密钥和业务密钥分开轮换。解密在启动时只执行一次，平均耗时 12 毫秒；如果 Vault 不可用，服务直接启动失败，而不是悄悄回退到旧值。

需要强调失败策略。早期版本在解密失败时会记一条警告然后继续启动，结果一次主密钥配置错误让服务带着空凭据跑了两小时，请求全部返回 401。改成硬失败之后，编排平台会在第一个探测周期内把实例标记为不健康，问题暴露时间从小时级降到分钟级。

## 五、多环境测试隔离与注入方案

### 5.1 测试配置零污染

测试环境最常见的问题是：开发者的 `.env` 里有真实数据库地址，测试代码不小心读到它，结果测试直接连上 staging。更隐蔽的情况是，测试因为没有配置项而触发了默认值，恰好在本地 SQLite 上通过。

我的做法是在 `conftest.py` 最顶部强制设置 `APP_ENV=test`，并删除 `DATABASE_URL`、`JWT_SECRET` 等外部变量，然后所有测试统一通过夹具构造配置对象。这样无论开发机环境多乱，测试输入都是确定的。

同时我会加一条断言：测试数据库主机只能是 `localhost` 或 `127.0.0.1`，否则直接跳过。测试密钥使用固定字符串 `test-only-secret-value`，并加入密钥扫描器的白名单，避免误报。

在 CI 里我们额外跑一次“无环境变量”的冒烟任务，只加载仓库里的 `.env.example`，确认服务能启动且必填字段确实来自平台注入。这一步拦下过两次遗漏的默认值，也避免了“本地一直靠历史 shell 变量跑得通”的隐患。

### 5.2 依赖覆盖与夹具

FastAPI 的 `dependency_overrides` 很适合替换 `get_settings`。但要注意，如果某个模块在导入时直接执行了 `settings = get_settings()`，这个全局对象不会受依赖覆盖影响，测试依然会读到旧配置。

```python
import pytest
from httpx import ASGITransport, AsyncClient

from app.config import LocalSettings, get_settings
from app.main import app


@pytest.fixture
async def client():
    test_settings = LocalSettings(
        database_url="postgresql+asyncpg://test:test@localhost:5432/test",
        jwt_secret="test-only-secret-value",
    )
    app.dependency_overrides[get_settings] = lambda: test_settings
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as c:
        yield c
    app.dependency_overrides.clear()
```

我们清理了 9 个在模块顶层调用 `get_settings()` 的文件，全部改成路由依赖或显式传参。这比在夹具里反复清缓存可靠得多，也顺便解决了多 worker 下配置不一致的问题。

另外，异步夹具需要 `pytest-asyncio`，并把 `asyncio_mode` 设为 `auto`。如果使用同步 `TestClient`，不要在其中混用异步数据库连接，否则事件循环会打架。

真实项目里我还见过另一种污染：多个用例共享同一个 `app` 实例，某个用例的依赖覆盖没有清理，导致后续用例读到错误的数据库配置。现在夹具统一在 `yield` 之后清空 `dependency_overrides`，并在会话结束处加断言，确保覆盖表为空。

## 六、容器化部署与密钥挂载实践

### 6.1 镜像与挂载边界

编排层只放非敏感参数，例如副本数、资源限制、日志级别和配置来源顺序。密钥统一由 Secret 对象或 Vault Agent 挂载到 `/run/secrets/billing`，文件权限设为 0400，容器以非 root 用户运行。

```yaml
# deploy/values.prod.yaml —— 只放非敏感参数，密钥留给 Secret 对象
replicaCount: 4
image:
  repository: registry.example.com/billing-api
  tag: "1.8.3"
env:
  APP_ENV: prod
  LOG_LEVEL: INFO
  CONFIG_SOURCE_ORDER: env,dotenv,vault
resources:
  requests: {cpu: "500m", memory: "512Mi"}
  limits: {cpu: "1", memory: "1Gi"}
secretMount:
  path: /run/secrets/billing
  readOnly: true
```

构建侧尽量减少文件进入镜像。`.dockerignore` 必须包含 `.env*`、`.git`、`tests`、`__pycache__` 和本地数据库文件。只要有一条漏网，前面所有校验都可能被绕过。

```dockerfile
# 构建期禁止 COPY .env，运行时由编排平台注入密钥
FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv/app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
COPY config/app.prod.yaml ./config/app.prod.yaml
RUN useradd --create-home appuser && chown -R appuser /srv/app
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')"
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

镜像里我保留了 `config/app.prod.yaml` 作为非敏感默认值，但不会保留任何 `.env` 文件。`HEALTHCHECK` 只访问 `/healthz`，不返回配置细节，避免健康检查变成信息泄露入口。

挂载路径和 Secret 对象名必须成对核对。我们遇到过 Secret 叫 `billing-secrets`、而容器挂载路径写成 `/run/secrets/billing` 的部署，Pod 一直处于 `CreateContainerConfigError`，事件里只有一行找不到挂载源的提示。现在发布脚本会先查 Secret 是否存在再渲染模板，缺对象直接拒绝发布。

### 6.2 启动自检与审计

应用启动时我会在 lifespan 中做一次自检，检查生产环境不允许出现的组合：`debug=True`、日志级别为 `DEBUG`、数据库指向 localhost、JWT 有效期超过 60 分钟、CORS 允许 `*`。任意一项不满足就直接抛异常，让编排平台重启或回滚。

审计日志只记录字段名、来源和配置摘要，例如 `sources=[env, vault]`，以及由非敏感字段拼接后计算出的 8 位 SHA-256 摘要。健康检查返回这个摘要，部署后对比各副本是否一致，能快速发现配置漂移。

日志里绝对不能出现 `settings.model_dump()` 的完整输出。`SecretStr` 能遮住密码和令牌，但普通字符串字段里的 DSN、内部地址仍然会原样打印。我们统一使用自定义的 `audit_view()`，只返回白名单字段。

liveness 和 readiness 要分开。liveness 只检查进程能否响应，不依赖外部服务；readiness 检查数据库连接和配置自检结果。如果把配置校验放进 liveness，一旦密钥服务抖动，所有副本会被同时重启，反而把小故障放大成雪崩。

## 七、六个高频坑与排障记录

### 7.1 六个坑的触发条件

配置问题往往不是报错，而是“看起来正常”。下面六个坑是我们在 23 个服务里反复遇到的，几乎每个都能在 10 分钟内定位，前提是日志和校验做得足够细。

| 高频坑 | 现象 | 根因 | 修复方式 |
| --- | --- | --- | --- |
| `.env` 被打进镜像 | 镜像在异地能连上测试库 | 构建上下文未排除 | `.dockerignore` + CI 扫描镜像层 |
| `extra="ignore"` 吞掉拼写错误 | 字段没生效却无报错 | 未声明字段被忽略 | 改为 `extra="forbid"` |
| 空字符串覆盖默认值 | 数值字段解析失败或为空 | 编排平台注入 `KEY=""` | 校验非空或清理空变量 |
| `lru_cache` 缓存测试污染 | 第二个测试读到第一个配置 | 单例未清理 | 夹具清理缓存或禁用全局单例 |
| 密钥被日志打印 | 报错日志出现明文 DSN | 直接打印完整对象 | 审计白名单 + `SecretStr` |
| 多 worker 重复拉取密钥 | Vault 限流、启动变慢 | 每个 worker 独立初始化 | 入口预检或 Sidecar 缓存 |

空字符串是其中最隐蔽的一个。`APP_ENV=` 在环境变量里是合法存在的值，Pydantic 会把它当成空字符串而不是“未设置”，对枚举或整数字段会直接报错，对字符串字段则会绕过默认值。

`lru_cache` 的问题通常出现在测试里。只要同一个进程先初始化了 `get_settings()`，后续测试再改环境变量也不会生效，看起来像“环境变量没传进去”，实际上是缓存命中。

多 worker 重复拉取密钥在 4 个 worker 时还不明显，扩到 16 个之后，Vault 的启动请求会瞬间翻倍。我们的处理方式是在容器入口先跑一次预检，把结果写进本地只读缓存，再启动 uvicorn。

### 7.2 排障日志与复现

排障时我遵循一个顺序：先确认进程工作目录，再确认配置来源，最后确认字段集合。工作目录错了，`env_file` 一定找不到；来源不对，说明环境变量或平台注入有问题；字段集合缺失，基本就是拼写或前缀问题。

复现容器环境时，我会用空环境变量文件启动一次：`docker run --rm --env-file /dev/null image python -m app.preflight`。如果这时服务还能正常启动，说明某个必填字段被默认值兜底了，需要立刻修正。

检查镜像是否含敏感文件时，不要只依赖人工 review。CI 里我们会先做镜像扫描，再对镜像层做固定关键词检索，命中任意一条就阻断发布。关键词清单只覆盖密钥键名和私钥头，不写业务字段，避免误报把流水线卡死。

配置漂移则看健康检查返回的摘要。四个副本里如果有一个摘要不同，说明它读到了不同的环境变量或挂载文件；直接对比该 Pod 的环境变量键名集合，通常五分钟内就能找到差异。

排障过程中我坚持一条纪律：任何时候都不把完整的 `environ` 或 `settings` 打进日志。需要看键名时，用 `sorted(os.environ)` 再过滤掉已知的密钥键；需要核对值时，先确认该键是否在敏感清单里。这条纪律看起来啰嗦，却是那次镜像泄露事故之后最有效的护栏。

## 八、上线前检查清单与总结

### 8.1 上线前检查清单

清单的意义不是“多一道形式”，而是把事故复盘里验证有效的动作固化下来。下面八项在 CI 和容器入口各跑一遍，任意一项失败就退出非零状态。

| 检查项 | 执行方式 | 通过标准 |
| --- | --- | --- |
| 镜像不含密钥文件 | 镜像扫描 + 关键词 grep | 命中数为 0 |
| `.dockerignore` 完整 | 代码评审 + CI 断言 | 排除 `.env*`、`.git`、测试数据 |
| 必填字段齐全 | 运行 `app.preflight` | 缺失字段列表为空 |
| 生产开关正确 | 读取审计视图 | `debug=false` 且日志非 DEBUG |
| 密钥长度达标 | 启动断言 | JWT 密钥至少 32 字节 |
| 密钥来源合规 | 启动审计日志 | 仅平台 Secret/Vault，无 dotenv |
| 挂载权限正确 | 检查文件权限 | 0400，非 root 用户可读 |
| 回滚配置可用 | 对比上一版本镜像与配置 | 5 分钟内可回滚到已知摘要 |

```bash
#!/usr/bin/env bash
set -euo pipefail

# 只打印字段名与校验结论，禁止回显密钥值
python - <<'PY'
import os
from app.config import ProdSettings

os.environ.setdefault("APP_ENV", "prod")
cfg = ProdSettings()
assert cfg.debug is False, "prod forbids debug=True"
assert len(cfg.jwt_secret.get_secret_value()) >= 32, "jwt_secret too short"
assert cfg.database_url.scheme in {"postgresql+asyncpg"}, "unexpected db scheme"
print(f"preflight ok env={cfg.app_env} level={cfg.log_level}")
PY
```

清单里的“挂载权限”和“回滚配置可用”最容易被忽略。权限错了会导致容器启动失败，回滚配置缺失则会让一次小故障拖成半小时的公开事故。

### 8.2 落地后的效果

这套方案在 6 周内迁移完 23 个服务。上线后的 8 周里，配置相关的回滚从上一季度的 5 次降到 0 次；密钥轮换从平均 3.5 小时缩短到 18 分钟；CI 在合并前拦下了 7 次缺失字段和 2 次误提交的 `.env`。

新环境接入的时间也从一天缩短到两小时：复制一个环境子类，补齐平台变量和 Secret 挂载，跑一遍预检即可。真正让人安心的不是“配置能读出来”，而是读错时服务会立刻停下，并且日志里看不到任何一个密钥。

最后提醒一句：配置体系没有一劳永逸的终点。每次新增一个外部依赖，都应该同步更新 `.env.example`、字段校验和启动自检三项，缺一项都会在半年后变成新的排障故事。
