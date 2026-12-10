---
name: tiangz-new-game
description: "Bootstrap a new game backend project with TiangZ when the user wants to develop an online game server (MMORPG, SLG, room, or multiplayer backend) and does not yet have TiangZ downloaded or initialized locally."
---

# TiangZ New Game Backend Bootstrap

Use this skill when the user wants to build a game backend or online game server and needs `TiangZ` downloaded and initialized into a runnable starter project.

## Step 1: Inspect local workspace and prerequisites (read-only)

1. Check the current workspace and its parent/sibling directories for:
   - An existing `TiangZ` engine checkout (`package.json`, `Cargo.toml`, and `tools/game_project.mjs`).
   - An existing TiangZ game project (`tiangz.project.json`).
   - If both are already present and the user wants to work inside that project, switch directly to the `tiangz-game-backend` skill instead of cloning again.
2. Verify required toolchain commands in the shell:
   - `git --version`
   - `node --version` (Node.js 20 or newer is required)
   - `npm --version`
   - `cargo --version` and `rustc --version` (required for first-time `host-build` and optional `--with-rust` native modules)
3. If any required tool is missing or below the minimum version, report the exact check output and guide the user to install or upgrade it before proceeding.

## Step 2: Confirm target paths and options with the user

Before cloning any repository or creating project files, confirm these choices with the user:

1. **Engine clone path**: Default to `<workspace-or-parent>/TiangZ`. Refuse to overwrite an existing non-TiangZ directory.
2. **Game project path & module ID**: For example `../MyGame` (relative to the `TiangZ` checkout) and `--id org.example.game`, plus optional `--port` (default `19001`) and `--health-port` (default `19002`).
3. **Module mode**:
   - **TypeScript-only** (default): Business logic in TypeScript Model/Hotfix; supports `npm run dev` live hot reload.
   - **TypeScript + Rust extension** (`--with-rust`): Adds an independent Rust crate and `.native` bridge for CPU-heavy logic; requires full rebuild and restart on Rust changes.
4. **Optional companion repositories** (do **not** clone by default):
   - `TiangZ-DBProxy` (`https://github.com/moulo1982Google/TiangZ-DBProxy.git`): Clone only if the user wants to set up the persistence service locally.
   - `TiangZ-Examples` (`https://github.com/moulo1982Google/TiangZ-Examples.git`): Clone only if the user wants full MMORPG or SLG reference modules and client demos.

## Step 3: Download the latest stable TiangZ release

1. Query the latest stable `v*` tag from GitHub (filtering out pre-release suffixes such as `-rc`, `-alpha`, `-beta`):
   ```bash
   git ls-remote --tags --refs --sort=-v:refname https://github.com/moulo1982Google/TiangZ.git "v*"
   ```
   Pick the first stable `vX.Y.Z` tag (fall back to `main` if no matching tag is returned).
2. Clone `TiangZ` at that tag into the confirmed engine directory:
   ```bash
   git clone --branch <latest-tag> https://github.com/moulo1982Google/TiangZ.git <tiangz-dir>
   ```
3. Only if the user explicitly opted into `TiangZ-DBProxy` or `TiangZ-Examples`, resolve their latest stable `v*` tags and clone them into sibling directories next to `<tiangz-dir>`.

## Step 4: Install dependencies and scaffold the game project

Run inside `<tiangz-dir>`:

```bash
npm install
npm run project:create -- --path <game-dir> --id <module-id>
```

- Append `--with-rust` if the user chose the TypeScript + Rust extension mode.
- Append `--port <game-port> --health-port <health-port>` if custom ports were requested.
- `project:create` refuses to overwrite an existing directory and generates a starter counter RPC module, protocol lock, and TypeScript SDK without modifying the engine's own protocols.

## Step 5: Verify environment, build host, and smoke-test

Run inside `<game-dir>`:

```bash
npm run doctor
npm run setup
npm run host-build
npm run build
npm run smoke
```

- `npm run doctor` performs a read-only prerequisite check; an initial warning about a missing host binary is resolved by `npm run host-build`.
- `npm run host-build` compiles the Rust host binary on first setup (this can take several minutes) and can be skipped on later pure-TypeScript builds when the engine and native code have not changed.
- `npm run smoke` launches an isolated server process, exercises real counter RPC requests (`count=1`, `count=2`), and shuts down cleanly.

## Step 6: Transition to feature design and module development

Once `npm run smoke` passes:

1. Read `<tiangz-dir>/AGENTS.md` and `<game-dir>/README.md` to confirm repository rules and entry points (`tiangz.module.json`, `src/model/`, `src/hotfix/`, `proto/`).
2. Follow the `tiangz-game-backend` skill for ongoing architecture, Model/Hotfix separation, protocol generation, persistence, and validation workflows.
3. Use the bundled `design` MCP server tools (namespaced as `tiangz-game-backend_design` in Antigravity: `infer_system_archetype`, `recommend_system_design`, `list_design_rules`) when designing new gameplay systems.
