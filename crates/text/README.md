# crates/text

## Overview
`crates/text` defines the `vectorcraft-text` crate, which provides VectorCraft's font database and discovery, glyph extraction (colour/COLR, bitmap, and SVG), license-aware font embedding, OpenType shaping and alternate resolution, multi-language hyphenation, justification and Arabic kashida planning, Knuth-Plass composition and text layout, multi-frame story threading, rich-text run editing, and Retype outline matching (implemented under `src/` with `#![forbid(unsafe_code)]`).

At the crate root, `Cargo.toml` wires core text-processing dependencies (`skrifa`, `harfrust`, `kurbo`, `subsetter`, `icu_segmenter`, `craft-font-catalog`, `craft-proof`, `vello_cpu`, and Windows registry font lookup on Windows targets) and exposes `bundled-fonts` (enabled by default) and `test-fonts` features. `build.rs` handles optional build-time integration with a local `craft-fonts` checkout via `CRAFT_FONTS_DIR`, validating manifest entries and generating `CRAFT_FONTS` and `WEB_FONTS` static tables in `$OUT_DIR/craft_fonts.rs`—restricting `wasm32` embedded fonts to `BIZ UDPGothic` Regular while emitting SRI-verified web fetch descriptors from `web-fonts.txt`.

## Interface
- [Cargo.toml:vectorcraft-text] Crate package manifest defining workspace-inherited version/edition/license/lints and dependencies on craft-font-catalog, vectorcraft-geom, vectorcraft-doc, kurbo, skrifa, harfrust, subsetter, unicode-bidi, icu_segmenter, unicode-segmentation, craft-proof, unicode-normalization, vello_cpu, and target-conditional windows-registry.
- [Cargo.toml:default] Default feature set enabling bundled-fonts.
- [Cargo.toml:bundled-fonts] Feature flag controlling compile-time inclusion of bundled OFL fonts (Source Sans 3, Source Serif 4, Inter, JetBrains Mono).
- [Cargo.toml:test-fonts] Optional feature flag enabling dep:write-fonts and exposing vectorcraft_text::test_fonts for downstream tests.
- [build.rs:CRAFT_FONTS] Generated pub static CRAFT_FONTS: &[CraftFont] written to $OUT_DIR/craft_fonts.rs embedding manifest font bytes via include_bytes!.
- [build.rs:WEB_FONTS] Generated pub static WEB_FONTS: &[WebFont] written to $OUT_DIR/craft_fonts.rs containing web font metadata, URLs, and SRI integrity strings parsed from web-fonts.txt and the manifest.
- [build.rs:WEB_FONT] Constant ("BIZ UDPGothic", "Regular") specifying the sole craft-fonts face embedded into wasm32 builds.
- [build.rs:main] Build script entrypoint orchestrating CRAFT_FONTS and WEB_FONTS code generation into $OUT_DIR/craft_fonts.rs.

### Subdirectories
- [src](./src/README.md) — `crates/text/src` implements the `vectorcraft-text` crate (`#![forbid(unsafe_code)]`), providing VectorCraft's font database and discovery (`fontdb/`, `fontconfig.rs`, `suitcase.rs`, `craft_fonts.rs`), colour/bitmap/SVG glyph extraction (`bitmap.rs`, `colr.rs`, `svg_glyph.rs`), license-aware font embedding (`embed.rs`), OpenType shaping and feature/alternate resolution (`shape.rs`, `features.rs`, `context_alternates.rs`, `harakat.rs`), multi-language hyphenation (`hyphen.rs`, `hyphen/`), justification and Arabic kashida planning (`justify.rs`, `kashida.rs`), Knuth-Plass composition and text layout (`lib.rs`, `composer.rs`, `layout.rs`, `layout/`, `kept.rs`), multi-frame story threading (`thread.rs`), rich-text run editing (`edit.rs`), and Retype glyph outline matching (`retype.rs`).

## Invariants
- [Cargo.toml:lints] Inherits workspace lints (including unsafe_code denial via workspace configuration).
- [build.rs:main] Preserves file mtime by skipping the write to $OUT_DIR/craft_fonts.rs when existing file contents equal the newly generated source string.
- [build.rs:main] When CRAFT_FONTS_REQUIRED is set, failures in craft_fonts or web_font_entries emit cargo::error=; otherwise they emit cargo::warning= and fall back to empty entries.
- [build.rs:from_workspace] Resolves relative CRAFT_FONTS_DIR paths against the workspace root ($CARGO_MANIFEST_DIR/../..) rather than the crate directory, while keeping absolute paths unchanged.
- [build.rs:craft_fonts] On wasm32 (CARGO_CFG_TARGET_ARCH == "wasm32"), embeds only the face matching WEB_FONT ("BIZ UDPGothic", "Regular") and skips all other manifest rows.
- [build.rs:craft_fonts] Requires each non-empty, non-comment manifest line to contain at least 4 " | "-delimited fields (family, style, file, scripts) and rejects any font path that canonicalizes outside root or is not a regular file.
- [build.rs:web_font_entries] Faces in web-fonts.txt absent from fonts/manifest.txt are omitted and reported as missing via cargo::warning= rather than failing the build; matching manifest rows require indices 2 (file), 3 (scripts), and 6 (sha) plus valid web_fonts::sri(sha).

## Side Effects
- [build.rs:main] Reads environment variables CRAFT_FONTS_DIR, CRAFT_FONTS_REQUIRED, OUT_DIR, and CARGO_MANIFEST_DIR, emits cargo::rerun-if-* / cargo::warning= / cargo::error= directives to stdout, reads $OUT_DIR/craft_fonts.rs, and writes $OUT_DIR/craft_fonts.rs when changed.
- [build.rs:craft_fonts] Reads CARGO_CFG_TARGET_ARCH, reads <CRAFT_FONTS_DIR>/fonts/manifest.txt, canonicalizes font paths on disk, and emits cargo::rerun-if-changed= for the manifest and each embedded font file.
- [build.rs:web_font_entries] Reads <CARGO_MANIFEST_DIR>/web-fonts.txt and <CRAFT_FONTS_DIR>/fonts/manifest.txt and emits cargo::rerun-if-changed= for the manifest.

## Verification
- Run: `cargo test -p vectorcraft-text`
