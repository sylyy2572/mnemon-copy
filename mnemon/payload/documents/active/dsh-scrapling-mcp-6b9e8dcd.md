---
id: "6b9e8dcd-4f4e-4874-8f88-d8926b42de75"
title: "在 DSH 中接入 Scrapling：MCP 路径与脚本路径（实测结论）"
description: "Scrapling 接入 DSH 的两条路径（MCP 工具 vs bash 脚本）、实测踩坑（patchright chromium、schema token 开销）、JS 渲染页面抓取与 Spider 抓全站的验证结果。"
status: "active"
created_at: "2026-11-27T14:20:44.739Z"
updated_at: "2026-11-27T14:20:44.739Z"
content_hash: "539ffc9bfa7782b8438d8fc93dd6fcffe6f7d11234a50d4000dfe873857d9d79"
source_paths:
  - "scrapling-demo/spider_demo.py"
  - "scrapling-demo/quotes.csv"
session_ids:
  - "mnemon-review-v1-aed7c94d-732b-46e7-8fdf-8ac21ee75201"
memory_body_ids:
  []
---

# 在 DSH 中接入 Scrapling：MCP 路径与脚本路径（实测结论）

## 背景

用户希望 DSH 具备“真浏览器”抓取能力（JS 渲染、反爬、交互式操作、读 XHR）。DSH 已内置 MCP 客户端与 MCP 管理器（`@deepseek-ai/dsh-mcp-manager`，Web/Desktop bundle 中有 `mcp-manager` 行），因此不需要自写插件，只有两条接入路径。以下配置与输出均为本地真实运行结果，非照抄文档。

## 路径 A：注册为 MCP server（对话内直接调用）

1. 固定位置 venv（不要放 `/tmp`，重启即失）：

```bash
python3 -m venv ~/.venv/scrapling
~/.venv/scrapling/bin/pip install "scrapling[ai]"
~/.venv/scrapling/bin/scrapling install
~/.venv/scrapling/bin/patchright install chromium   # 必须补这一步
```

实测坑：只跑 `scrapling install` 后调用 `browser_fetch_once` 报
`BrowserType.launch_persistent_context: Executable doesn't exist at .../ms-playwright/chromium-1248/...`；
补 `patchright install chromium`（约 99 MiB，落地 `chromium_headless_shell-1248`）后才通。纯 HTTP（`make_request`）不受影响，仅浏览器类工具需要。

2. 注册 server——可直接改当前 profile 的补丁文件 `~/.dsh/profiles/desktop/cordis.patch.yml` 追加：

```yaml
- id: mcp
  config:
    servers:
      scrapling:
        transport: stdio
        command: /Users/lyysoniubi/.venv/scrapling/bin/scrapling-mcp
        toolCallTimeoutMs: 180000   # 浏览器冷启动 + Cloudflare 挑战，60s 常不够
```

或在 设置 → Plugins → mcp 中添加（namespace 同为 `mcp`）。

3. 重启 DSH 后出现 17 个 `mcp__scrapling__*` 工具：
`browser_open / browser_fetch_once / browser_fetch / browser_actions / browser_extract / browser_screenshot / browser_observe / browser_evaluate / browser_network_requests / browser_network_request / make_request / session_make_request / open_request_session / browser_save_state / browser_load_state / list_sessions / close_session`

**隐性成本（实测）**：`tools/list` 载荷 49,757 字符 ≈ 16,585 token，每轮对话常驻。

## 路径 B：bash 跑 Python 脚本（不接 MCP）

改 `scrapling-demo/*.py`，用 `~/.venv/scrapling/bin/python xxx.py` 执行。
优点：零常驻 token、逻辑可复用/进 git/可定时；缺点：每改一次逻辑都要过一轮对话，无法边看页面边调。两条路径可并存。

**取舍**：探索性、抗反爬、需交互调试走 A；固定周期流程走 B + DSH 定时任务。

## 相对 web_fetch / web_search 的增量

支持：JS 渲染后取内容、Cloudflare Turnstile（`solve_cloudflare=True`）、TLS/HTTP3 指纹伪装、链式 `browser_actions`（点击/填表/翻页/滚动）、真截图回传、录制 XHR/API、`browser_evaluate` 执行 JS、登录态 save/load state、代理轮换、内置约 3500 条广告/追踪域名拦截。
一句话：`web_fetch` 只拿“服务器返回的 HTML”，Scrapling 拿“浏览器看到的页面”和“页面背后的 API”。

## 验证记录

- 目标 `https://quotes.toscrape.com/js/`：`web_fetch` 只得到导航（0 条名言）；`browser_fetch_once` 以 CSS `.quote .text`、`extraction_type=text` 返回 10 条文本，status 200。
- 注意：quotes.toscrape 属“服务端也返回数据、被 JS 覆盖”的站点，故 `make_request` 同样能取到；真正体现差异的是服务端完全不返数据的站点。
- 全站 Spider 示例：`scrapling-demo/spider_demo.py`（`Spider` 子类，`concurrent_requests=5`，`robots_txt_obey=True`，`.next a` 翻页）。
  实跑：10 页 / 100 条，`INFO: Saved 100 items to scrapling-demo/quotes.csv`，产物 `scrapling-demo/quotes.csv`（101 行含表头，列 `text,author,tags`）。断点续爬目录 `crawl_state/` 自动生成。

## 实操要点

1. venv 放 `~/.venv/scrapling`，不放 `/tmp`。
2. `scrapling install` 后必补 `patchright install chromium`。
3. `toolCallTimeoutMs` ≥ 180000。
4. 改 `cordis.patch.yml` 中该行会热重载 MCP 实例，无需重启 DSH，但重建期间工具短暂消失。
