# crates/brush

## Overview
Grouped under `src/`, the `vectorcraft-brush` crate builds on `vectorcraft-geom`, `vectorcraft-color`, `vectorcraft-doc`, `kurbo`, `serde`, and `serde_json` while forbidding `unsafe` code. Its systems include tagged brush definitions (`Brush`, `BrushKind`, `Calligraphic`, `Scatter`, `Art`, `Pattern`, `Bristle`), pen-driven parameter variations (`Variation`, `PenAt`), and lazy process-wide defaults (`defaults`), alongside path-track flattening and RNG seeding (`track`), colorization and scatter hue/saturation/brightness jitter helpers (`Colorization`, `art_colors`, `colorize`, `instance_art`, `stain`, `tint_node`), and document persistence for brush libraries and mounted art (`DOC_KEY`, `CURRENT_KEY`, `stored_art`, `parse_library`). Input sanitization and parsing (`Brush::sanitize`, `Brush::from_json`, `parse_library`) enforce finite parameter ranges, valid tile frames, fallback defaults, and unique brush names.

## Subdirectories & Boundaries
- [src](./src/README.md) - `vectorcraft-brush` defines VectorCraft's calligraphic, scatter, art, pattern, and bristle brush models, document brush library and mounted-art persistence, and bounded, cycle-safe stroke geometry generation and colorization.
