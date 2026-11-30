---
id: "e362ceb9-cbc4-47aa-b4bd-da7d52cfc486"
title: "把 Scrapling 从 dsh-mcp-connector 迁到 dsh-mcp-manager-plus（实测流程与坑）"
description: "MCP server 从 connector 迁移到 mcp-manager-plus 的完整流程：serverName 全局唯一导致的先删后加顺序、plus 的 patch 行格式与 HTTP 接口、connector 卸载与残留清理、最终验证结果。"
status: "active"
created_at: "2026-11-30T07:05:11.698Z"
updated_at: "2026-11-30T07:05:11.698Z"
content_hash: "4417b11b94e37c4a78e7ab3b3dedb598ce75f40b5922e2c72931c34e7b28c6b9"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/package.json"
session_ids:
  - "mnemon-review-v1-aa9dc1bb-40c8-4861-af64-ac6ecbc8f205"
memory_body_ids:
  []
---

# Scrapling 从 dsh-mcp-connector 迁到 dsh-mcp-manager-plus（实测）

> 前序：`6b9e8dcd-4f4e-4874-8f88-d8926b42de75`（Scrapling 接入 DSH 的两条路径与安装）、`fb5b5522-3b44-4850-b0c0-9ea7ec930e43`（disable_resources 提速；文末记录当时是用 connector 的 `custom-scrapling` 注册的）、`42958a3c-e5bd-446e-a00a-2dcf2095c08a`（磁盘占用审计）。本篇记录把该 server 从 connector 换成 mcp-manager-plus 托管的新结论，替代前序文档中"用 connector 注册"的做法。

## 为什么必须先删后加（核心坑）

两个插件管理的是同一个标识符：

- `dsh-mcp-connector`：用自己的 storage（`~/.dsh/storages/mcp_connector.json`）记录连接，`cordis.patch.yml` 不改。
- `dsh-mcp-manager-plus`：直接写 `cordis.patch.yml`，行 id 为 `mcp-<serverName>`，行名固定 `@deepseek-ai/dsh-mcp-client`。

而模型侧工具命名空间 `mcp__<serverName>__*` 是**全局唯一**的。同一个 `serverName`（如 `scrapling`）同时存在于两边会撞名。

**正确顺序：先在 connector 里 disconnect 旧连接 → 再用 plus 添加 → 最后卸载 connector。** 反过来先加 plus 会立刻和仍在生效的 connector 连接冲突。

一般性规则：以后装多个 MCP 管理类插件时，`serverName` 必须全局唯一，不可两套并存。

## plus 写出的 patch 行（Desktop profile 实测）

追加到 `~/.dsh/profiles/desktop/cordis.patch.yml` 末尾：

```yaml
- insert:
    - id: mcp-scrapling
      name: "@deepseek-ai/dsh-mcp-client"
      config:
        serverName: "scrapling"
        transport: "stdio"
        command: "/Users/lyysoniubi/.venv/scrapling/bin/scrapling-mcp"
```

要点：plus 只管理**带 `config.serverName`** 的行；`config` 里除表单建模的字段外，`normalizeConfig` 会把已有但表单未建模的键原样透传（`lib/index.js:1288` 附近），编辑不会静默丢配置。写入走 `commit()`：先按 schema 校验候选文档，再 `writeFileSync` 临时文件 + `renameSync` 原子替换，失败则拒绝写入（`writeCancelled`）。写入串行化（`writeQueue`），避免并发读-改-写交错。

## plus 的 HTTP 接口（可直接 curl，不必点 GUI）

前缀 `API_PREFIX = '/mcp-manager-plus'`：

| 路由 | 方法 | 用途 |
|---|---|---|
| `/servers`、`/refresh` | GET / POST | 列出/刷新（含 `patchPath`、`writable`、每 server 的 `live.phase`/`toolCount`） |
| `/save` | POST | 新增或编辑一行 |
| `/toggle`、`/restart`、`/remove`、`/bind`、`/import` | POST | 启停、重启、删除、项目绑定、导入 |

`/save` 最小入参：`{serverName, transport: "stdio"|"streamable-http", command | url, args?, env?, cwd?, headers?}`；编辑既有行时用 `originalName` 指定原行。实测返回 `{"ok":true,"action":"created","id":"mcp-scrapling", ...}` 并立刻回带完整 state。

## connector 侧的清理（卸载后别忘残留）

停用只解绑 bundle，不删依赖。彻底卸载后确认三处都干净：

1. `package.json` 的 `dependencies` 去掉 `dsh-mcp-connector`（`remove_bundle` 的 `packageResult` 里能看到 pnpm 移除记录）。
2. `bundles` 数组去掉该包；`node_modules/dsh-mcp-connector`（约 5.8M）随之消失。
3. 用户数据与日志：
   - `~/.dsh/storages/mcp_connector.json`（实测 503K，含 catalog/snapshots 缓存）
   - `~/.dsh/storages/mcp_connector_grants_v1/`（空目录）
   - `~/.dsh/profiles/desktop/.plugin-manager/logs/`（436K）

删除前先确认 `connections: 0`、`grants: 0`，只剩 `catalog`/`snapshots` 缓存，才可安全清空。

Desktop profile 由 Electron 独占管理，插件增删走 GUI 的插件管理（`enable`/`remove` 两阶段，`application: "applied"`），不要手改 `package.json`。

## 迁移前备份与回滚

改动前把 `cordis.patch.yml`、`mcp_connector.json`、`package.json` 复制到 `~/.dsh/backup-mcp-migration-<时间戳>/`。迁移验证通过后，含 connector 数据的那几份可删，只保留 `cordis.patch.yml` 快照用于回滚。

## 最终验证（实测通过）

- plus 列表：`scrapling | stdio | 挂载=True phase=active 工具=17`
- 17 个工具全部注册（`make_request`、`browser_fetch_once`、`browser_actions`、`browser_screenshot`、`browser_extract`…）
- `make_request` 抓 `quotes.toscrape.com` 的 `.quote .text` → 10 条
- `browser_fetch_once` 加 `disable_resources:true` 抓 `/js/` 渲染页 → 10 条
- 顺手排除一个误判：`example.com` 的 `<h1>` 用现有选择器语法取不到，与迁移无关，换站点即验证成功。

## 附带结论

- 迁移前 Scrapling 在 connector 里显示 `host-tools-pending`（状态未知）；改由 plus 托管后为 `active`，该问题随之消失。
- plus 支持**项目绑定**（`/bind`）：绑定后仅在指定目录的会话里可见，可减少 `mcp__scrapling__*` 常驻 schema 的 token 开销（17 个工具约 16.6k token/轮，见前序文档实测）。

## 操作文件位置

- 补丁层：`~/.dsh/profiles/desktop/cordis.patch.yml`（plugs 行、plus 行、`insert` 的 mcp 行都在这一个文件里）
- plus 绑定：`~/.dsh/profiles/desktop/plugin-data/dsh-mcp-manager-plus/bindings.json`
- plus 实现：`~/.dsh/profiles/desktop/node_modules/dsh-mcp-manager-plus/lib/index.js`（常量在同目录 `client.js`：`MCP_CLIENT_PACKAGE`、`ROW_ID_PREFIX = 'mcp-'`）
