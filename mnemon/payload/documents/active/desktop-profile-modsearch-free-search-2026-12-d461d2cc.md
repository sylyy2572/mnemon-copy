---
id: "d461d2cc-0855-44a3-bd2d-8c9b06bef2cc"
title: "desktop profile 搜索插件迁移执行记录：卸载 modsearch、free-search 定稿配置与引擎实测（2026-12）"
description: "本机 desktop profile 已完成从 @liustack/modsearch 到 dsh-free-search 的搜索迁移：卸载方式与核验点、cordis.patch.yml 最终配置值、各引擎实测结果（bing zh-CN 返回 0 条、ddg 不可达、arxiv 429）、生效需重启的接缝限制与 read_page 功能损失。"
status: "active"
created_at: "2026-12-04T08:00:48.045Z"
updated_at: "2026-12-04T08:00:48.045Z"
content_hash: "ba3410265637fbfd38e6b0dcbca083021b144095fcd6689482180f5474ed1068"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/package.json"
  - "~/.dsh/profiles/desktop/node_modules/dsh-free-search"
  - "~/.dsh/profiles/desktop/.plugin-manager/logs"
session_ids:
  - "mnemon-review-v1-2795ae36-1f12-45b4-a709-7ecf8a99338d"
memory_body_ids:
  []
---

# desktop profile 搜索插件迁移执行记录（2026-12-04）

迁移已在本机执行完成：卸载 `@liustack/modsearch`，`dsh-free-search` 成为唯一 web 搜索 provider，并重写其配置。选型依据与两者对比见文档 `c9dbd482-b000-439b-9f36-1c058a14395d`；插件卸载的残留核验口径见 `011de8dc-1f29-46be-a258-e3903cc89097`。本文只记录**执行后的确定状态与实测数据**。

## 一、卸载 modsearch

- 唯一途径 `plugin_manager remove_bundle @liustack/modsearch` → `applied, exitCode 0`。
- 核验通过：`profile/package.json` 的 `dependencies` 与 `dsh.profile.bundles` 均无该项；`node_modules/@liustack/` 整目录消失；`cordis.patch.yml` 内 `modsearch` 命中数为 0。
- `dsh-free-search` **早已安装**（`node_modules/dsh-free-search` 存在），此前 `web_search` 由 modsearch 提供，故返回措辞是 "Firecrawl returned…"。删掉 modsearch 后搜索主链路自动落到 free-search。

## 二、cordis.patch.yml 最终配置（`~/.dsh/profiles/desktop/cordis.patch.yml`）

| 键 | 新值 | 说明 |
|---|---|---|
| `provider` | `exa` | 原为 `bing`（实测 0 结果，见下） |
| `bingMarket` | `zh-CN` | 保留 |
| `fetchProviderTakeover` | `false` | 保住本地 `http` 抓取（免费、不限次、拿得到真实状态码） |
| `allowedEngines` | 12 个：`exa, tavily, keenable, firecrawl, parallel, bing, anysearch, deepseek-tools, baidu-html, so360, sogou, toutiao` | 原 44 个全开 |
| `fallbackOrder` | `exa → tavily → keenable → firecrawl → parallel → bing → anysearch` | 原 31 个 |
| `zhPool` | `exa, bing, anysearch` | 原池含无 key 的 baidu/aliyun，运行时被跳过 |
| `enPool` | `exa, tavily, keenable` | 三个均实测可用 |
| `disabledTools` | 无 | |
| `platforms` | 14 | |

`baidu-html / so360 / sogou / toutiao` 保留在 `allowedEngines` 但不进回退链，仅显式点名才跑；实测这四个在本网络下都能出中文结果。

备份：`~/.dsh/profiles/desktop/cordis.patch.yml.bak-20261204-154440`（回退直接覆盖）。

## 三、引擎实测（`free_search_test` + 手动 curl）

- `exa` OK（最快档 600–850ms，能直接命中 3GPP Portal Work Item 与 arXiv）；`tavily` / `keenable` / `firecrawl` OK。
- `bing` OK 但**对技术查询返回 0 条**，三种 market 均试过都是 0 → 这是本次把 provider 从 bing 换成 exa 的直接原因。
- `ddg` DISABLED，且本网络 `curl https://duckduckgo.com` 返回 `000`（不可达）→ 原配置里 `ddg / ddg-lite / searxng` 等"免费兜底"全部是死的。
- `advanced_search(timeRange="month")` 正常返回带日期结果。
- `domain_search`：`crossref` 200（~1.1s，返回带 DOI 文献）、`openalex` 200（~1.0s）；`arxiv export` 返回 **429**（对方限流，非配置问题，会自行恢复），且 `domain_search(arxiv)` 在 25s 超时两次。

## 四、生效条件与已知损失

- **需重启 DSH 才能完全生效**：配置写在 `cordis.patch.yml`，插件已热加载新配置（引擎测试与搜索已按新配置跑），但 web 接缝的 provider 选择在进程启动时确定。重启后在新会话确认。
- 功能损失：`read_page` 随 modsearch 一起消失。替代：`research`（多源抓取+证据包）、`web_fetch`（原始正文）。若确实需要"读一页并聚焦某问题"，可只把 modsearch 装回并设 `searchProvider: false`，不影响 free-search 接管搜索。

## 五、取证口径备忘

- 排查 `searchProvider` 时：`~/.dsh` 下除 `storages/` 缓存与 `rewind-snapshots/` 外无独立 settings 文件，实际落点只有 `profile/cordis.patch.yml`；对 `package.json` 与 `cordis.patch.yml` grep `modsearch` 计数为 0 即为干净。
- 判断"配置是否仍是我们的"：读 `provider`、`fetchProviderTakeover`、`allowedEngines` 三处即可，无需全量 diff。
