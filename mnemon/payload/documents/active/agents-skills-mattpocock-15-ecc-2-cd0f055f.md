---
id: "cd0f055f-9f61-4aba-8584-e83a24a3409e"
title: "整理 ~/.agents/skills：mattpocock 精选 15 个 + ECC 2 个（含调用机制与上下文开销）"
description: "记录在 ~/.agents/skills 精简/重装 agent skills 的结果：删 27 个 mattpocock 符号链接后精选恢复 15 个、新增 ECC 的 search-first 与 verification-loop，含路径、源仓库、备份、model-invoked vs user-invoked 机制、推荐流程与上下文开销提醒。"
status: "active"
created_at: "2026-11-30T06:52:32.767Z"
updated_at: "2026-11-30T06:52:32.767Z"
content_hash: "16d9557f6aed74e1165475e2fee50e175cce8dca90461b9848f99c652fce1137"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-2e4cf92a-8c9a-4b5a-aade-6e24878e6ff1"
memory_body_ids:
  []
---

# 整理 `~/.agents/skills`：mattpocock 精选 15 个 + ECC 2 个

## 背景与结论
用户希望精简并重装 agent skills。结果：从 `~/.agents/skills` 删除 **27 个 mattpocock skill 的符号链接**（源仓库 `~/.agents/mattpocock-skills` 保留，重装很快），再精选恢复 **15 个 mattpocock skill**，并新增 **2 个 ECC skill**。最终 `~/.agents/skills` 共 **25 个条目**，重复检查为 none。

## 关键环境事实与路径
- Skill 安装/发现目录：`~/.agents/skills/`（DSH 会扫描）
- mattpocock 源仓库：`~/.agents/mattpocock-skills/`（真实目录，保留 `.git`）
  - 源仓库 commit：`49dd158d1076134a641b33efb035946536778336`（2026-10-09，wizard template fixes #1237）
  - remote：`https://github.com/mattpocock/skills.git`
- ECC skill 来源：`https://github.com/affaan-m/ECC/main/skills/<name>/SKILL.md`（本机**无** ECC 本地 clone；raw 端点多次超时，最终经 GitHub API blob（`Accept: raw`）取到 `search-first`，`verification-loop` 由 raw 端点成功取得）
- 备份：`~/.agents/skills.backup.20261130-1441.tar.gz`（随时可恢复被删内容）

## 安装方式
- **mattpocock 15 个**：符号链接 → `~/.agents/mattpocock-skills/skills/{engineering,productivity}/<name>`（链接而非复制，源仓库更新即生效）
- **ECC 2 个**：直接写真实文件 `~/.agents/skills/<name>/SKILL.md`

## 精选的 15 个 mattpocock skill（按用途）
| Skill | 用途 |
|---|---|
| `grilling` | 需求模糊时像审稿人一样逐轮追问，把设计树分支问清楚（作者最推荐） |
| `tdd` | 写功能/修 bug 时红-绿-重构，按垂直切片推进 |
| `diagnosing-bugs` | 报错/性能变慢时的纪律化调试闭环 |
| `code-review` | 提交前双轴审查（是否符合规范 + 是否忠实实现需求），两个并行子代理 |
| `research` | 后台代理读一手资料，产出带引用的 Markdown |
| `domain-modeling` | 打磨领域模型，用边界场景压测术语（写 GLOSSARY/ADR） |
| `codebase-design` | “深模块”词汇表，设计小接口隐藏大行为 |
| `improve-codebase-architecture` | 扫描代码库找“加深”机会，出可视化 HTML 报告 |
| `retro` | 会话结束建议改进 agent 环境 |
| `to-spec` / `to-tickets` | 把对话变成规格 → 拆成有依赖关系的任务票 |
| `implement` | 按规格/任务票施工，内部驱动 `/tdd`，收尾 `/code-review` |
| `writing-for-agents` | 写 skill / AGENTS.md / CLAUDE.md 的方法 |
| `teach` | 多会话、把当前目录当状态化教室系统教学 |
| `handoff` | 把当前对话压缩成交接文档给新 agent |

## 新增的 2 个 ECC skill
- `search-first`（⭐）：动手写新功能/加依赖/写工具函数前，先搜 npm/PyPI、MCP、已有 skill、GitHub，给候选打分后决定“直接采用 / 扩展包装 / 组合 / 自建”。本质是 agent 指引而非可执行脚本；含 Quick Mode（内联）与 Full Mode（启动 researcher agent）。
- `verification-loop`：功能写完/提 PR 前的六阶段验证（构建→类型检查→lint→测试覆盖率→密钥扫描→diff 审查），产出 PASS/FAIL 报告；含“target acceptance 与本地检查分开报告”的要求。

## 保留的其它 skill（8 个，非 mattpocock/非 ECC）
`chief-of-staff`、`claude-handoff`、`loop-me`、`ppt-master`、`setup-ts-deep-modules`、`writing-beats`、`writing-fragments`、`writing-shape`。

## model-invoked vs user-invoked（重要机制）
DSH 的 skill 目录**只把 model-invoked 的那批列进可用清单**（description 精简版），user-invoked 的装了但不常驻：
- **自动触发（model-invoked，10 个）**：`grilling`、`tdd`、`research`、`code-review`、`diagnosing-bugs`、`domain-modeling`、`codebase-design`、`search-first`、`verification-loop`、`writing-for-agents`。直接用自然语言说需求，agent 判断匹配即自动加载。
- **显式调用（user-invoked，7 个）**：`to-spec`、`to-tickets`、`implement`、`retro`、`improve-codebase-architecture`、`teach`、`handoff`。需要明确说“用 xxx skill”才走。

若某 skill 触发过频（如只想快速写小函数却总走 `search-first`），可在对话里说“这次不用 search-first，直接写”。

## 推荐的标准流程（写代码类项目）
```
需求不清 → grilling 追问清楚
买轮子前 → search-first 先搜现成方案
动手前   → to-spec → to-tickets
写代码   → implement（内部走 tdd）
报错     → diagnosing-bugs
写完     → verification-loop → code-review
项目体检 → improve-codebase-architecture（每隔几天）
```

## 上下文开销提醒
- 常驻的是按需加载，不会一直占上下文；10 个 model-invoked 描述都很短，开销可忽略。**保持安装即可，不需要全开。**
- 真正吃上下文的是 **MCP 工具和 hooks**，不是 skill 数量——ECC 官方警告 MCP 开太多会把 200k 上下文压到 70k。
- 避免再塞入 ECC 那 300+ 个 skill 与大量 MCP。

## 相关文档
- `b553b0e5-3f64-45bc-ae02-dbf64eaade40`：DSH skill 发现机制、ppt-master 安装与 desktop profile 环境事实。
- `28e58190-986b-4813-9090-3445db8928c5`：ppt-master 最终落位为 `~/.agents/ppt-master`（与本目录平级）。
- `be0158ce-9bfa-4248-91e1-bb8d5ffa2b49`：在 DSH 中触发 archify skill 创作交互式架构图。
