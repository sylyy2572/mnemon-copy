---
id: "fe055048-5a0c-435e-a31d-9134220c2e9f"
title: "DSH 液态玻璃（Liquid Glass）主题插件：可接入点调研与路线取舍"
description: "为 DSH Web GUI 做 Liquid Glass 主题插件的调研结论：三条样式注入通路、稳定的 data-* 钩子与哈希类名风险、macOS 原生 vibrancy 现状、Electron/Chromium 版本对真折射的支持、iOS 27 Liquid Glass 官方改动事实、可复用开源实现，以及推荐技术路线（含待用户确认的选项）。"
status: "active"
created_at: "2026-12-02T15:27:52.350Z"
updated_at: "2026-12-02T15:27:52.350Z"
content_hash: "6a41f1701261cc7d064aa0c205520b2232bc4b719c549c8f2086e759eb73b217"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-99602cd8-f770-4709-8cc1-2b912e249c96"
memory_body_ids:
  []
---

# DSH 液态玻璃主题插件：调研结论与路线

目标：给 DSH（DeepSeek Harness）Web GUI 做一个「液态玻璃 / Liquid Glass」外观插件，能在 dsh 中正常加载、可验收。

## 运行环境事实（实测）

- 形态：Electron 桌面版，`DSH_PROFILE=desktop`；代码在 `app.asar` 内。
- GUI：`http://127.0.0.1:52373`，未带 token 访问返回 401（因此不能直接抓页面自查）。
- profile 目录：`~/.dsh/profiles/desktop`，已装 17 个 bundle。
- 版本：DSH 0.2.2-rc.5；**electron 44.7.0 / chrome 152.0.7977.130 / node 24.21.0**。
  → 渲染层是 Chromium 152，`backdrop-filter: url(#svg)` 可用，即**真折射（refraction）在 Desktop 上可行**，不只是模糊。

## 三条真实的样式注入通路

1. `ctx.theme.overrideTokens(source, {token: {light, dark}})` —— 官方 token 覆盖层，只能改颜色，做不出模糊/高光/折射。
2. `ctx.theme.register({id, colorScheme, tokens, icons})` —— 注册整套主题；但内置 Appearance 行只有 浅色/深色/跟随系统 三个方块，自定义主题无法从 UI 选中。
3. 全局样式表注入 —— `dsh-client-ui-theme` 自己就是这么做的（`installThemeStyles` 往 `document.head` 插 `<style>`）。

结论：要接近官方观感必须突破纯 token，走「token 覆盖 + 全局 CSS」。

## 可挂载的稳定钩子（优先用这些，别碰哈希类名）

- `html[data-platform='darwin']`、`data-ds-dark-theme`、`data-ds-theme-source`
- `.frame` 上的 `data-sidebar-collapsed / data-sidebar-drawer / data-sidebar-instant`、`data-rightbar-collapsed / data-rightbar-fullscreen / data-rightbar-instant`、`data-dragging`、`data-animating`
- `data-shell-overlay`、`data-shell-bottom`、`data-shell-leading`、`data-global-panel`
- `data-composer-card` / `-seat` / `-dock`、`data-conversation-header-*`、`data-chat-*`、`data-modal-*`

组件类名是**哈希化**的（实测如 `PIRFFq_frame`、`PIRFFq_sidebarCol`），跨版本会变 —— 覆盖它们会随 DSH 升级静默失效，路线选择上应排除。

## 关键前提：DSH 在 macOS 上已有原生 vibrancy 底子

`[data-platform='darwin'] .frame { background: 0 0 }`，侧栏走 `--dsw-specific-sidebar-tint` + 上下蓝色/紫罗兰 wash，并已有 `prefers-reduced-transparency` 降级。
→ 这不是从零造玻璃，而是把已有的半透明底子升级为真正的液态玻璃；降级路径天然存在。

## iOS 27 / macOS 27 的 Liquid Glass 事实（已独立复核）

- macOS 27 代号 **Golden Gate**，2026-09-14 发布，当前公开版 27.2.1（2026-11-09）。iOS 27 同步于 2026-09 发布。
- WWDC26 的三处渲染改动（[MacRumors, 2026-06-10](https://www.macrumors.com/2026/06/10/how-liquid-glass-is-changing-in-ios-27/)）：
  1. 更有效地扩散复杂内容（可读性）；
  2. 玻璃元素周围新增**变暗的边缘**（darkened edge）用于层次与分离；
  3. **高光更亮**（brighter specular highlights）。
- 用户侧头号变化：Settings 里新增**透明度滑杆**，ultraclear ↔ fully tinted，默认比 iOS 26 更不透明。
- **Apple 不公布任何数值**（无模糊半径、饱和度倍数、描边宽度）；HIG Materials 页面纯定性。所有数字都是社区逆向起点值，需按实际观感调。
- 材料需适配 Reduce Transparency / Increase Contrast。

## 可复用开源实现（license 已核）

- [shuding/liquid-glass](https://github.com/shuding/liquid-glass) — MIT，单文件。
- [dpawlikowski/liquid-glass](https://github.com/dpawlikowski/liquid-glass) — MIT，纯 CSS/SVG。
- [samasante/liquid-glass](https://github.com/samasante/liquid-glass) — MIT，Safari 兼容版。

用法：借鉴技法，代码按 DSH token 体系重写；直接塞 React 组件会破坏 DSH 主题联动。

浏览器支持：`backdrop-filter: url(#svg)` 仅 Chromium 支持；Safari 侧 [WebKit #245510](https://bugs.webkit.org/show_bug.cgi?id=245510) 自 2022 年未修。

## 推荐技术路线（提案，尚待用户确认）

- **覆盖范围**：只做 chrome 层（侧栏、顶栏、输入卡、浮层/菜单/弹窗/工具卡），会话正文保持不透明 —— 官方原则即「glass as chrome」；正文加 backdrop-filter 会拖慢长文滚动。
- **侵入性**：token 覆盖 + 全局 CSS，只挂 `data-*` 与已发布的 `--dsw-*` 变量，不碰哈希类名；代价是个别表面只能靠祖先选择器近似命中。
- **折射分档**：大面积（侧栏、正文背景）用「模糊 + 饱和 + 边缘明暗」，小面积（输入卡、菜单、弹窗、工具卡）用真折射 `url(#svg)`，把昂贵滤镜限制在少量小元素。
- **可配置性**：用 `Config` 暴露少量旋钮（总开关、玻璃强度、模糊半径、`tint 0..100` 对应 Apple 滑杆、是否启用折射），写在 `cordis.patch.yml`，升级不丢；不做设置页 UI（Appearance 行被 ui-theme 独占）。
- **平台策略**：Desktop（Chromium）最优，其他浏览器自动降级为模糊玻璃，不为 Safari 单独调优。
- **安装与验收**：直接 `install_bundle` 进 desktop profile（否则无法验证「正常加载」）；视觉验收用 macOS `screencapture` 仅截 DSH 窗口自查迭代。
- **命名**：`@local/dsh-liquid-glass`，中文「液态玻璃」/ 英文「Liquid glass」，`locale/en.json` + `locale/zh.json` 双语 + 自绘玻璃质感 SVG 图标与详情预览图。
- **权威依据**：以 iOS 26 Liquid Glass 为正式规范基线，iOS 27 增量（暗边、更亮高光、透明度滑杆）作为增强，文档中注明依据版本。
