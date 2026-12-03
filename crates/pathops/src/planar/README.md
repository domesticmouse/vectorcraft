# crates/pathops/src/planar

## Overview
`crates/pathops/src/planar` (part of `vectorcraft-pathops`) is organized into six modules:
- `index.rs`: Provides shear/unshear affine constants, sparse winding tracking (`Crossings`), uniform spatial grid indexing (`RectIndex`), segment bounding-box footprint subdivision, and test-only work accounting.
- `graph.rs`: Supplies half-edge planar graph primitives (`Edge`, `twin`, `half_segs`, `far_end`, `origin`, `leaving_angle`), cycle reconstruction and spur removal (`cycle_bezpath`, `without_spurs`), open-path doubling (`there_and_back`), unshearing/snapping, outline source and fill containment lookup (`Outlines`, `Fill`), and union-find helpers.
- `map.rs`: Builds the planar arrangement (`map`, `map_with`, `build`) from sheared/tidied shapes via `linesweeper` topology construction wrapped in `catch_unwind`, extracts faces, holes, slivers, and edge shapes, computes interior sample points, and performs exact face merging (`Map::merge`).
- `adjacency.rs`: Extracts planar face, edge, sliver, and outline adjacency structures (`Adjacency`, `MapFace`, `MapEdge`, `MapOutline`) from input shapes.
- `live_paint.rs`: Implements Live Paint region and edge extraction (`live_paint`, `live_paint_with_gaps`) along with gap detection (`find_gaps`) using `SegGrid` spatial indexing and detour filtering.
- `shape_builder.rs`: Implements Shape Builder arrangement construction (`shape_builder`, `shape_builder_with_gap`, `builder`), gap bridging (`gap_inputs`), fallback region extraction when segment budgets or planar maps yield no faces, area-enclosure checks, and subpath cutting/splitting helpers (`cut_out`, `run_around`).

## Interface
- [index.rs:SHEAR] pub(super) const SHEAR: Affine
- [index.rs:UNSHEAR] pub(super) const UNSHEAR: Affine
- [index.rs:Crossings] pub(super) struct Crossings(pub(super) Vec<(usize, u32)>) (impls Add, AddAssign, WindingNumber, get)
- [index.rs:work_done] pub(super) fn work_done() -> u64 (#[cfg(test)])
- [index.rs:note_work] pub(super) fn note_work(n: usize) (#[cfg(test)])
- [index.rs:mid] pub(super) fn mid(segs: &[Seg]) -> Option<Point>
- [index.rs:RectIndex] pub(super) struct RectIndex<T> (cells, rest, new, with_footprint, at)
- [index.rs:reference_budget] pub(super) fn reference_budget(n: usize, cells: usize) -> usize
- [index.rs:segment_footprint] pub(super) fn segment_footprint(bounds: &kurbo::Rect, seg: &PathSeg, cell: f64) -> Vec<kurbo::Rect>
- [adjacency.rs:Adjacency] pub struct Adjacency { faces, edges, slivers, outlines }
- [adjacency.rs:MapFace] pub struct MapFace { path, area, piece }
- [adjacency.rs:MapEdge] pub struct MapEdge { path, sources, left, right, piece }
- [adjacency.rs:MapOutline] pub struct MapOutline { path, piece }
- [adjacency.rs:adjacency] pub fn adjacency(shapes: &[Shape], precision: f64) -> Option<Adjacency>
- [graph.rs:Outlines] pub(super) struct Outlines (new, sources_at)
- [graph.rs:Fill] pub(super) struct Fill (new, contains)
- [graph.rs:Edge] pub(super) struct Edge { segs, ends, source, sources }
- [graph.rs:pin_ends] pub(crate) fn pin_ends(segs: &mut [Seg], a: Point, b: Point)
- [graph.rs:twin] pub(super) fn twin(h: usize) -> usize
- [graph.rs:half_segs] pub(super) fn half_segs(edges: &[Edge], h: usize) -> Vec<Seg>
- [graph.rs:far_end] pub(super) fn far_end(edges: &[Edge], h: usize) -> Option<Point>
- [graph.rs:origin] pub(super) fn origin(edges: &[Edge], h: usize) -> Option<usize>
- [graph.rs:leaving_angle] pub(super) fn leaving_angle(edges: &[Edge], h: usize, v: Point, r: f64) -> f64
- [graph.rs:cycle_bezpath] pub(super) fn cycle_bezpath(edges: &[Edge], cycle: &[usize]) -> BezPath
- [graph.rs:without_spurs] pub(super) fn without_spurs(cycle: &[usize]) -> Vec<usize>
- [graph.rs:there_and_back] pub(super) fn there_and_back(open: &BezPath, out: &mut BezPath)
- [graph.rs:unshear] pub(super) fn unshear(mut path: PathData, sorted: &[Point], tol: f64) -> PathData
- [graph.rs:find] pub(super) fn find(parent: &mut [usize], mut v: usize) -> usize
- [live_paint.rs:live_paint] pub fn live_paint(shapes: &[Shape]) -> (Vec<Region>, Vec<Shape>)
- [live_paint.rs:try_live_paint] pub fn try_live_paint(shapes: &[Shape]) -> Result<(Vec<Region>, Vec<Shape>), TooManyPieces>
- [live_paint.rs:live_paint_with_gaps] pub fn live_paint_with_gaps(shapes: &[Shape], max_gap: f64) -> (Vec<Region>, Vec<Shape>, Vec<[Point; 2]>)
- [live_paint.rs:try_live_paint_with_gaps] pub fn try_live_paint_with_gaps(shapes: &[Shape], max_gap: f64) -> Result<(Vec<Region>, Vec<Shape>, Vec<[Point; 2]>), TooManyPieces>
- [live_paint.rs:find_gaps] pub fn find_gaps(shapes: &[Shape], max_gap: f64) -> Vec<[Point; 2]>
- [map.rs:Rest] pub(crate) struct holding shape index, merged face sample points, and input cover flags for Map::merge
- [map.rs:Map] planar graph struct of faces, slivers, holes, half-edges, and anchors with pub(crate) fn merge(&self, inside: &[Point], cover: &[bool], rest: Option<&Rest>) -> Option<PathData>
- [map.rs:map] pub(crate) fn map(shapes: &[Shape], cover: bool) -> Option<Map>
- [map.rs:map_with] pub(super) fn map_with(shapes: &[Shape], cover: bool, precision: f64) -> Option<Map>
- [map.rs:map_within] pub(super) fn map_within(shapes: &[Shape], cover: bool, precision: f64, max_edges: usize) -> Result<Option<Map>, TooManyPieces>
- [map.rs:Built] pub(super) type Built = (Vec<Region>, Vec<Shape>, Vec<Shape>)
- [map.rs:build] pub(super) fn build(shapes: &[Shape], precision: f64) -> Result<Option<Built>, TooManyPieces>
- [map.rs:interior_point] pub fn interior_point(path: &PathData) -> Option<Point>
- [shape_builder.rs:SHAPE_BUILDER_MAX_SEGMENTS] pub const usize = 65_536 segment limit for planar Shape Builder sweep
- [shape_builder.rs:SHAPE_BUILDER_MAX_MAP_EDGES] pub const usize = 2 * SHAPE_BUILDER_MAX_SEGMENTS (131_072) edge cap for planar sweep graphs
- [shape_builder.rs:TooManyPieces] pub struct TooManyPieces (Clone, Copy, Debug, PartialEq, Eq, Display, Error)
- [shape_builder.rs:SHAPE_BUILDER_MAX_GAP] pub const f64 = 72.0 maximum gap bridge distance in document units
- [shape_builder.rs:BuilderArrangement] pub struct { regions: Vec<Region>, lines: Vec<Shape>, edges: Vec<Shape>, lines_under: Vec<Shape> }
- [shape_builder.rs:has_open_path] pub fn has_open_path(shapes: &[Shape]) -> bool
- [shape_builder.rs:shape_builder] pub fn shape_builder(shapes: &[Shape], edges: bool) -> BuilderArrangement
- [shape_builder.rs:gap_inputs] pub(crate) fn gap_inputs(shapes: &[Shape], gap: f64) -> Vec<Shape>
- [shape_builder.rs:shape_builder_with_gap] pub fn shape_builder_with_gap(shapes: &[Shape], edges: bool, gap: f64) -> BuilderArrangement
- [shape_builder.rs:builder] pub(crate) fn builder(shapes: &[Shape], edges: bool, gap: f64, precision: f64) -> BuilderArrangement
- [shape_builder.rs:builder_capped] pub(crate) fn builder_capped(shapes: &[Shape], edges: bool, gap: f64, precision: f64, fallback: bool) -> (BuilderArrangement, bool)
- [shape_builder.rs:encloses_area] pub fn encloses_area(sp: &SubPath) -> bool
- [shape_builder.rs:cut_out] pub fn cut_out(path: &PathData, piece: &SubPath, fill_closes: bool, tol: f64) -> Option<PathData>
- [shape_builder.rs:run_around] pub fn run_around(piece: &SubPath, stops: &[Point], at: Point, tol: f64) -> Option<SubPath>

## Invariants
- [index.rs:Crossings] Stores sparse (slot, count) pairs sorted by slot, omitting zero counts and combining duplicate slots via saturating_add; WindingNumber::single maps tag to slots 2 * tag (positive) and 2 * tag + 1 (!positive).
- [index.rs:RectIndex::with_footprint] Clamps grid cols and rows to 1..=2 * n and halves the larger until cols * rows <= 4 * n + 4; clamps cell side lengths to >= 1e-9; caps per-footprint cells at CELLS_PER_FOOTPRINT.max(2 * cols.max(rows)) (CELLS_PER_FOOTPRINT = 64) and total cell references at reference_budget(n, cols * rows), moving overflow, non-finite rects, and non-u32 indices to rest.
- [index.rs:segment_footprint] Caps segment subdivision to at most 4096 subsegment bounding boxes.
- [adjacency.rs:adjacency] Returns None unless precision.is_finite() && precision > 0.0 and total SubPath::segment_count across shapes is <= SHAPE_BUILDER_MAX_SEGMENTS.
- [adjacency.rs:read] Assigns left = face_of[twin(2 * e)] and right = face_of[2 * e] for cycle edges, and assigns the smallest-area enclosing face around the edge midpoint to both left and right for spur edges (neither half-edge on faces, holes, or slivers).
- [graph.rs:Outlines::new] Excludes zero-sized bounding boxes (width == 0 && height == 0), uses tolerance 16.0 * eps, and returns sorted deduplicated input indices from sources_at.
- [graph.rs:Fill::new] Only closed subpaths with anchors.len() >= 2 contribute to fill containment.
- [graph.rs:twin] Half-edges pair by h ^ 1 (2 * e forward, 2 * e + 1 backward).
- [graph.rs:without_spurs] Removes adjacent twin(h) pairs sequentially and across the closed cycle wrap-around boundary.
- [graph.rs:unshear] Applies UNSHEAR and snaps each anchor (shifting h_in and h_out by the same delta) to the first anchor in sorted within tol on both x and y.
- [live_paint.rs:try_live_paint] Calls `build(shapes, DEFAULT_PRECISION)`, returning `Err(TooManyPieces)` when capped; `live_paint` falls back to empty vecs on `Err`.
- [live_paint.rs:live_paint_with_gaps] Closes detected gaps with dummy lines tagged u64::MAX when computing faces, while computing returned edges from shapes alone; falls back faces and edges independently to empty vecs on `TooManyPieces` while returning gaps (`try_live_paint_with_gaps` propagates `Err(TooManyPieces)`).
- [live_paint.rs:find_gaps] Returns empty unless max_gap.is_finite() && max_gap > 0.0; uses eps = (max_gap * 1e-4).max(1e-6); skips closed subpaths or open subpaths whose endpoints are within eps; rejects gaps whose path-along detour is <= GAP_DETOUR * d (GAP_DETOUR = 8.0); deduplicates opposing gaps between two loose ends within eps.
- [live_paint.rs:SegGrid] Clamps cell coordinates to [-GAP_GRID_LIMIT, GAP_GRID_LIMIT] (1_048_576.0) and routes segments covering more than GAP_GRID_SPAN (1024) cells into wide for unconditional lookup.
- [map.rs:map_within] Filters subpaths to anchors.len() >= 2, doubles open subpaths via there_and_back, shears by SHEAR, enforces crate::budget::sweep_fits after snap_horizontals (returning `Err(TooManyPieces)` if exceeded), and classifies positive-area cycles into faces vs slivers via is_sliver(&bp, tidy.precision) and negative cycles below -(tidy.precision * tidy.precision) as holes assigned to the smallest enclosing face of a different connected piece.
- [map.rs:sweep_graph] Wraps Topology::<Crossings>::from_paths in std::panic::catch_unwind so sweep panics return None; returns `None` with `capped = true` if sweep segments exceed `max_edges`; clusters vertices within eps, collapses stubs bounded by stub_y = 4.0 * eps and stub_x = (DEFAULT_PRECISION / 16.0).max(4.0 * eps) without collapsing larger clusters, merges duplicate pieces within tol = 16.0 * eps, pins edge endpoints via pin_ends, drops self-loops and unsourced edges, and deduplicates coincident edges within precision.
- [map.rs:Map::merge] Returns None if any point in inside is not in a face, if a boundary cycle fails to close back to start, or if no subpaths are produced; includes adjacent slivers only when all sliver sources are marked in cover and (when rest is provided) owned by rest.shape and not already adjacent to rest.merged.
- [map.rs:build] Caps sweep map edges at `SHAPE_BUILDER_MAX_MAP_EDGES` (`131_072`) via `map_within(shapes, false, precision, SHAPE_BUILDER_MAX_MAP_EDGES)`; falls back to interior_point_within(&path, precision / 4.0) when interior_point(&path) returns None and precision < DEFAULT_PRECISION; edge_shapes carry the front-most e.source while under carries non-front open-only input indices.
- [map.rs:interior_point_within] Samples 9 off-grid horizontal scanlines at f + 0.0061803 of bounding-box height and selects the midpoint of the widest interval with non-zero winding.
- [shape_builder.rs:gap_inputs] Inserts gap bridge polylines with sentinel key u64::MAX only when total segments <= SHAPE_BUILDER_MAX_SEGMENTS, gap.is_finite() && gap > 0.0, and has_open_path(shapes), clamping gap to SHAPE_BUILDER_MAX_GAP.
- [shape_builder.rs:builder_capped] Skips planar map construction when total segments > SHAPE_BUILDER_MAX_SEGMENTS or `build` returns `Err(TooManyPieces)`, falling back to `filled_regions` (omitting non-area-enclosing open shapes and remapping `Region::sources` indices, capped by `SHAPE_BUILDER_MAX_MAP_EDGES`) when planar building yields no faces/pieces or `fallback` is true; excludes bridge keys (>= shapes.len()) from returned art and emits lines/lines_under only when has_open_path(shapes) is true.
- [shape_builder.rs:encloses_area] Considers a subpath area-enclosing only when closed area magnitude exceeds 1e-9 * (width^2 + height^2).
- [shape_builder.rs:cut_out] Returns None when piece has zero segments, perimeter(1e-6) <= tol, piece does not match any subpath within tol, or an open subpath's piece midpoint falls outside [lo - 1e-9, hi + 1e-9]; snaps remaining subpath endpoints within tol to the piece ends.
- [shape_builder.rs:run_around] Returns None when piece has zero segments or when a closed piece has fewer than two distinct stops within tol (hi - lo >= len - 1e-9); snaps returned open run endpoints to the nearest stop within tol.

## Side Effects
- [index.rs:WORK] #[cfg(test)] thread_local! Cell<u64> incremented via [index.rs:note_work] during [index.rs:RectIndex::at] and read via [index.rs:work_done].
- [shape_builder.rs:nearest_u] Under #[cfg(test)], calls super::index::note_work(sp.segment_count()) to record work into the test thread-local counter; no non-test I/O, network, process, or global state side effects exist in map.rs or shape_builder.rs.

## Verification
- Run: `cargo test -p vectorcraft-pathops`
