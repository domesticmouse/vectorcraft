# crates/tools/src/draw2/gesture

## Overview
`crates/tools/src/draw2/gesture` implements incremental, cached gesture preview builders for active pointer drags in two modes: area-outline previews (`area.rs`) and polyline previews (`line.rs`). Both modules split long drags into bounded chunks and share unchanged `Arc<BezPath>` segments across frames so live stroke rendering remains responsive on long paths.

In `area.rs`, `AreaPreview` incrementally constructs the unioned boundary outline of a Blob Brush or Eraser drag within strict per-call point, spatial-grid, visibility-check, and block-joining budgets, tracking un-outlined tail points with a subsampled guide polyline and handling both fixed and pen-varying tips. In `line.rs`, `LinePreview` partitions drags that display as lines (or per-segment variable-width polylines) into settled `LinePiece` chunks joined at segment midpoints with cumulative arc-length tracking (`along`) for dashed strokes.

## Interface
- [area.rs:PIECE_SEGMENTS] pub(super) const PIECE_SEGMENTS: usize = 32
- [area.rs:POINTS_PER_CALL] pub(super) const POINTS_PER_CALL: usize = 256
- [area.rs:WORK_PER_CALL] pub(super) const WORK_PER_CALL: usize = 200_000
- [area.rs:SEGMENT_SAMPLES] pub(super) const SEGMENT_SAMPLES: usize = 32
- [area.rs:LISTINGS] pub(super) const LISTINGS: usize = 4_000_000
- [area.rs:BLOCK_PIECES] pub(super) const BLOCK_PIECES: usize = 64
- [area.rs:JOIN_PIECES_PER_CALL] pub(super) const JOIN_PIECES_PER_CALL: usize = 2048
- [area.rs:AreaKey] pub(super) struct AreaKey (blob, size, variation, angle, roundness, varies, shaped, pressed, first_bearing, modes, variations; Clone, Copy, PartialEq, Debug)
- [area.rs:Tip] pub(super) type Tip = [f64; 3]
- [area.rs:AreaWork] pub(super) struct AreaWork (points, outlined, work, joined; Clone, Copy, Default, Debug)
- [area.rs:AreaPaths] pub(super) struct AreaPaths (settled: Vec<Arc<BezPath>>, live: Vec<BezPath>)
- [area.rs:AreaPreview] pub(super) struct AreaPreview with pub work: AreaWork and pub(super) methods new, fits, pending, step(&mut self, pts: &[Point], middle: &dyn Fn(usize) -> Tip), paths
- [line.rs:PIECE_SEGMENTS] pub(super) const PIECE_SEGMENTS: usize = 64
- [line.rs:LinePiece] pub(super) struct LinePiece (path: Arc<BezPath>, along: f64)
- [line.rs:LinePreview] pub(super) struct LinePreview (Default) with pub(super) methods pieces, segments

## Invariants
- [area.rs:AreaPreview::step] caps point ingestion per call at [area.rs:POINTS_PER_CALL] (256) and checks `self.work.work < WORK_PER_CALL` (200_000) before each ingested point and outline segment check, so a call stops after finishing the step that reaches [area.rs:WORK_PER_CALL].
- [area.rs:AreaPreview::paths] rebuilds stale settled blocks newest-first while `self.work.joined < JOIN_PIECES_PER_CALL` (2048), grouping at most [area.rs:BLOCK_PIECES] (64) pieces per block and subsampling untaken guide points using [area.rs:GUIDE_POINTS] (256).
- [area.rs:AreaPreview::near] enforces spatial-grid limits: at most [area.rs:LISTINGS] (4_000_000) total listings, [area.rs:SQUARE_SEGMENTS] (128) listings per square, [area.rs:SEGMENT_SAMPLES] (32) sample steps in squares_along, and [area.rs:WIDE_SEGMENTS] (256) / [area.rs:WIDE_SAMPLES] (128) for long segments.
- [area.rs:AreaPreview::step] and [area.rs:AreaPreview::piece_of] maintain one segment per piece when key.varies is true (updating tips and re-marking pieces within `old.max(new)` radius if `middle(j)` changes on the last taken segment) and up to [area.rs:PIECE_SEGMENTS] (32) segments per piece when false; [area.rs:AreaPreview::settled_count] leaves only a trailing partial piece unsettled when `!key.varies && p.to - p.from < PIECE_SEGMENTS`.
- [area.rs:AreaPreview::new] and [area.rs:AreaPreview::set_tip] clamp the grid square size and variable tip diameter against MIN_BRUSH_SIZE (using `eraser_tip` when `key.shaped` is true); [area.rs:AreaPreview::square] returns None for non-finite coordinates or floored grid-cell indices with |x| >= 1e15 or |y| >= 1e15.
- [area.rs:AreaPreview::pending] returns true iff untaken points remain, `dirty` is non-empty, an incremental `check` is active, or any block in `blocks` is stale.
- [area.rs:AreaPreview::visible] limits line grid checks to [area.rs:SIDE_SQUARES] (128) steps (falling back to endpoint squares), subdivides curves into 1..=[area.rs:CURVE_PIECES] (32) pieces, and treats points within radius * (1.0 - [area.rs:INSIDE]) (5e-3) of another segment as occluded.
- [area.rs:AreaPreview::fits] ensures an existing preview is reused only when AreaKey, first point, taken length <= pts.len(), and last taken point all match.
- [area.rs:merge_spans] sorts float intervals with total_cmp to avoid NaN panics, and [area.rs:AreaPreview] uses checked_sub/get/is_finite guards throughout.
- [line.rs:LinePreview::pieces] partitions drags into settled pieces of [line.rs:PIECE_SEGMENTS] (64) segments where [line.rs:start] and [line.rs:run] join adjacent pieces at segment midpoints so no part of the line is duplicated or omitted.
- [line.rs:LinePreview::pieces] invalidates and truncates cached settled pieces from the first index where the drag no longer passes through p.end or start(pts, p.from), and reuses last only if from, to, and [line.rs:same_points] match.
- [line.rs:LinePreview::segments] truncates cached per-segment Arc<BezPath> entries to pts.len().saturating_sub(1) and rebuilds only segments whose endpoints changed.
- [line.rs:LinePreview::along_next] and [line.rs:LinePreview::build] preserve cumulative Euclidean arc length in LinePiece::along across settled pieces.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-tools`
