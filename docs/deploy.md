# 部署与热重载

> 本文件是 [`../AGENTS.md`](../AGENTS.md) 的细则页：源码 → 容器挂载目录的同步方式、插件热重载与日志确认。
> 不在自动注入范围内，需要时用 `read` 打开。

---

## 路径

- **SRC（开发目录）**：`/vol1/@appdata/deepseek.harness/home/astrbot_plugin/astrbot_plugin_llm_balance`
- **DST（运行时挂载目录）**：`/vol1/1000/Docker/AstrBot/data/plugins/astrbot_plugin_llm_balance`，容器 `astrbot` 内为 `/AstrBot/data/plugins/astrbot_plugin_llm_balance`

## 同步

```bash
rsync -a --delete --exclude=.git --exclude=.notes --exclude='__pycache__' --exclude='*.pyc' SRC/ DST/
diff -rq --exclude=.git --exclude=__pycache__ --exclude=.notes SRC DST
```

`diff -rq` 必须无输出（无差异）。

- **宿主侧无写权限时**（如沙箱只允许写工作区）：改用容器内进程写入的方式同步，即环境里的 `astrbot-plugin-hot-reloading-exec` 流程（经 `docker exec` 在容器内写挂载目录），不要因为写不进去就跳过部署
- **纯文档改动**（README / CHANGELOG / AGENTS / docs）只需同步，**不需要**热重载
- `.notes/`、`__pycache__`、`.locks/` 一类本地文件不同步；`.git` 不同步

## 热重载

1. 容器内用 `/AstrBot/data/cmd_config.json`（`encoding="utf-8-sig"`）里的 `dashboard.username` + `dashboard.jwt_secret` 签发 HS256 JWT（`exp` 7 天）：

   ```bash
   docker exec astrbot python3 -c "<签发脚本，输出 token>"
   ```

2. 调重载接口，期望返回 `{"status":"ok","message":"重载成功。"}`：

   ```bash
   curl -X POST http://127.0.0.1:6185/api/v1/plugins/astrbot_plugin_llm_balance/reload \
     -H "Authorization: Bearer $TOKEN"
   ```

3. 查日志确认加载成功、无异常（日志含 ANSI 色码时先清洗）：

   ```bash
   docker logs astrbot --since 20s 2>&1 | sed 's/\x1b\[[0-9;]*m//g'
   ```

   应看到 `Loading plugin astrbot_plugin_llm_balance`，且没有 `error` / `traceback`。

## 顺序

改代码 → `python3 -m py_compile main.py` → 同步 → 热重载 → 查日志 →（需要时）跑一次真实命令验证回复文案。任何一步失败都不要继续下一步。
