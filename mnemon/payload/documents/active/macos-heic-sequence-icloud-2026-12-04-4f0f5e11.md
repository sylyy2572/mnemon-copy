---
id: "4f0f5e11-8383-41fd-ac6c-ec855f2132ca"
title: "macOS 信息贴纸（heic-sequence）删除执行实录：iCloud 删除传播取证、事务内禁用同步触发器与回滚教训（2026-12-04）"
description: "方案 2D 执行记录：为何 iPhone 上的聊天不能当备份（sync.db 5478 条远程记录、ck_sync_state 全为 1、add_to_sync_deleted_* 墓碑触发器）、32 个贴纸附件的守卫清单与事务内触发器禁用流程、一次因误加「孤儿消息」条件而回滚的教训，以及删除前后资源指标。"
status: "active"
created_at: "2026-12-04T13:51:47.373Z"
updated_at: "2026-12-04T13:51:47.373Z"
content_hash: "9436eef0804dc692f7edb2bd666745f38b33f8421d5d5f1dd5dc4f810353cb0a"
source_paths:
  - "~/Library/Messages/chat.db"
  - "~/Library/Messages/Attachments"
  - "~/Library/Messages/Caches/Previews"
  - "~/Library/Messages/sync.db"
  - "~/Desktop/msg-stickers-removed-20261204"
  - "~/Desktop/msg-backup-20261204-213228"
session_ids:
  - "mnemon-review-v1-03de7236-6314-466d-b16d-162189599f2d"
memory_body_ids:
  []
---

# 贴纸删除执行实录（方案 2D，2026-12-04）

前序取证见：

- [只读诊断手册](48d44f37-ea3d-4eda-af4b-058405f68c17)
- [hang 报告根因与孤儿清理实录](5ccfd82a-c5d6-4209-9bdf-2939123ce451)
- [31 个 heic-sequence 实为动画贴纸 + transcoder 无限重试](8914e007-d7f6-4720-9515-0d39cde961b3)

本文只记录**执行层**：删除传播机制取证、守卫与事务流程、一次回滚教训、验收指标。

## 一、为什么「iPhone 上有记录」不能当备份（决定性取证）

用户提出「手机上还有全部聊天记录，能否不备份」。取证推翻了该前提：

- `~/Library/Messages/sync.db` 有 5478 条 `ZREMOTERECORD`，mtime 与 App 活动同步；CloudKit 账户缓存存在（已登录 iCloud）。
- 全库 3831 条消息 `ck_sync_state = 1`；目标 32 个贴纸 `ck_record_id` 全部非空（已上传）。
- `chat.db` 中存在删除传播触发器：`add_to_sync_deleted_attachments`（AFTER DELETE ON attachment）、`add_to_sync_deleted_messages`（AFTER DELETE ON message），删除即写墓碑，随 iCloud 同步到 iPhone。

结论：iPhone 与 Mac 是**同一 iCloud 数据源**，不是独立副本；本地删除会连带删除手机端，除非在事务内禁用这些触发器（只删本地、不写墓碑）。真正的备份只能是导出成独立文件。

用户最终明确授权：不备份、不在意手机端是否消失，直接执行。

## 二、删除范围勘察（先精确锁定，再动手）

- 全库 `image/heic-sequence`：chat 142 有 31 条，chat 90 有 1 条，共 32 条，`is_sticker = 1` 全部成立。
- 31 个 `.heics` 是 31 个物理文件（同名不同目录），但内容哈希只有 **10 种唯一内容**（重复发送）。
- 原始尺寸极小（244×240、160×146、142×120 等），是动画贴纸而非照片；`StickerCache` 有 31 个一一对应条目；`preview_generation_state` 30 条为 0。
- 其中 1 条带文字（ROWID 2686，`text = "￼离谱"`，2025-02-06 18:02:53）→ **只删附件、保留消息**；其余 30 条为纯贴纸、无其他附件、不在 thread 中、无 tapback 引用。

守卫清单（任一不过即回滚）：目标附件数、可删消息数、保留消息数、全部是贴纸、保留消息确带文字、可删消息无其他附件、保留消息仅挂本贴纸、可删消息不在 thread、无 tapback 引用。

## 三、关键教训：不要给「属于正常会话」的消息套孤儿条件

首次执行把 `delete from message` 限制在「孤儿消息」（无 `chat_message_join`）子集上，而贴纸消息属于正常会话 → 只删掉了 join 行，消息行未删，校验 `message` 期望 3800 实际 3831，事务**自动回滚**。

- 回滚后状态核对：atts=121 msgs=3831 maj=121 cmj=2624、`quick_check = ok`、触发器 12 个完整，数据无损。
- 修正：删除 join 行与 message 行各自独立执行，不再套孤儿条件。
- 复用要点：**删除脚本必须内建「期望值 vs 实际值」比对并自动回滚**，本次正是靠它把错误挡在提交之前。

## 四、事务流程（已验证可用）

1. 退出 Messages（`osascript -e 'quit app "Messages"'`）避免锁冲突。
2. 记录基线行数（`attachment` / `message` / `chat_message_join` / `message_attachment_join`）。
3. 跑守卫，全部 PASS 才继续。
4. 事务内导出并临时移除 8 个同步/删除触发器（阻止 iCloud 墓碑），删完后原样重建。
5. 校验期望行数、剩余 `heic-sequence` 为 0、保留消息仍存在、`quick_check`、触发器数 12、同步墓碑三表为 0。
6. 提交后把物理文件**移入**回收目录而非删除：`~/Desktop/msg-stickers-removed-20261204`（32 个文件、12 MB）。执行脚本曾置于 `/private/tmp/remove_stickers.py`。

## 五、执行结果与验收

| 项目 | 前 | 后 |
|---|---|---|
| `image/heic-sequence` 附件 | 32 | 0 |
| attachment / maj | 121 | 89 |
| message | 3831 | 3800 |
| chat_message_join | 2624 | 2593 |
| sync_deleted_attachments / _messages / deleted_messages | — | 0 / 0 / 0 |
| Messages 内存 | 609 MB | 244 MB |
| Messages CPU | 111% | 19.4% |

`quick_check = ok`，触发器 12 个完好，保留消息 2686 文字完好，原附件目录已清空，无新 hang 报告。旧预览缓存已移走以便重建。

验收标准仍是**用户实际进入会话是否还卡**；资源指标只是旁证。回滚需整库恢复（`~/Desktop/msg-backup-20261204-213228/chat.db*` + 按原目录结构放回 `.heics`），会丢失备份时间点之后的新消息。
