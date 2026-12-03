# crates/metafile/src/import

## Overview
`crates/metafile/src/import` implements `craft_metafile`-backed EMF, EMF+, WMF, and QuickDraw PICT v1/v2 document mapping in `picture.rs`. `picture::import` sniffs and parses EMF/WMF streams via `craft_metafile::parse` and resolves unit scales, while `picture::convert` consumes a parsed `craft_metafile::Picture` from QuickDraw PICT decoding (`craft_metafile::parse_pict`). `Mapper` translates paths, fills, strokes (joining consecutive compatible open round-cap/round-join strokes), averaged pattern/hatched brush tiles, PNG-encoded bitmaps, clip paths/regions, and tracked/decorated text runs with opaque cell backgrounds into `vectorcraft_doc::Document` nodes and deduplicated import warnings under strict node, clip-nesting, and coordinate budgets.

## Interface
- [picture.rs:import] `pub(crate) fn import(bytes: &[u8]) -> Result<Imported, String>` — sniffs and parses an EMF or WMF byte slice via `craft_metafile::parse` and maps its items, unit scale, and diagnostics into an `Imported` document.
- [picture.rs:convert] `pub(crate) fn convert(pic: craft_metafile::Picture) -> crate::Picture` — converts a parsed `craft_metafile::Picture` (used by `import::import_pict` for QuickDraw PICT v1/v2) at `(1.0, 1.0)` scale into a `Picture` document with warnings.

## Invariants
- [picture.rs:import] Validates format via `crate::sniff` and `craft_metafile::parse`, returning `Err(String)` on `NotMetafile`, `NotPict`, `BadHeader`, or `NoRecords`; adds `ENDS_EARLY` when `craft_metafile::ends_early` is true and `AT_LIMIT` when `pic.truncated` is true.
- [picture.rs:convert] Converts `craft_metafile::Picture` at `(1.0, 1.0)` scale with `Kind::Wmf`, emits `PICT_TRUNCATED` if `pic.truncated`, and warns `"the picture draws nothing VectorCraft reads"` when all document layers have empty children.
- [picture.rs:unit] Resolves picture-unit-to-point scales from `craft_metafile::unit_facts`: `(1.0, 1.0)` for `WmfPlaceableFrame` or `Emf` with `has_frame`, `PT_PER_PX` (`72.0 / 96.0`) for `WmfMetricMap` and fallback EMF, `72.0 / units_per_inch` (defaulting to `WMF_UNIT = 72.0 / 1440.0`) for `WmfLogical`, and `PT_PER_MM / px_mm` for EMF with valid positive physical dimensions.
- [picture.rs:Mapper::new] Clamps computed document width and height (`width * kx`, `height * ky`) to `[1.0, LIMIT]` (`1e6`), defaulting non-finite values to `1.0`.
- [picture.rs:Mapper::chain] Caches region clips and `ClipPath` entries by `Arc::as_ptr` while retaining `Arc<ClipPath>`, rejects non-sane bounding boxes (`FAR_AWAY`), omits full-frame upright rectangle clips via `super::around`, and truncates clip nesting to `MAX_NEST` (emitting `deep_clips()`); [picture.rs:Mapper::item] reserves 1 slot via `MAX_NEST.saturating_sub(1)` before pushing a text item's own clip rectangle.
- [picture.rs:Mapper::push] Enforces `MAX_NODES` (`1 << 20`) object budget (`TOO_MANY`) and filters out nodes whose `visual_bounds()` fail `super::sane` (`FAR_AWAY`); [picture.rs:Mapper::add_text] emits background cell nodes before text nodes and truncates background nodes first if `MAX_NODES` would be exceeded.
- [picture.rs:Mapper::item] Joins consecutive open strokes in `Pending` only when `Pen` and clip chain match, `pen.color[3] == u8::MAX`, `pen.line.dash` is empty, `cap`/`join` are `Cap::Round`/`Join::Round`, and the new `MoveTo` matches the pending path's endpoint; flushes `Pending` before any other item.
- [picture.rs:average] Averages pattern/hatched brush tile RGB weighted by pixel alpha (`a > 0`), returning `None` for fully transparent tiles and clamping non-zero average alpha to `>= 1`.
- [picture.rs:Mapper::image] Skips zero-dimension images and non-finite or near-singular transforms (`determinant().abs() < 1e-12`), and reports `BAD_IMAGE` if PNG encoding fails.
- [picture.rs:Mapper::text] Clamps computed font size to `[0.5, 5000.0]` (default `12.0`) and `h_scale` to `[1.0, 10000.0]`; [picture.rs:advanced], [picture.rs:tracked], and [picture.rs:retracked] clamp tracking to `TRACKING` (`-1000.0..=10000.0`), run 1 initial `vectorcraft_text::layout` call plus up to `ADVANCE_PASSES` (`3`) `retracked` correction passes (up to 4 layout calls per `tracked` attempt), and disable standard ligatures (`-liga`) once if any cluster misses `c.want` by more than `c.em * 1e-4`.

## Side Effects
- [picture.rs:Mapper::text] and [picture.rs:Mapper::line] access the process-global font database singleton via `vectorcraft_text::FontDb::global()` for font style lookup and text layout.

## Verification
- Run: `cargo test -p vectorcraft-metafile`
