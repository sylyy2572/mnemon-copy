---
id: "011de8dc-1f29-46be-a258-e3903cc89097"
title: "DSH 插件安装后的彻底回滚清单（desktop profile 实测残留点）"
description: "回滚一次 DSH 插件安装需要动到的全部位置与判定方法：profile package.json/pnpm-lock/符号链接/plugin-manager 日志/tmp，以及哪些\"命中字符串\"其实是噪音；附 cordis.patch.yml 被模型切换改写的排查结论。"
status: "active"
created_at: "2026-12-02T16:53:57.982Z"
updated_at: "2026-12-02T16:53:57.982Z"
content_hash: "73d601e57eac43484c64697df105930f447258603b8cf2a64246a1b4fa1f63d4"
source_paths:
  - "~/.dsh/profiles/desktop/package.json"
  - "~/.dsh/profiles/desktop/pnpm-lock.yaml"
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.dsh/profiles/desktop/.plugin-manager/logs"
session_ids:
  - "mnemon-review-v1-88c4c7b7-362a-40b1-8a72-7ea9982a39db"
memory_body_ids:
  []
---

# DSH 插件安装后的彻底回滚清单（desktop profile 实测残留点）

场景：用 `install_bundle` / `plugin_manager` 装了一个本地插件（本例 `@local/dsh-liquid-glass`，工作区 `~/Documents/test/dsh-liquid-glass/`），事后要求「恢复到对话开始前的状态」。结论：`remove_bundle` 只还原配置与包管理侧，**文件系统与日志侧仍需手工核验**。

## 一、必须核验的位置（按实测命中顺序）

| 位置 | 本对话是否由安装产生 | 处理 |
|---|---|---|
| `~/Documents/test/dsh-liquid-glass/` | 是（整个插件源码目录） | 整目录删除 |
| `profile/package.json` 的 `dependencies` | 是 | `remove_bundle` 自动清；用 grep 复核 |
| `profile/pnpm-lock.yaml` | 是 | 同上，`remove_bundle` 后 grep 无残留 |
| `profile/node_modules/@local/dsh-liquid-glass` | **是（符号链接）** | `rm` 只删链接本身；`@local/` 目录本身早于对话（内含既有 `open-design-mcp`），**不可删整目录** |
| `profile/.plugin-manager/logs/operation-*/` | 是（安装与移除各生成一个） | 按**目录 mtime + 内容含插件名**双重确认后删除；其余 operation 日志属历史，勿动 |
| `/tmp/<自定义前缀>-*`、`/tmp/dsh-*-probe/` | 是（验证脚本/HTML） | 删；注意**探针脚本目录容易漏**，要按 `find /tmp -newermt <对话开始>` 兜底 |
| 工作区既有文件（如 `.DS_Store`、无关 png） | 否 | 保留；mtime 变化只是 Finder 刷新，字节数不变即可 |

`profile/cordis.patch.yml`、`cordis.yml`、`pnpm-workspace.yaml` 在本次安装/移除全流程中**未被写入**，但也要 grep 一次以防插件 patch 落盘。

## 二、看似残留、实为噪音（不要删）

- `.dsh-market/discovery-*.json[.journal]`：插件市场兼容性索引。出现同名第三方包（本例 `dsh-liquid-glass`、`@istarry/dsh-ui-liquid-glass`、`dsh-theme-liquid-glass`）是索引里有同名词条，**早于本次对话数周**，与安装无关。
- `.dsh/rewind-snapshots/session-<id>/`：DSH 自动快照，记录的是本次对话自己的编辑过程。
- `.dsh/storages/session_projcache/sessions/*.json`：会话投影缓存，即对话记录本身。
- `.dsh/.workbuddy-*.json`：宿主心跳/活动类运行数据。

判定口径：**「字符串命中」≠「本次创建」**。必须用「创建/修改时间 vs 对话起始时间」+「能否由本次安装路径解释」两重证据。

## 三、harness 安装本体

用 `find <app 安装目录> -newermt <对话开始>` 应为空命中，`app.asar` 的 mtime 应保持原样；这是「harness 零改动」的硬证据。

## 四、踩坑：回滚期间 `cordis.patch.yml` 被第三方改写

复查发现 `profile/cordis.patch.yml` 变小 350 字节（73187 → 72837），且 `agent-default-model.provider` 从 `workbuddy-global` 变成 `workbuddy`，修改时间 00:46:54 —— **早于 `remove_bundle`（00:47:31）**，时间线证明不是移除操作造成的；同窗口内 `cordis.yml` 也在 00:45:14 被 DSH 重写。

推断（未取证）：会话内发生模型切换时，相关插件改写了 `agent-default-model` 这一行。教训：

- 回滚前先记下这些配置文件的**字节数 + mtime + 关键行快照**，否则事后无法区分「自己删的」和「别的组件改的」。
- 发现非己方改动**不要擅自还原**，报告差异并让用户确认。

## 五、顺序建议

1. 记录基线（各配置字节数/mtime/关键行、`Config.listConfigs` 结果）。
2. `plugin_manager remove_bundle`（唯一官方途径；Desktop profile 由 Electron 独占管理，**不要手改 `package.json`**）。
3. 删符号链接 → 删插件目录 → 删本对话 operation 日志 → 删 `/tmp` 临时物。
4. 复核：`Config.listConfigs` 返回 `entries: []`；三处配置 grep 无残留；`find -newermt` 只剩已知噪音；无关文件（`open-design-mcp` 链接、`cat_sea_butterflies_v3.png`）完好。

相关文档：MCP 类插件卸载的残留清单见 `e362ceb9-cbc4-47aa-b4bd-da7d52cfc486`（connector 的 `storages/mcp_connector.json` 等）。

## 证据来源

`~/.dsh/profiles/desktop/{package.json,pnpm-lock.yaml,cordis.patch.yml,cordis.yml}`、`~/.dsh/profiles/desktop/node_modules/@local/`、`~/.dsh/profiles/desktop/.plugin-manager/logs/`、`~/.dsh/storages/`、`/tmp/`。
