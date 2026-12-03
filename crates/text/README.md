# crates/text

## Overview
`crates/text` defines the `vectorcraft-text` crate, which provides VectorCraft's font database and discovery, glyph extraction (colour/COLR, bitmap, and SVG), license-aware font embedding, OpenType shaping and alternate resolution, multi-language hyphenation, justification and Arabic kashida planning, Knuth-Plass composition and text layout, multi-frame story threading, rich-text run editing, and Retype outline matching (implemented under `src/` with `#![forbid(unsafe_code)]`).

At the crate root, `Cargo.toml` wires core text-processing dependencies (`craft` with `font-catalog-system`, `skrifa`, `harfrust`, `kurbo`, `subsetter`, `icu_segmenter`, `craft-proof`, `vello_cpu`, `write-fonts`, and `craft-fonts-build`) and exposes `bundled-fonts` (enabled by default) and `test-fonts` features. `build.rs` handles optional build-time integration with a local `craft-fonts` checkout via `CRAFT_FONTS_DIR` and `build/web_fonts.rs`, generating `CRAFT_FONTS`, `WEB_FONTS`, and (on `wasm32`) `SERVED_FONTS` tables in `$OUT_DIR`—restricting `wasm32` embedded fonts to `BIZ UDPGothic` Regular while emitting SRI-verified web fetch descriptors and served UI font manifests from `web-fonts.txt`.

## Interface
- [Cargo.toml:vectorcraft-text] Crate package manifest defining workspace-inherited version/edition/license/lints and dependencies on craft (with font-catalog-system), vectorcraft-geom, vectorcraft-doc, kurbo, skrifa, harfrust, log, subsetter, unicode-bidi, unicode-general-category, unicode-script, icu_segmenter, unicode-segmentation, craft-proof, unicode-normalization, vello_cpu, write-fonts, and craft-fonts-build.
- [Cargo.toml:default] Default feature set enabling bundled-fonts.
- [Cargo.toml:bundled-fonts] Feature flag controlling compile-time inclusion of bundled OFL fonts (Source Sans 3, Source Serif 4, Inter, JetBrains Mono).
- [Cargo.toml:test-fonts] Optional feature flag enabling vectorcraft_text::test_fonts for downstream tests.
- [build.rs:main] Build script entrypoint generating `$OUT_DIR/craft_fonts.rs`, `$OUT_DIR/web_fonts.rs`, and (on `wasm32`) `$OUT_DIR/craft_fonts_served.rs` + `$OUT_DIR/served` via `craft_fonts_build::Embed` and `build/web_fonts.rs`.
- [build.rs:WEB_FONT] Constant ("BIZ UDPGothic", "Regular") specifying the sole craft-fonts face embedded into wasm32 builds.
- [build.rs:from_workspace] Helper resolving relative `CRAFT_FONTS_DIR` paths against the workspace root (`$CARGO_MANIFEST_DIR/../..`).
- [build.rs:interface_faces] Helper returning `(family, style)` pairs from `web-fonts.txt` marked `startup` or `demand` for `wasm32` served UI font output.
- [build.rs:web_font_entries] Helper formatting `WebFont { .. }` entries from `web-fonts.txt` and `<CRAFT_FONTS_DIR>/fonts/manifest.txt`.

### Subdirectories
- [build](./build/README.md) — `crates/text/build` provides `web_fonts.rs`, a build-time parser and URL/SRI formatter included by `crates/text/build.rs` and `crates/text/src/craft_fonts.rs` tests to turn `web-fonts.txt` and manifest SHA-256 hex digests into `WebFont` fetch entries.
- [src](./src/README.md) — `crates/text/src` implements the `vectorcraft-text` crate (`#![forbid(unsafe_code)]`), providing VectorCraft's font database and discovery (`fontdb/`, `suitcase.rs`, `craft_fonts.rs`, `file_font.rs`), colour/bitmap/SVG glyph extraction (`bitmap.rs`, `colr.rs`, `svg_glyph.rs`), license-aware font embedding (`embed.rs`), OpenType shaping and feature/alternate resolution (`shape.rs`, `features.rs`, `context_alternates.rs`, `harakat.rs`), multi-language hyphenation (`hyphen.rs`, `hyphen/`), justification and Arabic kashida planning (`justify.rs`, `kashida.rs`), Knuth-Plass composition and text layout (`lib.rs`, `composer.rs`, `layout.rs`, `layout/`, `kept.rs`), multi-frame story threading (`thread.rs`), rich-text run editing (`edit.rs`), and Retype glyph outline matching (`retype.rs`).

## Invariants
- [Cargo.toml:lints] Inherits workspace lints (including unsafe_code denial via workspace configuration).
- [build.rs:write_if_changed] Preserves file mtime by skipping the write to `$OUT_DIR/web_fonts.rs` when existing file contents equal the newly generated source string.
- [build.rs:main] Passes `CRAFT_FONTS_REQUIRED` to `craft_fonts_build::Embed::required`; when set, failures in `web_font_entries` emit `cargo::error=`, otherwise they emit `cargo::warning=` and fall back to an empty `WEB_FONTS` slice. Errors from `Embed::write` or `wasm32` `Embed::serve` emit `cargo::error=`.
- [build.rs:from_workspace] Resolves relative `CRAFT_FONTS_DIR` paths against the workspace root (`$CARGO_MANIFEST_DIR/../..`) rather than the crate directory, while keeping absolute paths unchanged.
- [build.rs:main] On wasm32 (`craft_fonts_build::target_is_wasm()`), filters embedded faces to `WEB_FONT` ("BIZ UDPGothic", "Regular") and skips `Embed::tab_face()` (whereas desktop embeds all manifest faces plus `tab_face()`).
- [build.rs:web_font_entries] Faces in `web-fonts.txt` absent from `fonts/manifest.txt` are omitted and reported via `cargo::warning=` rather than failing the build; matching manifest rows require indices 2 (file), 3 (scripts), and 6 (sha) plus valid `web_fonts::sri(sha)`.

## Side Effects
- [build.rs:main] Reads `CRAFT_FONTS_DIR`, `CRAFT_FONTS_REQUIRED`, `OUT_DIR`, and `CARGO_MANIFEST_DIR`, emits `cargo::rerun-if-*` / `cargo::warning=` / `cargo::error=` directives to stdout, invokes `craft_fonts_build::Embed::write` / `serve` to write `$OUT_DIR/craft_fonts.rs` (and on `wasm32` `$OUT_DIR/craft_fonts_served.rs` + `$OUT_DIR/served`), and reads/writes `$OUT_DIR/web_fonts.rs` when changed.
- [build.rs:read_list] Reads `<CARGO_MANIFEST_DIR>/web-fonts.txt` on disk.
- [build.rs:web_font_entries] Reads `<CRAFT_FONTS_DIR>/fonts/manifest.txt` on disk and emits `cargo::rerun-if-changed=` for the manifest.

## Verification
- Run: `cargo test -p vectorcraft-text`
