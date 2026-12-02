# 目录结构与架构

> 本文件是 [`../AGENTS.md`](../AGENTS.md) 的细则页：核心文件清单、标准目录树、架构风格与各层职责。
> 不在自动注入范围内，需要时用 `read` 打开。

---

## 核心文件清单

| 文件 | 必选 | 职责 |
|------|------|------|
| `main.py` | ✅ | 插件主体，全部后端逻辑（单文件风格，约 2070 行） |
| `metadata.yaml` | ✅ | 插件元数据（字段规则见 [`metadata.md`](metadata.md)） |
| `_conf_schema.json` | ✅ | WebUI 配置 Schema（见 [`config.md`](config.md)） |
| `README.md` | ✅ | 中文文档（权威源，双语对的源侧） |
| `README_en.md` | ✅ | 英文文档（跟随中文版单向同步） |
| `CHANGELOG.md` | ✅ | 变更日志（格式见 [`changelog-format.md`](changelog-format.md)） |
| `AGENTS.md` | ✅ | 工作说明书入口 |
| `docs/` | ✅ | 本说明书各细则页（缺页 = 那一类规则静默失效） |
| `LICENSE` | ✅ | 许可证（本仓库已有，沿用现有许可证；**不擅自新增或更换**） |
| `logo.png` | ✅ | 插件图标（1:1，推荐 256×256） |
| `requirements.txt` | 无 | 本仓库不声明运行时依赖（`aiohttp` 等由 AstrBot 自带） |
| `views/` | 无 | 本插件不做 WebUI 可视化视图 |
| `.astrbot-plugin/` | 无 | 本插件不使用 i18n 目录，输出语言在插件内切换 |

## 项目结构

插件以目录形式存放于 AstrBot 的 `data/plugins/` 目录下，目录名即插件名（AstrBot 4.x；`addons/` 是 3.x 旧路径，已废弃）：

```
astrbot_plugin_llm_balance/
├── main.py             # 全部后端逻辑（单文件）
├── metadata.yaml       # 插件元数据（注册信息 + 唯一版本源）
├── _conf_schema.json   # WebUI 配置 Schema
├── CHANGELOG.md        # 变更日志（分组式）
├── README.md           # 中文文档（权威源）
├── README_en.md        # 英文文档（跟随中文）
├── AGENTS.md           # 工作说明书入口
├── docs/               # 工作说明书细则页
├── LICENSE
└── logo.png
```

## 架构倾向

**单文件风格，全程固定**：

- 全部后端逻辑在 `main.py`，用 `# ==================== 分区名 ====================` 分隔条组织，分区顺序固定：

  1. 模块常量（`NON_CHAT_HINTS` / `CHAT_KEY_HINTS` / `KEY_PREFIXES` / 密钥与模型名相关正则）
  2. 数据模型（`BalanceResult` / `ModelTestResult`）
  3. Fetcher 基类（`BaseBalanceFetcher(ABC)`）与各平台 Fetcher（`GenericFetcher`（未适配平台的通用探测）/ `DeepSeekFetcher` / `SiliconCloudFetcher` / `MoonshotFetcher` / `ChatAnywhereFetcher` / `OpenAIFetcher` / `NewApiFetcher`）
  4. 余额查询管理器（`BalanceManager`）
  5. 主插件类（`BalancePlugin(Star)`）：配置解析与工具方法 → 参数解析 → 余额查询实现（`_query_*`）→ 命令 handler（`balance` / `test_model`）→ 模型测试 → 文案与生命周期

- 新增平台 → 新增一个 `XxxFetcher(BaseBalanceFetcher)` 子类并登记到第 3 区，命令层不动
- 新增方法按职责放入对应分区，保持分区顺序稳定
- 单文件风格一旦确定即贯穿整个生命周期，不中途改为分层多文件；也不要新增 `pages/`、`views/`、`.astrbot-plugin/` 等本插件未使用的目录。**行数不作为拆分理由**：上游「单文件 < 1500 行」只是新项目选型建议，本插件已超阈值仍保持单文件
- 本插件**不做** WebUI 可视化视图：配置项都适合放进 `_conf_schema.json`，查询结果走聊天回复。将来若确实需要视图（复杂表单、状态面板、SSE 等），按 [`views.md`](views.md) 实现，不要另起一套或退回 `pages/`

## 依赖方向

单文件项目无跨模块依赖可约束；由此推出的硬约束是**分区之间只允许自上而下引用**：命令层可以调 Fetcher / Manager，Fetcher 与 Manager 不反向依赖 `BalancePlugin` 的实例状态。新增跨分区调用前先确认方向没反过来。
