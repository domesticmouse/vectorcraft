# crates/tools/src

## Overview
`crates/tools/src` (`vectorcraft-tools`) implements interactive vector illustration tool state machines, on-canvas manipulation widgets, snapping/bounds helpers, and tool option/catalog infrastructure:

- **Core protocol and context**: Defines the `Tool` trait and `create` factory (`lib.rs`), `PointerEvent`/`ToolKey`/`Action` event and command-action protocol (`input.rs`), read-only `ToolContext` and `ScreenFrame` (`context.rs`), `Cursor` mappings (`cursor.rs`) and `cursors.toml` catalog, `Readout` formatting (`readout.rs`), static toolbar/add-on catalogs (`catalog.rs`, `addons.rs`), option validation (`option_check.rs`), parameter serialization (`params.rs`), and persistent option store mappings (`settings.rs`).
- **Interactive tools and factories**: Implements selection, direct/group selection, snapping, and bounds caching (`select.rs`, `direct.rs`, `guides.rs`, `rulerguide.rs`, `bbox.rs`); path, pen, arc, shape, and typography tools (`pen.rs`, `quickpen.rs`, `three_point_arc.rs`, `shape.rs`, `text.rs`, `touchtype.rs`); placement, tiling, slice, symbolism, measurement, intertwine, path-object, and mesh editing tools (`place.rs`, `printtiling.rs`, `slice.rs`, `symbolism.rs`, `dimension.rs`, `intertwine.rs`, `objects_on_path.rs`, `meshedit.rs`); and factory hubs for `ShapeBuilderTool` (`builder.rs`), `addons.rs`, `draw2.rs`, `distort.rs`, `extra.rs`, `meshblend.rs`, and `xform.rs` (backed by child modules in `addons/`, `builder/`, `distort/`).
- **On-canvas widgets and handles**: Provides drag controllers for live corners (`corners.rs`), path-type brackets (`pathtype.rs`), pie handles (`pie.rs`), grid and radial repeat handles (`repeat_grid.rs`, `repeat_radial.rs`), mirror/9-slice guides (`mirror.rs`, `nineslice.rs`), shaper and polygon side widgets (`shaperwidget.rs`, `sidewidget.rs`), image-trace split dividers (`trace_split.rs`), and point/area type conversion (`typewidget.rs`).
- **Execution model**: Tools operate in memory over `ToolContext` and `Document` nodes to emit `Action`, `Overlay`, `Cursor`, and `Readout` outputs, aside from `ShapeBuilderTool`'s optional background merge thread on non-wasm32 targets (`builder.rs`), `PreviewMemo` interior caching (`select.rs`), `NEXT_EDIT_SESSION` counter updates (`text.rs`), and `TouchTypeTool`/`TypeTool` global `FontDb` lookups and layout caching (`touchtype.rs`, `text.rs`).

## Interface
- [lib.rs:Tool] pub trait Tool: Send (id, pointer, key, drop_press, overlays, overlays_pending, cursor, options, set_option, check_option, check_options, busy, transforming, resizing, moving, drawing_boxed, claims_key, claims_key_with, ends_on_escape, drawing_end, wants_text, returns_to, text_input, text_input_is_verbatim, ime_session_matches_document, ime_preedit, ime_delete_surrounding, ime_target, ime_surrounding, composing, ime_caret, notify, hover_ended, wants_rehover, readout, deactivate, chosen_again, after_command, history_moved, press_elsewhere, tick, wants_ticks, wants_samples, waiting, editing, poll, finish_edit, shape_builder_map, shape_builder_merge)
- [lib.rs:Overlay] pub enum Overlay (Marquee, SelectionMarquee, Path, SharedPath, Line, Anchor, CurvePoint, Handle, Label, Measure, Distance, Highlight, Swatch, GridLine, HoverText)
- [lib.rs:create] pub fn create(id: &str) -> Box<dyn Tool>
- [input.rs:Action] pub enum Action { Begin(String), Preview(String, Value), Commit, Cancel, Exec(String, Value), Dialog(String, Value), Panel(String), SwitchTool(String), Notify(String), Status(String) }
- [input.rs:PointerEvent] pub struct PointerEvent { pub kind: PointerKind, pub pos: Point, pub mods: Mods, pub backquote: bool, pub pressure: f32, pub pen: Option<PenPose> } with new, with_mods, json_pressure, json_pen, json_hold, json_backquote, json_check
- [input.rs:ToolKey] pub enum ToolKey { Enter, Escape, Backspace, Delete, Up, Down, Left, Right, BracketLeft, BracketRight, Tab, Home, End, Digit(u8), Letter(char), AltTap }
- [context.rs:ToolContext] pub struct ToolContext<'a> with public view/snap/preference fields and pub fn bounds_measure, tol, view_angle, snap_tol, len, size_label, star_radii_label, arrow_nudge, offset_label, segment_measure_label, snaps_to_pixel, grid_step, pick_tol, point_tol, hit_options, selection_hit_options
- [context.rs:ScreenFrame] pub struct ScreenFrame (origin, right, down, size) with pub fn at and pub fn to_screen
- [cursor.rs:Cursor] pub enum Cursor (default Cursor::Arrow) with pub fn rotate_about, rotate_about_in_view, turned, precise, stand_in
- [catalog.rs:TOOL_GROUPS] pub const &[&[ToolInfo]] defining toolbar groups and default visible tools
- [addons.rs:create] pub fn create(id: &str) -> Option<Box<dyn Tool>>
- [option_check.rs:check_values] pub fn check_values(tool: &dyn Tool, values: &Map<String, Value>) -> Result<(), String>
- [params.rs:gradient_params] pub fn gradient_params(g: &GradientPaint) -> Value
- [bbox.rs:Handle] pub enum Handle { TopLeft, Top, TopRight, Right, BottomRight, Bottom, BottomLeft, Left } with ALL, pos, opposite, is_corner, axes, reference
- [guides.rs:GuideStyle] pub struct GuideStyle { pub color: [u8; 3], pub lines: bool, pub labels: bool } (Default, pub fn of)
- [direct.rs:DirectSelectionTool] pub struct DirectSelectionTool with pub fn new(group: bool) -> Self and impl Tool for DirectSelectionTool (id returns "groupSelection" or "directSelection", hover_ended, busy, readout, options, set_option, key, claims_key, notify, pointer, overlays, cursor)
- [pen.rs:PenTool] pub struct PenTool implementing Default and crate::Tool (id = "pen")
- [builder.rs:ShapeBuilderTool] pub struct implementing Default and Tool (id = "shapeBuilder")
- [builder.rs:check_builder_options] pub fn check_builder_options(tool: &str, values: &serde_json::Map<String, Value>) -> Result<(), String>
- [draw2.rs:create] pub fn create(id: &str) -> Option<Box<dyn Tool>>
- [distort.rs:create] pub fn create(id: &str) -> Option<Box<dyn Tool>>
- [extra.rs:create] pub fn create(id: &str) -> Option<Box<dyn Tool>>
- [meshblend.rs:create] pub fn create(id: &str) -> Option<Box<dyn Tool>> ("blend" | "mesh")
- [meshedit.rs:MeshEdit] pub struct MeshEdit (Default) with pub fn hit, press, press_points, drag_to, release, cancel, dragging, unfocus, marquee, lasso, nudge, options, set_options, overlays
- [intertwine.rs:IntertwineTool] pub struct IntertwineTool implementing Default and crate::Tool (id "intertwine")
- [objects_on_path.rs:ObjectsOnPathTool] pub struct ObjectsOnPathTool implementing Default and crate::Tool (id = "objectsOnPath")
- [dimension.rs:DimensionTool] pub struct DimensionTool implementing Default and crate::Tool ("dimension")
- [corners.rs:CornerDrag] pub struct CornerDrag with pub fn adjusting, hit, drag, step_kind, finish, overlays
- [pathtype.rs:BracketDrag] pub struct BracketDrag with pub fn hit, pub fn hit_any, pub fn drag, pub fn adjusting, pub fn finish
- [pie.rs:PieDrag] pub struct PieDrag with pub fn adjusting, pub fn hit, pub fn drag, pub fn finish, pub fn overlays
- [place.rs:PlaceTool] pub struct PlaceTool implementing Default and crate::Tool (id "place")
- [printtiling.rs:PrintTilingTool] pub struct PrintTilingTool implementing Default and crate::Tool (id "printTiling")
- [quickpen.rs:QuickPenTool] pub struct QuickPenTool implementing Default and crate::Tool (id "quickPen")
- [quickpen.rs:Stroke] pub enum Stroke { Line, ContinuousArc, SharpArc } with ALL, name, parse, next
- [readout.rs:Readout] pub enum Readout { Drag { dx: f64, dy: f64 }, Scale { sx: f64, sy: f64 }, Rotate { center: Point, angle: f64 }, Reflect { center: Point, angle: f64 }, Shear { center: Point, axis: f64, angle: f64 }, Brush { name: Option<String> } } with drag, distance_angle, to_json
- [repeat_grid.rs:GridHandles] pub struct GridHandles (id, rows_at, cols_at, corner_at, h_slider, v_slider) with of, parts
- [repeat_grid.rs:GridDrag] pub struct GridDrag with hit, adjusting, cursor, drag, finish, cancel
- [repeat_radial.rs:RadialHandles] pub struct RadialHandles with pub fields (id, center, radius, instances_at, radius_at, splitter_at) and pub fn of, parts
- [repeat_radial.rs:RadialDrag] pub struct RadialDrag with pub fn hit, adjusting, cursor, drag, finish, cancel
- [rulerguide.rs:GuideEdit] pub struct GuideEdit (Default) with pub fn busy, cancel, press, pointer, cursor, overlays
- [rulerguide.rs:NewGuide] pub struct NewGuide with pub fn new, within, pointer, overlays
- [select.rs:SelectionTool] impl Tool for SelectionTool (id="selection", busy, key, drop_press, deactivate, claims_key, hover_ended, wants_rehover, resizing, moving, readout, transforming, pointer, overlays, cursor)
- [select.rs:MoveSnap] pub(crate) struct MoveSnap with pub(crate) fn new, by_anchor, by_edge, grid_only, snap, snap_along
- [select.rs:PreviewMemo] pub struct PreviewMemo(RefCell<MemoState>) with pub fn measurements(&self) -> u64, pub fn checks(&self) -> u64
- [settings.rs:stores] pub fn stores(tool: &str) -> impl Iterator<Item = (&'static str, &'static [&'static str])> + '_
- [shape.rs:ShapeTool] pub struct ShapeTool { pub sides: u32, pub points: u32, pub anchors: u32, pub corner_radius: f64, pub star_ratio: f64, pub line_length: f64, pub line_angle: f64, pub fill_line: bool } with pub fn new(id: &str) -> Self, pub fn command(&self, start: Point, p: Point, m: Mods) -> (String, Value), pub fn command_at(&self, start: Point, p: Point, m: Mods, base: f64) -> (String, Value), and crate::Tool impl
- [shaperwidget.rs:ShaperWidget] pub struct ShaperWidget { pub group: NodeId, pub at: Point, pub construction: bool } with pub fn of(doc: &Document, selection: &Selection, isolation: Option<NodeId>, zoom: f64) -> Option<Self> and pub fn action(&self) -> Action
- [sidewidget.rs:SideWidget] pub struct SideWidget { pub id: NodeId, pub at: Point, pub sides: u32 } with pub fn of(doc: &Document, selection: &Selection, bx: &OrientedBox, zoom: f64) -> Option<Self> and pub fn for_tool(cx: &ToolContext) -> Option<(Self, OrientedBox)>
- [sidewidget.rs:SideDrag] pub struct SideDrag with pub fn adjusting(&self) -> bool, pub fn hit(cx: &ToolContext, ev: &PointerEvent) -> Option<Self>, pub fn drag(&mut self, cx: &ToolContext, p: Point) -> Vec<Action>, pub fn finish(self) -> Vec<Action>, pub fn cancel(self) -> Vec<Action>, pub fn overlays(&self, cx: &ToolContext) -> Vec<Overlay>
- [slice.rs:SliceTool] pub struct SliceTool implementing Default and Tool (id = "slice")
- [slice.rs:SliceSelectionTool] pub struct SliceSelectionTool implementing Default and Tool (id = "sliceSelection")
- [symbolism.rs:SymbolismTool] pub struct SymbolismTool with pub fields (diameter, intensity, density, symbol, style, use_pressure, method, show_brush, spray, proportional, affects_density), pub fn new(id: &str) -> Self, pub fn command(&self, cx: &ToolContext) -> (String, Value), and impl Tool
- [symbolism.rs:BrushPaintTool] pub struct BrushPaintTool with pub brush: Option<String>, impl Default, and impl Tool
- [text.rs:TypeTool] pub struct TypeTool implementing Default with pub fn new(id: &str) -> Self and pub(super) fn step_attribute(&mut self, cx: &ToolContext, key: ToolKey, mods: Mods, a: usize, b: usize, vertical: bool) -> Option<Vec<Action>>
- [three_point_arc.rs:ThreePointArcTool] pub struct ThreePointArcTool implementing Default and crate::Tool
- [touchtype.rs:TouchTypeTool] pub struct TouchTypeTool implementing Default and crate::Tool
- [trace_split.rs:TraceDivider] pub struct TraceDivider { pub id: NodeId, pub split: f64, pub ends: [Point; 2], ... } with pub fn of and pub fn split_at
- [trace_split.rs:SplitDrag] pub struct SplitDrag with pub fn hit, adjusting, cursor, drag, finish, and cancel
- [typewidget.rs:TypeWidget] pub struct TypeWidget { pub id: NodeId, pub at: Point, pub area: bool } with pub fn of, for_tool, and command
- [xform.rs:create] pub fn create(id: &str) -> Option<Box<dyn Tool>> matching rotate, reflect, scale, shear, freeTransform, eyedropper, gradient, artboard, magicWand, lasso, and measure

### Subdirectories
- [addons](./addons/README.md) — `crates/tools/src/addons` implements 14 interactive add-on `Tool` state machines for vector path editing, parametric shapes/3D boxes, lasso selection, and measurement/inspection—backed by spatial lasso acceleration in `enclosing_lasso/region.rs` and budgeted trim planning in `trim/plan.rs`—operating purely in memory over `ToolContext` to produce `Action` and `Overlay` outputs.
- [builder](./builder/README.md) — Planar region arrangement, lookup, caching, and interactive tool state machines (`FillAreaTool`, `LivePaintBucketTool`, `LivePaintSelectionTool`) for Shape Builder, Fill Area, and Live Paint workflows in `crates/tools/src/builder`.
- [distort](./distort/README.md) — Implements distortion, mesh-warp, liquify, variable stroke width, and perspective grid/plane projection math and interactive Tool state machines in `crates/tools/src/distort`.
- [draw2](./draw2/README.md) — Interactive vector drawing and editing tools in crates/tools/src/draw2 covering anchor manipulation and path splitting (AnchorTool), curvature spline drawing/editing (CurvatureTool and subpath helpers), parametric shape-family drags (FamilyTool for arc, spiral, and grids), and freehand/brush/eraser/knife/smoothing/joining tools (GestureTool with SmoothBand and gesture/ incremental preview builders).
- [guides](./guides/README.md) — `crates/tools/src/guides` implements document target collection, geometric snapping state machines, common-tangent snapping, and alignment/spacing/scale guide overlays for `vectorcraft-tools`.
- [text](./text/README.md) — Implements `Tool` for `TypeTool` along with helper modules for missing-font edit prompts (`missing.rs`), UTF-8/IME plain-text segment indexing (`plain.rs`), and threaded text port overlays and hit-testing (`ports.rs`).
- [xform](./xform/README.md) — `crates/tools/src/xform` implements pure in-memory tool state machines in `vectorcraft-tools` for artboard editing, color/appearance sampling, free/affine/gradient/freeform-gradient manipulation, non-mutating measurement, and magic-wand/lasso selection, emitting `Action`, `Overlay`, `Cursor`, and JSON option values without external I/O or global state.

## Invariants
- [lib.rs:#![forbid(unsafe_code)]] Forbids all unsafe code across the vectorcraft-tools crate.
- [lib.rs:Tool::check_option] Rejects all options by default with Err(option_check::unknown(key)); Tool::check_options validates all map entries via check_option before applying any option.
- [lib.rs:create] Falls back to NoopTool preserving tool_info(other).map(|t| t.id).unwrap_or("selection") when no tool factory matches id.
- [option_check.rs:check_values] Validates all option entries through tool.check_options(values) before mutation and prefixes errors with `tool `<id>`: `.
- [context.rs:ToolContext::tol] and [context.rs:ToolContext::grid_step] Guard against zero/degenerate divisors via self.zoom.max(1e-9) and self.doc.grid.subdivisions.max(1).
- [context.rs:ToolContext::point_tol] Clamps anchor_size to [1, 7] and enforces selection_tolerance.max(half + 2.0) so anchor/handle picking takes precedence over segments.
- [bbox.rs:scale_for_drag] Uses 1.0 when reference axis span <= 1e-9 and clamps scale magnitudes to >= 1e-4 (preserving mirror sign) to avoid degenerate zero-scale collapses.
- [input.rs:PenPose::sanitized] Drops non-finite fields, clamps tilt components to [-90.0, 90.0], wraps rotation into [0.0, 360.0) (mapping >= 360.0 to 0.0), and clamps wheel to [0.0, 1.0].
- [builder.rs:ShapeBuilderTool::start_merge] Spawns a background merge only on non-wasm32 targets when splitStroke is absent, self.cache.key matches the current CacheKey, total map segments exceed BACKGROUND_SEGMENTS (128), touched is non-empty, and spawn_merge succeeds; clamps erase tolerance to [0.0, 1000.0] (default 2.0).
- [builder.rs:ShapeBuilderTool::poll_merge] Drops a pending merge if document ID or selection changes; preserves it across a revision bump only when inputs_are verifies unchanged shapes; sets self.prepared to None if the channel disconnects so the command computes the merge synchronously.
- [direct.rs:DirectSelectionTool::pointer] Enforces a drag threshold of cx.tol(3.0) before emitting Action::Begin for Segment, TypeArea, SpinePoint, and SpineSegment drags; dispatches PointerKind::Down hits in fixed precedence from corner widgets and non-anchor brackets down through spine/mesh/direction handles, spine points, anchors, centers, frame edges, curved spine segments, ruler guides, hit_test objects, hidden selection, and marquee.
- [direct.rs:hit_anchor] Prioritizes selected objects (never occluded) ahead of unselected objects; in non-outline mode (!cx.outline), when hit_test returns HitKind::Fill, restricts unselected anchor hits to the hit leaf, its ancestry, or compound_part_at.
- [pen.rs:PenTool::pointer] Uses tol = cx.tol(5.0).max(cx.point_tol()), checks raw ev.pos before snapped p for endpoints, requires ai > 0 before closing on the first anchor, and requires pointer movement >= cx.tol(DRAG_THRESHOLD) (DRAG_THRESHOLD = 3.0) before shaping handles and reporting readout().
- [distort.rs:project_node] Checks projects_finitely(n, h) before mutating n and returns false without modifying n if composing h with any reachable Text or SymbolInstance homography produces non-finite entries via checked_then_after.
- [pathtype.rs:too_many] Stops drawing and hit-testing brackets when selection contains more than MAX_POINTS / POINTS_EACH (100_000 / 10 = 10_000) TextKind::OnPath objects.
- [place.rs:PlaceTool::pointer] Sets "showImportOptions": true only on a Shift-click under cx.tol(3.0), discards the current entry after emitting file.place, and switches to prev (defaulting to "selection") when the queue empties.
- [quickpen.rs:append] Rejects segments with chord length <= 1e-9 or non-finite, turns ContinuousArc into a straight line when arrival angle phi satisfies phi.abs() <= 1e-6 or phi.abs() >= PI - 1e-6, and subdivides arcs into cubic segments of at most FRAC_PI_2 radians.
- [repeat_grid.rs:GridDrag::hit] and [repeat_grid.rs:GridDrag::drag] Ignores drags when cmd/ctrl/alt modifiers are held or pointer is non-finite, opens "Repeat Options" undo step only on first value change, and cancels in finish() if final options equal initial options.
- [repeat_radial.rs:RadialHandles::hit] Returns None if !cx.show_bbox or !finite(p), picks the closest part within cx.tol(8.0) (REACH), and yields to bounding-box handles via !crate::select::bbox_handle_at(cx, p).
- [rulerguide.rs:GuideSnap::snap] Applies snapping in priority order: Shift -> ruler tick; PixelOp::Moving -> integer rounding; snap_to_grid -> grid step; otherwise Smart Guides (snapping_tolerance) or Snap to Point (snap_tolerance) targets.
- [select.rs:SelectionTool::pointer] Processes interactions in strict precedence: State::Loaded text threading, 9-slice guides, mirror/grid/radial/trace-split repeat controls, ruler guides, then widget/handle/center/object hits or marquee.
- [select.rs:MoveSnap::snap] Applies Targets::snap_back (returning Vec2::ZERO) before other snaps, skips ruler snapping when on_path is true, and when cx.snaps_to_pixel(PixelOp::Moving) is enabled rounds bounds top-left to whole pixels and clears all guides.
- [select.rs:PreviewMemo::current] Invalidates cached measurements whenever (cx.revision, cx.bounds_measure(), &cx.selection.objects) differs from the stored key.
- [shape.rs:ShapeTool::leave_copy] Drops Backtick copies unless pointer travel in screen points is >= COPY_SPACING (8.0), total copies < MAX_COPIES (128), draws_something(cmd, params) is true, and the command/params differ from the previous copy; ShapeTool::preview emits "command.batch" when copies are present.
- [slice.rs:pickable] SliceSelectionTool disables selection, handle hit-testing, double-click dialogs, and delete/backspace handling when cx.slices_hidden || cx.slices_locked.
- [symbolism.rs:BrushPaintTool::map] Resolves self.brush or vectorcraft_brush::current(cx.doc) against vectorcraft_brush::find(cx.doc, n) and rewrites Action::Preview("path.freehand", ...) to "brush.freehand" only when the brush exists in the document library.
- [text.rs:TypeTool::replace] and [text.rs:TypeTool::delete_ranges] Drop/commit any active typing session and clear preedit when ty.cur != t.runs (external document change), clamp offsets to edit::runs_len, and emit a single coalesced text.editRange preview over the minimal changed span via common_affixes; delete_ranges filters to a < b, sorts ranges, and deletes from back to front while shifting caret, anchor, and preedit.range.
- [text.rs:TypeTool::edit_at] and [text.rs:TypeTool::resume_edit] Defers editing via Action::Dialog(MISSING_FONT_EDIT, ...) when hitting a different story with unavailable fonts; resume_edit aborts if e.revision != cx.revision or the target text node no longer exists, and backs e.byte down to a UTF-8 char boundary.
- [three_point_arc.rs:arc_of] Returns None if CircularArc construction fails or if the resulting PathData bounds extend beyond [-MAX_COORD, MAX_COORD] in x or y.
- [touchtype.rs:TouchTypeTool::pointer] Delays starting a drag until pointer movement reaches cx.tol(1.0), emits Action::Begin("Touch Type") once, previews "text.touchType", and commits on Up only if began.

## Side Effects
- [builder.rs:spawn_merge] On non-wasm32 targets, spawns an OS thread named "vectorcraft-shape-builder-merge" via std::thread::Builder to compute merge_geometry and send the result over an std::sync::mpsc channel.
- [select.rs:PreviewMemo] Mutates internal RefCell<MemoState> (cached bounds/oriented box/per-object rect entries, measurements counter, and checks counter) via try_borrow_mut during bounds lookups (selection_bounds, selection_box, with_object_bounds).
- [text.rs:NEXT_EDIT_SESSION] Mutates process-global static Mutex<u64> counter via next_edit_session().
- [touchtype.rs:TouchTypeTool::layout] Reads global FontDb::global() and vectorcraft_text::layout_inputs(), and caches Arc<TextLayout> inside self.cache (Mutex<Option<CachedLayout>>, recovering from poison via into_inner)
- [touchtype.rs:glyph_quad] Reads global font metrics from FontDb::global()

## Verification
- Run: `cargo test -p vectorcraft-tools`
