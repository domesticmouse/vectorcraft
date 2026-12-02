# vectorcraft-pathops

Path operations for VectorCraft: booleans, the Pathfinder panel, Shape Builder regions, Live Paint planar maps, offset path, outline stroke, simplify and the other Object → Path commands. Everything takes and returns `vectorcraft_geom::PathData`.

## Booleans (curve-preserving)

```rust
pub enum BoolOp { Union, Intersect, Difference, Xor }
pub fn boolean(a: &PathData, a_rule: FillRule, b: &PathData, b_rule: FillRule, op: BoolOp) -> PathData;
pub fn try_boolean(.., precision: f64) -> Result<PathData, PathOpsError>; // errors on NaN/inf
pub fn boolean_n(paths: &[(&PathData, FillRule)], pred: impl Fn(&[bool]) -> bool) -> PathData;
pub fn unite_all(paths: &[(&PathData, FillRule)]) -> PathData;   // fast many-shape union
pub fn normalize(path: &PathData, rule: FillRule) -> PathData;   // resolve self-overlaps
pub fn area(path: &PathData, rule: FillRule) -> f64;             // exact filled area
```

The engine is `linesweeper` (a robust sweep line that works directly on cubic Béziers, so there's no polygon flattening). The sweep splits curves at intersections and y-extrema. Afterwards:

- pieces that lie on one input cubic are rebuilt exactly as a single sub-curve of that cubic;
- other smooth joints (for example, in stroker output) are refitted by least squares within `DEFAULT_PRECISION` (0.01 pt);
- collinear line pieces are merged;
- the inputs' own anchors are always kept;
- slivers narrower than the precision are dropped.

Output contours are simple and consistently oriented: outer contours and holes wind in opposite directions, so the result fills the same under either fill rule. Open subpaths are closed implicitly because they're treated as filled.

## Pathfinder / Shape Builder

```rust
pub struct Shape { pub path: PathData, pub rule: FillRule, pub key: u64 } // key = paint identity
pub enum PathfinderOp { Unite, MinusFront, Intersect, Exclude, Divide, Trim, Merge, Crop, Outline, MinusBack }
pub fn pathfinder(op: PathfinderOp, shapes: &[Shape] /* back → front */) -> Vec<Shape>;

pub struct Region { pub path: PathData, pub sources: Vec<usize> }
pub fn regions(shapes: &[Shape]) -> Vec<Region>;            // all faces of the arrangement
pub fn region_at(shapes: &[Shape], p: Point) -> Option<Region>;
pub fn merge_regions(regions: &[&Region]) -> PathData;      // Shape Builder merge = union
pub fn shape_builder(shapes: &[Shape]) -> (Vec<Region>, Vec<Shape>); // (regions, open-path pieces)
```

Each result takes its key as follows:

| Operation | Result |
|---|---|
| Unite, Intersect, Exclude, Minus Back | Takes the front-most key |
| Minus Front | Takes the back-most key |
| Divide | One shape per face, keyed by the front-most shape that covers the face |
| Trim | One shape for each object that is still visible |
| Merge | Joins touching visible parts that share a key; each connected component becomes one shape |
| Crop | Keeps the visible parts of the lower objects inside the front-most object |
| Outline | Returns open edge paths, split at every junction; coincident edges are de-duplicated, and each keeps the front-most key |

## Live Paint

```rust
pub fn live_paint(shapes: &[Shape] /* back → front */) -> (Vec<Region>, Vec<Shape>); // (faces, edges)
pub fn interior_point(path: &PathData) -> Option<Point>;
```

Unlike `regions`, which splits the filled areas of closed shapes, `live_paint` treats every path as an edge, open paths included. Three crossing lines enclose a triangle, a line across a rectangle splits it in two, and an area enclosed by paths becomes a face even when nothing fills it. Each face lists the inputs whose fill covers it; the list is empty for an area that is only enclosed by paths. Each edge is a piece of a path, split wherever another path meets it, and keeps the key of the front-most input it lies on.

`shape_builder` gives the Shape Builder's regions. With closed paths only, they are the `regions`. Once an open path is among them, they are the `live_paint` faces, so a stroke-only line across a shape splits it and lines can enclose a region of their own. The second list holds the pieces of each path that has no closed subpath, keyed by its index, so the Shape Builder can delete them one by one. The caller closes any open path whose fill should count. Inputs with more than `SHAPE_BUILDER_MAX_SEGMENTS` segments fall back to the filled areas. When the paths cross each other so often that the sweep cuts them into more than `SHAPE_BUILDER_MAX_MAP_EDGES` pieces, it skips the full map and returns only the regions of the filled areas, which are capped on their own: a filled shape apart from open paths that cross too often still has its region.

```rust
pub struct Adjacency { pub faces: Vec<MapFace>, pub edges: Vec<MapEdge>, pub slivers: Vec<PathData>, pub outlines: Vec<MapOutline> }
pub struct MapEdge { pub path: PathData, pub sources: Vec<usize>, pub left: Option<usize>, pub right: Option<usize>, pub piece: usize }
pub fn adjacency(shapes: &[Shape], precision: f64) -> Option<Adjacency>;
```

`adjacency` maps the paths as `live_paint` does and also reports, for each edge, every input it lies on and the faces on its left and right as it runs along its path (document coordinates, y down). A line drawn on top of another keeps both inputs on the edge, whatever the input order. A piece of line that ends inside a face has that face on both sides. Faces narrower than `precision` are listed as slivers, and `outlines` holds the outer boundary of each connected piece of the paths. It returns `None` for more than `SHAPE_BUILDER_MAX_SEGMENTS` segments, non-finite input or a `precision` that is not a positive number.

## Offset / stroke

```rust
pub use kurbo::{Cap, Join};
pub fn offset_path(path: &PathData, delta: f64, join: Join, miter_limit: f64) -> PathData; // delta < 0 insets
pub fn try_offset_path(path: &PathData, delta: f64, join: Join, miter_limit: f64) -> Result<PathData, PathOpsError>;
pub fn outline_stroke(path: &PathData, width: f64, cap: Cap, join: Join, miter_limit: f64) -> PathData;
```

`outline_stroke` passes the path to `kurbo::stroke` and then normalizes the result, which removes the overlaps at joins. `offset_path` computes `fill ∪ stroke(2|d|)` for a positive offset and `fill − stroke(2|d|)` for a negative one.

## Path editing

```rust
pub fn simplify(path: &PathData, tolerance: f64) -> PathData;
pub fn simplify_with(path: &PathData, opts: &SimplifyOptions) -> PathData; // tolerance, corner_angle_deg, straight_lines
pub fn smooth(path: &PathData, amount: f64) -> PathData;
pub fn remove_redundant_points(path: &PathData, tolerance: f64) -> PathData;
pub fn add_anchor_points(path: &PathData) -> PathData;
pub fn average(path: &PathData, selection: &[(usize, usize)], axis: AverageAxis) -> PathData;
pub fn join(paths: &[PathData], tolerance: f64) -> PathData;
pub fn split_into_grid(rect: Rect, rows: usize, cols: usize, gutter: f64) -> Vec<PathData>;
```

`simplify` fits least-squares cubics with fixed end tangents, then reparameterizes with Newton steps and splits at the point of worst error. Any anchor that turns more than the corner threshold (30° by default) stays a corner.

## Limits

Every boolean, Pathfinder operation, region map and normalization goes through one sweep. The `try_` functions
(`try_boolean`, `try_normalize`, `try_unite_all`, …) refuse input it can't sweep with a [`PathOpsError`](src/lib.rs)
rather than answering with part of the art missing. The others have no error to return: `boolean`, `normalize` and
`area` answer an empty path or 0, and `unite_all` leaves a refused input out of the union, or answers an empty path
when the inputs together are refused.

- `NonFinite`: a coordinate is NaN or infinite.
- `Degenerate`: the coordinates are so large that the sweep's tolerance would pass one unit (`MAX_SWEEP_EPS`), so
  features thinner than it would collapse. A panic inside the sweep on rare near-degenerate input is caught and
  reported as `Degenerate` too (on native builds; on the web a panic aborts).
- `OpenPath`: the sweep could not form closed contours from what it was given (open subpaths are closed before it).
- `TooComplex`: more than [`MAX_SEGMENT_PAIRS`](src/budget.rs) pairs of segments have overlapping bounds. They
  are counted exactly before the sweep, in O(n log n). This bounds what the sweep is given, not how many times the
  segments cross: a compact path that crosses itself many times can stay under it and still take seconds.

Results are refitted within the precision (`DEFAULT_PRECISION`, unless `try_boolean`, `unite_all_with`,
`try_unite_all_with` or `pathfinder_with` is given one) and contours thinner than it on average are dropped as slivers
(see Booleans above).

## Caveats

- linesweeper is still in beta. When two identical curves overlap, the sweep can leave a tiny lens between them; the sliver filter removes it.
- The Outline op finds split points by snapping to arrangement junctions with a small tolerance.
- The quality of offsets depends on kurbo's parallel-curve stroker. Its output is refitted, so offset results have more anchors than boolean results.

## Subdirectories & Boundaries
- [src](./src/README.md) - Consolidated component package summary for `crates/pathops/src` (`vectorcraft-pathops`), covering pure in-memory curve-preserving booleans, Pathfinder/planar operations, stroke outlining and offsetting, path simplification/smoothing/editing, cubic Bézier fitting, anisotropic trapping, and path addons (`./addons` and `./planar`).

## Interface
- [src/lib.rs:addons] pub mod addons exposing cleanup, keep_shape, pathtools, pen, segment_reshape, and stencil submodules.
- [src/lib.rs:PathOpsError] pub enum PathOpsError { NonFinite, OpenPath, Degenerate, TooComplex } deriving Clone, Copy, Debug, PartialEq, Eq, thiserror::Error.
- [src/lib.rs:pub use] Re-exports public APIs from boolean, edit, fit, offset, pathfinder, planar, and trap modules (BoolOp, DEFAULT_PRECISION, area, boolean, boolean_n, normalize, try_area, try_boolean, try_boolean_n, try_normalize, try_unite_all, try_unite_all_with, unite_all, unite_all_with, AverageAxis, SIMPLIFY_LEVEL, SMOOTH_AUTO_LEVEL, SimplifiedPart, SimplifyOptions, add_anchor_points, auto_simplify_level, average, join, remove_anchor, remove_anchors, remove_redundant_points, simplify, simplify_level_tolerance, simplify_part, simplify_with, smooth, smooth_level, smooth_options, split_into_grid, fit_cubics, fit_cubics_through, Cap, Join, MAX_OFFSET_SEGMENT_PAIRS, offset_path, outline_stroke, stroke_region, try_offset_path, FaceMerger, PathfinderOp, Region, Shape, merge_regions, pathfinder, pathfinder_with, region_at, regions, regions_with, regions_within, Adjacency, BuilderArrangement, MapEdge, MapFace, MapOutline, SHAPE_BUILDER_MAX_GAP, SHAPE_BUILDER_MAX_SEGMENTS, adjacency, cut_out, encloses_area, find_gaps, has_open_path, interior_point, live_paint, live_paint_with_gaps, run_around, shape_builder, shape_builder_with_gap, TRAP_HEIGHT_WIDTH_RANGE, TRAP_MAX_WIDTH, TRAP_MIN_WIDTH, trap_band).
- [src/addons.rs:pub mod] Declares pub mod cleanup, keep_shape, pathtools, pen, segment_reshape, and stencil, and re-exports Rejoined, close_nearly_closed, merge_duplicate_anchors, near_point_groups, rejoin, remove_collinear_anchors, retract_tiny_handles, PT_PER_TOLERANCE, SHARP_CORNER_DEG, remove_anchor_keep_shape, simplify_anchors_keep_shape, simplify_keep_shape, ReshapeMode, reshape_segment.
- [src/boolean.rs:DEFAULT_PRECISION] pub const DEFAULT_PRECISION: f64 = 0.01.
- [src/boolean.rs:BoolOp] pub enum BoolOp { Union, Intersect, Difference, Xor } with pub fn apply(self, a: bool, b: bool) -> bool.
- [src/boolean.rs:Multi] pub(crate) struct Multi(Vec<(usize, i32)>) implementing Add, AddAssign, and linesweeper::topology::WindingNumber with pub(crate) fn iter(&self).
- [src/boolean.rs:Arrangement] pub(crate) struct Arrangement { top: Topology<Multi>, rules: Vec<FillRule>, tidy: Tidy } with new, new_budgeted, covered, contours_where, contours_covering, try_contours, distinct_masks, and junctions.
- [src/boolean.rs:Tidy] pub(crate) struct Tidy { pub(crate) precision: f64, ... } with free, keeping, and repair.
- [src/boolean.rs:Seg] pub(crate) struct Seg { pub(crate) c: CubicBez, pub(crate) line: bool } with Seg::line, to_seg, segs_to_subpath, and tidy_segments.
- [src/boolean.rs:inside] pub(crate) functions inside, fill_bezpath, eps_for, snap_horizontals, contours_to_path, all_contours_to_path, is_sliver, normalize_bez, try_unite_all_upright, and unite_all_upright.
- [src/boolean.rs:normalize] pub fn normalize(path: &PathData, rule: FillRule) -> PathData and pub fn try_normalize(path: &PathData, rule: FillRule) -> Result<PathData, PathOpsError>.
- [src/boolean.rs:boolean] pub fn boolean(a: &PathData, a_rule: FillRule, b: &PathData, b_rule: FillRule, op: BoolOp) -> PathData and pub fn try_boolean(a: &PathData, a_rule: FillRule, b: &PathData, b_rule: FillRule, op: BoolOp, precision: f64) -> Result<PathData, PathOpsError>.
- [src/boolean.rs:boolean_n] pub fn boolean_n(paths: &[(&PathData, FillRule)], pred: impl Fn(&[usize]) -> bool) -> PathData and pub fn try_boolean_n(paths: &[(&PathData, FillRule)], pred: impl Fn(&[usize]) -> bool) -> Result<PathData, PathOpsError>.
- [src/boolean.rs:unite_all] pub fn unite_all(paths: &[(&PathData, FillRule)]) -> PathData, pub fn unite_all_with(paths: &[(&PathData, FillRule)], precision: f64) -> PathData, pub fn try_unite_all(paths: &[(&PathData, FillRule)]) -> Result<PathData, PathOpsError>, and pub fn try_unite_all_with(paths: &[(&PathData, FillRule)], precision: f64) -> Result<PathData, PathOpsError>.
- [src/boolean.rs:area] pub fn area(path: &PathData, rule: FillRule) -> f64 and pub fn try_area(path: &PathData, rule: FillRule) -> Result<f64, PathOpsError>.
- MAX_SWEEP_EPS (referenced sweep tolerance ceiling constant, 1.0).
- [src/budget.rs:MAX_SEGMENT_PAIRS] pub const MAX_SEGMENT_PAIRS: usize = 1 << 22.
- [src/budget.rs:overlaps_within] pub(crate) fn overlaps_within(boxes: &[Rect], cap: usize) -> bool, sweep_fits_within, and sweep_fits.
- [src/edit.rs:SimplifyOptions] pub struct (Clone, Copy, Debug, PartialEq, Default) configuring tolerance, corner_angle_deg, straight_lines, smooth, smooth_moved_only, free_start, and free_end for simplify_with.
- [src/edit.rs:simplify] pub fn(path: &PathData, tolerance: f64) -> PathData simplifying with default corner_angle_deg (30.0).
- [src/edit.rs:SIMPLIFY_LEVEL] pub const f64 = 50.0 (slider midpoint for 1 pt tolerance).
- [src/edit.rs:simplify_level_tolerance] pub fn(level: f64) -> f64 converting Simplify slider level (0..=100) to tolerance in points.
- [src/edit.rs:auto_simplify_level] pub fn(size: f64) -> f64 computing Auto-Simplify level from path bounding-box longer side.
- [src/edit.rs:simplify_with] pub fn(path: &PathData, opts: &SimplifyOptions) -> PathData performing least-squares cubic Bézier refitting per subpath.
- [src/edit.rs:MAX_FIT_SAMPLES] pub(crate) const usize = 1 << 20 sample cap per fitted segment run.
- [src/edit.rs:MAX_RUN_RESULT] pub(crate) const usize = 1 << 21 output segment cap per run before remaining segments pass through unchanged.
- [src/edit.rs:sample_steps] pub(crate) fn(c: &CubicBez, tol: f64) -> usize computing sample count along a cubic Bézier within SAMPLE_GAP * tol.
- [src/edit.rs:simplify_run_within] pub(crate) fn(run: &[Seg], opts: &SimplifyOptions, budget: usize, ends: Option<Vec2>) -> Vec<Seg> refitting a segment run within a sample budget.
- [src/edit.rs:SimplifiedPart] pub struct (Clone, Debug, PartialEq) containing path, segments (BTreeSet<(usize, usize)>), and anchors (BTreeMap<(usize, usize), (usize, usize)>).
- [src/edit.rs:simplify_part] pub fn(path: &PathData, segments: &BTreeSet<(usize, usize)>, opts: &SimplifyOptions) -> SimplifiedPart simplifying only selected segment runs.
- [src/edit.rs:smooth] pub fn(path: &PathData, amount: f64) -> PathData pulling interior anchor handles toward Catmull-Rom-like tangents.
- [src/edit.rs:SMOOTH_AUTO_LEVEL] pub const f64 = 50.0 default Smooth slider level.
- [src/edit.rs:smooth_options] pub fn(path: &PathData, level: f64) -> SimplifyOptions building SimplifyOptions scaled to path size for Smooth slider level.
- [src/edit.rs:smooth_level] pub fn(path: &PathData, level: f64) -> PathData smoothing and refitting path subpaths at Smooth slider level.
- [src/edit.rs:remove_redundant_points] pub fn(path: &PathData, tolerance: f64) -> PathData dropping zero-length segments and merging collinear/smoothly-joinable segment pairs within tolerance.
- [src/edit.rs:remove_anchor] pub fn(sp: &mut SubPath, index: usize) -> bool removing one anchor and refitting facing neighbor handles.
- [src/edit.rs:remove_anchors] pub fn(sp: &mut SubPath, indexes: &[usize]) -> usize removing multiple anchors in descending index order with single-pass compaction.
- [src/edit.rs:add_anchor_points] pub fn(path: &PathData) -> PathData inserting an anchor at t = 0.5 of every segment.
- [src/edit.rs:AverageAxis] pub enum (Clone, Copy, Debug, PartialEq, Eq, Hash) { Horizontal, Vertical, Both }.
- [src/edit.rs:average] pub fn(path: &PathData, selection: &[(usize, usize)], axis: AverageAxis) -> PathData aligning selected anchors to their centroid along axis.
- [src/edit.rs:join] pub fn(paths: &[PathData], tolerance: f64) -> PathData joining open subpaths nearest-endpoint-first or closing a single open subpath.
- [src/edit.rs:split_into_grid] pub fn(rect: Rect, rows: usize, cols: usize, gutters: (f64, f64)) -> Vec<PathData> generating a row-major grid of closed rectangular subpaths with gutters.
- [src/fit.rs:fit_cubics] Public function (pts: &[Point], t0: Vec2, t1: Vec2, tol: f64) -> Vec<CubicBez> fitting a G1-continuous chain of cubic Béziers through polyline points within tol.
- [src/fit.rs:fit_cubics_through] Public function (pts: &[Point], t0: Vec2, t1: Vec2, tol: f64) -> Vec<CubicBez> fitting cubic Béziers through dense smooth-curve sample points within tol.
- [src/fit.rs:unit] pub(crate) helper (v: Vec2) -> Option<Vec2> returning a normalized vector or None for near-zero/non-finite inputs.
- [src/fit.rs:start_tangent] pub(crate) helper (c: &CubicBez) -> Vec2 computing the leaving tangent at p0 with fallback for retracted handles.
- [src/fit.rs:end_tangent] pub(crate) helper (c: &CubicBez) -> Vec2 computing the arriving forward tangent at p3 with fallback for retracted handles.
- [src/fit.rs:fit_single] pub(crate) function (pts: &[Point], t0: Vec2, t1: Vec2) -> (CubicBez, f64, usize) fitting a single cubic with chord-length parameterization.
- [src/fit.rs:fit_single_from] pub(crate) function (pts: &[Point], u: Vec<f64>, t0: Vec2, t1: Vec2) -> (CubicBez, f64, usize) fitting a single cubic starting from parameters u.
- [src/fit.rs:largest_second_difference] pub(crate) function (c: &CubicBez) -> f64 returning the larger control-point second difference.
- [src/fit.rs:is_straight] pub(crate) function (c: &CubicBez, tol: f64) -> bool checking whether a cubic lies within tol of its chord with handles along the chord.
- [src/fit.rs:sample] pub(crate) function (c: &CubicBez, n: usize, out: &mut Vec<Point>, include_start: bool) appending evenly spaced samples of c.
- [src/offset.rs:Cap] Re-exported kurbo::Cap.
- [src/offset.rs:Join] Re-exported kurbo::Join.
- [src/offset.rs:MAX_OFFSET_SEGMENT_PAIRS] Public constant usize = 1 << 19 (524,288) bounding overlapping segment pairs in offset planar arrangements.
- [src/offset.rs:outline_stroke] Public function (path: &PathData, width: f64, cap: Cap, join: Join, miter_limit: f64) -> PathData generating a cleaned filled outline of a stroked path.
- [src/offset.rs:stroke_region] Public function (outlines: &[BezPath]) -> PathData computing the unioned non-zero region of stroke outlines (with sweep-axis rotation when beneficial).
- [src/offset.rs:stroke_region_upright] pub(crate) function (outlines: &[BezPath]) -> PathData normalizing and uniting stroke outlines without axis rotation.
- [src/offset.rs:try_offset_path] Public function (path: &PathData, delta: f64, join: Join, miter_limit: f64) -> Result<PathData, PathOpsError> offsetting/insetting a path with finite and complexity validation.
- [src/offset.rs:offset_path] Public function (path: &PathData, delta: f64, join: Join, miter_limit: f64) -> PathData infallible wrapper around try_offset_path.
- [src/pathfinder.rs:Shape] Public struct (Clone, Debug, PartialEq) with pub path: PathData, pub rule: FillRule, pub key: u64, and pub fn new(path: PathData, rule: FillRule, key: u64) -> Self.
- [src/pathfinder.rs:PathfinderOp] Public enum (Clone, Copy, Debug, PartialEq, Eq, Hash) with variants Unite, MinusFront, Intersect, Exclude, Divide, Trim, Merge, Crop, Outline, MinusBack, HardMix, SoftMix.
- [src/pathfinder.rs:Region] Public struct (Clone, Debug, PartialEq) with pub path: PathData, pub sources: Vec<usize>, pub fn top(&self) -> Option<usize>, and pub fn contains(&self, p: Point) -> bool.
- [src/pathfinder.rs:pathfinder] Public function (op: PathfinderOp, shapes: &[Shape]) -> Vec<Shape> running pathfinder_with at DEFAULT_PRECISION.
- [src/pathfinder.rs:pathfinder_with] Public function (op: PathfinderOp, shapes: &[Shape], precision: f64) -> Vec<Shape> executing Pathfinder operations over a back-to-front shape stack.
- [src/pathfinder.rs:regions] Public function (shapes: &[Shape]) -> Vec<Region> computing arrangement faces at DEFAULT_PRECISION.
- [src/pathfinder.rs:regions_with] Public function (shapes: &[Shape], precision: f64) -> Vec<Region> computing arrangement faces refit to precision.
- [src/pathfinder.rs:regions_within] Public function (shapes: &[Shape], limit: usize) -> Option<Vec<Region>> returning arrangement faces only while their count is at most limit.
- [src/pathfinder.rs:region_at] Public function (shapes: &[Shape], point: Point) -> Option<Region> returning the arrangement face containing point.
- [src/pathfinder.rs:merge_regions] Public function (regions: &[&Region]) -> PathData uniting regions via unite_all.
- [src/pathfinder.rs:FaceMerger] Public struct with pub fn new(shapes: &[Shape]) -> Self, pub fn with_gap(shapes: &[Shape], gap: f64) -> Self, pub fn merge(&self, faces: &[&Region]) -> PathData, and pub fn merge_rest(&self, shape: usize, faces: &[&Region], merged: &[&Region]) -> PathData.
- [src/pathfinder.rs:cover] Crate-private function pub(crate) fn cover(faces: &[&Region], shapes: usize) -> Vec<bool> marking which input indices cover at least one face.
- [src/planar.rs:adjacency] Public re-export pub use adjacency::{Adjacency, MapEdge, MapFace, MapOutline, adjacency}; includes pub fn adjacency(shapes: &[Shape], precision: f64) -> Option<Adjacency>.
- [src/planar.rs:pin_ends] Crate-private re-export pub(crate) use graph::pin_ends.
- [src/planar.rs:live_paint] Public re-export pub use live_paint::{find_gaps, live_paint, live_paint_with_gaps}; includes pub fn live_paint(shapes: &[Shape]) -> (Vec<Region>, Vec<Shape>).
- [src/planar.rs:interior_point] Public re-export pub use map::interior_point (pub fn interior_point(path: &PathData) -> Option<Point>).
- [src/planar.rs:map] Crate-private re-export pub(crate) use map::{Map, Rest, map}.
- [src/planar.rs:shape_builder] Public re-exports pub use shape_builder::{BuilderArrangement, SHAPE_BUILDER_MAX_GAP, SHAPE_BUILDER_MAX_SEGMENTS, cut_out, encloses_area, has_open_path, run_around, shape_builder, shape_builder_with_gap} (with shape_builder(shapes: &[Shape]) -> (Vec<Region>, Vec<Shape>)) and crate-private re-exports pub(crate) use shape_builder::{builder, gap_inputs}.
- [src/sweep_axis.rs:turned_outlines] Crate-private function pub(crate) fn turned_outlines(outlines: &[BezPath]) -> Option<Vec<BezPath>> returning quarter-turned outlines when sweeping rotated is estimated to be cheaper.
- [src/sweep_axis.rs:turned_fills] Crate-private function pub(crate) fn turned_fills(paths: &[(&PathData, FillRule)]) -> Option<Vec<(PathData, FillRule)>> returning quarter-turned fill inputs when sweeping rotated is estimated to be cheaper.
- [src/sweep_axis.rs:unturn] Crate-private function pub(crate) fn unturn(mut path: PathData) -> PathData transforming a PathData back by UNTURN.
- [src/sweep_axis.rs:unturn_point] Crate-private function pub(crate) fn unturn_point(p: kurbo::Point) -> kurbo::Point transforming a Point back by UNTURN.
- [src/trap.rs:TRAP_MAX_WIDTH] Public constant f64 = 5000.0 (maximum trap width in points).
- [src/trap.rs:TRAP_MIN_WIDTH] Public constant f64 = 0.01 (minimum trap width in points).
- [src/trap.rs:TRAP_HEIGHT_WIDTH_RANGE] Public constant (f64, f64) = (0.01, 10.0) (clamped height/width ratio bounds).
- [src/trap.rs:trap_band] Public function (spread: &PathData, spread_rule: FillRule, into: &PathData, into_rule: FillRule, width: f64, height_width: f64, precision: f64) -> PathData computing the anisotropic trap band inside into.
- [src/addons/cleanup.rs:remove_collinear_anchors] Public function (sp: &mut SubPath, tolerance: f64) -> usize removing inner collinear corner anchors and returning the removed count.
- [src/addons/cleanup.rs:merge_duplicate_anchors] Public function (sp: &mut SubPath, distance: f64) -> usize merging adjacent anchors (and closed last-into-first) within distance.
- [src/addons/cleanup.rs:retract_tiny_handles] Public function (sp: &mut SubPath, length: f64) -> usize retracting handles with length in (EPS, length) and converting those anchors to AnchorKind::Corner.
- [src/addons/cleanup.rs:close_nearly_closed] Public function (sp: &mut SubPath, distance: f64) -> bool closing an open subpath of >= 3 anchors when its endpoints lie within distance.
- [src/addons/cleanup.rs:near_point_groups] Public function (points: &[Point], distance: f64, linked: impl Fn(usize, usize) -> bool) -> Vec<Vec<usize>> clustering non-identical, unlinked finite points within distance.
- [src/addons/cleanup.rs:Rejoined] Public struct (Clone, Debug, PartialEq) with pub members: Vec<usize> and pub path: SubPath.
- [src/addons/cleanup.rs:rejoin] Public function (pieces: &[SubPath], gap: f64) -> Vec<Rejoined> welding open SubPath pieces whose ends meet within gap into chains or closed loops.
- [src/addons/keep_shape.rs:SHARP_CORNER_DEG] Public constant f64 = 30.0 turn threshold (degrees) for protect_corners.
- [src/addons/keep_shape.rs:PT_PER_TOLERANCE] Public constant f64 = 0.02 drift (pt) per tolerance step.
- [src/addons/keep_shape.rs:remove_anchor_keep_shape] Public function (sp: &SubPath, index: usize) -> Option<(SubPath, f64)> removing one anchor, refitting facing neighbor handles, and returning the new subpath plus outline deviation in pt.
- [src/addons/keep_shape.rs:simplify_keep_shape] Public function (path: &PathData, tolerance: f64, protect_corners: bool) -> PathData removing anchors while keeping every replacement segment within tolerance pt of the original outline.
- [src/addons/keep_shape.rs:simplify_anchors_keep_shape] Public function (sp: &SubPath, tolerance: f64, may_go: &[bool]) -> SubPath simplifying only anchors marked true in may_go within tolerance.
- [src/planar/index.rs:SHEAR] pub(super) const SHEAR: Affine.
- [src/planar/index.rs:UNSHEAR] pub(super) const UNSHEAR: Affine.
- [src/planar/index.rs:Crossings] pub(super) struct Crossings(pub(super) Vec<(usize, u32)>) (impls Add, AddAssign, WindingNumber, get).
- [src/planar/index.rs:work_done] pub(super) fn work_done() -> u64 (#[cfg(test)]).
- [src/planar/index.rs:note_work] pub(super) fn note_work(n: usize) (#[cfg(test)]).
- [src/planar/index.rs:mid] pub(super) fn mid(segs: &[Seg]) -> Option<Point>.
- [src/planar/index.rs:RectIndex] pub(super) struct RectIndex<T> (cells, rest, new, with_footprint, at).
- [src/planar/index.rs:reference_budget] pub(super) fn reference_budget(n: usize, cells: usize) -> usize.
- [src/planar/index.rs:segment_footprint] pub(super) fn segment_footprint(bounds: &kurbo::Rect, seg: &PathSeg, cell: f64) -> Vec<kurbo::Rect>.
- [src/planar/adjacency.rs:Adjacency] pub struct Adjacency { pub faces: Vec<MapFace>, pub edges: Vec<MapEdge>, pub slivers: Vec<PathData>, pub outlines: Vec<MapOutline> }.
- [src/planar/adjacency.rs:MapFace] pub struct MapFace { path, area, piece }.
- [src/planar/adjacency.rs:MapEdge] pub struct MapEdge { pub path: PathData, pub sources: Vec<usize>, pub left: Option<usize>, pub right: Option<usize>, pub piece: usize }.

## Invariants
- [src/lib.rs:unsafe_code] Crate-wide #![forbid(unsafe_code)] prohibits any unsafe code.
- All path operations take and return vectorcraft_geom::PathData (or structs/collections wrapping PathData).
- Boolean, Pathfinder, region map, and normalization operations go through a single linesweeper sweep directly on cubic Béziers without polygon flattening, splitting curves at intersections and y-extrema.
- Pieces lying on a single input cubic are rebuilt exactly as a single sub-curve of that cubic; other smooth joints (e.g., stroker output) are refitted by least squares within DEFAULT_PRECISION (0.01 pt) or the explicit precision passed to try_boolean, unite_all_with, try_unite_all_with, or pathfinder_with. Collinear line pieces are merged, input anchors are always preserved, and contours/slivers thinner than the precision on average (including tiny lenses between overlapping identical curves) are dropped.
- Output contours from booleans/normalization are simple and consistently oriented: outer contours and holes wind in opposite directions so results fill identically under either FillRule.
- [src/boolean.rs:Multi] Maintains sparse (tag, winding) pairs sorted by tag, omits zero counts, and removes an entry in AddAssign when its winding reaches 0.
- [src/boolean.rs:fill_bezpath] Skips subpaths with fewer than 2 anchors and implicitly closes open subpaths (closed = true) before filled/boolean sweep operations.
- [src/boolean.rs:eps_for] Returns Err(PathOpsError::NonFinite) if any coordinate is NaN/infinite; computes eps = (m * f64::EPSILON * 64.0).max(1e-6) and returns Err(PathOpsError::Degenerate) if eps > MAX_SWEEP_EPS (1.0).
- [src/boolean.rs:snap_horizontals] Snaps on-curve y-coordinates into clusters separated by at least eps, shifts handles with their anchors, and levels handles within eps of their anchor's y.
- [src/boolean.rs:Arrangement::new_budgeted] Enforces crate::budget::sweep_fits_within(..., cap) after snap_horizontals (returning Err(PathOpsError::TooComplex) if exceeded) and wraps linesweeper Topology::from_paths in catch_unwind (mapping panics to Err(PathOpsError::Degenerate) and topology errors to Err(PathOpsError::OpenPath)).
- [src/boolean.rs:Arrangement::try_contours] Wraps contours_covering in catch_unwind and maps panics to Err(PathOpsError::Degenerate).
- [src/boolean.rs:is_sliver] Drops contours whose perimeter <= 0.0 or mean width 2.0 * area / perimeter < precision.
- [src/boolean.rs:segs_to_subpath] Returns None if segs is empty or if closed && anchors.len() < 2.
- [src/boolean.rs:try_boolean] Checks face windings against each input's signed area via windings_add_up (skipping check if windings exceed MAX_CHECKED_WINDING = 8) and retries via resolved_boolean on individually resolved contours if windings do not add up.
- [src/boolean.rs:unite_parts] Skips the second NonZero sweep only for a single part when splits_nothing holds and !comes_close(c, 2.0 * eps) (bounded by MAX_CLOSE_PAIRS = 512 comparisons per segment).
- [src/boolean.rs:WideLookups] Only considers y-axis filtering when x-window exceeds WIDE_WINDOW (64) and scanned >= len * SORT_COST (16), clamping adaptive score to [-Y_SCORE_LIMIT, Y_SCORE_LIMIT] (256) and retrying every Y_RETRY (32) lookups when negative.
- [src/boolean.rs:normalize] try_* functions (try_boolean, try_normalize, try_unite_all, try_unite_all_with, try_offset_path) return Err(PathOpsError) on refused input instead of partial geometry; normalize, boolean, boolean_n, unite_all, unite_all_with, and area return PathData::default() (or 0.0 for area) on error, while unite_all omits refused inputs or returns empty PathData if the combined input is refused, and unite_all_upright drops individual parts whose normalize_bez fails.
- [src/budget.rs:overlaps_within] Maps -0.0 to +0.0 before sorting/sweeping and returns false immediately via saturating_add once overlapping/touching bounding-box pairs exceed cap (default MAX_SEGMENT_PAIRS = 1 << 22), counted in O(n log n) before the sweep without bounding crossing count for compact self-intersecting paths.
- [src/edit.rs:simplify_level_tolerance] Clamps finite level to 0.0..=100.0 and maps non-finite level to SIMPLIFY_LEVEL (50.0).
- [src/edit.rs:auto_simplify_level] Returns 100.0 when size / 400.0 is non-finite or <= 0.0; otherwise clamps result to 0.0..=100.0.
- [src/edit.rs:simplify_subpath] Preserves subpaths with 0 segments or closed subpaths with < 2 segments unchanged, disables free_start/free_end on closed subpaths, and via no_worse keeps the original subpath when !opts.straight_lines and refitting increases anchor count.
- [src/edit.rs:simplify_run_within] Clamps tolerance to >= 1e-6 and enforces MAX_SEGMENT_SAMPLES (1 << 16), MAX_FIT_SAMPLES (1 << 20), budget (MAX_RUN_SAMPLES = 1 << 24), and MAX_RUN_RESULT (1 << 21), passing through remaining segments unchanged on budget exhaustion.
- [src/edit.rs:refit_part] With smooth_moved_only, caps fit tolerance at (2.0 * smoothing_moved).max(tol * SMOOTH_MOVED_FLOOR) (SMOOTH_MOVED_FLOOR = 0.1); converts fitted cubics to straight lines only when is_straight(c, tol * 0.02) and line_keeps_joins (within LINE_JOIN_DEG = 0.5) hold.
- [src/edit.rs:rdp] Bounds distance-check iterations by pts.len().saturating_mul(64).saturating_add(1 << 20) and keeps all remaining points in any slice once budget is exhausted.
- [src/edit.rs:simplify_part] Forces free_start = false and free_end = false, and reverts a partial run to its original segments when !opts.straight_lines and fitted.len() > run.len() (or fitted is empty).
- [src/edit.rs:smooth] Clamps amount to 0.0..=1.0, leaves subpaths with < 3 anchors unchanged, and preserves open subpath endpoints.
- [src/edit.rs:smooth_options] Clamps finite level to 0.0..=100.0 (fallback SMOOTH_AUTO_LEVEL = 50.0), treats non-finite bounds size as 0.0, and sets corner_angle_deg = SMOOTH_CORNER_DEG (179.0).
- [src/edit.rs:remove_redundant_points] Clamps tolerance to >= 1e-9, preserves at least 2 segments when closed and 1 when open, and merges non-line pairs only when end_tangent.dot(start_tangent) >= 0.99.
- [src/edit.rs:remove_anchor] Returns false without mutating sp when index >= sp.anchors.len(); clears outer handles at open ends and keeps closed = true under < 3 anchors only when len == 2 and at least one anchor has a handle.
- [src/edit.rs:remove_anchors] Filters out-of-range indices, sorts descending and deduplicates targets, and maintains the same open/closed and handle invariants as remove_anchor.
- [src/edit.rs:join] Switches from all-pairs endpoint search to comparing against open[0] only when open.len() > 200 (SEARCH_ALL); merges endpoints when distance <= tolerance and connects with a straight segment otherwise.
- [src/edit.rs:split_into_grid] Returns an empty Vec if rows == 0, cols == 0, or computed cell width/height is non-finite or <= 0.0.
- [src/fit.rs:fit_cubics] Deduplicates consecutive points within 1e-12, returns empty if < 2 points remain, and clamps tol to >= 1e-9; simplify fits least-squares cubics with fixed end tangents, reparameterizes via Newton steps, splits at worst error, and preserves corners exceeding the corner threshold (30° by default).
- [src/fit.rs:fit_cubics_through] Deduplicates consecutive points within 1e-12, returns empty if < 2 points remain, clamps tol to >= 1e-9, and bounds splitting recursion depth to MAX_SPLITS (40) in fit_through_rec.
- [src/fit.rs:fit_rec] Clamps split indices to (n * 2 / 5).max(1) from each end to ensure logarithmic depth, and caps 2-point piece handle lengths at (dist / 3.0).min(tol).
- [src/fit.rs:fit_piece] Pre-screens spans with pts.len() >= COARSE_POINTS * 2 (32), skips Newton reparameterization if initial error exceeds tol * 8.0 + chord * 0.05, and caps per-span bulge chord-deviation checks at MAX_BULGE_SAMPLES (1024.0).
- [src/fit.rs:join_pieces] Merges at most MAX_JOINS (32) consecutive fitted pieces into one output cubic.
- [src/fit.rs:fit_single_tol] Limits Newton reparameterization to MAX_REPARAM (6) iterations and stops early if best_err <= tol or error fails to decrease; fit_single_within likewise caps at MAX_REPARAM and stops on best_err > give_up or non-decreasing error.
- [src/fit.rs:generate] Falls back to seg / 3.0 handle lengths when the 2x2 determinant det.abs() <= 1e-12, non-finite, or handles < 1e-6 * seg, and caps handle lengths at seg * 4.0 + 1e-9.
- [src/fit.rs:newton] Leaves t unchanged when den.abs() < 1e-12 or non-finite, and clamps updated t to 0.0..=1.0.
- [src/fit.rs:unit] Returns None unless v.hypot() > 1e-12 && v.hypot().is_finite().
- [src/offset.rs:outline_stroke] Delegates to kurbo::stroke and normalizes the output to remove join overlaps; returns PathData::default() if width <= 0.0, !width.is_finite(), or path.is_empty().
- [src/offset.rs:stroke_bez] Compacts redundant spine vertices (STROKE_TOL = 1e-3), clamps miter_limit to >= 1.0, and closes all open stroked contours via close_all.
- [src/offset.rs:stroke_region_upright] Normalizes each non-empty outline individually with FillRule::NonZero before combining and normalizing them together so opposite raw windings do not cancel.
- [src/offset.rs:try_offset_path] Returns Err(PathOpsError::NonFinite) if !delta.is_finite() or any anchor/handle coordinate in path is non-finite (path_is_finite). Computes fill ∪ stroke(2|d|) for delta > 0 and fill − stroke(2|d|) for delta < 0 (insets, with refitted output having more anchors than boolean results); for negative delta with open subpaths (where endpoints do not meet within 1e-6), insets closed subpaths and outlines open subpaths by -delta, uniting them via try_unite_all.
- [src/offset.rs:offset_faces] Enforces the MAX_OFFSET_SEGMENT_PAIRS (1 << 19) complexity budget via Arrangement::new_budgeted, and filters out spurious contours (and their descendants via has_marked_ancestor) whose deep_point lies within d * (1.0 - 1e-4) - 1e-6 of input segments using SegmentTree (TREE_LEAF = 8, box_may_reach slack r + 1e-6 + 1e-9 * max(|x|, |y|)).
- [src/offset.rs:offset_path] Returns PathData::default() on PathOpsError::NonFinite and returns path.clone() unchanged on any other error.
- [src/offset.rs:close_if_ends_meet] Promotes an open subpath with > 2 anchors to closed when first and last anchor positions are < 1e-6 apart by merging the last anchor's h_in into the first.
- [src/pathfinder.rs:pathfinder_with] Replaces non-finite or non-positive precision with DEFAULT_PRECISION; returns empty Vec when shapes is empty or (PathfinderOp::Crop) shapes.len() < 2; routes PathfinderOp::Divide with open paths (crate::has_open_path) to crate::planar::builder(shapes, false, 0.0, precision). Expects shapes ordered back to front and assigns Shape::key by operation: Unite/Intersect/Exclude/MinusBack take the front-most key; MinusFront takes the back-most key; Divide produces one shape per face keyed by the front-most covering shape; Trim produces one shape per still-visible object; Merge joins touching visible parts sharing a key into one shape per connected component; Crop keeps visible parts of lower objects inside the front-most object; Outline snaps to arrangement junctions with a small tolerance to return deduplicated open edge paths keeping the front-most key.
- [src/pathfinder.rs:regions_of_within] Stops walking and returns None immediately once found > limit non-empty faces are encountered.
- [src/pathfinder.rs:FaceMerger::new] Allocates the planar-map fallback state (lines) only when total SubPath::segment_count across shapes is <= crate::SHAPE_BUILDER_MAX_SEGMENTS, and skips Arrangement construction when crate::has_open_path(shapes) is true.
- [src/pathfinder.rs:FaceMerger::exact] Returns None if any face has empty sources or references an index >= self.shapes.
- [src/pathfinder.rs:FaceMerger::planar] Accepts the planar map merge only when (area(&merged) - want).abs() <= 1e-9 * want.max(1.0) + DEFAULT_PRECISION * outlines; otherwise FaceMerger::merge_with falls back to merge_regions(faces).
- [src/pathfinder.rs:unite_faces] Snaps contour endpoints within 16.0 * eps (from eps_for([raw])) when snap is true or unset and copies_differ detects differing shared-edge copies, caching that boolean in OnceCell<bool>.
- [src/pathfinder.rs:outline_edges] Skips subpaths with < 2 anchors, breaks segments at arrangement junctions within reach = (scale * 1e-7).max(1e-6), and deduplicates coincident chains within 10.0 * reach while retaining the front-most shape's key.
- [src/planar.rs:live_paint] Treats all paths (including open paths) as edges: enclosed areas become faces even if unfilled, face sources list covering filled inputs (empty if only enclosed), and edges are split at path intersections and take the front-most input key.
- [src/planar.rs:shape_builder] Returns regions matching regions(shapes) when all inputs are closed, or live_paint faces when any open path is present, plus pieces of paths with no closed subpath keyed by input index; inputs exceeding SHAPE_BUILDER_MAX_SEGMENTS fall back to filled areas.
- [src/sweep_axis.rs:turn_pays] Returns false if segment count < MIN_SEGMENTS (2048) or any sampled control-point box is non-finite; caps sampling at MAX_SAMPLE (4096) via deterministic SplitMix64 stride offsets (sample_offset) and requires load(x) * MIN_GAIN < load(y) (MIN_GAIN = 1.5).
- [src/sweep_axis.rs:TURN] Applies exact quarter-turn (x, y) -> (-y, x) matched by inverse [src/sweep_axis.rs:UNTURN] (x, y) -> (y, -x); [src/sweep_axis.rs:filled_subpaths] considers only subpaths with >= 2 anchors.
- [src/trap.rs:trap_band] Returns PathData::default() if width or height_width is non-finite or <= 0.0, if spread or into is empty or contains non-finite anchor/handle coordinates (finite), or if spread.bounds() inflated by (w, w * r) does not overlap into.bounds(). Clamps width to [TRAP_MIN_WIDTH, TRAP_MAX_WIDTH], height_width to TRAP_HEIGHT_WIDTH_RANGE, and precision to <= 10.0 (falling back to DEFAULT_PRECISION if not finite and positive); strokes normalized spread in scale_non_uniform(1.0, 1.0 / r) with width 2.0 * w, Cap::Butt, Join::Miter, miter limit 4.0, restores scale, and intersects with into via try_boolean.
- [src/addons/cleanup.rs:remove_collinear_anchors] Preserves at least min_anchors(sp) (3 when sp.closed, 2 when open), never removes open endpoints, and only removes anchors whose adjacent segment ends have no handles, len > EPS, a.dot(b) > 0.0, and a.cross(b).abs() / len <= tolerance.
- [src/addons/cleanup.rs:close_nearly_closed] Returns false without modifying sp if already closed, sp.anchors.len() < 3, or endpoint distance exceeds distance.
- [src/addons/cleanup.rs:near_point_groups] Returns empty if !(distance > 0.0 && distance.is_finite()); excludes non-finite points, identical coordinates (d <= 0.0), and pairs where linked(i.min(j), i.max(j)) is true; only uses bounding-box pruning (Bucket::beyond) when distance >= 1e-150; returns groups of size > 1 sorted ascending.
- [src/addons/cleanup.rs:rejoin] Returns empty if !(gap >= 0.0 && gap.is_finite()); ignores pieces that are closed, have < 2 anchors, or have any non-finite coordinate; forbids self-closing pieces with < 3 anchors; uses grid cell size gap.max(1e-9) and TURN_SLACK (1e-6); drops non-closed chains with < 2 members (assemble).
- [src/addons/keep_shape.rs:remove_anchor_keep_shape] Returns None if sp.anchors.len() <= min_anchors (3 closed, 2 open), index is out of range or an open endpoint, or any coordinate in sp is non-finite.
- [src/addons/keep_shape.rs:simplify_keep_shape] Leaves path unchanged if !(tolerance > 0.0 && tolerance.is_finite()); leaves subpaths with non-finite coordinates or <= min_anchors unchanged; checks each replacement segment against the full original span it replaces (SAMPLES = 8, ACCURACY = 1e-6) so error does not accumulate past tolerance; never removes adjacent anchors in the same pass; preserves open ends and, when protect_corners is true, anchors turning more than SHARP_CORNER_DEG (30.0).
- [src/planar/index.rs:Crossings] Stores sparse (slot, count) pairs sorted by slot, omitting zero counts and combining duplicate slots via saturating_add; WindingNumber::single maps tag to slots 2 * tag (positive) and 2 * tag + 1 (!positive).
- [src/planar/index.rs:RectIndex::with_footprint] Clamps grid cols and rows to 1..=2 * n and halves the larger until cols * rows <= 4 * n + 4; clamps cell side lengths to >= 1e-9; caps per-footprint cells at CELLS_PER_FOOTPRINT.max(2 * cols.max(rows)) (CELLS_PER_FOOTPRINT = 64) and total cell references at reference_budget(n, cols * rows), moving overflow, non-finite rects, and non-u32 indices to rest.
- [src/planar/index.rs:segment_footprint] Caps segment subdivision to at most 4096 subsegment bounding boxes.
- [src/planar/adjacency.rs:adjacency] Returns None unless precision.is_finite() && precision > 0.0 and total SubPath::segment_count across shapes is <= SHAPE_BUILDER_MAX_SEGMENTS; reports every input an edge lies on regardless of input order, identifies left/right faces in document coordinates (y down) with the same face on both sides for a line ending inside a face, converts faces narrower than precision to slivers, and holds connected-piece outer boundaries in outlines.
- [src/planar/adjacency.rs:read] Assigns left = face_of[twin(2 * e)] and right = face_of[2 * e] for cycle edges, and assigns the smallest-area enclosing face around the edge midpoint to both left and right for spur edges (neither half-edge on faces, holes, or slivers).
- [src/planar/graph.rs:Outlines::new] Excludes zero-sized bounding boxes (width == 0 && height == 0), uses tolerance 16.0 * eps, and returns sorted deduplicated input indices from sources_at.

## Side Effects
- All documented APIs are pure in-memory transformations on PathData/Shape inputs with no I/O, filesystem, network, environment, GPU, or persistent global state mutations.
- On web (WASM) builds, a panic inside the linesweeper engine on rare near-degenerate input aborts execution instead of being caught and converted to PathOpsError::Degenerate (native builds catch the panic).
- Compact paths with many self-intersections under MAX_SEGMENT_PAIRS can incur multi-second CPU execution time during the sweep.
- [src/boolean.rs:CONTOUR_PASSES] #[cfg(test)] thread_local! Cell<usize> incremented in Arrangement::contours_where.
- [src/boolean.rs:NORMALIZE_SWEEPS] #[cfg(test)] thread_local! Cell<usize> incremented in normalize_bez.
- [src/boolean.rs:EXACT_MERGE_CURVES] #[cfg(test)] thread_local! Cell<usize> incremented in exact_merge.
- [src/boolean.rs:Tidy] Uses per-instance OnceLock (keep_by_y, by_y) and AtomicUsize/AtomicIsize (WideLookups) for lazy sorting and internal lookup-heuristic state.
- [src/edit.rs:remove_anchor] Under #[cfg(test)], calls tests::count_moves.
- [src/edit.rs:remove_anchors] Under #[cfg(test)], calls tests::count_moves.
- [src/pathfinder.rs:FACE_PATHS] Test-only (#[cfg(test)]) thread_local! Cell<usize> incremented in regions_of_within for each face outline evaluated.
- [src/sweep_axis.rs:TURNS] Test-only (#[cfg(test)]) thread_local! Cell<usize> (pub(crate)) incremented in turn_pays when a quarter turn is chosen.
- [src/addons/cleanup.rs:COLLINEAR_WORK] Test-only (#[cfg(test)]) thread_local! Cell<usize> updated by remove_collinear_anchors.
- [src/addons/cleanup.rs:NEAR_WORK] Test-only (#[cfg(test)]) thread_local! Cell<usize> updated by near_point_groups.
- [src/addons/cleanup.rs:REJOIN_WORK] Test-only (#[cfg(test)]) thread_local! Cell<usize> updated by Weld::link during rejoin.
- [src/addons/pathtools/tangents.rs:EXTREMES] Test-only (#[cfg(test)]) thread_local! Cell<usize> incremented in each_extreme to count segment evaluations during tests.
- [src/planar/index.rs:WORK] #[cfg(test)] thread_local! Cell<u64> incremented via [src/planar/index.rs:note_work] during [src/planar/index.rs:RectIndex::at] and read via [src/planar/index.rs:work_done].
- [src/planar/shape_builder.rs:nearest_u] Under #[cfg(test)], calls super::index::note_work(sp.segment_count()) to record work into the test thread-local counter.

## Verification
- Run: `cargo test -p vectorcraft-pathops`
