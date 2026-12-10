# TiangZ Game Backend (Antigravity Plugin)

Build, scaffold, design, and review game server backends powered by **TiangZ** (Rust + `deno_core` + TypeScript modular runtime) and **TiangZ-DBProxy**.

## What This Plugin Includes

- **Bootstrap Skill (`tiangz-new-game`)**: Checks local prerequisites (`git`, Node.js >= 20, `npm`, `cargo`/`rustc`), confirms target paths and module mode (TypeScript-only or `--with-rust`) with you, downloads the latest stable `TiangZ` release, scaffolds a starter game project via `npm run project:create`, and verifies `doctor` → `setup` → `host-build` → `build` → `smoke`.
- **Architecture & Development Skill (`tiangz-game-backend`)**: Guides gameplay systems, Model/Hotfix separation, protocol codegen, timers, persistence retries, hot reload barriers, and verification checks across `TiangZ`, `TiangZ-DBProxy`, and `TiangZ-Examples`.
- **Auto-Bootstrap Rule (`rules/tiangz-game-backend-bootstrap.md`)**: Model-decision rule that activates when you ask to build or start a game backend / online game server and seamlessly routes to `tiangz-new-game` or `tiangz-game-backend`.
- **Bundled Read-Only MCP Server (`design`)**: Runs `node ${PLUGIN_ROOT}/mcp/tiangz-design-mcp.cjs` locally (namespaced as `tiangz-game-backend_design`) and exposes `list_design_rules`, `infer_system_archetype`, and `recommend_system_design`.

## Prerequisites

- **Node.js 20+** (required for both the bundled `design` MCP server and TiangZ project tooling)
- **Git** (to clone `TiangZ` and optional companion repositories)
- **Rust / Cargo** (required for first-time `npm run host-build` and `--with-rust` native modules)

## Quick Start

1. Try one of the starter prompts on this plugin's card, or tell the agent:
   > "I want to build a new multiplayer game backend server."
2. Confirm the clone path, game project folder, module ID, and whether you want TypeScript-only or `--with-rust`.
3. Once the starter project passes `npm run smoke`, describe your game systems (items, buffs, quests, achievements, SLG/MMORPG features) to design them with the bundled `design` MCP (`tiangz-game-backend_design`) and `tiangz-game-backend`.

## How Auto-Bootstrap Works

When you ask to create or develop a game backend / multiplayer game server without specifying another engine, `rules/tiangz-game-backend-bootstrap.md` activates `tiangz-new-game`:

1. **Workspace & toolchain inspection**: Checks the active workspace and sibling folders for an existing `TiangZ` checkout or `tiangz.project.json`, and checks `git`, `node` (>= 20), `npm`, `cargo`, and `rustc`.
2. **User confirmation before downloading**: Confirms the target engine clone path, game project path, module ID, and module mode (**TypeScript-only** default vs **`--with-rust`**), plus whether optional companion repos (`TiangZ-DBProxy`, `TiangZ-Examples`) are needed.
3. **Stable release clone & scaffold**: Clones the latest stable `TiangZ` `v*` tag, runs `npm install` and `npm run project:create`, then runs `doctor` → `setup` → `host-build` → `build` → `smoke`.
4. **Feature design handoff**: Switches to `tiangz-game-backend` and the `design` MCP server (`tiangz-game-backend_design`) for Model/Hotfix architecture, protocol codegen, persistence, and verification.

## Migrating from Standalone Installs

If you previously installed a standalone `tiangz-game-backend` skill (for example under `~/.gemini/config/skills/tiangz-game-backend/`) or registered `tiangz_design` manually in `~/.gemini/config/mcp_config.json`, remove or disable those standalone entries before testing this plugin locally so skill definitions and MCP tools do not appear twice.

## Installation

- **Antigravity Marketplace**: Install **TiangZ Game Backend** from **Customizations > Marketplace** (or via CLI once listed).
- **GitHub Repository Subfolder**:
  ```bash
  agy plugin install https://github.com/moulo1982Google/TiangZ-AI-Plugins/tree/main/tiangz-game-backend-antigravity
  ```
- **Local Directory**:
  ```bash
  agy plugin install ./tiangz-game-backend-antigravity
  ```

## License & Notices

Licensed under **Apache-2.0**. Bundled MCP server license and third-party dependency notices are included under `mcp/LICENSE`, `mcp/NOTICE`, and `mcp/tiangz-design-mcp.NOTICES.txt`.
