---
id: "e8e4dfe0-141b-44d7-9bc3-fb6636f9a919"
title: "DSH desktop profile 运行时生效判定与 cordis.patch.yml 悬空块清理（clawd-bridge / mcp-connector 实测 2026-12）"
description: "两个插件的删除实测（plugin_manager remove_bundle + cordis.patch.yml 悬空块 + 市场 state）、改后代码是否真的生效的判定方法（host pid 启动时间 vs 文件 mtime、base bundle 的 hmr root: []），以及用备份校验和逐字节还原本地改动；含一处关于 free-search chainEnabled 影响面被夸大的更正。"
status: "active"
created_at: "2026-12-06T16:16:51.405Z"
updated_at: "2026-12-06T16:16:51.405Z"
content_hash: "141fe8b4b7aee00d4abbb12c970887708bc8e6dcf0e5b1e2e7719cc5db50367a"
source_paths:
  - "~/.dsh/profiles/desktop/package.json"
  - "~/.dsh/profiles/desktop/pnpm-lock.yaml"
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/.dsh-market/state.json"
  - "~/.dsh/backups/profile-cleanup-20261206-223257"
  - "~/.dsh/backups/free-search-fix-20261206-223127"
session_ids:
  - "mnemon-review-v1-389c2b7f-3391-480e-881a-d1ad1bd67c4f"
memory_body_ids:
  []
---

# DSH desktop profile：删除两个插件 + 判定改动是否真的生效

场景：审计报告列出「不产生任何功能」的两项后，用户只要求删除 `@dsh-external/dsh-clawd-bridge` 与 `dsh-mcp-connector`，**明确不修** free-search 的 bug，并要求把此前对 free-search 的临时改动还原。本文记录可复用的操作与判定口径，卸载层级清单见 `85d94079-0255-4601-aabb-71e6c62c0f97`、`011de8dc-1f29-46be-a258-e3903cc89097`、`d461d2cc-0855-44a3-bd2d-8c9b06bef2cc`。

## 一、删除路径与实测层级

| 目标 | 处理 |
|---|---|
| `@dsh-external/dsh-clawd-bridge` | 走 `plugin_manager remove_bundle`：bundles 17→16、`dependencies` 13→12（原为 `link:` 指向 `~/.clawd/...`）、`pnpm-lock.yaml` 3 处→0、`node_modules/@dsh-external/`（软链 + 空 scope 目录）删除、运行时 entry 235→234 |
| `dsh-mcp-connector` | 包体与依赖早已干净；清理点在 `cordis.patch.yml` 的悬空块（13 行，含指向第三方 jsdelivr 的 `catalogUrl`）、`.dsh-market/state.json` 的 `installTimes` 记录 |

要点：

- **Desktop profile 由 Electron 独占管理**，`dsh plugin` CLI 会拒绝操作，必须用 `plugin_manager`。
- **「包已卸载但 patch 文件仍留悬空条目」是常见残留**：每次启动打一条 loader warning。删块后要复核 YAML 解析通过、顶层条目数变化（本次 18）、相邻的 `insert` 块完好（`insert ids: mcp-scrapling` 仍在，scrapling MCP 未受影响）。
- 用户资产边界：`~/.clawd/`（约 72 KB）属 Clawd on Desk.app 自身配置，插件删除**不要**顺带清理它。

## 二、改完的代码是否真的生效（本轮最有价值的判定）

现象：改 `~/.dsh/profiles/desktop/node_modules/dsh-free-search/lib/{index,client}.js` 后，功能测试照常通过，但这只证明「没改坏」，**不能证明新代码已加载**。

判定方法（不依赖进程内省）：

1. 取 host 进程启动时间：`ps -o lstart= -p <pid>`（本次 pid 70219，启动于 20:01）。
2. 取被改文件 mtime（本次 22:31）。
3. **mtime 晚于启动时间 ⇒ 运行中的是旧代码。**

配套事实（来自 `@deepseek-ai/dsh-hmr` 文档与 base bundle）：

- base bundle 的 `hmr` 条目默认 `root: []`，即**不监视源码文件**；profile 层未覆盖时不会因文件改动而热重载。
- Plugin Manager 操作会触发 profile 重组并替换「磁盘上已改动的插件文件」，但这条路径需要一次真实的重组动作，不能假定自动发生；`lib/*.js` 原地改动在 `root: []` 下不可观测。
- 结论：**修改已安装插件的构建产物，必须重启 host 才生效**；验证前先确认 pid 未变。

## 三、还原本地改动的口径

- 改前先备份到 `~/.dsh/backups/<purpose>-<ts>/`，还原后逐个 `shasum -a 256` 与备份比对，而不是靠「看起来恢复了」。本次 `index.js ed12bf25…`、`client.js 4b700a57…` 与备份逐字节一致。
- 还原后清掉临时验证脚本，避免工作区/`/tmp` 留痕。

## 四、一处更正：不要夸大 chainEnabled 的影响面

先前报告称「20 个引擎会被 multi 兜底链复活」，属**把 `fallbackOrder`（31 项）与 `DEFAULT_CHAIN_ENABLED`（11 项）混为一谈**。实测：当 `allowedEngines` 白名单已配置（本例 6 个：exa、tavily、keenable、parallel、bing、ddg）时，旧代码与新代码算出的兜底链完全相同，**当前配置下该 bug 无实际影响**；差异只在用户显式配置 `chainEnabled` 时出现（旧代码忽略该配置）。`serper` 的 `timeRange` → `tbs` 恒空是独立且真实的 bug。

教训：评估配置类 bug 的影响面时，要同时套用「默认值 → 用户配置 → 白名单过滤」三层，再下结论；模拟未应用白名单时得出的数字不可用。

## 五、收尾

- 配置文件合法性：`cordis.patch.yml`、`package.json`、`.dsh-market/state.json` 均解析通过；`list_plugins` 显示目标 entry 已消失、其余插件仍 `active`。
- 备份保留：`~/.dsh/backups/profile-cleanup-20261206-223257/`（package.json / lock / patch / market state）、`~/.dsh/backups/free-search-fix-20261206-223127/`（free-search 原始文件）。
- 遗留：运行中的 host 启动于配置改动之前，改动需重启 DSH 后完全生效。
