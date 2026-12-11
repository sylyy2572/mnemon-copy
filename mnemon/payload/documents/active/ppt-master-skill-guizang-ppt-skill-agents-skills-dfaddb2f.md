---
id: "dfaddb2f-b041-4150-bb98-d82620bcc966"
title: "全局替换 ppt-master skill 为 guizang-ppt-skill（~/.agents/skills）"
description: "记录按用户要求彻底删除 ppt-master 的全部配置与文件，并从 op7418/guizang-ppt-skill 全新克隆安装到全局 ~/.agents/skills，所有 agent 可调用；含删除清单、安装路径、验证结果及缓存保留说明。"
status: "active"
created_at: "2026-12-08T14:04:42.318Z"
updated_at: "2026-12-08T14:04:42.318Z"
content_hash: "9b5bd2e96b8804d3eea0f96fdc2ace6d8fcef7e0edf8d85089afdb7a7188a543"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-889484f3-81f7-436c-bba6-fa4dc2c8c4bb"
memory_body_ids:
  []
---

# 全局替换 ppt-master skill 为 guizang-ppt-skill

## 背景与关联
承接既有 ppt-master 安装文档：`b553b0e5-3f64-45bc-ae02-dbf64eaade40`（安装、依赖、用法）、`28e58190-986b-4813-9090-3445db8928c5`（最终落位 `~/.agents/ppt-master`）、`cd0f055f-9f61-4aba-8584-e83a24a3409e`（`~/.agents/skills` 目录整理）。
用户要求：把 ppt-master 这个 skill 及**相关所有配置文件删干净**，替换为 `https://github.com/op7418/guizang-ppt-skill`，同样放到全局让所有 agent 都能调用的 `.agent(s)` 文件夹。

## 关键结论：全局 skill 发现目录
- DSH 的全局 skill 根是 `~/.agents/skills`（用户口语说的“`.agent文件夹`”即指 `~/.agents` 配置主目录；rank 500 的全局发现目录，所有 agent 都能调用）。
- 旧的 ppt-master 在此目录下是一个软链接，指向完整仓库目录 `~/.agents/ppt-master/`。

## 删除的旧内容（ppt-master 全部残留）
| 内容 | 原位置 |
|---|---|
| skill 发现软链接 | `~/.agents/skills/ppt-master` → `~/.agents/ppt-master/skills/ppt-master` |
| 完整仓库目录（含 `.git`、`skills/`、`docs/`、`scripts/`、`templates/`、`references/`、`workflows/` 等） | `~/.agents/ppt-master/` |

删除后验证：`~/.agents` 内已无任何 ppt-master 文件；skill catalog 中 `ppt-master` 已消失。

**未改动项**：`~/.dsh/storages/session_projcache`、`~/.dsh/rewind-snapshots`、`~/.dsh/dsh-market/catalog-served`、`.dsh-market/discovery-*` 中仍含 ppt-master 字样的记录——这些是会话历史/缓存/日志而非配置，不影响 skill 加载，故保留。

## 新安装
- 来源：`https://github.com/op7418/guizang-ppt-skill`，克隆到 `~/.agents/skills/guizang-ppt-skill/`（完整 git 仓库，commit `93d21bf`，保留 origin 可后续 `git pull` 更新）。
- 交付内容：`SKILL.md`（frontmatter `name: guizang-ppt-skill`）+ `assets/`（13 文件）+ `references/`（12 文件）+ `scripts/`（4 文件）+ `docs/`（1 文件），全部依赖齐全。
- 能力：生成横向翻页网页 PPT（单 HTML），两种风格——①“电子杂志 × 电子墨水”（衬线 + 流体背景 + 暖色），②“瑞士国际主义”（无衬线 + 网格点阵 + IKB/柠檬黄/柠檬绿/安全橙高亮）；含 WebGL 背景、演讲者视图、观众屏同步、讲稿备注等。触发词：制作分享/演讲/发布会风格网页 PPT、“杂志风 PPT”、“瑞士风 PPT”、“Swiss Style”、“horizontal swipe deck”。

## 验证结果（全部通过）
- DSH 已自动发现新 skill：当前会话 skill 目录出现 `guizang-ppt-skill`，`ppt-master` 消失（catalog 实时刷新，无需重启）。
- `~/.agents` 内无 ppt-master 残留；新 skill 引用的所有子目录齐全；git 状态干净。
- 新会话即生效，当前会话 skill 列表也已实时刷新。
