---
id: "28e58190-986b-4813-9090-3445db8928c5"
title: "ppt-master 最终落位：~/.agents 下的真实目录（与 mattpocock-skills 平级）"
description: "ppt-master skill 最终落位为 ~/.agents/ppt-master 真实目录，与 mattpocock-skills 平级；含兼容软链接与 DSH 发现入口。"
status: "active"
created_at: "2026-11-24T02:45:35.209Z"
updated_at: "2026-11-24T02:45:35.209Z"
content_hash: "b10016b817d484b62a01842cc8477a13d22232f66c7f2f78350cf1891ac547ef"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-e2b9351d-099e-438e-8aa2-127507b57bdd"
memory_body_ids:
  []
---

# ppt-master 最终落位：作为 `~/.agents/` 下的真实目录（与 mattpocock-skills 平级）

## 背景与关联
承接 `b553b0e5-3f64-45bc-ae02-dbf64eaade40`（ppt-master 安装、依赖、用法与验证）。用户随后要求把该 skill 放到 `~/.agents/` 下、与 `mattpocock-skills` 同级；经两步调整后，最终选定把仓库作为**真实目录**直接落在 `~/.agents/ppt-master`（完全对称，而非软链接），本文件记录最终落位与兼容措施。

## `~/.agents/` 现有布局
- `mattpocock-skills/`：真实目录（原有）
- `skills/`：原有目录（DSH 也扫描这里；未在它下面放 ppt-master，避免重复 catalog 条目）
- `ppt-master/`：真实目录（本次新增，含完整 `.git` 历史，commit `63a0367`）

## 最终路径与链路（真实目录版）
| 内容 | 位置 / 链路 |
|---|---|
| 仓库本体（真实目录） | `~/.agents/ppt-master/` |
| Skill 核心目录 | `~/.agents/ppt-master/skills/ppt-master/` |
| 兼容软链接（旧路径仍可用） | `~/.ppt-master` → `~/.agents/ppt-master` |
| DSH 发现入口（软链接） | `~/.dsh/skills/ppt-master` → `~/.agents/ppt-master/skills/ppt-master` |
| Skill 定义文件 | `~/.agents/ppt-master/skills/ppt-master/SKILL.md`（frontmatter `name: ppt-master`） |

调整步骤：先把原 `~/.ppt-master` 真实仓库 `mv` 到 `~/.agents/ppt-master`（保留 `.git`），再在旧位置 `~/.ppt-master` 建兼容软链接指向新家，DSH 发现链接改指向 `~/.agents/ppt-master/skills/ppt-master`。这样旧文档路径与更新命令 `cd ~/.ppt-master && ...` 仍然有效（实际作用于新目录），skill 保持单一副本、更新脚本照常可用。

## 验证结果（全部通过）
- skill 完整性守卫（SKILL.md 强制首命令）：exit 0 ✓
- DSH 发现链接解析：`~/.dsh/skills/ppt-master` → `~/.agents/ppt-master/skills/ppt-master/SKILL.md` ✓
- git 仓库正常：`63a0367 2026-11-20 08:41:49 +0000`（含 fix(servers) 提交）✓
- Python 依赖导入正常 ✓
- catalog 自动刷新即可发现，无需重启 ✓

## 日常用法（路径更新后）
- 更新：`cd ~/.ppt-master && python3 skills/ppt-master/scripts/update_repo.py`（经兼容软链接实际更新 `~/.agents/ppt-master`）。
- 源材料放 `~/.agents/ppt-master/projects/`，产出在 `exports/`（旧路径 `~/.ppt-master/projects/` 因软链接仍可用）。

## 相关文档
- `b553b0e5-3f64-45bc-ae02-dbf64eaade40`：ppt-master 安装全记录、Python 依赖（含可选 `cairosvg`）、渲染器函数 `get_png_renderer_info()`、验证命令与自然语言用法。
