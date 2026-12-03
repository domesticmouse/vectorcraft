# crates/tools/src/distort

## Overview
`crates/tools/src/distort` contains the vector distortion, perspective projection, puppet warp, and variable-width stroke tools for `vectorcraft-tools`:
- `arap.rs`: Two-step As-Rigid-As-Possible (ARAP) 2D mesh deformation (`Mesh`, `BandMatrix` Cholesky solver, `Pin`, `deform`, `auto_pins`, `default_pins`).
- `puppet.rs`: `PuppetWarpTool` (`id: "puppetWarp"`), mesh/pin document helpers (`PinSet`, `rest_and_pins`), and `warp_from_rest` for applying ARAP warps to document nodes.
- `liquify.rs`: Seven Liquify distortion kernels (`LiquifyKind`), incremental dabbing/subdivision/simplification stroke engine (`Dabber`, `PathStroke`, `apply_stroke`), and `LiquifyTool`.
- `pathutil.rs`: Arc-length parameterization, evaluation, tangent, left normal, and nearest-point queries along `SubPath` and `PathData`.
- `width.rs`: Interactive `WidthTool` (`id: "width"`) for inspecting, adding, moving, copying, and deleting variable stroke width points while skipping size-locked brushed strokes.
- `perspective.rs` and `./perspective/`: Core `PerspectiveGrid` model, 1/2/3-point plane homography math, node attachment helpers, overlay generation, and grid/plane widget drag mechanics (`perspective.rs`), backed by `./perspective/` submodules for grid definitions/camera math (`define.rs`), snapping/ruler overlays (`view.rs`), automatic plane inference (`infer.rs`), the plane-switching widget (`widget.rs`), and `PerspectiveGridTool` / `PerspectiveSelectionTool` (`tools.rs`).

## Interface
- [arap.rs:BandMatrix] pub struct BandMatrix with pub fn new(n: usize, bw: usize) -> Self, pub fn len(&self) -> usize, pub fn is_empty(&self) -> bool, pub fn add(&mut self, i: usize, j: usize, v: f64), pub fn get(&self, i: usize, j: usize) -> f64, pub fn factor(&mut self) -> bool, pub fn solve(&self, b: &mut [f64])
- [arap.rs:Mesh] pub struct Mesh with pub verts: Vec<Point>, pub tris: Vec<[usize; 3]>, and methods pub fn build(outlines: &[BezPath], bounds: Rect, opt: MeshOptions) -> Mesh, pub fn locate(&self, p: Point) -> Option<(usize, [f64; 3])>, pub fn map(&self, deformed: &[Point], p: Point) -> Point, pub fn tri_area(&self, pos: &[Point], t: usize) -> f64, pub fn contains(&self, p: Point) -> bool, pub fn unmap(&self, deformed: &[Point], q: Point) -> Option<Point>, pub fn turn_at(&self, deformed: &[Point], p: Point) -> Option<f64>
- [arap.rs:MeshOptions] pub struct MeshOptions { pub resolution: usize, pub expand: f64 } with Default (resolution: 20, expand: 3.0)
- [arap.rs:Pin] pub struct Pin { pub rest: Point, pub target: Point, pub angle: Option<f64> } with pub fn new(rest: Point, target: Point) -> Self
- [arap.rs:deform] pub fn deform(mesh: &Mesh, pins: &[Pin]) -> Vec<Point>
- [arap.rs:auto_pins] pub fn auto_pins(mesh: &Mesh, count: usize) -> Vec<Point>
- [arap.rs:default_pins] pub fn default_pins(mesh: &Mesh) -> Vec<Point>
- [liquify.rs:LiquifyKind] pub enum LiquifyKind { Warp, Twirl, Pucker, Bloat, Scallop, Crystallize, Wrinkle } with parse, id, label, holds, simplifies, has_affects
- [liquify.rs:LiquifyParams] pub struct LiquifyParams (kind, width, height, angle, intensity, use_pressure, detail, simplify, simplify_on, rate, complexity, horizontal, vertical, affect_anchors, affect_in, affect_out) with new, from_json, to_json, options_json, dab_spacing, brush_bounds, falloff
- [liquify.rs:dabs] pub fn dabs(points: &[Point], spacing: f64) -> Vec<Point>
- [liquify.rs:Dab] pub struct Dab { pub c: Point, pub intensity: f64 }
- [liquify.rs:Sample] pub type Sample = (Point, f64)
- [liquify.rs:Dabber] pub struct Dabber (pub dabs: Vec<Dab>) with Default, new, samples, push, tail
- [liquify.rs:apply_stroke] pub fn apply_stroke(path: &mut PathData, dab_pts: &[Point], prm: &LiquifyParams, salt: u64) -> bool
- [liquify.rs:PathStroke] pub struct PathStroke with new, advance, finish
- [liquify.rs:reach_bounds] pub fn reach_bounds(path: &PathData) -> Option<Rect>
- [liquify.rs:HOLD_EVERY] pub const HOLD_EVERY: f64 = 0.1
- [liquify.rs:LiquifyTool] pub struct LiquifyTool (pub params: LiquifyParams, pub show_brush: bool) with new, command, and impl Tool for LiquifyTool
- [pathutil.rs:seg_lengths] pub fn seg_lengths(sp: &SubPath) -> Vec<f64>
- [pathutil.rs:fraction_at] pub fn fraction_at(sp: &SubPath, seg: usize, t: f64) -> f64
- [pathutil.rs:eval_fraction] pub fn eval_fraction(sp: &SubPath, f: f64) -> Option<(Point, Vec2)>
- [pathutil.rs:tangent] pub fn tangent(c: &vectorcraft_geom::CubicBez, t: f64) -> Vec2
- [pathutil.rs:left_normal] pub fn left_normal(t: Vec2) -> Vec2
- [pathutil.rs:nearest_fraction] pub fn nearest_fraction(path: &PathData, p: Point) -> Option<(usize, f64, Point, Vec2, f64)>
- [perspective.rs:define] pub mod define
- [perspective.rs:infer] pub mod infer
- [perspective.rs:view] pub mod view
- [perspective.rs:widget] pub mod widget
- [perspective.rs:GridDefinition] pub use define::GridDefinition
- [perspective.rs:Rgb] pub use define::Rgb
- [perspective.rs:Station] pub use define::Station
- [perspective.rs:Homography] pub use vectorcraft_geom::Homography
- [perspective.rs:PerspectiveGridTool] pub use tools::PerspectiveGridTool
- [perspective.rs:PerspectiveSelectionTool] pub use tools::PerspectiveSelectionTool
- [perspective.rs:DOC_KEY] pub const DOC_KEY: &str = "perspectiveGrid"
- [perspective.rs:PLANE_DIALOG] pub const PLANE_DIALOG: &str = "perspectivePlane"
- [perspective.rs:MAX_DEPTH] pub const MAX_DEPTH: f64 = 1.0e6
- [perspective.rs:Plane] pub enum Plane { Left, Right, Ground, None } with parse, id, color, ALL
- [perspective.rs:Axis] pub enum Axis { X, Y, Z }
- [perspective.rs:WidgetGeom] pub type WidgetGeom = (Vec<(Plane, [Point; 4])>, (Point, f64))
- [perspective.rs:constrain_move_delta] pub fn constrain_move_delta(delta: Vec2) -> (Vec2, Vec2)
- [perspective.rs:PerspectiveGrid] pub struct PerspectiveGrid with preset, offset, placed_offset, set_offset, from_doc, effective, current, store, adopt_stored_attachments, definition_json, merged, validate, planes, axes, homography, homography_at, plane_delta, depth_at, transform_map, attachment_of, plane_bounds, domain, right_extent, to_plane, to_page, attach_map, attach_map_with, attach_homography, size_homography, move_map, attached_plane, lines, pub(crate) line_steps, widget, widget_hit, plane_widgets
- [perspective.rs:PlaneDrag] pub struct PlaneDrag { pub plane: Plane, ... } with hit, preview, options
- [perspective.rs:attachment] pub fn attachment(n: &Node) -> Option<(Plane, f64)>
- [perspective.rs:attached_roots] pub fn attached_roots(doc: &Document) -> Vec<(NodeId, Plane, f64)>
- [perspective.rs:set_attachment] pub fn set_attachment(n: &mut Node, plane: Plane, depth: f64)
- [perspective.rs:release] pub fn release(n: &mut Node)
- [perspective.rs:in_quad] pub(crate) fn in_quad(q: &[Point; 4], p: Point) -> bool
- [perspective.rs:grid_overlays] pub fn grid_overlays(doc: &Document, tol: f64) -> Vec<Overlay>
- [perspective.rs:grid_overlays_in] pub fn grid_overlays_in(doc: &Document, tol: f64, place: Option<widget::WidgetPlace>) -> Vec<Overlay>
- [puppet.rs:mesh_input] pub fn mesh_input(doc: &Document, ids: &[NodeId]) -> Option<(Vec<BezPath>, Rect)>
- [puppet.rs:mesh_for] pub fn mesh_for(doc: &Document, ids: &[NodeId], expand: f64) -> Option<Mesh>
- [puppet.rs:RestPins] pub type RestPins = (Vec<Arc<Node>>, Option<Vec<PuppetPin>>)
- [puppet.rs:rest_and_pins] pub fn rest_and_pins(doc: &Document, ids: &[NodeId]) -> Option<RestPins>
- [puppet.rs:PinSet] pub struct PinSet { pub ids: Vec<NodeId>, pub pins: Vec<PuppetPin>, pub auto: bool, pub mesh: Mesh, pub deformed: Vec<Point>, .. } with methods of, rest_of, turn_of, params
- [puppet.rs:warp_from_rest] pub fn warp_from_rest(doc: &mut Document, ids: &[NodeId], pins: Vec<PuppetPin>, expand: f64) -> Result<(), String>
- [puppet.rs:PuppetWarpTool] pub struct PuppetWarpTool implementing Default and Tool (id: "puppetWarp")
- [../distort.rs:create] pub fn create(id: &str) -> Option<Box<dyn Tool>> (parent module `distort.rs`)
- [width.rs:WidthTool] pub struct WidthTool implementing Default and Tool (id: "width")
- [width.rs:stroke_owner] pub fn stroke_owner(doc: &Document, id: NodeId) -> NodeId
- [width.rs:KEEPS_SIZE] pub const KEEPS_SIZE: &str
- [width.rs:sides_at] pub fn sides_at(st: &StrokeLayer, t: f64) -> (f64, f64) (declared pub inside private mod width; not re-exported by distort.rs)

### Subdirectories
- [perspective](./perspective/README.md) — Implements perspective grid definitions and camera math (`define.rs`), grid snapping and ruler overlays (`view.rs`), automatic plane inference (`infer.rs`), the plane-switching widget (`widget.rs`), and the `PerspectiveGridTool` and `PerspectiveSelectionTool` implementations (`tools.rs`).

## Invariants
- [arap.rs:BandMatrix::add] Symmetrizes indices so i >= j and checks debug_assert!(i - j <= self.bw, "outside band") for lower-band storage
- [arap.rs:BandMatrix::factor] Returns false if any Cholesky diagonal value s <= 0.0 or !s.is_finite()
- [arap.rs:Mesh::build] Clamps expanded side and cell size to >= 1e-3, resolution to >= 1, and grid dimensions nx/ny to >= 1; numbers vertices row-by-row to preserve banded adjacency
- [arap.rs:Mesh::bary] Falls back to [1.0, 0.0, 0.0] when triangle determinant |den| < 1e-18
- [arap.rs:Mesh::unmap] Skips triangles with |den| < 1e-18, accepts points with minimum barycentric weight >= -1e-9, and chooses the triangle with largest minimum barycentric depth when folded
- [arap.rs:deform] Returns rest mesh if verts or pins are empty or step-1 factor() fails, and returns step1 if step-2 factor() fails; applies PIN_WEIGHT (1.0e5) and Tikhonov regularization REG (1.0e-7), skipping edges with squared length < 1e-18
- [arap.rs:default_pins] Caps limb-end pin placement at MAX_AUTO_PINS (12) and fills up to 3 pins via spread_pins when cells are available
- [liquify.rs:LiquifyParams::from_json] Clamps width and height to 0.5..=10_000.0, intensity/horizontal/vertical (dividing values > 1.0 by 100.0) to 0.0..=1.0, detail to 1.0..=10.0, simplify to 0.0..=100.0, rate to -180.0..=180.0, and complexity to 0.0..=15.0
- [liquify.rs:LiquifyParams::dab_spacing] Floors dab_spacing and detail_spacing at 0.5; falloff returns (1.0 - r2)^2 for elliptical r2 < 1.0 and 0.0 outside
- [liquify.rs:Dabber::push] Caps dabs at MAX_DABS (20_000), clamps pressure-derived intensity to 0.0..=1.0, and emits repeated zero-distance dabs (len < 1e-12) only when holds is true (Twirl, Pucker, Bloat)
- [liquify.rs:subdivide] Caps subpath anchor count at MAX_ANCHORS (20_000) and converts touched straight segments to cubic handles before splitting
- [liquify.rs:apply_dab] Converts AnchorKind::Smooth to AnchorKind::Corner when kind == LiquifyKind::Crystallize and any point on the anchor moves
- [liquify.rs:simplify] Preserves at least 4 anchors on closed subpaths and 3 on open subpaths, and runs only in the union of modified dab bounds when simplify_tolerance() > 0.0
- [liquify.rs:LiquifyTool::new] Falls back to LiquifyKind::Warp when LiquifyKind::parse(id) returns None
- [liquify.rs:LiquifyTool::pointer] Drops drag samples closer than cx.tol(2.0) to the last sample, caps points at crate::MAX_STROKE_SAMPLES, and clamps Alt-drag brush resize width/height to 1.0..=10_000.0
- [liquify.rs:LiquifyTool::tick] Ignores non-finite or non-positive dt, caps repeat holds per tick at MAX_HOLDS_PER_TICK (600), and adds no samples past crate::MAX_STROKE_SAMPLES
- [liquify.rs:LiquifyTool::check_option] Enforces matching tool id and option bounds (width/height/diameter in 0.5..=10_000.0, finite angle, intensity/horizontal/vertical in 0.0..=100.0, detail in 1.0..=10.0, simplify in 0.0..=100.0, rate in -180.0..=180.0, complexity in 0.0..=15.0); set_option ignores tool id changes
- [pathutil.rs:fraction_at] Returns 0.0 when total subpath length <= 1e-12 and clamps t and the returned fraction to 0.0..=1.0 using arc-length tolerance ACC (1e-4)
- [pathutil.rs:eval_fraction] Clamps fraction f to 0.0..=1.0 and returns the first anchor with tangent (1.0, 0.0) when segment_count() is 0
- [pathutil.rs:tangent] Falls back from cubic derivative to a finite-difference chord and then p3 - p0, returning Vec2::new(1.0, 0.0) when length <= 1e-12
- [perspective.rs:PerspectiveGrid::preset] Clamps kind to 1..=3, floors artboard dimensions at 1.0, and computes cell = (w / 30.0).max(1.0).round()
- [perspective.rs:PerspectiveGrid::validate] Requires kind in 1..=3, finite numeric geometry fields and inferred coordinates within 4.0e6, positive distance/cell/extent/height, |origin[1] - horizon| >= 1e-6, all plane offset() and placed_offset() values finite within MAX_DEPTH (1.0e6) and in front of the viewer (1.0 + d * axis_col(n)[2] > 1e-9), and valid validate_definition()
- [perspective.rs:PerspectiveGrid::merged] Ignores patch keys "ids", "attached", and "inferred", calls reconcile and keep_positioning_valid, and validates the merged grid before returning Ok
- [perspective.rs:PerspectiveGrid::frame_homography] Rejects non-finite depths, origin w <= 1e-9 (behind viewer), and singular matrices (|det| <= 1e-15) by returning None
- [perspective.rs:PerspectiveGrid::attach_homography] Guards zero-width/height bounds at 1e-9 before computing scale factors
- [perspective.rs:PerspectiveGrid::depth_at] Returns None if the resulting depth is non-finite or |d| > MAX_DEPTH (1.0e6)
- [perspective.rs:PerspectiveGrid::line_steps] Returns None for non-finite/non-positive cell or non-finite domain sizes, doubles step size until len / s <= 120.0, and clamps step index count to 0..=120 (at most 121 lines per axis)
- [perspective.rs:PerspectiveGrid::widget_hit] Tests the Plane::None circle at r * 1.5 before testing face quads with [perspective.rs:in_quad] (1e-12 collinearity tolerance, either winding)
- [perspective.rs:PlaneDrag::hit] and [perspective.rs:grid_overlays_in] Return None / empty Vec when !g.visible
- [perspective.rs:PerspectiveGrid::store] Clears attached on the stored grid JSON in Document.unknown[DOC_KEY] after migrating legacy node attachments via adopt_stored_attachments
- [perspective.rs:set_attachment] Substitutes 0.0 when depth is non-finite; [perspective.rs:release] preserves rec.projection if Some while clearing plane/depth, else sets extras.perspective = None; [perspective.rs:mapped_bounds] returns None if any node bounds or path points map beyond the horizon
- [perspective.rs:drag_handle] Enforces cell >= 0.5 and extent/height >= cell, applies Shift/Alt constraints, and reverts to the pre-drag grid if validate() fails
- [perspective.rs:cell_steps] Guards division by cell with .max(1e-9) and clamps step count to 1.0..=1.0e6
- [puppet.rs:rest_and_pins] Uses stored rest and pins only when doc.puppet matches ids and p.holds(doc, ids); otherwise resets rest: q.at and angle: q.angle.map(|_| 0.0)
- [puppet.rs:warp_from_rest] Rejects empty/missing inputs ("nothing to warp"), any pin whose rest point is outside the mesh (!mesh.contains(q.rest)), and vanished target nodes ("the artwork is gone"); when pins is empty, resets rest to current nodes without warping
- [puppet.rs:PuppetWarpTool::set_option] Clamps finite "expand" values to 0.0..=1000.0
- [puppet.rs:PuppetWarpTool::check_option] Enforces boolean for "showMesh"/"selectAllPins", 0.0..=1000.0 for "expand", and rejects unknown or read-only ("pins", "selected") keys
- [puppet.rs:PuppetWarpTool::pins] Uses non-panicking Mutex::lock().ok() and invalidates the cached PinSet whenever selection ids, Arc::ptr_eq on nodes or doc.puppet, or expand changes (Key::same)
- [puppet.rs:PuppetWarpTool::key] Pressing Escape during an active drag restores selected pins from before_drag and emits Action::Cancel; claims_key claims Delete/Backspace only when no drag is active and at least one selected pin index is within bounds
- [width.rs:SAME_T] Width points within 1e-6 in parameter t are treated as the same location (discontinuous width point)
- [width.rs:stroke_of] Considers only strokes where s.visible && s.width > 0.0 && !s.paint.is_none()
- [width.rs:WidthTool::keeps_size] Skips strokes where vectorcraft_brush::keeps_brush_size(&lib, st) is true during edit_spot_at, live_hover, claims_key, Delete handling, and selection overlays; pressing/double-clicking when only brushed strokes are in reach emits Action::Status(KEEPS_SIZE.into())
- [width.rs:WidthTool::pointer] Clamps Width drag side widths to >= 0.0, clamps Group Move t values to 0.0..=1.0, sorts Group profile points by t via total_cmp, and snaps single-point Move/Copy onto existing WPoint positions within cx.tol(5.0)
- [width.rs:WidthTool::drop_press] Ends an active drag and restores selected width points to before_press
- [width.rs:WidthTool::deactivate] Commits an active drag on deactivation

## Side Effects
- [liquify.rs:apply_stroke] Mutates path: &mut PathData in place when any dab moves a point
- [liquify.rs:LiquifyTool::pointer], [liquify.rs:LiquifyTool::tick], [liquify.rs:LiquifyTool::key], [liquify.rs:LiquifyTool::deactivate] Mutate tool stroke/hover/sizing state and params.width/height (during Alt-drag resize) and emit Action::Begin, Action::Preview ("object.liquify"), Action::Commit, and Action::Cancel
- [perspective.rs:PerspectiveGrid::store] and [perspective.rs:PerspectiveGrid::adopt_stored_attachments] Mutate doc.unknown[DOC_KEY] and migrate legacy attachments onto Node::extras_mut().perspective via doc.node_mut
- [perspective.rs:set_attachment] and [perspective.rs:release] Mutate n.extras_mut().perspective on target nodes
- [puppet.rs:warp_from_rest] Mutates target Node entries in doc via doc.node_mut and updates doc.puppet = Some(Arc::new(PuppetPins { ... }))
- [puppet.rs:PuppetWarpTool::pins] Updates internal Mutex<Option<Arc<Cached>>> cache (cleared in PuppetWarpTool::deactivate)
- [width.rs:WidthTool::keeps_size] Caches parsed vectorcraft_brush::library(cx.doc) per cx.revision in internal Cell<Option<BrushesAt>> (self.brushes)
- [puppet.rs:PuppetWarpTool::pointer], [puppet.rs:PuppetWarpTool::key], [puppet.rs:PuppetWarpTool::deactivate] Emit Tool actions ("select.set", "object.puppetWarp", Begin, Preview, Commit, Cancel, Notify("pins")) to mutate document state via the command pipeline
- [width.rs:WidthTool::pointer], [width.rs:WidthTool::key], [width.rs:WidthTool::deactivate] Emit Tool actions ("stroke.widthProfile.set", "stroke.widthPoint.copy", "stroke.widthPoint.set", Begin, Preview, Commit, Dialog("widthPoint"), Status) in pointer/deactivate and "stroke.widthPoint.remove" in key to mutate document state via the command pipeline

## Verification
- Run: `cargo test -p vectorcraft-tools`
