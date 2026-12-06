---
id: "53147c30-a161-4f1f-a755-00b00e26f39a"
title: "free-search 第四轮复核（2026-12-04 重启后）：配置未漂移、12 项不变量复验、exa 免 key 路径静默丢弃 timeRange 的确证缺陷与备份去重结论"
description: "在 94c22de1（第三轮）之上的重启后复核：cordis.patch.yml 未被重启覆盖（mtime 16:49、无 !!js 残留、provider=exa/bingMarket 空/7 引擎链同序）、TUN 与 198.18.0.0/15 fake-ip 放行仍必要（3gpp.org 与 arxiv 对照 BLOCKED/ALLOWED）、七引擎复测仅 ddg 反爬（HTTP 202 + result__a=0）、新确证缺陷 advanced_search(timeRange) 在 exa 免 key MCP 路径被静默丢弃而 tavily/keenable/parallel 正常传递、以及 .bak-* 备份的 md5 去重与可删/保留判定。"
status: "active"
created_at: "2026-12-04T09:14:29.268Z"
updated_at: "2026-12-04T09:14:29.268Z"
content_hash: "2b06b828672e363c9b2379f73a0ec46195742fe0a90a055ab8f18ef9b2856276"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/node_modules/dsh-free-search/lib/index.js"
  - "~/.dsh/profiles/desktop/package.json"
session_ids:
  - "mnemon-review-v1-312b3fd0-075b-42a2-9b33-b3547a7c65df"
memory_body_ids:
  []
---

# free-search 第四轮复核（2026-12-04，DSH 重启后）

前三轮见 `94c22de1-f73a-419a-8bf1-d48a1a2f973b`（第三轮：so360 反转、链外引擎不执行、Scrapling 结论）、`176c81e9-2cd2-41ed-ace6-eecf9f4a1784`（第二轮定稿配置与引擎质量矩阵）、`d461d2cc-0855-44a3-bd2d-8c9b06bef2cc`（modsearch → free-search 迁移执行）。本文只记录**重启后的复核结果与本轮新发现**，冲突时以本文为准。

环境前提：DSH 已重启，故重启前的运行态结论（引擎可达性、缓存、代理出口）全部重新实测，不沿用。

## 一、配置未漂移（重启没有覆盖改动）

- `cordis.patch.yml` mtime = `Dec 4 16:49`，与上轮最后写入时间一致 → 重启未重写该文件。
- 文件内 `!!js` 命中仅剩头部注释一处，无残留表达式（上轮撤销 `!!js` 的改动仍在）。
- js-yaml 解析值：`provider=exa`、`bingMarket=""`、`allowedEngines` 7 项、`fallbackOrder` 与 `allowedEngines` **完全同序**、`zhPool=exa,tavily,parallel`、`enPool=exa,keenable,parallel,tavily`、`cacheTtl=5`、`fetchProviderTakeover=false`、`searchProxy=""`、`safeSearch="off"`、`multiMaxEngines=3`、`multiMinSources=2`、`snippetMaxChars=600`、`multiMaxResults=20`、`disabledTools=[]`、`platforms=14`、`fetchPrefer=exa`、`browserFetch=true`。
- 插件：`dsh-free-search@0.9.96`，同时出现在 `package.json` 的 `dependencies` 与 `dsh.profile.bundles`；`modsearch` 在两者中均为 `False`，`node_modules/dsh-free-search` 存在。
- 12 项不变量脚本复跑：**12 passed / 0 failed**（allowedEngines/zhPool/enPool 全在链上、无 firecrawl、无 HTML SERP、无计费引擎、`bingMarket` 空、fake-ip 放行、抓取不接管、六类回退开启、cacheTtl=5、池≥2）。

## 二、TUN 与 fake-ip 放行仍成立

```
env | grep proxy     → 无
netstat -rn          → default + 128.0/1 → utun6 (198.19.0.1, mtu 4058)
DNS fake-ip          → mcp.exa.ai 198.18.6.220 / api.tavily.com 198.18.6.221 /
                       search.parallel.ai 198.18.6.222 / html.duckduckgo.com 198.18.6.216
```

代理仍在**路由层**接管，`searchProxy` 保持空即正确。

`allowFakeIpCidrs: ["198.18.0.0/15"]` 仍**必需**（对照实验）：

| 目标 | 无 allowlist | 有 allowlist |
|---|---|---|
| `https://www.3gpp.org` | BLOCKED | ALLOWED |
| `https://arxiv.org` | BLOCKED | ALLOWED |

即 fake-ip DNS 使 `assertPublicUrl()` 把公网域名判成内网地址；去掉该配置抓取链会整体失效。

## 三、七引擎复测（`free_search_test`）

exa OK / tavily OK / keenable OK / parallel OK / bing OK（`bingMarket=""` 后仍正常）/ anysearch OK；**ddg FAIL [bot-wall]**。

ddg 单独直探两次：`html.duckduckgo.com` 均返回 **HTTP 202、15 KB 反爬挑战页、`result__a=0`**。结论与第三轮一致：只能垫链尾，不能作为依赖，且会让 `free_search_test` 报 FAIL 造成误判。

中文查询：keenable 与 bing 仍为 0 条（已知限制，`zhPool` 已排除 keenable）；中文由 exa / parallel / tavily 覆盖。

## 四、本轮新确证缺陷：`advanced_search` 的时间过滤在首选引擎 exa 上静默失效

源码 `node_modules/dsh-free-search/lib/index.js` 的 exa runner：

```js
exa: async ({ query, maxResults, timeRange, signal }) => {
  const key = await resolveApiKey("EXA_API_KEY", "exaApiKey");
  return key
    ? searchExa(query, maxResults, key, timeRange, signal)
    : searchExaMCP(query, maxResults, signal);   // ← 免 key 路径不传 timeRange
}
```

`searchExaMCP(query, maxResults, signal)` 签名本身就没有 timeRange 参数，`exa` 虽在 `TIME_ENGINES` 列表里，但免 key（本机无 EXA_API_KEY）时参数被**静默丢弃**，无任何告警。

对照：`tavily`、`keenable`、`parallel` 的 runner 均正确把 `timeRange` 传下去（`parallel` 的 MCP 分支也传）。

实测证据：`advanced_search(timeRange=week)` 未指定引擎时返回 `2026-10-07`、`2023-04-05` 等结果，均不在最近一周；显式 `engine=tavily` 时同查询行为正常（但结果不带发布时间，工具自评 confidence: medium）。

影响面：`advanced_search` 是 free-search 相对 modsearch 的主要增量能力之一，而 exa 是 `provider` 首选 → 日常带时间过滤的查询实际不过滤且无提示。**高**。

可选处置（未执行，等决策）：
- (a) 把 `provider` 改为 `tavily`：免 key、timeRange 正确，代价是历史偶发 429（回退链会接 exa）；
- (b) 上游提 issue；
- (c) 短期缓解：时间敏感查询显式 `engine=tavily` 或 `engine=parallel`。

## 五、基本需求判定：通过

三类查询均返回**带标题、可引用 URL** 的结果：英文技术（3GPP NTN/Rel-18，命中 iTecSpec、3GPP Portal、arXiv/DOI）、中文（C114、alphaXiv 中文页、高教期刊）、英文通用（GitHub 仓库、dsh-market）。

其余工具冒烟：`multi_search` → `enginesUsed: [exa, keenable, parallel]` 且 `seen in:` 标注正常；`domain_search crossref` 返回带 DOI 文献；`platform_search github` 返回仓库（含 ⭐1908）；`web_fetch` 3GPP Release 18 页 HTTP 200 完整正文；`weather` 正常；`cache_search` 空态（本轮未跑 `research`，属预期）。

## 六、备份文件去重（用于清理决策，非执行记录）

`~/.dsh/profiles/desktop/` 下 `.bak-*` 共 7 个，md5 比对：

| 文件 | md5 | 与当前关系 |
|---|---|---|
| `cordis.patch.yml` | `5a49d3cc…` | 当前本体 |
| `.bak-preproxy-20261204-164405` | `5a49d3cc…` | **与当前完全相同**（无信息量） |
| `.bak-scrapling-20261204-163248` | `3dbeebbb…` | Scrapling 方案未实施 |
| `.bak-noso360-20261204-164102` | `ca227cc1…` | 已被后续覆盖 |
| `.bak-js-20261204-164909` | `4278df3f…` | 最近一次可回滚点 → 保留 |
| `.bak-final-20261204-162053` | `8a84b0db…` | 含 so360 旧方案 → 保留 |
| `.bak-20261204-161426` | `eb640656…` | 首次改动前 → 保留 |
| `.bak-20261204-154440` | `e4fe71da…` | 唯一原始状态 → 保留 |

判定口径：仍可能用于回滚的备份默认归「建议保留」；与当前逐字节相同或对应方案已废弃的才列为可删。`/tmp` 下上轮的测试包与脚本已被系统清理（`ls` 确认不存在），无需处理。清理须用户确认后执行。

## 七、未验证项（不得声称已验证）

- **代理关闭场景**：fake-ip DNS 使 `en0` 无法路由，无法构造真实无代理环境 → 标注「未验证」。
- **Tavily 免 key 429**：本轮未复现（`free_search_test` OK），仅为历史结论。
- **firecrawl**：已从 `allowedEngines` 移除；TUN 下 `proxyFingerprint()` 读环境变量恒为 `"|||||||"`，6h 冷却永不重置 → 不修。
