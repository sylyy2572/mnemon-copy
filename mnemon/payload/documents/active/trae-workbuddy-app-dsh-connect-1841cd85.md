---
id: "1841cd85-064a-4460-a822-48fb8817d3d1"
title: "能否删除 Trae / WorkBuddy 桌面 App：dsh-connect 插件的登录态与设备身份依赖调查"
description: "调查结论：两个插件本质是借用本机登录凭据+设备身份直连云端的桥；Trae 是硬依赖不能删，WorkBuddy 因支持浏览器登录+自维护设备盐文件可脱离 App。含源码证据、本机状态与实操建议。"
status: "active"
created_at: "2026-11-29T15:01:11.455Z"
updated_at: "2026-11-29T15:01:11.455Z"
content_hash: "3b1e4ddd4e8a06b94d1218005a1fad4c7ceffef2a6ae7c6a5b94dcdbb62c445c"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-1a69cd9b-ef58-4057-a003-da02b5ec8ee0"
memory_body_ids:
  []
---

# 能否删除 Trae / WorkBuddy 桌面 App：登录态与设备身份依赖调查

## 一句话结论
这两个插件不是"远程控制"Trae/WorkBuddy，也不是把软件搬进 DSH，而是"桥"：借用本机已有的**登录凭据 + 设备身份**，由 DSH 直接向 Trae/WorkBuddy 云端接口发请求。关键不是 App 图标在不在，而是**登录态与设备身份文件是否还在本机**。

- **Trae：不能删。** 删了聊天和自动签到基本都废。
- **WorkBuddy：可以删（有前提）。** 本机已具备脱离 App 运行的条件。

## dsh-connect-trae —— 硬依赖本机 Trae，别删
证据（安装路径 `~/.dsh/profiles/desktop/node_modules/dsh-connect-trae/lib/index.js`）：

- 凭据读自 Trae 自己的本地文件：`~/Library/Application Support/Trae CN/User/globalStorage/storage.json`（macOS），或 CLI 的 `~/.trae-cn/trae-jwt-token`（index.js:3160-3218）。
- 设备 ID、MachineID、以及**设备密钥对（签名用）**也来自 Trae 的 `storage.json` / CLI 的 `argv.json`（index.js:4774-4833）。聊天请求要带 `DeviceID / MachineID / DevicePublicKey` 签名——见 `traeDeviceInfoBody()`（index.js:4580-4597）与 `Signature/Timestamp/Nonce` 的 sha256 签名（index.js:4568-4579）。
- **签到** `POST /trae/api/v2/ug/checkin_credits/claim` 要带 `x-device-id`——这正是"每台设备每天一次"的判定依据（README.md:119）。
- 找不到任何 Trae storage / CLI home 时直接报错，不会伪造身份：`resolve()` 在无凭据时抛 `no signed-in account found (...)` 或 unsupported-region 错（index.js:4101-4113、4839-4860）。
- `readAll()`（index.js:4313-4326）把桌面凭据（`readDesktopAll`）与插件自有副本（`readOwns`）按 account id 合并、保留 `expiresAtMs` 较新的那份；`current()`（index.js:3984-3989）走 `readAll → offered → rotated → inUse`。
- 插件在 `~/.dsh/.trae-auth.cn.json` 存的**只是 token 副本**（`importAccounts()`，index.js:4075-4100，写入时置 `source:"dsh"`），设备身份不存那里，每次回 Trae 安装文件现取。
- `logout()` / `deleteAccount` 只清插件自有副本与 `.lock`，**桌面 storage 文件刻意不动**（index.js:4176-4209），因为那是 Trae 应用自己拥有的登录态。
- Trae 没有"浏览器扫码登录"这条路，只能靠本机安装的登录态。

> 删掉 Trae（连同数据目录和 `~/.trae-cn`）→ 聊天和签到都失效；哪怕留着 token 也签不出合法设备身份。

## dsh-connect-workbuddy —— 可以不装 App
- 设置页有**扫码登录 / 网页登录**，浏览器授权即可，凭据落到插件自有保险库 `~/.dsh/workbuddy-vault/<区域>/<账号>.json`（README.md:27、85）。原文："不必先装 WorkBuddy 桌面 App""只需本机 WorkBuddy 的登录态，或在浏览器里登录一次即可"。
- 签名的设备头（X-Machine-ID / X-Session-ID）来自插件自维护的盐文件 `~/.dsh/.workbuddy-device.json`，默认档位 `balanced` + 虚拟设备值，**不需要 App 也能算**（host-heartbeat-ouv04iyA.js:4752-4784）。
- 签到 `POST /v2/billing/meter/daily-checkin` 用的就是这套可脱离 App 生成的设备头（host-heartbeat-ouv04iyA.js:8158-8175）。

真正仍需 App 在场的例外：
1. 若依赖"读取桌面 App 自己的登录文件"这条路且新版 App 加密了 token，解密要用 App 内置密钥与原生模块（README.md:134）——用插件保险库则不受影响。
2. 设备模式手动切到"真实值（X-Device-Token）"时需要 App 自带的 Turing SDK；默认虚拟档不需要。
3. 可选的 `codebuddy_ask` / CLI 桥接需要 CodeBuddy CLI，与 WorkBuddy App 是两回事。

## 本机状态（调查时）
- `Trae CN.app`、`~/Library/Application Support/Trae CN`、`~/.trae-cn` 均在，已开启自动签到。
- `workbuddy-vault/` 国内版与国际版都有账号，`.workbuddy-device.json` 盐文件在，WorkBuddy CN 已开启自动签到。
- 因此删掉 WorkBuddy 桌面端，聊天与签到大概率照常工作；Trae 必须保留。

## 实操建议
1. **Trae 留着，别删**——硬依赖。
2. **WorkBuddy 想删可删**，但先在插件设置 → WorkBuddy 确认扫码/网页登录的账号都在、模型能用；删后重启 DSH，用 `dsh plugin --profile desktop exec dsh-connect-workbuddy doctor` 验证状态。
3. 自动签到是插件在 DSH 运行期间按设备 ID 定时领的（dsh-connect-trae README.md:83-87）；两个平台都有"每台设备每天一次"限制——**删/重装 App 可能改变设备 ID，影响当天签到名额判定**。
4. 记忆口诀：**Trae 插件认"安装"，WorkBuddy 插件认"账号 + 登录方式"。**

## 关联
- 同为 dsh-connect-workbuddy 的另一项调查见 Document `59d49629-eea7-4d38-82a8-777871bf7654`（issue #292 倍率显示：同名孪生模型与双通道目录合并）。主题不同（目录/倍率 vs. 桌面 App 依赖），非重复。
