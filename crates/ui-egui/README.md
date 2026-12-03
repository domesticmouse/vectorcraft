# crates/ui-egui

## Overview
`crates/ui-egui` defines the `vectorcraft-ui-egui` crate (`description`: `"VectorCraft egui frontend (menus, panels, tools and canvas); swappable — nothing below depends on it"`), serving as VectorCraft's swappable `egui` frontend layer sitting above the core engine, rendering, document, format, text, and tool crates. Its Cargo manifest configures feature flags (`default`, `bundled-fonts`, `interface-fonts`), `craft` framework capabilities, `vectorcraft-*` core crate dependencies, `egui` (`bytemuck`, `default_fonts`, `monochrome_emoji_fonts`), and target-specific dependencies for native desktop (`craft` features `dialogs` and `update`, `chrono`), WebAssembly (`web-time`), and Unix (`rustix`).

At build time, `build.rs` compiles contributor and model statistics from `../../contributors/contributors.json` and `../../contributors/people.toml` into static Rust tables (`TOTAL_COMMITS`, `CONTRIBUTORS`, `MODELS`) in `$OUT_DIR/credits.rs` so the About window needs no runtime file reads. The runtime implementation lives in the `src` subdirectory (`VectorcraftApp`, `Services`, `UiState`/`View`, document canvas and multi-view windows, workspace docking and chrome, menus/toolbars/shortcuts/command palette, modal dialogs, typography/IME/clipboard/graphics subsystems, automation control, and background workers).

## Interface
- [Cargo.toml:vectorcraft-ui-egui] Package crate defining the swappable egui frontend for VectorCraft with `[lints] workspace = true`.
- [Cargo.toml:default] Default Cargo feature set enabling both `bundled-fonts` and `interface-fonts`.
- [Cargo.toml:bundled-fonts] Cargo feature forwarding `vectorcraft-engine/bundled-fonts` for bundled document fonts (disable when an embedder supplies every document font at run time via `vectorcraft_text::FontDb::add_font`).
- [Cargo.toml:interface-fonts] Cargo feature controlling whether the UI's own font faces (`theme.rs`: Inter, Source Sans 3, JetBrains Mono) are bundled (`theme::install_fonts` binds their families either way, falling back to `egui`'s built-in fonts when disabled).
- [Cargo.toml:dependencies] Workspace dependencies including `craft` (`ui`, `automation`, `cms`, `color-ui`, `draw`, `font-catalog`, `font-catalog-system`, `font-manager`, `imaging`, `keymap`, `layers`, `menu`, `pages`, `pdf`, `platform`, `platform-clipboard`, `print`, `quit`, `settings`, `table`, `text`, `text-find`, `text-font-picker`, `tracked`, `window`), `vectorcraft-{geom,color,doc,brush,render,text,tools,engine,svg,effects,three-d,plugins,pdf,cad,eps,format}`, `egui`, `bytemuck`, `image`, `craft-image-codecs`, `serde`, `serde_json`, and `log`.
- [Cargo.toml:target-dependencies] Target-gated dependencies: `not(target_arch = "wasm32")` adds `craft` features `dialogs` and `update` plus `chrono` (`clock`); `target_arch = "wasm32"` adds `web-time`; `unix` adds `rustix` (`std`, `process`).
- [Cargo.toml:dev-dependencies] Test/story dependencies (`craft` `ui-testing`, `egui_kittest` `wgpu`/`snapshot`, `egui_extras`, `vectorcraft-apischema`, `vectorcraft-testkit`, `vectorcraft-tools` `testing`, `vectorcraft-text` `test-fonts`, `vectorcraft-plugins` `test-steady`, `wat`).
- [Cargo.toml:build-dependencies] Build-script dependencies (`serde_json`, `toml`).
- [Cargo.toml:package.metadata.craft] `reads` list declaring cross-crate files read by this crate's tests for CI test selection (`crates/engine/src/cmd/addons/cutting/banner.rs`, `crates/plugins/tests/fixtures/desaturate.wasm`, `packaging/macos/nightly-lib.sh`, `packaging/macos/nightly_plist.py`).
- [build.rs:TOTAL_COMMITS] Generated `pub static TOTAL_COMMITS: u64` written to `$OUT_DIR/credits.rs`.
- [build.rs:CONTRIBUTORS] Generated `pub static CONTRIBUTORS: &[Contributor]` table written to `$OUT_DIR/credits.rs`.
- [build.rs:MODELS] Generated `pub static MODELS: &[Model]` table written to `$OUT_DIR/credits.rs`.

### Subdirectories
- [src](./src/README.md) — Implements the `#![forbid(unsafe_code)]` `vectorcraft-ui-egui` frontend (`VectorcraftApp`, `Services`, `UiState`/`View`), bridging `vectorcraft_engine::Session` and host capabilities across the document canvas and multi-view windows, dockable/floating workspace chrome, menus/toolbars/shortcuts/command palette, modal dialogs, typography/IME/clipboard/graphics subsystems, automation control, and background workers.

## Invariants
- [Cargo.toml:lints] Inherits `[lints] workspace = true`.
- [Cargo.toml:egui] Enables `egui`'s `default_fonts` and `monochrome_emoji_fonts` alongside `bytemuck` so `theme::install_fonts` always starts from populated `FontDefinitions::default()` even when `interface-fonts` is off.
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
