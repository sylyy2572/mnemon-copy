---
id: "7e9d197e-5dc5-4ded-a0b4-30bf32a04f94"
title: "Mnemon Git 同步（GitHub 备份）机制核对：载荷结构、内容与按工作区同步纠正"
description: "源码核对 DSH 记忆系统 Git 同步：GitHub 上 Mnemon Pack 的 manifest/checksums/payload 结构与内容、隐私边界、本地 state/sync 目录，并纠正“所有工作区合并成一份备份”的误解（实为按工作区各自导出）。承接 cb6bd015/466ab95d/6ace19f3。"
status: "active"
created_at: "2026-11-24T01:45:51.680Z"
updated_at: "2026-11-24T01:45:51.680Z"
content_hash: "04730ba4ce1cf1c13d9432e555517c774325246761b352aad466f40f7ff0d1f8"
source_paths:
  - "dsh-mnemon/lib/index.js"
session_ids:
  - "mnemon-review-v1-7d8f3e2e-871c-4dc9-9bbe-93a101c61480"
memory_body_ids:
  []
---

# Mnemon Git 同步（GitHub 备份）机制核对

## 背景与关联
用户询问：DSH 记忆系统同步到 GitHub（`sylyy2572/mnemon-copy` 的 `mnemon-sync` 分支 `mnemon/` 目录）的文件是什么、内容是什么、本地存在哪个文件夹；并追问"本地按工作区隔离、GitHub 是否把各工作区统一放一起"。以下为源码核对结论。承接文档 `cb6bd015-c45f-4de5-9dc2-7aba240248a2`（存储范围 vs 记忆空间范围/三空间方案）、`466ab95d-354c-4054-94b6-7f08fd70ed96`（技能市场/更新与自进化辨析）、`6ace19f3-6258-4eda-b7ec-4060e9c0c156`（其余配置项核对）。均为源码核对结论，未在本轮做配置变更。

## GitHub 上的载荷 = Mnemon Pack（Git 同步发布）
- 源码默认分支名 `mnemon-sync`、默认子目录 `mnemon/`，与用户仓库路径完全吻合。
- 目录结构：
  ```
  mnemon/                     ← 同步子目录（默认）
  ├── manifest.json           ← 清单
  ├── checksums.json          ← 校验和
  └── payload/
      ├── runtime/            ← memories.json / USER.md / MEMORY.md
      ├── documents/          ← index.json + active/*.md 或 archived/*.md
      └── memory-spaces/      ← registry.json + <空间ID>/mnemon.db
  ```
- 白名单 `allowedPayloadPath` 限定只有上述路径进入载荷（runtime 三文件、documents/index.json、active|archived/<档案>.md、memory-spaces/registry.json、<空间ID>/mnemon.db），档案文件名截断到 80 字符并加 ID 后缀。
- `manifest.json`：`format=mnemonpack`、`version=1`、`scope`、`exportedAt`、`source.plugin=dsh-mnemon` + `pluginVersion`、`components`、`summary`（各组件 files/bytes/items 统计）+ 同步扩展信息（分支、子目录、推送时间、机器标识）。
- `checksums.json`：`algorithm=sha256`、`files` 为每个载荷文件的 SHA-256。
- `exportPack` 流程：`collectExport` 收集载荷 → 生成 manifest/checksums → `zipSync` 打包；`stamp===true` 时写入机器标识并校验载荷。

## 内容与隐私边界
- **包含私有记忆**：运行时记忆、项目档案、记忆空间的全部内容都在里面，包括二进制 `mnemon.db`（长期记忆完整打包）。官方明确警告"备份仍包含私有记忆，请妥善保护"。
- **不包含**：技能管理/自进化数据（建议、测试用例、复盘读过的对话）不在备份内；已保存的 Provider 凭据（API Key 等）不会被导出。
- 同步的是可读文件——明文 Markdown/JSON + SQLite 数据库，**未加密**；仓库若为 public，任何人可见这些记忆内容。

## 本地目录
- `MnemonSyncSettingsStore.root = effectiveDataDir()`；`mirror() = join(directory(), "sync", "git")`（`directory()` 即 `<root>/state`）。
- 本地 Git 镜像（克隆仓库处）：`<存储根>/state/sync/git/`（含 `.git`）；同步配置：`<存储根>/state/sync.json`（分支、子目录、token、作者、autoBackupMinutes）。
- 集中存储·按工作区隔离时 `<存储根> = ~/.mnemon/workspaces/<工作区ID>/`，即：
  ```
  ~/.mnemon/workspaces/<工作区ID>/state/
  ├── sync.json
  └── sync/git/  （含 .git；内层 mnemon/ 与 GitHub 载荷一致）
  ```
- 若记忆空间范围改为全局共享，库本体在 `~/.mnemon/data/<空间>/mnemon.db`，同步时打包进 payload 再推送；GitHub 上的结构不因范围设置而改变。
- 本机定位命令：`find ~/.mnemon -type d -name git -path '*sync*' 2>/dev/null`；`find ~/.mnemon -name sync.json 2>/dev/null`。

## 关键纠正：同步按工作区进行，不是合并成一份（重要）
- 用户理解"本地按工作区隔离（一个根目录下各工作区各有运行时记忆/项目档案/记忆空间）"——**正确**（前提：记忆空间范围未改；改 global 后记忆空间提到 `~/.mnemon/data/` 全局共用，项目档案与运行时记忆仍按工作区）。
- 用户理解"GitHub 把各工作区记忆统一放一起"——**错误**，已纠正：
  - 同步的 `root` = 当前工作区的 `effectiveDataDir()`（每工作区各自算）；设置存 `<工作区>/state/sync.json`，镜像在 `<工作区>/state/sync/git/`；`exportPack` 从这个 root 导出。
  - **每个工作区各自导出一份 Mnemon Pack**（各有 manifest/checksums/payload），推到同步仓库；GitHub 只是分块载荷的远程存放处，不会揉成一份统一大记忆。
  - `mnemon-sync` 分支 `mnemon/` 里的 payload 是**某一个工作区那次同步**导出的内容（runtime + documents + memory-spaces），不是所有工作区合并。
  - 多工作区都配同步时会有多份载荷（不同子目录或分支/仓库，取决于 `repoUrl`/`branch`/`subdir`；一次同步写一个 `subdir`）。
- 辨认某份载荷属于哪个工作区：看 `manifest.json` 的 `source`/`exportedAt`/组件统计，以及 `payload/documents/` 里的档案标题。

## 相关文档
- `cb6bd015-c45f-4de5-9dc2-7aba240248a2`：存储范围 vs 记忆空间范围、三空间命名/路由。
- `466ab95d-354c-4054-94b6-7f08fd70ed96`：技能市场/更新与自进化辨析、四个范围下拉确认清单。
- `6ace19f3-6258-4eda-b7ec-4060e9c0c156`：项目档案范围/用户画像范围/主动记录/技能管理核对。

## 来源
- `dsh-mnemon/lib/index.js`（component dirs、`allowedPayloadPath`、`exportPack`、`MnemonSyncSettingsStore.mirror()`、`syncDirectoryParts`、按工作区 `effectiveDataDir()` 等相关片段）。
