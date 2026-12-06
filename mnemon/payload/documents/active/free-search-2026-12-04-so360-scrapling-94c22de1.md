---
id: "94c22de1-f73a-419a-8bf1-d48a1a2f973b"
title: "free-search 第三轮复核（2026-12-04 定稿）：so360 结论反转、链外引擎不执行的缺陷、代理分场景评估与 Scrapling 联动结论"
description: "在 176c81e9 之上的第三轮实测复核：so360 稳定但链接加密不可引用故移除（推翻上轮\"唯一可靠中文引擎\"结论）、fallbackOrder 自定义时池内链外引擎永不执行、TUN 下 proxyFingerprint 恒空致 Firecrawl 冷却不重置、无代理场景不可验证故放弃 !!js 分场景配置、Scrapling 与 free-search 无联动接口且能力不互补、免费额度 key 推荐。"
status: "active"
created_at: "2026-12-04T08:50:56.759Z"
updated_at: "2026-12-04T08:50:56.759Z"
content_hash: "0093be60f924dedbbd56547a6dddbb08ec194596ec3777e790ffa2a1a1e958b7"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/node_modules/dsh-free-search"
session_ids:
  - "mnemon-review-v1-d9af97fa-15bf-494e-8f75-64e11a7b77b2"
memory_body_ids:
  []
---

# free-search 第三轮复核（2026-12-04）

前两轮见 `176c81e9-2cd2-41ed-ace6-eecf9f4a1784`（第二轮定稿）与 `d461d2cc-0855-44a3-bd2d-8c9b06bef2cc`（迁移执行）。本文只记录本轮**新增与推翻**的结论，冲突时以本文为准。

## 一、推翻上轮结论：so360

第二轮把 `so360` 判为「唯一可靠中文引擎」并放入 `zhPool`。本轮复测：

- 稳定性成立：中文查询 6/6 次均返回结果。
- **真正致命问题**：返回的是 `so.com/link?m=` 加密跳转链，`curl -L` 跟随后仍停在 `so.com/link` 自身，**拿不到真实 URL，无法引用**。

→ 已从 `allowedEngines` 与 `zhPool` 移除。理由从「会触发验证码」（错误）改为「链接不可用」。

同批移除：`deepseek-tools`（按次计费）。补回 `ddg`（本轮实测可用）。

## 二、插件行为缺陷（两条，与注释/直觉不符）

1. **`fallbackOrder` 有自定义值时，只有链上引擎会被调用。** 源码 `enabledEngines` 的 `hasCustomFallbackOrder` 分支决定：把引擎放进 `zhPool`/`enPool` 却不在 `fallbackOrder` 里，它**永远不会执行**。上轮正因此让 `so360` 实际未被调用。
   → 定稿要求：`fallbackOrder` 必须与 `allowedEngines` 完全一致；已加不变量断言（每个 allowedEngine / zhPool / enPool 成员都在链上）。

2. **`proxyFingerprint()` 在 TUN 下恒为 `"|||||||"`。** 它读的是环境变量，而 TUN 是路由层接管（见 `176c81e9` 的判定口径），没有代理环境变量。后果：Firecrawl 的 6 小时冷却**换代理节点也不会重置**，与其注释「换代理配置视为换了出口」的承诺不符。想用 Firecrawl 只能配 `FIRECRAWL_API_KEY`。

## 三、代理分场景配置：可行但放弃

- 机制确实存在：patch 支持 `!!js`，在 `with(ctx)` 内 `eval`，`process.env` 可见（已验证 `typeof process !== 'undefined'` 为 true），三态切换可正确解析为数组。
- **踩坑**：把 `!!js` 写在 YAML 数组项里会得到嵌套数组；表达式必须是**整个值**。
- 放弃理由（实测）：
  - 本机 fake-ip DNS 使 `en0` 无法路由（`--interface en0` 全部 000），**无法真实验证「代理关闭」场景**，任何无代理测试仍走 TUN。
  - 用真实 IP 绕过 DNS 后测：`bing` 302、`tavily` 200、`exa/keenable/parallel` 404（host 可达），`ddg` 10s 超时不可达。即两套配置的可用集合几乎一致，切换只增减 `ddg`，而 `ddg` 有反爬。
- 最终：**改回静态列表**（`!!js` 全部移除，仅文件头注释保留该词），不再维护两套引擎列表。若将来需无代理环境，改用插件原生支持的 `DSH_FREE_SEARCH_DEFAULT=bing`。
- 期间还验证了「直连 Bing 可用」是误判：那次测试实际仍走 TUN。

## 四、Scrapling 联动：不做

- **无接口**：free-search 的 fetch provider 是封闭实现，唯一外部注入点是 `CONTROLLED_STUBS`（测试用），不读 `ctx.tools`，没有让 MCP 工具接管的钩子。
- **能力不互补**：同一失败页（知乎问题页）free-search 403，Scrapling 的 `make_request` 与 `browser_fetch_once` 也 403。free-search 能抓的（Reddit / HN / x.com / Instagram / LinkedIn / 3GPP）Scrapling 同样能抓，无净增益。
- **唯一独有能力**：`browser_fetch_once` 可处理个别 JS 渲染 / SSL 证书疑难页（`verify: false`）。属一次性调用场景，不值得改配置。

## 五、定稿配置（`~/.dsh/profiles/desktop/cordis.patch.yml`）

```
provider               = exa
bingMarket             = ""
allowFakeIpCidrs       = ["198.18.0.0/15"]
fetchProviderTakeover  = false
fetchProviderForce     = false
searchProxy            = ""
browserFetch           = true
cacheTtl               = 5
multiMaxEngines        = 3
multiMinSources        = 2
keylessFirst           = false
poolPolicy             = "off"
safeSearch             = "off"
allowedEngines         = exa,tavily,keenable,parallel,bing,anysearch,ddg
fallbackOrder          = exa>tavily>keenable>parallel>bing>anysearch>ddg
zhPool                 = exa,tavily,parallel
enPool                 = exa,keenable,parallel,tavily
disabledTools          = []   # 9 个工具全开
```

7 引擎 `free_search_test` 全通；12 项不变量断言全过（链上可达性、无 firecrawl、无 HTML SERP、无计费引擎、`bingMarket` 空、fake-ip 放行、抓取不接管、六类回退、缓存、池 ≥2 引擎）。

备份序列：`cordis.patch.yml.bak-161426` → `.bak-final` → `.bak-scrapling` → `.bak-noso360` → `.bak-preproxy` → `.bak-js-20261204-1648*`（最后一次为 `!!js` 实验，已被静态列表覆盖）。回退：`cp cordis.patch.yml.bak-js-20261204-1648* cordis.patch.yml` 的上一档即 `.bak-preproxy`。

## 六、免费额度 key 参考（无需信用卡优先）

| 引擎 | 免费额度 | 需信用卡 |
|---|---|---|
| Keenable | 100,000 请求/月 | 否 |
| Tavily | 1,000 credits/月 | 否 |
| Exa | $10/月（约 2,500 次 Lite） | 否 |
| Serper | 2,500 次（一次性） | 否 |
| Brave | $5/月（约 1,000 次） | 是 |
| Jina | 10M tokens/新 key | 否（仅 Reader，不搜索） |

推荐顺序：Keenable（额度最大）→ Tavily（根治免 key 档 429）→ Exa（提额首选引擎）。

## 七、遗留风险

- 配置已热加载且引擎测试通过，但 `web` 接缝的 provider 绑定在进程启动时确定，**需重启**才能确认 `web_search` 完全接管。
- Tavily 免 key 档 IP 限流会出现瞬时 429；DDG 反爬恢复时间不定（45 秒不够，数分钟可以），故只垫链尾。
