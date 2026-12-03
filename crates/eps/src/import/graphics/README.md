# crates/eps/src/import/graphics

## Overview
`crates/eps/src/import/graphics` is organized into five modules on `Interp<'_>` and supporting state/output structures:
- `ops.rs`: PostScript graphics state, path, and painting operator dispatch (`[ops.rs:graphics_op]`, `[ops.rs:shfill]`, `[ops.rs:replace_path_with_stroke_outline]`, `[ops.rs:transform_point]`).
- `paint.rs`: Color space resolution, pattern/tiling instantiation, gradient shading conversion, PostScript function evaluation, isolated sub-drawing (`[paint.rs:draw_apart]`), and full-clip shading collapse (`[paint.rs:collapse]`).
- `path.rs`: PostScript path construction, user-path and form execution, transform/gsave/grestore helpers, filling/stroking, and clipping operators on `Interp`.
- `state.rs`: Color space (`[state.rs:Space]`), graphics state (`[state.rs:GState]`), tiling (`[state.rs:Tiling]`), and output node/clip/group accumulation (`[state.rs:Out]`).
- `strips.rs`: Post-import merging of abutting constant-color parallelogram strips into linear gradients (`[strips.rs:merge_strips]`).

No file I/O, network, or OS calls occur; side effects are confined to mutating interpreter/output state, emitting warnings, and updating a test-only thread-local counter.

## Interface
- [ops.rs:graphics_op] pub fn Interp::graphics_op(&mut self, op: Op) -> Res
- [paint.rs:tilings_compared] #[cfg(test)] pub(crate) fn tilings_compared() -> u64
- [paint.rs:space_of] pub(in super::super) fn Interp::space_of(&mut self, o: &Obj, depth: u32) -> Res<Space>
- [paint.rs:set_space] pub(super) fn Interp::set_space(&mut self, o: Obj) -> Res
- [paint.rs:set_comps] pub(super) fn Interp::set_comps(&mut self, comps: Vec<f64>) -> Res
- [paint.rs:set_process] pub(super) fn Interp::set_process(&mut self, space: Space, name: &str, comps: Vec<f64>) -> Res
- [paint.rs:paint_of] pub fn Interp::paint_of(&mut self, space: &Space, comps: &[f64]) -> Res<Paint>
- [paint.rs:tint_color] pub fn Interp::tint_color(&mut self, alt: &Space, tint: &Obj, comps: &[f64]) -> Res<Color>
- [paint.rs:current_rgb] pub(super) fn Interp::current_rgb(&self) -> [f32; 3]
- [paint.rs:set_pattern] pub(super) fn Interp::set_pattern(&mut self, base: Option<Rc<Space>>) -> Res
- [paint.rs:draw_apart] pub fn Interp::draw_apart(&mut self, frame: Rect, draw: impl FnOnce(&mut Self) -> Res) -> Res<Vec<Arc<Node>>>
- [paint.rs:gradient] pub(super) fn Interp::gradient(&mut self, sh: &DictRef, m: Affine) -> Res<Option<GradientPaint>>
- [paint.rs:eval] pub fn Interp::eval(&mut self, f: &Obj, x: &[f64], depth: u32) -> Res<Vec<f64>>
- [paint.rs:shading_extent] pub(super) fn shading_extent(sh: &DictRef, m: Affine, area: Rect) -> Option<Vec<Point>>
- [paint.rs:polygon] pub(super) fn polygon(pts: &[Point]) -> kurbo::BezPath
- [paint.rs:is_mesh] pub(super) fn is_mesh(sh: &DictRef) -> bool
- [paint.rs:collapse] pub(crate) fn collapse(nodes: &mut [Arc<Node>], shadings: &HashSet<NodeId>)
- [path.rs:Interp::xf]
- [path.rs:Interp::scale]
- [path.rs:Interp::user_point]
- [path.rs:Interp::gsave]
- [path.rs:Interp::grestore]
- [path.rs:Interp::grow]
- [path.rs:Interp::spend_elements]
- [path.rs:Interp::move_to]
- [path.rs:Interp::line_to]
- [path.rs:Interp::arc]
- [path.rs:Interp::arct]
- [path.rs:Interp::rects]
- [path.rs:Interp::fill_path]
- [path.rs:Interp::stroke_path]
- [path.rs:Interp::stroke_layer]
- [path.rs:Interp::path_for_all]
- [path.rs:Interp::user_path]
- [path.rs:Interp::paint_user_path]
- [path.rs:Interp::upath]
- [path.rs:Interp::exec_form]
- [path.rs:Interp::take_path]
- [path.rs:Interp::clip_with]
- [path.rs:Interp::clip_bounds]
- [state.rs:Space]
- [state.rs:Space::n]
- [state.rs:Space::initial]
- [state.rs:process]
- [state.rs:GState]
- [state.rs:Out]
- [state.rs:Out::new]
- [state.rs:Out::warn]
- [state.rs:Out::begin_group]
- [state.rs:Out::end_group]
- [state.rs:Out::chain]
- [state.rs:Out::push]
- [state.rs:Out::fill]
- [state.rs:Out::stroke]
- [state.rs:Out::clip]
- [state.rs:Tiling]
- [state.rs:tiling_hash]
- [state.rs:turn]
- [state.rs:ccw_turn]
- [strips.rs:merge_strips]

## Invariants
- [ops.rs:replace_path_with_stroke_outline] Drops dash patterns unless period > 0.0 and periods < MAX_DASHES, clamps stroke tolerance to [1e-4, 1.0], spends input/dash/outline element budgets, and fails with PsError::Limit if outline.elements().len() >= MAX_PATH.
- [ops.rs:transform_point] Rejects singular matrices (determinant.abs() < 1e-12) with PostScript undefinedresult (same check in InvertMatrix and PathBBox in [ops.rs:graphics_op]).
- [ops.rs:graphics_op] Enforces MAX_DASH_ENTRIES and finite non-negative dash lengths in SetDash, MAX_GSAVE saved clips in ClipSave, non-empty/current-point requirements in CurveTo/RCurveTo/PathBBox, Mark presence in SetUCacheParams, and charges element/memory/op budgets on GStateNew/CurrentGState/SetGState/CurrentDash/SetDash/Clip/EoClip/ClipSave/PathBBox.
- [ops.rs:shfill] No-ops when self.g.null is true, skips non-mesh shadings whose clipped polygon has fewer than 3 points, and records the drawn node ID in self.out.shadings only when extent is None (full-clip shading).
- [paint.rs:space_of] Caps color space recursion at depth <= 4 (limitcheck), Separation/DeviceN ink count at <= MAX_INKS (limitcheck), and Indexed hival within 0.0..=MAX_HIVAL as f64 (rangecheck).
- [paint.rs:eval_inner] Caps function evaluation at depth <= 8 and visits <= MAX_FUNCTION_VISITS (checking array length before cloning), returning limitcheck and spending FUNCTION_OPS per visited node.
- [paint.rs:linear_points] Caps traversal at depth <= 8, visits <= 2 * (MAX_STITCH_STOPS + 1), sampled size in 1.0..=MAX_STITCH_STOPS with finite Domain/Encode (e1 != e0), and Type 3 Functions length <= MAX_STITCH_STOPS + 1 before copying; [paint.rs:gradient] falls back to SHADING_SAMPLES when points exceed MAX_STITCH_STOPS (inserting hard-stop at `t - 1e-9` when stitched non-Type-0 color changes) and clamps radial radii (r0 >= 0.0, r1 >= 1e-6).
- [paint.rs:tiling] Requires 4-element BBox, finite `XStep`/`YStep` with `.abs()` in (1e-9, LIMIT), caps nesting at self.out.apart < MAX_APART (falling back to 50% gray), and skips caching tiles with NaN coordinates (!tile.is_nan()).
- [paint.rs:shading_extent] Requires finite non-singular matrix (determinant.abs() >= 1e-12 and finite coeffs) and positive area dimensions, bounds radial polygonization (`!e0 && !e1 && r0 <= 0.0 && r1 > 0.0`) side count to [64, MAX_RING] using RING_TOLERANCE = 0.01, and returns None when unclipped.
- [paint.rs:draw_apart] Restores saved graphics/output state and decrements self.out.apart even if draw returns Err, then nests clips via vectorcraft_doc::clipnest::nest and collapses full-clip shadings via [paint.rs:collapse].
- [path.rs:Interp::gsave] Rejects saving when self.saved.len() >= MAX_GSAVE (PsError::Limit) and charges path memory via self.alloc.
- [path.rs:Interp::grow] and [path.rs:Interp::rects] Enforce path element counts below MAX_PATH (PsError::Limit).
- [path.rs:Interp::user_point] and [path.rs:Interp::user_elements] Require current point in user_point (`nocurrentpoint`) and |xf.determinant()| >= 1e-12, returning PsError::Ps("undefinedresult", ...) for singular transforms.
- [path.rs:Interp::line_to] Requires a current point (self.g.cur.is_some()), returning nocurrentpoint otherwise; [path.rs:Interp::move_to] collapses consecutive MoveTo elements.
- [path.rs:Interp::spend_elements], [path.rs:Interp::stroke_layer], [path.rs:Interp::path_for_all], [path.rs:Interp::user_path], [path.rs:Interp::rects], and [path.rs:Interp::clip_bounds] Charge path/dash/clip element counts against the interpreter operation budget via spend/spend_elements (user_path encoded ops support 0..12 and repeat >= 32).
- [path.rs:Interp::stroke_layer] Clamps miter_limit to 1.0..=500.0 and falls back to HAIRLINE when scaled width is <= 0.0 or non-finite.
- [path.rs:Interp::arc] and [path.rs:Interp::arct] Clamp arc sweep to [-4*TAU, 4*TAU] radians with flattening tolerance >= 1e-9; arct falls back to a straight line to `p1` when lengths/cross-product < 1e-12 or `r <= 0.0`.
- [path.rs:Interp::fill_path] and [path.rs:Interp::stroke_path] No-op on empty path, `self.g.null`, or missing paint (outside mesh fills); `fill_path` restores `self.g.clips` after mesh patterns.
- [path.rs:Interp::clip_with] Caps active clips at MAX_NEST and emits a warning via deep_clips() if exceeded.
- [path.rs:Interp::paint_user_path] and [path.rs:Interp::exec_form] Truncate self.saved back to depth and call grestore() after execution regardless of errors.
- [state.rs:Space::n] and [state.rs:Space::initial] Clamp Inks component counts to at least 1 (names.len().max(1)); initial sets Cmyk to `[0,0,0,1]`, Inks to `1.0`, others to `0.0`.
- [state.rs:process] Clamps finite process color components to 0.0..=1.0 (defaulting missing/non-finite components to 0.0) and returns None for non-process color spaces.
- [state.rs:tiling_hash] Normalizes -0.0 to +0.0 before hashing float bits so equal values hash identically.
- [state.rs:Out::begin_group] and [state.rs:Out::end_group] Cap active group nesting at MAX_NEST, tracking excess depth in too_deep and emitting a deduplicated warning via [state.rs:Out::warn].
- [state.rs:Out::chain] Merges clip and group chains in ascending Clip::id order.
- [state.rs:Out::push] Enforces node count (< MAX_NODES), element budget (<= MAX_DRAWN via saturating_add), and finite bounds (sane: finite and abs() <= LIMIT), dropping invalid nodes with a warning and returning None.
- [state.rs:Out::stroke] Only merges a stroke onto the previous filled node when the BezPath and clip/group id chain match.
- [state.rs:Out::clip] Drops clips with <= 6 path elements that cover self.frame within 0.5 via vectorcraft_geom::hit::polygon_covers_rect.
- [strips.rs:run_at] and [strips.rs:merge_strips] Only merge runs of >= MIN_STRIPS (6) non-thin strips (capped at MAX_STITCH_STOPS, at most 1 leading thin strip) sharing the same clip-id chain, overprint, color model, abutting edges within EPS (0.01), `hi - lo > 0.0`, and per-component color delta <= MAX_STEP (0.08).
- [strips.rs:strip_of] Restricts merge candidates to non-live, non-clipping-path, non-guide Path nodes (`clipping: false, guide: false, live: None`) with a single visible, opaque (1.0), normal-blend, effect-free solid process-color (RGB/CMYK/Gray) fill and 4 straight vertices forming a parallelogram within EPS.
- [strips.rs:Axes::of] Requires non-degenerate basis vectors (w.hypot() > EPS and |det| >= 1e-9 * w.hypot() * v.hypot()).
- [strips.rs:simplify] and [strips.rs:on_line] Only elide intermediate gradient stops that stay within TOLERANCE (0.5 / 255.0) of linear interpolation per component.
- [strips.rs:run_at] Sets `covers_clip` (consumed by [strips.rs:merge_strips] into `shadings`) only when all vertices and control points of the innermost clip path lie within the run bounds.

## Side Effects
- [ops.rs:graphics_op] Mutates interpreter graphics state (self.g, self.saved, self.stack), charges operation/memory budgets, and emits fills, strokes, clips, and shading IDs into self.out (including [ops.rs:shfill] updating self.out.shadings).
- [paint.rs:paint_of] Registers newly resolved spot inks in self.out.spots and self.out.spot_colors and executes tint procedures on `self.stack` ([paint.rs:space_of] and [paint.rs:tint_color]).
- [paint.rs:tiling] Appends new PatternDef entries to self.out.doc.patterns, inserts cache keys into self.out.tilings, and emits NESTED_PATTERNS warnings via self.out.warn.
- [paint.rs:gradient] Emits UNKNOWN_SHADINGS warnings via self.out.warn; [paint.rs:eval_inner] spends `FUNCTION_OPS` and emits UNKNOWN_FUNCTIONS warnings via self.out.warn; [paint.rs:collapse] mutates the passed `nodes` slice in place.
- [paint.rs:TILINGS_COMPARED] Under #[cfg(test)], [paint.rs:tiling] increments the thread-local Cell TILINGS_COMPARED on each tiling cache entry comparison.
- [path.rs:Interp::gsave] / [path.rs:Interp::grestore] / [path.rs:Interp::move_to] / [path.rs:Interp::clip_with] / [state.rs:Out::push] / [strips.rs:merge_strips] Mutate `self.g` (`path`, `cur`, `start`, `ctm`, `clips`), `self.saved`, `self.stack`, `self.alloc`/`spend*`, `self.out` (`drawn`, `groups`, `next_clip`, `too_deep`, `merge`, `elements`, `cmyk`, `rgb`, `doc`), and in `merge_strips` mutate `drawn` and `shadings` in place.

## Verification
- Run: `cargo test -p vectorcraft-eps`
