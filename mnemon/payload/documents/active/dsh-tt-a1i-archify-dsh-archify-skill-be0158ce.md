---
id: "be0158ce-9bfa-4248-91e1-bb8d5ffa2b49"
title: "在 DSH 中触发 @tt-a1i/archify-dsh（archify skill）创作交互式架构图"
description: "调查结论：archify-dsh 是 Skill-only bundle，挂载 filesystem skill provider 暴露内置 Archify 3.3.0 的 archify skill；记录在 desktop profile 的安装路径、触发/调用方式、支持图类型与生成文件的注意点。"
status: "active"
created_at: "2026-11-29T16:26:26.425Z"
updated_at: "2026-11-29T16:26:26.425Z"
content_hash: "c7499dbed868b9235fc4e9239242069f1eb6f391829a9bdadfbd494747a07dcb"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-747de6dd-3315-4a46-a046-1de1a8a5ffa9"
memory_body_ids:
  []
---

# 在 DSH 中触发 @tt-a1i/archify-dsh（archify skill）创作交互式架构图

用户问：这个插件怎么触发创作交互式架构图，它是一个 skill 吗？结论：是——准确说是**「仅提供 Skill 的 bundle」**。

## 定性（有本机文件证据）
- `@tt-a1i/archify-dsh@1.2.0` 的 `package.json` 只声明 `dsh.bundle.patch`，不注册任何原生工具、Web UI 或命令。
- 唯一作用：通过 `cordis.patch.yml` 挂载一个文件系统 Skill 提供器（`providerName: archify-plugin`，`includeDefaultRoots: true`），把内置 **Archify 3.3.0** 的 `archify` skill 暴露给 DSH。补丁用 `!!js` 表达式基于 `baseUrl` 定位已安装包目录下的 `skills`，在宿主进程内求值（非 agent sandbox）。
- 安装路径（desktop profile）：`~/.dsh/profiles/desktop/node_modules/@tt-a1i/archify-dsh/`；skill 定义：`skills/archify/SKILL.md`；证据文件：`package.json`、`cordis.patch.yml`、`README.md`、`SKILL.md`。
- 接受宿主：`@deepseek-ai/dsh@0.2.2-rc.5`，Node `^22.19.0 || >=24.0.0`（README 声明，不等于保证其他 DSH 版本兼容）。
- 该 skill 已出现在当前会话可用 skill 列表，可直接使用。

## 触发 / 调用方式
1. **对话点名（README 官方方式）**：直接说「用 archify skill…」。示例：`Use the archify skill to map this repository's runtime architecture. Show 8–12 core components, one primary path, external dependencies, and trust boundaries. Put supporting detail in cards instead of adding more edges. After delivery, return the exact workspace paths of the specification JSON and the HTML artifact.` 中文等价：「用 archify skill 给我的项目画一张交互式架构图，展示核心组件、主调用链和外部依赖。」
2. **不点名、直接描述需求**：`SKILL.md` 的 description 覆盖可视化系统/API 调用/流程/数据 schema/时序/历史等场景，说「帮我画一张系统架构图 / 画出请求调用流程 / 把这张 mermaid 转成架构图」会自动匹配加载。
3. GUI 输入框通常有技能选择器可手动选 `archify`（未在本机核验；最稳妥的是前两种）。

## 「交互式」体现与图类型
- 选 `architecture` 类型产出可探索的独立 HTML：缩放/平移、明暗主题、动效、卡片下钻细节。
- 支持类型：architecture / workflow / sequence / dataflow / lifecycle / erd / class / tree / timeline / waterfall。

## 注意点
- 生成文件**不会自动出现在 Web 的「已生成文件」栏**；要明确要求返回「规格 JSON 与 HTML 的精确 workspace 路径」，再从工作区打开。
- 个人/项目目录下名为 `archify` 的 skill 副本优先级高于本 bundle；排查「skill 版本旧」时先看实际加载源路径与版本，不要直接删活的副本。
- 安装/升级：`dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0`（同一命令可升级）；升级插件不会升级有效 skill（若被个人/项目副本覆盖）。不要从 Git 源码安装。

## 关联
- 同环境 DSH skill 安装/使用记录见 Document `b553b0e5-3f64-45bc-ae02-dbf64eaade40`（ppt-master，含 desktop profile 环境事实）。
