---
id: "bbda035a-a2fd-4eba-acf7-4f28f5688b70"
title: "dsh-mnemon 自动同步（auto backup）从未触发的根因取证：初始 graph 用 process.cwd() 读不到工作区 sync-git.json（2026-12-04）"
description: "DSH/mnemon 插件自动备份调度器永不排期的根因链路与取证：初始 runtime graph 的 workspaceRoot 为 undefined→退化为 process.cwd()→读取不存在的 hash 目录→autoBackupMinutes 恒为 0；含 last-run.json 停摆、39 vs 19 档案差异、复制配置会覆盖镜像的风险警告，以及手动同步/改 storageScope/外部定时任务三种方案的代价对比。"
status: "active"
created_at: "2026-12-04T15:05:41.311Z"
updated_at: "2026-12-04T15:05:41.311Z"
content_hash: "9ab6693bc131642d954aa499efd89bd2bb5603a893178b941ce029f664714644"
source_paths:
  - "~/.mnemon/workspaces/3338f4475d7102f92b6c8da69125c3629bede1ae4b745008727580ba0aa1baa8/state/sync-git.json"
  - "~/.mnemon/workspaces/3338f4475d7102f92b6c8da69125c3629bede1ae4b745008727580ba0aa1baa8/documents/active"
session_ids:
  - "mnemon-review-v1-c4d957ce-0f22-4f3a-a31e-35deb822ec49"
memory_body_ids:
  []
---

# 现象

用户反馈「自动同步不好用」：界面里 `autoBackupMinutes` 已设为 60、`syncEnabled: true`、仓库/分支配置正常，但数据长期不同步。

实测证据（2026-12-04）：

| 项目 | 状态 |
|---|---|
| `autoBackupMinutes` 配置 | 已是 60 分钟 |
| `syncEnabled` | true |
| `last-run.json` | 停在 11-30 07:28 UTC（约 5 天前） |
| 本地 documents/active | 39 个 |
| 镜像（payload/documents/active） | 19 个 |
| 仅在本地存在的新档案 | 20 个（均为 12-04 生成） |
| runtime `memories.json` 差异 | live count=0 / mirror count=0（无差异） |
| DSH 日志 | `~/.dsh/profiles/desktop` 下无 sync 相关错误日志（无失败痕迹，说明根本没执行） |

结论：数据在正常增长，同步链路本身没有报错，是**调度器一次都没排期**。

# 根因链路（源码级）

1. 插件启动时创建**初始 runtime graph**：`createRuntimeGraph(config, void 0, extensions)` —— `workspaceRoot` 是 `undefined`。
2. 当前 `storageScope: "workspaces"`，于是退化为 `workspaceStorageId(resolve(undefined ?? process.cwd()))`。
3. DSH 主进程的 cwd 不是用户工作区：`ps` 实测显示 `pid=632/633/644 cwd=/`；`lsof` 输出显示 `.../.dsh/profiles/desktop`（两处证据不完全一致，但都不是 `/Users/lyysoniubi/Documents/test`）。`/` 的 sha256 = `8a5edab2…fea0f1`，`~/.mnemon/workspaces/8a5edab2…` **目录不存在**（已 `ls` 确认 No such file or directory）。
4. 真正的数据目录是 `~/.mnemon/workspaces/3338f447…baaa8`（= `/Users/lyysoniubi/Documents/test` 的 sha256），`sync-git.json` 在这里的 `state/` 下。
5. 自动备份调度器 `MnemonAutoBackupScheduler` 绑定 `runtime.sync`（liveProxy → `current` graph），`readSettings()` 读的是 `current` 的 sync settings store → 指向那个不存在目录的 `sync-git.json`。
6. `MnemonSyncSettingsStore.read()` 在文件不存在时返回 `defaults()`，其中 `autoBackupMinutes: 0`；异常也被 `catch` 成 `{minutes: 0}`。
7. `schedule()` 末尾 `if (minutes <= 0) { this.nextRunAt = undefined; return; }` → **永不排期**。

关键代码位置（DSH 实现 checkout 的 bundle 内，参考行号）：

- `createRuntimeGraph(config, void 0, extensions)`（插件初始化，约 20520 行区段）
- `MnemonRuntime.forWorkspacePath()` 约 7768 行；`cwd()` 走 `forWorkspacePath(cwd)` 约 7741 行
- `swap(next)` / `applyAutoBackup(graph)` 约 7631–7668 行；`syncEnabled` 变更触发 `autoBackup.refresh()` 约 20553–20556 行
- `syncEnabled: z.boolean().default(false)` 约 741 行
- `MnemonSyncSettingsStore.defaults()/read()`（autoBackupMinutes 默认 0）

# 为什么界面改配置无效

用户在界面改的 60 分钟写在 `3338f447…/state/sync-git.json`（正确工作区）。调度器读的是 `8a5edab2…`（不存在）。改多少次都不生效。

历史上少数成功同步（11-23 两次、11-30 一次）都是用户在同步页面**手动操作**触发——那条路径走 `forWorkspacePath(真实路径)`，读对了配置。

另有两个叠加特性：调度用 `setTimeout`（非 launchd/cron），DSH 进程退出即丢失计时；`schedule()` 开头 `if (this.stopped || this.running || this.timer !== void 0) return;` 意味着残留的 timer/stopped 标记会让后续 `refresh()` 不再排期。

# 危险做法（必须警告用户）

**不要**把 `sync-git.json` 复制到 `8a5edab2…` 目录。看似能让调度器开始排期，但 `push()` 会从那个**空目录**导出 payload 再推 GitHub——存在把真实镜像覆盖成空白的风险。

# 可选方案与代价

| 方案 | 做法 | 代价 |
|---|---|---|
| A（当时推荐） | 在同步页点「立即同步」，先消化 20 个积压档案并验证链路 | 需用户偶尔手动点；不解根本问题 |
| B | 把 `storageScope` 改为 `global`，初始 graph root 变成存在的 `~/.mnemon` | 数据布局要迁移（39 个档案在 workspaces/3338…/documents，global 读 `~/.mnemon/documents`）；破坏"按工作区隔离"的既有设计 |
| C | 向插件作者反馈 bug | 根治但不可控 |

外部定时任务（launchd/cron）方案在当时**未验证**：`mnemon` CLI 没有 `sync` 子命令（`mnemon sync` → unknown command），可用命令里只有 `store`/`import`/`receipt`/`web` 等，因此"定时调用 mnemon 同步"这条路尚不成立，需要另找入口（例如调用插件的同步 API 或包装导出 + git push）。

# 未闭环的部分

- 用户尚未确认手动同步是否成功；`last-run.json` 与 GitHub commit 是否更新**未验证**。
- 上述根因链路是静态读源码 + 目录取证推断，**没有**在运行中的调度器上打断点确认它实际绑定哪个 graph。
- DSH 主进程 cwd 的两份证据（`ps` = `/`，`lsof` = profile 目录）不一致，两者都指向"非工作区目录"，但精确值待定。
