# crates/tools/src/xform

## Overview
`crates/tools/src/xform` implements the transformation, paint/color, artboard, measurement, and selection tools in `vectorcraft-tools` as pure in-memory state machines that consume pointer/keyboard events and tool options and emit `Action`, `Overlay`, `Cursor`, and JSON option values without external I/O or global state mutations:
- `artboard.rs`: Implements `ArtboardTool` for artboard creation, fit-on-click, multi-selection, marquee selection, move/Alt-copy, resizing with snapping and minimum-side clamping, edge add/duplicate buttons, options dialog double-click, and keyboard delete/nudge actions.
- `eyedropper.rs`: Implements `EyedropperTool` and budgeted recursive sampling helpers (`paint_color_at`, `sample_source`, `sample_color_at`, `has_sampleable_paint`) for appearance copying, mesh point/patch recoloring, armed color picking, and sampling across fills, strokes, gradients, patterns, meshes, images, symbols, blends, and envelopes.
- `free.rs`: Implements `FreeTransformTool` and `DistortMode` for bounding-box move, scale, rotate, shear, perspective, and free distort gestures with mid-drag undo splitting.
- `freeform.rs` & `gradient.rs`: Implement `GradientTool` (`"gradient"`) and its bar `Annotator` / `Part` hit-testing for linear, radial, conic, and diamond gradients, while delegating freeform gradient points, lines, and spread rings to `freeform::Annotator`, `Lines`, `Gesture`, and gesture handlers.
- `measure.rs`: Implements the non-mutating `MeasureTool` along with `measure` and `end_point` for snapped and Shift-constrained distance/angle measurement.
- `transform.rs`: Implements `TransformTool` and `TransformKind` (`Rotate`, `Reflect`, `Scale`, `Shear`) plus `reflect_matrix`, supporting reference-point tracking and two-click Reflect axes.
- `wand.rs`: Implements `MagicWandTool` (`"magicWand"`) for similarity-based selection via `select.magicWand` and `LassoTool` (`"lasso"`) with `point_in_polygon` and `lasso_select` for even-odd freehand loop selection of editable, visible path anchors and gradient mesh points.

## Interface
- [artboard.rs:ArtboardTool] Public tool struct (implements Default and Tool) managing active/selected artboard indices and move_art/scale_art flags.
- [artboard.rs:EDGE_BUTTON_TIP] Public &str tooltip constant for unlocked artboard edge add/duplicate buttons.
- [artboard.rs:EDGE_BUTTON_TIP_LOCKED] Public &str tooltip constant for locked artboard edge add buttons.
- [artboard.rs:ArtboardTool::pointer] Tool::pointer implementation handling artboard creation, fit-on-click, move/Alt-copy, resize, marquee selection, edge add buttons, and Artboard Options double-click dialog.
- [artboard.rs:ArtboardTool::key] Tool::key and Tool::claims_key handling Escape, Delete/Backspace, and arrow-key nudging of unlocked selected artboards.
- [artboard.rs:ArtboardTool::options] Tool::options, set_option, and check_option for active, selected, moveArt, scaleArt, and suppressFitClick.
- [artboard.rs:ArtboardTool::transforming] Tool::transforming, busy, notify, overlays, cursor, and deactivate implementations on ArtboardTool.
- [eyedropper.rs:EyedropperTool] Public tool struct (implements Default and Tool) for attribute copying, color sampling, mesh point/patch recoloring, and armed color picking (gradient stop, brushKeyColor, imageTraceIgnoreColor).
- [eyedropper.rs:paint_color_at] Public function sampling a Solid or Gradient Paint at a document/local Point.
- [eyedropper.rs:sample_source] Crate-public function returning the topmost visible (NodeId, HitKind) paint owner under a point with path_only and type_path_only disabled.
- [eyedropper.rs:sample_color_at] Crate-public function sampling the visible Color under a point across fills, strokes, gradients, patterns, meshes, images, symbols, blends, and envelopes.
- [eyedropper.rs:has_sampleable_paint] Crate-public function checking whether a node has non-none fill or stroke proxy paint.
- [eyedropper.rs:EyedropperTool::options] Tool::id ("eyedropper"), pointer, hover_object, options, set_option, check_option, after_command, overlays, cursor, key, drop_press, returns_to, claims_key, and ends_on_escape implementations on EyedropperTool.
- [free.rs:DistortMode] pub enum DistortMode { Free, Perspective, Distort }.
- [free.rs:FreeTransformTool] pub struct FreeTransformTool { pub mode: DistortMode, pub constrain: bool, ... } implementing Default and Tool (id "freeTransform": busy, pointer, key, overlays, cursor, options, set_option, check_option, deactivate).
- [free.rs:shear_for_side] pub fn shear_for_side(r: Rect, h: Handle, d: Vec2, from_center: bool) -> Affine.
- [free.rs:along_diagonal] pub fn along_diagonal(r: Rect, h: Handle, d: Vec2) -> Vec2.
- [free.rs:distort_quad] pub fn distort_quad(r: Rect, h: Handle, d: Vec2, mode: DistortMode) -> [Point; 4].
- [freeform.rs:Annotator] pub(super) struct Annotator { pub id: NodeId, pub freeform: Freeform, pub scale: f64 } with pub fn of(cx: &ToolContext) -> Option<Self> and pub fn overlays(&self, cx: &ToolContext, lines: &Lines) -> Vec<Overlay>.
- [freeform.rs:Lines] pub(super) struct Lines (Default) tracking freeform line-drawing state between gestures.
- [freeform.rs:Gesture] pub(super) struct Gesture with pub fn began(&self) -> bool.
- [freeform.rs:press] pub(super) fn press(cx: &ToolContext, a: &Annotator, p: Point) -> (Vec<Action>, Gesture).
- [freeform.rs:drag] pub(super) fn drag(cx: &ToolContext, g: &mut Gesture, p: Point) -> Vec<Action>.
- [freeform.rs:release] pub(super) fn release(cx: &ToolContext, a: Option<&Annotator>, g: Gesture, lines: &mut Lines) -> Vec<Action>.
- [freeform.rs:cancel] pub(super) fn cancel(g: &Gesture) -> Vec<Action>.
- [freeform.rs:double_click] pub(super) fn double_click(cx: &ToolContext, a: &Annotator, p: Point) -> Vec<Action>.
- [freeform.rs:hover] pub(super) fn hover(cx: &ToolContext, lines: &mut Lines, p: Point).
- [freeform.rs:claims_key] pub(super) fn claims_key(cx: &ToolContext, a: &Annotator, lines: &Lines, key: ToolKey) -> bool.
- [freeform.rs:key] pub(super) fn key(cx: &ToolContext, a: &Annotator, lines: &mut Lines, key: ToolKey) -> Vec<Action>.
- [freeform.rs:cursor] pub(super) fn cursor(cx: &ToolContext, a: &Annotator, g: Option<&Gesture>, p: Point) -> Cursor.
- [gradient.rs:Annotator] Gradient annotator state (geom: GradientGeom, gradient: Gradient) with methods of, aspect_point, at, stop_point, mid_point, and hit.
- [gradient.rs:Part] Enum of hit-testable annotator parts: Stop(usize), Mid(usize), Start, End, Rotate, Focal, Aspect, Bar(f32).
- [gradient.rs:GradientTool] Gradient tool implementing Tool (id "gradient") and Default, delegating freeform gradients to super::freeform.
- [measure.rs:MeasureTool] Measure tool implementing Tool (id "measure") and Default.
- [measure.rs:measure] Public function returning (distance, angle_deg_ccw, dx, dy) between two Points.
- [measure.rs:end_point] Crate-internal function computing the snapped (and optionally 45-degree Shift-constrained) measurement endpoint.
- [transform.rs:TransformKind] Public enum of transform modes: Rotate, Reflect, Scale, Shear, with id(self) -> &'static str.
- [transform.rs:reflect_matrix] Public function computing an Affine reflection matrix about point o at angle theta (radians).
- [transform.rs:TransformTool] Transform tool struct with new, reference_point, matrix_for, matrix_in, and Tool impl for Rotate/Reflect/Scale/Shear.
- [wand.rs:MagicWandTool] Public tool struct (id "magicWand", implements Tool and Default) that hit-tests on pointer-down and emits select.magicWand or select.none actions.
- [wand.rs:point_in_polygon] Public function point_in_polygon(poly: &[Point], p: Point) -> bool computing even-odd point-in-polygon containment.
- [wand.rs:LassoTool] Public tool struct (id "lasso", implements Tool and Default) for freehand loop selection of path anchors and gradient mesh points ("meshPoints" option).
- [wand.rs:lasso_select] Crate-internal function lasso_select(cx: &ToolContext, mesh: &mut MeshEdit, poly: &[Point], add: bool, sub: bool) -> Action computing select.anchorsMany items and updating MeshEdit.

## Invariants
- [artboard.rs:MIN_SIDE] Minimum artboard side length is 1.0; fittable_bounds requires width and height >= MIN_SIDE and finite coordinates, and keep_min_side uniformly scales proportional resizes about the anchor when short < MIN_SIDE (if short > 0.0 and finite).
- [artboard.rs:ArtboardTool::selected] Selected artboard indices are filtered to < cx.doc.artboards.len(), sorted, and deduplicated; toggle and toggle_touched always keep at least one artboard selected and exclude active from others.
- [artboard.rs:ArtboardTool::movable] Locked artboards (a.locked) cannot be resized (resizable_rect), moved or Alt-copied (movable, pointer, key), duplicated via Alt-click on edge buttons, or deleted (key).
- [artboard.rs:ArtboardTool::key] Deletion requires drag.is_none(), cx.doc.artboards.len() > 1, active < artboards.len(), and a non-empty unlocked selection; if all artboards are selected and unlocked, index 0 is retained.
- [artboard.rs:ArtboardTool::pointer] Move drags require pointer travel >= cx.tol(3.0) before Action::Begin; Drag::Marquee requires width >= cx.tol(3.0) || height >= cx.tol(3.0), while Drag::Create requires both dimensions >= cx.tol(3.0).
- [artboard.rs:ArtboardTool::snap_move_along] Zero-length or non-finite move deltas (!len.is_finite() || len <= 1e-9) bypass snapping.
- [artboard.rs:ArtboardTool::check_option] Enforces active is a u64, selected is a non-empty u64 array, and moveArt, scaleArt, and suppressFitClick are booleans, returning Err on invalid or unknown keys.
- [eyedropper.rs:MAX_WORK] sample_color_at enforces a 1,000,000-unit work budget (Sampler::spend) and returns None if exhausted.
- [eyedropper.rs:MAX_NESTING] art_color_at bounds scratch-document recursion to 16 levels (MAX_NESTING); exceeding it marks the sampler exhausted and returns None.
- [eyedropper.rs:PATTERN_DEPTH] pattern_color_at caps nested pattern sampling at depth 3 (PATTERN_DEPTH), returning MISSING_PATTERN ([128, 128, 128]) when exceeded or when the pattern definition is missing.
- [eyedropper.rs:MAX_TILES] tiles_color_at stops and marks the sampler exhausted after inspecting 1,000 tiles (MAX_TILES), and caps tile-position enumeration cost at 250,000 / 100 work units.
- [eyedropper.rs:color_under] Tracks passed NodeIds in a HashSet and returns None on repeated IDs to prevent infinite hit-skipping loops.
- [eyedropper.rs:symbol_color_at] symbol_color_at, pattern_color_at, and non-distorted image_color_at skip singular transforms where determinant().abs() < 1e-12 (returning None), whereas [eyedropper.rs:paint_color] falls back to passing p un-inverted when determinant().abs() <= 1e-12; paint_color_at clamps gradient parameter t to 0.0..=1.0.
- [eyedropper.rs:selected_mesh_points] live_points and selected_mesh_points only accept mesh nodes that are both in cx.selection and cx.doc.editable().
- [eyedropper.rs:EyedropperTool::check_option] Enforces stop is string-or-null, brushKeyColor is boolean, and delegates textSelection to TypeTool::check_option, returning Err on unknown keys (while [eyedropper.rs:EyedropperTool::set_option] also accepts "imageTraceIgnoreColor" and "meshPoints").
- [free.rs:shear_for_side] Uses zero shear slope when lever.abs() <= 1e-9 to avoid division by zero.
- [free.rs:along_diagonal] Returns Vec2::ZERO when squared diagonal length len2 <= 1e-18 or !len2.is_finite().
- [free.rs:FreeTransformTool::pointer] Starts a drag transaction (Action::Begin) only after pointer movement reaches cx.tol(2.0); if modifier changes switch op.label() mid-drag, emits Action::Cancel followed by Action::Begin for a separate undo step.
- [free.rs:FreeTransformTool::check_option] Restricts "mode" to ["free", "perspective", "distort", "freeDistort"] and "constrain" to booleans, rejecting unknown option keys.
- [freeform.rs:Annotator::selected] Bounds-checks cx.freeform_point against self.freeform.points.len() before indexing.
- [freeform.rs:Annotator::point_at] Searches points in reverse index order so overlapping point chips hit the topmost point first.
- [freeform.rs:Annotator::ring] Places the spread handle at least cx.tol(RING_MIN) (16.0 px) from the point so a zero spread remains draggable; [freeform.rs:drag] clamps spread to [0.0, 1.0] and outputs 0.0 when scale <= 0.0.
- [freeform.rs:drag] Only Grab::Point and Grab::Spread initiate a drag, requiring movement >= cx.tol(DRAG_START) (3.0 px); the last remaining point cannot be deleted by dragging out (g.points > 1) or by Delete/Backspace ([freeform.rs:claims_key]: a.freeform.points.len() > 1).
- [freeform.rs:release] Re-selects a dragged point via paint.freeform.selectPoint if it left the object during drag and returned before release (and [freeform.rs:cancel] does the same on Escape cancel after leaving).
- [gradient.rs:Annotator::of] Excludes Freeform gradients (g.gradient.kind != GradientKind::Freeform); freeform gradients are handled by freeform::Annotator.
- [gradient.rs:Annotator::hit] Hit-tests parts in fixed priority order: Stop (reverse order so last-drawn chip wins), Mid, End, Focal (radial only), Start, Aspect (centered kinds only), Rotate (past end within ROTATE), Bar, and centered extent ellipse/diamond Rotate.
- [gradient.rs:GradientTool::drag] Requires pointer movement >= cx.tol(DRAG_START) (3.0 px) to begin a drag; non-Alt End drags with geom.length() >= 1e-12 stay projected on the bar via along_bar with minimum length cx.tol(MIN_LENGTH).min(len); Focal dropped within cx.tol(FOCAL_HIT) (3.0 px) of start resets to null; non-Alt stops dragged past cx.tol(OFF_BAR) (24.0 px) are removed via remove_stop (never below 2 stops).
- [gradient.rs:GradientTool::press] Normalizes negative aspect via aspect.abs() for centered non-Conic gradients; only Conic preserves negative aspect for mirroring.
- [gradient.rs:GradientTool::claims_key] Claims only Delete, Backspace, Left, Right when cx.gradient_stop is within bounds (or delegates to freeform::claims_key); [gradient.rs:GradientTool::key] cancels active gestures on Escape and leaves at least 2 stops untouched on Delete/Backspace.
- [gradient.rs:GradientTool::stops_params] Sets "keepModel": true on stop edit parameters so stop color models (including CMYK) are preserved.
- [gradient.rs:GradientTool::release] Omits "ids" from "paint.setGradientGeom" when cx.selection.symbol_part.is_some() so dynamic symbol instance art accepts the gradient.
- [measure.rs:MeasureTool::pointer] Never modifies the document (returns empty action list); [measure.rs:MeasureTool::key] Escape while dragging restores self.before.
- [measure.rs:end_point] With shift=true, returns start point a if constrained delta length < 1e-12, and guards snapped endpoint r with v.cross(u).abs() <= 1e-9 * v.hypot().max(1.0) && v.dot(u) >= 0.0.
- [measure.rs:MeasureTool::overlays] Emits measurement line only when a != b, Overlay::Measure only when cx.measurement_labels is true, and snap guides only while dragging.
- [transform.rs:TransformTool::solve] Clamps Scale factors so s.abs() >= 1e-4 (preserving sign); Reflect falls back to box vertical axis when (p - o).hypot() < 1e-9; Shear falls back to (bounds.height()/2.0).max(1.0) or (bounds.width()/2.0).max(1.0) when lever arm <= 1e-3.
- [transform.rs:TransformTool::pointer] Requires >= cx.tol(3.0) movement to start a drag; drops press on drag start or release if d.revision != cx.revision; two-click Reflect ignores a second click within cx.tol(3.0) of the first point.
- [transform.rs:TransformTool::axis_first] Pending Reflect axis is valid only while objects is non-empty and revision, selection.objects, and selection.anchors match cx; cleared on drop_axis, history_moved, set_option, drop_press, deactivate, DoubleClick, Enter, or Escape.
- [transform.rs:TransformTool::reference_point] Uses custom origin only when !ids.is_empty() && *ids == selected_ids(cx) (objects and guides); otherwise falls back to anchor_bounds_with center, or selection_box center if guide_lines(cx).is_empty(), else bounds(cx) center.
- [transform.rs:Drag::angle_for] Uses page axes (0.0) when anchors are selected without copy or backquote (patterns-only), otherwise uses the bounding box angle.
- [transform.rs:TransformTool::check_option] Only accepts key "origin" with Value::Null or a 2-element array of finite f64 numbers.
- [wand.rs:point_in_polygon] Returns false when poly.len() < 3, preventing n - 1 underflow on small slices.
- [wand.rs:lasso_select] Filters both path anchor hits and mesh point hits to nodes satisfying cx.doc.editable()(*id) && cx.doc.is_visible(*id).
- [wand.rs:lasso_select] Modifier mode precedence checks sub ("subtract") before add ("add"), defaulting to "set".
- [wand.rs:MagicWandTool::pointer] Modifier mode precedence checks ev.mods.alt ("subtract") before ev.mods.shift ("add"), and a miss preserves selection when shift || alt is held.
- [wand.rs:LassoTool::pointer] Appends drag points only when q.distance(p) >= cx.tol(1.0), and treats poly.len() < 3 on pointer-up as a click that calls self.mesh.unfocus() and emits select.none unless shift || alt is held.
- [wand.rs:LassoTool::overlays] Emits the dashed lasso Overlay::Path only when self.active && self.points.len() >= 2.

## Side Effects
- [eyedropper.rs:image_color_at] Reads global color management state via `vectorcraft_color::cms::active()` (no external I/O or non-test global mutations).

## Verification
- Run: `cargo test -p vectorcraft-tools`
