# TiangZ Game Backend (Antigravity Plugin)

Antigravity-native plugin bundle for TiangZ, TiangZ-DBProxy, and TiangZ-Examples backend development.

## Contents

- `plugin.json`: Antigravity plugin manifest (`name`: `tiangz-game-backend`).
- `mcp_config.json`: Launches the bundled read-only `tiangz_design` MCP server via `${PLUGIN_ROOT}/mcp/tiangz-design-mcp.cjs` (Node.js 20+ required).
- `skills/tiangz-game-backend/`: Portable development skill and bundled `references/development-contract.md`.
- `mcp/`: Bundled `@tiangz/developer-tools-core` MCP server, build metadata, and license notices.

## Local Installation

Copy (or junction/symlink) this directory to `~/.gemini/config/plugins/tiangz-game-backend` (on Windows: `%USERPROFILE%\.gemini\config\plugins\tiangz-game-backend`), then reload or manage it in Antigravity Customizations.
