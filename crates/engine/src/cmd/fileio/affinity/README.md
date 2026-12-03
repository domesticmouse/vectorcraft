# crates/engine/src/cmd/fileio/affinity

## Overview
The `crates/engine/src/cmd/fileio/affinity` module translates parsed Affinity documents into VectorCraft `Document` structures with bounded resource usage and deduplicated import warnings. `[import.rs:import]` serves as the entry point, decoding native Affinity bytes or falling back to `[import.rs:preview]` for embedded PNG previews on native parse failure. `[document.rs:Builder::document]` lays out spreads and master pages under the `[master_copies.rs:MAX_MASTER_COPIES]` cost budget (`[master_copies.rs:copy_cost]`), while `[nodes.rs:Builder::node]` converts the node hierarchy, masks, and embedded documents under `[nodes.rs:MAX_DEPTH]` and coordinate limits. Visual styling, effects, paths, paints, and raster/CMYK images are converted by `paint.rs` (`[paint.rs:Builder::appearance]`, `[paint.rs:Builder::effects]`, `[paint.rs:Builder::image]`). Point/area text, paragraph/character styles, and table cells/borders are converted into `TextObject` and `Path` nodes by `[text.rs:Builder::text]` and `[text.rs:Builder::table]` alongside the master-page and text-layout helpers in `layout.rs`.

## Interface
- [import.rs:Imported] (pub(in super::super) struct with doc, warnings, preview_only)
- [import.rs:import] (pub(in super::super) fn import(name: &str, bytes: &[u8]) -> Result<Imported>)
- [document.rs:Builder::new] (pub(super) fn new(k: f64) -> Self)
- [document.rs:Builder::warn] (pub(super) fn warn(&mut self, w: &str))
- [document.rs:Builder::document] (pub(super) fn document(&mut self, d: &af::Document) -> Result<()>)
- [nodes.rs:MAX_DEPTH] (pub(super) const MAX_DEPTH: usize = 160)
- [nodes.rs:rect_of] (pub(super) fn rect_of(r: af::Rect) -> Rect)
- [nodes.rs:affine] (pub(super) fn affine(a: af::Affine) -> Affine)
- [nodes.rs:path_in_range] (pub(super) fn path_in_range(p: &af::Path, to_doc: Affine) -> bool)
- [nodes.rs:Builder::layer_with] (pub(super) fn layer_with(&mut self, name: Option<&str>, children: Vec<Arc<Node>>) -> Arc<Node>)
- [nodes.rs:Builder::layer_of] (pub(super) fn layer_of(&mut self, name: &str, art: Arc<Node>, visible: bool, locked: bool) -> Arc<Node>)
- [nodes.rs:Builder::base] (pub(super) fn base(&mut self, n: &af::Node, kind: NodeKind) -> Node)
- [nodes.rs:Builder::node] (pub(super) fn node(&mut self, n: &af::Node, to_doc: Affine, boards: &mut Vec<(String, Rect)>, layer_level: bool, depth: usize) -> Option<Arc<Node>>)
- [paint.rs:Builder::effects] (pub(super) fn effects(&mut self, effects: &[af::Effect]) -> Vec<Effect>)
- [paint.rs:Builder::outline_stroke] (pub(super) fn outline_stroke(&mut self, effects: &[af::Effect], appearance: &mut Appearance))
- [paint.rs:Builder::outline_text] (pub(super) fn outline_text(&mut self, effects: &[af::Effect], text: &mut TextObject))
- [paint.rs:Builder::path] (pub(super) fn path(&self, p: &af::Path, to_doc: Affine) -> PathData)
- [paint.rs:Builder::paint] (pub(super) fn paint(&mut self, p: &ap::Paint, to_doc: Affine) -> Option<(Paint, f32)>)
- [paint.rs:Builder::stroke_layer] (pub(super) fn stroke_layer(&mut self, s: &ap::Stroke, to_doc: Affine) -> Option<StrokeLayer>)
- [paint.rs:Builder::appearance] (pub(super) fn appearance(&mut self, fills: &[ap::Paint], strokes: &[ap::Stroke], to_doc: Affine) -> Appearance)
- [paint.rs:Builder::placement] (pub(super) fn placement(&mut self, m: Affine, type_m: Affine) -> Option<Placement>)
- [paint.rs:Builder::image] (pub(super) fn image(&mut self, img: &af::Image, to_doc: Affine) -> Option<NodeKind>)
- [layout.rs:master_instances] (pub(super) fn master_instances(nodes: &[af::Node]) -> Vec<(usize, usize, usize, usize)>)
- [layout.rs:page_masters] (pub(super) fn page_masters(instances: &[(usize, usize, usize, usize)], pages: usize) -> Vec<Option<(usize, usize, usize)>>)
- [layout.rs:master_prefix] (pub(super) fn master_prefix(index: usize) -> String)
- [layout.rs:place_cell] (pub(super) fn place_cell(obj: &mut TextObject, w: f64, h: f64) -> f64)
- [layout.rs:fit_lines] (pub(super) fn fit_lines(obj: &mut TextObject, w: f64, h: f64) -> bool)
- [layout.rs:png] (pub(super) fn png(width: u32, height: u32, rgba: Vec<u8>) -> Option<Vec<u8>>)
- [layout.rs:align_lines] (pub(super) fn align_lines(obj: &mut TextObject))
- [layout.rs:justify] (pub(super) fn justify(a: AfAlign) -> Justify)
- [layout.rs:line_gap] (pub(super) fn line_gap(family: &str, style: &str) -> f64)
- [layout.rs:font_style] (pub(super) fn font_style(weight: i64, italic: bool) -> String)
- [master_copies.rs:CopyCost] (pub(super) struct CopyCost with work: u64, pixels: u64, plus, minus)
- [master_copies.rs:MAX_MASTER_COPIES] (pub(super) const MAX_MASTER_COPIES: CopyCost = CopyCost { work: 1 << 23, pixels: 512 << 20 })
- [master_copies.rs:MasterPart] (pub(super) struct MasterPart)
- [master_copies.rs:copy_cost] (pub(super) fn copy_cost(n: &af::Node, depth: usize) -> CopyCost)
- [text.rs:Placement] (pub(super) struct Placement with fields to_frame: Affine, place: Affine, size_scale: f64, h_scale: f64)
- [text.rs:Builder::text] (pub(super) fn text(&mut self, t: &af::Text, to_doc: Affine) -> Option<(TextObject, f32)>)
- [text.rs:Builder::table] (pub(super) fn table(&mut self, t: &af::Table, to_doc: Affine) -> Vec<Arc<Node>>)

## Invariants
- [import.rs:import] reads bytes with vectorcraft_affinity::Limits::default(), calls b.doc.limit_depth_noting(&mut b.warnings) on native success, and falls back to preview() (setting preview_only: true) when native reading errors
- [import.rs:preview] decodes the embedded PNG preview with craft_image_codecs limits (max_width = 4096, max_height = 4096, max_alloc = 128 << 20) before calling raster_doc so corrupt PNG bytes fail rather than creating a blank image
- [document.rs:Builder::new] initializes overlay_work to vectorcraft_affinity::overlay::MAX_WORK and copy_left to MAX_MASTER_COPIES
- [document.rs:Builder::warn] deduplicates warnings before appending to self.warnings
- [document.rs:Builder::document] places subsequent spreads left-to-right with a 36.0 pt gap, filters out non-positive-sized artboards and errors if none remain, sorts locked master layers at the bottom behind spread layers, and ensures at least one layer exists
- [document.rs:Builder::master_pages] deducts each page's copy cost from self.copy_left via CopyCost::minus and stops instantiating remaining master pages with a warning once the budget is exhausted
- [master_copies.rs:MAX_MASTER_COPIES] and [master_copies.rs:copy_cost] bound master instantiation work to 1 << 23 and pixels to 512 << 20, stopping recursion when depth > MAX_DEPTH and using checked_sub in CopyCost::minus
- [nodes.rs:MAX_DEPTH] and [nodes.rs:Builder::node] drop nodes nested deeper than MAX_DEPTH (160) with a warning
- [nodes.rs:path_in_range] and [nodes.rs:Builder::node] drop nodes whose kind_bounds or vector mask control points map to non-finite values or outside [-crate::MAX_COORD, crate::MAX_COORD]
- [nodes.rs:Builder::node] increments self.embedded across EmbN nodes so embedded artboards are not added to top-level document artboards (only recorded when self.embedded == 0)
- [layout.rs:master_instances] stops descending when depth > MAX_DEPTH or !n.visible; [layout.rs:page_masters] assigns each page in 0..pages at most once (first instance wins) using saturating range bounds
- [layout.rs:place_cell] and [layout.rs:fit_lines] guard against non-finite or non-positive dimensions/baselines, and fit_lines restores the original frame if enlarging it does not increase laid-out line count
- [layout.rs:line_gap] returns 0.0 when no font face or positive finite units_per_em is available and clamps finite values to 0.0..=2.0
- [paint.rs:Builder::effects], [paint.rs:Builder::outline_stroke], and [paint.rs:Builder::outline_text] clamp blur/distance lengths to 0.0..=1000.0 and stroke widths to <= 1000.0, skipping non-finite or non-positive outline widths; [paint.rs:Builder::paint] clamps gradient midpoints to 0.13..=0.87 and radial/centered aspect ratios to 0.01..=100.0
- [paint.rs:Builder::placement] rejects non-finite or degenerate transforms (sx <= 1e-9 or |det| <= 1e-12) and returns None with a warning
- [paint.rs:Builder::cmyk_image] uses checked_mul for width * height * 5 pixel slice bounds and returns None on overflow or truncated input
- [text.rs:Builder::text] sets first_baseline to FirstBaseline::CapHeight for area text and expands frame height via fit_lines and vectorcraft_text::fit_first_line so overflowing last lines and the first line remain visible
- [text.rs:Builder::text_alpha] filters out non-finite solid-fill alpha values; returns 1.0 when empty, when min alpha >= 1.0, or when max - min > 0.01 (emitting a warning), and otherwise clamps opacity to [0.0, 1.0]
- [text.rs:Builder::type_object] maps U+2028/U+2029/\r/\n to \n, drops other control characters except \t, strips a trailing \n on the final run, clamps paragraph indents/spacing to [-5000.0, 5000.0] (0.0 if non-finite), zeroes space_before/first_line_indent across U+2028 line-break continuations, sets auto_leading only when (1.0 + gap) * f.auto_leading is finite in 0.01..=5.0, and calls obj.normalize_paras()
- [text.rs:Builder::char_style] clamps size to [0.1, 1296.0] (default 12.0), caps positive finite leading at 5000.0, clamps tracking (r.tracking * 1000.0) to [-1000.0, 10000.0] (default 0.0), sets h_scale in [1.0, 1000.0] only when finite and |hs - 1.0| > 1e-3, and caps positive finite stroke_width at 1000.0
- [text.rs:Builder::table] returns an empty Vec when ncols == 0, nrows == 0, or placement fails; skips merged-left cells, empty-run cells, non-positive rect dimensions, and vertical border strokes inside merged cells; calls vectorcraft_text::fit_first_line on each emitted cell

## Side Effects
- [layout.rs:place_cell], [layout.rs:fit_lines], [layout.rs:align_lines], and [layout.rs:line_gap] read the process-global font database `vectorcraft_text::FontDb::global()`.
- [text.rs:Builder::text], [text.rs:Builder::char_style], and [text.rs:Builder::table] read `vectorcraft_text::FontDb::global()`, record deduplicated warnings via `self.warn(...)`, and mutate document node IDs via `self.doc.alloc_id()`.
- [paint.rs:Builder::image] inserts decoded raster/CMYK image blobs into `self.doc.images` and records warnings on decode failure; [paint.rs:Builder::document_cmyk] consumes `self.cmyk_profile` and caches the validated LUT in `self.cmyk_lut`.
- [document.rs:Builder::master_pages] & [document.rs:Builder::master_parts] decrement `self.copy_left`, cache master parts in `self.master_parts`, and allocate node IDs via `self.doc.alloc_id()`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
