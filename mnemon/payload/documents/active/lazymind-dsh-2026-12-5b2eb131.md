---
id: "5b2eb131-f139-46c6-9f61-6cf1440db369"
title: "LazyMind × DSH 集成连通性实测与配置现状（2026-12）"
description: "实测确认 LazyMind 在 DSH desktop profile 下 MCP 与工作流面板均已启用且连通；含验证方法、配置落点、官方集成架构、两处限制与 Reconnect 维护口径。前序见 cordis.patch.yml 清理与插件审计文档。"
status: "active"
created_at: "2026-12-08T12:42:48.850Z"
updated_at: "2026-12-08T12:42:48.850Z"
content_hash: "9877ef9957feb00fa29ff3ccd36089aab09ea6b85e842d56ab5bdd4f7fc8b567"
source_paths:
  - "~/.dsh/profiles/desktop/cordis.patch.yml"
  - "~/.lazymind/connections/deepseek-harness-47c3008d0e3a5a94.json"
session_ids:
  - "mnemon-review-v1-464f5693-333d-4e3b-9ec1-00f955c7cda2"
memory_body_ids:
  []
---

# LazyMind × DSH 集成连通性实测与配置现状

场景：用户要确认 LazyMind 在 DSH 里「好不好用、能实现什么、还差什么配置」。本轮为只读实测 + 官方文档核对，**未改任何配置**。前序相关文档：DSH desktop profile 的 `cordis.patch.yml` 清理与生效判定 `e8e4dfe0-141b-44d7-9bc3-fb6636f9a919`；MCP server 由 connector 迁到 mcp-manager-plus、serverName 全局唯一规则 `e362ceb9-cbc4-47aa-b4bd-da7d52cfc486`；DSH 第三方插件审计 `979c9cef-26d6-4d32-860b-3e61c68e62ee`。

## 一、结论

集成已连通、可用，且配置比预期完整：MCP 客户端与专用工作流面板都已由 LazyMind 连接器一次性装好并启用。剩余待办是「在里面配什么模型、导什么知识」，而不是「怎么接上」。

## 二、验证方法与证据（可复用口径）

在当前 DSH 会话直接调用 `mcp__lazymind__*` 工具，而非只看面板状态：

| 检查 | 证据 |
|---|---|
| MCP 真实连通 | 调 `calculator`：`1024 + 7*3` → `1045`（非占位响应） |
| 内置工具 | 列出 4 个：计算器、Wikipedia 搜索、学术文献搜索、网页抓取 |
| 工作流 | 列出 16 个内置工作流（论文全流程、PPT、AI Writer、产品方案、投标技术方案、图片生成等） |
| 生词本 | 读到「默认生词本」（provider=local） |
| 历史会话 | 读到一个 `test-workflow` 会话（status=stopped） |
| DSH 侧插件 | `mcp-lazymind`（`@deepseek-ai/dsh-mcp-client`）与 `lazymind-workflow-panel`（`@lazymind/dsh-workflow`）均 enabled 且 fiberPhase=active |

要点：面板 enabled 只是必要条件，必须跑一次真实工具调用才能确认 Bridge/配对健康。

## 三、配置落点（desktop profile）

来源 `~/.dsh/profiles/desktop/cordis.patch.yml`：

- MCP 行 `mcp-lazymind`：`serverName: lazymind`、`transport: stdio`、`command: ~/.lazymind/connector-launcher/lazymind`、`args: ['mcp','proxy']`、`env.LAZYMIND_CONNECTOR_CONFIG` 指向连接记录，`failOnStartupError: false`。
- 面板行 `lazymind-workflow-panel`：`connectorConfig` 与同一 CLI 路径，指向同一连接记录 `~/.lazymind/connections/deepseek-harness-*.json`。
- 这是官方推荐的「连接器一次性安装」形态；`cordis.patch.yml` 旁留有安装前备份 `.lazymind-backup`。

环境变量实测：`DSH_PROFILE=desktop`，profile 目录 `~/.dsh/profiles/desktop`。

## 四、官方集成架构（来自 integrations/dsh-workflow/README.md）

- LazyMind 定位为 AI Skill Runtime：把知识、方法论、工具、可编辑产物统一到工作区，跨会话复用。
- SDK 基线 DSH `0.1.6-alpha.1`；接受 Cordis `4.0.2` 与 `4.1.x`。DSH `0.2.2-rc.2` 移除 `agents.isOwnedBy`，适配器改用 `subagents.rootOf`，旧 host 仍走 registry ownership API。
- `../workflow-agent-core` 负责协议解析、绑定恢复、运行协调、投递与面板状态；本插件内置该库，安装仍是单一归档，不引入 MCP proxy 或额外服务。
- 连接：连接器写入 `connectorConfig`（连接记录绝对路径）与 `command`（已装 CLI）到用户层 override；MCP 通过 `LAZYMIND_CONNECTOR_CONFIG` 读同一记录。Node host 每 3 秒检查一次变更，凭证失效/配对撤销则停止控制；缺少登录凭证时插件保持 active 等待，重新登录即可恢复而无需重启 DSH。
- 取消运行：检查 Workflow 所有权后调 `SessionController.cancel({sessionId})`，无预期 turn ID，存在竞态窗口（属适配器属性，非对其他 Agent 框架的要求）。
- 外部步骤用 `workflow.artifact.publish` 逐个发布（每 slot 稳定递增 seq），全部确认后再 `workflow.step.complete`；发布不等于完成或跳过评审。

## 五、两处限制（实测）

1. `url_fetch` 被本机网络策略拦截：`url host resolves to a non-public address` —— 环境限制，非集成故障；走公网的 Wikipedia / 学术搜索应仍可用。
2. `model_chat` 返回缺少 `model_id` 的参数校验提示 —— LazyMind 侧当前无可用于外部调用的聊天模型；工作流中的评审、写作等模型步骤会因此卡住，是最优先补的一块。

## 六、维护与后续口径

- 基本无需再配连接；优先在 LazyMind 里配好至少一个模型，再按场景建知识库并导入文档（MCP 只读明确授权内容，需先在 LazyMind 建库）。
- 升级 LazyMind Desktop 或 DSH 后：完全退出 DSH → 在 LazyMind 用 **Reconnect** 重新应用选中连接器版本 → 重启 DSH。Reconnect 保留设置、配对与记录内显式 overrides。
- 不要手改 `cordis.patch.yml` 里的 `connectorConfig`；配错用 Reconnect 恢复。
- `LAZYMIND_DSH_PROFILE` 选 profile（默认 `web`）；Desktop 托管集成忽略继承的 endpoint/executable 覆盖，部署覆盖应写入连接记录的 `overrides`（如 `LAZYMIND_WEB_URL`）。
- 旧插件写的 `lazymind-workflow/open` 历史日志：DSH 停止状态下用 `lazymind internal agent deepseek-harness repair-log --file <session.jsonl.zstd>` 预览，再 `--apply --offline`；命令做逐字节备份且只补缺失的 `ignorable` 标记。

来源：`~/.dsh/profiles/desktop/cordis.patch.yml`；官方 README `https://github.com/LazyAGI/LazyMind/blob/main/integrations/dsh-workflow/README.md`；仓库 `https://github.com/LazyAGI/LazyMind`。
