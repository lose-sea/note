# Docker 时区与 locale 实战：时间错乱、中文乱码与镜像统一

> 容器里的 `date` 输出 `08:00`，宿主机是 `16:00`；日志按时间排序全乱。同一批日志里的中文，又变成一串 `???`。这两件事看着毫无关系，根因却是同一个：**镜像里什么都没装**。

## 容器默认时间与编码的由来

先说结论：容器不是"时间错了"，它只是诚实地报告了一个事实——镜像里没有时区数据库。

Linux 判断"现在几点"靠两样东西：`/etc/localtime` 这个文件，或者 `TZ` 环境变量。两者都不存在时，glibc 和 musl 都会安静地回落到 UTC。

注意"安静"这个词。它不报错、不警告，只是给你一个差八小时的时间。

字符编码是同一个剧本。`LANG`、`LC_ALL` 全都没设，进程就落在 `POSIX` 也就是 `C` locale 上，所有字符按单字节处理，中文自然碎掉。

### 时区数据在哪儿

真正的时区规则不在内核里，而在 `/usr/share/zoneinfo/` 目录下的一堆二进制文件里，由 `tzdata` 这个包提供。

`Asia/Shanghai` 不是"加八小时"的意思，它是一个文件，里面记录了 1901 年以来中国所有的时区变更历史。

这也是为什么 `-e TZ=Asia/Shanghai` 单独用常常无效：变量只是告诉程序"去查这个名字"，可目录根本不存在。

### 三种时间错乱的样子

线上排查时，先分清是哪一种，不然会改错地方。

| 现象 | `date` 输出 | 真实原因 |
| --- | --- | --- |
| 差整 8 小时 | `09:04 UTC` | 无 `TZ`、无 `/etc/localtime` |
| 差整 8 小时 | `09:04 CST` | 有 `TZ` 但缺 `tzdata`，回落 UTC |
| 差 0～2 小时 | `10:04 CST` | 固定偏移写错，或 DST 未生效 |

第一种最常见，第三种最阴险——它只在换季那几天出现，平时怎么测都是对的。

### 环境变量优先级

glibc 的读取顺序其实很清晰：`TZ` 环境变量优先，其次读 `/etc/localtime`，都没有就用 UTC。

而 `/etc/timezone` 这个文件，glibc **根本不读**。它只是 Debian 系给 `dpkg-reconfigure tzdata` 用的元数据。

很多人把它当成"配置时区的正确方式"，改了没效果，然后开始怀疑人生。

### 变量怎么传给子进程

`TZ` 是普通环境变量，靠 `execve` 逐层继承。PID 1 有什么，它 fork 出来的子进程就有什么。

这条链最容易被 `docker exec` 打断。`docker exec` 默认只带镜像里 `ENV` 定义的那些变量，不会复制正在运行的那个 PID 1 的运行时环境。

于是出现一种诡异现象：业务进程时间是对的，你进去 `docker exec -it sh` 敲 `date`，看到的是 UTC。

别急着改镜像。先确认自己看的是哪个进程的环境，`cat /proc/1/environ | tr '\0' '\n' | grep TZ` 才是真相。

## 四种 TZ 设置方式横评

这是本文最该记住的一张表。四种做法都能让 `date` 变对，但它们在构建期、运行期、跨时区迁移时的表现完全不同。

| 方式 | 写法 | 需要 tzdata | 跟随 DST | 换宿主机时区 | 推荐度 |
| --- | --- | --- | --- | --- | --- |
| 环境变量 | `-e TZ=Asia/Shanghai` | 是 | 是 | 自动 | 高 |
| 挂载文件 | `-v /etc/localtime:...:ro` | 否 | 跟宿主 | 不跟随 | 低 |
| 写 timezone | `echo ... > /etc/timezone` | 否 | 否 | 无影响 | 仅记录 |
| 构建期固化 | `ENV TZ=...` + 装包 | 是 | 是 | 自动 | 最高 |

### 复制文件的风险

`-v /etc/localtime:/etc/localtime:ro` 是流传最广的一招，因为它不装包、不改镜像、立刻见效。

问题在于它是**绑定了宿主机的那一份文件**。宿主机哪天更新了 `tzdata`，或者你把服务从北京机房迁到弗吉尼亚，容器仍然用着旧规则。

更隐蔽的是绑定的是 inode。宿主机升级时若用 `mv` 替换文件，容器里的挂载点还指着老 inode，看到的永远是旧数据。

### 固定偏移的陷阱

`TZ=CST-8` 这种写法不需要 `tzdata`，因为 POSIX 格式自带偏移量，`CST-8` 就表示"比 UTC 快 8 小时"。

对上海确实够用——中国 1991 年后就不再实行夏令时了。

### 编排层还能兜一层

Kubernetes 从 1.27 起给 Pod 加了 `spec.timeZone` 字段，由 kubelet 把对应时区文件挂进容器，不依赖镜像里有没有 `tzdata`。

这解决了一类尴尬：镜像是安全团队统一构建的、你改不了，但业务需要本地时间。

代价是它只影响容器看到的 `/etc/localtime`，`TZ` 变量还是得自己设。两者不一致时，glibc 听 `TZ`，Java 听 `TZ`，某些读文件的库听 `localtime`——又是一次分裂。

所以最稳的仍是镜像里烤好，编排层不要再覆盖。

可一旦你的镜像要跑在 `America/New_York`、`Europe/London` 这类地区，固定偏移在换季那天必然错一小时，而且没人会记得去改。

## 夏令时为什么专门坑容器

夏令时（DST）是"时区名"和"偏移量"之间唯一不能互相替代的地方。

`Asia/Shanghai` 全年 `+08:00`，用固定偏移没问题。`America/New_York` 一年里 `-05:00` 和 `-04:00` 各占一半，切换点由 `tzdata` 里的规则决定。

规则还会变。某些国家临时取消或恢复夏令时，只有更新 `tzdata` 才能跟上。

容器里这意味着：镜像构建时烤进去的 `tzdata` 会过期，一年以上的老镜像大概率带着过时的规则。

所以生产上两条要一起做：用**时区名**而不是偏移量，并且把 `tzdata` 的更新纳入基础镜像的定期重建。

### 判断时区别用 %Z

`date +%Z` 输出 `CST`，而 `CST` 同时可以指中国标准时间、美国中部时间、古巴标准时间。

用它做健康检查，等于用一个有歧义的字符串做断言。

用 `date +%z`，输出 `+0800`，唯一且可比。

### 用 zdump 验规则

光看 `date` 只能验证"现在对不对"，验不了换季那天对不对。`tzdata` 自带的 `zdump` 能直接打印切换点。

`zdump -v America/New_York | grep 2025` 会列出当年两次切换的精确秒数。拿这个去对业务里写死的时间边界，比读文档可靠。

这也是判断"镜像里的 `tzdata` 是不是太旧"最快的手段：如果某国今年刚改了规则，而你的镜像里 `zdump` 还输出旧日期，那就该重建了。

建议把 `tzdata` 的版本号写进镜像标签，出问题时一眼能看出差异。

## 四种语言读时区的路径

语言运行时不是简单读一个环境变量，各自都有一层甚至多层缓存与回退。这也是"明明设了 TZ 还是不对"的主要来源。

| 语言 | 主路径 | 覆盖方式 | 常见坑 |
| --- | --- | --- | --- |
| JVM | `user.timezone` → `TZ` → `/etc/localtime` | `-Duser.timezone` | 启动后缓存，改环境变量无效 |
| Python | `TZ` / `localtime` → `zoneinfo` | `ZoneInfo("...")` | 缺 `tzdata` 抛 `ZoneInfoNotFoundError` |
| Node | ICU 数据 | `timeZone` 选项 | `small-icu` 只有英文 |
| Go | `time.LoadLocation` | `import _ "time/tzdata"` | 精简镜像直接 panic |

### JVM 的三层覆盖

Java 的默认时区有三层，优先级从低到高：镜像里的 `/etc/localtime`、环境变量 `TZ`、JVM 参数 `-Duser.timezone`。

```java
// 优先级：-Duser.timezone > TZ > /etc/localtime > UTC
// 启动参数示例：java -Duser.timezone=Asia/Shanghai -jar app.jar

TimeZone tz = TimeZone.getDefault();
System.out.println(tz.getID());          // Asia/Shanghai

// JDK 8 起 java.time 与旧 API 共用同一个默认值
ZonedDateTime now = ZonedDateTime.now();
System.out.println(now.format(DateTimeFormatter.ISO_OFFSET_DATE_TIME));

// 进程内改默认值，影响全局，慎用
TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
```

关键点：默认值在 JVM 启动时算一次并缓存。容器起来后再 `docker exec -e TZ=...` 是没用的，那个是新进程。

还有一个隐藏层：Spring Boot 的 Jackson 有自己的 `spring.jackson.time-zone`，和 JVM 默认值互不影响。容器里 `date` 对了，接口返回的 JSON 仍可能是 UTC。

`-Duser.timezone` 接受三种写法：`Asia/Shanghai`、`GMT+8`、`UTC`。第二种是固定偏移，同样会在换季出错，跨地区服务里别用。

JDK 自己还带一份时区数据（`$JAVA_HOME/lib/tzdb.dat`），和系统 `tzdata` 是两份独立的东西。Oracle 每季度发一次更新，基础镜像不重建就跟不上。这是 Java 服务"明明装了 tzdata 还是错"的另一个原因。

### Python 的两代库

`pytz` 是老一代，`zoneinfo` 是 3.9 之后的标准库。两者最大的区别是"能不能直接塞进构造函数"。

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

SH = ZoneInfo("Asia/Shanghai")            # 依赖系统 tzdata 或 tzdata 包

now_utc = datetime.now(timezone.utc)
print(now_utc.isoformat())                # 2025-12-10T09:04:32+00:00

# 存储一律 UTC，展示才转本地
print(now_utc.astimezone(SH).strftime("%Y-%m-%d %H:%M:%S %z"))

# 夏令时地区：跨季必须带时区算，不能手动加减小时
ny = ZoneInfo("America/New_York")
print(datetime(2025, 3, 9, 1, 30, tzinfo=ny).astimezone(SH))
```

`pytz` 时代必须 `tz.localize(dt)`，直接 `tzinfo=pytz.timezone(...)` 会得到 LMT 偏移（上海是 `+08:05:43` 这种诡异值）。`zoneinfo` 没这个坑。

还有一个常被忽略的点：`pip install tzdata` 装的是"兜底数据"。系统里没有 `/usr/share/zoneinfo` 时，`zoneinfo` 会自动用它。

另一个高频错是 naive 与 aware 混用。`datetime.now()` 返回 naive 对象，`datetime.now(timezone.utc)` 返回 aware，两者相减直接抛 `TypeError`。

不少人用 `replace(tzinfo=...)` 强行转换。那是**贴标签**，不是**换算**，会把一个 UTC 值直接标成北京时间，凭空多出八小时。

`pandas` 的 `tz_localize` 与 `tz_convert` 是同一对陷阱：前者贴标签，后者换时区。顺序反了，整列数据集体偏移。

### Go 的 tzdata 依赖

Go 的 `time.LoadLocation` 直接去文件系统找 `zoneinfo`，找不到就返回 `unknown time zone`。

`scratch` 或 `distroless` 镜像里没有这个目录，程序一启动就崩。Go 1.15 之后给了官方解法：把数据编译进二进制。

```go
package main

import (
	"fmt"
	"time"
	_ "time/tzdata" // 内嵌时区库，约 450KB，彻底摆脱系统依赖
)

func main() {
	loc, err := time.LoadLocation("Asia/Shanghai")
	if err != nil {
		panic(err) // 精简镜像最常见的报错
	}
	fmt.Println(time.Now().In(loc).Format(time.RFC3339))
}
```

一个空导入换 450KB 体积，换掉一整个 `tzdata` 包和它的维护成本。这笔账很好算。

注意它只影响 `time.LoadLocation` 的回退链，不会自动设置进程默认时区。`time.Now()` 仍然读 `TZ` 或 `/etc/localtime`，该设的还得设。

`time.Local` 在包初始化时就定了，之后改环境变量不生效。想在运行时切时区，只能显式 `LoadLocation` 再 `In(loc)`。

还有一个细节：`time.Now()` 带单调时钟读数，序列化时丢掉，反序列化回来只剩墙钟时间。跨时区传一轮再比较，结果可能不符合直觉。

Python 也有同样的两层结构，但更容易出错：C 库在第一次调用时把 `TZ` 缓存下来，之后改 `os.environ` 不生效，必须显式 `time.tzset()` 刷新。

### Node 的 ICU 裁剪

Node 的时区来自 ICU，而不是 `/etc/localtime`。官方镜像内置 `full-icu`，自建裁剪镜像常被压成 `small-icu`，只剩 `en-US`。

表现是 `toLocaleString('zh-CN')` 不报错，但输出英文月份，时区也退回 UTC。

```javascript
// 显式指定 timeZone，不要依赖进程默认值
const d = new Date();

console.log(d.toLocaleString('zh-CN', { timeZone: 'Asia/Shanghai' }));
// 2025/12/10 17:04:32

console.log(new Intl.DateTimeFormat('zh-CN', {
  timeZone: 'Asia/Shanghai',
  dateStyle: 'full',
  timeStyle: 'long',
}).format(d));
```

## 精简镜像为何缺 tzdata

`debian:12-slim` 只有 74MB，`alpine` 只有 7MB，代价就是所有"非必需"的数据全被删了，`tzdata` 首当其冲。

`tzdata` 在 Debian 上安装后约 3MB，Alpine 的包约 3.5MB。听起来不多，但对一个 7MB 的基础镜像来说是 50% 的涨幅。

| 镜像 | 基础体积 | +tzdata | 涨幅 |
| --- | --- | --- | --- |
| `alpine:3.20` | 7 MB | 10.5 MB | +50% |
| `debian:12-slim` | 74 MB | 77 MB | +4% |
| `gcr.io/distroless/base` | 20 MB | 无法安装 | — |
| `scratch` | 0 | 无法安装 | — |

### 体积与成本权衡

Alpine 有个技巧：装 `tzdata`，把需要的时区文件 `cp` 到 `/etc/localtime`，再把包删掉。

文件已经落地，删包不影响已复制的文件。这样只多出几百字节。

```dockerfile
FROM alpine:3.20

# alpine 用 musl，locale 只有 C / C.UTF-8 / POSIX
ENV TZ=Asia/Shanghai \
    LANG=C.UTF-8

RUN apk add --no-cache tzdata \
 && cp /usr/share/zoneinfo/$TZ /etc/localtime \
 && echo $TZ > /etc/timezone \
 && apk del tzdata          # 只留落地文件，省下 3MB

# apk del 之后 TZ 变量依然有效：/etc/localtime 已经是真文件
```

代价是失去了"随时切换到别的时区名"的能力。`TZ=Europe/London` 会静默回落 UTC，因为目录没了。

### distroless 的死路

`distroless` 和 `scratch` 连包管理器都没有，这条路走不通。

唯一选择是把 `zoneinfo` 目录从构建阶段 `COPY` 进来，或者干脆让语言内嵌（Go 的 `time/tzdata`、Python 的 `tzdata` 包）。

如果非要用 distroless，多阶段构建里从 `debian` 阶段 `COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo` 是可行解，约 3MB。

但这样一来，`tzdata` 的更新就完全落在你自己的构建流水线上了，没人会替你打补丁。

所以选基础镜像时，"要不要处理时区"应该是个前置决策，不是上线前才想起来的事。

## 中文乱码背后的编码链

乱码的本质不是"字符坏了"，而是**写入时用 UTF-8，读取时用 ASCII**，或者反过来。

glibc 的 locale 由一组变量决定：`LANG` 是默认值，`LC_ALL` 覆盖一切，`LC_CTYPE` 只管字符分类。

优先级是 `LC_ALL` > `LC_*` > `LANG`。这就是"设了 `LANG` 还是乱码"的原因——某个 `LC_CTYPE` 抢先了。

### glibc 与 musl

Debian 系用 glibc，`zh_CN.UTF-8` 需要装 `locales` 包再跑 `locale-gen`，否则 `setlocale` 直接失败。

Alpine 用 musl，**根本不支持** `zh_CN.UTF-8`。`locale -a` 只会列出 `C`、`C.UTF-8`、`POSIX` 三项。

在 Alpine 上写 `ENV LANG=zh_CN.UTF-8`，程序会拿到一个无效 locale，有的库直接抛异常，有的刷一行警告然后继续用 C。

`locale-gen` 本身也有坑。它默认读 `/etc/locale.gen`，直接把 `zh_CN.UTF-8` 当参数传进去，旧版本上会被静默忽略，得先 `sed` 打开注释行。

还有一条更现实：构建机是 arm64、跑在 QEMU 模拟下时，`localedef` 偶发段错误，镜像构建随机失败。这也是我倾向 `C.UTF-8` 的实际原因之一——它不需要编译任何东西。

### 字体也得补上

字符编码对了，中文能存能传，但**渲染**还需要字体。

生成 PDF、画图表、截图归档这些场景，缺 `fonts-noto-cjk` 就是一排豆腐块 `□□□`。

代价不小：`fonts-noto-cjk` 装完接近 90MB，比基础镜像本身还大。轻量替代是 `fonts-wqy-zenhei`，约 15MB。

如果只是写日志，不涉及渲染，那字体完全可以不装。

## 为何 C.UTF-8 更合适

这是我在十几个项目里反复验证过的结论：**精简镜像里，`C.UTF-8` 几乎总是比 `zh_CN.UTF-8` 更合适**。

| 维度 | `C.UTF-8` | `zh_CN.UTF-8` |
| --- | --- | --- |
| 安装成本 | 0，glibc/musl 内置 | 需 `locales` + `locale-gen` |
| Alpine 支持 | 支持 | 不支持 |
| 编码 | UTF-8 | UTF-8 |
| 排序规则 | 按字节 | 按拼音，可能打乱 ASCII |
| 日期格式 | ISO 友好 | 中文月份，脚本难解析 |

### 排序与解析的暗坑

`zh_CN.UTF-8` 会改变 `LC_COLLATE`，`sort` 不再按字节序，日志里的 ID 排序会变成拼音序。

它还会改变 `LC_TIME`，`date` 输出"2025年12月10日 星期三"，你的 `awk` 和 `grep` 全部失效。

这些差异在业务代码里毫无意义——真正的本地化该由 ICU、`Intl`、`java.time` 在应用层做，而不是靠 libc。

`C.UTF-8` 给的正是我们想要的：**UTF-8 编码 + 中性规则**。

### 一个折中方案

如果确实需要中文排序，正确做法是在应用层用 `Intl.Collator` 或 `pyuca`，而不是给整个容器换 locale。

容器只需要保证"字节能正确进出"，这就够了。

### 编码还会影响 IO

locale 不只管显示，它决定了标准流用什么编码。Python 3.7 之后 `sys.stdout.encoding` 在 `C` locale 下会退成 `ascii`，打印中文直接 `UnicodeEncodeError`。

这就是很多人遇到的那个报错：本地跑得好好的，一进容器就崩，堆栈里写着 `'ascii' codec can't encode`。

`LANG=C.UTF-8` 能解决大半，剩下的用 `PYTHONIOENCODING=utf-8` 兵底。两者叠加不冲突，前者管 C 库，后者管 Python 自己的流。

## 构建统一时区基础镜像

把时区、编码、字体做成一层，所有业务镜像 `FROM` 它，比每个项目各写一遍可靠得多。

```mermaid
flowchart TD
    A[业务报时间错] --> B{容器内 date 是 UTC?}
    B -- 否 --> C[时区正常，查应用层缓存]
    B -- 是 --> D{镜像内有 zoneinfo?}
    D -- 无 --> E[装 tzdata 或语言内嵌]
    D -- 有 --> F{设置了 TZ?}
    F -- 否 --> G[ENV TZ=Asia/Shanghai]
    F -- 是 --> H{挂载了 /etc/localtime?}
    H -- 是 --> I[挂载覆盖了 TZ，去掉挂载]
    H -- 否 --> J[核对 /etc/timezone 一致性]
    E --> K[重建镜像并跑验收]
    G --> K
    I --> K
    J --> K
    K --> L{中文仍乱码?}
    L -- 是 --> M[设 LANG=C.UTF-8 并装字体]
    L -- 否 --> N[完成]
```

### 分层与复用策略

基础镜像只做三件事：装 `tzdata`、固化 `TZ`、设 `C.UTF-8`。业务镜像不再关心这些。

```dockerfile
FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      tzdata ca-certificates \
 && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime \
 && echo $TZ > /etc/timezone \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

# 需要渲染中文时再打开这一层，避免无谓的体积
# RUN apt-get install -y --no-install-recommends fonts-noto-cjk

WORKDIR /app
COPY app /app
CMD ["python", "main.py"]
```

`ln -snf` 里的 `-n` 很关键：`/etc/localtime` 可能是软链，不加 `-n` 会把链接建到目标目录内部去。

### 别用 ARG 做时区

有人喜欢 `ARG TZ=Asia/Shanghai` 再 `ENV TZ=$TZ`，想着按地区分别构建。

这个做法会打碎层缓存：每个 `TZ` 取值都要重跑一遍 `apt-get`，构建时间翻倍，还产出一堆只有环境变量不同的镜像标签。

更好的做法是基础镜像固定一个中性时区（甚至就用 UTC），运行时用 `-e TZ=` 覆盖。时区是部署属性，不是构建属性。

### 三条验收命令

构建完必须验，不能靠"我看代码是对的"。

```bash
#!/usr/bin/env bash
set -euo pipefail
IMG=${1:?usage: verify.sh <image>}

docker run --rm "$IMG" sh -c '
  echo "TZ        = ${TZ:-<unset>}"
  echo "LANG      = ${LANG:-<unset>}"
  echo "localtime = $(readlink -f /etc/localtime 2>/dev/null || echo MISSING)"
  date "+now       = %Y-%m-%d %H:%M:%S %z"
  if [ -e /usr/share/zoneinfo/Asia/Shanghai ]; then
    echo "zoneinfo  = ok"
  else
    echo "zoneinfo  = MISSING (语言内嵌或已 apk del)"
  fi
'
```

断言时用 `%z` 比对 `+0800`，不要用 `%Z` 比对 `CST`。

Compose 里同样别画蛇添足去挂 `localtime`，那会覆盖镜像里已经配好的一切。

```yaml
services:
  api:
    image: registry.local/base:py312-tz
    environment:
      TZ: Asia/Shanghai
      LANG: C.UTF-8
      LC_ALL: C.UTF-8
      PYTHONIOENCODING: utf-8
    volumes:
      - ./data:/app/data        # 不要挂 /etc/localtime
    healthcheck:
      test: ["CMD-SHELL", "date +%z | grep -qx +0800"]
      interval: 30s
      retries: 3
```

健康检查用 `%z` 还有个好处：它能在时区配置被意外改坏时让编排系统自动重启，而不是等业务报错。

## 六个高频坑与验收清单

按踩坑频率排序，前两个占了八成。

| # | 坑 | 症状 | 修法 |
| --- | --- | --- | --- |
| 1 | 只设 `TZ` 不装包 | 静默 UTC | 装 `tzdata` 或语言内嵌 |
| 2 | 挂载 `/etc/localtime` | 迁机房后错时 | 改用 `ENV TZ` |
| 3 | `%Z` 做断言 | `CST` 歧义 | 改 `%z` |
| 4 | Alpine 写 `zh_CN.UTF-8` | `setlocale` 失败 | 改 `C.UTF-8` |
| 5 | 只设 `LANG` | 仍乱码 | 同时设 `LC_ALL` |
| 6 | JDBC 加 `serverTimezone` | 偏移翻倍 | 与容器 TZ 保持一致 |

### 六个坑逐条说

第一个坑最贵，因为它不报错。`-e TZ=Asia/Shanghai` 看起来生效了，实际什么都没发生。

第二个坑是"迁移时才炸"。测试环境在北京，生产在新加坡，同一个镜像表现完全不同。

第三个坑是假阳性：健康检查通过，但真实时区早就错了。

第四个坑在 Alpine 上尤其常见，因为 `locale -a` 的输出被很多人忽略了。

第五个坑的典型场景是 Python 子进程——父进程设了 `LANG`，子进程继承了 `LC_CTYPE=C`。

第六个坑在 Java 生态里最典型：JDBC 连接串里加了 `serverTimezone=UTC`，容器是 `Asia/Shanghai`，一次写入被转两次，时间偏移 16 小时。

说个真实的事故。某次月度对账，财务发现 1 号到 2 号的订单少了一整天。

查下来是报表服务在 UTC 容器里用 `date` 切自然日，北京时间 0 点到 8 点的订单全被算进了前一天。这个 bug 存在了七个月，只在月初结账时才被看见。

它不报错、不告警、不影响接口，只是每天默默少算三分之一个工作日。

### 上线前的五条清单

每次新建基础镜像，按这五条过一遍，基本不会再出问题。

- `date +%z` 输出 `+0800`，且与 `TZ` 变量一致
- `readlink -f /etc/localtime` 指向 `zoneinfo` 下的真实路径
- `locale -a` 里存在 `C.UTF-8`，`LANG` 与之匹配
- 应用日志里的中文在 `docker logs` 中正常显示
- 涉及 PDF/图表时，`fc-list` 能列出中文字体

最后一条经常被忘。编码对了不等于能渲染，这是两个独立的层。

还有一条不写在清单里但必须做：把这些检查塞进 CI，作为镜像构建后的冒烟测试。

人肉验收只能保证这一次是对的。写进流水线，才能保证第一百次也是对的。

写到这里回头看，时区和 locale 其实是同一个设计哲学的两次体现：**容器只给你最小可运行集，剩下的都得自己声明**。把这件事收进基础镜像，比在每个项目里打补丁省事得多。
