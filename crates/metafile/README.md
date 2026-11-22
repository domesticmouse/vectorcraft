# crates/metafile

## Overview
`crates/metafile` houses the `vectorcraft-metafile` crate, whose implementation lives under `./src` and integrates VectorCraft's geometry, color, document, effects, brush, and text crates with `craft-metafile`, `kurbo`, `image`, and `craft-image-codecs`. Through `lib.rs`, the crate exposes format sniffing (`sniff`, `is_pict`), region-validated single- and multi-region EMF/WMF export (`Kind`, `export`, `check_regions`, `export_regions`, `Output`), EMF/EMF+/WMF import (`import`, `Imported`), and QuickDraw PICT v1/v2 import (`import_pict`, `Picture`), enforcing document nesting limits via `limit_depth_noting` on imported documents. Supporting modules in `./src` implement bounds-checked little-endian byte output (`bytes::Out`), bounded DIB image downscaling and bottom-up `rgb24`/`bgra32` encoding (`dib::Rgba::fitted`, `stride`), and metafile/picture text and line mapping (`import::Player`, `picture::Mapper`) that query `vectorcraft_text::FontDb::global()` during layout and font lookup.

## Subdirectories & Boundaries
- [src](./src/README.md) - `vectorcraft-metafile` (`crates/metafile/src`) provides bounded EMF, EMF+, WMF, and QuickDraw PICT v1/v2 import and hand-written EMF/WMF export for VectorCraft documents.
