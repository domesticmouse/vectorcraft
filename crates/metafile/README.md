# crates/metafile

## Overview
`crates/metafile` houses the `vectorcraft-metafile` crate, whose implementation lives under `./src` and integrates VectorCraft's geometry, color, document, effects, brush, and text crates with `craft-metafile`, `kurbo`, `image`, and `craft-image-codecs`. Through `lib.rs`, the crate exposes format sniffing (`sniff`, `is_pict`), region-validated single- and multi-region EMF/WMF export (`Kind`, `export`, `check_regions`, `export_regions`, `Output`), layer-by-layer painted geometry extraction (`Painted`, `PaintedLayers`, `painted_layers`), EMF/EMF+/WMF import (`import`, `Imported`), and QuickDraw PICT v1/v2 import (`import_pict`, `Picture`), enforcing document nesting limits via `limit_depth_noting` on imported documents. Supporting modules in `./src` and `./src/import` handle bounded image fitting and PNG encoding (`dib::fitted`, `dib::Rgba`), `craft_metafile` write translation (`encode::write`), document-to-operation scene traversal (`scene::Scene`), and bounded picture/text mapping (`import/picture.rs`).

## Subdirectories & Boundaries
- [src](./src/README.md) — `vectorcraft-metafile` (`crates/metafile/src`) provides bounded EMF, EMF+, WMF, and QuickDraw PICT v1/v2 import, `craft_metafile`-backed EMF/WMF export, and layer-by-layer `painted_layers` extraction for VectorCraft documents.
