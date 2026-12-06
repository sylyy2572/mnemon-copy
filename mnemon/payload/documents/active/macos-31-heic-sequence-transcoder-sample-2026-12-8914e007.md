---
id: "8914e007-d7f6-4720-9515-0d39cde961b3"
title: "macOS 信息卡顿终局取证：31 个 heic-sequence 实为动画贴纸 + transcoder 失败无限重试循环（实时 sample 定量，2026-12-04）"
description: "更正前两份文档：chat 142 的 31 个 image/heic-sequence 实为 is_sticker=1 动画贴纸（10 种唯一内容）；实时 sample 显示主线程 96% 卡在 generateOOPPreview → transcoderPreviewGenerationFailed → 不写缓存 → 仍发通知 → invalidateLayout 的无限重试循环；方案 1 重建缓存已被证伪（仍仅 4 个 ktx）。含 2C/2D 处置代价与取证命令。"
status: "active"
created_at: "2026-12-04T13:45:12.596Z"
updated_at: "2026-12-04T13:45:12.596Z"
content_hash: "e26a511ea2005e5a34acd477650c694176471572581860f6aca760ac5888fd4d"
source_paths:
  - "~/Library/Messages/chat.db"
  - "~/Library/Messages/Attachments"
  - "~/Library/Messages/Caches/Previews"
session_ids:
  - "mnemon-review-v1-1b5af100-9fd7-4bc8-85c8-1bd315627e27"
memory_body_ids:
  []
---

# 卡顿终局取证：动画贴纸转码失败 → 无限重试（2026-12-04 实测）

本机 macOS 15.8.3（24H241）/ MacBookPro18,3 / M1 Pro / 16 GB，Messages 14.0 (1402.700.63.1.43)，Catalyst。

本文是前两份记录的**更正与收敛**：

- [只读诊断手册](48d44f37-ea3d-4eda-af4b-058405f68c17)：把 `image/heic-sequence` 判为「Live Photo 静态部分」——**本文用 `is_sticker = 1` 推翻该判断**。
- [hang 报告根因与孤儿清理实录](5ccfd82a-c5d6-4209-9bdf-2939123ce451)：给出「预览生成 → 通知 → 作废尺寸 → 重载」循环；本文补齐**循环为何永不收敛**的最后一环（转码失败）。

## 一、实时 sample 的定量结论（决定性）

趁 App 正在卡顿时直接采样（进程刚启动 2 分钟，CPU 111%、内存 609 MB）：

```
sample Messages 9666 3 1 -file /tmp/live_sample.txt   # 1.7 MB
```

主线程 2266 个样本中 **2178 个（96%）** 落在同一条调用链：

```
generateOOPPreviewForWidth:orientation:            2178
  postPreviewDidChangeNotifications
    previewDidChange:
      unloadCachedSizeAndReloadChatItemAtIndexPath:
        reloadChatItemsAtIndexes:
          updateTranscriptChatItems:
            _handlePluginBreadcrumbingInChatItems:
              _performBatchUpdates → invalidateLayout
                CKTranscriptCompositor layoutSectionForSection:
                  verticalGroupWithLayoutSize
                    NSCollectionLayoutItem copyWithZone     (53)
```

按帧计数：`NSCollectionLayoutSize copyWithZone` 8、`_arrangeSolutionItems:` 6、`NSCollectionLayoutItem initWithSize:` 6、`invalidateLayout` 21、`verticalGroupWithLayoutSize` 18、`generateOOPPreviewForWidth` 16。

判读要点：热点在**布局求解/重建**，不在图片解码。上一轮「缓存为空 → 解码慢」的方向错误。

## 二、循环为何永不收敛：`transcoderPreviewGenerationFailed`

堆栈里出现：

```
-[CKAnimatedImageMediaObject transcoderPreviewGenerationFailed]
-[CKAnimatedImageMediaObject previewForWidth:orientation:]      (多偏移量重复)
-[CKAnimatedImageMediaObject savedAnimatedPreviewFromURL:forOrientation:]
```

媒体类型统计：`CKMediaObject` 64、`CKAnimatedImageMediaObject` 20、`CKImageBalloonView` 5、`CKInlineStickerBalloonView` 1。

机制闭环：

1. ChatKit 为该类媒体生成缩略图 → 2. 转码失败 → 3. **失败不写缓存** → 4. 仍发 `postPreviewDidChangeNotifications` → 5. 通知作废布局尺寸并重载 → 6. 重载又需要缩略图 → 回到 1。

因为永远失败、永远不缓存、永远重试，所以**不会自愈**；表现为整窗卡 11~12 秒（系统 hang 阈值），CPU/内存持续空转。

## 三、真正的对象是「动画贴纸」，不是 Live Photo

对 chat_id=142 的 31 条 `image/heic-sequence` 逐条核查：

```
is_sticker = 1                       31 / 31
唯一内容哈希数                        10（31 条重复发送同 10 个贴纸）
原始尺寸                             244×240、198×166、172×168、160×146、142×120 …
StickerCache 条目                     31，与之一一对应
file 命令                            ISO Media, HEIF Image Sequence
关联消息 balloon                      sticker=1，文本仅占位符 ￼
```

对照：普通静态图为 `ISO Media, HEIF Image HEVC Main or Main Still Picture Profile`，DB 字段 `uti=public.heic` / `mime_type=image/heic`；问题文件为 `uti=public.heics` / `mime_type=image/heic-sequence`。

全库分布：`chat 90 = 1`，`chat 142 = 31`（31 个物理文件，文件名多处重名但位于不同 `at_0_*` 目录）。`preview_generation_state`：0 共 30 条、1 共 2 条。

## 四、方案 1（重建预览缓存）已被证伪

执行后复查：`~/Library/Messages/Caches/Previews` 仍仅 **4 个 `-preview.ktx`**（1.6 MB），无任何新增。

结论：缓存不是原因而是结果——转码失败所以不产生缓存条目，移走缓存再重建也只会再次失败。**不要再以「缓存数量上涨」作为方案 1 的成功判据。**

## 五、可选处置与代价（需用户确认后执行）

- **2C 转静态图**：`sips` 从 `.heics` 提取首帧为 `.heic`（实测可行，192×156，但原始仅 244×240 级），保留原文件为 `.heics.bak`，并改 DB 的 `mime_type` → `image/heic`、`uti` → `public.heic`。效果：消除多帧转码失败。代价：**会动的贴纸变成一张静止图**。
- **2D 直接移除 31 条贴纸消息**：最彻底、无残留隐患；代价：丢失 10 种贴纸样式（装饰性内容）。
- **2A 补齐 Live Photo 配套 `.mov`**：不适用——原判断有误，这些不是 Live Photo，且原视频数据本就不存在。
- **3 临时绕过（零风险）**：进入会话后立刻 `Cmd+↑` 滚到顶部，避开底部媒体区；或只在列表中看预览/搜索。

执行前提：整库备份 `chat.db` + 全部 31 个文件（桌面已有 `msg-backup-20261204-213228`，再建独立贴纸备份），全程可回滚。

## 六、取证路径备忘（可复用）

```bash
# 实时采样（卡顿时）
sample <pid> 3 1 -file /tmp/live_sample.txt
# 循环帧计数
grep -c 'generateOOPPreviewForWidth' /tmp/live_sample.txt
# 定位 heic-sequence 附件与其 sticker 属性
sqlite3 ~/Library/Messages/chat.db \
 "select a.ROWID,a.filename,a.uti,a.mime_type,m.is_sticker from attachment a
  join message_attachment_join j on j.attachment_id=a.ROWID
  join message m on m.ROWID=j.message_id where a.mime_type like '%sequence%';"
# 缓存条目数（真实路径）
find ~/Library/Messages/Caches/Previews -name '*-preview.ktx' | wc -l
# 内容去重
md5 -q <files> | sort | uniq -c
```

关键教训：**先看 hang 报告定性「循环」，再在卡顿时 sample 定量占比；不要用缓存文件数量推断原因**。且 `image/heic-sequence` 不等于 Live Photo——必须查 `is_sticker` 与尺寸再下结论。
