---
id: "b553b0e5-3f64-45bc-ae02-dbf64eaade40"
title: "在 DSH 中安装并使用 ppt-master skill（macOS Desktop，含路径与验证）"
description: "记录 hugohe3/ppt-master 作为 DSH agent skill 的完整安装过程：DSH skill 发现目录、软链接方式、Python 依赖与可选渲染器、验证命令、日常用法与更新方法。环境为 macOS Desktop profile，Python 3.13.9（anaconda）。"
status: "active"
created_at: "2026-11-24T02:39:14.699Z"
updated_at: "2026-11-24T02:39:14.699Z"
content_hash: "d81358b7ba8ad15e57974e627ecac05ce58221a8ea6c09b55dfaf97ba5a97d04"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-40a42ae0-f25e-42b8-8926-fda2718d8edb"
memory_body_ids:
  []
---

# 在 DSH 中安装并使用 ppt-master skill

## 背景与结论
用户给出 GitHub 仓库 `https://github.com/hugohe3/ppt-master/tree/main`，询问是否为 skill、如何安装、用法与存储位置。

核对结论：
- 该仓库是 **PPT Master** —— 一个标准 agent skill（含 `skills/ppt-master/SKILL.md`，带 DSH 所需的 `name` / `description` frontmatter），并附带一套 Python 脚本工具链。
- 它**不是** DSH plugin/bundle，不走插件管理器；DSH 通过文件系统发现 skill（从 `~/.dsh/skills/` 等根目录，要求形如 `<root>/<名字>/SKILL.md`）。
- 能力：用 AI 把文档/主题生成为原生可编辑的 `.pptx`（真实形状、母版、图表、表格、动画、旁白，非图片贴图），数据本地处理。版本 `6.10.0`，MIT 协议。

## 环境事实（本机）
- DSH profile：`desktop`（macOS Desktop .app 安装）
- 安装根目录：`/Applications/DeepSeek Harness.app/Contents/Resources/app.asar/dsh/node_modules/@deepseek-ai/dsh`
- profile 目录：`~/.dsh/profiles/desktop`
- DSH skill 发现插件：`@deepseek-ai/dsh-skill-filesystem`（注意不是 `dsh-tool-skill-filesystem`）；ASAR 内文件需用运行时文件读取工具查看，直接 cat 会失败。
- Python：`/opt/anaconda3/bin/python3`，3.13.9（skill 要求 3.10–3.14，满足）；pip `/opt/anaconda3/bin/pip3`；git `/opt/homebrew/bin/git`。

## 安装步骤与最终路径
| 内容 | 位置 |
|---|---|
| 完整仓库（源码 + 示例） | `~/.ppt-master/` |
| Skill 核心目录 | `~/.ppt-master/skills/ppt-master/` |
| DSH 发现入口（软链接） | `~/.dsh/skills/ppt-master` → `~/.ppt-master/skills/ppt-master` |
| 用户放源材料目录 | `~/.ppt-master/projects/` |
| 生成 PPT 输出 | 项目目录 `exports/<名称>_<时间戳>.pptx`，另在 `svg_final/` 生成页面预览 |
| Python 依赖 | 装入当前 `/opt/anaconda3` 的 python3 |

- 安装前确认 `~/.ppt-master` 与 `~/.dsh/skills/ppt-master` 均空闲，然后 `git clone` 到 `~/.ppt-master`。
- 依赖：`pip install -r ~/.ppt-master/skills/ppt-master/requirements.txt`（skill 自带完整依赖清单；仓库根 requirements.txt 仅 `-r skills/ppt-master/requirements.txt`）。安装 exit 0。期间 pip 报 streamlit 对 pillow<13 / protobuf<7 的冲突警告，属共享 conda 环境既有问题，与 ppt-master 无关。
- 可选增强：`cairosvg` 不在 requirements 中，仅用于 SVG→PNG 回退（主视觉审查用 Playwright）；已额外 `pip install cairosvg cairocffi cssselect2` 成功，渲染器状态为 `('cairosvg', '(full gradient/filter support)', None)`。
- 软链接后 DSH 目录自动刷新，catalog 已出现 `ppt-master`，无需重启。

## 验证命令与结果
- skill 完整性守卫（SKILL.md 强制首命令）：exit 0 ✓
- 模块导入：`pptx` / `lxml` / `PIL` / `mammoth` / `markdownify` / `httpx2` / `pydantic` 均 OK ✓
- 渲染器信息函数实际名为 `get_png_renderer_info()`（不是 `get_png_renderer_status`），位于 `skills/ppt-master/scripts/svg_to_pptx/pptx_package/media.py`。
- 版本：`6.10.0`；git：`63a0367 2026-11-20 08:41:49 +0000`。

## 日常用法
无需写代码，对话里说自然语言即可；推荐把会话工作目录指向 `~/.ppt-master`（源材料与导出都落对位置）。示例：
- `请用 projects/我的报告/sources/report.pdf 生成一份 PPT`
- `请根据以下内容做一份 PPT：[粘贴内容...]`
- `用这份 PDF 快速生成一份 5 页 PPT，不用跟我确认`
- `把这份 .pptx 当模板，套用到新内容上`
默认流程先确认设计规范（模板、16:9、页数），再由 AI 完成内容分析→设计→导出。图片需求可在 `~/.ppt-master/.env`（从 `.env.example` 复制）配置生图/搜图 API Key，不配也有兜底。
更新：`cd ~/.ppt-master && python3 skills/ppt-master/scripts/update_repo.py`。

## 关联
本任务为一次性安装操作，未发现已有 ppt-master 相关文档（Document 搜索无命中）；本记录供日后复查安装状态/路径时参考。
