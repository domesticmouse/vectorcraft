# crates/ui-egui

## Overview
`crates/ui-egui` defines the `vectorcraft-ui-egui` crate, which serves as VectorCraft's swappable `egui` frontend layer sitting above the core engine, rendering, document, format, text, and tool crates (with no lower layer depending on it). Its Cargo manifest configures feature flags (`bundled-fonts` and `interface-fonts`) as well as platform-specific dependencies for native desktop targets (`craft-ui/native-windows`, `craft-update`, `chrono`), WebAssembly (`web-time`), and Unix (`rustix`).

At build time, `build.rs` compiles contributor and model statistics from `contributors/contributors.json` and `contributors/people.toml` into static Rust tables (`TOTAL_COMMITS`, `CONTRIBUTORS`, `MODELS`) in `$OUT_DIR/credits.rs` so the About window needs no runtime file reads. The runtime implementation lives in the `src` subdirectory (`VectorcraftApp`, `Services`, document canvas, workspace chrome, menus/shortcuts, dialogs, automation control, and background workers).

## Interface
- [Cargo.toml:vectorcraft-ui-egui] Package crate defining the swappable egui frontend for VectorCraft with workspace lints inherited.
- [Cargo.toml:default] Default Cargo feature set enabling both `bundled-fonts` and `interface-fonts`.
- [Cargo.toml:bundled-fonts] Cargo feature forwarding `vectorcraft-engine/bundled-fonts` for document fonts.
- [Cargo.toml:interface-fonts] Cargo feature controlling whether the UI's own font faces are bundled.
- [build.rs:TOTAL_COMMITS] Generated `pub static TOTAL_COMMITS: u64` written to `$OUT_DIR/credits.rs`.
- [build.rs:CONTRIBUTORS] Generated `pub static CONTRIBUTORS: &[Contributor]` table written to `$OUT_DIR/credits.rs`.
- [build.rs:MODELS] Generated `pub static MODELS: &[Model]` table written to `$OUT_DIR/credits.rs`.

### Subdirectories
- [src](./src/README.md) — `crates/ui-egui/src` implements the `#![forbid(unsafe_code)]` `vectorcraft-ui-egui` frontend (`VectorcraftApp`), bridging `vectorcraft_engine::Session` and host `Services` across the document canvas, dockable/floating workspace chrome, menus/toolbars/shortcuts, modal dialogs, typography/IME/clipboard/graphics subsystems, automation control, and background workers.

## Invariants
- [Cargo.toml:lints] Inherits `[lints] workspace = true`.
- [build.rs:read] Missing or malformed `contributors.json` or `people.toml` never panics or aborts the build; errors emit `cargo::warning=` and fall back to empty/null defaults.
- [build.rs:generate] Skips contributor rows with an empty `login`, and only uses `people.toml` `display_name`/`real_name` when `contributors.json` has `people_entry == true` (falling back to `github_name` only if `display_name` is empty and `sync_github_name == true`).
- [build.rs:name] Trims whitespace and maps empty strings to `None` before formatting `Option<&str>` literals.
- [build.rs:main] Avoids rewriting `$OUT_DIR/credits.rs` if its existing contents already match the generated source, preserving file mtime.

## Side Effects
- [build.rs:main] Reads `CARGO_MANIFEST_DIR` and `OUT_DIR` environment variables at compile time.
- [build.rs:read] Reads `../../contributors/contributors.json` and `../../contributors/people.toml` from disk and emits `cargo::rerun-if-changed=` directives plus `cargo::warning=` messages on read/parse failure.
- [build.rs:main] Conditionally writes `$OUT_DIR/credits.rs` to disk and prints `cargo::warning=` if writing fails.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
