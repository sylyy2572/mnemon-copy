---
id: "2c0015b3-9a1b-43a4-870c-825f188fbedd"
title: "academic-humanizer vs blader/humanizer：学术去 AI 味 skill 选型结论与实测证据"
description: "对比两个去 AI 味 agent skill（AIScientists-Dev/academic-humanizer 与 blader/humanizer）的定位、规则差异、同一摘要实测输出、检测器与中文能力局限，给出\"英文论文选 academic-humanizer\"的结论及安装路径与改造建议。"
status: "active"
created_at: "2026-12-05T12:27:54.219Z"
updated_at: "2026-12-05T12:27:54.219Z"
content_hash: "576268fd4419ce06433174542b68ffa52ce6c2d00b5e384bc067222d4b7b1a2e"
source_paths:
  - "hum_ai/SKILL.md"
  - "hum_bl/SKILL.md"
  - "hum_ai/README.md"
  - "hum_bl/README.md"
  - "hum_bl/AGENTS.md"
session_ids:
  - "mnemon-review-v1-4c09c24a-10c8-44ef-a117-148512d92316"
memory_body_ids:
  []
---

# academic-humanizer vs blader/humanizer：学术去 AI 味 skill 选型

场景：用户在 `~/Documents/test` 下克隆两个仓库，评估哪个 skill 更适合"英文文献为主、偶尔中文"的学术写作。

## 结论

推荐 `AIScientists-Dev/academic-humanizer`。它的目标读者是审稿人，语域规则与论文写作对齐；blader/humanizer 面向博客/百科/聊天，改写学术文本时会破坏语域。

## 基本盘对比

| 维度 | academic-humanizer（`hum_ai/`） | blader/humanizer（`hum_bl/`） |
|---|---|---|
| 版本 / 体量 | v0.3.3，`SKILL.md` 2423 词 | v4.0.0，`SKILL.md` 5411 词，26 个编号模式 |
| 定位 | 论文、rebuttal、NSF/NIH 基金申请 | 博客、随笔、百科、聊天回复 |
| 结构 | 6 层：通用 AI-tell 目录 → 学术特有 tell → 保留学术惯例 → claim↔evidence 匹配 → voice/venue 校准 → 基金申请模式 | 26 个模式，按"强度+频率"排序 |
| 被动语态 / `we` / 有据对冲 | 明确**保留**（Layer 3 学术例外） | 把被动语态当 AI 特征（§11）要求改写 |
| 论断-证据纪律 | 有独立 Layer 4：每条论断须挂数字/图表/引用，动词强度不得超证据 | 只要求"不丢事实"，不校验 claim↔evidence |
| 改写范围 | 审计 → 改写 → 变更报告；结构不变、句数不变 | 允许合并/拆分/重排段落，可补细节 |
| 维护活跃度 | 最后提交 2026-07-03（约 5 个月未动） | 最后提交 2026-11-19，仍在迭代 |
| 中文支持 | 无 | 仅一句"该句式存在于所有语言"的提示 |
| 对 AI 检测器 | 声明不用于规避 AI 使用披露 | 声明"detectors still flag most of its output" |

规则覆盖交叉验证（词频统计）：`claim` 学术侧 19 次 / blader 13 次，`evidence` 19 / 1，`citation` 8 / 2，`hedg` 6 / 1，`venue` 6 / 0，`NSF` 7 / 0，`NIH` 5 / 0；而 blader 的通用词表（`delve`、`underscore`、`tapestry`、`testament` 等）更全。即：学术侧赢在学术概念，blader 赢在通用 tell 覆盖，因为 academic-humanizer 的 Layer 1 本就是从 blader 压缩而来（约 1/3 覆盖）。

## 实测证据（同一段 AI 味摘要，两个 subagent 各自严格按 skill 改写）

输入是一段堆满 `leverages`、`delve into`、`pivotal`、`it is worth noting`、`revolutionize` 的语义通信摘要。

- academic-humanizer 输出：降级了 `demonstrate`/`significantly`/`outperforms all prior baselines`，删掉 `somewhat`、`a wide range of`，并主动指出"原文无数字，我无法补，请你补"。
- blader/humanizer 输出：保留了 `a wide range of datasets` 与 `somewhat more robust` 两个空话；把炒作句改成 `we argue it is a step toward a new paradigm`（仍是炒作，加了别扭的第一人称限定）；产出 `which we take to matter for future networks` 这类中式英文。

结论：学术语域下 blader 的改写收益为负。

## 三条重要注意事项

1. **两者都不是"过检测"工具。** 降低的是读者感知的 AI 味，不是 AIGC 判定分；论文场景还涉及披露义务。
2. **中文场景两者都弱。** 词表全英文；中文高频标记（"值得注意的是""不仅…而且""在…的背景下""为…提供了新的思路"）两边都没有。只有结构性规则（长句堆叠、显著性炒作、三段式排比）可迁移。建议装完后自行在 `SKILL.md` 补一小节中文 tell 列表。
3. **academic-humanizer 偏旧且窄。** 若论文写作占比不到一半，反而应选 blader；也可把 blader 的 26 模式合并进 academic-humanizer 的 Layer 1 补短板。

## 安装

全局 skill 目录是 `~/.agents/skills/`（非 `~/.claude/skills`），DSH 自动扫描：

```bash
git clone https://github.com/AIScientists-Dev/academic-humanizer \
  ~/.agents/skills/academic-humanizer
```

其 frontmatter 含 `allowed-tools`、`compatibility` 字段，DSH 会忽略未知键，不影响加载。

## 踩坑记录

GitHub REST API 在该网络出口被限流（`API rate limit exceeded for 134.195.101.120`），用 `git clone` + 本地读文件代替 API 取 stars/forks/pushed_at。`/Applications/DeepSeek Harness.app/Contents/Resources/app.asar` 不是 zip，无法直接解包查 skill loader。

## 相关文档

- `cd0f055f-9f61-4aba-8584-e83a24a3409e`：`~/.agents/skills` 的整理记录、model-invoked vs user-invoked 机制与上下文开销。
