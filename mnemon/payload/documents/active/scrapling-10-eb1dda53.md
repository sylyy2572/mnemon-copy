---
id: "eb1dda53-e645-432c-bccd-042de8f4d27f"
title: "Scrapling 实战边界：哪些站点能抓、是否需要登录、登录态如何复用（10 站点实测）"
description: "10 个真实站点实测：哪些公开可抓（豆瓣/当当/天气网/什么值得买）、哪些被强风控拦截（京东/淘宝/闲鱼）、登录态 save_state→load_state 跨会话复用验证，以及 CDP 连本机 Chrome 免密方案与风险。"
status: "active"
created_at: "2026-11-29T15:55:58.462Z"
updated_at: "2026-11-29T15:55:58.462Z"
content_hash: "aef6a4af4daa29f105f4af8a78cb133ebe9f58b55d7c47dc90a5bec5d7898967"
source_paths:
  - "scrapling-lab/books.csv"
  - "scrapling-lab/demo_spider.py"
session_ids:
  - "mnemon-review-v1-4734d930-6b53-4423-b9fa-3e1f1508b83f"
memory_body_ids:
  []
---

# Scrapling 实战边界：能抓什么、要不要登录、登录态怎么复用

> 前序文档：`6b9e8dcd-4f4e-4874-8f88-d8926b42de75`（接入方式与两条路径）、`fb5b5522-3b44-4850-b0c0-9ea7ec930e43`（disable_resources 提速）、`42958a3c-e5bd-446e-a00a-2dcf2095c08a`（磁盘审计与网络录制抓 API）。本篇只记录那几份之后新增的**站点可用性 / 登录需求**结论。

## 一、核心结论：登录需求分三类

| 情况 | 需要登录吗 | 实测例子 |
|---|---|---|
| 公开数据 | 不需要 | 豆瓣、当当、中国天气网、什么值得买 |
| 平台强风控拦截 | 不适用——**登录也解决不了** | 京东、淘宝、闲鱼 |
| 个人账号数据（订单/购物车） | 必须登录 | 依赖 save_state / CDP |

## 二、站点实测结果（2026-11-29，macOS 本机，无代理）

可抓：
- 豆瓣电影 Top250：`span.title::text` → 49 条（首页 25 × 2 页），含中英文名
- 豆瓣图书详情：`#wrapper h1 span::text` → 《小王子》
- 中国天气网 7 天预报：`.t li` → 7 条；解析结果如「30日（明天）晴 0℃~15℃」
- 当当搜索：拿到 40 条书名 + 现价 + 定价 + 折扣 + 评论数（真实价格区间覆盖 ¥1.00 的异常标价到 ¥144.70 套装）
- 什么值得买：完整好价流（标题/链接/作者/图片），未登录状态即可

被拦：
- 京东商品页：静态 `make_request` 返回 200 但正文仅 54 字符（动态渲染）；隐身浏览器 → `cfe.m.jd.com/privatedomain/risk_handler/...` 风控重定向；本机真实 Chrome → 直接跳 `passport.jd.com` 登录页
- 京东搜索页：同样 `risk_handler`（`evApi=color-mesh_A_SC_pc_search_java_Search`）
- 淘宝搜索：正文仅 14 字
- 闲鱼 goofish：正文仅 191 字
- 12306 余票页：正文 5103 字但内容为「网络可能存在问题」，未拿到有效数据

**判定要点**：京东这类是风控（账号信誉 + 行为验证）挡在门口，**不是"登录就能过"**；因此"给不给密码"对这类站点根本不构成解法。此外正文长度是最快的判据（200 + 几十字 ≈ 动态渲染或被拦）。

另一类失败与反爬无关：维基百科本次为 curl(28) 连接超时、proxy None 重试 3 次失败——属本地网络问题，需与反爬区分。

## 三、登录态跨会话复用（已完整验证）

在 `quotes.toscrape.com` 上用测试账号走通全流程：

1. `browser_open` 开 stealthy 会话
2. `browser_actions` 填表单并提交 → 页面顶部变为 `Logout`（登录成功）
3. `browser_save_state` → 落地 330 字节 JSON，结构 `{"cookies":[{name:"session", value:"eyJjc3Jm..."}], "origins":[]}`
4. `close_session` 关闭浏览器
5. 新开全新会话 + `browser_load_state` → 直接访问首页即显示 `Logout`，**无需再次输入密码**

结论：cookie 被完整保存并复用。注意事项：状态文件本身就是凭证，测试后应立即删除（本次已删 `/tmp/login-state-test.json`）；真实站点（如京东）cookie 有效期可能只有数小时。

## 四、三种登录方案与风险取舍

| 方案 | 做法 | 适用 | 风险 |
|---|---|---|---|
| A. 手动登录一次并保存状态 | `browser_open` → `browser_actions` 输入账密 → `save_state`，之后 `load_state` | 用户愿意提供账号 | 密码经过工具调用；状态文件有有效期 |
| B. 连本机已登录 Chrome（推荐） | `browser_open(cdp_url="http://localhost:9222")`，用户先以 `--remote-debugging-port=9222` 启动 Chrome 并自行登录 | 需要复用真实登录态 | 密码始终不离开用户浏览器 |
| C. 导出 cookie 灌入 | 从开发者工具复制 cookie → `browser_fetch_once(cookies=[...])` | 一次性任务 | 最繁琐、易过期 |

方案 B 命令示例：
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
```

必须向用户明示的三点：不要交出关联支付与实名的电商账密；登录态下高频抓取封的是**账号**而非仅 IP，且违反平台用户协议；cookie 会过期。

## 五、相对普通搜索（web_search / web_fetch）的差异表述

| | 普通搜索 | Scrapling |
|---|---|---|
| 输出形态 | 自然语言摘要 | 结构化数据（CSV/JSON） |
| 数据新鲜度 | 索引快照，可能滞后 | 此刻的真实页面 |
| 可否统计/自动化 | 不能 | 可算可定时 |
| 是否受"有没有人写过"限制 | 是 | 否 |
| 价格/库存/余票等具体数值 | 常搜不到准确值 | 精确到分/个 |

典型对照：问「当当上《Python编程》现在多少钱」，搜索给推荐博客写"约 70 元"；Scrapling 给 40 本书的实时价格表（如 `¥69.80 / 6.36折 / 30516条评论`），并能标出 `¥1.00` 的异常项。

## 六、可复用经验

- 先静态 `make_request` 试探（成本最低），再隐身浏览器，最后才考虑真实 Chrome / CDP；每步都记录状态码 + 正文长度。
- 批量站点探测时用一个脚本并行测（本次一次跑 5 个站点：淘宝/拼多多/12306/当当/闲鱼），再对成功的站点单独写选择器。
- 选择器不要凭印象写：本次当当 `ul.bigimg li` 等 5 个候选全为 0，最后靠逐个探测才定位到有效结构，说明**先列候选再验证**比盲写省时。
- 适合推荐给用户的场景：比价、查书、电影评分、天气/汇率/基金净值、arXiv/IEEE 等公开论文元数据、公开政务公告、不含联系方式的招聘列表。
- 不建议：强风控电商核心数据、个人账户数据、任何高频请求目标。
