# TiangZ AI Plugins 0.3.4 候选

本候选基于 TiangZ `v0.7.15`（`tools/ai-assistants/`），将随包 MCP 升级至 Developer Core `0.16.6`，并新增完整的 Antigravity 插件目录 `tiangz-game-backend-antigravity/`，同时保持 Codex、Claude Code 与 Cindy 四端清单版本一致。不表示各客户端 Marketplace 已上架或已改变宿主框架标签。

## Antigravity 插件新增内容

`tiangz-game-backend-antigravity/` 包含以下组件：

- `plugin.json`：插件清单（`name: tiangz-game-backend`、`displayName: TiangZ Game Backend`、`version: 0.3.4`、`logo: assets/logo.png` 及 3 条开箱引导 `suggestedPrompts`）。
- `rules/tiangz-game-backend-bootstrap.md`：`model_decision` 触发规则；当用户想开发后端游戏或联机游戏服务器且未指定其他引擎时激活，按本地是否已有 `TiangZ` / `tiangz.project.json` 自动分流至冷启动或常规开发流程。
- `skills/tiangz-new-game/SKILL.md`：冷启动引导技能；先只读探测环境与 `git`/`node >= 20`/`npm`/`cargo`/`rustc`，向用户确认克隆路径、工程目录、模块 ID、纯 TS 或 `--with-rust` 模式（默认仅拉取 `TiangZ` 最新稳定 `v*` tag，按需再选 `TiangZ-DBProxy` / `TiangZ-Examples`），随后执行 `npm install`、`project:create` 与 `doctor` → `setup` → `host-build` → `build` → `smoke`。
- `skills/tiangz-game-backend/`：由 `distribute.py` 从 `TiangZ` 主仓同步的领域开发与验收技能。
- `mcp_config.json` 与 `mcp/`：通过 `${PLUGIN_ROOT}/mcp/tiangz-design-mcp.cjs` 启动随包只读 MCP（插件内服务键为 `design`，在 Antigravity 中命名空间为 `tiangz-game-backend_design`，满足工具名 64 字符上限要求）。
- `README.md` 与 `assets/logo.png`（128×128）：市场详情页展示文档与本地图标资源。

## 验收记录

- `node tools/ai-assistants/build.mjs --check`、`node tools/ai-assistants/check.mjs` 与 `python tools/ai-assistants/distribute.py --repository <TiangZ-AI-Plugins> --check` 通过；`distribution-manifest.json` 记录的 19 个生成文件与清单本身共 20 个产物一致，无漂移。
- Cindy 0.3.4 归档 SHA256：`87c947217bcc938f0b69b27c83ad28ba75bdec7c0d987f8141e0605916930bdc`。
- MCP bundle SHA256（Developer Core `0.16.6`）：`78d8be4282f777bc8745feec4bb5e438180b42b0bb5342c0103b6c5b4a7fbf7d`。
- 随包 MCP stdio JSON-RPC 实测：握手 `serverInfo` 为 `tiangz-design` `0.16.6`，列出 `list_design_rules`、`infer_system_archetype`、`recommend_system_design` 三个工具（`readOnlyHint: true`），`list_design_rules` 返回 29 项规则，`recommend_system_design`（`quest`）正常输出设计建议。
- `agy plugin validate --strict ./tiangz-game-backend-antigravity` 通过：`skills 2 · agents 0 · rules 1 · hooks 0 · mcpServers 1 · sidecars 0`，0 错误、0 警告。
- 本轮未执行事项：未自动写入用户全局插件目录（避免与既有散装技能/MCP 冲突）、未重验 Codex/Claude/Cindy 实机客户端界面安装，且尚未向 Antigravity Marketplace 提交审核。

更新与复现入口见 [README.md](README.md)。
