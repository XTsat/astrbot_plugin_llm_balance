# 代码规范

> 本文件是 [`../AGENTS.md`](../AGENTS.md) 的细则页：技术栈与依赖、插件骨架、命名、类型、注释、日志、错误处理、并发、回复与权限，以及指令注册与配置读取的写法。
> 不在自动注入范围内，需要时用 `read` 打开。

---

## 技术栈与依赖

- **Python 3.12+**（AstrBot ≥ v4.14.7 的运行要求；更早的 4.x 曾是 3.10，现版本已不支持）
- **AstrBot API**：`astrbot.api.star`（Context, Star）、`astrbot.api.event`（filter, AstrMessageEvent）、`astrbot.api`（logger, AstrBotConfig）
- **运行时依赖**：`aiohttp`（AstrBot 自带，顶层 import）。AstrBot 运行时已自带的依赖（如 `aiohttp`、`certifi`）可直接引用
- **本仓库不声明 `requirements.txt`**：其余依赖一律惰性 import（方法内 import），import 失败时优雅降级、保证插件仍能加载
- **禁止引入**：不引入与原功能无关的依赖；确需新增时先确认能否避免，避免不了就惰性 import + 降级，不要新增 `requirements.txt` 声明
- **日志库**：唯一来源是 `from astrbot.api import logger`（AstrBot 官方插件文档要求「使用 `astrbot.api` 的 logger，而不是 `logging` 模块」）。**禁止** `import logging` / `logging.getLogger(...)` / `logging.basicConfig(...)`，也禁止 `loguru` 等第三方日志库、禁止把日志库写进依赖。理由见下文「日志」

## 插件骨架

本插件**不用 `@register`**：注册信息（name/author/desc/version）由 `metadata.yaml` 提供，版本源只有它一处（见 [`changelog.md`](changelog.md)）。骨架长这样：

```python
import ...

import aiohttp

from astrbot.api.event import filter, AstrMessageEvent
from astrbot.api.star import Context, Star
from astrbot.api import logger, AstrBotConfig


# ==================== 主插件类 ====================

class BalancePlugin(Star):
    def __init__(self, context: Context, config: AstrBotConfig = None) -> None:
        super().__init__(context)
        self.config = config or {}
```

要点：

- 入口是 `Star` 子类，`__init__` 收 `Context` 与 `AstrBotConfig`。
- 命令用 `@filter.command("余额", alias={"balance"})` 注册；**不加** `@filter.permission_type`，权限判定见下文「权限控制」。
- 本插件不注册事件监听；将来若要全量消息监听，用 `@filter.event_message_type` 并标注返回类型（见下文「事件监听」）。

## 命名约定

| 元素 | 本仓库约定 |
|------|------------|
| 模块级常量 | `UPPER_SNAKE`（`NON_CHAT_HINTS`、`CHAT_KEY_HINTS`、`KEY_PREFIXES`） |
| 私有方法 | `_` 前缀 + `snake_case`（`_query_all`、`_mask_key`、`_short_error`、`_pick_chat_models`） |
| 平台 Fetcher 类 | `PascalCase` + `Fetcher` 后缀（`DeepSeekFetcher`），基类固定为 `BaseBalanceFetcher` |
| 命令 handler | **语义名直名**（`balance`、`test_model`），不加 `cmd_` 前缀——与既有代码一致，避免命令名与函数名强行耦合 |
| 类名 | `PascalCase`（`BalancePlugin`、`BalanceManager`） |
| 文件名 | `snake_case` |

## 类型与语法

- Python 3.12+ 现代联合类型写法（`dict | None`、`list[str]`、`tuple[str, str]`）；存量代码仍有 `typing.List` / `typing.Optional`，新增或重写的签名优先现代写法，但不在无关改动里批量替换
- 函数签名**必须完整类型注解**（参数 + 返回类型）；`yield` 返回结果的命令方法标注 `AsyncGenerator[...]` 返回类型——**新增或重写**的 handler 按此标注，存量 `balance` / `test_model` 的既有签名不在无关改动里回填
- 禁止 `Any` 作为类型注解（除非调用方签名强制要求）
- 禁止 `# type: ignore`（无理由的类型作弊）

## 注释规范

- **注释只写 non-obvious reason**：解释「为什么这么做」，而不是「做了什么」（代码本身应自文档化）
  - 坏：`# 设置超时时间为30秒`（代码已写 `timeout = 30`）
  - 好：`# 30 秒超时，因上游 API 的 SLA 承诺 P99 为 25 秒`
- **禁止残留 intermediate attempts**：不保留被注释掉的旧代码、TODO 但未完成的方案、调试输出
- 方法级 docstring 用中文说明用途/参数/返回（`_` 开头的私有方法用途足够明显时可省略）
- 代码分区用 `# ==================== 分区名 ====================` 分隔条

## 日志

- **日志来源唯一**：`from astrbot.api import logger`。**禁止** `import logging` / `logging.getLogger(...)`（含「SDK 缺失时退回标准库」这类降级分支），**禁止** `loguru` 等第三方库
- **为什么自建 logger 不行**：`astrbot.api.logger` 按**调用位置**路由到插件专属 logger（`astrbot.plugin.<插件名>`）。本插件单文件，直接 `from astrbot.api import logger` 就自动归属本插件；自建 `logging.getLogger("astrbot_plugin_llm_balance.xxx")` 名字对不上这条链路，插件详情页的独立日志等级与面板筛选都不生效
- 统一 `logger.info/warning/error`，**必须带 `[astrbot_plugin_llm_balance]` 前缀**
- 错误信息带 emoji 前缀（`❌`、`⚠️`）
- 精确捕获异常类型（`asyncio.TimeoutError`、`aiohttp.ClientError`），禁止空 `except: pass`（除非注释说明理由）
- 异常分类记录：参数非法（`ValueError`）与 IO 失败（`OSError` / `aiohttp.ClientError`）分开记；单请求失败不影响其它请求

## 错误处理与防御性编程

- 外部 HTTP IO 必须 try/except 并记录日志，**不允许静默吞异常**
- API 响应错误提取用 `_short_error(resp)`（取 `error.message` / `message` 前 150 字符）与 `_safe_resp_text(resp)`
- 降级链路清晰：成功结果 → 部分失败提示（`⚠️ 另有模型不可用: ...`）→ 明确报错文案
- 配置值防御式校验：`self.config.get(k, 默认值)` 读取，类型不符或缺失时回落到默认值，不抛裸异常

## 并发

- 异步方法使用 `async/await`，**禁止阻塞事件循环**
- 多密钥/多模型并发用 `asyncio.gather`；HTTP 请求全部带超时（models 探测 10s、chat 实测 20s），禁止无限等待
- 单请求失败不影响其它请求，最后统一分组汇总

## 回复消息

- 统一 `yield event.plain_result(...)`
- 默认中文 + emoji 图标风格（🟢/🔴/✅/⚠️/🔑/🧠/🎯）；输出语言（`output_language`，`auto` / `zh` / `en`）可切换英文本地化，文案统一走 `_get_template`，不在 handler 里手写双语分支
- 报告排版复用模块内模板：`_header`、`_sep`、`_item_sep`、`_section_sep`
- 密钥输出必须脱敏（`_mask_key`），安全提醒文本在帮助中固定出现

## 权限控制

- 命令**不注册** `@filter.permission_type`：权限由配置项「仅管理员可用（`admin_only`）」控制（保留原因：既要支持「所有用户可用」的默认形态，也要兼容既有群聊/私聊管理员识别语义）
- `admin_only` 为真时，命令 handler 开头统一：

  ```python
  if not self._is_admin(event):
      yield event.plain_result("🚫 只有管理员可以使用此指令。")
      return
  ```

- 新增命令同样按此模式判定，不要另写一套管理员识别逻辑

## 指令注册

```python
@filter.command("余额", alias={"balance"})
async def balance(self, event: AstrMessageEvent):
    ...

@filter.command("测试", alias={"test"})
async def test_model(self, event: AstrMessageEvent):
    ...
```

**handler 内部解析约定**（两个 handler 共用）：

1. `full_text = event.message_str.strip()`，去掉前导 `/`
2. 依次剥命令前缀（中英都支持）：`for cmd in ("余额", "balance"): if full_text.startswith(cmd): full_text = full_text[len(cmd):].strip(); break`
3. `split(maxsplit=1)` 拆出首参数与剩余参数，按子命令分派
4. 密钥串与模型名混在一起时走 `_extract_keys` / `_split_key_and_model_args` 统一解析（`key:` / `model:` 前缀可强制指定），不在各 handler 里重复实现

## 事件监听

本插件不注册事件监听。将来确实需要处理全部消息时，注解 `AsyncGenerator[MessageEventResult, None]` 返回类型：

```python
@filter.event_message_type(filter.EventMessageType.ALL)
async def on_message(
    self, event: AstrMessageEvent
) -> AsyncGenerator[MessageEventResult, None]:
    # 若不 yield，则标注 -> None
    pass
```

## 命令表格式（README 中呈现）

| 命令 | 权限 | 说明 |
|------|------|------|
| `/余额`（别名 `/balance`） | 全部 | 显示帮助 |
| `/余额 当前` | 全部 | 查询当前会话使用模型的余额 |
| `/测试 <参数>` | 全部 | 测试模型可用性 |

权限列如实标注；默认「全部」，开启「仅管理员可用（`admin_only`）」后写「管理员」。

## 配置读取模式

- 直接 `self.config.get(k, 默认值)` 读取；本插件**没有** `DEFAULT_SETTINGS` 合并表，不要在新增代码里引入第二套读取机制
- 多值/结构化配置（如「API 连接缩写映射（`platform_names`）」的 `地址=缩写1,缩写2`）解析失败时按空处理并 `logger.warning`，不中断命令
