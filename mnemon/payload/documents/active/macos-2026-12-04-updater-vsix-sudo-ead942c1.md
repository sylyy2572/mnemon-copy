---
id: "ead942c1-e620-4fe8-b40e-6fdc2b4bcf53"
title: "macOS 磁盘回收执行记录（2026-12-04 第五、六轮）：updater 待装包版本比对判据、VSIX/日志/运行时缓存清理与 sudo 项已完成核实"
description: "本机 macOS 清理第五、六轮实测：三类 updater pending 待装包的\"已装版本 vs 包内目标版本\"比对判据（含 update-info.json 取证）、VSCode CachedExtensionVSIXs 隐藏文件实测、MathWorks/Trae 日志、codex-runtimes 与微信废弃账号目录删除；并核实 MotionPro/ClashX/Autodesk 等 sudo 项早已完成，新增 Parallels Toolbox 特权助手孤儿项。"
status: "active"
created_at: "2026-12-04T14:43:54.076Z"
updated_at: "2026-12-04T14:43:54.076Z"
content_hash: "114850408d61075466e4cd7a2760bb1833e7c3dd8fca6579909b7c71ce99c153"
source_paths:
  - "~/Library/Application Support/Caches/bilibili-updater/pending"
  - "~/Library/Application Support/Caches/baidunetdisk-updater/pending"
  - "~/Library/Application Support/Caches/quark-cloud-drive-updater/pending"
  - "~/Library/Application Support/QuarkCloudDrive/updates"
  - "~/Library/Application Support/Code/CachedExtensionVSIXs"
  - "~/Library/Application Support/MathWorks/ServiceHost/logs"
  - "~/Library/Application Support/Trae CN/logs"
  - "~/.cache/codex-runtimes"
  - "~/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files"
session_ids:
  - "mnemon-review-v1-f7397ee7-5ab4-4bca-a61e-b8267b8cf251"
memory_body_ids:
  []
---

# 第五、六轮清理执行记录（2026-12-04 实测）

承接 [全局残留审计](3466f644-8a13-4746-87b0-2f55a3d07d69)（只读口径）与 [第三轮执行记录](b09bb15d-b6d0-40bd-a09c-507bbd160122)（缓存判据 + MotionPro 孤儿链）。本文只记**新增可复用的判据**与**实测结果**，不重复前两份的结论。环境不变：macOS 15.8.3 / Apple Silicon / 单卷 500.3 GB。磁盘 219 GB → 216 GB 已用（本两轮约 3.0 GB）。日志：`~/Desktop/dsh-cleanup-log-20261204-223743.txt`、`dsh-cleanup-log-20261204-224219.txt`。

## 一、核心判据：updater `pending` 待装包能不能删，看"包内目标版本 vs 已装版本"

第三方 Mac App 的自动更新器常把整包下载到
`~/Library/Application Support/Caches/<app>-updater/pending/`，装完不清理。**体积大且看着像垃圾，但删之前必须做版本比对**——如果包比已装版本新，删了等于让它重下一次。

实测比对方法（两处取证交叉）：

1. 已装版本：`defaults read /Applications/<App>.app/Contents/Info.plist CFBundleShortVersionString`（或 `CFBundleVersion`）。
2. 包内目标版本：包文件名本身 + 同目录 `update-info.json` 的 `fileName` 字段（该 json 只给 `sha512` / `isAdminRightsRequired`，不给版本号，所以版本信息实际来自文件名）。

本轮三项全部判定为**已装或更旧**，故可删：

| App | 已装版本 | pending 包 | 结论 | 体积 |
|---|---|---|---|---|
| 哔哩哔哩 | 1.17.9 | `bilibili-v1.17.9.zip` | 同版本重复 | 175 MB |
| 百度网盘 | 8.2.7 | `BaiduNetdisk_mac_8.2.7_arm64.zip` | 同版本重复 | 312 MB |
| 夸克网盘 | 7.5.0.827 | `QuarkCloudDriveMac_V6.5.1.714_...dmg` | 包**比已装旧**（6.5.1 < 7.5.0） | 317 MB |

辅助信号：`pending` 目录 mtime 停在很久以前（2026-03-17 / 06-24 / 11-16），说明更新流程早已走完或放弃，不会再被消费。删除后逐一验证 App 仍可启动。

**同一判据适用于"旧版 App 整副本"**：`~/Library/Application Support/QuarkCloudDrive/updates/QuarkCloudDrive.app` 版本与 `/Applications` 已装版**完全相同**（7.5.0.827），纯冗余，删后该容器从 859 MB 降到 103 MB，App 不受影响。

## 二、VSCode 扩展 VSIX 缓存：`du` 有 144 MB 而 `find -type f` 为 0

`~/Library/Application Support/Code/CachedExtensionVSIXs/` 显示 144 MB，但按普通文件名统计得到 0 个文件——原因是**6 个文件全是隐藏文件**（`.071cb220-…`、`.b3f8e10b-…` 等 UUID 命名，最大 91 MB）。教训：

- 统计这类目录要 `ls -la` 或 `find . -type f`；默认过滤会漏掉点文件，容易得出"占空间但没有文件"的错误结论。
- 内容确认为扩展安装包临时副本（装完即弃；扩展本体在 `~/.vscode/extensions`，233 MB，保留），可整目录删。

## 三、其他本轮删除项

| 项目 | 路径 | 释放 | 依据 |
|---|---|---|---|
| MathWorks ServiceHost 日志 | `Application Support/MathWorks/ServiceHost/logs/` | 76 MB | 15 个 5 MB 滚动日志，纯诊断；`v2026.12.0.2` 运行时目录保留 |
| Trae 旧日志 | `Application Support/Trae CN/logs/2026*` | 17 MB | 保留最近一次会话目录，删更早 5 个 |
| Codex 运行时缓存 | `~/.cache/codex-runtimes/` | 1.21 GB | 最后访问 2026-11-13；`ChatGPT.app/Contents/Resources/codex-cli/bin/codex` 完好，删的只是外部副本，需时重下 |
| 微信废弃账号目录 | `xwechat_files/wxid_k038be8jkept22_3c18` | 16 MB | 最后活动 2026-03-17（近 9 个月未动），主号 `wxid_izirkyckjb1g22_eab1` 4.2 GB 保留；**删除前须用户确认该微信号不再使用** |

删除后 `~/.cache` 由 1.2 GB 降至 9.5 MB，微信只剩主号。

## 四、状态核实教训：sudo 项早已完成，不要复述旧待办

用户指出"sudo 那些应该已经完成了吧"后逐项实测，确认**全部已完成**：`/usr/local/motionpro`、`/Library/LaunchDaemons/com.arraynetworks.vpnd.plist`、`/Library/LaunchAgents/com.arraynetworks.mhttpd.plist`、`/Library/PrivilegedHelperTools/com.west2online.ClashX.ProxyConfigHelper`、`/Library/Application Support/Autodesk`、`com.autodesk.*` plist 均已清空。

判读要点：**待办清单不是状态，每次汇报前必须重新 `ls` / `launchctl` 实测**；否则会把已完成项当未完成复述，制造返工。核实后 `/Library/PrivilegedHelperTools` 只剩三项：`com.microsoft.autoupdate.helper`、`com.microsoft.office.licensingV2.helper`、`com.parallels.toolbox.UninstallAppsHelper`。

## 五、新发现的孤儿（待用户 sudo 执行）

`/Library/PrivilegedHelperTools/com.parallels.toolbox.UninstallAppsHelper`（54 KB，2022-04-06，`root:wheel` `r-xr--r--`）：`/Applications/Parallels Toolbox.app` 已不存在、无进程、无 plist。它是 Toolbox 内"卸载应用"功能的提权组件，**与 Parallels Desktop 无关**（Desktop 本体与 72 GB 虚拟机均正常）。`sudo rm -f` 即可。

## 六、明确不动的项（本轮新增/确认）

- `Library/Caches/ms-playwright`（572 MB）：DSH 网页抓取依赖，删了要重下。
- `Library/Caches/JetBrains`（187 MB）：PyCharm CE 在用。
- `~/.dsh` 548 MB、`~/.codex` 471 MB、`.workbuddy` 1.2 GB、`.workbuddy-ai` 688 MB、`.trae-cn` 394 MB：在用软件数据，非残留（`.trae-cn` 中 283 MB 是 extensions、86 MB plugins）。
- `~/Parallels` 72 GB、微信主号 4.2 GB、`~/Movies`+`~/Pictures` 15.5 GB、`Library/Containers` 11 GB：真实用户数据。

## 七、收尾结论

已彻底排查且确认干净的：APFS 本地快照（0 个）、`~/.Trash`（12 KB）、`/private/tmp`、`/Users/Shared`、`/Library/Updates`、`DiagnosticReports`（0 个）、`~/Downloads`、iOS `MobileSync/Backup`（0 B）、Xcode DerivedData、`~/.npm`（835 MB → 20 KB）、Crashpad 转储（无实质内容）。累计释放约 9.2 GB（225 GB → 216 GB）。

**剩余空间全部在真实数据里**：再清只能动虚拟机 / 聊天记录 / 个人媒体，不属于"垃圾清理"。唯一可能还有大数字的方向是 `~/Parallels` 内的废弃快照或旧虚拟机。
