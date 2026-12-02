# 最终检查清单

> 本文件是 [`../AGENTS.md`](../AGENTS.md) 的细则页：三档检查清单——每次改动完成时、提交前、按需（改动涉及该区域时）。
> 不在自动注入范围内，需要时用 `read` 打开。

---

## 每次改动完成时（写完代码就查）

- [ ] 架构：仍是单文件，新方法 / 新 Fetcher 放进既有分区，分区顺序未变，未新建 `views/`、`pages/`、`.astrbot-plugin/` 等目录（见 [`structure.md`](structure.md)）
- [ ] 命名：模块常量 `UPPER_SNAKE`、私有方法 `_` 前缀、Fetcher 类 `XxxFetcher`、命令 handler 语义名（`balance` / `test_model`）
- [ ] 注释：只写 non-obvious reason，无残留中间状态、无被注释掉的旧代码（见 [`code.md`](code.md)）
- [ ] 日志：来源只有 `astrbot.api` 的 logger（无 `import logging` / `logging.getLogger` / 第三方日志库），带 `[astrbot_plugin_llm_balance]` 前缀，异常分类记录，无空 catch
- [ ] 权限：命令按「仅管理员可用（`admin_only`）」+ `_is_admin` 判定，不新增 `@filter.permission_type`
- [ ] 配置：新增配置项已按扁平 `{key: {...}}` 写进 `_conf_schema.json`，代码与 README 配置表同步，文档按「中文名（`key`）」引用
- [ ] 持久化：没有把用户数据写进插件自身目录（本插件当前无数据落盘，确需落盘时用插件数据目录）
- [ ] README：涉及用户可见变更时已同步，且面向用户书写
- [ ] 本地测试：`python3 -m py_compile main.py` 通过
- [ ] 部署：代码类改动已按 [`deploy.md`](deploy.md) 同步、热重载，日志无 `error` / `traceback`

## 提交前（只在 commit 前查一次，不提交就不用过）

- [ ] CHANGELOG：`[Unreleased]` 已同步且**只写相对上一版的变化**，同一变化合并为一条，条目面向用户，保留他人既有记录
- [ ] 提交信息：Conventional Commits + 内容标准——type 按「使用者得到什么」选、scope 一个模块词或无、subject ≤ 28 汉字只讲一件事、正文只在 diff 看不出来时才写、空话已删（见 [`commit.md`](commit.md)）
- [ ] 提交粒度：一个提交只做一件事，文档与代码同提交，无半成品 / 中间态
- [ ] 版本号：本次提交未改 `metadata.yaml` 的 `version`（发版时才递增）
- [ ] 提交前展示：已给出文件清单、`git diff --stat`、2–3 个候选标题，并取得本轮明确确认
- [ ] 推送：未在本轮取得 push 授权不得推送，commit 后即停手汇报

## 按需检查（只在改动涉及该区域时）

- [ ] 改了 `metadata.yaml` → `category` 是推荐分类 ID、`tags` 全量且一标签一概念、`repo` 合规；用了新版能力已写 `astrbot_version` 下限；README 头部只列重点（见 [`metadata.md`](metadata.md)）
- [ ] 改了 README → 头部首行 `<img src="logo.png" alt="插件名" width="160" />`（中英两版都有、`alt` 已填）；配置 > 4 项时按类别分组、单类 ≥ 4 项折叠；未写分步安装、无许可证章节；中文版先行再同步英文版（见 [`readme.md`](readme.md)）
- [ ] 改了 CHANGELOG 折叠 → `[Unreleased]` 与最近 3 段展开，第 4 段起各自 `<details>`，带 `⚠️ 破坏性变更` 的永不折叠（见 [`changelog-format.md`](changelog-format.md)）
- [ ] 发版 → 只改 `metadata.yaml` 的 `version`（与 CHANGELOG 版本段、tag 一致），辅助位置版本字样同步；`[Unreleased]` 已落成新版本段
- [ ] 加了视图 → 只走 `views/<name>/index.html` + bridge、脚本外部 `type="module"`、有兜底报错、上传限了大小（见 [`views.md`](views.md)）
- [ ] 改了部署相关（路径、容器名、端口）→ 同步更新 [`deploy.md`](deploy.md)，别让两处说法打架
- [ ] 首次进入项目 → 项目特定内容已回填，无残留占位
