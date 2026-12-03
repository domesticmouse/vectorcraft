# crates/tools/src/draw2

## Overview
`crates/tools/src/draw2` implements VectorCraft's interactive vector drawing, path editing, parametric shape, and freehand gesture tools, mapping pointer and keyboard events into engine commands, drag lifecycles, cursors, and incremental overlays:
- `anchor.rs`: `AnchorTool` (`addAnchor`, `deleteAnchor`, `anchorPoint`, `scissors`) and `press_cursor` for adding/deleting/converting anchor points, adjusting handles, and splitting subpaths on Path and Blend spine owners.
- `curvature.rs`: `CurvatureTool` (`curvature`), `EndCurve`, and subpath spline helpers (`curvature_move`, `curvature_insert`, `curvature_smooth`, `curvature_remove`, `curvature_extend`, `curvature_close`) for curvature spline creation and editing.
- `family.rs`: `FamilyTool` (`arc`, `spiral`, `rectangularGrid`, `polarGrid`) for parametric shape-family drags with option validation, command generation, and drag-time keyboard modifiers.
- `gesture.rs`: `GestureTool` (`pencil`, `paintbrush`, `blobBrush`, `eraser`, `knife`, `smooth`, `pathEraser`, `join`), `can_smooth`, and `SmoothBand` (a spatially tiled, work-budgeted outline builder for the Smooth tool drag band), integrating with the `gesture/` subdirectory's incremental area-outline (`area.rs`) and polyline/segment (`line.rs`) preview builders.

## Interface
- [../draw2.rs:FEEDBACK] pub const FEEDBACK: [u8; 3] = [0x4f, 0x9d, 0xff] (parent module `draw2.rs`)
- [../draw2.rs:MIN_FIDELITY] pub const MIN_FIDELITY: f64 = 0.01 (parent module `draw2.rs`)
- [../draw2.rs:MIN_FIT_TOLERANCE] pub const MIN_FIT_TOLERANCE: f64 = MIN_FIDELITY / 640.0 (parent module `draw2.rs`)
- [anchor.rs:AnchorTool] pub struct AnchorTool with new, lent_by_pen (pub(crate)), and impl Tool (ids: addAnchor, deleteAnchor, anchorPoint, scissors)
- [anchor.rs:press_cursor] pub(crate) fn press_cursor(cx: &ToolContext, p: Point) -> Cursor
- [curvature.rs:CurvatureTool] pub struct CurvatureTool with impl Default and impl Tool (id: curvature)
- [curvature.rs:EndCurve] pub enum EndCurve { Keep, Smooth, Corner } with pub fn parse(s: &str) -> Option<Self> and pub fn name(self) -> &'static str
- [curvature.rs:curvature_move] pub fn curvature_move(sp: &mut SubPath, i: usize, q: Point) -> bool
- [curvature.rs:curvature_insert] pub fn curvature_insert(sp: &mut SubPath, seg: usize, t: f64) -> Option<usize>
- [curvature.rs:curvature_smooth] pub fn curvature_smooth(sp: &mut SubPath, i: usize) -> bool
- [curvature.rs:curvature_remove] pub fn curvature_remove(sp: &mut SubPath, i: usize) -> bool
- [curvature.rs:curvature_extend] pub fn curvature_extend(sp: &mut SubPath, start: bool, p: Point, how: EndCurve, corner: bool)
- [curvature.rs:curvature_close] pub fn curvature_close(sp: &mut SubPath, start: bool, how: EndCurve)
- [family.rs:FamilyTool] pub struct FamilyTool with pub fields (closed, decay, segments, clockwise, rows, columns, skew, frame, compound, fill, grid_size), new, command, command_at, and impl Tool (ids: arc, spiral, rectangularGrid, polarGrid)
- [gesture.rs:GestureTool] pub struct GestureTool with pub fields (fidelity, size, size_mode, size_variation, angle, roundness, angle_mode, angle_variation, roundness_mode, roundness_variation, fill, keep_selected, alt_smooth, live_preview, live_fit, merge_only_selection, edit_within, close_within)
- [gesture.rs:GestureTool::new] pub fn new(id: &str) -> Self constructing GestureTool for "paintbrush", "blobBrush", "eraser", "knife", "smooth", "pathEraser", "join", or default "pencil"
- [gesture.rs:GestureTool::freehand_params] pub fn freehand_params(&self, cx: &ToolContext, closed: bool) -> Value building path.freehand command parameters
- [gesture.rs:GestureTool] impl Tool for GestureTool (ids: pencil, paintbrush, blobBrush, eraser, knife, smooth, pathEraser, join) implementing id, busy, pointer, wants_samples, reads_wheel, overlays_pending, claims_key, key, hover_ended, deactivate, overlays, cursor, options, set_option, and check_option
- [gesture.rs:can_smooth] pub fn can_smooth(doc: &vectorcraft_doc::Document, selection: &vectorcraft_doc::Selection) -> bool

### Subdirectories
- [gesture](./gesture/README.md) — Incremental, budget-bounded drag preview builders for area outlines (Blob Brush / Eraser) in area.rs and cached polyline/segment pieces in line.rs.

## Invariants
- [anchor.rs:AnchorTool::lent_by_pen] marks AnchorTool as lent so Alt-dragging a handle sets independent: true instead of link: true; [anchor.rs:AnchorTool::press_target] prioritizes handles over anchors over segments and ranks Path and Blend spine owners by (selection.contains(id), doc.index_path(id)).
- [anchor.rs:AnchorTool::pointer] requires drag distance >= cx.tol(2.0) before emitting Action::Begin; [anchor.rs:ScissorsCut::point] rejects subpaths with < 2 anchors, t outside 0.0..=1.0, and open subpath endpoints, canonicalizing t within 1e-6 of segment ends to the existing anchor; [anchor.rs:AnchorTool::scissors_point] falls back to raw pointer when smart/point snap moves off all eligible cuts while raw is eligible.
- [curvature.rs:curvature_move] returns false if anchor i is missing, guards handle scaling against old > 1e-9, and converts open-path Smooth endpoints to AnchorKind::Corner with only an inward handle via end_handle.
- [curvature.rs:curvature_insert] returns None if seg >= sp.segment_count() and clamps finite t to 0.0..=1.0 (defaulting non-finite t to 0.5).
- [curvature.rs:curvature_smooth] returns false without modifying sp if anchor i does not exist or smooth_handles/end_handle yields None.
- [curvature.rs:curvature_remove] returns false if anchor i does not exist, sets sp.closed = false, retracts open-end outer handles, and omits inward handles on curved end anchors when fewer than 3 anchors remain.
- [curvature.rs:bend_last] guards Keep tangent normalization with distance > 1e-9 and only marks the anchor Smooth when both e.has_in() and e.has_out() are true.
- [curvature.rs:CurvatureTool::active] considers the drawn path active only when cx.selection.objects == [id], the node has 1 subpath, and anchor_count() == self.pts.len().
- [curvature.rs:CurvatureTool::pointer] and [curvature.rs:CurvatureTool::claims_key] require >= 3 points/anchors to close a path, > 1 drawn point (or an existing current_point) with no active drag to claim Backspace/Delete, and drag distance >= cx.tol(3.0) before emitting Action::Begin for Grab::Drawn/Grab::Anchor (whereas Grab::Inserted starts immediately on Down).
- [family.rs:FamilyTool::new] normalizes the tool id to "spiral", "rectangularGrid", "polarGrid", or fallback "arc".
- [family.rs:FamilyTool::check_option] enforces finite/range bounds (lengthX/lengthY in 1e-9..=1e6, width/height finite > 0.0 and <= 1e6, reference in 0..=8, baseAlong in {"x", "y", "X", "Y"}, slope in -100.0..=100.0, decay in 5.0..=99.99, segments in 2..=1000, rows/concentric/columns/radial in 0..=999, skews in -GRID_SKEW_MAX..=GRID_SKEW_MAX) and rejects keys absent from self.options(); [family.rs:FamilyTool::set_option] matches keys directly without filtering by self.options(), normalizes "X"/"Y" to "x"/"y", clamps arc lengths via abs().clamp(1e-9, 1e6), and clamps decay to 5.0..=99.99 without an is_finite() guard.
- [family.rs:FamilyTool::command_at] clamps spiral radius >= 0.01, arc width/height >= 1e-9, and reference index via .min(8); [family.rs:FamilyTool::spiral_bearing_to] updates bearing only when pointer distance >= 0.01.
- [family.rs:FamilyTool::pointer], [family.rs:FamilyTool::key], and [family.rs:FamilyTool::hold_spiral_end] begin a drag only once movement reaches cx.tol(2.0) (otherwise opening a dialog on release), snapshot DragOptions so Escape restores pre-drag values once self.began is true (unless updated by set_option), clamp spiral decay ratio to 0.05..=0.9999, and give Ctrl/Cmd (decay adjustment) precedence over Alt (4-segment wind steps).
- [gesture.rs:GestureTool::new] maps unrecognized tool ids to "pencil" and initializes fidelity to SMOOTH_FIDELITY for "smooth" and 1.5 otherwise.
- [gesture.rs:GestureTool::pointer] caps non-straight drag samples at MAX_STROKE_SAMPLES, skips consecutive samples within cx.tol(1.0) (while refreshing the last pose for "eraser" and "blobBrush" via [gesture.rs:GestureTool::refresh_last_pose]), and together with [gesture.rs:GestureTool::deactivate] pairs Action::Begin (tracked by self.began) with Action::Commit or Action::Cancel on release, Escape, straight-line collapse back to press, or deactivation.
- [gesture.rs:fit_tolerance] clamps cx.tol(px) to MIN_FIT_TOLERANCE..=MAX_FIT_TOLERANCE; [gesture.rs:GestureTool::tip_of_controls] clamps roundness to 1.0..=100.0 and size >= MIN_BRUSH_SIZE.
- [gesture.rs:GestureTool::set_option] and [gesture.rs:GestureTool::check_option] clamp and validate options: fidelity in min_fidelity(self.id)..=100.0, smoothFidelity (for "pencil"/"paintbrush"/"blobBrush") in min_fidelity("smooth")..=100.0, smoothness / smoothSmoothness in 0.0..=100.0, size in 0.1..=1000.0, sizeVariation in 0.0..=1000.0, angle in -180.0..=180.0, angleVariation in 0.0..=180.0, roundness in 0.0..=100.0 ("blobBrush") or 1.0..=100.0 (others), roundnessVariation in 0.0..=100.0, editWithin/closeWithin in 0.0..=100.0, and sizeMode restricted to BLOB_SIZE_MODES (Fixed, Pressure, Stylus Wheel) unless id == "eraser"; [gesture.rs:GestureTool::key] adjusts size via BracketLeft/BracketRight only for "blobBrush" and "eraser", clamped to 1.0..=1000.0.
- [gesture.rs:GestureTool::finish] emits no erase action when the Eraser marquee has non-positive width/height or max dimension < cx.tol(1.0), and gates path.knife/path.joinScrub on >= 2 points, path.smoothRegion on >= 2 points with has_selected_smooth_path(cx), and path.eraseSegments on a non-empty selection.
- [gesture.rs:can_smooth] returns true only if an editable, non-guide NodeKind::Path with control_bounds().is_some() under selection.objects contains a subpath with >= 3 anchors or at least one non-straight segment (!super::segment_is_straight).
- [gesture.rs:GestureTool::smooth_band] and [gesture.rs:SmoothBand::outline] bound per-call work to BAND_STEPS_PER_CALL (8) steps of at most BAND_STEP (32) points and BAND_WORK_PER_CALL (20_000) units, retaining the previously completed Arc<BezPath> in shown until all dirty items finish.
- [gesture.rs:SmoothBand::tile_of] uses square side BAND_TILE_RADII (8.0) * radius with origin offset BAND_TILE_OFFSET (0.381_966) and returns None when floored tile coordinates reach |x| >= 1e15 or |y| >= 1e15.
- [gesture.rs:SmoothBand::tiles_near] and [gesture.rs:SmoothBand::cells_along] cap segment sampling at BAND_TILE_SAMPLES (4096.0) half-squares and BAND_CELL_SAMPLES (4096.0) half-cells (with coarse cell side BAND_CELL_TILES = 1024 squares, i.e., 1024x1024 squares per cell); non-finite distances cause tiles_near/grow to return None, whereas cells_along exceeding BAND_CELL_SAMPLES or encountering non-finite distances falls back to SmoothBand::wide.
- [gesture.rs:SmoothBand::grow] intersects and unions tile areas using FillRule::NonZero at precision (0.01 * r).min(po::DEFAULT_PRECISION), returns None if po::try_boolean fails or yields an empty union on an existing tile, and re-outlines each changed tile plus its 4-connected neighbors.
- [gesture.rs:SmoothBand::tile_cut] trims tile outlines against nearby long-segment capsules of radius radius - 1e-3 * radius; [gesture.rs:SmoothBand::long_drawn] omits parts inside tile areas (Shape::winding != 0), inside other long-segment capsules of radius radius - 1e-3 * radius, or along earlier long segments' sides within 1e-3 * radius.
- [gesture.rs:capsule_span] returns None when line has zero squared length (dd <= 0.0) or rad is NaN or negative; [gesture.rs:merge_spans] sorts intervals by f64::total_cmp and merges overlapping or touching spans (a <= last.1), which [gesture.rs:spans_cover] relies on for binary search via partition_point.

## Side Effects
- [gesture.rs:GestureTool::overlays] and [gesture.rs:GestureTool::smooth_band] mutate internal `Cell` caches and pending flags (`area`, `area_pending`, `band`, `band_pending`, `line`) through `&self` (no external I/O, network, or direct document mutation).

## Verification
- Run: `cargo test -p vectorcraft-tools`
