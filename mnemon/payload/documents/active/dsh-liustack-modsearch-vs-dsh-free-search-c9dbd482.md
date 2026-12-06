---
id: "c9dbd482-b000-439b-9f36-1c058a14395d"
title: "DSH 搜索插件二选一：@liustack/modsearch vs dsh-free-search（本机实测对比与迁移注意）"
description: "本机 desktop profile 下 @liustack/modsearch 与 dsh-free-search 的定位、引擎、上下文成本、共存机制（单一 searchProvider 接缝）对比，含推荐结论与迁移/卸载踩坑。"
status: "active"
created_at: "2026-12-04T06:31:59.189Z"
updated_at: "2026-12-04T06:31:59.189Z"
content_hash: "5c39b937a4d64974319fb20eb162246b38de5c1e100fa2161f90c647ff25c7e6"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/node_modules/@deepseek-ai/dsh/lib/index.js"
session_ids:
  - "mnemon-review-v1-d8e23c21-f74e-4bda-a6e6-b3e4f53c10ea"
memory_body_ids:
  []
---

# DSH 搜索插件二选一：modsearch vs dsh-free-search

调研对象：本机 desktop profile 已装的 `@liustack/modsearch@5.10.17`，与候选的 `dsh-free-search@0.9.96`（GitHub `DDDMUC/dsh-free-search`，1.9k stars）。结论基于 README、npm 包内 `lib/` 源码与 `modsearch doctor` 实跑。

## 一、能一起装吗：技术上能，但同时只有一个真正生效

- DSH 的 web 接缝（web seam）只有**一个** `searchProvider` 字段。两个插件都只是往这个接缝注册 provider，谁生效完全由该字段决定，不是「谁先装谁赢」。
- modsearch 的 bundle 层在 profile patch 中把 `searchProvider` 显式固定为 `modsearch`；free-search 的接管逻辑是「**仅在未设置或仍是官方默认值时**」才抢占，看到 `modsearch` 视为「用户显式选过」，只打 WARN 后退出。
- 因此两者共存 = free-search 的搜索能力完全闲置，但它的 **9 个工具 schema（约 2.4k 字符描述）+ 一段动态系统提示词 + 侧栏入口 + 斜杠命令照样加载**，纯占上下文。

## 二、定位与能力差异

| 维度 | modsearch（已装） | dsh-free-search |
|---|---|---|
| 定位 | 替换 `web_search` 背后的 provider，保留 dsh 原生引用卡片 | 多引擎搜索 provider + 一整套检索工具 |
| 引擎 | Firecrawl / Keenable / You.com 免 key，另可配 Tavily、Exa 等 | 44 个引擎，免 key 档多（Bing 中文、DDG、AnySearch、SearXNG、豆包、百度千帆…） |
| 额外工具 | `x_search`、`read_page` | `advanced_search`（时间过滤）、`multi_search`、`research`、`domain_search`（arXiv/Crossref/OpenAlex/Semantic Scholar/PubMed）、`platform_search`（GitHub/V2EX/B站/知乎/Reddit/HN）、`video_search`、`cache_search`、`weather`、`free_search_test` |
| 上下文成本 | 2 个工具 schema | 9 个工具 schema（描述合计约 2405 字符）+ 动态系统提示词段（`free-search:engines`，order 500） |
| 配置面 | `~/.modsearch/config.json`，与 CLI 共用；另有设置卡片 | 插件页独立设置页，引擎白名单 / 回退链 / 语言池可调 |
| 维护活跃度 | 5.10.17，2026-11-25 发布，1.1k stars | 0.9.96，2026-12-02 发布，1.9k stars |
| 卸载风险 | 需清掉 profile 里的 `searchProvider: modsearch` | 接管后会把 `searchProvider` 写成 `ddg`；卸载前不清掉会让所有搜索报 `provider "ddg" is not registered` |

## 三、本机实测状态（2026-12）

- desktop profile 中为 `@liustack/modsearch@5.10.17`；`modsearch doctor` 显示 Firecrawl / Keenable / You.com 三档免 key 全部 `READY`，搜索可用。
- 但引擎面窄：默认 Firecrawl，每月约 1,000 credits 且**按 IP 计**。
- `x_search` 依赖的 grok CLI 未安装（doctor: `grok-cli not set`），该工具实际处于「降级到网页搜索代答」状态，即 modsearch 的独占优势目前等于没有。

## 四、推荐

面向「中文时效检索 + 论文/代码源占比高」的使用画像：**换 free-search 作唯一搜索插件**。
理由：`advanced_search` 支持 `3d`、`2026-07-01` 这类时间过滤；`domain_search` 直查 arXiv/Crossref/Semantic Scholar/PubMed；`research` 一次产出带出处的证据包——这三项 modsearch 都没有，而 modsearch 独占的 `x_search` 因缺 grok CLI 形同虚设。
代价：每次请求多约 2.4k 字符工具描述 + 一段提示词；中文 HTML SERP 引擎（百度/搜狗等，默认关闭）易撞验证码。

若舍不得 `read_page`：两者都留但明确分工——profile 的 `cordis.patch.yml` 里给 modsearch 行加 `searchProvider: false`（只留 `x_search` / `read_page`），web 行指向 `searchProvider: ddg` 交给 free-search。

## 五、迁移与踩坑

1. **装法**：desktop profile 只能用应用内「添加插件」对话框，填包名 `dsh-free-search`（npm 包带预构建 `lib/`）。**不要填 GitHub 地址**——从仓库装拿不到构建产物。CLI 会拒绝 desktop profile。
2. **抓取会被顺带接管**：当前 `fetchProvider` 为 `http`（本地抓取，免费不限次）；free-search 会把它改成自己的 `fs-quality-fetch`（直连 → exa → firecrawl → crawl4ai）。要保留本地抓取就把 `fetchProviderTakeover` 设为 `false`，或显式固定 `fetchProvider: http`。
3. **卸载顺序**：卸 modsearch 前先把 web 行的 `searchProvider: modsearch` 改掉或删除，否则报 provider 未注册；同理将来卸 free-search 前要清掉它写入的 `ddg`。
4. patch 行会整体替换目标行的 `config`，同一行需保留的值必须全部重写，改完跑 `--dump-config` 校验。

## 六、证据来源

- `~/.dsh/profiles/desktop/cordis.patch.yml`（modsearch bundle 行、`searchProvider` 固定值）
- `~/.dsh/profiles/desktop/node_modules/@deepseek-ai/dsh/lib/index.js`（`composeInjectedPrompt`、`systemPrompt.section({ name: "free-search:engines", order: 500 })`、各工具 `name:` 注册点）
- modsearch 包内 `README`、`lib/index.js`、`lib/client.js`、`lib/prompt_i18n.js`（工具与提示词字符统计）
- free-search 包内 `lib/prompt_i18n.js`、`lib/index.js`、`package.json`（peerDependencies 与 engines）

相关文档：desktop profile 的插件回滚与残留核验见 `011de8dc-1f29-46be-a258-e3903cc89097`。
