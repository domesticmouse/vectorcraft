# crates/tools/src/distort/perspective

## Overview
The `crates/tools/src/distort/perspective` modules implement the data definitions, view helpers, automatic plane inference, plane-switching widget, and interactive tools for VectorCraft's perspective grid subsystem. `define.rs` bridges the user-facing `GridDefinition` (units, scale, viewing angle/distance, horizon height, third vanishing point, colors, opacity, and built-in presets) with the underlying `PerspectiveGrid` and `Station` camera geometry, including validation, JSON patch merging, and foreshortening calculations. `view.rs` adds grid-option helpers on `PerspectiveGrid` for quarter-cell grid snapping, station-locked vanishing-point swinging, opacity-scaled plane colors, and vertical true-height ruler overlays.

For interaction and spatial targeting, `widget.rs` computes the screen-anchored (or headless artboard-anchored) Plane Switching Widget geometry, hit-testing, and `WidgetOptions`/`PlaneTargets` configuration. `infer.rs` implements Automatic Plane Positioning by finding the nearest visible perspective-attached path anchor or gridline intersection in the grid's 3D frame and managing the temporary `inferred` plane offset on the grid/document. `tools.rs` wires these components into two `Tool` implementations: `PerspectiveGridTool` (for dragging grid handles and the plane widget) and `PerspectiveSelectionTool` (for selecting, moving, perpendicular-moving, scaling, nudging, and Shift-hover plane inference on perspective-attached artwork), emitting declarative `Action`s for the engine rather than performing direct I/O.

## Interface
- [define.rs:LETTER] pub const LETTER: Rect (612x792 Letter page fallback)
- [define.rs:DEFAULT_ANGLE] pub const DEFAULT_ANGLE: f64 (45.0 degrees)
- [define.rs:BUILTINS] pub const BUILTINS: [(&str, u8, f64); 8] (1P/2P/3P Normal/Low/High presets)
- [define.rs:is_builtin] pub fn is_builtin(name: &str) -> bool
- [define.rs:first_artboard] pub fn first_artboard(doc: &Document) -> Rect
- [define.rs:Rgb] pub struct Rgb(pub [u8; 3]) with parse, hex, TryFrom<String>, From<Rgb> for String
- [define.rs:Station] pub struct Station { pub x: f64, pub distance: f64 }
- [define.rs:GridDefinition] pub struct GridDefinition with Default, unit, ratio, merged, validate, same
- [define.rs:PerspectiveGrid] impl PerspectiveGrid methods: builtin, normal, viewing_angle, station, set_station, definition, with_definition, plus pub(super) foreshortening, reconcile, validate_definition
- [define.rs:points] pub(super) serde default/skip helpers: points, is_points, one_to_one, is_one_to_one, left_rgb, right_rgb, ground_rgb, half
- [infer.rs:HIT_PX] pub const HIT_PX: f64 (6.0 px)
- [infer.rs:InferSource] pub enum InferSource { Anchor, Gridline } with id
- [infer.rs:PerspectiveGrid] impl PerspectiveGrid methods: shown_planes, infer_at, end_positioning, keep_positioning_valid, positioning, plus pub(super) inferred_offset
- [infer.rs:hover_action] pub(super) fn hover_action(cx: &ToolContext, g: &PerspectiveGrid, p: Point) -> Option<Action>
- [tools.rs:PerspectiveGridTool] pub struct PerspectiveGridTool implementing Tool (id "perspectiveGrid")
- [tools.rs:PerspectiveSelectionTool] pub struct PerspectiveSelectionTool implementing Tool (id "perspectiveSelection")
- [tools.rs:resize_cursor] pub(super) fn resize_cursor(d: Vec2) -> Cursor
- [view.rs:PerspectiveGrid] impl PerspectiveGrid methods: snap_plane, snap_offset, move_map_by, swing, plane_color, line_color, ruler_overlays
- [widget.rs:WidgetCorner] pub enum WidgetCorner { TopLeft, TopRight, BottomLeft, BottomRight } with ALL, id, label, parse
- [widget.rs:WidgetOptions] pub struct WidgetOptions with Default, targets
- [widget.rs:PlaneTargets] pub struct PlaneTargets { pub anchors: bool, pub gridlines: bool } with ALL, any
- [widget.rs:WidgetPlace] pub struct WidgetPlace<'a> { pub screen: Option<&'a ScreenFrame>, pub corner: WidgetCorner }
- [widget.rs:PerspectiveGrid] impl PerspectiveGrid methods: widget_at, widget_hit_at, widget_hit_cx

## Invariants
- [define.rs:GridDefinition::validate] Requires kind in 1..=3, recognized Unit::named(&self.units), finite scale values in (0.0, 1.0e6], finite scaled lengths within MAX_LEN (4.0e6), positive gridline and distance in points, |horizon_height * ratio| >= 1e-6, angle strictly in (0.0, 90.0), and opacity in 0.0..=100.0
- [define.rs:PerspectiveGrid::validate_definition] Requires angle (if Some) in (0.0, 90.0), vp_right > vp_left when kind != 1 and angle is Some, valid unit and scale, opacity in 0.0..=100.0, and extent_right (if Some) in (0.0, MAX_LEN]
- [define.rs:GridDefinition::merged] Ignores patch keys not present on serialized GridDefinition, canonicalizes units to Unit::key(), and validates the merged result
- [define.rs:PerspectiveGrid::with_definition] Validates def, preserves unchanged cell/horizon/station/vp_vertical within 1e-6 relative tolerance (while assigning metadata/colors/opacity/kind), calls keep_positioning_valid(), and validates the resulting PerspectiveGrid
- [define.rs:PerspectiveGrid::foreshortening] Clamps viewer-to-vanishing-point distances with .max(1e-9) to avoid division by zero
- [define.rs:Rgb::parse] Accepts only 6 ASCII hexadecimal digits (with optional leading '#')
- [infer.rs:PerspectiveGrid::infer_at] Returns None when !visible, plane == Plane::None, or tol/p are non-finite; prioritizes anchor points over gridline intersections and filters out non-finite frame coordinates
- [infer.rs:each_attached] Skips invisible nodes (!n.visible) and stops recursion at the outermost attached ancestor
- [infer.rs:PerspectiveGrid::keep_positioning_valid] Clears inferred (None) whenever !visible, plane == Plane::None, or validate() fails
- [infer.rs:hover_action] Suppresses emitting "perspective.plane.infer" if g.inferred already matches the inferred point within 1e-9 per axis
- [tools.rs:PerspectiveGridTool::pointer] Shows hidden grids on Down and forbids grid handle drags when g.locked is true (while still allowing plane-widget clicks and PlaneDrag moves/options); [tools.rs:PerspectiveGridTool::deactivate] commits active drags on deactivate, and [tools.rs:PerspectiveGridTool::key] cancels on Escape when busy
- [tools.rs:PerspectiveSelectionTool::pointer] Enforces a cx.tol(3.0) drag threshold before starting SelDrag::Move (emitting Begin and Commit/Cancel only once began is true, via pointer Up, [tools.rs:PerspectiveSelectionTool::key] Escape, and [tools.rs:PerspectiveSelectionTool::deactivate]); DoubleClick on perspective-attached Text emits `perspective.editText` and `SwitchTool("type")`
- [tools.rs:PerspectiveSelectionTool::claims_key] Claims arrow keys only when SelDrag::Idle, selection.anchors is empty, and at least one selected object has a perspective attachment
- [view.rs:PerspectiveGrid::snap_plane] and [view.rs:PerspectiveGrid::snap_offset] Snap plane coordinates and offsets only when within SNAP (0.25) of a cell from a gridline multiple
- [view.rs:PerspectiveGrid::swing] Ignores vanishing-point drags at or past the station's x (off <= 1e-6) or when station distance <= 0.0
- [view.rs:PerspectiveGrid::line_color] Clamps opacity to 0.0..=100.0 before converting to u8 alpha
- [view.rs:PerspectiveGrid::ruler_overlays] Caps ruler label stride to 1..=1.0e6 cells and caps generated ruler ticks at count = 2000 (0..=2000, up to 2001 ticks)
- [widget.rs:PerspectiveGrid::widget_at] Uses ScreenFrame when provided to keep the widget screen-locked, falling back to first_artboard(doc) scaled by tol.max(1e-9) in headless mode
- [widget.rs:PerspectiveGrid::widget_hit_at] Tests the Plane::None dot (radius * 1.5) before testing cube face quads, and [widget.rs:PerspectiveGrid::widget_hit_cx] returns None when cx.plane_widget is None

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-tools`
