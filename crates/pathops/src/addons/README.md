# crates/pathops/src/addons

## Overview
`crates/pathops/src/addons` (in `vectorcraft-pathops`) provides pure, in-memory geometric path operations and queries across six top-level modules and the `pathtools` subdirectory (`crates/pathops/src/addons/pathtools`, documented in `./pathtools/README.md`):
- `cleanup.rs`: Subpath and path cleanup/welding (`remove_collinear_anchors`, `merge_duplicate_anchors`, `retract_tiny_handles`, `close_nearly_closed`, `near_point_groups`, `rejoin`).
- `keep_shape.rs`: Shape-preserving anchor removal and path simplification bounded by outline drift tolerance (`remove_anchor_keep_shape`, `simplify_keep_shape`, `simplify_anchors_keep_shape`).
- `pathtools.rs`: Precision anchor/segment editing, subpath splitting/closing, polar handle helpers, curve/anchor inspection (`inspect`, `inspect_anchor`), and public re-exports of the `pathtools` submodules (`shapes`, `bridge`, `crossings`, `dashes`, `extend`, `inscribed`, `shared_edge`, `slide`, `tangent_circle`, `tangents`, `trim`).
- `pen.rs`: Smart pen handle and segment editing (`leave_handle`, `curve_segment`, `straighten_segment`, `toggle_smooth`, `delete_anchor`).
- `segment_reshape.rs`: Constrained single-segment Bézier handle reshaping (`Free`, `KeepAngles`, `Symmetric` via `reshape_segment`).
- `stencil.rs`: Bounded stencil bridge placement and Boolean subtraction (`stencil_bridges`) connecting isolated islands to the outer sheet.
- `pathtools/*`: Pure geometric path-tooling modules covering circle bridging (`bridge.rs`), bounded Bézier crossing detection and anchor insertion (`crossings.rs`), dash subdivision (`dashes`), open-path extension/trimming (`extend`, `trim`), maximum inscribed-circle search (`inscribed`), parametric shape generation/slicing/recognition (`shapes`), shared-edge merging (`shared_edge`), shape-preserving anchor sliding (`slide`), tangent circle solvers (`tangent_circle`, including `tangent_circle/on_segments.rs`), and common tangent solvers (`tangents.rs`).

All public APIs are pure geometry transformations/queries guarded by explicit non-finite checks, endpoint/minimum-anchor invariants, and segment/contour/work-budget limits, with no I/O or global runtime state outside test-only `thread_local!` work counters.

## Interface
- [cleanup.rs:remove_collinear_anchors] Public function `(sp: &mut SubPath, tolerance: f64) -> usize` removing inner collinear corner anchors and returning the removed count.
- [cleanup.rs:merge_duplicate_anchors] Public function `(sp: &mut SubPath, distance: f64) -> usize` merging adjacent anchors (and closed last-into-first) within `distance`.
- [cleanup.rs:retract_tiny_handles] Public function `(sp: &mut SubPath, length: f64) -> usize` retracting handles with length in `(EPS, length)` and converting those anchors to `AnchorKind::Corner`.
- [cleanup.rs:close_nearly_closed] Public function `(sp: &mut SubPath, distance: f64) -> bool` closing an open subpath of `>= 3` anchors when its endpoints lie within `distance`.
- [cleanup.rs:near_point_groups] Public function `(points: &[Point], distance: f64, linked: impl Fn(usize, usize) -> bool) -> Vec<Vec<usize>>` clustering non-identical, unlinked finite points within `distance`.
- [cleanup.rs:Rejoined] Public struct (`Clone, Debug, PartialEq`) with `pub members: Vec<usize>` and `pub path: SubPath`.
- [cleanup.rs:rejoin] Public function `(pieces: &[SubPath], gap: f64) -> Vec<Rejoined>` welding open `SubPath` pieces whose ends meet within `gap` into chains or closed loops.
- [keep_shape.rs:SHARP_CORNER_DEG] Public constant `f64 = 30.0` turn threshold (degrees) for `protect_corners`.
- [keep_shape.rs:PT_PER_TOLERANCE] Public constant `f64 = 0.02` drift (pt) per tolerance step.
- [keep_shape.rs:remove_anchor_keep_shape] Public function `(sp: &SubPath, index: usize) -> Option<(SubPath, f64)>` removing one anchor, refitting facing neighbor handles, and returning the new subpath plus outline deviation in pt.
- [keep_shape.rs:simplify_keep_shape] Public function `(path: &PathData, tolerance: f64, protect_corners: bool) -> PathData` removing anchors while keeping every replacement segment within `tolerance` pt of the original outline.
- [keep_shape.rs:simplify_anchors_keep_shape] Public function `(sp: &SubPath, tolerance: f64, may_go: &[bool]) -> SubPath` simplifying only anchors marked `true` in `may_go` within `tolerance`.
- [pathtools.rs:shapes] Public submodule `pub mod shapes`.
- [pathtools.rs:smooth_bridge] Public re-exports from `bridge`: `ArcRadius`, `BridgeError`, `Bridged`, `Joined`, `MAX_BRIDGED_CIRCLES`, `MAX_BRIDGES`, `ManyError`, `bridge_many`, `bridges_any`, `circle_of`, `smooth_bridge`.
- [pathtools.rs:crossings] Public re-exports from `crossings`: `MAX_CROSSED_BY_SEGMENTS`, `MAX_CROSSING_SEGMENTS`, `Place`, `Work`, `crossings`, `crossings_on`, `crossings_on_within`, `insert_at`.
- [pathtools.rs:divide_dashes] Public re-exports from `dashes`: `DashSpec`, `Piece`, `divide_dashes`.
- [pathtools.rs:extend_open] Public re-exports from `extend`: `ExtendMode`, `extend_length_to`, `extend_open`.
- [pathtools.rs:inscribed] Public re-exports from `inscribed`: `INSCRIBED_PRECISION`, `Inscribed`, `InscribedError`, `MAX_INSCRIBED_CELLS`, `MAX_INSCRIBED_EDGES`, `MAX_INSCRIBED_WORK`, `inscribed_circle`, `inscribed_circle_within`.
- [pathtools.rs:merge_preview] Public re-exports from `shared_edge`: `COINCIDENCE`, `EndSide`, `Follow`, `MAX_COINCIDENCE`, `MergePlan`, `MergePreview`, `Stretch`, `apply_merge`, `ends_at`, `merge_preview`, `stretches_at`.
- [pathtools.rs:slide_anchor] Public re-exports from `slide`: `MAX_SLIDE`, `slide_anchor`, `slide_stops`, `slide_t_at`.
- [pathtools.rs:tangent_circles] Public re-exports from `tangent_circle`: `Circle`, `MAX_TANGENT_CIRCLE_SEGMENTS`, `MAX_TANGENT_CIRCLES`, `TangentCircleError`, `tangent_circle_segments`, `tangent_circles`, `SegmentCircle`, `circles_of_radius`, `circles_through`.
- [pathtools.rs:common_tangents] Public re-exports from `tangents`: `Coincide`, `MAX_TANGENT_SEGMENTS`, `Outline`, `OutlineError`, `Tangent`, `TangentKind`, `common_tangents`.
- [pathtools.rs:spans] Public re-exports from `trim`: `Span`, `slice`, `span_at`, `spans`, `without_spans`.
- [pathtools.rs:SMOOTH_RATIO] Public constant `f64 = 0.3905`.
- [pathtools.rs:SMOOTH_RATIO_RANGE] Public constant `(f64, f64) = (0.1, 0.5)`.
- [pathtools.rs:MAX_ADDED_PER_SEGMENT] Public constant `usize = 100` capping anchors added per segment by `add_points`.
- [pathtools.rs:neighbours] Crate-public function `pub(crate) fn neighbours(sp: &SubPath, i: usize) -> (Option<usize>, Option<usize>)`.
- [pathtools.rs:auto_smooth] Public function `(sp: &mut SubPath, i: usize, ratio: f64) -> bool` smoothing anchor `i` via the auto-smooth rule.
- [pathtools.rs:make_corner] Public function `(sp: &mut SubPath, i: usize, retract: bool) -> bool` converting anchor `i` to `AnchorKind::Corner` (optionally retracting handles).
- [pathtools.rs:equalize_handles] Public function `(sp: &mut SubPath, i: usize) -> bool` equalizing anchor `i`'s handle lengths to their average (or mirroring a single handle).
- [pathtools.rs:add_points] Public function `(sp: &SubPath, segments: Option<&BTreeSet<usize>>, count: usize) -> (SubPath, BTreeSet<usize>)` inserting evenly spaced anchors along selected segments without changing shape.
- [pathtools.rs:SegmentKind] Public enum (`All`, `Curved`, `Straight`) selecting target segments for `add_anchors`.
- [pathtools.rs:AnchorSpacing] Public enum (`Count(usize)`, `Distance(f64)`) specifying spacing for `add_anchors`.
- [pathtools.rs:add_anchors] Public function `(sp: &SubPath, which: SegmentKind, spacing: AnchorSpacing, cap: usize, room: usize) -> Option<SubPath>` inserting anchors bounded by `cap` per segment and total `room`.
- [pathtools.rs:smooth_anchors] Public function `(sp: &mut SubPath, ratio: f64)` applying `auto_smooth` to interior anchors first and open ends last.
- [pathtools.rs:split_at_anchors] Public function `(sp: &SubPath, corners: bool, smooth: bool) -> Vec<SubPath>` cutting `sp` at corner and/or smooth anchors via `SubPath::cut_at`.
- [pathtools.rs:CloseMode] Public enum (`Handles`, `Straight`, `Smooth`) with `ALL: [Self; 3]`, `id(self) -> &'static str`, and `parse(s: &str) -> Option<Self>`.
- [pathtools.rs:close] Public function `(sp: &mut SubPath, mode: CloseMode, ratio: f64) -> bool` closing an open subpath according to `CloseMode`.
- [pathtools.rs:handle_polar] Public function `(p: Point, h: Point) -> Option<(f64, f64)>` returning handle `(length, degrees)` if longer than `TINY`.
- [pathtools.rs:angle_of] Public function `(v: Vec2) -> f64` returning direction in degrees counter-clockwise on a y-down page.
- [pathtools.rs:handle_at] Public function `(p: Point, len: f64, deg: f64) -> Point` computing handle endpoint from polar coordinates.
- [pathtools.rs:Inspection] Public struct (`Clone, Debug, PartialEq`) holding subpath, segment, tangent, curvature radius, and optional anchor readouts.
- [pathtools.rs:AnchorInspection] Public struct (`Clone, Debug, PartialEq`) holding anchor index, position, smoothness, corner angle, and polar handles.
- [pathtools.rs:inspect_anchor] Public function `(sp: &SubPath, i: usize) -> Option<AnchorInspection>`.
- [pathtools.rs:inspect] Public function `(path: &PathData, p: Point, tol: f64) -> Option<Inspection>`.
- [pathtools.rs:nearest_on] Crate-public function `pub(crate) fn nearest_on(sp: &SubPath, p: Point) -> Option<(usize, f64, f64)>`.
- [pen.rs:leave_handle] Public function `(sp: &mut SubPath, i: usize, out: bool, ratio: f64) -> bool` adding a missing handle on one side of anchor `i`.
- [pen.rs:curve_segment] Public function `(sp: &mut SubPath, seg: usize, ratio: f64) -> bool` adding missing facing handles at both ends of segment `seg`.
- [pen.rs:straighten_segment] Public function `(sp: &mut SubPath, seg: usize) -> bool` retracting facing handles of `seg` and marking both ends `AnchorKind::Corner`.
- [pen.rs:toggle_smooth] Public function `(sp: &mut SubPath, i: usize, ratio: f64) -> bool` toggling anchor `i` between smooth and corner.
- [pen.rs:delete_anchor] Public function `(sp: &mut SubPath, i: usize) -> bool` removing anchor `i` without refitting adjacent handles.
- [segment_reshape.rs:T_RANGE] Public constant `(f64, f64) = (0.05, 0.95)` clamping the grab parameter `t`.
- [segment_reshape.rs:ReshapeMode] Public enum (`Free`, `KeepAngles`, `Symmetric`) selecting how segment handles move during reshaping.
- [segment_reshape.rs:ReshapeMode::ALL] Public associated constant `[Self; 3] = [Self::Free, Self::KeepAngles, Self::Symmetric]`.
- [segment_reshape.rs:ReshapeMode::id] Public method `(self) -> &'static str` returning `"free"`, `"keepAngles"`, or `"symmetric"`.
- [segment_reshape.rs:ReshapeMode::parse] Public function `(s: &str) -> Option<Self>` matching a string against `ReshapeMode::ALL` by `id()`.
- [segment_reshape.rs:reshape_segment] Public function `(sp: &mut SubPath, seg: usize, t: f64, dv: Vec2, mode: ReshapeMode) -> bool` bending segment `seg` so its point at `t` moves by `dv`.
- [stencil.rs:BRIDGE_WIDTH_RANGE] Public constant `(f64, f64) = (0.01, 1000.0)` bounding bridge width in points.
- [stencil.rs:MAX_BRIDGES_PER_ISLAND] Public constant `usize = 16` capping requested bridges per island.
- [stencil.rs:MAX_STENCIL_SEGMENTS] Public constant `usize = 200_000` capping input anchors and flattened stencil segments.
- [stencil.rs:MAX_STENCIL_CONTOURS] Public constant `usize = 4000` capping extracted contours.
- [stencil.rs:MAX_STENCIL_EXTENT] Public constant `f64 = 1.0e7` capping coordinate and handle distance from the origin.
- [stencil.rs:BridgeDirection] Public enum (`Vertical`, `Horizontal`, `Shortest`) selecting bridge scan directions.
- [stencil.rs:BridgeSpec] Public struct with `pub width: f64`, `pub count: usize`, and `pub direction: BridgeDirection`.
- [stencil.rs:Bridged] Public struct with `pub path: PathData`, `pub islands: usize`, `pub bridges: usize`, and `pub unbridged: usize`.
- [stencil.rs:stencil_bridges] Public function `(art: &[(&PathData, FillRule)], spec: BridgeSpec) -> Result<Bridged, PathOpsError>` uniting art and cutting stencil bridges per `spec`.
- [pathtools/bridge.rs:BridgeError] Public enum (`Inside`, `TooFar`, `Bad`) describing why circle bridging fails.
- [pathtools/bridge.rs:circle_of] Public function `(path: &PathData) -> Option<Circle>` recognizing a single closed subpath approximating a circle within `ROUND` (`1e-3`).
- [pathtools/bridge.rs:smooth_bridge] Public function `(a: Circle, b: Circle, radius: f64) -> Result<SubPath, BridgeError>` building a smooth closed outline joining two circles with two concave arcs.
- [pathtools/bridge.rs:MAX_BRIDGED_CIRCLES] Public constant `usize = 2000` capping circle count in `bridge_many`.
- [pathtools/bridge.rs:MAX_BRIDGES] Public constant `usize = 8000` capping bridge count in `bridge_many`.
- [pathtools/bridge.rs:ArcRadius] Public enum (`Share(f64)`, `Gap(f64)`) with `pub fn between(self, a: Circle, b: Circle) -> f64`.
- [pathtools/bridge.rs:Joined] Public struct with `pub members: Vec<usize>` and `pub outline: PathData`.
- [pathtools/bridge.rs:Bridged] Public struct with `pub joined: Vec<Joined>` and `pub alone: Vec<usize>`.
- [pathtools/bridge.rs:ManyError] Public enum (`TooManyCircles`, `TooManyBridges`, `NoneInReach`, `Pair(usize, usize, BridgeError)`, `Bad`, `TooComplex`).
- [pathtools/bridge.rs:bridge_many] Public function `(circles: &[Circle], arc: ArcRadius, reach: f64) -> Result<Bridged, ManyError>` uniting bridged circle clusters.
- [pathtools/bridge.rs:bridges_any] Public function `(circles: &[Circle], arc: ArcRadius, reach: f64) -> bool` checking whether any pair would be bridged.
- [pathtools/crossings.rs:MAX_CROSSING_SEGMENTS] Public constant `usize = 10_000`.

### Subdirectories
- [pathtools](./pathtools/README.md) — Pure geometric path-tooling modules in `crates/pathops/src/addons/pathtools` (`vectorcraft-pathops`) providing circle bridging, bounded Bézier crossing detection and anchor insertion, dash subdivision, open-path extension/trimming, maximum inscribed-circle solving (`inscribed.rs`), parametric shape generation/slicing/recognition, shared-edge merging, shape-preserving anchor sliding, tangent circle solvers (including `tangent_circle/on_segments.rs`), common tangent solvers, and subpath stretch slicing/removal.

## Invariants
- [cleanup.rs:remove_collinear_anchors] Preserves at least `min_anchors(sp)` (`3` when `sp.closed`, `2` when open), never removes open endpoints, and only removes anchors whose adjacent segment ends have no handles, `len > EPS`, `a.dot(b) > 0.0`, and `a.cross(b).abs() / len <= tolerance`.
- [cleanup.rs:close_nearly_closed] Returns `false` without modifying `sp` if already closed, `sp.anchors.len() < 3`, or endpoint distance exceeds `distance`.
- [cleanup.rs:near_point_groups] Returns empty if `!(distance > 0.0 && distance.is_finite())`; excludes non-finite points, identical coordinates (`d <= 0.0`), and pairs where `linked(i.min(j), i.max(j))` is true; only uses bounding-box pruning (`Bucket::beyond`) when `distance >= 1e-150`; returns groups of size `> 1` sorted ascending.
- [cleanup.rs:rejoin] Returns empty if `!(gap >= 0.0 && gap.is_finite())`; ignores pieces that are closed, have `< 2` anchors, or have any non-finite coordinate; forbids self-closing pieces with `< 3` anchors; uses grid cell size `gap.max(1e-9)` and `TURN_SLACK` (`1e-6`); drops non-closed chains with `< 2` members (`assemble`).
- [keep_shape.rs:remove_anchor_keep_shape] Returns `None` if `sp.anchors.len() <= min_anchors` (`3` closed, `2` open), `index` is out of range or an open endpoint, or any coordinate in `sp` is non-finite.
- [keep_shape.rs:simplify_keep_shape] Leaves `path` unchanged if `!(tolerance > 0.0 && tolerance.is_finite())`; leaves subpaths with non-finite coordinates or `<= min_anchors` unchanged; checks each replacement segment against the full original span it replaces (`SAMPLES = 8`, `ACCURACY = 1e-6`) so error does not accumulate past `tolerance`; never removes adjacent anchors in the same pass; preserves open ends and, when `protect_corners` is true, anchors turning more than `SHARP_CORNER_DEG` (`30.0`).
- [keep_shape.rs:simplify_anchors_keep_shape] Returns `sp.clone()` if `tolerance.is_nan() || tolerance <= 0.0` (while `f64::INFINITY` removes all removable marked anchors); preserves open ends and anchors not marked `true` in `may_go`.
- [pathtools.rs:auto_smooth] Sets `AnchorKind::Smooth` only when both `has_in()` and `has_out()` are true afterward, otherwise `AnchorKind::Corner`; returns `false` if anchor `i` is missing, vectors are non-finite or `<= TINY` (`1e-9`), or nothing changes.
- [pathtools.rs:add_points] Caps per-segment insertions at `MAX_ADDED_PER_SEGMENT` (`100`) and skips segments whose arc length is non-finite or `<= TINY` (`1e-9`).
- [pathtools.rs:add_anchors] Caps per-segment insertions by `cap`, skips segments with arc length `<= TINY` or non-finite, treats `AnchorSpacing::Distance(d)` with `d <= 0.0` as zero insertions, and returns `None` if total added anchors would exceed `room`.
- [pathtools.rs:close] Returns `false` if `sp.closed` is already true or `sp.anchors.len() < 2`.
- [pathtools.rs:inspect] Returns `None` if `p` or any anchor/handle coordinate in `path` is non-finite or if `path.nearest(p)` returns `None`; `radius_at` returns `None` when speed `<= TINY` (`1e-9`), curvature is non-finite, or `|k| <= 1e-9`.
- [pen.rs:leave_handle] Never overwrites an existing handle on the requested side, requires a neighbor anchor in that direction, and requires direction vector length `> 1e-9 && l.is_finite()` (`unit`).
- [pen.rs:curve_segment] Returns `false` if `seg >= sp.segment_count()` or neither end acquires a handle.
- [pen.rs:straighten_segment] Returns `false` if `seg >= sp.segment_count()` or `sp.segment_is_line(seg)` is already true.
- [pen.rs:delete_anchor] Returns `false` without modifying `sp` if `i >= sp.anchors.len()` or `sp.anchors.len() <= min` (`3` closed, `2` open); on open subpaths, retracts the resulting first anchor's `h_in` and last anchor's `h_out`.
- [segment_reshape.rs:reshape_segment] Returns `false` leaving `sp` unmodified when `seg >= sp.segment_count()`, `t` or `dv` is non-finite, the bend fails, or any resulting anchor `p`, `h_in`, or `h_out` is non-finite; clamps `t` to `T_RANGE` (`(0.05, 0.95)`) and falls back from `KeepAngles` to `free` when `keep_angles` returns `false`.
- [segment_reshape.rs:keep_angles] Rejects handle/chord directions with length `<= 1e-9` or non-finite (`unit`), rejects parallel handle directions (`det.abs() < 1e-6`), and clamps adjusted handle lengths to `>= 0.0`.
- [stencil.rs:stencil_bridges] Returns `Err(PathOpsError::Degenerate)` unless `spec.width.is_finite()` in `BRIDGE_WIDTH_RANGE` (`0.01..=1000.0`) and `spec.count` in `1..=MAX_BRIDGES_PER_ISLAND` (`16`); forces all input subpaths `closed: true` before calling `try_unite_all`.
- [stencil.rs:too_large] Rejects input with `Err(PathOpsError::TooComplex)` when total anchors exceed `MAX_STENCIL_SEGMENTS` (`200_000`) or any `BezPath::control_box()` coordinate exceeds `MAX_STENCIL_EXTENT` (`1.0e7`).
- [stencil.rs:contours] Flattens curves with `tolerance = (width / 20.0).clamp(0.002, 0.25)`, drops contours with `< 3` points or `area <= (tolerance * tolerance).max(1e-9)`, and returns `Err(PathOpsError::NonFinite)` on non-finite flattened points or `Err(PathOpsError::TooComplex)` if extent exceeds `MAX_STENCIL_EXTENT`, segments exceed `MAX_STENCIL_SEGMENTS` (`200_000`), contours reach `MAX_STENCIL_CONTOURS` (`4000`), or nesting checks exceed `MAX_NESTING_WORK` (`50_000_000`).
- [stencil.rs:View::new] Limits band step to `(width / 2.0).max(span / MAX_LINES)` (`MAX_LINES = 1000.0`) and returns `Err(PathOpsError::TooComplex)` if band entries exceed `MAX_BIN_ENTRIES` (`20_000_000`).
- [stencil.rs:choose] Allocates per-view segment-scan budget `MAX_WORK / degrees.len().max(1)` (`MAX_WORK = 300_000_000`; 12 directions at `SHORTEST_STEP_DEG = 15` for `Shortest`) and returns `Err(PathOpsError::TooComplex)` if any `View` exhausts its budget while `picker.unjoined() > 0`.
- [stencil.rs:Picker::new] Caps island scan lines per side via `MAX_ISLAND_LINES` (`400_000`) and `MAX_LINES_PER_SIDE` (`64`), and skips scan lines with odd edge hit counts.
- [stencil.rs:Picker::connect] Forms a union-find spanning tree from islands to `SHEET` (`0`) and discards bridges whose component does not reach `SHEET`.
- [stencil.rs:Picker::spread] Adds up to `spec.count` bridges per joined island within length `<= shortest * 2.0 + width` and separated by at least `width * 2.0`, stopping early if any `View` exhausts its budget.
- [stencil.rs:Picker::fit] Verifies clearance across `CHECKS` (`5`) scan lines spanning `width` (`room_before < start && room_after > end`) and caps strip end extensions (`width.min(1.0)`) to the midpoints of adjacent gaps.
- [stencil.rs:bridge_region] Cuts chosen bridge strips via `try_boolean(..., BoolOp::Difference, DEFAULT_PRECISION)` and recounts remaining hole contours (falling back to `unjoined` if recounting errors).
- [pathtools/bridge.rs:circle_of] Requires a single closed `SubPath` with `>= 2` anchors, finite positive square-ish bounds (`(w - h).abs() <= ROUND * w.max(h)` where `ROUND = 1e-3`), `SAMPLES` (9) points per segment within `ROUND * radius` of `center`, and area within `4.0 * ROUND * area` of `PI * radius * radius`.
- [pathtools/bridge.rs:touches] Rejects non-finite centers or non-finite/`<= 0.0` radii (`BridgeError::Bad`), nested circles with `d + min_r <= max_r * (1.0 + 1e-9)` (`BridgeError::Inside`), and unreachable or crossing arcs (`d / 2.0 > half` or `along > 0.0 && along < d && across <= radius * (1.0 + 1e-9)`) (`BridgeError::TooFar`).
- [pathtools/bridge.rs:closed] Returns `Err(BridgeError::Bad)` if any resulting anchor point or handle is non-finite.
- [pathtools/bridge.rs:bridgeable] Enforces `circles.len() <= MAX_BRIDGED_CIRCLES` (2000), `reach.is_finite() && reach >= 0.0`, finite positive circle radii, iterative removal of necks with `waist < 2.0 * precision[roots[i]]` (`precision = DEFAULT_PRECISION.min(c.radius * 1e-3)`), and `pairs.len() <= MAX_BRIDGES` (8000); `pairs_within` also aborts if raw candidate pairs exceed `9 * MAX_BRIDGES`.
- [pathtools/bridge.rs:bridge_many] Drops output subpaths with area `< SPECK * PI * smallest * smallest` (`SPECK = 0.01`), sorts/deduplicates `Joined.members` ascending, and returns `alone` indices ascending.
- [pathtools/crossings.rs:crossings] Returns `None` on non-finite control points, `> MAX_CROSSING_SEGMENTS` (10,000) segments, or exhaustion of `MAX_STEPS` (4,000,000); filters out intersections within `SAME` (1e-3) of shared anchors and sorts/deduplicates per-path results by `(subpath, seg, t)` within `END` (1e-6).

## Side Effects
- [cleanup.rs:COLLINEAR_WORK] Test-only (`#[cfg(test)]`) `thread_local!` `Cell<usize>` updated by `remove_collinear_anchors`.
- [cleanup.rs:NEAR_WORK] Test-only (`#[cfg(test)]`) `thread_local!` `Cell<usize>` updated by `near_point_groups`.
- [cleanup.rs:REJOIN_WORK] Test-only (`#[cfg(test)]`) `thread_local!` `Cell<usize>` updated by `Weld::link` during `rejoin`.
- [pathtools/tangents.rs:EXTREMES] Test-only (`#[cfg(test)]`) `thread_local!` `Cell<usize>` incremented in `each_extreme` to count segment evaluations during tests.
- [pathtools/inscribed.rs:MEASURED] Test-only (`#[cfg(test)]`) `thread_local!` `Cell<usize>` updated in `search_measuring` with cumulative work counts.

## Verification
- Run: `cargo test -p vectorcraft-pathops`
