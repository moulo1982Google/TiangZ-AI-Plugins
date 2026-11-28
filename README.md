> 当前候选：插件 **0.3.4**，随包 MCP 为 Developer Core **0.16.6**，新增 Antigravity 原生插件目录 `tiangz-game-backend-antigravity/`；说明见 [RELEASE-0.3.4.md](RELEASE-0.3.4.md)。历史 0.3.3 见 [RELEASE-0.3.3.md](RELEASE-0.3.3.md)，0.3.2 见 [RELEASE-v0.7.3.md](RELEASE-v0.7.3.md)，历史标签与制品保持原身份。

# TiangZ AI Plugins

TiangZ AI 插件当前候选版本为 **0.3.4**，保持独立版本序列；不表示客户端 Marketplace 上架。工程检查入口以所选 TiangZ checkout 的真实工具与依赖身份为准。

| 目录 | 内容 |
| --- | --- |
| `tiangz-game-backend/` | Codex / Claude Code 插件：技能、开发约束与随包的只读 MCP |
| `tiangz-game-backend-antigravity/` | Antigravity 插件：清单、`mcp_config.json`、技能、开发约束与随包的只读 MCP |
| `claude/tiangz-game-backend/` | 可单独安装的 Claude Skill |
| `tiangz-game-backend-cindy/` | Cindy 源码和 `tiangz-game-backend-0.3.4.cindy`；保留历史归档 |
| `.claude-plugin/marketplace.json` | Claude Code 本地市场 `tiangz-local` |
| `distribution-manifest.json` | 19 个生成文件的 SHA256 与插件/Core 版本 |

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

MCP 来自 Developer Core **0.16.6**，提供 `list_design_rules`、`infer_system_archetype`、`recommend_system_design` 三个只读工具。`mcp/build-info.json` 记录实际 bundle、构建锁及依赖许可证哈希，握手版本必须与该清单一致。分发时保留 `mcp/LICENSE`、`mcp/NOTICE` 与第三方 `NOTICES.txt`。

路径依据：[Codex MCP 加载器](https://github.com/openai/codex/blob/main/codex-rs/codex-mcp/src/plugin_config.rs)、[Claude 插件清单规范](https://code.claude.com/docs/en/plugins-reference)。以实际客户端验收结果确认支持范围。

## Antigravity

需要 Node.js 20 以上。将 `tiangz-game-backend-antigravity/` 复制或链接到 Antigravity 全局插件目录 `~/.gemini/config/plugins/tiangz-game-backend/`（Windows 为 `%USERPROFILE%\.gemini\config\plugins\tiangz-game-backend\`）。

目录包含原生 `plugin.json`、`mcp_config.json`（通过 `${PLUGIN_ROOT}/mcp/tiangz-design-mcp.cjs` 启动 `tiangz_design` 只读 MCP 服务）与 `skills/tiangz-game-backend/`。安装后可在 Antigravity Customizations 页面中管理启用/禁用。

## Cindy

安装 `tiangz-game-backend-cindy/tiangz-game-backend-0.3.4.cindy`。首次使用可选择客户端的本地模式；登录页尚无数据所有者时不能启动插件沙箱。

插件包含四个只读工具、六类设计建议。环境工具明确返回“未探测”，不会把旧版本号当成当前工作区版本，也不执行编译、安装、数据库操作或服务启动。

## 实际验收

**0.3.4** 候选本地制品验收（`TiangZ` `main` / `0.7.9`）：

- `npm run test:ai-assistants`（`build.mjs`、`check.mjs`、`build.mjs --check`、`check.test.mjs`）全部通过，覆盖 Codex / Claude / Antigravity 三份技能目录与 Cindy 四工具六类建议检查。
- `python tools/ai-assistants/distribute.py --repository <TiangZ-AI-Plugins>` 与 `--check` 通过：20 个分发产物（19 个受清单记录文件的 SHA256 + `distribution-manifest.json`）复核零差异。
- 实测提取包中的 `mcp/tiangz-design-mcp.cjs`：`initialize` 握手返回 `tiangz-design` `0.16.6`，`tools/list` 返回 `list_design_rules`、`infer_system_archetype`、`recommend_system_design` 三个只读工具（`readOnlyHint: true`）。

历史 **0.3.3** 候选验收（2026-10-13）：正式分发及 `--check`、五项临时副本反例、提取包 MCP 0.16.3 握手及 Codex 临时会话九项语义评审通过；详见 [RELEASE-0.3.3.md](RELEASE-0.3.3.md)。历史 0.3.0-rc.1 隔离客户端验收（2026-09-27）日志与记录保留原样。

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

分发默认使用该宿主正式安装的 Developer Core，并在复制前核对版本和哈希；联合开发可显式传 `--developer-tools <构建后的 Developer Tools>`。脚本不会全局安装插件。Cindy、Codex、Claude、Antigravity 四份插件清单版本必须一致。旧归档保留作历史证据，安装时选择这里注明的候选文件；不要将测试 profile、凭据或运行日志复制进分发包。
