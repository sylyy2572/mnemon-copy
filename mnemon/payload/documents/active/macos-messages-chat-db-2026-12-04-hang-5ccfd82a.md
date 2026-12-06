---
id: "5ccfd82a-c5d6-4209-9bdf-2939123ce451"
title: "macOS 信息（Messages）单会话卡死根因与 chat.db 孤儿记录安全清理实录（2026-12-04，含 hang 报告取证与触发器禁用流程）"
description: "macOS 信息单会话卡死的 hang 报告取证与自触发预览循环根因，含 chat.db 孤儿记录删除的守卫清单、触发器私有函数禁用/重建流程、备份与验证基线的执行实录。"
status: "active"
created_at: "2026-12-04T13:37:01.292Z"
updated_at: "2026-12-04T13:37:01.292Z"
content_hash: "1792561e6da8d5f44af8f8989f452aeb95591e33c3dae2c56279789d444695e8"
source_paths:
  - "~/Library/Messages/chat.db"
  - "~/Library/Logs/DiagnosticReports/Messages_2026-12-04-173655_*.hang"
  - "~/Library/Logs/DiagnosticReports/Messages_2026-12-04-204550_*.hang"
  - "~/Library/Messages/Caches/Previews"
session_ids:
  - "mnemon-review-v1-4328073b-18c7-4b1c-b573-cbe2e7ec6a95"
memory_body_ids:
  []
---

# 单会话卡死根因 + chat.db 孤儿记录安全清理（2026-12-04 实测）

本机 macOS 15.8.3（24H241）/ MacBookPro18,3 / M1 Pro / 16 GB。本文是 [只读诊断手册](48d44f37-ea3d-4eda-af4b-058405f68c17) 的**后续实证与执行篇**：那份手册把结论停在「渲染/解码问题，孤儿记录无害不必处理」，本轮用系统自带的 hang 报告推翻/细化了这两点，并记录了一次带完整守卫的删除执行过程。凡涉及删除的结论都以「用户明确确认 + 整库备份」为前提。

## 一、卡死根因：预览生成 → 通知 → 作废尺寸 → 重载（自触发循环）

决定性证据来自系统自己抓的 hang 报告（不是 sample 抽样）：

```
/Library/Logs/DiagnosticReports/Messages_2026-12-04-173655_*.hang   (卡 12.37 s)
/Library/Logs/DiagnosticReports/Messages_2026-12-04-204550_*.hang   (卡 11.78 s)
```

两份报告主线程堆栈出现同一条链，17:36 那份里 `generateOOPPreview` 重复出现 26 次：

```
CKMediaObject generateOOPPreviewForWidth:orientation:
  → postPreviewDidChangeNotifications            (预览生成完成，发通知)
    → CKTranscriptCollectionViewController previewDidChange:
      → unloadCachedSizeAndReloadChatItemAtIndexPath:   (作废已缓存尺寸)
        → reloadChatItemsAtIndexes:
          → updateTranscriptChatItems: / _handlePluginBreadcrumbingInChatItems:
            → 再次 configureCell → 又需要预览 → 回到第一步
```

要点：这是**自我触发的循环**，所以表现是「整窗卡死十几秒」而不是滚动掉帧；且缓存不会自愈（17:36 与 20:45 相隔 3 小时各卡一次，中间未恢复）。上一轮「冷缓存导致现场解码」只对了一半——真正杀手是**解码完成后的回调把布局缓存作废**，因此「等它解码完就好」不成立。

为什么只有该会话卡：列表每行只渲染 1 个极小缩略图，几乎不触发 `generateOOPPreview`；进入会话要一屏 89 个媒体，其中 86 个无预览缓存（`~/Library/Messages/Caches/Previews` 全库仅 4 个 `-preview.ktx`），于是每次进入都现场生成 → 每次都触发通知 → 每次都作废布局。附件越多、缓存越空，循环越久。

叠加因素（有证据，非主因）：
1. Live Photo 多帧解码 —— 堆栈出现 `CKAnimatedImageMediaObject savedAnimatedPreviewFromURL:forOrientation:` → `CKMultiFrameImage multiFrameImageFromOptimizedBitmapAtFileURL:`；该会话 31 个 `image/heic-sequence`（全库 32 个中 31 个在此）。
2. 插件气泡 breadcrumbing —— `_handlePluginBreadcrumbingInChatItems`；该会话独占全库 26/26 手写、4/5 DigitalTouch、4/4 FindMy，跨进程渲染拖慢每次重载。
3. 内存压力 —— 17:35 有一次 `JetsamEvent`（bug_type 298，`compressorSize: 65577`），是结果不是原因，但会放大卡顿。
4. 进入即自动滚底 —— `scrollToBottomAnimated:...insertedUnreadMessage:...` 出现 4~9 次，是循环的入口之一。

判读要点：**先看 hang 报告，再决定要不要 sample**。hang 报告给出的是完整主线程调用链与重复次数，比 sample 的占比统计更能定性「循环」还是「慢解码」。

## 二、可执行处置（按风险递增）

- **方案 3（零风险，先做）**：进入会话时打断自动滚底——先滚到列表顶部再点进会话，或进入后立刻 `Cmd+↑`。绕开 `scrollToBottomAnimated` 入口。
- **方案 1（低风险，可逆）**：重建预览缓存。完全退出信息 App → `mv ~/Library/Messages/Caches/Previews ~/Library/Messages/Caches/Previews.bak-<ts>`（**不删，只改名**）→ 重开 App → 手动进入该会话，**静置 1~2 分钟不要滚动**。成功判据：`find ~/Library/Messages/Caches/Previews -name "*-preview.ktx" | wc -l` 从 0 涨向接近 89，且进入不再卡死。回滚即把目录改回原名。
- **方案 2（治本但需删除数据）**：把该会话的视频（5 个 19.3 MB）与 17 张 12 MP 大图导出到桌面后从会话内删除，减少同时触发的预览数。必须先整库备份，且**恢复只能整库回滚、会丢备份后的新消息**——必须单独确认。
- **不建议**：关 iCloud 信息同步（影响面大、可能丢消息）、改「保留信息」为 1 年（全局生效，会删所有会话旧消息）、重建 chat.db（`quick_check = ok` 无理由）。

顺序建议：方案 3 → 方案 1 → 方案 2。

## 三、chat.db 孤儿记录清理：先纠正判断，再执行

**判断修正**：`attachment.filename IS NULL` 的 128 条**不是空壳**——对应 128 条消息 128 条都有文字内容和 `attributedBody`，只是 `chat_message_join` 链接丢失所以界面上不可见（时间跨度 2024-11 ~ 2026-06）。删除收益为 0（无磁盘文件、不可见数据不参与渲染，既不省空间也不提速），风险不为 0（删掉真实聊天文字）。因此必须把「收益/风险」摊给用户决策，而不是当清理垃圾顺手做。全库当时还有 1312 条孤儿消息（其中 484 条 handle 失效），128 条只是其中带 NULL 附件的那部分。

**删除前必须跑通的守卫**（任何一项不通过就回滚）：目标附件数、目标消息数、这些消息不属于任何 chat、无其他表引用（`deleted_messages` / `chat_recoverable_message_join` / `recoverable_message_part` / `message_processing_task` / `scheduled_messages_pending_cloudkit_delete` / `sync_deleted_messages` / `unsynced_removed_recoverable_messages` 全为 0）、无真实文件牵连（`filename` 全 NULL，且这些消息不挂任何非 NULL filename 附件）、无 tapback 引用目标（别的消息的 `associated_message_guid` 指向它们）、目标消息不在任何 thread（`thread_originator_guid` 引用为 0）。

**关键坑：DELETE 触发器调用 App 私有函数**。`attachment` 上有 `before_delete_on_attachment`（`before_delete_attachment_path(OLD.ROWID, OLD.guid)`）与 `after_delete_on_attachment`（`delete_attachment_path(OLD.filename)`），直接用系统 `sqlite3` 删除会报 `no such function`。已验证的可行做法：

1. 先导出全部 12 个触发器定义到文件（`attachment` 3 个 + `message` 7 个 + `message_attachment_join` 2 个）。
2. 在**同一个事务内** `DROP` 会调用私有函数的 9 个 DELETE 相关触发器 → 执行删除 → **立即原样 `CREATE` 回来** → 提交前校验行数与触发器总数（12）→ `COMMIT`。
3. 事后逐字比对触发器定义与备份：必须完全一致。

这样还避免了副作用：`add_to_sync_deleted_attachments` / `add_to_sync_deleted_messages` 会写云同步墓碑，而 128 条记录都带 `ck_record_id`，走原触发器可能波及 iCloud 其他设备。执行后 `sync_deleted_attachments` / `sync_deleted_messages` / `deleted_messages` 均为 0 即可证明未影响其他设备。

**执行与验证（实测）**：7 项守卫全 PASS；删除 join/attachment/message 各 128 行；提交前行数精确匹配预期（attachment 249→121、message 3959→3831、maj 249→121、cmj 2647 不变）；`quick_check = ok`；真实数据零损伤（chats 876、handles 1017、cmj 2647、有文件附件 121 且 121 个文件全在磁盘、重点会话 chat 142 的 786 条消息 / 89 附件完全未变）；剩余 NULL-filename 附件 0，孤儿消息 1184。

**运行环境要点**：`IMDPersistenceAgent`（launchd/SIP 保护，`kill` 无效）会持续持有 `chat.db`，但库是 WAL 模式，可并发写入；用 `BEGIN IMMEDIATE` 探测写锁后再动数据即可，无需杀掉守护进程。

## 四、备份与回滚

- 数据库三件套（`chat.db` / `-wal` / `-shm`）复制到 `~/Desktop/msg-backup-<ts>/`，并用 `quick_check = ok` + 抽查目标数据可读来验证备份**真的可用**（备份没落地不动库）。
- 预览缓存只改名不删除：`Previews.bak-<ts>`。
- 数据库回滚会丢失备份之后的新消息，这一点必须在动手前告知用户。

## 五、可复用教训

1. 「无害残留」这类判断，必须先查清它是不是**真实内容**（有无 `attributedBody`、时间跨度），再谈清理收益。
2. 收益为 0 的删除不值得做，即使用户已经说了「确认删除」——先纠正判断，再让用户重新决定。
3. 动 `chat.db` 前，先枚举 `sqlite_master` 里的触发器并读 SQL：Apple 的 DELETE 触发器普遍调用 App 私有函数，是这类操作最容易踩的硬坑。
4. 验证要对比基线（行数、触发器定义、文件在盘），而不是只看「命令没报错」。
