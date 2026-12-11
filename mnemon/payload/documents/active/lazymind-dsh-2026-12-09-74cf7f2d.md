---
id: "74cf7f2d-c538-4c61-bea6-406bb0ea1abe"
title: "LazyMind 彻底卸载记录（应用 + 数据 + DSH 集成，2026-12-09）"
description: "用户要求\"删干净\"LazyMind 的完整执行记录：文件清单与体积、分层执行顺序、cordis.patch.yml 残留与 web profile 文件引用插件两处坑、逐轮残留发现过程、YAML 校验，并标注集成实测文档已失效。"
status: "active"
created_at: "2026-12-08T16:05:51.030Z"
updated_at: "2026-12-08T16:05:51.030Z"
content_hash: "f54632cf7bd3526de40adf2d62f764cb07ac97d744bfcd5980fb7b98315ed84c"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-7885c1bf-c474-455f-9c25-ef229abd8cee"
memory_body_ids:
  []
---

# LazyMind 彻底卸载记录（应用 + 数据 + DSH 集成，2026-12-09）

场景：用户要求"帮我删除 lazymind 及相关所有文件夹，删干净点"。先做只读盘点，因涉及正在运行的 MCP 代理与约 984 MB 应用数据，向用户确认范围（用户选"全部卸载：应用+数据+DSH集成"）后执行不可逆删除。结果：所有 LazyMind 进程、文件、DSH 配置引用清除；两个 `cordis.patch.yml` 通过 YAML 校验。

相关文档：
- `cordis.patch.yml` 悬空块清理、`plugin_manager remove_bundle` 与"改动是否真的生效"判定：`e8e4dfe0-141b-44d7-9bc3-fb6636f9a919`
- 原生 bundle 彻底卸载四层清单（停用≠卸载）：`85d94079-0255-4601-aabb-71e6c62c0f97`
- macOS 全局残留审计四重判定与 mv-备份流程：`3466f644-8a13-4746-87b0-2f55a3d07d69`
- DSH 第三方插件全面审计：`979c9cef-26d6-4d32-860b-3e61c68e62ee`
- **现已失效**：LazyMind × DSH 集成连通性实测 `5b2eb131-f139-46c6-9f61-6cf1440db369` —— 其描述的 MCP + 工作流面板已随本次卸载消失；本工具 create-only 无法归档，仍需后续单独处理。

## 一、执行顺序（可复用）

1. 只读盘点所有匹配项并列出，识别哪些正在运行、哪些是应用数据。
2. 涉及运行中 MCP 代理 + 大体积数据时，**先与用户确认删除范围**再动手。
3. 停进程：`SIGTERM` 停主程序及子进程，残留的 `lazymind mcp proxy` 用 `SIGKILL`，确认无残留进程。
4. 用官方 `plugin_manager remove_bundle` 移除 desktop profile 的 `@lazymind/dsh-workflow`（返回 `changed:true, application:applied`）。
5. 手工清理 `cordis.patch.yml` 残留（`plugin_manager` 不管用户 patch 层）。
6. 逐个打印待删路径的绝对路径并确认存在，再执行删除。
7. 多轮全盘扫描，逐轮清除新发现的残留，直到零命中。
8. YAML 合法性校验 + 生成清理报告。

要点：**先停进程再删文件**；当前 DSH 会话的 MCP 代理（`lazymind mcp proxy`）必须一并停止，否则既占用又会在文件删除后失效。

## 二、已删除的文件清单

| 类别 | 路径 | 备注 |
|---|---|---|
| 应用本体 | `/Applications/LazyMind.app` | 约 1.6 GB |
| 应用数据 | `~/Library/Application Support/LazyMind` | 约 984 MB，含知识库/工作流 |
| 应用数据 | `~/Library/Application Support/lazymind-desktop` | 约 61 MB |
| 应用数据 | `~/Library/Caches/LazyMind`、`~/Library/Logs/lazymind-desktop`、`~/Library/Logs/LazyMind`、`~/Library/Preferences/ai.lazymind.desktop.plist` | 缓存/日志/偏好 |
| 连接器与凭证 | `~/.lazymind` | 含 credentials、配对、连接记录、bundles、logs |
| 用户文档 | `~/Documents/LazyMind` | |
| 集成锁 | `~/.codex/.lazymind-integration.lock` | |
| DSH 配置备份 | `~/.dsh/profiles/{desktop,web}/cordis.patch.yml.lazymind-backup` | |
| macOS 最近使用 | `~/Library/Application Support/com.apple.sharedfilelist/com.apple.LSSharedFileList.ApplicationRecentDocuments/ai.lazymind.desktop.sfl3` | 易漏 |
| pnpm 缓存 | `~/Library/pnpm/store/v11/file+..+..+..+.lazymind+bundles+dsh-workflow-12ed0fa928241ee0.tgz` | 易漏 |
| 安装包 | `~/Downloads/LazyMind-macos-arm64-0.5.1-388474c8.dmg` | 盘点时已不在 |

## 三、关键坑

1. **`plugin_manager` 只管 bundle 声明，不管 `cordis.patch.yml` 用户 patch 层。** 连接器写入的 `mcp-lazymind` 客户端条目与 `lazymind-workflow-panel` 面板配置不会被移除；它们指向即将被删的 `~/.lazymind/connector-launcher/lazymind`，留着会导致 DSH 启动报错。desktop 与 web 两个 profile 都要逐条精确删除。
2. **web profile 的插件是按文件路径引用的**（`file:/Users/.../.lazymind/bundles/dsh-workflow-12ed0fa928241ee0.tgz`），源文件已删，无法用 `plugin_manager` 干净卸载；只能手删 `node_modules/@lazymind` 目录并清理 `package.json` 的 `dependencies` 与 `dsh.profile.bundles` 引用。
3. **残留是逐轮发现的**：第一轮清完主清单后，全盘扫描又发现 web profile 备份与 `~/Library/Logs/LazyMind`；再扫发现 web/desktop 的 `node_modules/@lazymind`、sfl3 最近使用记录、pnpm store 缓存 tgz；最后一轮才发现 Mnemon 项目笔记。故"删干净"必须多轮扫描至零命中，单次 grep 不足为据（呼应 `3466f644` 的四重判定口径）。
4. macOS `com.apple.LSSharedFileList` 的 sfl3 与 pnpm store 缓存是两处最易漏的非前缀残留。

## 四、验证结果

- 进程：`no LazyMind processes`。
- DSH profile 引用：desktop 与 web 的 `cordis.patch.yml`、`package.json` 均无 lazy 引用。
- YAML 校验：`desktop/cordis.patch.yml` 顶层 18 条、`web/cordis.patch.yml` 顶层 1 条，均解析通过，未损坏配置。
- 关键路径全部 `GONE`（`/Applications/LazyMind.app`、`~/.lazymind`、两个 Application Support 目录、`~/Documents/LazyMind`）。

## 五、遗留与建议

- 唯一保留：Mnemon 文档 `5b2eb131`（助手生成的历史排查笔记，非应用数据），内容已随卸载失效；须用户确认后归档（本 pass 的 create-only 工具无法归档）。
- 建议重启一次 DSH 让配置变更完全生效；新会话中不再出现 `mcp__lazymind__*` 工具。
