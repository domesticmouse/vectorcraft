# crates/engine/src/cmd/draw2

## Overview
`crates/engine/src/cmd/draw2` implements the 16 `path.*` interactive path-drawing and path-editing commands for `vectorcraft-engine`. `[commands.rs:specs]` registers the command specifications. `[common.rs:points_param]`, `[common.rs:samples_param]`, `[common.rs:size_profile]`, `[common.rs:target_paths]`, `[common.rs:fill_targets]`, and `[common.rs:replace_with_pieces]` provide shared JSON parameter/bounds validation, pen-input extraction (`[common.rs:Sample]`, `[common.rs:PenRecord]`), target resolution, and document geometry helpers. `[anchors.rs:curvature]`, `[anchors.rs:curvature_edit]`, `[anchors.rs:remove_anchor]`, `[anchors.rs:remove_anchors]`, `[anchors.rs:convert_anchor]`, and `[anchors.rs:reshape_segment]` handle curvature and anchor/segment editing. `[cut.rs:split]`, `[cut.rs:knife]`, `[cut.rs:erase_region]`, and `[cut.rs:erase_segments]` implement path cutting and erasing while respecting clipping masks and stacking constraints. `[freehand.rs:freehand]`, `[freehand.rs:freehand_brushed]`, `[freehand.rs:blob]`, `[quickpen.rs:quick_pen]`, and `[quickpen.rs:quick_pen_length]` implement freehand/brush drawing, blob brush merging, and quick pen drawing. `[smooth.rs:smooth_region]` and `[smooth.rs:join_scrub]` provide path smoothing and scrub-based trim/join operations on in-memory `Session` paths and selections.

## Interface
- [commands.rs:specs] pub fn specs() -> Vec<CommandSpec> returning CommandSpec definitions for path.freehand, path.curvature, path.curvatureEdit, path.quickPen, path.quickPenLength, path.removeAnchor, path.removeAnchors, path.convertAnchor, path.reshapeSegment, path.split, path.knife, path.eraseRegion, path.eraseSegments, path.smoothRegion, path.joinScrub, and path.blob
- [anchors.rs:curvature] pub(super) fn curvature(s: &mut Session, p: &Value) -> Result<Value>
- [anchors.rs:curvature_edit] pub(super) fn curvature_edit(s: &mut Session, p: &Value) -> Result<Value>
- [anchors.rs:remove_anchor] pub(super) fn remove_anchor(s: &mut Session, p: &Value) -> Result<Value>
- [anchors.rs:remove_anchors] pub(super) fn remove_anchors(s: &mut Session, _: &Value) -> Result<Value>
- [anchors.rs:following_anchors] pub(in crate::cmd) fn following_anchors(shape: &[(usize, bool)], removed: &[(usize, usize)]) -> BTreeSet<(usize, usize)>
- [anchors.rs:remove_anchors_of] pub(in crate::cmd) fn remove_anchors_of(d: &mut Document, sel: &mut Selection, emptied: &mut Beside, id: NodeId, anchors: Vec<(usize, usize)>, curvature: bool) -> Result<bool>
- [anchors.rs:convert_anchor] pub(super) fn convert_anchor(s: &mut Session, p: &Value) -> Result<Value>
- [anchors.rs:reshape_segment] pub(super) fn reshape_segment(s: &mut Session, p: &Value) -> Result<Value>
- [common.rs:Sample] pub(super) struct Sample with pub(super) pt: Point and private pen fields (pressure, tilt, rotation, wheel)
- [common.rs:PenRecord] pub(super) struct PenRecord with pub(super) methods of_samples, of, is_empty, extended, reversed, write
- [common.rs:SIZES] pub(super) const SIZES: (f64, f64) = (0.1, 1000.0)
- [common.rs:SIZE_VARIATIONS] pub(super) const SIZE_VARIATIONS: (f64, f64) = (0.0, 1000.0)
- [common.rs:MAX_INPUT] pub(super) const MAX_INPUT: f64 = 1e9
- [common.rs:points_param] pub(super) fn points_param(p: &Value, key: &str, cmd: &str) -> Result<Vec<Point>>
- [common.rs:samples_param] pub(super) fn samples_param(p: &Value, key: &str, cmd: &str) -> Result<Vec<Sample>>
- [common.rs:point_entry] pub(super) fn point_entry(v: &Value, cmd: &str) -> Result<Point>
- [common.rs:ranged] pub(super) fn ranged(p: &Value, key: &str, default: f64, range: (f64, f64), cmd: &str) -> Result<f64>
- [common.rs:size_profile] pub(super) fn size_profile(p: &Value, samples: &[Sample], cmd: &str) -> Result<Option<(PressureProfile, f64)>>
- [common.rs:pressure_region] pub(super) fn pressure_region(spine: &PathData, size: f64, variation: f64, prof: &PressureProfile) -> Result<PathData>
- [common.rs:subpath_len] pub(super) fn subpath_len(sp: &SubPath) -> f64
- [common.rs:within_input_bound] pub(super) fn within_input_bound(q: Point) -> bool
- [common.rs:usize_req] pub(super) fn usize_req(p: &Value, key: &str, cmd: &str) -> Result<usize>
- [common.rs:usize_opt] pub(in super::super) fn usize_opt(p: &Value, key: &str, cmd: &str) -> Result<Option<usize>>
- [common.rs:path_mut] pub(super) fn path_mut(d: &mut Document, id: NodeId) -> Result<&mut PathData>
- [common.rs:path_of] pub(super) fn path_of(d: &Document, id: NodeId) -> Result<(PathData, FillRule)>
- [common.rs:dist_to_polyline] pub(super) fn dist_to_polyline(pts: &[Point], q: Point) -> f64
- [common.rs:poly_bounds] pub(super) fn poly_bounds(pts: &[Point], pad: f64) -> Rect
- [common.rs:brush_region] pub(super) fn brush_region(pts: &[Point], size: f64) -> PathData
- [common.rs:target_paths] pub(super) fn target_paths(doc: &Document, sel: &Selection, area: Rect) -> Vec<NodeId>
- [common.rs:has_fill] pub(super) fn has_fill(n: &Node) -> bool
- [common.rs:has_painted_stroke] pub(super) fn has_painted_stroke(n: &Node) -> bool
- [common.rs:has_painted_ancestor_stroke] pub(super) fn has_painted_ancestor_stroke(doc: &Document, id: NodeId) -> bool
- [common.rs:fill_targets] pub(super) fn fill_targets(doc: &Document, sel: &Selection, area: Rect, open_fills: bool) -> Result<Vec<(NodeId, PathData, FillRule)>>
- [common.rs:set_geometry] pub(in super::super) fn set_geometry(d: &mut Document, id: NodeId, pd: PathData) -> Result<()>
- [common.rs:sibling_with] pub(super) fn sibling_with(d: &mut Document, id: NodeId, pd: PathData) -> Result<Node>
- [common.rs:center_strokes] pub(in super::super) fn center_strokes(d: &mut Document, id: NodeId)
- [common.rs:replace_with_pieces] pub(in super::super) fn replace_with_pieces(d: &mut Document, cut: &mut Beside, id: NodeId, pieces: Vec<PathData>) -> Result<Vec<NodeId>>
- [common.rs:ids_json] pub(in super::super) fn ids_json(ids: &[NodeId]) -> Value
- [common.rs:stroke_paint] pub(super) fn stroke_paint(s: &Session) -> Paint
- [common.rs:path_kind] pub(super) fn path_kind(path: PathData) -> NodeKind
- [cut.rs:components] pub(in super::super) fn components(pd: &PathData) -> Vec<PathData> — splits a filled path into connected outer-contour-with-holes PathData pieces
- [cut.rs:erase_outline] pub(in super::super) fn erase_outline(pd: &PathData, step: f64, remove: &dyn Fn(Point) -> bool) -> Option<Vec<PathData>> — cuts stretches where `remove` holds from an outline path
- [cut.rs:split] pub(super) fn split(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.split" (Scissors)
- [cut.rs:knife] pub(super) fn knife(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.knife" (Knife)
- [cut.rs:erase_region] pub(super) fn erase_region(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.eraseRegion" (Eraser)
- [cut.rs:erase_segments] pub(super) fn erase_segments(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.eraseSegments" (Path Eraser)
- [freehand.rs:freehand] pub(super) fn freehand(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.freehand"
- [freehand.rs:freehand_brushed] pub(crate) fn freehand_brushed(s: &mut Session, p: &Value, brush_name: Option<&str>) -> Result<Value> — freehand stroke creation, extension, connection, and section redrawing with optional brush application
- [freehand.rs:blob] pub(super) fn blob(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.blob" (Blob Brush)
- [quickpen.rs:quick_pen] pub(super) fn quick_pen(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.quickPen"
- [quickpen.rs:quick_pen_length] pub(super) fn quick_pen_length(s: &mut Session, p: &Value) -> Result<Value> — command handler for "path.quickPenLength"
- [smooth.rs:smooth_region] pub(super) fn smooth_region(s: &mut Session, p: &Value) -> Result<Value> (command "path.smoothRegion")
- [smooth.rs:join_scrub] pub(super) fn join_scrub(s: &mut Session, p: &Value) -> Result<Value> (command "path.joinScrub")

## Invariants
- [anchors.rs:curvature] Requires a non-empty `points` array; if a newly created path has neither stroke nor fill paint, sets stroke to `Paint::solid(Color::BLACK)`.
- [anchors.rs:curvature_edit] Requires finite `x` and `y` when supplied; rejects `Extend` and `Close` on already closed subpaths (`sp.closed`), requires at least 3 anchors for `Close`, and updates selection to `[id]` with direct-selected anchor `[(si, ai)]`.
- [anchors.rs:remove_anchors_of] Sorts `(subpath, anchor)` pairs in descending order and deduplicates before removing so earlier indices stay valid; retains only subpaths with `anchors.len() >= 2` and removes the node via `Beside` when `path.is_empty()`.
- [anchors.rs:remove_anchors] Requires at least one non-empty direct-selected anchor set on a `NodeKind::Path` node; `[anchors.rs:following_anchors]` assumes `removed` is sorted ascending without duplicates.
- [anchors.rs:convert_anchor] Requires `x` and `y` to be passed together and satisfy `within_input_bound`; only sets smooth handles when `t.distance(a.p) > 1e-9` (otherwise retracts handles), or delegates to `curvature_smooth` when `to == "smooth"` without coordinates.
- [anchors.rs:reshape_segment] Clamps `t` to `0.05..=0.95` and requires finite `(dx, dy)` with `dv.hypot() < MAX_INPUT`.
- [common.rs:samples_param] Requires a non-empty array where array entries have at most 7 items (`2 + PEN_KEYS.len()`), finite `x`/`y`, and pen values within `PEN_RANGES` (`pressure` 0..=1, `tiltX`/`tiltY` -90..=90, `rotation` 0..=360, `wheel` 0..=1).
- [common.rs:within] Rejects `NaN` and values outside `lo..=hi` (used by `[common.rs:ranged]` with `SIZES` 0.1..=1000.0 and `SIZE_VARIATIONS` 0.0..=1000.0).
- [common.rs:stroke_pose] Preserves the previous (or first valid) bearing whenever tilt from upright is less than `UPRIGHT` (1.0 degree).
- [common.rs:within_input_bound] Requires `x` and `y` to be finite and strictly smaller than `MAX_INPUT` (`1e9`) in absolute value.
- [common.rs:path_mut] Clears `*live = None` on `NodeKind::Path` and returns `EngineError` if the node does not exist or is not a path.
- [common.rs:target_paths] Returns deduplicated, editable, non-guide `NodeKind::Path` node IDs whose control bounds intersect `area` (or have zero width/height), scoped to `sel` or the whole document when `sel` is empty.
- [common.rs:has_painted_ancestor_stroke] Stops ancestor traversal before clipping containers (`node.clips()`) and compound shapes (`node.is_compound_shape()`).
- [common.rs:set_geometry] Drops `live` shapes on paths and rebuilds `NodeKind::Compound` children as one `Node::path` per subpath with freshly allocated IDs (also in `[common.rs:sibling_with]`).
- [common.rs:replace_with_pieces] Reuses `id` for the first piece and inserts remaining pieces above it via `Beside`, or removes `id` when `pieces` is empty.
- [cut.rs:cut_subpath] Samples each segment at least K=24 and at most MAX_SAMPLES=4096 times, bisects crossings for 30 iterations, drops single-segment runs with parameter span <= 1e-4, and keeps only SubPaths with anchors.len() >= 2.
- [cut.rs:split] Requires `anchor` or `segment` and finite `t` in 0.0..=1.0; refuses splitting an open path at its endpoint; runs `center_strokes` on the split path.
- [cut.rs:knife] Requires at least 2 points, uses fixed slit width KNIFE_GAP=0.05, and only splits closed targets (`pd.is_closed()`) yielding >= 2 components.
- [cut.rs:erase_region] Refuses giving both `rect` and `points`; requires `angle` in -180.0..=180.0 and `roundness` in 1.0..=100.0; skips area targets whose intersection area is <= 1e-6.
- [cut.rs:marquee_param] Requires `rect` to be 4 finite numbers [x, y, width, height] with width > 0.0, height > 0.0, and finite x+w and y+h.
- [cut.rs:eraser_variations] Rejects modes outside ERASER_MODES and variations outside [0.0, 180.0] (angle), [0.0, 100.0] (roundness), or [0.0, SIZE_VARIATIONS.1] (size).
- [cut.rs:erase_varied] Scales calligraphic nib size by ((size + sv) / Calligraphic::RANGES[2].1).max(1.0) and clamps roundness to 1.0..=100.0 and sampling width floor to MIN_BRUSH_SIZE.
- [cut.rs:apply_plan] Pins unplaced gradients on ancestor owners before modifying geometry and updates clipping-mask nodes (`i == 0` under a clipping parent) in place rather than replacing or removing them.
- [cut.rs:erase_segments] Constrains `width` to PATH_ERASER_WIDTHS (0.001..=1000.0).
- [freehand.rs:fit_freehand] Drops consecutive points closer than (tol * 0.3).max(MIN_FIT_TOLERANCE * 0.3) while keeping the final point, and clears closing-segment handles when `closed` is true.
- [freehand.rs:freehand_brushed] Validates points with `within_input_bound`, `fidelity` in MIN_FIT_TOLERANCE..=MAX_FIT_TOLERANCE, `style` in {"pencil", "brush"}, refuses `connect` without `extend` or self-connection (`other == id`), requires a non-None stroke when `brush_name` is set, and clamps auto-close tolerance to (tol * 4.0).clamp(6.0, 400.0).
- [freehand.rs:blob] Requires `angle` in -180.0..=180.0, `roundness` in 0.0..=100.0, optional `fidelity` in MIN_FIDELITY..=100.0, non-empty swept `region`, and restricts merging (`blob_match` and `adjacent_to_topmost`) to closed, unstroked, same-fill non-guide paths intersecting with area > 1e-6 and stacked adjacently below the topmost touched target.
- [quickpen.rs:pieces] Bounds `pieces` length to MAX_PIECES=10_000, validates points with `within_input_bound`, `action` via `Stroke::parse`, and `turn` in qp::MIN_TURN..=qp::MAX_TURN.
- [quickpen.rs:quick_pen] Requires mutually exclusive `start` or `id`, refuses `subpath`/`keep` with `start`, requires target `id` to be editable, a path, and an open subpath with `keep` in 1..=anchors.len(), and assigns solid black stroke on new paths if both stroke and fill are None.
- [smooth.rs:smooth_region] Clamps `radius` to >= 0.0 and `fidelity` to [vectorcraft_tools::draw2::SMOOTH_MIN_TOLERANCE, vectorcraft_tools::draw2::SMOOTH_MAX_TOLERANCE], keeps smoothed subpaths only when changed and `anchors.len() >= 2`, and removes `id` from `sel.anchors` and `sel.segments` on edit.
- [smooth.rs:MAX_REACH_PIECES] Caps curved-segment reach-search work across all target subpaths using budget `MAX_REACH_PIECES` (1 << 17), giving each in-reach segment `share = (MAX_REACH_PIECES / in_reach.max(1)).max(1)` pieces in [smooth.rs:reach_samples].
- [smooth.rs:CORNER_PIECES] Caps `corner_places` subdivisions per cubic segment at `CORNER_PIECES` (64, minimum 4) with 60-iteration halving/doubling loop bounds.
- [smooth.rs:smooth_corners] Never marks open-path endpoints (`i == 0 || i == n - 1`) as corners; for closed paths requires finite positive total length and clamps check spans `[reach, 2.0 * reach]` to `total / 8.0`, preserving corners only where turn angle exceeds `SMOOTH_CORNER_DEG` (57.5).
- [smooth.rs:turn_between] Returns `None` when either vector length is non-finite or <= 1e-12, or when the computed angle is non-finite.
- [smooth.rs:walk] Returns `([None; 2], f64::INFINITY)` if any step distance or accumulated length becomes non-finite.
- [smooth.rs:refit_run] Preserves the input run's start/end positions and outer handles (`h_in` at start, `h_out` at end), and falls back to the input anchors if `po::simplify_with` yields fewer than 2 anchors.
- [smooth.rs:smooth_subpath] Returns `None` for subpaths with < 2 anchors, no anchors in reach, or refitted anchors within 1e-9 of the original (`same_anchors`).
- [smooth.rs:MAX_TRIM_SUBPATHS] In `trim_join`, skips crossing trim-join if total open subpaths across target paths exceeds `MAX_TRIM_SUBPATHS` (64), requires crossing endpoints within 1e-2 distance, and chooses the pair minimizing trimmed overhang length.
- [smooth.rs:join_scrub] Clamps `tolerance` to >= 0.0, returns `{"id": null}` when fewer than 2 qualifying open endpoints exist, and removes the second node from `Document` (`d.remove(idb)?`) when `ida != idb` and its `PathData` becomes empty.

## Side Effects
- [anchors.rs:curvature], [anchors.rs:curvature_edit], [anchors.rs:remove_anchor], [anchors.rs:remove_anchors], [anchors.rs:remove_anchors_of], [anchors.rs:convert_anchor], & [anchors.rs:reshape_segment] Mutate `Document` path geometry (`PathData`, clearing `live`), remove emptied paths via `Beside`, and update node/anchor/segment selections via `s.edit` / `add_look`.
- [cut.rs:split], [cut.rs:knife], & [cut.rs:apply_plan] Mutate `Session` document geometry, ancestor unplaced-gradient appearances, sibling nodes (`Beside`), stroke alignment, and anchor/node selection via `s.edit`.
- [freehand.rs:freehand_brushed] & [freehand.rs:blob] Mutate `Session` document paths, stroke pen records/brushes, and selection via `s.edit`, `insert_look`, `remove_each`, and `s.select` (temporarily overriding `s.draw_mode` for preview strokes).
- [quickpen.rs:quick_pen] & [quickpen.rs:quick_pen_length] Mutate `Session` document and selection by adding a new path (`add_look`) or updating an existing subpath (`s.edit`).
- [smooth.rs:smooth_region] & [smooth.rs:join_scrub] Mutate `Document` path geometry, remove emptied nodes (`d.remove`), and update `Selection` (`sel.anchors`, `sel.segments`, `sel.set`) via `s.edit`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
