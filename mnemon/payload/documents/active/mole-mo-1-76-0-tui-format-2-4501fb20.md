---
id: "4501fb20-ae47-4bcd-a087-6b2b524db0a9"
title: "Mole (mo) 1.76.0 白名单与清理配置：TUI 语义、format 2 陷阱与本机勾选结论"
description: "macOS 清理工具 Mole 1.76.0（Homebrew /opt/homebrew/bin/mo）的 whitelist TUI 语义（● = 受保护）、保存会替换内置默认清单且需保留 mole_whitelist_format=2、purge_paths 作用域限制，以及本机实测体积得出的逐项勾选建议与可直接粘贴的配置文件。"
status: "active"
created_at: "2026-12-05T16:02:03.607Z"
updated_at: "2026-12-05T16:02:03.607Z"
content_hash: "6a9e0917a608c1ad43e4f2eaa8985a3da1a7120a5736818ee264e7e0f7808ed7"
source_paths:
  - "lib/core/base.sh"
  - "lib/clean/user.sh"
  - "bin/clean.sh"
  - "lib/clean/apps.sh"
  - "lib/optimize/diagnostics.sh"
session_ids:
  - "mnemon-review-v1-64ca5f91-2a24-4ecd-829b-232327d18b02"
memory_body_ids:
  []
---

# Mole（`mo`）1.76.0 白名单与清理配置

本机 Homebrew 安装的 Mole 1.76.0（`/opt/homebrew/bin/mo`），基于源码 + 本机目录实测得出。用途：**白名单不是腾空间工具，而是"别删我在用的东西"的保护清单**。承接 macOS 清理系列：[全局残留审计](3466f644-8a13-4746-87b0-2f55a3d07d69)、[第三轮缓存判据](b09bb15d-b6d0-40bd-a09c-507bbd160122)。

## 一、TUI 语义（最容易搞反的地方）

`mo clean --whitelist` 交互界面中：

| 符号 | 含义 |
|---|---|
| `●` | 已勾选 = **受保护** = 不会被删除 |
| `○` | 未勾选 = 允许清理 |

空格切换、回车保存、`q`/`Esc` 取消。默认显示的是 Mole **内置**默认保护清单，不是用户配置——若 `~/.config/mole/whitelist` 不存在则确认为内置默认。

## 二、关键陷阱：保存会替换默认清单

按回车保存后，该文件**替换**掉内置默认清单；只有少数硬性安全项（字体缓存、Spotlight、CloudKit、Poetry/pnpm 虚拟环境等）会无条件合并回来。内置默认中的 `~/.ollama/models/*`、`~/Library/Mobile Documents*` 等会失效，需自行补回（核对位置：`lib/core/base.sh` 中 `mole_append_whitelist_pattern` 与硬性合并逻辑）。

另一个陷阱：**`# mole_whitelist_format=2` 这行必须保留**。没有它，Mole 按旧格式迁移（`migrate_pre_split_ds_store_whitelist`），会自动把 `.DS_Store` 也保护起来，与用户意图不符。

特殊标记（不是路径，一行一个）：`DS_STORE` 保留 .DS_Store，`FINDER_METADATA` 保留 AppleDouble `._*` 元数据。二者在 `lib/core/base.sh` 中为 `DS_STORE_SENTINEL` / `FINDER_METADATA_SENTINEL`，由 `bin/clean.sh` 解析为 `PROTECT_DS_STORE` / `PROTECT_FINDER_METADATA`。

## 三、可直接粘贴的配置文件

```bash
mkdir -p ~/.config/mole
cat > ~/.config/mole/whitelist <<'EOF'
# Mole Whitelist - Protected paths won't be deleted
# mole_whitelist_format=2
# Saved selections replace optional defaults; built-in safety protections still apply.
# Add one pattern per line to keep items safe.

~/Library/Caches/ms-playwright
~/Library/Application Support/JetBrains/*
~/Library/Caches/JetBrains/*
~/.ollama/models/*
~/Library/Mobile Documents*
~/.Trash
EOF
```

追加任意路径即可保护（支持 `~`，一行一个）。验证：`mo clean --dry-run` 顶部应显示 `Whitelist: N core patterns active`。

## 四、本机（2026-12 实测）逐项勾选结论

已装：PyCharm CE 2022.3、Playwright、Ollama（无模型）、Clash、Quantumult X、Shadowrocket。未装：Gradle、Android Studio、Xcode.app（仅 CommandLineTools）、Surge、tealdeer、Camoufox、Cypress。

| 项目 | 建议 | 实测依据 |
|---|---|---|
| Playwright browser binaries | 勾 | `~/Library/Caches/ms-playwright` 572 MB，删后需重下 |
| JetBrains data / cache | 勾 | `Caches/JetBrains` 187 MB、`Application Support/JetBrains` 88 MB |
| Trash | 勾 | 不勾时 `mo clean` 直接永久删除回收站内容（不进废纸篓）；当前 0 B |
| .DS_Store / Finder metadata | 看偏好 | 本机 402 个 .DS_Store；删掉会重置文件夹图标/排序/视图设置 |
| Apple Mail cache | 不勾 | `~/Library/Caches/com.apple.mail` 不存在，Mail 数据仅 4.9 MB |
| Gradle 三项 / Xcode 三项 / Android Studio / Camoufox / Cypress / Surge / tealdeer | 不勾 | 对应目录不存在，勾了无意义 |

## 五、其他值得配置的点

1. **`mo purge` 扫描路径默认失效**：默认只扫 `~/Library/CloudStorage`，故 `mo purge --dry-run` 常显示"没有可清理项"。用 `mo purge --paths` 或写 `~/.config/mole/purge_paths`（每行一个根目录，如 `~/Documents/水厂项目`）。注意**只向下扫 6 层**，更深项目需加更近的根目录。
2. **Tab 补全**：`mo completion --dry-run` 预览后 `mo completion` 写入 `~/.zshrc`。
3. **完全磁盘访问权限**：不授权则 `~/.Trash`、部分 `Library` 目录读不到并被静默跳过（源码提示 `grant Full Disk Access to your terminal`）。
4. **不要用 sudo 跑**（官方要求；需要时 Mole 自行提权）。
5. **预演与审计**：`mo clean --dry-run` 会把待删清单写到 `~/.config/mole/clean-list.txt`；`mo history [--json] [--limit N]` 事后审计，日志在 `~/Library/Logs/mole/{operations,deletions}.log`。设 `MO_NO_OPLOG=1` 可关操作日志。
6. **VPN 下 optimize 会跳过 DNS/路由刷新**：开着 Clash 时 `mo optimize` 显示 `skipped, active VPN detected`，属正常。

## 六、本机容量事实与结论

`mo clean` 在本机实际只能释放约 6 MB（`mo history` 显示一次 clean 后 7 items / 6.0 MB）。真正大头在别处：

```
~/Library/Containers           11G
~/Library/Application Support  4.7G
~/Documents                    3.8G
~/Library/Caches               899M（其中 Playwright 572M）
```

结论：Caches 之外 `mo clean` 基本不动；找大头用 `mo analyze`（交互式磁盘浏览、可按大小下钻、多选移入废纸篓）。

来源：[tw93/Mole](https://github.com/tw93/Mole)
