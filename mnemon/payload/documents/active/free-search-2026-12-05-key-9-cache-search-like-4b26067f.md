---
id: "4b26067f-e63c-4bd6-9a9e-11ae39d36c81"
title: "free-search 第七轮（2026-12-05）：三 key 轮换与额度确认、9 项功能全量实测、cache_search 整串 LIKE 限制根因"
description: "free-search 第七轮定稿（2026-12-05）：三个 key 轮换并实测写入、Exa/Tavily/Keenable 免费额度表、9 项工具全量实测通过，以及两个新发现——cache_search 整串 LIKE 导致「有数据查不到」的根因与用法约定、research 报 fetch failed 但内容仍入缓存的分流归因口径。"
status: "active"
created_at: "2026-12-05T03:23:46.468Z"
updated_at: "2026-12-05T03:23:46.468Z"
content_hash: "29aad560483231a22d78eea5008d5bd11cd385882b78d1ca21212a0e2310d780"
source_paths:
  - "~/.dsh/.credentials.yaml"
  - "~/.dsh/profiles/desktop/node_modules/dsh-free-search/lib/cache.js"
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "mnemon-review-v1-2c965632-8cdc-4a09-a5f5-26f382935185"
memory_body_ids:
  []
---

# free-search 第七轮：key 轮换 + 功能全量实测（2026-12-05）

前序：`68764b9b-774b-492a-bb2e-22ad9a6649cf`（第六轮 6 引擎终态）、`1cdbd1a3-ef8c-4a37-8b33-8c4589890582`（第五轮配 key 后审计）、`9fdc369e-2107-4fb2-88f2-77d94b1628c0`（免 key 档时间过滤强度）。本文记录**三个 key 轮换之后**的复核与新发现，冲突时以本文为准。

## 一、key 轮换（写入前先实测，再落盘）

三个引擎 key 全部更换，写入 `~/.dsh/.credentials.yaml` 前先对每个新 key 做 HTTP 实测（均 200 + 有结果）才写入，避免写入失效 key 后污染回退链。

- 写入前备份：`~/.dsh/.credentials.yaml.bak-20261205-111907`。
- 写入后凭据状态：4 条 refs（`DEEPSEEK_API_KEY` / `EXA_API_KEY` / `TAVILY_API_KEY` / `KEENABLE_API_KEY`）+ 4 条 records，权限 `600`，原有 `DEEPSEEK_API_KEY` 未受影响。
- Keenable 的 usage 接口可确认新旧 key 交替：旧 key 返回 `revoked: true`，新 key `revoked: false` —— 这是验证「新 key 已真正生效、旧 key 已作废」的直接证据，比只看搜索结果更可靠。

**可复用做法**：凭据轮换顺序固定为「备份 → 新 key 直连实测 → 写入 → usage/revoked 状态确认 → 插件工具复测」。

## 二、三家免费额度（2026-12-05 官网口径）

| 引擎 | 免费额度 | 重置 | 超限单价 | 需信用卡 |
|---|---|---|---|---|
| Exa | $10/月（≈2,500 次 Lite 搜索），首月另赠 $10 | 每月 | $4 / 1,000 次 | 否 |
| Tavily | 1,000 credits/月（学生免费） | 每月 | $0.008 / credit | 否 |
| Keenable | 100,000 请求/月 | 每月 | $4 / 1,000 次 | 否 |

结论：三家均按月重置且免信用卡；Keenable 额度最宽裕（约 10 万次/月），Exa $10/月约合每天 80 次 Lite 搜索。

## 三、9 项功能全量实测（全部通过）

- `free_search_test`：6 引擎（exa / tavily / keenable / parallel / bing / ddg）全 OK，各 2 条。
- `web_search`：正常返回。
- `advanced_search`（exa, `timeRange=week`）：精确命中 2026-11-30 / 12-01 结果 —— 配 key 后时间过滤走 `startPublishedDate`，与 `9fdc369e` 的免 key 档缺陷结论不冲突。
- `multi_search`：并发正常，返回 `enginesUsed: [keenable, exa, parallel]` 与 `seen in:` 来源标注。
- `research`：12 来源 / 12 文档 / ~3806 tokens。
- `domain_search`（crossref）：3 条带 DOI 文献。
- `platform_search`（github）：3 个仓库。
- `web_fetch`：arXiv 摘要页正文完整。
- `video_search`（ddg）：3 个 YouTube 视频，带时长。
- `weather`：北京今明两天预报正常。
- 配置复核：`allowedEngines` 与 `fallbackOrder` 同为 6 引擎且同序，`provider=exa`、`keylessFirst=false`、`keyStorage=credentials`、`allowFakeIpCidrs=["198.18.0.0/15"]`、`fetchProviderTakeover=false`、`disabledTools=[]`、platforms 14 个。

## 四、新发现 1：`cache_search` 把整串当一个 LIKE 模式（设计限制，非故障）

现象：`cache_search("NTN voice call capacity")`、`("3GPP Release 18 NTN")` 均返回空，但 `research.db` 的 `pages` 表确有 4 行完整内容（body_len 3.8K–832K）。改查单个词 `"NTN"` 立即返回 3 条。

根因（`lib/cache.js`）：

```js
const like = `%${String(query).replace(/[%_]/g, " ")}%`;
// 整个查询串作为一个 LIKE 模式，不拆词
```

即查询串必须在标题或正文中**连续出现**才命中；源码注释明确「个人规模（百级行）LIKE 即时返回，行数过万再升 FTS5」。附带细节：`search()` 在查询时惰性 GC（`DELETE FROM pages WHERE fetched_at < ?`），无后台任务；`%`/`_` 被替换为空格而非用 ESCAPE 子句。

**使用约定：`cache_search` 用单词或短语，不要写整句。** 排查此类「有数据但查不到」时，先看 DB 行数与列内容，再看检索 SQL，不要先怀疑存储损坏。

## 五、新发现 2：`research` 报 fetch failed 但页面仍进缓存

`research` 报告中 nature.com、3gpp.org、etsi.org、whatthespec.net 显示 `fetch failed`，裸 curl 复查同样返回 `000`（本机代理分流对该批域名的连通性问题，非插件缺陷）；但这些页面最终都进了 `research.db`（4 行），说明插件内部重试路径成功。

**取证口径**：`research` 的单源 `fetch failed` 只说明首次抓取失败，不等于该源不可用；以缓存表实际行与 body_len 为准。域名 000 结果应归因网络/代理分流，而不是引擎能力。

## 六、遗留事项

- 工作目录 `~/Documents/test/search.txt` 仍含明文 key（key 已入凭据中心），建议删除 —— 与第六轮已删 `search key.txt` 属同类隐患，需用户确认后执行。
- Keenable 旧 key 已 `revoked`，若曾在别处配置需自行确认清理。
