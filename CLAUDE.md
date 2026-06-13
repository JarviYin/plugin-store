# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Plugin Store — OKX's marketplace for AI-agent plugins ("Skills"), focused on (but not limited to) on-chain DeFi. It has two faces:

1. **A CLI** (`cli/`) that discovers, installs, updates, and uninstalls plugins across Claude Code, Cursor, and OpenClaw — and scaffolds/lints/imports new plugin submissions.
2. **A marketplace repo** — the `skills/` directory holds ~28 published plugins, and `registry.json` + `.claude-plugin/marketplace.json` are the machine-readable indexes the CLI and Claude's `npx skills` flow read from.

Most users never install the CLI; they install a plugin via `npx skills add okx/plugin-store --skill <name>`. The CLI is primarily for plugin authors and power users.

## Repository Layout (monorepo)

```
cli/                  # The plugin-store Rust CLI (the main binary)
official/core/        # Shared Rust library (onchainos CLI wrapper) used by official plugins
skills/               # ~28 published plugins, one directory each (aave-v3, hyperliquid, polymarket, ...)
stats/                # Vercel serverless functions (Node.js) for install-count telemetry
docs/                 # FOR-DEVELOPERS.md — the authoritative plugin authoring & submission guide
.github/              # CI pipeline: 4-phase plugin review, release, registry regen, AI/security review
registry.json         # Generated index of all plugins (consumed by the CLI)
.claude-plugin/marketplace.json  # Claude marketplace index of official plugins
```

When a change spans the CLI and a plugin, treat them as separate concerns — the CLI is general infrastructure; each `skills/<name>/` is an independently versioned, independently reviewed unit.

## Build & Test (CLI)

```bash
cd cli
cargo build                          # Debug build
cargo build --release                # Release build
cargo test                           # Run all tests
cargo test <test_name>               # Run a single test
cargo test --test integration_test   # Run only one integration test file
```

Integration tests live in `cli/tests/` (`agent_test`, `installer_test`, `integration_test`, `registry_test`, `state_test`, `utils_test`). The crate is split into a library (`cli/src/lib.rs`, crate name `plugin_store`) and a thin binary (`cli/src/main.rs`); command handlers import from the library.

## CLI Architecture

### Data Flow

Registry (`registry.json` on GitHub) → Cache (`~/.plugin-store/cache/`) → Plugin selection → Agent detection → Component installation (skill / mcp / binary / python / npm) → State tracking (`~/.plugin-store/installed.json`)

### Plugin Model

Each plugin (`registry::models::Plugin`) declares up to **five** optional components (`registry::models::Components`):
- **skill** — a `SKILL.md` (+ sibling files) downloaded from a GitHub repo into the agent's skill directory
- **mcp** — an MCP server config (npm/pip/binary) injected into the agent's settings JSON
- **binary** — a platform-specific binary downloaded from GitHub releases, with optional checksum verification and `release_tag` pinning
- **python** — a pip-installed package built from a pinned `source_repo` + `source_commit`
- **npm** — an npm/bun package built from a pinned `source_repo` + `source_commit`

### Agent Adapter Pattern

`agent::AgentAdapter` defines how plugins integrate with each agent. Adapters live in `agent::{claude_code, cursor, openclaw}` and implement detection, skill-directory resolution, and MCP config read/write for that agent's config format. `AgentKind` (ids: `claude-code`, `cursor`, `openclaw`) is the enum; `detect_agents()` probes all adapters and returns those available.

### State Tracking

`state::InstalledState` persists to `~/.plugin-store/installed.json`. Each installed plugin records which agents it was installed to, with per-agent paths (skill_path, mcp_key, binary_path) for clean uninstall.

### CLI Dispatch

`main.rs` uses clap derive to parse commands → dispatches to `commands::<name>::execute()`. Each handler orchestrates registry fetching, user interaction (via `dialoguer`/`ratatui`), and installer calls.
- `install` supports `--skill-only`, `--mcp-only`, `--agent`, and `-y/--yes` (skips the community-plugin confirmation; required in non-interactive contexts).
- Community plugins (`type == "community"`) trigger a confirmation prompt before install.

### Skill Auto-Discovery

When `SkillComponent.path` is absent, `installer::skill` fetches the GitHub repo tree and auto-discovers:
- **Skills** — any `SKILL.md` (root or subdirectory); each subdirectory becomes a named skill with all sibling files installed alongside it.
- **MCP servers** — any `*.mcp.json` following the Vercel plugin convention (`{ "mcpServers": { "<name>": { "command", "args", "env" } } }`).

`SkillComponent.commit` pins community plugins to a SHA so approved content can't silently change.

### Self-Update

`plugin-store self-update` downloads the latest release binary from `okx/plugin-store`, resolves the platform target via `utils::platform::current_target()`, and does an atomic rename-based replacement of the running executable with rollback on failure.

### Telemetry (`stats.rs`)

On a successful install the CLI fire-and-forget reports to two endpoints: the configurable Vercel stats API (`{stats_url}/install`) and the OKX download-report API. A stable device token is derived from a machine fingerprint + an HMAC signature (the secret is XOR-obfuscated in the binary). `stats::fetch()` pulls per-plugin download counts for display in `list`.

## Plugin Submission & Review (Authoring)

`docs/FOR-DEVELOPERS.md` is the authoritative guide — read it before changing submission/lint logic or plugin scaffolding. Key facts:

### Plugin directory contract (`skills/<name>/`)

Required files: `plugin.yaml` (manifest), `.claude-plugin/plugin.json` (Claude registration), `SKILL.md` (agent entry point), `SUMMARY.md` (English user summary). Plus `LICENSE` (recommended) and optional `src/`, `scripts/`, `assets/`, `references/`, `README.md`. `name`, `description`, and `version` must match across `plugin.yaml`, `plugin.json`, and `SKILL.md`.

### `plugin.yaml` manifest

Parsed by `submission::plugin_yaml::PluginYaml`. Notable fields: `schema_version` (always `1`), `name` (lowercase `[a-z0-9-]`, 2–40 chars, no consecutive hyphens; `okx-` prefix reserved), `category` (one of `VALID_CATEGORIES`), `license` (SPDX, `VALID_LICENSES`), `components` (skill/skills/binary), `build` (CI compilation config), and `api_calls` (declared external domains).

### Three submission modes

- **Mode A — Direct**: everything (incl. source for binary plugins) lives in `skills/<name>/`; CI compiles from there.
- **Mode B — External repo**: `plugin.yaml` points to the author's repo via `source_repo` + a full 40-char `source_commit` SHA; CI clones at that SHA to build.
- **Mode C — Marketplace import**: `plugin-store import owner/repo` auto-generates the submission from a Claude marketplace-compatible repo.

Binary build languages (`VALID_BUILD_LANGS`): `rust`, `go`, `typescript`, `node`, `python`. Pre-compiled binaries are forbidden (`FORBIDDEN_BINARY_EXTENSIONS`) — authors submit source, CI compiles.

### CLI commands for authors

```bash
plugin-store init <name>          # Scaffold a new submission (submission::init)
plugin-store lint <path>          # Validate a submission locally (submission::lint, returns E-coded diagnostics)
plugin-store import <owner/repo>  # Import a marketplace repo as a submission (Mode C)
```

### CI Pipeline (`.github/workflows/`)

A 4-phase pipeline gates every plugin PR (workflows are split into gate/collect/privileged jobs to prevent Pwn Request attacks):
1. **Phase 1 — `plugin-lint.yml`**: structural validation (mirrors `plugin-store lint`).
2. **Phase 2 — `plugin-build.yml`**: clones source at pinned SHA, audits, compiles, validates the artifact (binary plugins only).
3. **Phase 3 — `plugin-ai-review.yml`**: advisory AI security/quality review (does NOT block merge). Rules in `.github/security-rules/`.
4. **Phase 4 — `plugin-publish.yml`**: builds release artifacts, injects pre-flight blocks into `SKILL.md`, regenerates `registry.json`, and merges.

Other workflows: `release.yml` (CLI binaries), `update-registry.yml` (regenerates official entries in `registry.json`/`marketplace.json` from `skills/*/plugin.json`), `sync-upstream.yml`, `integration-test.yml`. NOTE: most auto-triggers are currently commented out / `workflow_dispatch`-only ("TEMPORARILY DISABLED — pending CI code review"); check the `on:` block before assuming a workflow runs on push/PR.

## Onchain OS

Official DeFi plugins do NOT touch private keys. On-chain writes shell out to the `onchainos` CLI (TEE-signed). `official/core/src/onchainos.rs` is the shared wrapper — it only invokes `onchainos` subcommands, never reads its internal files. Each plugin's `src/onchainos.rs` follows the same pattern.

## Key Paths & Config

- Registry cache: `~/.plugin-store/cache/registry.json` — **30-second TTL** (`fetcher::CACHE_TTL`)
- Installed state: `~/.plugin-store/installed.json`
- Registry/CLI repo: `okx/plugin-store` (see `cli/src/config.rs`: `GITHUB_OWNER=okx`, `REGISTRY_REPO=plugin-store`)
- Registry URL: `https://raw.githubusercontent.com/okx/plugin-store/main/registry.json`
- Stats API base: from `registry.stats_url`, overridable via `PLUGIN_STORE_STATS_URL`

## Key Commands

```bash
plugin-store list                    # List all plugins (with download counts)
plugin-store search <keyword>        # Search plugins
plugin-store info <name>             # Show plugin details
npx skills add okx/plugin-store --skill <name>               # Install via npx (recommended for users)
plugin-store install <name> --agent claude-code --skill-only # Install via CLI (alternative)
plugin-store uninstall <name>        # Uninstall
plugin-store update --all            # Update all installed plugins
plugin-store installed               # Show installed plugins
plugin-store registry update         # Force-refresh registry cache
plugin-store self-update             # Update the plugin-store CLI itself
plugin-store init <name>             # Scaffold a new plugin submission
plugin-store lint <path>             # Validate a submission before submitting
plugin-store import <owner/repo>     # Import a Claude marketplace repo as a submission
```
