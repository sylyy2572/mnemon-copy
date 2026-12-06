---
id: "176c81e9-2cd2-41ed-ace6-eecf9f4a1784"
title: "free-search 第二轮调优：TUN fake-ip 抓取链、bingMarket 致 0 结果与引擎质量矩阵（2026-12-04 定稿配置）"
description: "在 d461d2cc 迁移记录之上的第二轮复核与定稿：bingMarket=zh-CN 导致 Bing 恒 0 条的真因、TUN 模式 198.18.x.x fake-ip 触发 SSRF 拦截故需 allowFakeIpCidrs、九引擎质量矩阵（so360 为唯一可靠中文引擎）、DDG 反爬/baidu-html 封禁/searxng 全废的实测结论，以及 cordis.patch.yml 最终值与回退方式。"
status: "active"
created_at: "2026-12-04T08:22:32.652Z"
updated_at: "2026-12-04T08:22:32.652Z"
content_hash: "2d5e0043ff17465ebf21cc8f930ffc2f3f35939143bda428301a35b452e861f3"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "mnemon-review-v1-446794ea-35cb-494b-afb9-46759dece49c"
memory_body_ids:
  []
---

# free-search 第二轮调优（2026-12-04）

上一轮迁移与初版配置见 `d461d2cc-0855-44a3-bd2d-8c9b06bef2cc`（该文档记录的是 `bingMarket: zh-CN`、12 引擎的初版状态）。本文只记录本轮复核后的**新结论与定稿配置**，两者冲突时以本文为准。

## 一、两条上轮完全遗漏的根因

1. **`bingMarket: zh-CN` 是 Bing 返回 0 条的真因，不是网络问题。** 实测 `zh-CN` 对任何查询（含纯英文技术查询）都返回 0 条；置空 `""` 后英文查询立即正常。上轮"bing 对技术查询 0 条 → 换 exa"的判断方向对，但归因错了。
2. **TUN 全局代理下 DNS 返回 `198.18.x.x` fake-ip，被 free-search 的 SSRF 守卫判定为内网地址，导致抓取链 100% 失败。** 必须配置 `allowFakeIpCidrs: ["198.18.0.0/15"]`。

   实测对照：
   - `allowFakeIpCidrs: []` → `SSRF blocked: example.com resolves to private address 198.18.6.183`
   - `allowFakeIpCidrs: [198.18.0.0/15]` → example.com 200/367B、3gpp.org 200/67204B

## 二、代理生效方式的判定口径（不是环境变量代理）

```
env | grep proxy          → 无
scutil --proxy            → 只有 FTPPassive，无 HTTP/HTTPS
netstat -rn               → default + 128.0/1 指向 utun6 (198.19.0.1)
lsof -iTCP -sTCP:LISTEN   → 无代理端口监听
DNS html.duckduckgo.com   → 198.18.6.216 (fake-ip)
```

结论：代理在**路由层**接管，shell、插件进程、所有 `fetch()` 自动走代理。所以 `searchProxy` 保持空字符串即可，不需要显式代理配置。这条也解释了"没开代理不可用、开了就可用"的现象。

## 三、引擎质量矩阵（三类查询：英文技术 / 中文 / 英文通用）

| 引擎 | 英文技术 | 中文 | 英文通用 | 判定 |
|---|---|---|---|---|
| **exa** | 5/t5/1218ms | 5/t5/1223ms | 5/t5/408ms | ✅ 唯一三类全通且全带标题 → 首选 |
| **tavily** | 5/t5/4813ms | 5/t5/2967ms | 5/t5/1845ms | ✅ 全通，但免 key 档有 IP 限流（实测 429 两次） |
| **keenable** | 5/t5/1126ms | **0** | 5/t5/354ms | ⚠️ 中文 0 条 |
| **parallel** | 5/t5/1716ms | 5/t5/1914ms | 5/t5/835ms | ✅ 全通 |
| **bing** | 5/t5/1622ms | **0** | 5/t5/385ms | ⚠️ 中文 0 条 |
| anysearch | 5 | — | — | ✅ 但曾 ECONNRESET |
| deepseek-tools | ✅ | — | — | ✅ 凭据中心有 key |
| **so360** | — | ✅ 6 条，稳定 | — | ✅ **唯一可靠中文引擎** |
| baidu-html | — | ✅ 10 条 | — | ❌ 连发 3 次即被封（IP 冷却约 10 分钟） |
| sogou | — | ❌ 直接 bot-wall | — | ❌ |
| wechat | — | 恒 0 条 | — | ❌ |
| toutiao | — | 3 条但跑题 | — | ❌ |
| firecrawl | ❌ | ❌ | ❌ | ❌ 当前代理出口硬封，6h 冷却 |
| searxng | ❌ | ❌ | ❌ | ❌ 6 个公共实例全失败（429 / invalid JSON / abort，42.7s 全超时） |

**DDG 反爬特征**：单次查询正常（EN 1745ms/912ms，ZH 816ms 且确实返回中文结果），但连续 5 次全部 `anti-bot challenge`；冷却 45s 不够，冷却数分钟后仍被封锁。`ddg-lite` 同样脆弱（首次 19.5s 超时）。→ 只能垫在回退链末尾，不可作为默认依赖。

## 四、`off` 值的引号问题（配置健壮性）

`poolPolicy: off` / `safeSearch: off` 在 PyYAML 下会被读成布尔 `False`，但 DSH 实际用的是 js-yaml（YAML 1.2），`off` 保留为字符串，语义不变。为避免其他工具误读，最终写成带引号的 `"off"`。

判断依据：用**真实解析器**验证，而不是用 python 的 yaml 猜。

## 五、定稿配置（`~/.dsh/profiles/desktop/cordis.patch.yml`）

```
provider              = 'exa'
bingMarket            = ''
allowFakeIpCidrs      = ['198.18.0.0/15']
fetchProviderTakeover = False
cacheTtl              = 5
multiMaxEngines       = 3
multiMinSources       = 2
safeSearch            = "off"
poolPolicy            = "off"

allowedEngines = exa, tavily, keenable, parallel, bing, anysearch, ddg, so360, deepseek-tools   (9 个)
fallbackOrder  = exa > tavily > keenable > parallel > bing > anysearch > ddg
zhPool         = exa, tavily, parallel, so360
enPool         = exa, keenable, parallel, tavily
```

改动理由：
- `allowedEngines` 12→9：移除 firecrawl（硬封）、baidu-html（易封）、sogou/wechat/toutiao（不可用），新增 so360。
- `zhPool` 移除中文 0 条的 keenable 与易封的 baidu-html，加入中文可用的 parallel，并纳入 so360。
- `enPool` 把 tavily 降到末位（会 429）。
- `multiMaxEngines` 0(不限)→3，`multiMinSources` 1→2：避免并发打爆免费额度，跨源验证才有意义。
- `fetchProviderTakeover` 保持 `false`：本地 http 不经过 SSRF 守卫、免费不限次、拿得到真实状态码；若开启接管，`fs-quality-fetch` 反而需要 `allowFakeIpCidrs` 才能工作。

**未改动**：`fallbackOn`（六类全开）、`keylessFirst: false`、`blockedDomains: []`、`platforms`(14)、`disabledTools: []`、`fetchPrefer: exa`、`browserFetch: true`、`searchProxy: ""`。

备份：`~/.dsh/profiles/desktop/cordis.patch.yml.bak-final-20261204-162*.yml`（另有 `.bak-20261204-161426`、`.bak-20261204-154440`）。回退：`cp cordis.patch.yml.bak-20261204-161426 cordis.patch.yml`。

## 六、验证结果

| 测试项 | 结果 |
|---|---|
| `free_search_test` | exa/tavily/keenable/parallel/bing/anysearch 全 OK；ddg 仍 bot-wall |
| 3GPP 技术查询 | ✅ TS 21.918 NR_NTN_enh、IEEE 论文、arXiv 均命中 |
| 中文查询 | ✅ 中英文混合结果，含 C114 论文 PDF、alphaXiv 中文页 |
| 时间过滤 | ✅ `timeRange=month` 返回带日期结果 |
| 多引擎并发 | ✅ `enginesUsed: [keenable, exa, parallel]`，`seen in` 标注正常，失败回退有提示 |
| 抓取链路 | ✅ 3gpp.org 200/67KB，iTecSpec 正文完整 |
| 回退链 | ✅ baidu-html 被封时自动回落 exa 并提示 |

## 七、遗留风险

- **仍需重启 DSH 才能完全生效**：配置已写入且引擎测试/搜索按新配置跑通，但 web 接缝的 provider 选择在进程启动时确定。
- Tavily 免 key 档 429 属 IP 限流，配 key 可解；否则考虑降到 `parallel` 之后。
- DDG 反爬恢复时间不确定，不宜作主引擎。
- Firecrawl 是否恢复取决于代理出口节点。
