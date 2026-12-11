---
id: "979c9cef-26d6-4d32-860b-3e61c68e62ee"
title: "DSH 第三方插件全面审计（13 个插件）：完成度分级、真实缺陷与配置隐患"
description: "desktop profile 下 13 个第三方 DSH 插件的只读审计结论：4 个完全实现、7 个有实质缺口、2 项不产生功能；含 dsh-rewind 从未触发、connect-trae 令牌导出与签到死锁、workbuddy 静默改写 prompt、archive-manager 悬空 API、cordis.patch.yml 两处配置隐患与 120 条路由统计。"
status: "active"
created_at: "2026-12-06T14:13:51.612Z"
updated_at: "2026-12-06T14:13:51.612Z"
content_hash: "da19f34d0140f60b0c19ababd779596276c59ef9b75d7191a5fb8cd4cda09561"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/package.json"
  - "~/.dsh/profiles/desktop/node_modules"
session_ids:
  - "mnemon-review-v1-093d7d66-4ff5-4775-a713-5f218d9ab4d2"
memory_body_ids:
  []
---

# DSH 第三方插件全面审计（13 个插件）

场景：`~/.dsh/profiles/desktop` 下装了 13 个第三方插件（合成约 235 个 loader entry），要求「逐插件核实文档声称的功能是否真的实现」。全程只读：未改动任何文件、配置或插件状态。审计方式为 13 个并行子审计 + 主 agent 对高风险结论逐条回源码复核，最终产出 `~/Documents/test/DSH插件全面审计报告.md`。

相关既有文档：卸载/回滚口径见 `85d94079-0255-4601-aabb-71e6c62c0f97` 与 `011de8dc-1f29-46be-a258-e3903cc89097`；MCP 侧残留与 `mcp-manager-plus` 接口见 `e362ceb9-cbc4-47aa-b4bd-da7d52cfc486`、`bcfc1b05-fee2-4b26-9f30-6943d42d3b56`。

## 一、总体结论

代码完成度普遍远高于社区平均。真正的问题不是「有没有写」，而是三类：

1. **文档与实际不符**（能力被夸大，或副作用未披露）；
2. **与官方能力重复**（装了但不产生净收益）；
3. **配置文件里的两条故障隐患**（见第五节）。

## 二、完全实现（4 个）

| 插件 | 核实口径 |
|---|---|
| `dsh-prompt-enhance` | 10 项声称功能全验，源码零 TODO，安全边界最严 |
| `dshmarket` | 76 个模块零死代码；更新 API 文档与实现一致（`/dsh-market/api/v1/capabilities` 返回 `schema: dsh-market/update-api/v1`、`features.restart=false`；`POST restart` 被拒为 `self-restart is disabled for this host`） |
| `dsh-free-search` | 44 个引擎全部注册（`lib/index.js` 与 `lib/mcp_engines.js` 各 39 条 distinct 引擎 import，含 zhihu 共享模块），9 个工具本会话实测全部可用 |
| `dsh-context` | 15 条路由 + 5 个 UI 面全实现 |

## 三、有实质缺口（7 个）

### 3.1 `dsh-rewind-plugin`：上线以来从未真正执行过

- 扫 151 个会话日志，`dsh-rewind` 标记命中 **0 次** —— commit 路径一次都没触发，即「功能存在但从未被验证过」。
- 三个高危点叠加：
  1. 客户端超时 `TIMEOUT_MS = 8e3`（`lib/client.js:1352`，三处 `AbortSignal.timeout`）**小于** host 侧最坏耗时（`QUIESCE_TIMEOUT_MS = 5e3` 的等待 + 实际回退），会出现「界面报失败、实际已回退」；
  2. restore 覆盖前不备份；
  3. preview 丢失 `plan.failed`，与实际执行结果不一致。
- 正面：全文件无 `delete`、symlink 防护完整。

### 3.2 `dsh-connect-trae`：签到死锁 + 令牌导出缺口

- `.trae-auto-checkin.cn.json` 中 `deviceBlocked: true`，代码当天直接 return，**既无解除按钮也无后台探活**，只能等跨日自然恢复。
- `/plugins/dsh-connect-trae/transfer` 的 `export` 分支：`loopbackOrigin()` 在 **`Origin` 头缺失时直接 return true**，实测不发 Origin 头 POST 返回 200 并原样吐出 accessToken/refreshToken；带恶意 Origin 才 403。等于本机任意进程可读取活跃令牌。修复方向：缺 Origin 不应等同可信，至少要求 `Sec-Fetch-Site` 或一次性 token。
- 旁证：同族 `dsh-connect-workbuddy` 的 loopback 判定**缺少 `Host` 比较**，trae 的实现里已专门注释说明为何要加，说明该缺陷在两处版本间不同步。

### 3.3 `dsh-connect-workbuddy`：会静默改写用户 prompt

- 向上游注入零宽空格、插入「中性头」人设行以绕过指纹匹配；`channelPerturbation` 默认 `"failure"`（失败时启用）。
- 功能上有效，但 README 只写「可能失效」，未披露「会改你的字节」，属文档缺口而非代码缺陷。

### 3.4 `@michengai/dsh-archive-manager`：调用了已被官方移除的 API

- 客户端仍引用 `diagnoseSessionCaches`（`lib/workspace.js:110`、`lib/workspace.js:656`、`lib/cache-rebuild-contract.js:32`），而插件自身 1.1.11 更新日志已声明移除 `diagnoseSession` / `repairSession` 与 `session-repair` 模块、缓存改为官方按需重建。属残留死代码，调用即失败。

### 3.5 其余三处（缺口较轻）

- `dsh-better-sidebar`：15 条路由，`/sidebar/archive` 等路由实现完整，但归档发现/整理逻辑与官方归档队列存在重复实现。
- `dsh-mcp-manager-plus`：行 id 生成规则为 `mcp-` + serverName（`lib/patch.js:37` `ROW_ID_PREFIX`），与用户手写的 `mcp-scrapling` 直接撞名（见第五节）。
- `dsh-free-search` 的两处逻辑缺陷：引擎凭据资格过滤时机（应在并发上限之前，`#69 §2`）与池外兜底补跑链（`#69 §3`，`planTopUp` 达标即停但可能串行累加到分钟级），均在源码中定位并复核。

## 四、不产生任何功能（2 项）

- **`dsh-clawd-bridge`**：Clawd 已不运行（`runtime.json` 不存在、端口全闭、无进程），bridge 完全空转且**零日志**，故障不可观测。
- **`dsh-mcp-connector`**：包已于 2026-11-30 卸载，但 `cordis.patch.yml:2415` 仍留有悬空行，每次启动打一条 loader warning。

## 五、配置隐患（建议立即处理）

1. **`cordis.patch.yml:2536-2540` 的 `searchProvider: ddg`**：free-search 作者在注释里用整段文字解释过为何删除该模式；恢复后一旦插件被禁用，`web_search` 会整体不可用而非优雅降级。
2. **`cordis.patch.yml:2429` 的 `mcp-scrapling`**：与 `mcp-manager-plus` 的 `mcp-` + serverName 生成规则撞名，改 id 即可。
3. **`defaultPreset: danger-full-access`** 的机制不是 approval policy，而是 `permission-presets` 对每个新 session 钉死 `approval: never`。叠加 workbuddy 的每日签到/兑换与 mnemon 的空闲静默写记忆，等于**无人值守的自主写**——这是比单个插件缺陷更值得优先评估的一项。

## 六、路由与体积事实

HTTP 路由前缀注册数（实测）：`dshmarket` 57、`dsh-connect-workbuddy` 17、`dsh-context` 15、`dsh-better-sidebar` 15、`dsh-connect-trae` 12；`dsh-prompt-enhance`、`dsh-mcp-manager-plus`、`dsh-mnemon`、`@michengai/dsh-archive-manager`、`dsh-free-search` 在该次统计中为 0（各自的注册方式不同或统计口径未覆盖，报告正文另计为 120 条路由总量）。better-sidebar 客户端体积约 17 MB。

## 七、处置建议

- P0：修 trae transfer 的缺 Origin 分支；解除 trae 签到死锁（加解除入口 + 后台探活）；改 rewind 客户端超时与 restore 备份。
- P1：删 `searchProvider: ddg`、改 `mcp-scrapling` 行 id、清 `cordis.patch.yml:2415` 悬空行；workbuddy README 补副作用披露。
- P2：卸载 `dsh-clawd-bridge`、`dsh-mcp-connector` 残留；archive-manager 删死代码。
- 精简目标：13 个压到 6–7 个（保留 prompt-enhance、dshmarket、free-search、dsh-context + 按需的 sidebar/archive-manager）。

## 八、证据来源

`~/.dsh/profiles/desktop/{cordis.patch.yml,package.json}`、各插件包内 `lib/*.js`（含 `dsh-rewind-plugin/lib/client.js`、`dsh-connect-trae` 打包产物 `src/transfer.ts` 区段、`dsh-mcp-manager-plus/lib/patch.js`、`@michengai/dsh-archive-manager/lib/{workspace,cache-rebuild-contract}.js`、`dsh-free-search/lib/index.js`）、`~/.dsh` 下插件配置文件与会话日志（151 个）、运行时路由探测。完整报告：`~/Documents/test/DSH插件全面审计报告.md`。
