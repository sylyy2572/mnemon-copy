---
id: "f8579f24-9b33-4a7e-bd61-efd70f8ee8b8"
title: "Scrapling MCP 运行时迁移到 ~/.dsh/mcp-runtimes（选位依据、重建流程与插件健康判据）"
description: "把 Scrapling MCP 的 venv 从 ~/.venv/scrapling 迁到 ~/.dsh/mcp-runtimes/scrapling：三个候选位置的取舍（dsh-runtimes 受 payloadDigest 校验，不可用）、venv 因 shebang 绝对路径必须重建而非 mv、迁移后验收与磁盘清理数据、以及 dsh-mcp-manager-plus 六项功能测试确认本次故障与插件无关。"
status: "active"
created_at: "2026-12-06T12:51:51.242Z"
updated_at: "2026-12-06T12:51:51.242Z"
content_hash: "25c1b00897979a67b57042a408548749020ea07d86630b123e8c965daffbce5d"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
session_ids:
  - "mnemon-review-v1-c4f4262c-af77-47a6-ac0f-30078952070b"
memory_body_ids:
  []
---

# Scrapling MCP 运行时落位：迁入 `~/.dsh/mcp-runtimes/`（实测）

> 前序：`bcfc1b05-fee2-4b26-9f30-6943d42d3b56`（空壳故障：`挂载=True phase=active` 但 `工具=0` = venv 丢失；诊断三步与重启必要性，**其修复路径 `~/.venv/scrapling` 已被本篇取代**）、`e362ceb9-cbc4-47aa-b4bd-da7d52cfc486`（plus 的 patch 行格式与 HTTP 接口）、`6b9e8dcd-4f4e-4874-8f88-d8926b42de75`（17 个工具逐项验证）。
> 本篇新增：**运行时该放哪个目录**的取舍、迁移必须重建的原因、plus 插件本身的六项功能验收。

## 位置取舍（核心结论）

| 候选 | 判断 |
|---|---|
| `~/.venv/scrapling` | ❌ 原位置。用户级目录，曾被整体删除且不易察觉 |
| `~/.dsh/dsh-runtimes/` | ❌ **危险**。这里放 `dsh-primary-runtime`，目录带 `payloadDigest`（`runtime.json`），由 `workspace-dependencies` 行按 `dshHomePath('dsh-runtimes','dsh-primary-runtime')` 依赖；DSH 升级时会校验/替换 |
| `~/.dsh/mcp-runtimes/scrapling` | ✅ 采用。在 `.dsh` 内、不在 DSH 托管运行时路径下、目录名即用途 |

DSH 侧依据：内置 `@deepseek-ai/dsh-web-app/cordis.patch.yml` 中 `workspace-dependencies` 的 `config.root` 与 `skill-office` 的 `pythonEnvironment: 'workspace-dependencies'` 说明 `dsh-runtimes/dsh-primary-runtime` 属于 DSH 自己管理的运行时（作为对照，别把用户装的东西放进去）。

## 迁移必须"重建"而非 `mv`

venv 内约 20 个脚本用**绝对路径 shebang**，`mv` 后全部失效：

```bash
# 受影响示例
bin/activate, bin/pip, bin/python3, bin/scrapling, bin/scrapling-mcp, bin/patchright, bin/playwright
#!/Users/lyysoniubi/.venv/scrapling/bin/python3   <- 移动后指向不存在的路径
```

所以流程是：新位置建 venv → 重装 → 切配置 → 删旧。

```bash
mkdir -p ~/.dsh/mcp-runtimes && python3 -m venv ~/.dsh/mcp-runtimes/scrapling
~/.dsh/mcp-runtimes/scrapling/bin/pip install "scrapling[ai]"    # 实测拉到 0.5.2
# 握手验证 2.43s 通过后再改配置，避免切换过程中断服
curl -X POST <API_PREFIX>/mcp-manager-plus/save -d '{...}'        # 或 GUI 编辑 command
curl -X POST <API_PREFIX>/mcp-manager-plus/restart -d '{"id":"mcp-scrapling"}'
```

迁移后 patch 行（Desktop profile `~/.dsh/profiles/desktop/cordis.patch.yml`）：

```yaml
- id: mcp-scrapling
  name: "@deepseek-ai/dsh-mcp-client"
  config:
    serverName: "scrapling"
    transport: "stdio"
    command: "/Users/lyysoniubi/.dsh/mcp-runtimes/scrapling/bin/scrapling-mcp"
```

## 浏览器缓存完全复用（省约 99 MiB）

`pyvenv.cfg` 记录用系统 python 3.13.9 建的 venv；新装 `playwright 1.65.3` 虽期望 `chromium-1255`，但 Scrapling 实际走 **patchright 1.64.4 → `chromium-1248`**，该缓存已在 `~/Library/Caches/ms-playwright`。因此**不要**执行 `patchright install chromium`；先跑握手与一次真实抓取，通过即复用。

## 验收矩阵（迁移后全部通过）

| 路径 | 方法 | 结果 |
|---|---|---|
| 新可执行存在 | `bin/scrapling-mcp`，shebang 指向新路径 | ✅ 0.5.2 |
| MCP 握手 | 直接执行 | ✅ 2.43s |
| 纯 HTTP | `make_request` → quotes.toscrape.com | ✅ 200，10 条 |
| 浏览器/JS 页 | `browser_fetch`（/js/） | ✅ 200，10 条全文 |
| 托管状态 | plus `/servers` | ✅ 工具=17，`connection.state: connected` |

## 副作用：`make_request` 的选择器行为（易误判为故障）

```
css_selector="title::text"  -> 空字符串（工具会预处理掉 ::text，对 <title> 失效）
css_selector="title"        -> 返回 <title>Quotes to Scrape</title>
css_selector=".author::text"-> 正常，工具内部本就提文本
```

规则：**调用 MCP 工具时选择器不要写 `::text`**（写 `.author` 即可）；只有自己写 Python 时才用 `::text`。

## plus 插件侧验收（结论：本次故障与插件无关）

版本：插件 0.5.2，peerDependencies `>=0.1.6-alpha.1 <0.2.0-0 || >=0.2.0-rc.1 <0.3.0-0`，DSH `0.2.2-rc.5` 落在第二区间。

六项功能实测通过：`GET /servers` 200、`POST /refresh` 200、`POST /restart` ok、`POST /toggle {enabled:false}` → 工具归 0（`挂载=True`）、再 `true` → 回到 17、面板路由返回完整 JSON。

健康判据（可直接照抄检查）：`enabled/editable/removable=true`、`live.toolCount=17`、`connection.state="connected"`、`issues: []`。**唯一的日常告警信号是 toolCount 从 17 变 0**——那意味着运行时文件消失，不是插件坏了。plugin-data 侧 `bindings.json` 首次绑定才生成，未创建不算异常。

## 清理数据（迁移同批完成）

| 项目 | 大小 | 处理 |
|---|---|---|
| 旧 `~/.venv/scrapling`（含空 `~/.venv`） | 366M | 删除 |
| `~/Library/Caches/pip`（本次安装产生） | 119M | 删除 |
| venv 内 226 个 `__pycache__` | 约 5M | 删除（新 venv 360M） |
| `.plugin-manager` 日志 | 56K | 删除 |
| `ms-playwright` 浏览器缓存 | 572M | **保留**（仅 chromium-1248 一套） |

合计释放约 485 MB。遗留隐患：`~/.dsh/mcp-runtimes/scrapling` 仍不在版本控制内，丢了只会表现为 toolCount=0；可加启动自检 `test -x ~/.dsh/mcp-runtimes/scrapling/bin/scrapling-mcp || echo 丢失`。
