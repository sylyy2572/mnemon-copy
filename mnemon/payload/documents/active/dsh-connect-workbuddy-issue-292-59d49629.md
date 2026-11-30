---
id: "59d49629-eea7-4d38-82a8-777871bf7654"
title: "dsh-connect-workbuddy issue #292 倍率显示调查：同名孪生模型与双通道目录合并"
description: "核查 GitHub issue #292（国际版 Deepseek-V4.1-Flash 显示 x0.00 vs 官方 App 0.11x）的结论：并非算错价，而是 CLI/App 双通道返回同名不同 id 的孪生模型；含本机插件代码证据、判据与给作者的回复建议。"
status: "active"
created_at: "2026-11-24T07:02:00.747Z"
updated_at: "2026-11-24T07:02:00.747Z"
content_hash: "2d212a0796f7bb7c343c7177dd3519f3f3a280cee5875b398eecfdbdd939d1fc"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-ad11ae7d-ed31-4c6c-898f-265a1e9d24b9"
memory_body_ids:
  []
---

# dsh-connect-workbuddy issue #292 倍率显示调查

## 背景
- GitHub issue #292（WB 国际版倍率显示错误），提出者 sylyy2572，状态 Backlog（未关闭）。
- 现象：插件卡片里 `Deepseek-V4.1-Flash` 显示 `x0.00`，官方 WorkBuddy App 里同名模型显示 `0.11x`，怀疑倍率读错。
- 作者 dingminhua 结论：**不是读错倍率、不该改价格代码**，而是“同名孪生模型”造成的误会——0.11 不属于你看到的那一行。

## 核心结论（有代码支撑）
国际区 `/v3/config` 在 **CLI 通道**与 **App 通道**各返回一份名单，两份“同名不同 id、不同价”，且**互不包含**：

| id | 出现位置 | 插件显示 | 官方 App 显示 |
|---|---|---|---|
| `deepseek-v4.1-flash` | 仅 CLI 通道，App 文档里没有此 id | `x0.00` | 不收录（App 里根本没有该行） |
| `deepseek-v4.1-flash-sg` | 两个通道都有 | `x0.03`（插件按 CLI 结算价取） | `0.11x`（App 通道价） |

要点：
1. 两者显示名、说明、能力字段逐字相同，插件只能靠 `x0.00` / `x0.03` 后缀区分。#280 曾试加 `(模型id)`，因太长被截断又撤回。
2. 插件以“CLI agent 身份”聊天、按 CLI 价结算，所以 `-sg` 取 0.03 而非 0.11；改双通道合并优先级只会把 `-sg` 错改成 0.11，并牵连另外 18 个同价模型。
3. 作者提交的 commit `7513e88` **未改任何价格逻辑**，只更正 `src/catalog.ts` 一处写反通道归属的旧注释，外加修 #293。
4. 插件显示的倍率是如实的目录展示，不是算错价。

## 本机代码证据（已核对，与作者说法一致）
- 安装插件：`dsh-connect-workbuddy@5.31.2`，路径 `~/.dsh/profiles/desktop/node_modules/dsh-connect-workbuddy/`。
- 文件 `lib/host-heartbeat-DS8vA9bT.js`：
  - L6894-6909 `mergeModelRosters` 注释：CLI 独有 `deepseek-v4.1-flash`；`-sg` 两通道价不同（desktop `x0.11` / CLI `x0.03`）；CLI 作 primary。
  - L7306-7369 `fetchModels`：国际区分两次 UA（User-Agent 选通道）读配置再合并；CLI 读失败会降级并标注 `degraded`。两份文档互不包含：desktop 独有 `max-model`/`hy4free`/`hy4std`；CLI 独有 `fast-model`/`balanced-model`/`primary-model`/`deepseek-v4.1-flash`/`hy4-preview`/`gpt-5.5`/`gpt-5.4`/`glm-5.2`。
  - L9916 静态表里 `deepseek-v4.1-flash` 确有其行（contextWindow 1e6 / maxTokens 128e3）。
- 客户端 `client.js` L14902 用 ` · x` + `rate.toFixed(2)` 渲染后缀；L12741 用 `["x", effectiveRate(model).toFixed(2)]`。

## 作者等待用户确认的两条判据
1. 卡片里的 deepseek 是**两行同名**（`x0.00` 与 `x0.03` 各一行）→ 同名孪生、非 bug；还是**只有一行** `x0.00` → 继续查。
2. 模型区顶部有没有琥珀色「模型目录降级」提示 → 有则是 #288 的上游限流降级显示，恢复后点“从 WorkBuddy 刷新”即可。

## 截图观察（本次核查）
- 截图1（插件卡片）：国际版列表里 `Deepseek-V4.1-Flash x0.00` 单独一行；可见范围内无 `x0.03` 行、无降级提示、该行无 Free now 徽章（徽章在下面的 Hy4 flash 上）。
- 截图2（官方 App）：`Deepseek–V4.1-Flash 0.11x` 被选中。
- 结论落在“一条都没有 → 需要继续查”分支，但截图可能未滚全，回复时应再确认列表里是否真的没有 x0.03 行——这是问题定性的关键。

## 给作者的回复建议（parent 产出，可直接用）
- 正面回答两条判据：卡片里 deepseek 只有一行 `x0.00`，无 x0.03 行、无琥珀降级提示、x0.00 行无促销徽章；官方 App 同时刻报 0.11x。
- 指出矛盾点：App 明明显示一行 `Deepseek–V4.1-Flash 0.11x`，作者却说 App 不收录 `deepseek-v4.1-flash` 这个 id——是否上游把 App 侧 0.11 的名字也改成不带 -sg 的显示名？并请作者在卡片上标 id 或加“显示完整 id”开关。
- 同意配合抓两份 `/v3/config` 文档原文（含 UA、抓取时间）发作者。
- 自查最简动作：点“从 WorkBuddy 刷新”或把列表滚到底，看 deepseek 是否变成两行（x0.00 与 x0.03）。

## 附加风险提示
- #214 实测 `-flash` 存在“广告 0.00、实际扣真积分”的情况，**0.00 别当成省钱依据**，以 `usage` 里实际积分为准。
