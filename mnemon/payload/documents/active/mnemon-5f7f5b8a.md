---
id: "5f7f5b8a-1c70-46a8-8051-6d44a48f2bc1"
title: "Mnemon 记忆空间为空的原因与“嵌入配置”开关语义（含一次写入/召回实测）"
description: "核对“由 DSH 管理嵌入配置”(embeddingManaged) 的真实作用、解释“嵌入模型不可用·已嵌入 0/0”，并定位三个记忆空间 0 insights 的原因（主动记录是提示而非后台任务）；附实测：写入一条后 totalInsights 0→1、无向量仍可关键词召回。承接 cb6bd015 / 6ace19f3。"
status: "active"
created_at: "2026-11-30T05:13:32.528Z"
updated_at: "2026-11-30T05:13:32.528Z"
content_hash: "9e87b65e6528f8234e9da693ad966629d3ca8b4f1a2e086d28699dd1482dc63f"
source_paths:
  - "dsh-mnemon/lib/client.js"
  - "dsh-mnemon/lib/index.js"
  - "dsh-mnemon-strategy-auto-capture/lib/index.js"
session_ids:
  - "mnemon-review-v1-d3142935-f17b-41e4-8892-d2f53674bdc6"
memory_body_ids:
  []
---

# 记忆空间为空 vs 嵌入不可用：两个独立问题

## 背景与关联
用户（通信工程专业研究生，涉及课题组项目与学校课程）已完成三个记忆空间（个人与通用 / 课题组科研 / 课程学习，Mnemon Native）的创建与激活，`memorySpacesScope: global`，但界面显示「三个空间 0 条记忆」「嵌入模型不可用」。用户反复询问：最下面的「由 DSH 管理嵌入配置」开关要不要打开、嵌入不可用是否导致什么都没存。本记录固化核对结论与一次端到端实测。承接文档 `cb6bd015-c45f-4de5-9dc2-7aba240248a2`（存储范围 vs 记忆空间范围、三空间方案）与 `6ace19f3-6258-4eda-b7ec-4060e9c0c156`（documentsScope / runtimeUserScope / auto-capture sourceKeys 等其余配置项）。

## 一、「由 DSH 管理嵌入配置」管的是配置来源，不是启用开关
- locale 键均为 `config.embeddingManaged` / `config.embeddingManagedHint`（中/日两套文案），含义只有一条：开启后**用本页保存的 endpoint/模型/API Key 覆盖 Mnemon 子进程环境**；关闭则沿用 **Host 环境变量 + Mnemon 默认值**。
- 解析点：`dsh-mnemon/lib/client.js` 中 `embedding: resolveEmbedding(config.embedding)`，以及凭据引用处理 `resolveEmbedding(view.embedding)?.apiKeyRef`。
- 因此开关关闭 ≠ 没有嵌入，开关打开 ≠ 有了嵌入。用户机器上 Host 默认值与页面保存值都是 `http://localhost:11434` + `nomic-embed-text`，**开或不开结果完全一样（都连不上）** → 结论：保持关闭。
- 「已嵌入 0/0（0%）」的分母是记忆总条数，不是模型数量。0 条记忆时必然显示 0/0，不构成故障证据。

## 二、这行「嵌入模型不可用」的实际成因（实机检查）
- Ollama **已安装**：`/usr/local/bin/ollama`，client 0.40.16。
- Ollama **服务未运行**：`ollama --version` 报 `could not connect to a running Ollama instance`，`localhost:11434` 无监听。
- **未下载任何模型**：`~/.ollama/models` 目录不存在。
- 可选修复顺序（低优先级）：`ollama serve` → `ollama pull nomic-embed-text` → 回页面点「测试状态」→ 对已有记忆点「补齐」。

## 三、嵌入是可选的：官方语义 + 实测
写入回执的 `unembedded` hint 原文要点：无向量的记忆只是**语义匹配**找不到它，**关键词、链接、时间新旧三种召回仍然可用**，等服务可用后在 Mnemon Native 嵌入设置里「补齐」即可（该补齐走 DSH 使用的存储根与嵌入设置，终端 `mnemon` 命令可能两者都够不到）。
实测印证：写入后立即用"研究生"查询，返回 `matched_via: "hybrid"`、`confidence: "medium"`、`score: 0.45`，成功召回无向量记忆。

## 四、三个空间 0 insights 的真正原因：主动记录是"提示"，不是后台任务
- auto-capture 指引（`dsh-mnemon-strategy-auto-capture/lib/index.js`）原文逻辑是"**consider** 记录**至多一条**新的、用户提供的长期事实……比对已有记忆，跳过重复/机密/临时进度/猜测/助手自己说的话/仅从记忆读来的内容……**没有合格候选就继续对话、不写入**"。
- 即：每轮给模型塞一句提醒，由模型自行判断；**不是**定时扫描历史的后台程序。可靠性排序：主动记录（尽力而为）< 用户明确说"记住：XX"（走受监督写入）< 回复下方 🧠 图标手动确认（最可控，回执会显示落库空间）。
- 本次会话之前的对话内容全是"记忆系统怎么配置、开关什么意思"，正命中须跳过的"临时进度"，因此模型每轮都选择跳过——**是设计使然的正确跳过，不是配置损坏**。
- 佐证分层差异：三个空间 0 insights，但运行时记忆（第一层）有实质内容——某个工作区 `runtime/MEMORY.md` 已记下 Scrapling `disable_resources:true` 提速（78s→2s）技巧，另一个工作区记下水厂 ReAct 项目"只负责 ASR 模块"的边界约定。第一层每轮注入、门槛低；记忆空间需模型主动判断并执行"存记忆"。

## 五、端到端写入/召回实测（可复现的验证路径）
- 方式：明确请求后走受监督子代理写入，`action: "added"`，`memoryBodyIds: ["2993dc6b-..."]`。
- 落点：`~/.mnemon/data/2993dc6b-d286-4466-b19d-f3089a08b7a3/mnemon.db`，`category: context`，`importance: 3`，自动抽取实体「通信工程 / 课题组 / 研究生课程」，`oplog_count` 3→4。
- `mnemon status` 聚合：`totalInsights` **0 → 1**，`memorySpaces.active = 3`、`healthy = 3`、`writeEnabled: true`、`idleReviewAccess.state: "available"`。
- 结论：CLI、Provider、空间激活、写入链路**全部正常**；"没内容"只是没人（模型）去写。

## 六、顺手记录的 CLI 版本状态（时效性快照，2026-11-30）
- 本机 `mnemon version 0.2.14`（`/Users/lyysoniubi/.nvm/versions/node/v24.16.0/bin/mnemon`，darwin-arm64）；npm `latest` dist-tag 同为 0.2.14 → `mnemon update` 无版本可升。
- npm 上确实存在 `0.2.15-linux-x64`、`0.2.15-win32-arm64` 两个**平台二进制包**，但主包 `@mnemon-dev/mnemon@0.2.15` 为 404，且无 `0.2.15-darwin-arm64` → macOS ARM 上无法更新（不可强装异架构包）。
- 可复用操作要点：判断能否更新要看**主包版本存在性 + `latest` 标签 + 本平台二进制包的 dist-tag**三者，不能只看某个 `0.2.15-*` 子包存在；`@mnemon-dev/mnemon-<platform>` 各平台独立 dist-tag（如 `darwin-arm64`、`linux-x64`）。

## 结论（面向该用户的实操）
1. 「由 DSH 管理嵌入配置」→ **保持关闭**，与"空间没内容"无关。
2. 「嵌入模型不可用」→ Ollama 未运行且无模型；嵌入只是召回精度的锦上添花。
3. 想确保写入记忆空间 → 明说"记住：XX"或点 🧠 图标；日常对话中的偏好模型可能随手记但不保证，且"配置讨论/临时进度"会被正确跳过。
4. 验证方法 → 存一条后看 `totalInsights` 是否 +1，并用关键词召回确认（无向量也能召回）。
