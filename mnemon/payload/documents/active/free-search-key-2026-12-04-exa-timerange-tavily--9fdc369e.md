---
id: "9fdc369e-2107-4fb2-88f2-77d94b1628c0"
title: "free-search 免 key 档时间过滤强度实测（2026-12-04）：exa 丢弃 timeRange、tavily 生效但无 published_date、parallel 仅 objective 软提示"
description: "对 dsh-free-search 三个免 key 引擎（exa/tavily/parallel）的 advanced_search timeRange 是否真正生效做直连实测：exa 静默丢弃、tavily 参数改变结果集但不返回发布日期、parallel 只是拼进 objective 的软提示；给出「带时间过滤必须显式 engine=tavily」的行为约定与配 key 后的精确方案。修正 53147c30 中「parallel 正常传递 timeRange」的说法。"
status: "active"
created_at: "2026-12-04T09:28:39.609Z"
updated_at: "2026-12-04T09:28:39.609Z"
content_hash: "c3608a3f1bb3675d639ee28842429c597fc3b576c0f05829f845106a04087373"
source_paths:
  - "~/.dsh/profiles/desktop/node_modules/dsh-free-search/lib/index.js"
session_ids:
  - "mnemon-review-v1-29618482-600e-41e7-8ea1-4e46185e2a6a"
memory_body_ids:
  []
---

# free-search 免 key 档时间过滤强度实测（2026-12-04）

本文回答一个具体问题：`advanced_search(timeRange=…)` 在 **免 key 档**下到底有没有真正过滤？结论是**没有任何引擎提供严格过滤**，因此「把首选引擎改成支持时间过滤的引擎」只能把「完全失效」提升为「部分生效」，不能彻底解决。

前序文档：`53147c30-a161-4f1f-a755-00b00e26f39a`（第四轮复核，首次确证 exa 免 key 路径丢弃 `timeRange`）、`d461d2cc-0855-44a3-bd2d-8c9b06bef2cc`（迁移与定稿配置）。本文只记录本轮新增的**逐引擎强度实测**，并对 53147c30 中「tavily/keenable/parallel 正常传递」的表述做修正。

## 一、根因（exa 为何被排到第一位却什么都不做）

源码 `node_modules/dsh-free-search/lib/index.js`：

- `TIME_ENGINES` 数组包含 `exa`，因此 `timeRange` 存在时的建链逻辑把 exa 视作「支持时间过滤」，不会因 `preferredSkippedReason = "time-filter"` 被跳过，`preferredFirst` 仍把 exa 放在链首。
- 但 exa runner 的免 key 分支是 `searchExaMCP(query, maxResults, signal)` —— **签名里没有 `timeRange`**，参数被静默丢弃。

即：排序依据（`TIME_ENGINES`）与实现能力（免 key 分支签名）不一致，造成「首选引擎自称支持、实际 no-op」。这与配置无关，无法靠 `fallbackOrder`/`allowedEngines` 绕过，只能显式指定引擎。

## 二、三个引擎的真实强度

| 引擎（免 key） | 强度 | 实测证据 |
|---|---|---|
| **exa** | ❌ 完全不生效 | `timeRange=week` 与无过滤返回**同一批** 2026-09 文档（TR 38.863 / TR 38.741 / Release 18 页），排序与集合不变 |
| **tavily** | ⚠️ 生效但不可见 | 直连 `api.tavily.com`：无过滤 / `day` / `year` 返回**三组不同 URL**（两两不等）→ 参数确实被采纳；但每条结果的 `published_date` 全为 `no-date`，无法验证边界是否真的收窄 |
| **parallel** | ⚠️ 软过滤 | `searchParallelMCP` 把时间拼进 `objective` 字符串：`"<query> (prefer results published after YYYY-MM-DD)"` —— 这是给模型的**建议**，不是 API 约束。实测 `timeRange=day` 仍返回 7 月、3 月内容 |

tavily 侧参数映射：`approximateTimeRange(days)` → `days<=2:"day"`、`<=14:"week"`、`<=90:"month"`、否则 `"year"`，写入 `body.time_range`；即自定义天数会被**向上取整到固定档**，`3d` 实际按 `week` 走。

parallel 侧的时间来源：`timeRange.after ?? isoDaysAgo(timeRange.days)`，只影响那句 objective 文案，不进入 MCP 参数。

## 三、结论与行为约定

- 免 key 档下**不存在**严格时间过滤；`Confidence: medium — 带时间过滤但结果没有发布时间` 这类标注是插件在如实暴露限制，不是 bug。
- 带 `timeRange` 的检索：**显式 `engine=tavily`**（结果集确实被参数影响，方向正确），并在回答中**逐条核对发布日期**，把超范围的明确标出。
- tavily 429/失败 → 退 `parallel`，并说明「软过滤，可能不精确」。
- 不带 `timeRange` 的日常检索：保持主力 exa，不受影响（实测仍返回 10 条高质量结果，含 3GPP Portal、ShareTechnote、IEEE、3GPP TS PDF）。

## 四、要「彻底」只能配 key

| 引擎 | 免费额度 | 配 key 后 |
|---|---|---|
| **Exa** | $10/月（约 2,500 次） | 走 `searchExa` 的 `startPublishedDate`，**精确**，支持任意天数与绝对日期 |
| Tavily | 1,000 credits/月 | 走 keyed 档，返回 `published_date` |
| Keenable | 100,000 请求/月 | 走 `published_date` |

三者均**不需要信用卡**。由于 exa 是首选引擎且配 key 后精度最高，配 Exa key 收益最大。

## 五、置信度与未验证项

- 中。tavily 的 `time_range` 只能通过「结果集不同」间接证明被采纳，缺 `published_date` 就无法验证边界正确性；如需定论只能配 key 后对比。
- 未测 keyed 档的 keenable 时间过滤强度（本轮只确认其免 key 档与其余引擎同属不可靠）。
