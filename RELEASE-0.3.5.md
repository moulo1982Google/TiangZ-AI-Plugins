# TiangZ AI Plugins 0.3.5

本版在 `0.3.4`（Developer Core `0.16.6`）基础上补全了 Antigravity 插件的冷启动引导流程、Marketplace 清单字段与严格校验修复，四端清单（Codex、Claude Code、Cindy、Antigravity）统一为 `0.3.5`；历史 `v0.3.4` 发布归档与标签保持原样不覆盖。

## 主要变更

- **Antigravity 冷启动引导与自动拉取 TiangZ 流程**：
  - 新增 `rules/tiangz-game-backend-bootstrap.md`（`trigger: model_decision`）：当用户提出开发后端游戏或联机游戏服务器且未指定其他引擎时自动激活，按本地是否已存在 `TiangZ` 或 `tiangz.project.json` 自动分流至冷启动或常规开发流程。
  - 新增 `skills/tiangz-new-game/SKILL.md`：只读核验工具链（`git`、`node >= 20`、`npm`、`cargo`/`rustc`），向用户确认克隆路径、新工程目录、模块 ID 与模式（纯 TypeScript 或 `--with-rust`、是否按需附带 `TiangZ-DBProxy` / `TiangZ-Examples`）后，默认拉取 `TiangZ` 最新稳定 `v*` tag，并执行 `npm install`、`project:create` 与 `doctor` → `setup` → `host-build` → `build` → `smoke`。
- **严格校验与 Marketplace 元数据补全**：
  - 将 `tiangz-game-backend-antigravity/mcp_config.json` 服务键由 `tiangz_design` 精简为 `design`（Antigravity 内命名空间为 `tiangz-game-backend_design`），使全部 MCP 工具名控制在 64 字符上限内，`agy plugin validate --strict` 零警告通过。
  - 完善 `tiangz-game-backend-antigravity/plugin.json`（`$schema`、`homepage`、`license`、`keywords`、`author.url`、`logo: "assets/logo.png"`），移除重复的 `assets/icon.png`，并扩充 `tiangz-game-backend-antigravity/README.md`。
- **随包能力保持一致**：随包 MCP 仍为 `@tiangz/developer-tools-core` `0.16.6`，提供 `list_design_rules`（29 项规则）、`infer_system_archetype` 与 `recommend_system_design` 三个只读工具；`skills/tiangz-game-backend/` 与 `TiangZ` 主仓 `tools/ai-assistants/` 同步。

## 验收记录

- `TiangZ` 主仓 `npm run test:ai-assistants`（`build.mjs`、`check.mjs`、`build.mjs --check`、`check.test.mjs`）通过。
- `python tools/ai-assistants/distribute.py --repository <TiangZ-AI-Plugins>` 与 `--check` 通过：20 个分发产物（19 个受清单记录文件的 SHA256 + `distribution-manifest.json`）复核零差异。
- Cindy `0.3.5` 归档 SHA256：`12ffc07063bd614c8933ff1bc88ba2fbce0d04c46fe6cdc13f4147b09babd6ae`。
- MCP `0.16.6` bundle SHA256：`78d8be4282f777bc8745feec4bb5e438180b42b0bb5342c0103b6c5b4a7fbf7d`。
- 随包 MCP stdio JSON-RPC 实测：握手 `serverInfo` 为 `tiangz-design` `0.16.6`，三工具均标 `readOnlyHint: true`，`list_design_rules` 返回 29 项规则，`recommend_system_design`（`quest`）正常返回设计建议。
- `agy plugin validate --strict ./tiangz-game-backend-antigravity` 通过：`skills 2 · agents 0 · rules 1 · hooks 0 · mcpServers 1 · sidecars 0`，0 错误、0 警告。
- 本轮未执行事项：未自动写入用户全局插件目录、未重验 Codex/Claude/Cindy 实机客户端界面安装，且尚未向 Antigravity Marketplace 提交审核。

安装与维护说明见 [README.md](README.md)。
