# xtask

## Overview
Defined by `xtask/Cargo.toml` as an unpublished workspace package depending only on `serde_json`, the `xtask` directory houses its implementation in `xtask/src`. That subsystem exposes the `cargo xtask` CLI to drive sequential and sharded CI pipelines (`ci`, `ci shard`, `ci warm`, `shards`, `test`, `wasm`), record Cargo build-unit JSON diagnostics (`CRAFT_CACHE_UNITS`), enforce architectural and repository checks (`layers`, `pdf-deps`, `assets`, `brands`, `grant-sites`, `cursors`, `test-lint`, `i18n-report`, `ui-commands`), and verify `bundled-fonts` feature isolation via `cargo metadata` and `cargo` subprocesses. It also handles SHA-256-verified test corpus fetching and execution (`corpus`, `scripts`, `test262`), packaging and asset tooling (`bundle`, `ico`, `web-fonts`), and workspace version and statistics reporting (`version`, `stats`).

## Subdirectories & Boundaries
- [src](./src/README.md) - `xtask/src` provides the `cargo xtask` CLI for VectorCraft's CI checks, architectural/attribution lints, SHA-256-verified test corpus fetching and execution, packaging, UI catalog syncing, and workspace version/statistics management.
