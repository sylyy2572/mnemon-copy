---
id: "85d94079-0255-4601-aabb-71e6c62c0f97"
title: "彻底卸载 DSH 原生 bundle 插件（dsh-mobile-plugin 实测）：停用≠卸载、lockfile 与市场 state 的残留点"
description: "以 dsh-mobile-plugin 0.5.160 为例的完整卸载路径与验证清单：plugin_manager 停用只摘 bundle 注册、package.json 依赖需手删、pnpm-lock 需重装重建、.dsh-market/state.json 的 installTimes 需手清，以及不带插件名前缀的配置文件（relay.json / read-receipts.json）如何靠 mtime 聚类找出。"
status: "active"
created_at: "2026-12-04T15:00:09.638Z"
updated_at: "2026-12-04T15:00:09.638Z"
content_hash: "9fbc589e2d57d954ed11d45ca7aea3d555e091da96829cbe48f05321ecd8374e"
source_paths:
  - "~/.dsh/profiles/desktop/package.json"
  - "~/.dsh/profiles/desktop/pnpm-lock.yaml"
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/.dsh-market/state.json"
session_ids:
  - "mnemon-review-v1-5d535657-0976-46d6-9298-5b095cc9309e"
memory_body_ids:
  []
---

# 彻底卸载 DSH 原生 bundle 插件（dsh-mobile-plugin 实测）

场景：`~/.dsh/profiles/desktop` 装了 `dsh-mobile-plugin@0.5.160`（另带两个平台二进制子包），用户反馈不好用，要求「删掉，配置文件也删掉」。DSH 进程当时未运行。

相关文档：通用回滚核验清单见 `011de8dc-1f29-46be-a258-e3903cc89097`（`remove_bundle` 路径与「命中字符串≠本次创建」判定口径）；全盘残留审计与 mv-备份流程见 `3466f644-8a13-4746-87b0-2f55a3d07d69`；MCP 类插件残留见 `e362ceb9-cbc4-47aa-b4bd-da7d52cfc486`。

## 一、关键结论：停用 ≠ 卸载

走 DSH 原生接口 `plugin_manager`（`set_bundle` / `enabled: false`）返回：

```json
{"stage":"enable","target":"dsh-mobile-plugin","enabled":false,"changed":true,"application":"applied"}
```

它只做两件事：摘掉运行时注册、把该项从 `package.json` 的 `dsh.profile.bundles` 数组移除。**实测随后 `dependencies` 里的版本号仍在，`node_modules` 三个包（28 MB）原封不动。** 因此「删掉」必须手工补齐下面四层。

## 二、四层清理清单（按命中顺序）

| 层 | 具体位置 | 本次处理 |
|---|---|---|
| 包体 | `profile/node_modules/dsh-mobile-plugin`、`dsh-mobile-shell-darwin-arm64`、`dsh-mobile-tailcat-darwin-arm64` | 7.8 + 5.4 + 15 MB 全删 |
| 声明 | `profile/package.json` 的 `dependencies` 一行（bundles 已由停用自动摘除） | 手删该行 |
| 索引 | `profile/pnpm-lock.yaml`（36 条 mobile 记录） | 在 profile 下重跑 `pnpm install` 重建，lockfile 复检为 0 条 |
| 市场状态 | `profile/.dsh-market/state.json` 的 `installTimes` 数组 | 手动移除 `dsh-mobile-plugin` 键，先备份为 `state.json.bak` |

注：停用操作**不会**顺带更新 lockfile 与市场 state；这两处是「配置删干净了但列表里还看得见」的常见原因。

## 三、不带插件名前缀的配置文件（最容易漏）

`~/.dsh/` 根目录下 9 个文件属于该插件，但其中 3 个名字里没有 `mobile`：

- 有前缀：`mobile-device-profile.json`、`mobile-plugin-first-run.json`、`mobile-gateway-devices.json.gateway.json`、`mobile-empty-sessions.json`、`mobile-empty-workspaces.json`、`mobile-stats.json`（64 KB）
- **无前缀**：`relay.json`、`relay-device-credentials.json`、`read-receipts.json`

所以「全盘 grep 插件名」不能作为清理完备的判据。可行口径：按 `~/.dsh` 根目录文件的 mtime 聚类——本次 9 个文件的 mtime 全部落在插件活动窗口内（11-23 20:35 ~ 12-04 22:56），而同期其他 `~/.dsh` 内容时间更早。删除前先备份到 `~/Desktop/<plugin>-backup-<ts>/`（含 `package.json`、`pnpm-lock.yaml`、`cordis.patch.yml`、`state.json.bak` 与全部插件配置）。

## 四、验证口径

卸载后逐项确认为 0/空：`package.json` 引用、`cordis.patch.yml` 匹配（本插件从未写入该文件，全程为 0）、`node_modules` 包目录、`~/.dsh` 根目录文件、`pnpm-lock.yaml`、市场 state。另加 `package.json` JSON 合法性检查与 bundles 计数（18 → 17）。

## 五、旁证：删缓存不影响应用内自带运行时

同轮清掉的 `~/.cache/codex-runtimes`（1.21 GB）只是外部缓存副本；`/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex` 仍在，功能不受影响。此类「App 内自带 + 用户目录缓存」双份结构的缓存可安全删除，但删前应确认内置副本存在。

## 六、遗留待确认

- `.dsh-market/state.json` 中 `billion-context` 仍标 `disabled`，但包体早已不存在；是否顺手清记录需用户确认。
- 若重启后插件列表仍显示 mobile，怀疑 `dshmarket` 有独立缓存，需再查。

## 证据来源

`~/.dsh/profiles/desktop/{package.json,pnpm-lock.yaml,cordis.patch.yml,.dsh-market/state.json}`、`~/.dsh/profiles/desktop/node_modules/`、`~/.dsh/`（9 个插件配置文件）、`/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`；清理日志 `~/Desktop/dsh-cleanup-log-20261204-225747.txt`。
