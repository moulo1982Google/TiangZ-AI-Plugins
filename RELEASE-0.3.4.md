# TiangZ AI Plugins 0.3.4

本版新增 Antigravity 原生插件分发目录 `tiangz-game-backend-antigravity/`，并同步升级随包 MCP 至 Developer Core `0.16.6`；四端插件清单（Codex、Claude Code、Cindy、Antigravity）统一为 `0.3.4`。

## 主要变更

- **新增 Antigravity 插件目录**：`tiangz-game-backend-antigravity/`
  - `plugin.json`：声明 `name: "tiangz-game-backend"`、`displayName`、`version: "0.3.4"`、`logo: "assets/icon.png"` 及 `suggestedPrompts`。
  - `mcp_config.json`：通过 `${PLUGIN_ROOT}/mcp/tiangz-design-mcp.cjs` 启动 `tiangz_design` 只读 MCP 服务。
  - `skills/tiangz-game-backend/`：与上游 `TiangZ/tools/ai-assistants/` 同步的可移植技能与 `references/development-contract.md`。
  - `mcp/`：随包 `@tiangz/developer-tools-core` `0.16.6` bundle、`build-info.json` 与许可证声明文件。
- **上游维护源同步**：`TiangZ/tools/ai-assistants/`（`build.mjs`、`check.mjs`、`distribute.py`、`cindy/ghost.json`）已同步支持 Antigravity 技能构建、检查与校验分发。
- **随包 MCP 升级**：`@tiangz/developer-tools-core` `0.16.3` → `0.16.6`。

## 验收记录

- `TiangZ` 主仓 `npm run test:ai-assistants`（`build.mjs`、`check.mjs`、`build.mjs --check`、`check.test.mjs`）通过。
- `python tools/ai-assistants/distribute.py --repository <TiangZ-AI-Plugins>` 与 `--check` 通过：20 个分发产物（19 个受清单记录文件的 SHA256 + `distribution-manifest.json`）复核零差异。
- Cindy `0.3.4` 归档 SHA256：`87c947217bcc938f0b69b27c83ad28ba75bdec7c0d987f8141e0605916930bdc`。
- MCP `0.16.6` bundle SHA256：`78d8be4282f777bc8745feec4bb5e438180b42b0bb5342c0103b6c5b4a7fbf7d`。
- 实测 `tiangz-game-backend-antigravity/mcp/tiangz-design-mcp.cjs` MCP `initialize` 握手返回 `tiangz-design` `0.16.6`，`tools/list` 返回 `list_design_rules`、`infer_system_archetype`、`recommend_system_design` 三个只读工具（`readOnlyHint: true`）。

安装与维护说明见 [README.md](README.md)。历史归档与标签保持原样不覆盖。
