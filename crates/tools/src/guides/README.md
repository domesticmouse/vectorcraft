# crates/tools/src/guides

## Overview
The `crates/tools/src/guides` module in `vectorcraft-tools` provides smart-guide target collection, geometric snapping algorithms, stateful snap helpers, and overlay generation across three files:
- `bitangent.rs` implements two-ended common-tangent snapping (`TangentLine`) for the Line Segment tool across eligible closed convex subpaths with segment scanning and tangent caching budgets.
- `snap.rs` provides geometric curve helpers (`meeting`, `seg_direction`, `touch_params`, `hold_on_path`, `square`, `construction_angles`, `visible`) and tool-facing snapping state machines and functions (`PointSnap`, `DrawSnap`, `HandleSnap`, `Leave`, `snap_draw`, `snap_pick`, `distance_guides`).
- `targets.rs` defines the `Targets` container, target `Kind` enum, budgeted visibility-filtered document/glyph/ruler/grid traversal (`walk_but`, `object_boxes`, `lines_near`, `span`, `BUDGET`), operation-specific constructors (move, scale, drawing, measure, handle, artboard, anchor drag, snap-to-point, rulers, grid lines, points near), and snapping/alignment/spacing algorithms (`snap_point`, `snap_from`, `touching`, `tangent_radius`, `snap_onto_path`, `snap_held_onto_path`, `crossing`, `snap_guide`, `snap_point_with`, `snap_rect`, `snap_rects`, `snap_rects_axes`, `snap_point_along`, `snap_rects_along`, `snap_moved_to_rulers`, `snap_moved_along_to_rulers`, `snap_scale`).

## Interface
- [../guides.rs:MAGENTA] (pub const = [0xff, 0x3d, 0xfc] in parent module `guides.rs`)
- [../guides.rs:GuideStyle] (pub struct with pub fields color, lines, labels, Default, and pub fn of in parent module `guides.rs`)
- [bitangent.rs:TangentLine] (pub(crate) struct with pub(crate) methods press, snap, line, drop_line, clear, guides)
- [snap.rs:meeting] (pub(super) fn)
- [snap.rs:seg_direction] (pub(super) fn)
- [snap.rs:touch_params] (pub(super) fn)
- [snap.rs:hold_on_path] (pub(crate) fn)
- [snap.rs:snap_draw] (pub fn)
- [snap.rs:SnapSettings] (pub(crate) struct with pub(crate) method of)
- [snap.rs:PointSnap] (pub struct with pub methods new, moving, scaling, scaling_selection, drawn, snap, snap_from, snap_scale)
- [snap.rs:DEFAULT_CONSTRUCTION_ANGLES] (pub const = "90° & 45° Angles")
- [snap.rs:construction_angles] (pub fn)
- [snap.rs:Leave] (pub struct with pub field at, pub(super) field contact, pub methods segment, without_contact, contact, diagonal, and pub(super) methods constrained, construction)
- [snap.rs:square] (pub fn)
- [snap.rs:DrawSnap] (pub struct with pub methods hover, press, measure, press_on_paths, hold, circle_radius, drag, guides, clear, and pub(crate) methods is_current, point_within_reach, snapped_to_point, lands_on_target, label)
- [snap.rs:visible] (pub(super) fn)
- [snap.rs:HandleSnap] (pub struct wrapping pub(crate) DrawSnap, pub method snap)
- [snap.rs:snap_pick] (pub fn)
- [snap.rs:distance_guides] (pub fn)
- [targets.rs:Kind] (pub(super) enum: Anchor, Center, Edge, Artboard, Bleed, Guide, Glyph)
- [targets.rs:Targets] (pub struct with pub(super) fields points, xs, ys, segments, rulers, boxes, extensions, angled, tangent, perpendicular, style, last_location)
- [targets.rs:BUDGET] (pub(super) const = 20_000)
- [targets.rs:walk_but] (pub(super) fn)
- [targets.rs:lines_near] (pub(super) fn)
- [targets.rs:span] (pub(super) fn)
- [targets.rs:object_boxes] (pub(super) fn)
- [targets.rs:Targets::collect] pub fn collect(doc: &Document, exclude: &[NodeId], visible: Option<Rect>) -> Self — collects artboard, bleed, anchor, and edge targets excluding given nodes
- [targets.rs:Targets::for_move] pub fn for_move(cx: &ToolContext, exclude: &[NodeId]) -> Self — builds styled move targets with optional spacing boxes and last-location state
- [targets.rs:Targets::for_move_by_anchor] pub fn for_move_by_anchor(cx: &ToolContext, exclude: &[NodeId]) -> Self — builds move targets including path segments for anchor-held or stroke-held moves
- [targets.rs:Targets::snap_back] pub fn snap_back(&self, from: Option<Rect>, d: Vec2, tol: f64) -> Option<Vec<Overlay>> — returns "last location" overlay when last_location is enabled and move distance <= tol
- [targets.rs:Targets::last_location] pub fn last_location(cx: &ToolContext) -> Self — builds styled targets holding only snap-to-last-location state
- [targets.rs:Targets::for_scale] pub fn for_scale(cx: &ToolContext) -> Self — builds targets for scaling the current selection without last-location snapping
- [targets.rs:Targets::for_drawing] pub fn for_drawing(doc: &Document, exclude: &[NodeId], visible: Option<Rect>, glyphs: Option<GlyphSnap>) -> Self — builds drawing targets including excluded path anchors/segments and optional glyph guides
- [targets.rs:Targets::for_measure] pub fn for_measure(doc: &Document, visible: Option<Rect>, glyphs: Option<GlyphSnap>) -> Self — builds measurement targets with optional glyph guides excluding outline anchor points
- [targets.rs:Targets::for_handle] pub fn for_handle(doc: &Document, id: NodeId) -> Self — builds targets for dragging a direction handle of path id
- [targets.rs:Targets::styled] pub fn styled(mut self, cx: &ToolContext) -> Self — applies GuideStyle::of(cx) to targets
- [targets.rs:Targets::label] pub(super) fn label(&self, p: Point, text: &str) -> Option<Overlay> — creates a guide label overlay when style.labels is enabled
- [targets.rs:Targets::for_artboard] pub fn for_artboard(doc: &Document, index: usize, exclude: &[NodeId]) -> Self — builds bounds targets excluding a specific artboard and excluded nodes
- [targets.rs:Targets::for_anchor_drag] pub fn for_anchor_drag(doc: &Document, sel: &Selection) -> Self — builds targets for dragging selected anchors, including fixed segments and single-anchor straight extensions
- [targets.rs:Targets::anchors_only] pub(crate) fn anchors_only(mut self) -> Self — retains only Kind::Anchor points and clears lines, segments, extensions, and angled guides
- [targets.rs:Targets::anchors_and_paths] pub(super) fn anchors_and_paths(mut self) -> Self — retains only Kind::Anchor points and path segments, clearing lines, rulers, boxes, extensions, and angled guides
- [targets.rs:Targets::for_snap_to_point] pub(super) fn for_snap_to_point(mut self, cx: &ToolContext) -> Self — configures Snap-to-Point targets with lines/labels disabled and ruler guides attached
- [targets.rs:Targets::with_rulers] pub(super) fn with_rulers(mut self, cx: &ToolContext) -> Self — populates ruler guide targets from shown guides in cx.doc when cx.guides is enabled
- [targets.rs:Targets::forget_rulers] pub(crate) fn forget_rulers(&mut self) — clears collected ruler guides
- [targets.rs:Targets::rulers] pub(crate) fn rulers(cx: &ToolContext) -> Self — builds styled targets containing only shown ruler guides
- [targets.rs:Targets::snap_to_point] pub fn snap_to_point(cx: &ToolContext, exclude: &[NodeId]) -> Option<Self> — builds Snap-to-Point targets when cx.snap_to_point is true and cx.smart_guides is false
- [targets.rs:Targets::grid_lines] pub(super) fn grid_lines(points: impl IntoIterator<Item = Point>, step: f64) -> Self — constructs horizontal and vertical grid guide lines around each point at step intervals
- [targets.rs:Targets::points_near] pub(super) fn points_near(doc: &Document, roots: &[NodeId], near: Rect) -> Self — collects anchor and center points of visible leaves under roots intersecting near
- [targets.rs:Targets::snap_point] pub fn snap_point(&self, p: Point, tol: f64) -> (Point, Vec<Overlay>) — snaps a single point against collected targets within tol
- [targets.rs:Targets::snap_from] pub fn snap_from(&self, p: Point, from: Option<&Leave>, tol: f64) -> (Point, Vec<Overlay>) — snaps a point with optional origin constraint, tangent/perpendicular touch, construction/extension/angled guides, and axis alignment
- [targets.rs:Targets::snap_hit] pub(crate) fn snap_hit(&self, p: Point, from: Option<&Leave>, tol: f64) -> (Point, Vec<Overlay>, bool) — implements snap_from and reports whether a snap occurred
- [targets.rs:Targets::touching] pub(super) fn touching(&self, at: Point, p: Point, tol: f64) -> Option<(Point, bool, Vec2)> — finds nearest perpendicular (lines) or tangent (curves) touch point from at near p within tol
- [targets.rs:Targets::tangent_radius] pub(super) fn tangent_radius(&self, center: Point, p: Point, corner: Point, r: f64, tol: f64) -> Option<(f64, Vec<Overlay>)> — finds nearest tangent radius to r around center touching a target segment within tol
- [targets.rs:Targets::has_point_near] pub(crate) fn has_point_near(&self, p: Point, tol: f64) -> bool — returns whether an anchor or center target lies within tol of p
- [targets.rs:Targets::nearest_point] pub(super) fn nearest_point(&self, p: Point, tol: f64) -> Option<(Point, Kind)> — returns nearest anchor or center target within tol of p
- [targets.rs:Targets::snap_onto_path] pub(crate) fn snap_onto_path(&self, p: Point, tol: f64, rulers: Option<&Targets>) -> Option<(Point, Vec<Overlay>)> — snaps a point onto path crossings or segments within tol
- [targets.rs:Targets::snap_held_onto_path] pub(crate) fn snap_held_onto_path(&self, p: Point, r: Rect, tol: f64, rulers: Option<&Targets>) -> Option<(Point, Vec<Overlay>)> — snaps a selection held at a path point onto crossings or segments, sliding along straight segments to align/space bounds
- [targets.rs:Targets::crossing] pub(super) fn crossing(&self, p: Point, tol: f64) -> Option<Point> — finds nearest intersection of segments/rulers within tol of p
- [targets.rs:Targets::snap_guide] pub fn snap_guide(&self, vertical: bool, v: f64, tol: f64) -> (f64, Vec<Overlay>) — snaps a ruler guide coordinate to the nearest edge, center, or anchor within tol
- [targets.rs:Targets::snap_point_with] pub fn snap_point_with(&self, p: Point, offsets: &[Vec2], tol: f64) -> (Point, Vec<Overlay>) — snaps a point or aligns it along with companion offset points (e.g., resize handle + bleed)
- [targets.rs:Targets::snap_rect] pub fn snap_rect(&self, r: Rect, tol: f64) -> (Vec2, Vec<Overlay>) — snaps a moving rectangle's edges/center and applies spacing guides
- [targets.rs:Targets::snap_point_along] pub(crate) fn snap_point_along(&self, p: Point, dir: Vec2, tol: f64) -> (Point, Vec<Overlay>) — snaps a point constrained to move along dir
- [targets.rs:Targets::snap_rects_along] pub(crate) fn snap_rects_along(&self, rects: &[Rect], dir: Vec2, tol: f64) -> (Vec2, Vec<Overlay>) — snaps rectangles constrained to move along dir against alignment lines or spacing guides
- [targets.rs:Targets::snap_rects] pub fn snap_rects(&self, rects: &[Rect], tol: f64) -> (Vec2, Vec<Overlay>) — snaps a group of rectangles to target alignment lines and single-rect spacing guides
- [targets.rs:Targets::snap_rects_axes] pub(crate) fn snap_rects_axes(&self, rects: &[Rect], tol: f64) -> (Vec2, Vec<Overlay>, [bool; 2]) — snaps rectangles and returns per-axis snapped flags [x, y]
- [targets.rs:Targets::snap_moved_to_rulers] pub(crate) fn snap_moved_to_rulers(&self, p: Point, r: Option<Rect>, tol: f64, taken: [bool; 2]) -> (Vec2, Vec<Overlay>, bool) — snaps a moved selection's grabbed point and bounds to ruler guides on untaken axes
- [targets.rs:Targets::snap_moved_along_to_rulers] pub(crate) fn snap_moved_along_to_rulers(&self, p: Point, r: Rect, dir: Vec2, tol: f64) -> (Vec2, Vec<Overlay>) — snaps a selection constrained to dir to ruler guides within tol
- [targets.rs:Targets::snap_scale] pub fn snap_scale(&self, bx: &OrientedBox, handle: Handle, a: Affine, proportional: bool, from_center: bool, tol: f64) -> (Affine, Vec<Overlay>) — returns a snapped Affine scale transform and guide Overlays for a bounding-box handle drag
- [targets.rs:Targets::snap_scale_edges] pub fn snap_scale_edges(&self, bx: &OrientedBox, edges: Option<(Rect, bool)>, handle: Handle, a: Affine, proportional: bool, from_center: bool, tol: f64) -> (Affine, Vec<Overlay>) — scale snapping with optional margin-preserving edges

## Invariants
- [bitangent.rs:MAX_SEGMENTS] [bitangent.rs:closed_subpaths]: only closed subpaths with segment_count() <= 512 are eligible for bitangent snapping.
- [bitangent.rs:BUDGET] [bitangent.rs:TangentLine::press]: segment scanning for both the pressed subpath and visible target subpaths is bounded by BUDGET (20_000) using checked_sub.
- [bitangent.rs:TangentLine::press]: requires finite start coordinates, curved convex starting subpath (Outline::convex), excludes the starting key from listed targets, and cancels if held lies farther than 1e-6 * tol.max(1.0) from the starting subpath.
- [bitangent.rs:MAX_NEAR] [bitangent.rs:MAX_KEPT] [bitangent.rs:TangentLine::find] [bitangent.rs:TangentLine::tangents]: inspects at most MAX_NEAR (16) nearest subpaths within tol, caches at most MAX_KEPT (64) tangent sets with FIFO eviction, yields to closer rival snaps (< d - 1e-6 * tol), and ignores tangents with `t.to` off the target subpath or length <= tol.
- [snap.rs:meeting]: iterates nearest-point projection up to 32 times and returns Some only when distance <= 1e-6.
- [snap.rs:touch_params]: samples 24 steps in (0, 1) and bisects 40 iterations, rejecting endpoints, non-finite values, zero-scale cusps (v.hypot() * d.hypot() <= 1e-12), and cusp sign-jumps (f(t).abs() > 1e-3 * scale).
- [snap.rs:PointSnap::for_op] [snap.rs:PointSnap::snap_from] [snap.rs:PointSnap::snap_scale]: pixel snapping and grid snapping override Smart Guides and Snap to Point and emit no guide overlays; snap_scale requires finite positive grid_step().
- [snap.rs:DrawSnap::hover] [snap.rs:DrawSnap::measure] [snap.rs:DrawSnap::press]: all reuse cached targets when SnapKey (revision, exclude, screen, view flags, snap_to_glyph, style, tolerances) matches (`press_on_paths` and `hold` store `None` for the key).
- [snap.rs:DrawSnap::circle_radius]: returns None without modifying guides if targets are absent, smart_guides or snap_tangent is off, or if pixel or grid snapping is active.
- [snap.rs:distance_guides]: returns empty when either Rect has non-finite bounds and omits zero-length lines (<= 1e-9).
- [targets.rs:walk_but] [targets.rs:object_boxes]: skip hidden nodes, skipped/moving NodeIds, and the first child (original shapes) of Shaper Groups (n.extras().shaper.is_some()); object_boxes stops at BUDGET (20_000).
- [targets.rs:within] [targets.rs:lines_near]: assume slice input is sorted ascending by key for partition_point bisection.
- [targets.rs:straight]: requires finite squared length > 1e-18, collinear control points (<= 1e-9 * len2), and curve bounding box within endpoint bounds +/- 1e-9 * len2.sqrt().
- [targets.rs:runs_round]: rejects lines and requires radial variation hi - lo <= 3e-4 * hi and orthogonality error <= 2e-3 across 9 samples.
- [targets.rs:glyph_box]: falls back to axis-aligned bb corners when g.bend.is_some(), determinant is non-finite or <= 1e-12, or local bounds are non-finite or empty.
- [targets.rs:Targets::index] Every constructor ends by sorting points (by x.total_cmp) and xs/ys (by coordinate total_cmp) with stable sort so bisection lookups in within/lines_near work and earlier-collected targets break ties.
- [targets.rs:Targets::collect_inner] Bounds/drawing collection skips container and invisible nodes, enforces visible-rect intersection when provided, checks `budget == 0` before visiting each node (pushing all anchors of a visited path), and caps segments at BUDGET via push_segments.
- [targets.rs:Targets::push_paths] Collects at most BUDGET anchors and BUDGET segments (0 when segments is false) per call.
- [targets.rs:Targets::push_segments] Stops pushing when *budget == 0 and skips segments with either endpoint in moving.
- [targets.rs:Targets::push_glyphs] Caps processed glyphs and angular guides at BUDGET / 4 each and glyph anchors at BUDGET; skips spaces (non-positive outline bbox), limits baseline/anchor/angular guides to single-line text (lay.lines.len() == 1), additionally requires !lay.vertical and Some(face) for x-height and proximity guides, and restricts slanted segment angular guides to single-glyph text with non-axis-aligned Line segments of len > 1e-6.
- [targets.rs:Targets::moving] Enables last_location only when cx.snap_to_last_location is true, !cx.snaps_to_pixel(PixelOp::Moving), and !exclude.is_empty().
- [targets.rs:Targets::snap_hit] Enforces strict snapping precedence: constrained Leave ray slide (returning hit=false if slide returns None) -> nearest_point -> crossing -> touching (only when f.contact) -> on_segment -> construction/extension/angled guide slide -> axis xs/ys/ruler alignment.
- [targets.rs:Targets::touching] Returns None for non-finite inputs or when tangent and perpendicular are both disabled; requires q.distance(at) > tol and restricts perpendicular to lines and tangent to non-line segments.
- [targets.rs:Targets::tangent_radius] Evaluates at most MAX_SEGMENTS (256) segments in the radius ring nearest p; returns None on non-finite inputs, r < 0.0, tol <= 0.0, or when p or corner snaps onto a point or crossing.
- [targets.rs:Targets::crossing_with] Caps candidate segments/rulers within tol of p to the first 32 (.take(32)) before pairwise intersection.
- [targets.rs:Targets::slide] Requires dir.hypot2() finite and > 1e-18, caps slide distance from q to <= 2.0 * tol, and requires s > 0.0 when ray is true.
- [targets.rs:Targets::snap_held_onto_path] Bounds straight-segment slides to (-at).max(-2.0 * tol)..=(len - at).min(2.0 * tol) so the held point stays on the segment and within 2.0 * tol.
- [targets.rs:Targets::slide_rects_along] Limits slanted-line spacing validation to at most 8 candidate shifts per axis and bounds all slides to lo..=hi.
- [targets.rs:Targets::slide_moved_along_to_rulers] Rejects ruler slides with s.abs() > 2.0 * tol or outside lo..=hi.
- [targets.rs:Targets::snap_scale_edges] Ignores margin-preserving edges when sx <= 0.0 || sy <= 0.0; candidate scale factors must satisfy n.is_finite() && n * s > 0.0 so snapping cannot collapse or flip the box.
- [targets.rs:Targets::snap_scale_edges] Single-parameter snapping (side handles or proportional corners) rejects candidates whose handle travel exceeds 2.0 * tol, skips near-zero projection denominators (l2 <= 1e-18, d.abs() <= 1e-9), and orders candidates by (in_line, moved) so point snaps take precedence over line alignments.
- [targets.rs:Targets::snap_scale_edges] When bx.angle == 0.0 on a non-proportional corner drag, any axis without a snap target preserves its original scale (sx or sy).
- [targets.rs:Targets::snap_scale_edges] Landing on an anchor or centre point returns immediately with only that point's label overlay, bypassing alignment lines and even-spacing adjustments.
- [targets.rs:Targets::snap_scale_edges] Even-spacing snapping runs only when !self.boxes.is_empty() && !from_center for unaligned axes with Some(resize_moves_min_edge), and applies only if len > 1e-9 && new_len > 1e-9 && scaled > 1e-9 && grown > 1e-9.

## Side Effects
- [targets.rs:Targets::push_glyphs] Reads global font state via FontDb::global().

## Verification
- Run: `cargo test -p vectorcraft-tools`
