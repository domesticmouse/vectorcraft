# crates/cad/src/hpgl

## Overview
The `crates/cad/src/hpgl` module implements HP-GL and HP-GL/2 plot file reading and writing for `vectorcraft-cad`. On the import side, `lex.rs` re-exports the shared HP-GL byte lexer from `craft-plotter`, and `plot.rs` implements an in-memory HP-GL/2 plotter state machine that interprets instructions into bounded `BezPath` shapes and deduplicated user-facing warnings. On the export side, `write.rs` flattens visible document geometry over one or more regions into clipped, pen-assigned, and optionally reordered plotter-unit polylines under explicit point, mask, clipping, sorting, and expansion budgets, backed by geometry helpers in `write/` for budget-bounded polyline clipping (`clip.rs`) and spatial-grid-accelerated containment analysis (`nest.rs`).

## Interface
- [lex.rs:ETX] pub(super) re-export of craft_plotter::hpgl::lex::ETX
- [lex.rs:Lexer] pub(super) re-export of craft_plotter::hpgl::lex::Lexer
- [lex.rs:Pe] pub(super) re-export of craft_plotter::hpgl::lex::Pe
- [lex.rs:PeItem] pub(super) re-export of craft_plotter::hpgl::lex::PeItem
- [plot.rs:PLU_PER_MM] pub(super) const f64 = 40.0 (plotter units per mm)
- [plot.rs:HARD_CLIP] pub(super) const Point = (11176.0, 8636.0) default P2 hard-clip limit
- [plot.rs:LIMIT] pub(super) const f64 = 16_777_216.0 maximum absolute coordinate range
- [plot.rs:LABELS] pub(super) const &str warning for skipped labels
- [plot.rs:SYMBOLS] pub(super) const &str warning for skipped symbol-mode symbols
- [plot.rs:RASTER] pub(super) const &str warning for skipped raster images
- [plot.rs:HATCHES] pub(super) const &str warning for solid fallback on hatched/patterned fills
- [plot.rs:WINDOW] pub(super) const &str warning for unclipped IW input window
- [plot.rs:PAGES] pub(super) const &str warning for multi-page overlay
- [plot.rs:FAR_AWAY] pub(super) const &str warning for out-of-range shapes dropped
- [plot.rs:TOO_MANY] pub(super) const &str warning for exceeding MAX_SHAPES
- [plot.rs:TOO_MANY_POINTS] pub(super) const &str warning for exceeding MAX_ELEMENTS
- [plot.rs:Stroke] pub(super) struct { color: [u8; 3], width: f64, cap: LineCap, join: LineJoin, miter: f64, dash: Option<LinePattern> }
- [plot.rs:LinePattern] pub(super) struct { pattern: Vec<f64>, offset: f64, adaptive: bool }
- [plot.rs:Shape] pub(super) struct { path: BezPath, fill: Option<([u8; 3], FillRule)>, stroke: Option<Stroke> }
- [plot.rs:Plot] pub(super) struct holding plotter state, shapes: Vec<Shape>, warnings: Vec<String>, full: bool, and unknown: usize
- [plot.rs:Plot::new] pub fn new() -> Self
- [plot.rs:Plot::warn] pub fn warn(&mut self, w: &str)
- [plot.rs:Plot::op] pub fn op(&mut self, op: [u8; 2], lex: &mut Lexer)
- [plot.rs:Plot::finish] pub fn finish(mut self, raster: bool) -> Self
- [write.rs:MAX_COORD] pub const MAX_COORD: i64 = (1 << 23) - 1 (maximum plotter-unit coordinate magnitude, 8,388,607)
- [write.rs:DEFAULT_TOLERANCE] pub const DEFAULT_TOLERANCE: f64 = 0.1 (default curve flattening tolerance in points)
- [write.rs:TOLERANCE_RANGE] pub const TOLERANCE_RANGE: std::ops::RangeInclusive<f64> = 0.01..=10.0 (allowed curve flattening tolerance range in points)
- [write.rs:MAX_PENS] pub const MAX_PENS: usize = 255 (maximum pen count / pen table length)
- [write.rs:Version] pub enum Version { Hpgl, Hpgl2 } with Default, ALL, id(), label(), and from_id(&str) -> Option<Self>
- [write.rs:Origin] pub enum Origin { BottomLeft, Center } with Default, ALL, id(), and from_id(&str) -> Option<Self>
- [write.rs:HpglOptions] pub struct HpglOptions (Default; version, tolerance, pens, origin, sort, inside_first, region)
- [write.rs:HpglOutput] pub struct HpglOutput (Default; bytes, pens, warnings, setting_notes)
- [write.rs:export] pub fn export(doc: &Document, opts: &HpglOptions) -> Result<HpglOutput, String>
- [write.rs:check_region] pub fn check_region(region: Rect) -> Result<(), String>
- [write.rs:export_regions] pub fn export_regions(doc: &Document, opts: &HpglOptions, regions: &[Rect]) -> Result<Vec<HpglOutput>, String>
- [write.rs:plots_nothing] pub fn plots_nothing(doc: &Document, n: &Node) -> bool
- [write/clip.rs:Region] pub(super) struct representing a clipping region of closed Point rings under a vectorcraft_geom::FillRule
- [write/clip.rs:Region::new] pub fn new(rings: Vec<Vec<Point>>, rule: FillRule) -> Option<Self>
- [write/clip.rs:Region::cut] pub fn cut(&self, line: &[Point], budget: &mut u64) -> Option<Vec<Vec<Point>>>
- [write/nest.rs:bounds] pub(super) fn bounds(p: &[(i64, i64)]) -> [i64; 4]
- [write/nest.rs:outer] pub(super) fn outer(paths: &[Vec<(i64, i64)>], boxes: &[[i64; 4]], work: &mut u64) -> Option<Vec<Vec<usize>>>

### Subdirectories
- [write](./write/README.md) — Geometry helpers for HPGL export providing budget-bounded polyline clipping against fill-rule regions (`clip.rs`) and spatial-grid-accelerated plotter-unit path containment analysis (`nest.rs`).

## Invariants
- [plot.rs:Plot::spend] Enforces MAX_ELEMENTS path element budget (200_000 in test, 4_000_000 otherwise), setting full = true and warning TOO_MANY_POINTS when exceeded; Plot::trace halts geometry emission once full is true.
- [plot.rs:Plot::push] Drops shapes with fewer than 2 path elements, sets `full = true` and warns `TOO_MANY` when `shapes.len() >= MAX_SHAPES` (`1 << 20`), and drops shapes whose bounding box is non-finite or exceeds `LIMIT` (`16_777_216.0`) with `FAR_AWAY` warning.
- [plot.rs:Plot::update_user] Falls back to Affine::IDENTITY if the user-to-plotter matrix has zero/non-finite determinant or non-finite coefficients.
- [plot.rs:Plot::frame_op] Clamps IP/IR scaling points to [-LIMIT, LIMIT], offsets P2 by +1.0 along any axis equal to P1, and restricts RO rotation angles to 0, 90, 180, or 270 degrees.
- [plot.rs:Plot::pen_index] Maps pen <= 0 to None (no pen) and wraps positive pen numbers modulo (self.pens - 1).max(1) with palette size capped at MAX_PENS (32_768) rounded up to a power of two; [plot.rs:Plot::stroke] clamps stroke width to 0.0..=MAX_WIDTH (16_384.0).
- [plot.rs:Plot::op] Ignores instructions outside POLYGON_MODE while in polygon mode by consuming their parameters/text via [plot.rs:Plot::skip_op].
- [plot.rs:Poly::close] Truncates subpolygons with fewer than 3 points from both fill and edge paths so degenerate subpolygons are not emitted.
- [plot.rs:LinePattern::new] Always produces an even-length dash/gap pattern vector, converting zero-length dashes to 1.0 plotter unit dots deducted from the adjacent gap.
- [plot.rs:Plot::fill_color] Clamps shade fill levels to 0.0..=100.0 blended toward white, and warns HATCHES while falling back to solid fill for patterned/hatched fills (`FillKind::Pattern`).
- [plot.rs:Plot::flush], [plot.rs:Plot::line_to], [plot.rs:Plot::arc], [plot.rs:Plot::wedge], [plot.rs:Plot::line_type_op], [plot.rs:Plot::attribute_op], and [plot.rs:Plot::finish] Turn single-element pen-down runs into 1.0-unit dots and close runs ending at their start; ignore non-finite moves; clamp arc/wedge sweeps (`-32768..=32767` / `-360..=360`) and reject zero/non-finite radii; ignore out-of-range `LT`/`UL`/`SC` parameters and clamp `LA` miter limit to `1.0..=32767.0`; emit `PAGES` only when `shapes.len()` grows after the first `PG`/`FR`.
- [plot.rs:Plot::warn] Deduplicates repeated warning strings in self.warnings (except the unknown-instruction count appended by [plot.rs:Plot::finish]).
- [write.rs:check_region] Rejects regions whose normalized bounds (region.abs()) have non-finite coordinates, width() <= 0.0, or height() <= 0.0 with Err("the export region is empty").
- [write.rs:export_regions] Validates TOLERANCE_RANGE.contains(&opts.tolerance) (0.01..=10.0) and opts.pens.len() <= MAX_PENS (255), returning Err otherwise; strips hidden, non-printing, template, and zero-opacity layers and non-clipping guides via [write.rs:plotted] before baking effects.
- [write.rs:export_regions] Bounds each region by `+/-MAX_COORD / PLU_PER_PT` around `opts.origin` (warning `OUT_OF_RANGE` when art in the region exceeds it), converts document points to integer plotter units (`PLU_PER_PT = 1016.0 / 72.0`, y-up) clamped to `[-MAX_COORD, MAX_COORD]`, deduplicates consecutive identical coordinates, drops polylines with fewer than 2 points, and warns `PAST_CLASSIC_RANGE` in `Version::Hpgl` if any point leaves `CLASSIC_RANGE` (`-32_768..=32_767`).
- [write.rs:assign_pens] Shares one pen numbering across all regions in export_regions; limits pens to MAX_PENS (255), mapping any additional or non-table colors to the nearest Euclidean RGB pen via [write.rs:nearest] and emitting MANY_COLORS for non-empty regions when an empty pen table exceeds MAX_PENS.
- [write.rs:reorder] Enforces a per-region `MAX_SORT_WORK` budget (`100_000` under `cfg!(test)`, `500_000_000` otherwise) shared across pens for `[write/nest.rs:outer]` and nearest-path sorting; on exhaustion, preserves paint order (still respecting `inside_first` via `[write.rs:inner_first]` when `outer` succeeded) and appends `UNNESTED`, `UNSORTED`, or `UNSORTED_INSIDE` to `setting_notes`.
- [write.rs:Walk::add] Shares a MAX_POINTS budget (100,000 under cfg!(test), 10_000_000 otherwise) across all regions in export_regions, truncating polylines and warning TOO_MANY_POINTS once reached.
- [write.rs:Walk::rings] Caps combined active clipping mask vertices at MAX_MASK_POINTS (10,000 under cfg!(test), 10_000_000 otherwise), warning MASK_POINTS and drawing clipped children unclipped by an over-budget mask; [write.rs:Walk::add] caps clipping edge tests across the plot at MAX_CLIP_TESTS (1,000,000 under cfg!(test), 200_000_000 otherwise), warning CLIP_WORK and leaving subsequent cuts unclipped once exhausted.
- [write.rs:Walk::node], [write.rs:Walk::children], [write.rs:Walk::shape], and [write.rs:Walk::symbol] Enforce `crate::MAX_NEST` recursion depth on live nodes and symbols (warning `TOO_DEEP`), `MAX_GENERATED` (`1_000` under `cfg!(test)`, `vectorcraft_doc::live::MAX_GENERATED` otherwise) on expanded live art (warning `LIVE_LEFT_OUT`), and `vectorcraft_doc::MAX_SYMBOL_NODES` via `vectorcraft_doc::charge_symbol_art` in `Walk::symbol` (warning `SYMBOLS_LEFT_OUT`); skip invisible/zero-opacity/guide/template/out-of-region nodes, hide clipped children when `clip_outline` returns `None`, and pick topmost stroke else fill in `Walk::shape` (warning `STROKE_LOOK`).
- [write.rs:plots_nothing] Returns `true` for zero-opacity nodes, non-printable layers, images/meshes without Crop Marks or Vector Halftone dots (for meshes, when all points have `opacity <= 0.0`), and paths/compound paths without appearance effects, `top_stroke`, or `top_fill`.
- [write.rs:Version::from_id] Trims input and matches id() or label() case-insensitively; [write.rs:Origin::from_id] trims input and matches id() case-insensitively.
- [write/clip.rs:Region::new] Filters out rings with fewer than 3 points and returns None if no valid ring remains so Region always has at least one ring and valid bounds.
- [write/clip.rs:Region::cut] Enforces a caller-supplied u64 work budget via [write/clip.rs:spend] (checked_sub), returning None when exhausted; costs edges per overlapping segment plus edges.saturating_mul(2) per sub-segment midpoint test.
- [write/clip.rs:Region::cut] Emits only polylines with at least 2 points (via [write/clip.rs:flush]), joins consecutive inside segments within distance 1e-9, and stitches closed input polylines (line.len() > 2 && line.first() == line.last()) when the first and last output endpoints are within 1e-9.
- [write/clip.rs:Region::crossings] Restricts edge intersection parameters t strictly to (1e-12, 1.0 - 1e-12), sorted with f64::total_cmp and deduplicated within 1e-12; [write/clip.rs:intersect] rejects near-parallel denominators and requires t, u in 0.0..=1.0.
- [write/clip.rs:Region::on_edge] Treats points within Euclidean distance <= 1e-6 of any ring edge as inside in [write/clip.rs:Region::contains], otherwise evaluating NonZero or EvenOdd winding.
- [write/nest.rs:closed] Defines a closed path strictly as p.len() > 3 && p.first() == p.last().

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-cad`
