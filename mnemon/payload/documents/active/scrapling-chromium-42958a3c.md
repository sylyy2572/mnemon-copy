---
id: "42958a3c-e5bd-446e-a00a-2dcf2095c08a"
title: "Scrapling 磁盘占用审计与冗余 Chromium 安全删除（实测）"
description: "Scrapling 占用 1.5G 的构成（venv/patchright/playwright 双套 Chromium）、识别运行时真正使用的构建、改名验证后删除冗余构建释放 572MB 的流程，以及 browser_network_requests 抓后端 API 的实战验证。"
status: "active"
created_at: "2026-11-29T15:46:25.268Z"
updated_at: "2026-11-29T15:46:25.268Z"
content_hash: "26239e787aeba381f02210f4463542764ac1c41a5dcbaa8e4e681de57a9da306"
source_paths:
  - "scrapling-lab/demo_spider.py"
  - "scrapling-lab/books.csv"
session_ids:
  - "mnemon-review-v1-88bb9168-220c-41bf-9eed-f59db6510c9b"
memory_body_ids:
  []
---

# Scrapling 磁盘占用审计与冗余 Chromium 安全删除（实测）

> 前序文档：`6b9e8dcd-4f4e-4874-8f88-d8926b42de75`（接入方式与两条路径）、`fb5b5522-3b44-4850-b0c0-9ea7ec930e43`（disable_resources 提速）。本篇只记录那两份之后新增的磁盘审计结论与删除流程。

## 一、占用构成（macOS，实测）

| 项目 | 路径 | 大小 |
|---|---|---|
| venv | `~/.venv/scrapling` | 387 MB（清 `__pycache__` 后 360–365 MB） |
| 浏览器缓存 | `~/Library/Caches/ms-playwright` | 1125 MB |
| 演示脚本/数据 | 项目目录 | <1 MB |
| MCP 连接配置 | `~/.dsh/storages/mcp_connector.json` | 约 600 KB（含全部连接，非 Scrapling 独占） |

venv 内约 297 MB 是浏览器库：`playwright` 161 MB + `patchright` 136 MB。

浏览器缓存里是**两套 Chromium**（各含完整版与 headless shell）：

| 目录 | 大小 | 来源 |
|---|---|---|
| `chromium-1248` / `chromium_headless_shell-1248` | 366 + 203 MB | patchright 安装 —— Scrapling 实际使用 |
| `chromium-1255` / `chromium_headless_shell-1255` | 377 + 206 MB | `scrapling install` 内部调用 `python -m playwright install chromium` 时附带安装 |
| `ffmpeg-1013` | 2.9 MB | 媒体辅助 |

## 二、如何确定运行时只用 1248

1. 依赖层面：`scrapling[fetchers]` 同时声明 `playwright>=1.62` 与 `patchright>=1.62.1`；`patchright` 自身**不**依赖 playwright。Scrapling 的隐身引擎（`_stealth.py`）导入 patchright。
2. 执行路径层面（决定性证据）：
   ```bash
   ~/.venv/scrapling/bin/python -c "import patchright,playwright;..."  # 打印各自 executable_path
   ```
   结果 patchright → `chromium-1248/...`，playwright → `chromium-1255/...`。
3. 行为验证：把 1255 两套目录临时改名，再分别跑有头与无头抓取，均 200 正常（如 `quotes.toscrape.com/js/` 拿到 10 条），全部成功后才正式删除。

**通用做法**：任何"两份浏览器/运行时并存"的场景，先按可执行路径定位，再改名试跑而非直接删，确认后再落盘删除。

## 三、删除流程与收益

```bash
mv ~/Library/Caches/ms-playwright/chromium-1255{,.bak}
mv ~/Library/Caches/ms-playwright/chromium_headless_shell-1255{,.bak}
# 有头 + 无头各验一次，通过后：
rm -rf ~/Library/Caches/ms-playwright/*-1255
```

收益：浏览器缓存 1.1 GB → 572 MB，释放 572 MB。清理 pip 下载缓存（119 MB）与 venv 内 225 个 `__pycache__` 后再省约 120 MB。整体 1512 MB → 约 1069 MB（venv 365 + 浏览器 572 + 数据 0.1 MB）。

保留建议：`chromium-1248`（完整）与 `chromium_headless_shell-1248`（无头专用）都保留；删 headless shell 会让 `headless=True` 回退到完整版，牺牲速度。

## 四、实战验证（能力边界）

- 整站 Spider：`books.toscrape.com` 50 页 / 1000 条 / 8 并发 / 约 40 秒 / 0 error 0 warning；价格区间 £10.00–£59.99、五种评分齐全、缺货 0，字段 `title,price,rating,in_stock,url`。`crawldir` 支持断点续爬。
- 后端 API 探测（MCP 路径独有能力）：`browser_open(record_requests=True)` → `browser_fetch` → `browser_network_requests` 列出 XHR；在 `httpbin.org` 上抓到页面加载时对 `/spec.json` 的 fetch，再用 `browser_network_request(part="response_body")` 取回完整 OpenAPI 规范。等于"打开页面看它调了哪个接口"，免去盲猜接口与参数。
- 注意：静态站点（如 quotes.toscrape.com 首页）没有 XHR，`requests` 返回空数组，演示需选真有后端调用的站点。
- 会话型工具首次调用仍可能冷启动超时，重试即成功（见 `fb5b5522` 文档）。

## 五、卸载层级（三档，按需）

1. 只撤工具：`mcp_connector_disconnect {"key":"custom-scrapling"}`，venv 与浏览器保留。
2. 彻底删除：上述 disconnect + `rm -rf ~/.venv/scrapling` + `rm -rf ~/Library/Caches/ms-playwright`（删前确认无其他程序使用该缓存）。
3. 连插件一起删：插件面板卸载 `dsh-mcp-connector`，再清 `~/.dsh/storages/mcp_connector.json` 与 `mcp_connector_grants_v1`（会一并清掉其他连接记录，慎用）。`modsearch` 为独立 bundle，不依赖连接器插件。
