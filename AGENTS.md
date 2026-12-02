# AGENTS.md — astrbot_plugin_llm_balance 工作说明书

> 本文件是任何 AI 编码代理（agent）进入 **astrbot_plugin_llm_balance** 仓库时的**必读入口**：项目身份、必须遵守的硬规则、细则索引。规范正文按主题外置在 `docs/`，**动手前按索引读对应页**（不在自动注入范围内，`read` 打开）。
> 适用项目：`astrbot_plugin_llm_balance`（AstrBot 插件，Python 单文件）。插件做两件事：多平台大模型余额查询（`/余额`）与 OpenAI 兼容端点的模型可用性测试（`/测试`）。
>
> **模板版本**：v0.3.2（2026-12-03） —— 本行标记本文件对应的 `astrbot-plugin` 模板版本。回填项目内容时**不要改动本行**；只有从上游合并到新版本时才把它更新为合并到的版本。
> **来源**：本文件是 [agent-templates](https://github.com/XTsat/agent-templates) 的 `templates/astrbot-plugin/AGENTS.md` 副本，按本仓库实际情况本地化，最新版见该仓库 `main` 分支。
> 用户说「更新 AGENTS」时：拉取来源模板最新版 → 跑上游 `tools/sync-check.sh <本项目路径>` 拿缺失清单（版本号一致 ≠ 正文齐全，核对同目录 `check-anchors.txt`）→ 与本地逐节比对（**含 `docs/` 各细则页**）→ 合并（保留本项目已回填的插件名、命令名、目录结构与项目特有约定）→ 展示 diff 与改动清单，等用户确认后落盘，并把头部「模板版本」改为合并到的版本。**`docs/` 必须整个带走**——缺页 = 那一类规则静默失效。**禁止整文件覆盖**。

---

## 1. 项目概览

AstrBot 插件是 `Star` 子类 + 装饰器（指令、过滤器）：本插件由 `main.py` 一个 `BalancePlugin(Star)` 承载全部后端逻辑，用 `@filter.command` 注册 `/余额`（别名 `/balance`）与 `/测试`（别名 `/test`）两条命令，不注册事件监听。核心文件清单与目录树见 [`docs/structure.md`](docs/structure.md)。

## 2. 目录结构与架构

**单文件风格固定**（`main.py` 约 2070 行，已超过上游「单文件 < 1500 行」的建议阈值，仍不拆分）：文件内用 `# ==================== 分区名 ====================` 分隔条分层，分区顺序与新增方法的落点见 [`docs/structure.md`](docs/structure.md)。本插件没有 `views/`、没有 `.astrbot-plugin/`、没有 `plugin_data/`、不声明 `requirements.txt`。

## 3. 技术栈与依赖

Python **3.12+**（AstrBot ≥ v4.14.7 的运行要求，部署环境实测 3.12.16）；`aiohttp` 由 AstrBot 自带、顶层 import 即可，其余依赖非必要不引入。本仓库**不声明 `requirements.txt`**——若确需第三方依赖，惰性 import 并在失败时优雅降级。禁止把日志库写进依赖。细则见 [`docs/code.md`](docs/code.md)。

## 4. 核心代码规范

硬规则（不可让步，细则见 [`docs/code.md`](docs/code.md)）：

- **日志唯一来源** `from astrbot.api import logger`：禁止 `import logging` / `logging.getLogger(...)`（含「SDK 缺失时退回标准库」这类降级分支），禁止 `loguru` 等第三方日志库；日志必须带 `[astrbot_plugin_llm_balance]` 前缀。
- **类型**：函数签名全量注解；禁止 `Any`；禁止 `# type: ignore`。
- **并发**：禁止阻塞事件循环；多密钥/多模型用 `asyncio.gather`，HTTP 请求一律带超时。
- **错误**：外部 IO 必须 try/except 并记录日志；禁止静默吞异常、禁止空 `except: pass`。
- **本项目三处刻意偏离上游模板**（合并时保留，不要按模板改回去）：
  - **不用 `@register`**：插件注册信息由 `metadata.yaml` 提供，版本源只有 `metadata.yaml` 的 `version` 一处。
  - **命令 handler 用语义名直名**（`balance` / `test_model`），不加 `cmd_` 前缀。
  - **权限不用 `@filter.permission_type`**：命令默认全员可用，由配置项「仅管理员可用（`admin_only`）」+ handler 开头的 `_is_admin(event)` 判定（见 [`docs/code.md`](docs/code.md) 的「权限控制」）。

命名、类型细节、注释、错误处理与降级、并发写法、回复消息、权限、指令注册示例、配置读取模式：见 [`docs/code.md`](docs/code.md)；PR 描述另见 [`docs/notes.md`](docs/notes.md)。

## 5. 配置与数据文件

- `metadata.yaml` 的字段、`category` 市场分类、改动后的同步动作：见 [`docs/metadata.md`](docs/metadata.md)。
- `_conf_schema.json` 的字段格式、分组与折叠、默认值：见 [`docs/config.md`](docs/config.md)。
- **schema 是扁平字典**：顶层 key 即配置项 key，禁止 `fields`/`schemaVersion` 之类自造外壳——套错外壳 = 一个配置项都不生成，也不报错。本插件当前 10 个配置项全部是顶层扁平项，暂无 `object` 分组。
- **本插件无用户数据落盘**，不新增数据文件；将来确有需要时按 [`docs/config.md`](docs/config.md) 落 `astrbot/data/plugin_data/astrbot_plugin_llm_balance/`，禁止写进插件自身目录。
- 新增或修改配置项必须**三处同步**：`_conf_schema.json` + 代码读取 + README 配置表。
- 依赖新版才有的字段或能力时，必须在 `metadata.yaml` 的 `astrbot_version` 写下限——旧版对未知字段**静默忽略**，填了不生效且不报错。

## 6. 指令注册与命令清单

指令注册示例、README 命令表格式见 [`docs/code.md`](docs/code.md)。硬约束：命令 handler 开头统一做权限检查（`admin_only` 开启时拒绝非管理员），权限表在 README 里如实标注。

| 命令 | 权限 | 说明 |
|---|---|---|
| `/余额`（别名 `/balance`） | 全部 | 余额查询入口；空参数显示帮助 |
| `/余额 当前` / `/余额 所有` | 全部 | 当前会话模型的余额 / 所有已配置 provider 的余额 |
| `/余额 <平台简写 \| API网址> <key1> [key2]...` | 全部 | 指定平台或端点，可批量传密钥 |
| `/余额 <连接信息JSON>` | 全部 | 直接粘贴 NewAPI 连接信息 |
| `/测试`（别名 `/test`） | 全部 | 模型可用性测试入口；空参数显示帮助 |
| `/测试 <平台简写 \| API网址> <key1> [key2]... [模型名]` | 全部 | 自动模式或指定模型模式 |
| `/测试 <连接信息JSON> [模型名]` | 全部 | 粘贴连接信息直接实测 |

## 7. 文档维护规范（强制）

**未同步 `README.md` 与 `CHANGELOG.md` = 任务未完成。** 细则按主题外置，动手前读对应页：

| 你要做的事 | 先读 |
|---|---|
| 写 / 改 `CHANGELOG.md`（流程、写作视角、版本号时机） | [`docs/changelog.md`](docs/changelog.md) |
| CHANGELOG 分组格式、加粗、破坏性标记、老版本折叠 | [`docs/changelog-format.md`](docs/changelog-format.md) |
| 写 / 改 `README.md`（写作视角、表头与四大板块、双语） | [`docs/readme.md`](docs/readme.md) |
| 写 / 改 `metadata.yaml`（`category` 分类等） | [`docs/metadata.md`](docs/metadata.md) |
| 写 / 改 `_conf_schema.json`（字段、分组折叠） | [`docs/config.md`](docs/config.md) |
| 写 / 改 `views/`（bridge、沙箱、配色、i18n） | [`docs/views.md`](docs/views.md) |
| 写代码（命名、日志、并发、指令、配置读取） | [`docs/code.md`](docs/code.md) |
| 定目录结构、分层、新文件放哪 | [`docs/structure.md`](docs/structure.md) |
| 写 PR 描述 | [`docs/notes.md`](docs/notes.md) |
| 提交信息（type / scope / subject / 正文 / 粒度）、版本号与验证 | [`docs/commit.md`](docs/commit.md) |
| 部署同步与热重载（源码 → 容器挂载目录 → 重载 → 查日志） | [`docs/deploy.md`](docs/deploy.md) |
| 收尾自查（每次改动 / 提交前 / 按需） | [`docs/checklist.md`](docs/checklist.md) |

**多会话并行**：改 `CHANGELOG.md` / `README.md` 这类共享文件前必须先读取当前内容，只做定位式追加，**严禁整文件覆盖**（会盖掉他人条目）。完整协议见 [`docs/changelog.md`](docs/changelog.md) 的「多会话并行开发」节——**该文件缺失时本句只是残缺提醒，协议本身失效**（上表任一文件缺失同理，`docs/` 须整个带走）。

## 8. 提交与发布流程

- **提交前必须先向用户展示**：待提交文件清单 + `git diff --stat` + **2–3 个候选提交标题**（注明侧重并标出推荐项），用户选定后才 commit。
- **只有用户明确要求时才 commit**；**禁止自动推送**：commit 后停手汇报，不得顺势 push；推送须复述用户本轮原话、展示待推提交（hash + 标题）与目标分支/tag，取得本轮确认后才推；授权一次性，不延续（确认 commit ≠ 授权 push）。
- **版本号只在准备发布时递增**：日常提交不碰 `metadata.yaml` 的 `version`；一次发版汇总多个提交后才确认版本号（SemVer 档位见 [`docs/commit.md`](docs/commit.md)），并把 CHANGELOG 新版本段、tag 同步成同一版本号。
- **提交前验证** `python3 -m py_compile main.py`；代码类改动还要按 [`docs/deploy.md`](docs/deploy.md) 同步部署并热重载、查日志无 error。
- 提交信息的内容标准（各 type 用法、scope、subject 长度、正文与 footer、提交粒度、正反例）见 [`docs/commit.md`](docs/commit.md)。

## 9. 最终检查清单

三档清单（每次改动完成时 / 提交前 / 按需）见 [`docs/checklist.md`](docs/checklist.md)。每次收尾至少自查三条：日志来源只有 `astrbot.api`、README 与 CHANGELOG 已同步、`python3 -m py_compile main.py` 通过。
