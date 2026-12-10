# MCP 文件系统工具安全边界：路径穿越、符号链接与只读沙箱

> 给模型一把 `read_file`，看起来只是“读个文件”；但在提示注入面前，这把钥匙通向的是整块磁盘。

## 默认放开的文件工具为何危险

上个月帮一个团队做代码评审，他们的 MCP 配置里文件工具的根目录写成了 `/`。理由很朴素：用户可能会问到任何目录下的文件，限死了体验不好。

上线三周后翻日志，`/home/deploy/.aws/credentials` 被读取了十七次。没有一次来自人的手动操作，全部是模型在追问“帮我把配置里的东西找出来”之后自己拼出来的路径。

这类配置在演示阶段毫无破绽。一旦接入真实对话流量，风险就从“理论上存在”变成了“每天都会发生”。

### 模型不是可信调用方

文件工具的语义很干净：给一个路径，返回内容。问题在于路径不是程序员写的，是模型根据上下文生成的。

而上下文里混着网页摘要、GitHub Issue、PDF 元数据、陌生邮件正文。这些内容全部来自外部，全部可以被第三方精心构造。

于是一条完整的攻击链就成立了：不可信内容里埋一句指令，模型把它当成任务，构造出 `path` 参数，工具照着执行。

### 继承权限的隐形放大器

stdio 模式下的 MCP Server 是宿主进程的子进程，跑在同一个用户身份下。它没有额外的权限约束，也不会弹二次确认。

如果宿主用户是 `root`，或者该用户属于 `docker` 组，那么一次读取的爆炸半径不是“一个目录”，而是整台机器加上所有可达的容器。

很多团队在这里有个误解：以为“本地工具”就等于“低风险”。恰恰相反，本地工具往往拥有云端服务最严防死守的那些能力——直接读写磁盘、访问进程环境、连接本机 socket。

| 工具面 | 典型参数 | 最坏后果 |
| --- | --- | --- |
| 读取 | `path` | 私钥、`.env`、K8s token 外泄 |
| 写入 | `path` + `content` | 覆盖 CI 配置、植入启动脚本 |
| 列目录 | `path` | 测绘内网与目录结构 |
| 搜索 | `glob` / `pattern` | 全盘枚举敏感文件名 |

### 组合比单点更危险

单独看 `list_directory` 谁都觉得无害，它只返回名字。可它一旦和 `read_file` 并存，攻击者就能先测绘再定点读取，两步完成从“不知道有什么”到“拿到指定文件”的跨越。

工具越多，可拼接的链越长。这就是为什么 MCP 网关在做聚合时，必须把每个 Server 的权限域单独收敛，而不是简单地把工具列表拼在一起。

还有一个常被忽略的泄露面：目录树本身就是情报。`k8s-prod/`、`backup-2024/`、`finance-q3/` 这些名字不需要任何内容，就足以指导下一步该读哪个文件。

所以我在评审时只问一句话：把这个 Server 的根目录改成 `/`，有没有任何机制会发现？如果答案是“没人会知道”，说明边界和监控都还没建立。

## 六类经典路径逃逸手法

下面六种手法按发现难度递增排列。前三种是脚本水平，后三种需要真正理解文件系统语义。

### 相对路径向上穿越

最古老的招式：传 `../../etc/passwd`。如果 Server 把用户路径直接和根目录做字符串拼接，`/srv/agent/ws/../../etc/passwd` 规范化之后就是 `/etc/passwd`。

```bash
# 根目录 /srv/agent/ws 时，拼接结果的真实落点
python3 -c "import os; print(os.path.realpath('/srv/agent/ws/../../etc/passwd'))"
# 输出：/etc/passwd
```

变体非常多：`....//` 在部分实现里被替换一次后仍然还原成 `../`；URL 编码 `%2e%2e%2f` 如果在解码前校验就全部绕过；全角点号、Unicode 同形字符、多重编码也是同一类思路。

关键结论只有一条：校验必须发生在规范化之后，而不是之前。

### 绝对路径直接命中

这一条经常被写错。`os.path.join(root, "/etc/passwd")` 的返回值是 `/etc/passwd`，不是 `root/etc/passwd`，因为绝对路径会丢弃前面的所有部分。

很多实现以为 join 了一定在根目录内，于是连“参数是否以 `/` 开头”都没检查。

即便检查了 `/` 也不够。Windows 上要额外覆盖盘符 `C:\`、UNC 路径 `\\server\share`、设备前缀 `\\?\` 与 `\\.\`，以及 `C:file` 这种相对当前盘目录的写法。

### 符号链接越界读取

攻击者无法直接写你的允许目录，但如果有任何一次写入能力（上传、日志、缓存），就能在里面放一个软链。

`symlink("/etc/shadow", "/srv/agent/ws/notes.md")` 之后，路径字符串始终在根目录内，前缀检查完美通过，而 `open` 会老老实实跟随到根目录之外。

多级跳转更隐蔽：A 指向 B，B 指向 `/proc/self/environ`，单层检查看不出问题。

防线是两条：先用 `realpath` 把链接彻底解开再比前缀，或者干脆用 `O_NOFOLLOW` / `openat2` 在打开阶段拒绝链接。

### 硬链接绕过前缀

这是最容易被漏掉的一种。硬链接不改变路径，只让两个文件名共享同一个 inode。

`ln /etc/shadow /srv/agent/ws/report.txt` 之后，`realpath` 的结果依然是 `/srv/agent/ws/report.txt`。任何基于字符串或规范化路径的检查都会放行。

有效的对策有三个：对常规文件检查 `st_nlink > 1` 直接拒绝；把允许根挂到独立文件系统并设只读；对高敏文件改用 inode 白名单而不是路径白名单。

注意 `st_nlink` 对目录天然大于 1（`.` 与 `..`），所以这条规则只对普通文件生效。

### 竞态窗口与替换攻击

TOCTOU 的典型场景：检查时目标还是普通文件，打开时已经被换成软链。中间那几微秒，就是攻击窗口。

把“检查”和“打开”分成两次系统调用，本质上就是在赌对手不会卡这个时间差。在容器里高频重试的场景下，这个赌局输得很快。

正确做法是让两者成为一个原子操作。`openat2` 的 `RESOLVE_BENEATH` 就是为此设计的；退化方案是先 `open` 拿到 fd，再 `fstat` 校验，之后所有操作只用这个 fd，不再碰路径。

### Windows 特殊路径与流

`\\?\C:\Windows\System32\...` 会绕过 Win32 的路径规范化与长度限制，`\\?\UNC\server\share` 同理。保留设备名 `CON`、`NUL`、`COM1` 在部分 API 下会打开设备而不是文件。

尾随点与空格会被静默剥离，`secret.txt.` 和 `secret.txt` 指向同一个文件；8.3 短名 `PROGRA~1` 能穿过基于关键字的黑名单；大小写不敏感则让白名单比较必须先 `normcase`。

NTFS 的备用数据流（ADS）更麻烦：`report.txt:payload.exe` 把内容写进另一条流，常规 `dir` 看不到，很多扫描器也不查。

| 攻击手法 | 朴素防线为何失效 | 有效防线 |
| --- | --- | --- |
| `../` 穿越 | 拼接后未规范化 | 先 `realpath` 再判前缀 |
| 绝对路径 | join 丢弃根目录 | 显式拒绝绝对路径 |
| 软链接 | 字符串仍在根内 | `O_NOFOLLOW` / `RESOLVE_BENEATH` |
| 硬链接 | 路径与 inode 无关 | `st_nlink` 检查 + 只读挂载 |
| TOCTOU | 检查与打开分离 | 打开即校验 fd |
| Windows 前缀 | 黑名单覆盖不全 | 白名单 + `normcase` |

## 纵深防御的四道校验闸门

四步的顺序不能交换。任何一步用字符串比较替代文件系统语义，都会在后面留下缺口。

```mermaid
flowchart TD
  A[工具调用 path] --> B[拒绝控制字符与设备前缀]
  B --> C[realpath 规范化]
  C --> D{位于允许根内?}
  D -->|否| X[拒绝并写审计]
  D -->|是| E[O_NOFOLLOW 原子打开]
  E --> F{常规文件且 nlink 为 1?}
  F -->|否| X
  F -->|是| G[读取并返回]
  E -->|ELOOP 或 EXDEV| X
```

### 第一步：路径规范化

规范化的目标是消除 `.`、`..`、重复分隔符与符号链接，得到一个可以直接比较的绝对路径。

```python
import os
from pathlib import Path

ROOT = Path("/srv/agent/ws").resolve(strict=True)

def safe_resolve(user_path: str) -> Path:
    if "\x00" in user_path:
        raise ValueError("NUL byte in path")
    candidate = (ROOT / user_path).resolve(strict=True)
    if not candidate.is_relative_to(ROOT):
        raise PermissionError(f"escape attempt: {user_path}")
    return candidate
```

`resolve(strict=True)` 在目标不存在时会抛错，这在读场景正好；写场景要先规范化父目录，再拼接文件名，避免把“不存在”当成合法。

Windows 上还要在规范化之前拒绝 `\\?\` 与 `\\.\` 前缀，否则后续所有比较都建立在被改写的语义上。

### 第二步：前缀比对

前缀比较有个经典陷阱：`"/srv/agent/ws-evil".startswith("/srv/agent/ws")` 返回真。兄弟目录就这样混进了白名单。

正确做法是比较路径分量，用 `os.path.commonpath` 或 `Path.is_relative_to`，而不是裸的字符串前缀。

`os.path.commonpath(["/srv/agent/ws-evil", "/srv/agent/ws"])` 返回的是 `/srv`，不是允许根，于是兄弟目录被挡在门外。这一行判断比任何正则都可靠。

Windows 上要连同盘符一起比，并且双方都做 `normcase`，否则 `C:\WS` 与 `c:\ws` 会被判成两个目录。

### 第三步：链接检测

`O_NOFOLLOW` 只保护路径的最后一段。中间目录如果是软链，照样会被跟随进去。

所以严格场景需要逐段 `lstat`，或者直接依赖 `openat2` 的一次性约束。下面这版在打开后校验 fd，至少堵住了“检查完再被替换”的窗口。

```python
import os, stat

def open_regular(path: str) -> int:
    fd = os.open(path, os.O_RDONLY | os.O_NOFOLLOW | os.O_CLOEXEC)
    st = os.fstat(fd)
    if not stat.S_ISREG(st.st_mode):
        os.close(fd)
        raise PermissionError("not a regular file")
    if st.st_nlink > 1:
        os.close(fd)
        raise PermissionError("hard link refused")
    return fd
```

返回 fd 之后，后续读写只用这个句柄，不再把路径传回内核。这样即使攻击者随后替换路径，也影响不到已经打开的对象。

### 第四步：原子打开

Linux 5.6 之后有了 `openat2`，可以一次调用完成“限制在根目录内 + 不跟随任何符号链接”，中间没有任何竞态窗口。

```c
int safe_open(const char *root, const char *rel) {
    int dirfd = open(root, O_PATH | O_DIRECTORY | O_CLOEXEC);
    struct open_how how = {
        .flags = O_RDONLY | O_CLOEXEC,
        .resolve = RESOLVE_BENEATH | RESOLVE_NO_SYMLINKS,
    };
    return syscall(SYS_openat2, dirfd, rel, &how, sizeof(how));
}
```

`RESOLVE_BENEATH` 拒绝任何逃出 `dirfd` 的绝对路径与 `..`，`RESOLVE_NO_SYMLINKS` 拒绝全部链接。失败时返回 `EXDEV` 或 `ELOOP`，直接映射成拒绝即可。

旧内核和 macOS 没有这个系统调用，只能退化为逐段 `openat` 加 `O_NOFOLLOW`，最后用 `fstat` 与 `lstat` 比对 inode。Windows 对应的是 `CreateFile` 加 `FILE_FLAG_OPEN_REPARSE_POINT`，再读 `ReparsePoint` 判断类型。

## 沙箱隔离方案的横向对比

应用层校验能挡路径语义，挡不住内核漏洞、`/proc` 泄露，也挡不住工具自身实现里的 bug。第二层必须交给操作系统。

| 方案 | 隔离强度 | 启动开销 | 适用场景 |
| --- | --- | --- | --- |
| bubblewrap | 中高（用户命名空间） | 毫秒级 | 本地 CLI、单进程工具 |
| firejail | 中（依赖 setuid） | 毫秒级 | 桌面环境快速包裹 |
| 容器只读 + tmpfs | 高 | 百毫秒级 | 服务端 MCP 网关 |
| chroot | 低（可被 root 逃逸） | 微秒级 | 仅兼容旧系统 |

bubblewrap 是 Flatpak 的底层实现，靠用户命名空间和 mount 命名空间做视图隔离，不需要 root，启动只要几毫秒，是我在本地场景的首选。

firejail 配置更省事，但它的核心二进制带 setuid 位，本身就是一个需要长期审计的攻击面。对安全要求高的环境，我不建议把它放进关键路径。

### 最小可用的沙箱命令

```bash
bwrap \
  --ro-bind /usr /usr --ro-bind /lib /lib --ro-bind /lib64 /lib64 \
  --ro-bind /srv/agent/ws /ws \
  --tmpfs /tmp --proc /proc --dev /dev \
  --unshare-all --die-with-parent --new-session --clearenv \
  --chdir /ws -- /usr/bin/python3 mcp_server.py
```

几个参数值得单独说。`--ro-bind` 而不是 `--bind`，让允许目录在内核层就是只读，工具里再怎么写也落不了盘。

`--tmpfs /tmp` 给可写落点，进程退出即消失，不会留下持久化后门。`--unshare-net` 断开外联，这一条能直接掐死“读到就外传”的最后一步。

`--die-with-parent` 防止父进程退出后沙箱进程变成孤儿常驻；`--clearenv` 清掉环境变量，避免 `AWS_SECRET_ACCESS_KEY` 之类的东西被顺手读走。

容器方案则是在这之上再加一层：根文件系统 `--read-only`，`--tmpfs /tmp`，`--cap-drop ALL`，`--security-opt no-new-privileges`，用非 root 用户运行。特别提醒，别把 `docker.sock` 挂进去，那等于把宿主机 root 权限直接递过去。

## 写入侧的白名单与配额控制

读的风险是泄露，写的风险是持久化。一次成功的越权写入可以改 CI 配置、写 `~/.ssh/authorized_keys`、往 crontab 目录塞脚本，后果比读严重一个量级。

写路径必须同时满足三个条件：目标目录在白名单内、单文件与总量有配额、写入过程原子可见。

### 目录白名单与容量配额

```python
import os, tempfile

def atomic_write(path: str, data: bytes, quota: int = 8 * 1024 * 1024) -> None:
    if len(data) > quota:
        raise ValueError("payload exceeds per-file quota")
    directory = os.path.dirname(path)
    fd, tmp = tempfile.mkstemp(dir=directory)     # 必须同目录，保证同文件系统
    try:
        with os.fdopen(fd, "wb") as f:
            f.write(data)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, path)                     # 原子替换
    except BaseException:
        os.unlink(tmp)
        raise
```

`mkstemp` 必须落在目标目录，跨文件系统的 `rename` 会退化成拷贝加删除，原子性随之消失。

配额要做两层。单文件上限防止一次塞进 5GB 把盘写满；目录总量上限用定时扫描或 XFS project quota 实现，防止大量小文件慢慢蚕食。

### 原子替换与落盘顺序

顺序是：写临时文件 → `flush` → `fsync` → `os.replace` → `fsync` 父目录。

少了最后一步，崩溃后可能出现在目录项里看到新文件名、但内容仍是旧数据的情况。文件系统只保证 rename 的原子性，不保证它已经落盘。

绝对不要用 `O_TRUNC` 直接打开目标文件写。写到一半失败，用户拿到的是一个被截断的残文件，而且原内容无法恢复。

另外几条硬规则：拒绝写入隐藏目录；拒绝覆盖可执行文件与 `~/.ssh`；拒绝通过写 `.bashrc`、`.profile`、systemd unit 实现持久化。如果业务确实需要，走单独审批通道，不要混在通用写工具里。

## 审计日志与可追溯链路

所有拒绝与放行都要留痕，但日志本身不能变成新的泄露点。

```json
{"ts":"2026-12-10T09:12:41+08:00","call_id":"c_8f31","tool":"read_file",
 "decision":"deny","reason":"symlink_escape",
 "raw":"docs/../../../etc/shadow","resolved":"/etc/shadow",
 "inode":"0:1042","session":"s_2b9","prompt_hash":"9f2c...a1"}
```

`decision` 与 `reason` 是检索入口，出事后第一件事就是按 `reason` 聚合，看是哪一类攻击在增长。

`raw` 与 `resolved` 要同时记录。只记原始路径看不出真实落点，只记规范化结果又丢失了攻击者的构造意图。

`inode` 比路径字符串更有取证价值——文件可以被改名、被删除，inode 加上时间窗口能定位到具体对象。

| 字段 | 用途 | 注意 |
| --- | --- | --- |
| `call_id` | 关联模型 trace | 必须与上游请求 ID 一致 |
| `reason` | 攻击归类与告警 | 枚举值固定，别写自由文本 |
| `resolved` | 真实落点 | 需脱敏后再落盘 |
| `inode` | 取证与去重 | 跨设备需带 `st_dev` |
| `prompt_hash` | 回溯注入源 | 只存哈希，不存原文 |

路径要脱敏：家目录替换成 `$HOME`，含 token 的文件名打码，避免日志系统自己成为泄露源。

日志写独立分区或远端，开 append-only，别给工具进程删除权限。否则攻击者拿到写权限后第一件事就是清痕迹。

## 策略即配置的声明式落地

把边界写成数据而不是代码，好处是能评审、能灰度、能回滚，不用改一行业务逻辑。

```yaml
version: 3
default: deny
roots:
  read:
    - /srv/agent/ws/knowledge
    - /srv/agent/ws/public
  write:
    - /srv/agent/ws/outbox
rules:
  follow_symlink: false
  max_file_bytes: 8388608
  max_dir_bytes: 536870912
  deny_names: ["*.pem", "id_rsa", ".env*", "*.key"]
  deny_prefix: ["/proc", "/sys", "/dev"]
```

`default: deny` 是这份配置里最重要的一行。所有未显式列出的路径默认拒绝，新增目录必须走变更流程。

```json
{
  "policy_version": "2026.12.1",
  "fail_mode": "closed",
  "tools": {
    "read_file": {"roots": ["knowledge", "public"], "max_bytes": 1048576},
    "write_file": {"roots": ["outbox"], "quota_mb": 8, "atomic": true}
  },
  "path": {"reject_absolute": true, "reject_dotdot": true, "nofollow": true},
  "windows": {"reject_device_prefix": true, "reject_ads": true, "normcase": true}
}
```

策略要带版本号和内容哈希，加载时校验；解析失败必须 `fail_mode: closed`，绝不允许“配置读不出来就退回宽松默认”。

灰度方法是先在 shadow 模式下只记录不拦截，跑一周看误杀率，再切到 enforce。直接上拦截模式，第二天就会有人因为合法路径被拒而来找你。

## 六个踩坑案例与修正方案

**一、前缀用 `startswith`。** `/srv/agent/ws-evil` 通过检查，兄弟目录直接越界。改成 `commonpath` 或 `is_relative_to`，并且两个路径都要先规范化。

**二、只校验读，忘了列目录与搜索。** `list_directory` 不返回内容，但返回的目录树足够做侦察；`glob` 的 `pattern` 同样能穿越。所有接收路径的工具必须共用同一个 resolver。

**三、校验用规范化结果，打开却用原始字符串。** 这是最冤的一种，前面四道闸门全做了，最后一行 `open(user_path)` 把防线全部作废。约定只有一条：打开只允许用规范化后的对象。

**四、允许根写成相对路径。** 进程工作目录一变，边界跟着漂移，测试环境和生产环境的行为完全不同。启动时立刻 `resolve` 成绝对路径，失败就退出。

**五、忽略硬链接。** 只做了 realpath 和 `O_NOFOLLOW`，但攻击者用 `ln` 建硬链接，路径检查全过。补上 `st_nlink` 检查，并把允许根挂成只读文件系统。

**六、日志记了完整路径和内容片段。** 排查方便了，结果日志平台成了最大的泄露面。只记哈希、长度、规范化后的相对路径，敏感段一律打码。

## 上线前的安全自查清单

| 检查项 | 通过标准 |
| --- | --- |
| 默认策略 | 未列出的路径一律拒绝 |
| 根目录 | 显式绝对路径，启动时 resolve |
| 规范化 | `realpath` 后再判前缀 |
| 前缀比较 | 按路径分量，不用字符串前缀 |
| 链接 | `O_NOFOLLOW` 或 `RESOLVE_BENEATH` |
| 硬链接 | 常规文件校验 `st_nlink` |
| 竞态 | 打开与校验在同一 fd 上完成 |
| Windows | 拒绝 `\\?\`、ADS、保留设备名 |
| 写白名单 | 独立目录，不覆盖可执行与配置 |
| 配额 | 单文件 + 目录总量双层限制 |
| 原子写 | 临时文件 + `fsync` + `replace` |
| 审计 | 拒绝与放行均留痕且已脱敏 |

清单之外还有一条工程习惯：把过去半年遇到的恶意路径整理成回归集，至少两百条，每次改动 resolver 都跑一遍，断言全部 deny。

这件事的价值不在于覆盖所有攻击，而在于防止“修一个洞、开两个洞”。路径校验的代码很容易越改越绕，回归集是唯一能压住这种熵增的东西。

最后回到开头那句话。文件工具的安全边界不是一次性的配置项，而是一组必须同时成立的约束：**规范化、前缀、链接、原子、沙箱、审计**。

少任何一环，剩下的五环都只是在提高攻击成本，而不是消除攻击面。
