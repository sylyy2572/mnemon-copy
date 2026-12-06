---
id: "68764b9b-774b-492a-bb2e-22ad9a6649cf"
title: "free-search 第六轮定稿（2026-12-04）：移除 anysearch 后 6 引擎终态、配置不变量全通过、备份保留口径与 scrapling 分工落库"
description: "free-search 第五轮审计后的决策执行结果：按用户\"按建议决策\"移除 anysearch（匿名额度 402）使引擎数由 7 降至 6，allowedEngines/fallbackOrder 同序、10 项不变量全通过、6 引擎实测 OK、凭据 4 refs/4 records 完好、备份文件保留与删除口径、scrapling 抗反爬分工写入记忆。冲突时以本文为准。"
status: "active"
created_at: "2026-12-04T13:30:42.893Z"
updated_at: "2026-12-04T13:30:42.893Z"
content_hash: "15b803b09be1bc6b4c1e4d592e205343be199edd7d15007aac39e250c19f540a"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/.credentials.yaml"
session_ids:
  - "mnemon-review-v1-d6f41209-78e5-4476-8620-0243fb8f5005"
memory_body_ids:
  []
---

# free-search 第六轮定稿（2026-12-04 21:29 后）

第五轮审计见 `1cdbd1a3-ef8c-4a37-8b33-8c4589890582`（7 引擎态、anysearch 402 根因、ddg 裸 curl 误判口径）。本文只记录**用户"按建议决策"之后的执行结果**，与上文冲突处以本文为准。

## 一、决策与执行

用户在审计报告的三项待决策中回复「按照你的建议决策」，即采纳两项建议：

1. **移除 `anysearch`** —— 唯一不可用冗余项（匿名免费额度耗尽，HTTP 402 `daily_free_quota_exhausted`，无 `ANYSEARCH_API_KEY`）。
2. **把 scrapling 用途写入记忆** —— free-search 与 scrapling 的分工约定。

改前先备份：`~/.dsh/profiles/desktop/cordis.patch.yml.bak-preanysearch-20261204-212829`。

## 二、终态配置（`~/.dsh/profiles/desktop/cordis.patch.yml`）

| 项 | 值 |
|---|---|
| `allowedEngines` | `exa,tavily,keenable,parallel,bing,ddg`（**6 个**，较上轮少 anysearch） |
| `fallbackOrder` | `exa > tavily > keenable > parallel > bing > ddg`（与 allowedEngines 完全同序） |
| `zhPool` / `enPool` | `exa,tavily,parallel` / `exa,keenable,parallel,tavily`（本来不含 anysearch，无需改） |
| `provider` / `keyStorage` / `keylessFirst` | `exa` / `credentials` / `false` |

`zhPool`/`enPool` 未改动且无残留失效项，符合第三轮发现的不变量「池内成员必须在 fallbackOrder 链上」（见 `94c22de1-f73a-419a-8bf1-d48a1a2f973b`）。

## 三、验证证据

- **10 项配置不变量 10 passed / 0 failed**：allowedEngines 6 个、与 fallbackOrder 完全一致、anysearch 已完全移除、池内引擎均在链上、provider=exa、keylessFirst=false、keyStorage=credentials、fake-ip 放行 `198.18.0.0/15`、`fetchProviderTakeover=false`、无内联 key。
- **6 引擎实测全 OK**（`free_search_test`，各 2 条）：exa / tavily / keenable / parallel / bing / ddg，anysearch 已消失、无 402 往返。
- **功能复测**：`advanced_search`（exa, timeRange=week）返回 2026-11-30~12-01 精确命中；`multi_search` 正常返回 `enginesUsed: [keenable, exa, parallel]` 与 `seen in:` 标注。
- **凭据完整性**：`~/.dsh/.credentials.yaml` 4 条 refs（`DEEPSEEK_API_KEY` 35 / `EXA_API_KEY` 36 / `TAVILY_API_KEY` 54 / `KEENABLE_API_KEY` 80）+ 4 条 records，权限 `600`。
- 无需重启即生效（凭据为运行时解析）。

**踩坑记录**：改配置后立刻调用 `free_search_test` 曾报 `unknown tool "free_search_test"`，随后恢复——插件热重载的瞬态，不是配置错误。遇到该报错先等一拍重试，不要回滚配置。

## 四、文件清理与保留口径

已删除（均为本次对话产生的中间态或安全隐患）：

- `~/Documents/test/search key.txt` —— **明文 key 文件**，key 已入凭据中心。
- `cordis.patch.yml.bak-20261204-161426`（12 引擎中间态）、`cordis.patch.yml.bak-final-20261204-162053`（10 引擎含 so360 中间态）—— 已被后续配置覆盖，无回滚价值。

保留（各自对应一个不可替代的回滚点）：

| 文件 | 用途 |
|---|---|
| `cordis.patch.yml` | 配置本体，md5 `5a49d3cc…` 前后一致 |
| `.bak-20261204-154440` | 最初原始配置（44 引擎、provider=bing），唯一能回到对话起点 |
| `.bak-js-20261204-164909` | 配 key 前回滚点，含 `!!js` 代理切换方案（需 DSH 解析器读取，通用 YAML 解析器会报 unknown tag） |
| `.bak-preanysearch-20261204-212829` | 移除 anysearch 前（7 引擎） |
| `.credentials.yaml.bak-20261204-210757` | 写入 3 个 key 前的凭据状态 |

**判定原则**：备份是否有价值取决于它是否是某个阶段的唯一回滚点；被后续配置覆盖的中间态可删，且删除前必须确认配置本体 hash 未变、凭据条目数与权限未变。

## 五、scrapling 分工（已落记忆）

分工结论：**free-search 是检索层**（6 引擎 + `domain_search` 41 个垂直源 + `platform_search` + `research`），**scrapling 是抗反爬抓取层**（无检索能力，只接受 URL）。当 `web_fetch` 被反爬挡住（知乎、公众号等中文站返回 403 空壳）时改用 `mcp__scrapling__browser_fetch_once` 取全文（实测知乎问题页 4 条回答全出）；不要用 scrapling 做搜索。

注意：第三轮曾判定"两者能力不互补、Scrapling 无净增益"（同页 403 同败），本轮实测在知乎场景下 `browser_fetch_once` 可成功——**该结论已被推翻**，以本文为准。

## 六、遗留事项

- arXiv / OpenAlex 直查 429（对方限流，非配置问题）；Crossref 正常可替代。OpenAlex 可配 `mailto` 提额度但需改代码，不建议。
- Scrapling 抓 PDF 返回原始 `%PDF` 字节不解析，优先用 arXiv HTML 版。
- `lib/engines/ddg.js` 缺 CAPTCHA 关键词识别（上游问题，不影响使用）。
