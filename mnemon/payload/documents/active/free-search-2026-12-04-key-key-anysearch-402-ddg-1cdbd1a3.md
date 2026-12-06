---
id: "1cdbd1a3-ef8c-4a37-8b33-8c4589890582"
title: "free-search 第五轮审计（2026-12-04 配 key 后）：三 key 生效、anysearch 402 额度耗尽、ddg 重试路径可用与 scrapling 分工定论"
description: "配 key 后的 free-search 审计定稿：7 引擎配置未漂移、exa 时间过滤精确生效故无需指定 tavily、anysearch 匿名额度耗尽(402)、ddg 仅经插件 fetchHtmlWithRetry 可用而裸 curl 撞 CAPTCHA、arXiv/OpenAlex 429、scrapling 无检索能力但可绕反爬（知乎 403 壳→全文）、PDF 不解析，以及备份清理与保留口径。"
status: "active"
created_at: "2026-12-04T13:22:29.620Z"
updated_at: "2026-12-04T13:22:29.620Z"
content_hash: "ea88161ff99cf96d2d602a957a32252294f4875743a10d76b3eca00bed918519"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/.credentials.yaml"
  - "~/.dsh/profiles/desktop/node_modules/dsh-free-search/lib/index.js"
session_ids:
  - "mnemon-review-v1-605dafa7-dbde-4d0e-9f7f-b1a2ccb549af"
memory_body_ids:
  []
---

# free-search 第五轮审计（2026-12-04，配 key 后）

前四轮见 `d461d2cc-0855-44a3-bd2d-8c9b06bef2cc`（迁移执行）、`176c81e9-2cd2-41ed-ace6-eecf9f4a1784`（第二轮定稿配置与引擎矩阵）、`94c22de1-f73a-419a-8bf1-d48a1a2f973b`（第三轮：so360 反转、Scrapling 初判）、`53147c30-a161-4f1f-a755-00b00e26f39a`（第四轮重启后复核：exa 免 key 路径丢弃 timeRange）。本文记录**配置三个 key 之后**的复核与新结论，冲突时以本文为准。

## 一、配置未漂移（重启后复核）

`~/.dsh/profiles/desktop/cordis.patch.yml`（78430 字节，mtime `Dec 4 17:21`）经 js-yaml 解析：

- `provider=exa`，`keyStorage=credentials`，`keylessFirst=false`（有 key 走 keyed 档）
- `allowedEngines` 7 项：`exa,tavily,keenable,parallel,bing,anysearch,ddg`
- `fallbackOrder` 与 `allowedEngines` **完全同序**
- 三个 key 的内联字段均为 `null`，走凭据中心；`~/.dsh/.credentials.yaml` refs 4 条（`DEEPSEEK_API_KEY` / `EXA_API_KEY` / `TAVILY_API_KEY` / `KEENABLE_API_KEY`）、records 4 条，两文件权限均 `600`
- 环境变量中三个 key 变量全部 `unset`，不会覆盖凭据中心

## 二、七引擎结论（配 key 后）

| 引擎 | 结果 | 档位 | 时间过滤 | 判定 |
|---|---|---|---|---|
| exa | 200 / 5 条 / ~1.85s | keyed | ✅ 精确（`timeRange=week` 只回 2026-11-29~12-03） | 首选，保留 |
| tavily | 200 / 5 条 / ~3.7s | keyed | ⚠️ 结果随档位变但**不返回 `published_date`** | 第二路 |
| keenable | 200 / 5 条 / ~1.2s | keyed | ✅ 精确且带日期 | 最快，保留 |
| parallel | MCP 结果 / ~2.0s | 免 key（MCP 匿名） | ⚠️ 软过滤（拼进 `objective` 字符串） | 免 key 备份 |
| bing | `b_algo=10` / ~1.36s | 免 key | ❌ 不支持；`mkt=zh-CN` 会 0 条 | 保留（`bingMarket=""` 已修正） |
| anysearch | **HTTP 402** | ❌ 无 key | — | 见第四节 |
| ddg | 插件路径 3/3 次成功、每次 5 条 | 免 key | 支持 `df` | 可用但脆弱，链尾 |

**关键修正**：`53147c30` 记录的"exa 免 key 路径静默丢弃 `timeRange`"这一缺陷，在配 key 后**已不触发**——`advanced_search` 走 `startPublishedDate` 精确生效，因此不再需要为时间过滤显式指定 `engine=tavily`。该缺陷只在 key 失效回落匿名档时才会重现。

## 三、ddg 的矛盾与澄清（可复用的取证口径）

- 裸 `curl https://html.duckduckgo.com/html/?q=...` → **HTTP 202 + CAPTCHA 挑战页**（`result__a=0`，含 `anomaly`），单次探测必然误判为"不可用"。
- 走插件 `searchDdgHtml` → 连续 3 次全部成功返回 5 条（1.0–1.9s）。
- 原因：插件经 `fetchHtmlWithRetry`（3 次重试 + 1.5s 退避 + 长度 >500 字节判定），单次挑战被重试消化。
- 结论：判断引擎可用性**必须以插件工具（`free_search_test`）为准，不能用裸 curl 下结论**；`free_search_test` 的判定是 `r.ok && sources.length > 0`。ddg 放回退链末尾是正确处置。
- 附带缺陷：`lib/engines/ddg.js` 无 `captcha/challenge/anomaly` 关键词识别，仅靠 `looksRelevant` 兜底，CAPTCHA 页解析出 0 条会被判为空结果（上游问题，不影响使用）。

## 四、anysearch 402 的根因（新发现）

不是网络故障，是**匿名免费额度已耗尽**。服务端原文：

```
{"code":-1,"message":"Free quota exhausted. A valid API key is required to continue. ...",
 "error_code":"daily_free_quota_exhausted"}
```

配置中 `anysearchApiKey` 为 `null`，凭据中心无 `ANYSEARCH_API_KEY`。处置三选一：移除（最干净）、配 key、或保持现状（每轮多一次 1–2s 的 402 往返）。因其位于回退链第 6 位、影响很小，倾向移除。

## 五、free-search 与 scrapling 的能力边界（分工定论）

| 维度 | free-search | scrapling (MCP) |
|---|---|---|
| 检索 | ✅ 7 引擎 + 41 垂直源（Crossref/arXiv/OpenAlex/PubMed/NVD…）+ `platform_search` + `research` | ❌ **无检索能力**，只接受 URL |
| 普通网页抓取 | ✅ `web_fetch`（arXiv abs 页正文完整） | ✅ `make_request` 同等 |
| 抗反爬 | ❌ 知乎 `web_fetch` 返回 403 空壳 | ✅ `browser_fetch_once` 拿到知乎问题页 4 条回答全文 |
| PDF | ✅ 能取（交上层解析） | ⚠️ 返回原始 `%PDF-1.7` 字节（584KB），不解析 |
| 批量/并发 | ✅ 引擎池 + `multi_search` | ❌ 单请求 |

二者能力不重叠：free-search 是**检索层**，scrapling 是**抗反爬抓取层**。建议保留 scrapling 但只作按需兜底，不改配置。

研究生检索论文场景的分工：

| 环节 | 工具 |
|---|---|
| 找论文 | `domain_search`（Crossref/arXiv/S2）+ `advanced_search`（时间过滤） |
| 读摘要/元数据 | `web_fetch`（arXiv abs 页完整） |
| 读全文 | arXiv HTML 版优先；PDF 另用解析工具 |
| 知网/知乎/公众号等中文反爬站 | scrapling `browser_fetch_once` |

## 六、其余细节问题

- **arXiv / OpenAlex 直查 429**：`domain_search arxiv` → `arXiv HTTP 429`；`openalex` → `HTTP 429 from api.openalex.org`。属对方限流，会自行恢复；Crossref 正常（返回带 DOI 结果），可先替代。
- **Scrapling 抓 PDF 不解析**：需优先用 `arxiv.org/html/...` 或摘要页。

## 七、文件清理与保留口径

删除（本次对话产生、无回滚价值或属安全隐患）：

- 工作目录下的明文 key 文件（key 已入凭据中心）
- `cordis.patch.yml.bak-20261204-161426`（12 引擎中间态）
- `cordis.patch.yml.bak-final-20261204-162053`（10 引擎、含 so360 的中间态）

保留：

- `cordis.patch.yml` 本体（清理前后 md5 一致 `5a49d3cc37c3000eb7dc7c3a8f9823f5`）
- `cordis.patch.yml.bak-20261204-154440`（最初原始配置：44 引擎、`provider=bing`，唯一回到起点的回滚点）
- `cordis.patch.yml.bak-js-20261204-164909`（配 key 前回滚点，含 `!!js` 代理切换表达式，**必须用 DSH 解析器读取**，python yaml 会报未知 tag）
- `.credentials.yaml.bak-20261204-210757`（写入 3 个 key 前的凭据备份）

删除后复核：凭据 4 refs + 4 records 完好，权限 600 未变。

## 八、取证口径备忘（补充）

- 判断备份用途时按 `allowedEngines` 数量 + `provider` 值区分阶段（44/bing → 12/exa → 10/exa → js 版），不要只看文件名。
- 含 `!!js` 的配置用 js-yaml（DSH 实际解析器）读取，python `yaml.safe_load` 会失败并误判文件损坏。
