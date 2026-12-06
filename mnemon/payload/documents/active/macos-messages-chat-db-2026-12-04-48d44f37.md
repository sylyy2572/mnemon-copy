---
id: "48d44f37-ea3d-4eda-af4b-058405f68c17"
title: "macOS 信息（Messages）单会话卡顿的只读诊断手册：chat.db 健康检查、附件/缩略图缓存取证与分级处置（2026-12-04 实测）"
description: "对本机 macOS 15.8.3 信息 App「进入某单会话卡顿」的纯只读排查：chat.db 完整性/索引验证、附件与 Live Photo 构成、Messages 缩略图缓存（Previews/*-preview.ktx）取证路径、sample 堆栈判读表，以及 0~3 级风险处置梯与明确禁止操作。"
status: "active"
created_at: "2026-12-04T09:29:26.850Z"
updated_at: "2026-12-04T09:29:26.850Z"
content_hash: "f9fe568922d3a384ec000dd4d7063b2bc86f456047c8c769190999ed8df1ff57"
source_paths:
  - "~/Library/Messages/chat.db"
  - "~/Library/Messages/Attachments"
  - "~/Library/Messages/Caches/Previews"
session_ids:
  - "mnemon-review-v1-84cf9526-7bed-447c-913c-d0e9faa7207e"
memory_body_ids:
  []
---

# macOS 信息（Messages）单会话卡顿的只读诊断手册

2026-12-04 在本机（macOS 15.8.3 / 24H241，MacBookPro18,3 / M1 Pro / 16 GB）对「信息列表流畅、但进入某一个联系人会话就卡顿」做的纯只读排查。全程未改动任何文件。本文记录**可复用的取证路径与判读标准**，以及该次实例的结论，供以后遇到同类问题时直接照做。

## 一、实例结论（先给答案）

- 全库最重的会话为 `chat_id = 142`（iMessage；联系人号码此处脱敏）。786 条消息（全库第一，第二名仅 223）；89 个附件 / 74.6 MB，占全库附件数 36%、容量 33%。
- 该会话同时是**唯一**承载重气泡类型的会话：手写（handwriting）全库 26 条全在此会话，DigitalTouch 5 条中 4 条，FindMy 4 条全在此。这解释了「为什么偏偏是这个联系人」。
- 媒体构成（实测）：HEIC 39 张 / 41.5 MB（均 1.06 MB）、QuickTime 5 个 / 19.3 MB（均 3.86 MB）、`image/heic-sequence`（Live Photo 静态部分）31 个 / 11.6 MB、PNG 9 / 1.6 MB、JPEG 5 / 0.5 MB。其中 17 张 ≥8 MP（12 MP 级，最大 4032×3024、3712×5568）。
- 缩略图缓存近乎为空：`~/Library/Messages/Caches/Previews/` 全库仅 4 个 `-preview.ktx`，该会话 89 个附件中只有 3 个有缓存（86 个无）。该缓存目录 mtime 为当天 17:14:52（开机后 9 分钟），属刚重建/清空的冷状态。
- 数据库侧**健康且快**：`pragma quick_check = ok`；会话打开查询走覆盖索引 `chat_message_join_idx_message_date_id_chat_id`，耗时 0.00s。
- 结论：卡顿在**渲染/解码**（现场解码 12 MP HEIC + 视频首帧 + Live Photo，叠加 PencilKit 手写气泡跨 XPC 渲染），不在读库；冷缓存 + 开机预热（load 15 分钟均值一度到 15）会放大首次进入的卡顿。

## 二、只读取证清单（按此顺序做，全部无副作用）

1. **数据库完整性**：`pragma quick_check;`（不要用 `integrity_check` 之外的重活；结果非 ok 才升级处理）。
2. **索引是否被使用**：对「按会话取消息」的查询看 `EXPLAIN QUERY PLAN`，应出现 `COVERING INDEX chat_message_join_idx_message_date_id_chat_id`。查询 0.00s 即说明瓶颈不在 DB。
3. **附件完整性**：比对 `attachment` 表记录与磁盘 `~/Library/Messages/Attachments/` 实际文件，统计缺失/purge 数量（本次 249 条记录 0 缺失）。
4. **会话热度排序**：按 `chat_message_join` 统计每会话消息数、附件数、字节数，定位「异常重」的会话，而不是凭感觉猜。
5. **媒体构成**：按 `mime_type` 分组统计张数/总 MB/平均 MB；再按像素桶统计（≥8 MP / 1–8 MP / <1 MP），识别 12 MP 级大图与视频。
6. **Live Photo 识别**：`image/heic-sequence` 是 Live Photo 的静态序列；其附件目录里通常只有一个 `.heics` 文件，配套视频未必落在同一 `at_0_*` 目录。
7. **缩略图缓存取证**（关键，容易被误判为「不存在」）：
   - 真正的缓存目录是 `~/Library/Messages/Caches/Previews/Attachments/<xx>/<yy>/at_0_<UUID>/<name>-preview.ktx`（可能伴随 `-preview.plist`）。
   - `~/Library/Caches/com.apple.MobileSMS`、`com.apple.imagent`、`com.apple.IMCore` 在本机均**不存在**；`~/Library/Containers/com.apple.MobileSMS/Data/Library/Caches` 只有 4 KB。只看这些路径会得出「没有缓存」的错误结论。
   - 用 `at_0_<UUID>` 反查 `attachment` 表即可把缓存条目映射回具体 chat。
8. **重气泡类型计数**：分别统计 handwriting / DigitalTouch / FindMy 等特殊 balloon 的消息数及其 chat 归属。
9. **负载与预热**：`uptime`（看 load 1/5/15 分钟均值）、`mds`/Spotlight 是否在索引、`ps aux` 前几名 CPU。
10. **崩溃与 hang 日志**：近 30 天 Messages / imagent 的 crash、hang 记录（本次为空）。
11. **孤儿记录**：`filename IS NULL` 的 attachment 记录（本次 128 条，不属于任何会话，属历史残留，无害，不必处理）。

## 三、现场判读（用数据确认，而不是猜）

- `sample Messages 5 -file /tmp/messages_sample.txt`（在卡顿时执行）：
  - `ImageIO` / `HEIC` / `CGImageSource` / `VideoToolbox` / `AVAssetImageGenerator` 占比高 → 媒体解码问题。
  - `PencilKit` / `PKCanvasView` / `HandwritingProvider` / `MSMessageExtensionBalloon` → 手写/插件气泡问题。
  - `NSTextStorage` / `NSLayoutManager` → 文本排版问题。
  - `sqlite3_step` / `IMDPersistence` 占比高 → 才需要怀疑数据库。
- 观察缓存是否现场生成：`watch -n 2 'find ~/Library/Messages/Caches/Previews -name "*-preview.ktx" | wc -l'`。进会话并滚动后数字应从 4 明显上涨，且**缓存建好后第二次进入应显著变快**。
- 冷/热对比：进会话→退出→再进，重复 3 次。第一次卡、后续变快 = 缓存问题；每次都一样卡 = 渲染器本身重。
- 横向对比：同库的小附件会话（本次 chat 853，8 附件 1.7 MB）与纯文本大会话（chat 36，223 条 0 附件）均不卡，则进一步指向媒体/气泡类型而非 App 或系统全局。

## 四、处置梯（风险从低到高）

- **0 级（零改动）**：完全退出并重开信息 App；进会话后静置 1–2 分钟让缩略图批量生成，再退出重进；关掉其它占 CPU 的 App，等 Spotlight 索引与 load 回落。
- **1 级（只动缓存，可逆）**：`mv ~/Library/Messages/Caches ~/Library/Messages/Caches.bak-$(date +%Y%m%d)`。只丢缩略图缓存，不删消息与附件；`mv` 回原名即回滚。若缓存本来就只有几个文件，收益有限，仅在「缓存损坏导致反复解码失败」时有意义。
- **2 级（删数据，必须先备份并单独确认）**：只针对该会话精简最重媒体（本次：5 个视频 + 17 张 12 MP 大图 ≈ 60 MB / 约 80% 解码负载）。备份 `chat.db`、`chat.db-wal`、`Attachments/` 到桌面后，**在 App 内手动删除**；绝不用 SQL 改库。可逆性依赖备份，从备份整体回滚会丢失之后的新消息。
- **3 级（不建议）**：全局「保留信息」设为 1 年（会连带删除其它会话历史，违反「不做无关改动」）；重建 `chat.db`（当前 quick_check ok，无理由做）。

**明确禁止**：第三方「清理/加速」工具动 `~/Library/Messages`；对 `chat.db` 手写 SQL 或 `VACUUM`（App 运行时会锁库，易损坏）；删除 `chat.db-wal`（含未合并事务，本次约 2 MB）。

## 五、易踩的误判点

- 只看 `~/Library/Caches/com.apple.*` 就断言「没有缩略图缓存」——真实路径在 `~/Library/Messages/Caches/Previews`。
- 把 `preview_generation_state` 当作「缓存是否生成」的证据：实测该字段与 ROWID 年代相关（pgs=3 集中在 ROWID 1–235，pgs=0 覆盖 2–249，pgs=1 只在 119–142），且 attachment 的 date 全是 `2001-01-01` 的坏值，**不能用来判断新鲜度**。
- 用 `last_addressed_handle` 与 `chat_identifier` 不一致来怀疑会话错乱：1:1 会话 876 个里 874 个都「不一致」，是正常字段语义，不是缺陷。
- 同一号码出现多条 chat/handle 记录（本次 SMS 空壳 chat 0 条消息 + iMessage chat 786 条）通常无害，不必清理。

## 六、需要用户补充才能收敛的问题

卡顿的具体表现（菊花/白屏数秒 vs 能显示但滚动掉帧 vs 输入延迟）、起始时间（是否升级系统后）、是否只有这一个会话卡、iPhone 上同一会话是否卡、以及「保全部记录」还是「性能优先可删老媒体」——这几点直接决定走 0 级还是 2 级。
