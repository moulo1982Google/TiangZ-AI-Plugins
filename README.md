> 当前发布：插件 **0.3.5**（标签 `v0.3.5`），随包 MCP 为 Developer Core **0.16.6**；说明见 [RELEASE-0.3.5.md](RELEASE-0.3.5.md)。历史版本见 [RELEASE-0.3.4.md](RELEASE-0.3.4.md)、[RELEASE-0.3.3.md](RELEASE-0.3.3.md) 与 [RELEASE-v0.7.3.md](RELEASE-v0.7.3.md)，历史标签与制品保持原身份。

# TiangZ AI Plugins

TiangZ AI 插件当前发布版本为 **0.3.5**，保持独立版本序列；不表示各客户端官方 Marketplace 已上架。工程检查入口以所选 TiangZ checkout 的真实工具与依赖身份为准。

| 目录 | 内容 |
| --- | --- |
| `tiangz-game-backend/` | Codex / Claude Code 插件：技能、开发约束与随包的只读 MCP |
| `tiangz-game-backend-antigravity/` | Antigravity 插件：新游戏冷启动引导规则/技能、开发约束技能与随包的只读 MCP |
| `claude/tiangz-game-backend/` | 可单独安装的 Claude Skill |
| `tiangz-game-backend-cindy/` | Cindy 源码和 `tiangz-game-backend-0.3.5.cindy`；保留历史归档 |
| `.claude-plugin/marketplace.json` | Claude Code 本地市场 `tiangz-local` |
| `distribution-manifest.json` | 19 个生成文件的 SHA256 与插件/Core 版本（共 20 个分发产物） |

技能覆盖 TiangZ、DBProxy、Examples 的模块边界、协议、Timer、持久化、热更和验收证据。规则和设计建议不能替代当前检出的代码、生成锁及正式检查。

## Codex 与 Claude Code

两个客户端都需要 Node.js 20 以上。MCP 已随插件打包，不再要求全局安装 Developer Tools，也无需修改 Windows/macOS/Linux 命令名。

Codex 使用插件管理器添加本地 `tiangz-game-backend/`；团队或个人市场应指向这一完整目录。Codex 清单引用根 `.mcp.json`，由客户端将 `cwd: "."` 解析为安装目录，再启动 `node mcp/tiangz-design-mcp.cjs`。

Claude Code 在目标项目会话中添加本仓库的克隆路径并安装：

```text
/plugin marketplace add <TiangZ-AI-Plugins 克隆路径>
/plugin install tiangz-game-backend@tiangz-local
```

新会话中应识别 `tiangz-game-backend:tiangz-game-backend` 技能与 `tiangz_design` MCP。Claude 清单引用 `.mcp.claude.json`，覆盖同名服务，使用 `${CLAUDE_PLUGIN_ROOT}` 的实际安装路径。不要把这一变量直接复制到 Codex 的 MCP 参数。

只需要技能时，可将 `claude/tiangz-game-backend/` 复制到目标项目 `.claude/skills/tiangz-game-backend/`，该方式不安装 MCP。

MCP 来自 Developer Core **0.16.6**，提供 `list_design_rules`、`infer_system_archetype`、`recommend_system_design` 三个只读工具。29 项规则包含 Model 导出、协议合并后检查、无变化操作身份、领域装配与目标执行证据；既有请求/响应与工具能力不变。`mcp/build-info.json` 记录实际 bundle、构建锁及依赖许可证哈希，握手版本必须与该清单一致。分发时保留 `mcp/LICENSE`、`mcp/NOTICE` 与第三方 `NOTICES.txt`。

路径依据：[Codex MCP 加载器](https://github.com/openai/codex/blob/main/codex-rs/codex-mcp/src/plugin_config.rs)、[Claude 插件清单规范](https://code.claude.com/docs/en/plugins-reference)。以实际客户端验收结果确认支持范围。

## Antigravity

`tiangz-game-backend-antigravity/` 为 Antigravity App、CLI 与 IDE 打包了完整插件（版本 **0.3.5**，随包 MCP 来自 Developer Core **0.16.6**），包含以下组件：

- `skills/tiangz-new-game/`：新游戏后端冷启动引导技能。先检查工作区与工具链（`git`、`node >= 20`、`npm`、`cargo`/`rustc`），向用户确认克隆目录、新工程路径、模块 ID 与模式（纯 TypeScript 或 `--with-rust`）后，默认拉取 `TiangZ` 最新稳定 `v*` tag（`TiangZ-DBProxy` / `TiangZ-Examples` 仅按需克隆），并执行 `npm install`、`project:create` 与 `doctor` → `setup` → `host-build` → `build` → `smoke`。
- `rules/tiangz-game-backend-bootstrap.md`：`model_decision` 触发规则，用户提出开发后端游戏且未指定其他引擎时自动路由至 `tiangz-new-game`（未安装时）或 `tiangz-game-backend`（已有工程时）。
- `skills/tiangz-game-backend/`：由 `TiangZ` 主仓分发流水线同步的日常开发、架构与验收技能。
- `mcp_config.json` 与 `mcp/`：通过 `${PLUGIN_ROOT}/mcp/tiangz-design-mcp.cjs` 启动随包只读 MCP（插件内服务键为 `design`，在 Antigravity 中命名空间为 `tiangz-game-backend_design`）。
- `assets/logo.png` 与 `tiangz-game-backend-antigravity/README.md`：市场卡片图标与安装前说明文档。

本地校验与安装命令：

```bash
# 严格校验插件清单、技能、规则、MCP 与图标
agy plugin validate --strict ./tiangz-game-backend-antigravity

# 从本地目录安装试用（或推送到 GitHub 后使用子目录 URL 安装）
agy plugin install ./tiangz-game-backend-antigravity
agy plugin install https://github.com/moulo1982Google/TiangZ-AI-Plugins/tree/main/tiangz-game-backend-antigravity
```

> 若此前手工安装过独立的 `tiangz-game-backend` 技能（如 `~/.gemini/config/skills/tiangz-game-backend/`）或手动配置了 `tiangz_design` MCP，本地试装插件前建议先移除或停用散装副本，以免重复加载。

已按官方规范备妥打包结构，将改动合并推送至公开 `main` 分支后，即可通过 [Antigravity Marketplace 合作伙伴提交通道](https://forms.gle/2EX5RFYPoJe1UgxR9) 提交上架审核。

## Cindy

安装 `tiangz-game-backend-cindy/tiangz-game-backend-0.3.5.cindy`。首次使用可选择客户端的本地模式；登录页尚无数据所有者时不能启动插件沙箱。

插件包含四个只读工具、六类设计建议。环境工具明确返回“未探测”，不会把旧版本号当成当前工作区版本，也不执行编译、安装、数据库操作或服务启动。

## 实际验收

2026-12-10 的 0.3.5 发布验收：在 `0.3.4`（Developer Core `0.16.6`）基础上合入 Antigravity 冷启动引导规则/技能、Marketplace 清单字段与 `design` 服务键修复；`TiangZ` 主仓 `npm run test:ai-assistants` 与 `distribute.py --check`（19 个生成文件 + 清单共 20 个产物）通过；随包 MCP stdio 实测握手 `tiangz-design` `0.16.6`，三工具均标 `readOnlyHint: true`，`list_design_rules` 返回 29 项规则；`agy plugin validate --strict ./tiangz-game-backend-antigravity` 零错误零警告通过。本轮未写入本机全局插件目录，未重验 Codex/Claude/Cindy 客户端界面，尚未提交 Antigravity Marketplace 审核。

2026-10-13 的 0.3.3 候选验收：正式分发及 `--check` 通过；13 个产物中 12 个文件的 SHA256、Cindy 归档 CRC、两份技能格式与维护源字节核对通过。版本/包身份、bundle hash、归档字节及缺 manifest hash 五项临时副本反例均明确失败，输入字节未改。提取包启动的真实 MCP 握手为 0.16.3，三工具保持只读，返回 29 项规则及包含新增持久化约束的 Quest 建议。

Codex CLI 0.162.0-alpha.17.2 的两个独立临时会话实际调用了随包 MCP。第一会话的文件读取被客户端策略拒绝，保留失败事实；第二会话在相同策略下接收实际技能/reference 原文及主会话真实 Model 检查 JSON，独立评审确认九项场景核心判断符合规则。证据清单仍有生命周期、仍未知、真实 DB、不同键并发及逐帧核对缺项；A07 完整行为验收仅部分关闭。此结果仅覆盖提供证据后的语义判断：模型后端身份未知，不能证明独立读取工程、执行检查、所有模型稳定改善或 Marketplace 安装生效。Claude/Cindy 客户端安装与 UI 本轮未重验，生产配置未改。

2026-09-27 使用隔离配置验证（对象是 0.3.0-rc.1 与 MCP 0.16.1-rc.2；0.3.0/0.3.1 只换版本号与 MCP 构建身份，0.3.2 只补充技能文字，客户端验收未重做）：

- Codex CLI 0.158.0-alpha.2 安装并加载候选技能；客户端真实 MCP 调用返回设计规则和 Quest 建议。
- Claude Code 2.1.275 校验清单，通过新控制会话发现技能；MCP 连接成功，服务报告 0.16.1-rc.2，三工具均标为只读。
- Cindy 0.1.93 对实际归档 inspect/install/reload 成功，客户端沙箱状态为 running；安装文件与归档哈希另行核对。
- 实际归档的 12 个文件哈希、技能校验、四个 Cindy 工具与六类建议通过。Cindy 工具行为是归档测试结果；未冒充通过客户端模型对话或 Forge 发布审核。上述客户端验收均未发起模型推理。

原始客户端日志、版本、包身份及失败原因在联合宿主的 `temp/v0.7-ai-client-acceptance/` 与 `temp/v0.7-ai-rc1-artifact-identity.json`。原 `.cmd` 全局依赖和硬编码 0.13.0 握手已修复；保留最初反例，不以成功重跑替换失败事实。生产用户配置未安装或更新本候选。

## 更新与复现

技能/Cindy 的维护源在 TiangZ `tools/ai-assistants/`；MCP 的维护源在 Developer Tools。客户端清单及 MCP 启动配置在本仓库维护。不可手改生成技能或 bundle。

在选定的 TiangZ 检出中运行：

```text
node tools/ai-assistants/build.mjs
node tools/ai-assistants/check.mjs
node tools/ai-assistants/build.mjs --check
python tools/ai-assistants/distribute.py --repository <本分发仓库>
python tools/ai-assistants/distribute.py --repository <本分发仓库> --check
```

分发默认使用该宿主正式安装的 Developer Core，并在复制前核对版本和哈希；联合开发可显式传 `--developer-tools <构建后的 Developer Tools>`。脚本不会全局安装插件。Cindy、Codex、Claude 与 Antigravity 四份插件清单版本必须一致。旧归档保留作历史证据，安装时选择这里注明的候选文件；不要将测试 profile、凭据或运行日志复制进分发包。
