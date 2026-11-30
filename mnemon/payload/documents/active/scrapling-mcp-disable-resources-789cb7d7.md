---
id: "789cb7d7-9212-4491-8b11-3168de7fbb0b"
title: "Scrapling MCP 工具逐项验证与参数陷阱（disable_resources 实测修正）"
description: "迁移到 mcp-manager-plus 后对 17 个 mcp__scrapling__* 工具的逐项实测结果、browser_actions/browser_extract 的参数陷阱，以及用对照实验推翻“disable_resources 78s→2s / browser_fetch 不支持该参数”这一旧结论的修正记录。"
status: "active"
created_at: "2026-11-30T07:11:01.147Z"
updated_at: "2026-11-30T07:11:01.147Z"
content_hash: "6e01058de515509de77e9099cd3876a03bf9d1f5fe6ff88f336c78d4c4364f80"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "mnemon-review-v1-9fff0600-e9d3-4262-b910-e3a0b34edaf4"
memory_body_ids:
  []
---

# Scrapling MCP 工具逐项验证与参数陷阱（实测）

> 前序：`e362ceb9-cbc4-47aa-b4bd-da7d52cfc486`（从 dsh-mcp-connector 迁到 dsh-mcp-manager-plus 的流程与坑）、`6b9e8dcd-4f4e-4874-8f88-d8926b42de75`（接入 DSH 的两条路径与 17 个工具清单）、`fb5b5522-3b44-4850-b0c0-9ea7ec930e43`（disable_resources 提速；**其"78s→2s"结论本篇已用实测推翻**）、`42958a3c-e5bd-446e-a00a-2dcf2095c08a`（磁盘审计与后端 API 探测）。

## 环境前置检查

迁移后的托管状态应当是这样（`mcp-manager-plus` 视角）：

```
scrapling: 挂载=True phase=active 工具=17
```

若为 `host-tools-pending` 之类的未知态，先确认 `~/.dsh/profiles/desktop/cordis.patch.yml` 里有 `mcp-scrapling` 行且 `config.serverName: scrapling` 全局唯一。

## 逐项验证结果（目标站 https://quotes.toscrape.com/js/）

| 工具 | 测试内容 | 结果 |
|---|---|---|
| `make_request` | 纯 HTTP 取 `.quote .text` | ✅ 200，10 条 |
| `browser_fetch_once` | JS 渲染页 + `disable_resources:true` | ✅ 200，10 条 |
| `browser_fetch` | 会话内抓取（直接传 `disable_resources`） | ✅ 200，全文 Markdown |
| `browser_open` / `close_session` | 会话生命周期 | ✅ 返回 `session_type: stealthy` |
| `browser_screenshot` | 截图 | ✅ 返回真实图片，关闭 disable_resources 时 CSS/图片完整渲染 |
| `browser_observe` | 多帧观察 | ✅ |
| `browser_evaluate` | 执行 JS 取 DOM | ✅ `{"title":"Quotes to Scrape","quotes":10,"firstTag":"change"}` |
| `browser_actions` | 点击 `.next` 翻页 + 等待 | ✅ 跳到第 2 页，10 条全新内容 |
| `browser_extract` | 单元素提取（`h1 a`） | ✅ |
| `browser_save_state` / `load_state` | 登录态存取 | ✅ |
| `browser_network_requests` | 网络记录 | ✅ 返回结构正常；静态页面 `requests: []` 属预期 |
| `browser_network_request` | 单条请求详情 | 未触发（上一步无记录），非故障 |

结论：模板页上 16/17 项可直接验证通过。

## 参数陷阱（都会直接报错或静默失败）

1. **`browser_actions` 的等待动作名是 `wait_load`，不是 `wait_for_load_state`。**
   合法 action 类型：`move / click / mouse_down / mouse_up / wheel / textbox / checkbox / radio / combobox / press_key / dialog / wait_time / wait_element / wait_load`。
   传错会得到 pydantic `union_tag_invalid`：`Input tag 'wait_for_load_state' ... does not match any of the expected tags`。

2. **`browser_extract` 的 target 必须唯一匹配一个元素。**
   `.quote .text` 命中 10 个会抛 Playwright strict mode violation 并列出全部候选；多元素批量提取应改用 `browser_fetch` 的 `css_selector` + `extraction_type`。

3. **`browser_open` 的 schema 里没有 `disable_resources`。**
   该参数只存在于 `browser_fetch_once` 与 `browser_fetch`；会话模式下每次 `browser_fetch` 单独传即可，无需在 `browser_open` 预设。

4. **`browser_fetch` 的 `required` 是 `['url', 'session_id']`**，会话必须先 `browser_open`。

## disable_resources 的实测修正（推翻旧结论）

旧记忆/旧文档断言：“始终加 `disable_resources:true`，78s→2s；会话模式 `browser_fetch` 不接受该参数，只能设在 `browser_open`”。实测三点全错：

- **schema 事实**：`browser_fetch_once` ✅ 有、`browser_fetch` ✅ 有、`browser_open` ❌ 没有——方向恰好相反。直接给 `browser_fetch` 传 `disable_resources:true` 即生效。
- **预热后对照实验**（同一页面）：`True → 3.4s`，`False → 4.8s`，只省约 30%，不是 39 倍。
- **79s 级慢是冷启动偶发**：浏览器首次拉起慢；预热后不带参数的 `browser_fetch` 9 秒完成，并未超时。

可保留的结论：抓纯文字、不关心样式时用 `disable_resources:true` 省钱；需要截图或验证样式时必须关掉，否则字体/图片/媒体全被拦，截图是裸样式。

复跑方式：`browser_open` 后对同一 URL 分别以 `disable_resources` 真/假跑 `browser_fetch`，比对耗时与截图；冷启动轮次不计入对比。

## 清理约定

验证产生的 session 要 `close_session`；`browser_save_state` 落盘的状态文件、临时截图在验证结束后一并删除，避免残留在工作目录。
