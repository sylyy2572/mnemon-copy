---
id: "bcfc1b05-fee2-4b26-9f30-6943d42d3b56"
title: "Scrapling MCP 空壳故障修复实录：venv 被删导致 installed=True 但 0 个工具"
description: "Scrapling MCP 空壳故障（venv 被删、面板显示 mounted/active 但 toolCount=0）的判据、重建 venv + /restart 修复流程、浏览器缓存复用、验收矩阵、清理清单与 make_request 选择器 ::text 陷阱。"
status: "active"
created_at: "2026-12-06T12:42:36.442Z"
updated_at: "2026-12-06T12:42:36.442Z"
content_hash: "d67d4c71d7596d534e2d95c194322cb8ff403c4d8a0ce0059c41d5763dd93208"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "mnemon-review-v1-48d461db-0a3e-4fde-b4a2-131f9d208652"
memory_body_ids:
  []
---

# Scrapling MCP 空壳故障修复实录（venv 丢失 → toolCount 0）

> 前序：`6b9e8dcd-4f4e-4874-8f88-d8926b42de75`（Scrapling 接入 DSH 的两条路径与固定 venv 位置）、`e362ceb9-cbc4-47aa-b4bd-da7d52cfc486`（迁到 dsh-mcp-manager-plus 的流程与 patch 行格式）、`789cb7d7-9212-4491-8b11-3168de7fbb0b`（17 个工具的逐项验证与参数陷阱）。
> 本篇记录一个**新的独立故障模式**：配置文件完好、面板显示正常，但底层可执行文件消失，连接变成空壳。

## 症状与判据（最容易误判的一点）

排查时面板给出：

```
scrapling: 挂载=True  phase=active  工具=0
```

**`挂载=True` + `phase=active` 但 `toolCount=0` = 空壳连接**，不是正常态。正常态应为 `工具=17`（工具清单见 `6b9e8dcd`）。
根因：`cordis.patch.yml` 里 `mcp-scrapling` 那行仍在，`config.command` 指向 `/Users/lyysoniubi/.venv/scrapling/bin/scrapling-mcp`，但 **`~/.venv` 整个目录被删掉**，stdio 子进程起不来，Host 只保留了一个已挂载、无工具的连接。

排查命令（三步定位，先查文件是否存在再查面板）：

```bash
ls -l ~/.venv/scrapling/bin/scrapling-mcp        # 不存在即根因
python3 -m venv --help >/dev/null                 # 确认 python3 可用
```

## 修复步骤（实测顺序）

```bash
# 1. 重建 venv（位置必须与 patch 中 command 一致）
mkdir -p ~/.venv && python3 -m venv ~/.venv/scrapling

# 2. 装最新版（本次为 0.5.2，Python >=3.10；本地 python 3.13.9）
~/.venv/scrapling/bin/pip install "scrapling[ai]"

# 3. 重启该 server —— 必需，仅重建 venv 不会让 Host 重新拉工具
curl -X POST <API_PREFIX>/mcp-manager-plus/restart -d '{"id":"mcp-scrapling"}'
```

要点：

- 第 3 步是关键。**只重建 venv 而不 restart，面板仍显示 0 工具**；restart 后立即回带完整 state，`toolCount` 从 0 回到 17。
- `/restart` 的入参键是 `id`（行 id，如 `mcp-scrapling`），不是 `serverName`。只在 `/servers` 输出里看到 `serverName` 时容易传错，报 `{"error":"缺少行 id"}`。
- 其它接口（`/servers`、`/save`、`/toggle`、`/remove`、`/bind`）见 `e362ceb9`。

## 浏览器依赖：不必重装（本次省下约 99 MiB）

venv 与 Playwright 浏览器缓存是**两个独立生命周期**，venv 被删不影响缓存：

```
/Users/lyysoniubi/Library/Caches/ms-playwright
  chromium-1248            <- patchright 实际使用
  chromium_headless_shell-1248
  ffmpeg-1013              <- 合计 572M
```

- Scrapling 走的是 **patchright**（本次 1.64.4），它要的仍是 `chromium-1248`，缓存里已在 → 直接复用。
- 但 venv 里新装的 `playwright`（1.65.3）期望 `chromium-1255`，二者不一致**不是问题**，只要不用原生 playwright 就跑得通。
- 结论：先跑握手/抓取验证；通过就不要执行 `patchright install chromium`，避免重复下载。

## 验收矩阵（全部通过才收工）

| 路径 | 方法 | 结果 |
|---|---|---|
| MCP 握手 | 直接执行 `scrapling-mcp` 看初始化 | ✅ 2.68s |
| 托管状态 | plus `/servers` | ✅ 挂载=True phase=active 工具=17 |
| 纯 HTTP | `make_request` | ✅ 200，10 条 |
| 单次浏览器 | `browser_fetch_once`（JS 页） | ✅ 200，10 条 |
| 会话模式 | `browser_open` → `browser_fetch` | ✅ 正常 |
| 会话清理 | `close_session` | ✅ closed |

版本：scrapling 0.5.2 / patchright 1.64.4。

## 清理与磁盘占用（修复后实测）

| 项目 | 处理 |
|---|---|
| pip 下载缓存 `~/Library/Caches/pip`（119M） | 删除（可随时重建，无副作用） |
| venv 内 226 个 `__pycache__`（约 5M） | 删除，venv 从 387M → 360M |
| `.plugin-manager` 日志（56K） | 删除（可再生成） |
| ms-playwright 浏览器缓存（572M） | **保留**，无重复构建 |
| `/tmp/build_essay.py`、`/tmp/essay_*.py` 等 7 个脚本 | **不动**，属别的前序任务产物 |

原则：可再生成的缓存/日志可删；别人任务的临时文件不越界删。

## 附带发现：`make_request` 的选择器行为

在 `make_request` 的 `css_selector` 上传 `::text` 会被工具自身预处理，导致部分标签取到空串：

```
title::text   -> 1 个匹配，首值 ""                (失效)
title         -> 1 个匹配，首值 "<title>...</title>"
h1::text      -> 2 个匹配，首值 ""                (失效)
.author       -> 10 个匹配，首值 "<small class=...>"
.author::text -> 10 个匹配，首值 "Albert Einstein" (正常)
```

**实践规则**：调 `make_request` 时选择器**不要写 `::text`**，直接给 `.author` 这类选择器，工具内部会自己抽文本；`::text` 只在写 Python 脚本时使用。

## 长期风险

venv 放在 `~/.venv/scrapling`，不在任何项目版本控制内，被磁盘清理误删后**面板看起来仍正常**。两个缓解手段：

1. 定期看 plus 面板的 `工具数`，应为 17；为 0 即 venv 丢失，按上文三步修。
2. 若要更醒目，可把 venv 移到日常会看到的位置并同步改 patch 里的 `command` 路径（移动后同样必须 `/restart`）。
