# crates/effects/src/stroke

## Overview
`crates/effects/src/stroke` implements pure geometric and path-processing primitives for stroke evaluation in `vectorcraft-effects`, covering arrowheads (`arrow.rs`), arc-length dash and dot pattern generation (`dash.rs`), along/across stroke gradient slicing and `GradientMesh` generation (`gradient.rs`), stroke writer representations and boolean-cleaned stroke regions (`outline.rs`), and variable-width stroke flattening, sampling, caps/joins, and cubic Bezier outline fitting (`width.rs`). All modules operate with explicit safety, precision, and sampling budgets and produce no external side effects.

## Interface
- [arrow.rs:Arrow] struct describing a placed arrowhead (`kind`, `outline`, `tip`, `dir`, `inset`).
- [arrow.rs:pieces] pub(super) fn placing start/end arrowheads on open first/last subpaths and trimming the path in tip-aligned mode.
- [arrow.rs:trims] pub(super) fn returning `(start_inset, end_inset)` for trimming the stroke under tip-aligned arrowheads.
- [dash.rs:Dot] struct representing a zero-length dash (`at`, `dir`, `t`).
- [dash.rs:Dashed] struct holding dashed open subpaths (`path`), subpath-length fractions (`spans`), and zero-length dots (`dots`).
- [dash.rs:dash] pub fn applying a `Dash` pattern to a `BezPath`, returning `Option<Dashed>`.
- [dash.rs:dash_kept] pub fn applying a `Dash` pattern while retaining only dashes/dots on segments accepted by `keep`.
- [dash.rs:dot_outline] pub fn generating filled dot outlines (round discs or oriented squares) for `Dot` entries under `LineCap`.
- [gradient.rs:MAX_MESH_STOPS] pub(crate) const = 1024 maximum gradient stops retained by `gradient_meshes`.
- [gradient.rs:MAX_MESH_POINTS] pub(crate) const = 1 << 20 soft maximum points per `GradientMesh` produced by `gradient_meshes`.
- [gradient.rs:widest_ahead] pub(super) fn computing sliding-window maximum rib reach ahead of each point along a subpath.
- [gradient.rs:Slice] struct for one linear gradient slice (`shape`, `from`, `to`, `span`).
- [gradient.rs:Slice::paint] pub fn(&self, unrolled: &Gradient) -> Paint building paint for a gradient slice.
- [gradient.rs:gradient_slices] pub fn generating clipped-ready gradient slices along or across a stroked `BezPath`.
- [gradient.rs:WrittenSlices] struct holding the combined `clip` outline and painted `slices` for file writers.
- [gradient.rs:written_slices] pub fn building `WrittenSlices` from a path's stroke outlines when `st.path_gradient()` is present.
- [gradient.rs:gradient_meshes] pub fn generating `GradientMesh` patches for Outline Stroke along or across a path.
- [gradient.rs:rib_pieces] pub(crate) fn partitioning `n` ribs into overlapping index ranges of at most `per_mesh` ribs (`>= 2`).
- [outline.rs:OUTLINE_TOL] pub const f64 = 0.01
- [outline.rs:Written] pub struct with fields `shape: WrittenShape`, `side: Option<StrokeAlign>`
- [outline.rs:Written::reach] pub fn(&self, st: &StrokeLayer, path_bounds: Rect) -> Rect
- [outline.rs:WrittenShape] pub enum { Stroke { width: f64 }, Fill(Vec<BezPath>) }
- [outline.rs:is_plain] pub fn(st: &StrokeLayer) -> bool
- [outline.rs:for_writer] pub fn(bp: &BezPath, st: &StrokeLayer) -> Written
- [outline.rs:outline_region] pub fn(path: &PathData, rule: FillRule, st: &StrokeLayer) -> PathData
- [width.rs:width_outline] pub fn(bp: &BezPath, width: f64, profile: &WidthProfile, st: &StrokeLayer, tol: f64) -> BezPath
- [width.rs:width_outline_near] pub(super) fn(bp: &BezPath, width: f64, profile: &WidthProfile, st: &StrokeLayer, tol: f64, near: Rect) -> Option<BezPath>
- [width.rs:outline_spans] pub(super) fn(bp: &BezPath, spans: &[(f64, f64)], width: f64, profile: &WidthProfile, st: &StrokeLayer, tol: f64) -> BezPath
- [width.rs:left] pub(super) fn(t: Vec2) -> Vec2
- [width.rs:Flat] pub(super) struct with pub(super) fields `pts`, `corner`, `seg_of`, `param`
- [width.rs:flatten] pub(super) fn(segs: &[PathSeg], closed: bool, tol: f64) -> Flat
- [width.rs:length] pub(super) fn(pts: &[Point], closed: bool) -> f64
- [width.rs:split_at] pub(super) fn(flat: &Flat, closed: bool, marks: &[f64], segs: &[PathSeg]) -> (Vec<Point>, Vec<bool>, Vec<Vec2>)

## Invariants
- [arrow.rs:pieces] Arrowheads are only placed on the start of the first subpath and end of the last subpath when those subpaths are open, and path trimming occurs only when `st.arrow_align == ArrowAlign::Tip` ([arrow.rs:trims]).
- [arrow.rs:inset] Head inset is clamped to at least `cap` (or `back - ring(hw) + cap` for hollow rings) so stroke caps stay behind the tip and out of hollow interiors.
- [arrow.rs:ring_polygon] Hollow polygon rings reverse the inner contour winding relative to the outer contour for non-zero fill rules.
- [dash.rs:dash_kept] Returns `None` if any dash entry is negative or non-finite, `offset` is non-finite, no entry exceeds `MIN_ENTRY` (`1e-6`), the effective period is non-finite, estimated dashes exceed `MAX_DASHES` (`200_000.0`), estimated steps exceed `MAX_STEPS` (`20_000_000.0`), or the `MAX_STEPS as usize` walk budget in [dash.rs:dash_subpath] is exhausted.
- [dash.rs:dash_kept] Odd-length dash patterns are doubled so dashes and gaps alternate across periods.
- [dash.rs:Plan::fitted] When `align_corners` is enabled, closed subpaths rotate to start at their first kink, runs `<= MIN_RUN` (`1e-6`) stay unscaled, and longer runs scale to an integer number of periods (`>= 1.0`).
- [dash.rs:dash_subpath] Deduplicates dots within `1e-6` distance ([dash.rs:push_dot] and closed-subpath wrap), merges a dash crossing a closed subpath's start/end, and keeps a single full-loop dash closed.
- [gradient.rs:strips] Returns empty when aligned half-width `hw` is non-positive or non-finite, clamps flattening tolerance to `>= 1e-4`, and skips subpaths with `0` points or total length `<= 1e-12`.
- [gradient.rs:gradient_meshes] Fits gradients to at most `MAX_MESH_STOPS` (`1024`) stops and splits strips via [gradient.rs:rib_pieces] into `>= 2`-rib pieces sharing boundary ribs so meshes meet without gaps within `MAX_MESH_POINTS` (`1 << 20`) per mesh when `us.len() + 2` fits.
- [gradient.rs:written_slices] Applies `SLICE_GROW` (`0.25`) overlap only when all gradient stops have `opacity >= 1.0`, using `0.0` overlap for translucent gradients.
- [gradient.rs:polygon] Caps mitered outward growth at `4.0 * grow` and returns an empty `BezPath` if fewer than 3 non-degenerate vertices remain.
- [gradient.rs:Slice::paint] Falls back to a unit horizontal end offset (`from + Vec2::new(1.0, 0.0)`) when `from.distance(to) <= 1e-9`.
- [outline.rs:outline_region] Returns empty `PathData::default()` when `!(st.width > 0.0 && st.width.is_finite())` or `path.is_empty()`.
- [outline.rs:for_writer] Returns `WrittenShape::Stroke { width: st.width }` with `side: None` when `is_plain(st)` holds; sets `side: Some(st.align)` only when `st.align != StrokeAlign::Center && is_closed(bp)`; strips empty `BezPath`s from `WrittenShape::Fill`.
- [outline.rs:Written::reach] Clamps miter factor to `miter_limit.max(1.0)` for `LineJoin::Miter` when inflating `path_bounds`.
- [width.rs:Ctx::new] Clamps flattening/outline tolerance to `tol.max(1e-4)`.
- [width.rs:width_outline_near] Returns `None` if any subpath is closed, any flattened segment length is non-finite, or no segments are omitted.
- [width.rs:flatten] Deduplicates consecutive points and closed seam endpoints within `1e-9` and enforces monotone segment parameter `t` in `[0.0, 1.0]`.
- [width.rs:densify] Caps per-segment adaptive subdivision at `MAX_SAMPLES = 64` (base `SAMPLES = 2`, `BEND = 0.05`) and bounds total segment samples by `(4096 / ts.len().max(1)).max(1)`.
- [width.rs:Ctx::subpath] Clamps profile width factors to `>= 0.0` and skips subpaths with flattened length `<= 1e-12`.
- [width.rs:Ctx::arc] Clamps round join arc step count to `1..=256`.
- [width.rs:cap_points] Clamps round cap step count to `8..=256`.
- [width.rs:polygon] Aborts contour construction if any point coordinate is non-finite and merges consecutive or seam points within `1e-9`.
- [width.rs:smooth_run] Clamps tolerance to `tol.max(1e-6)` and passes `tol * 0.1` to `fit_cubics_through`.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-effects`
