---
id: "fb5b5522-3b44-4850-b0c0-9ea7ec930e43"
title: "Scrapling 浏览器抓取慢的根因与解法：disable_resources（78s→2s）"
description: "Scrapling MCP 浏览器工具 78 秒超时的根因是加载外部资源，加 disable_resources:true 后降到 1–2.4 秒；含 browser_open 设参限制、冷启动重试、启动超时参数位置与连接器注册/撤销方式等实测结论。"
status: "active"
created_at: "2026-11-29T15:34:20.712Z"
updated_at: "2026-11-29T15:34:20.712Z"
content_hash: "dc1327393a3869c7f454f4fbc468f2bb0fa6b3967545f88e3ea0b8e25b3a3841"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-ba189fb1-7988-4418-a7dc-0fce997a3ec8"
memory_body_ids:
  []
---

# Scrapling 浏览器抓取慢：根因与解法（实测）

> 接续文档 `6b9e8dcd-4f4e-4874-8f88-d8926b42de75`（Scrapling 接入 DSH：MCP 路径与脚本路径）。那份文档给出的是安装与两条路径的取舍，以及"把 `toolCallTimeoutMs` 调到 180000"的经验建议；本篇是后续实测得出的**更好的解法**，可替代单纯调大超时。

## 现象

通过 MCP 调 `browser_fetch_once` 访问 `https://quotes.toscrape.com/js/` 直接返回 `Error: Request timed out`。直接跑 Python 脚本时日志显示：

```
WARNING: Attempt 2 failed: Page.goto: Timeout 30000ms exceeded
Call log: - navigating to "https://quotes.toscrape.com/js/", waiting until "load"
... INFO: Fetched (200) ...
real 1m18.7s
```

即：服务本身没问题，`load` 事件等 30s 超时、重试一次后才成功，整轮约 **78 秒**，超过 DSH 工具侧约 60 秒的调用超时，于是 MCP 路径表现为"失败"，实际是"太慢"。

**排查要点**：MCP 报 `Request timed out` 时不要直接归因于配置或浏览器缺失。先用独立脚本走同一 MCP server（stdio 握手 `initialize` 0.58s、`tools/list` 17 个工具均正常），量出真实耗时，区分"不可用"与"慢"。

## 根因

页面在等待 `load` 时要拉外部图片、字体、样式表，而抓文本完全不需要这些资源。

## 解法：`disable_resources: true`

在抓取参数里加上 `disable_resources: true`（Scrapling 内置约 3500 条广告/追踪域名拦截，同属资源裁剪思路）：

| 场景 | 默认 | 加 disable_resources |
|---|---|---|
| 静态页 quotes.toscrape.com | 78.3s（超时） | 2.0s |
| JS 渲染页 /js/ | 78.2s（超时） | 2.4s |
| example.com | 1.7s（直接 Python） | 1.2s |

提速约 30 倍，抽取结果条数不变（JS 页 11 条、静态页 10 条）。

**用法约定**：凡是用浏览器抓文字，参数就带 `disable_resources: true`；只有需要看图片 / 验证样式（截图、视觉核对）时才关掉它。

## 两个仍存在的限制

1. **`browser_fetch`（会话内抓取）不接受 `disable_resources`** —— 该参数只在 `browser_open` 打开会话时设定，会话内调用仍会走完整资源加载而超时。要在会话里快，需要在 `browser_open` 阶段就把资源裁剪设好。
2. **会话冷启动仍可能首次超时** —— 同一会话首次调用要等浏览器进程拉起；预热后**重试即成功**（实测首次超时、重试返回完整 10 条）。这属于 Scrapling 参数设计限制，不是配置错误。

## 相关实现位置（排查时看过，非必改）

- DSH 侧 `mcp-manager` 的 stdio 启动超时：`lib/index.js:161`（`startupTimeoutMs`，默认 `DEFAULT_STARTUP_TIMEOUT_MS`）、`:953-961`（超时文案"MCP Server 启动与工具同步超过 {seconds} 秒"）。
- stdio 命令包装（启用启动守卫时用 `process.execPath` + `stdio-startup-guard.js` 包一层）：`lib/mcp-provision` 附近 `provision` 构造配置处（`transport/command/args/env/cwd/failOnStartupError`），入口 `lib/index.js:909/943/951/959`。
- 连接记录 schema（`transport` 枚举、`serverName`、`cwd`、`injectionMode: always|session` 等）：`lib/schema.js:122`（`connectionRecordSchema`）。
- 本机安装位置：`/Users/lyysoniubi/.venv/scrapling`（387M，Python 3.13），入口 `~/.venv/scrapling/bin/scrapling-mcp`。
- 本次改用连接器方式注册（connector `custom-scrapling`，manual/none/stdio，全局、始终注入），`cordis.patch.yml` 未改动；撤销即 `mcp_connector_disconnect {"key":"custom-scrapling"}` + `rm -rf ~/.venv/scrapling`。

## 清理惯例

探测用的临时 venv（`/tmp/scrapling-demo-venv`，386M）与探针脚本用后即删；venv 只保留在 `~/.venv/scrapling` 这类持久位置。
