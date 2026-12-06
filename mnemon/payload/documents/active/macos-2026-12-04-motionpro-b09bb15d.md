---
id: "b09bb15d-b6d0-40bd-a09c-507bbd160122"
title: "macOS 磁盘回收执行记录（2026-12-04 第三轮）：可安全重建的缓存清单、MotionPro 孤儿链与\"不要删\"判据"
description: "本机 macOS 一次实测磁盘清理的执行结果与判据：六类可安全删除/重建的用户级缓存（含实测体积）、MotionPro(Array Networks) 完整孤儿链与 sudo 卸载命令、ClashX 特权助手残留、以及按\"删了不可恢复/需重下\"理由明确保留的大项清单与待用户确认的两处重复安装。"
status: "active"
created_at: "2026-12-04T14:30:31.260Z"
updated_at: "2026-12-04T14:30:31.260Z"
content_hash: "1a56fcee3c518b735093cd75d7bb55ec0fea5bdf08dc6ae5b1abd3d518baf3fd"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-f6466e48-1c7d-4818-8090-37f05cf015fa"
memory_body_ids:
  []
---

# macOS 磁盘回收执行记录（2026-12-04 第三轮，实测）

承接只读审计 [macOS 全局残留审计](3466f644-8a13-4746-87b0-2f55a3d07d69)：那份文档定的是「已卸载软件的残留怎么判、怎么 mv 备份」，本文记录**这一轮真正执行了什么**，以及一条更实用的判据——哪些大目录属于「删了会自动重建」，哪些属于「删了不可恢复」，可直接套用到下次清理。

环境：macOS 15.8.3 / Apple Silicon / 单卷 500.3 GB，`/System/Volumes/Data` 已用 222 GB → 219 GB。清理日志落在 `~/Desktop/dsh-cleanup-log-20261204-222906.txt`。

## 一、已执行（本轮释放约 3.6 GB）

| 项目 | 路径 | 释放 | 为什么安全 |
|---|---|---|---|
| npx 临时包缓存 | `~/.npm/_npx` | 836 MB | 内容仅为 `@deepseek-ai/dsh` 的临时安装副本（`_npx/…/package.json` 可证），下次 npx 调用自动重建 |
| 网易云音乐在线播放缓存 | `~/Library/Containers/com.netease.163music/Data/Library/Caches/online_play_cache` | 927 MB | 569 个音频缓存文件，重播时重新缓存 |
| HuggingFace 模型缓存 | `~/.cache/huggingface/hub` | 458 MB | 模型权重，需要时重新下载 |
| uv 包缓存 | `~/.cache/uv/archive-v0` + `simple-v21` | 429 MB + 35 MB | 只影响解包缓存与索引；已安装的虚拟环境不受影响 |
| Codex 临时刷新目录 | `~/.codex/computer-use/.refresh-*`（7 个） | 913 MB | 每次启动残留的临时副本，每个约 130 MB，属纯浪费 |

判读要点：**「大」不等于「可删」**。这六类之所以安全，是因为它们要么是下载/解包缓存（有上游可重取），要么是运行期临时副本（进程会重建）。同目录下的兄弟目录（如 `.cache/uv/wheels-v6`、`.codex/computer-use/Codex Computer Use.app`）则不是缓存，不能顺手一起删。

## 二、MotionPro（Array Networks VPN）：App 已卸载但守护进程仍在

这是本轮发现的**唯一真正有行为影响的孤儿**——不是占空间问题，而是两个 plist 带 `RunAtLoad` + `KeepAlive`，重新登录后会反复尝试启动一个不存在的程序。

| 项目 | 路径 | 大小 |
|---|---|---|
| 程序目录（`vpnd`、`MotionProHttpd`、`libcs.so`、`hwid_client`、`dns.sh`、`uninstall.sh` 等 10 个文件） | `/usr/local/motionpro/` | 18–36 MB |
| 守护进程 | `/Library/LaunchDaemons/com.arraynetworks.vpnd.plist` | — |
| 用户代理 | `/Library/LaunchAgents/com.arraynetworks.mhttpd.plist` | — |
| 主 App | `/Applications/MotionPro.app` | 已不存在 |

状态核实：`ps aux` 无进程、`launchctl list` 无已加载项，属纯孤儿。处置（需 sudo，由用户执行）：

```bash
sudo launchctl bootout system /Library/LaunchDaemons/com.arraynetworks.vpnd.plist 2>/dev/null
sudo launchctl bootout gui/$(id -u) /Library/LaunchAgents/com.arraynetworks.mhttpd.plist 2>/dev/null
sudo rm -f /Library/LaunchDaemons/com.arraynetworks.vpnd.plist
sudo rm -f /Library/LaunchAgents/com.arraynetworks.mhttpd.plist
sudo rm -rf /usr/local/motionpro
```

前置确认：MotionPro 是校内网/图书馆资源的 VPN 客户端，删后需重装才能再连——**先确认不再需要**再动手。

## 三、其他 sudo 级残留

- `/Library/PrivilegedHelperTools/com.west2online.ClashX.ProxyConfigHelper`（189 KB）：已换用 Clash，该助手无 plist、无进程，纯孤儿。
- `/Library/Logs/CrashReporter/*`（23 MB）：系统崩溃日志，可清。
- `~/Library/Caches/Homebrew`（42 MB）：以 `api`（32 MB）与 `bootsnap`（9.1 MB）为主，`downloads` 已为 0 B；`brew cleanup` 即可。

## 四、明确保留的大项（附理由）

| 项目 | 大小 | 保留理由 |
|---|---|---|
| `~/Parallels` | 72 GB | 虚拟机磁盘镜像，删了虚拟机即消失 |
| 微信 `xwechat_files` | 4.2 GB | 聊天记录与文件（其中 `wxid_izirkyckjb1g22_eab1` 占 4.2 GB），不可恢复 |
| 微信 `app_data/radium` | 781 MB | 微信运行数据，非缓存 |
| `~/Pictures` + `~/Movies` | 15.5 GB | 个人媒体 |
| WPS `Application Support/Kingsoft` | 809 MB | 文档与配置数据 |
| `~/.cache/codex-runtimes` | 1.2 GB | Codex 运行时，删后需重下 |
| `~/Library/Caches/ms-playwright` | 572 MB | 浏览器自动化组件，DSH 网页工具在用（chromium-1248 等） |
| `~/Library/Caches/JetBrains` | 187 MB | PyCharm CE 已安装（`/Applications/PyCharm CE.app`） |
| `~/.dsh` | 547 MB | 当前 DSH 运行核心 |
| `~/.nvm` | 284 MB | 唯一版本 v24.16.0，正在使用 |

判据小结：**缓存可删 = 有上游可重取；数据不可删 = 无上游（本地唯一副本）**。像 `online_play_cache`（可重下）与 `xwechat_files`（唯一副本）体积相近，但性质相反。

## 五、待用户确认的两处（未执行）

1. **WorkBuddy 双份安装**：`/Applications/WorkBuddy.app` 5.12.3（2026-12-03 使用）与 `/Applications/WorkBuddy AI.app` 5.11.7（2026-11-25 使用），两者均为完整 App（各约 1 GB），数据目录也是两份（`~/.workbuddy` 1.2 GB、`~/.workbuddy-ai` 688 MB）。需先确认是同产品新旧版还是不同产品；若是前者，旧版连同其数据目录约可回收 1.5 GB。
2. **`~/.codex` 1.5 GB 但无独立主程序**：`plugins` 最后访问停在 2026-08-16（三月余），`computer-use` 为 12-02。需确认是否仍在使用 Codex 再做处置。

## 六、可复用的扫描顺序

1. `df -h /System/Volumes/Data` 取基线；
2. 用户目录顶层 `du -sh ~/*` + 隐藏目录大项（`.cache`、`.codex`、`.workbuddy*`、`.npm`、`.nvm` 等）；
3. 对每个候选下钻一层明细，确认「是缓存还是数据」；
4. 归属核对：`ps aux` / `launchctl list` / `mdfind` / App 是否存在 / 目录 mtime；
5. 只删有上游可重取的；无上游的一律列进保留表并说明理由；
6. 删除量写进桌面日志，删完复查 `df` 与目标目录剩余。
