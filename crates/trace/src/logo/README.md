# crates/trace/src/logo

## Overview
The `crates/trace/src/logo` module implements VectorCraft's flat-colour logo vectorization pipeline (`pipeline.rs:trace_logo`). It handles palette extraction, validation, and flatness classification (`palette.rs`), decomposes premultiplied RGBA pixels into per-class soft coverage planes via regularized least-squares unmixing and edge-neighborhood disambiguation (`unmix.rs`), blurs and cubic B-spline upsamples scalar coverage fields (`field.rs`), extracts deterministic closed contour loops via marching squares (`march.rs`), restores sharp corners on smoothed contours (`restore.rs`), resamples/smooths polylines and fits lines/circles/arcs (`geom.rs`), performs Schneider least-squares cubic Bézier fitting (`bezier.rs`), and fits open/closed outlines with primitive snapping and deviation-checked fallbacks (`outline.rs`) emitted in painter's order.

## Interface
- [bezier.rs:fit_cubics] pub(crate) fn fit_cubics(p: &[Point], t1: Vec2, t2: Vec2, tol: f64) -> Vec<Cubic>
- [bezier.rs:tangent] pub(crate) fn tangent(p: &[Point], i: usize, k: usize, sign: i32) -> Vec2
- [field.rs:blur_plane] pub(crate) fn blur_plane(plane: &mut [f32], w: usize, h: usize, sigma: f64)
- [field.rs:upsample] pub(crate) fn upsample(plane: &[f32], w: usize, h: usize, u: usize) -> Vec<f32>
- [geom.rs:Cubic] pub(crate) type Cubic = [Point; 4]
- [geom.rs:MAX_POINTS] pub(crate) const MAX_POINTS: usize = 400_000
- [geom.rs:finite] pub(crate) fn finite(p: Point) -> bool
- [geom.rs:bez] pub(crate) fn bez(c: &Cubic, t: f64) -> Point
- [geom.rs:resample_closed] pub(crate) fn resample_closed(p: &[Point], step: f64) -> Option<(Vec<Point>, f64)>
- [geom.rs:resample_open] pub(crate) fn resample_open(p: &[Point], step: f64) -> Option<(Vec<Point>, f64)>
- [geom.rs:smooth_closed] pub(crate) fn smooth_closed(p: &[Point], sigma: f64) -> Vec<Point>
- [geom.rs:smooth_open] pub(crate) fn smooth_open(p: &[Point], sigma: f64) -> Vec<Point>
- [geom.rs:smooth_pinned] pub(crate) fn smooth_pinned(p: &[Point], sigma: f64) -> Vec<Point>
- [geom.rs:turning] pub(crate) fn turning(p: &[Point], w: usize) -> Vec<f64>
- [geom.rs:find_corners] pub(crate) fn find_corners(p: &[Point], w: usize, thr: f64) -> Vec<usize>
- [geom.rs:Line] pub(crate) struct Line { pub c: Point, pub d: Vec2, pub resid: f64 }
- [geom.rs:line_fit] pub(crate) fn line_fit(pts: &[Point]) -> Option<Line>
- [geom.rs:Circle] pub(crate) struct Circle { pub c: Point, pub r: f64, pub resid: f64 }
- [geom.rs:circle_fit] pub(crate) fn circle_fit(pts: &[Point]) -> Option<Circle>
- [geom.rs:arc_cubics] pub(crate) fn arc_cubics(c: Point, r: f64, a0: f64, a1: f64) -> Vec<Cubic>
- [geom.rs:sample_cubics] pub(crate) fn sample_cubics(cs: &[Cubic], spacing: f64) -> Vec<Point>
- [geom.rs:all_within] pub(crate) fn all_within(a: &[Point], b: &[Point], lim: f64) -> bool
- [march.rs:contours] pub(crate) fn contours(f: &[f32], w: usize, h: usize) -> Vec<Vec<Point>>
- [march.rs:area2] pub(crate) fn area2(p: &[Point]) -> f64
- [outline.rs:Style] pub(crate) struct Style configuring resampling, smoothing, corner detection, primitive snapping, restoration, and deviation checking
- [outline.rs:Stats] pub(crate) struct Stats { pub restored: usize, pub lines: usize, pub arcs: usize, pub circles: usize, pub reverted: usize }
- [outline.rs:fit_open] pub(crate) fn fit_open(p: &[Point], st: &Style, stats: &mut Stats) -> Vec<Cubic>
- [outline.rs:fit_outline] pub(crate) fn fit_outline(p: &[Point], st: &Style, stats: &mut Stats) -> Option<Vec<Cubic>>
- [palette.rs:WHITE_MIN] pub(crate) const WHITE_MIN: u8 = 245
- [palette.rs:parse_hex] pub(crate) fn parse_hex(s: &str) -> Option<[u8; 3]>
- [palette.rs:auto_palette] pub(crate) fn auto_palette(pix: &[Px], w: usize, h: usize, max_colors: usize) -> Vec<[u8; 3]>
- [palette.rs:fold_tones] pub(crate) fn fold_tones(pix: &[Px], palette: Vec<[u8; 3]>) -> Vec<[u8; 3]>
- [palette.rs:unexplained_colours] pub(crate) fn unexplained_colours(pix: &[Px], w: usize, h: usize, residual: &[f32], known: &[[u8; 3]]) -> Vec<[u8; 3]>
- [palette.rs:flat_fraction] pub(crate) fn flat_fraction(pix: &[Px], w: usize, h: usize, palette: &[[u8; 3]]) -> f64
- [pipeline.rs:trace_logo] pub(crate) fn trace_logo(img: &Raster, params: &TraceParams, max_anchors: usize) -> Result<TraceResult, TraceError>
- [pipeline.rs:NAMED_COMPARISONS] #[cfg(test)] pub(crate) thread_local static NAMED_COMPARISONS: std::cell::Cell<usize>
- [restore.rs:RestoreParams] pub(crate) struct RestoreParams { turn: f64, l1: f64, l2: f64, line_res: f64, min_turn: f64, corner_dist: f64 } (implements Clone, Copy, Debug, Default)
- [restore.rs:restore_corners] pub(crate) fn restore_corners(r: &[Point], s0: &[Point], step: f64, p: &RestoreParams) -> (Vec<Point>, Vec<usize>)
- [unmix.rs:Px] pub(crate) type Px = [f32; 4] (premultiplied RGBA pixel in 0..=1)
- [unmix.rs:Switched] pub(crate) type Switched = Vec<(usize, Vec<f32>)> (indices of pixels that switched from their best mix, with their prior per-class weights)
- [unmix.rs:count_ambiguous] pub(crate) fn count_ambiguous(pix: &[Px], width: usize, height: usize, classes: &[[f64; 4]]) -> usize
- [unmix.rs:unmix] pub(crate) fn unmix(pix: &[Px], width: usize, height: usize, classes: &[[f64; 4]]) -> (Vec<Vec<f32>>, Vec<f32>, Switched)

## Invariants
- [bezier.rs:MAX_DEPTH] Recursion in `rec` splits at the midpoint once depth reaches `MAX_DEPTH` (14) if error exceeds `tol`.
- [bezier.rs:fit_cubics] Returns empty `Vec` if `p.len() < 2`, `tol <= 0.0`, or any point in `p` has non-finite coordinates.
- [bezier.rs:fit_one] Falls back to handle lengths `seg / 3.0` when determinant `det.abs() <= 1e-12` or computed lengths are non-finite or `<= 1e-6 * seg`.
- [field.rs:blur_plane] No-op if `w == 0`, `h == 0`, `plane.len() < w * h`, `sigma.is_nan()`, or `sigma <= 0.0`; clamps coordinates to plane bounds (edge repeat) and normalizes kernel weights so per-pixel sums are preserved.
- [field.rs:upsample] Returns empty `Vec` if `w == 0`, `h == 0`, `u == 0`, or `plane.len() < w * h`; uses whole-sample mirror boundary indexing matching `prefilter_line` and clamps output values to `0.0..=1.0`.
- [geom.rs:resample_closed] Returns `None` if `p.len() < 3`, `step.is_nan() || step <= 0.0`, any point is non-finite, or total perimeter is NaN or `<= step`; output sample count is clamped to `8..=MAX_POINTS` (400,000).
- [geom.rs:resample_open] Returns `None` if `p.len() < 2`, `step.is_nan() || step <= 0.0`, any point is non-finite, or total length is NaN or `<= 0.0`; segment count is clamped to `1..=MAX_POINTS` and endpoints are preserved verbatim.
- [geom.rs:smooth_open] Clamps `sigma` to `[0.4, p.len() as f64 / 8.0]` and preserves both endpoints via `smooth_pinned` (returns input unchanged if `p.len() < 5`).
- [geom.rs:find_corners] Returns empty `Vec` if `p.len() < 8 || w == 0` and enforces spacing `> w` samples between adjacent corners including wrap-around.
- [geom.rs:line_fit] Returns `None` if `pts.len() < 2` or residual is non-finite; orients direction `d` to have non-negative dot product with `pts.last() - pts.first()`.
- [geom.rs:circle_fit] Returns `None` if `pts.len() < 3`, 3x3 determinant `< 1e-12`, squared radius is NaN or `<= 1e-12`, or `r`/`resid` is non-finite.
- [geom.rs:arc_cubics] Clamps the number of cubic segments per arc to `1..=64`.
- [geom.rs:sample_cubics] Clamps samples per cubic to `8..=20_000` (using `spacing.max(1e-3)`) and stops after `out.len() > MAX_POINTS * 4`.
- [geom.rs:all_within] Returns `false` if `lim.is_nan() || lim <= 0.0`.
- [march.rs:contours] Returns empty `Vec` if `w < 2 || h < 2 || f.len() < w * h`; emits only closed loops with `>= 3` vertices sorted deterministically by starting edge id, keeping the `f > 0.0` region on the left (negative `area2` for outer boundaries, positive `area2` for holes).
- [outline.rs:fit_open] Preserves start/end points across runs and falls back to a single line segment if resampling fails or `!sane(&segs)`.
- [outline.rs:styled_fit] Preserves original loop winding direction and start angle when snapping a cornerless closed loop to a circle so holes remain oppositely wound from outer outlines.
- [outline.rs:fit_outline] Returns `None` if `p.len() < 3` or any point is non-finite; verifies `styled_fit` outputs via `sane` and mutual `all_within(..., st.max_dev)` checks against the resampled reference, falling back to unsnapped/unrestored fit and then unchecked `plain_fit` (`stats.reverted += 1`).
- [palette.rs:parse_hex] Accepts only 6 ASCII hex digits after trimming whitespace and optional '#', returning None otherwise.
- [palette.rs:clustered] Subsamples to ~20,000 pixels when larger, clamps cluster count k to max_colors.clamp(1, 12).min(px.len()), discards clusters <= 0.1% of samples or with all channels >= WHITE_MIN, merges clusters with dist2 < 400.0, and sorts by descending count.
- [palette.rs:line_art_palette] Returns empty unless ink pixels (any channel <= 255.0 - INK_DEPTH) cover at least MIN_INK_SHARE (0.01) of opaque pixels (alpha > 0.98).
- [palette.rs:unexplained_colours] Ignores pixels within distance 25 (dist2 < 625.0) of known colours or white, requires groups of >= 3 pixels, and sorts by descending count.
- [palette.rs:flat_fraction] Returns 0.0 if solid_pixels is empty; otherwise returns the fraction of solid pixels within distance < 22.0 of palette colours or white.
- [pipeline.rs:trace_logo] Returns Ok(TraceResult::default()) when image dimensions are zero, width * height * 4 != rgba.len() (checked), or the resolved palette is empty.
- [pipeline.rs:trace_logo] Refuses non-flat images with Err(TraceError::NotFlat) when flat_fraction < MIN_FLAT (0.93).
- [pipeline.rs:choose_palette] Validates all hex entries in params.logo_colors (returning Err(TraceError::BadPalette) on invalid input), caps distinct colours at MAX_COLOURS (10) separated by >= SAME_COLOUR (12.0), and clamps auto-detected colour count to [2, MAX_COLOURS].
- [pipeline.rs:trace_logo] Bounds work via WORK_MAX_SIDE (1024), up to 6 downsampling iterations when count_ambiguous > EDGE_BUDGET (150,000) and w * h > 16,384, and field upsampling factor clamped to 2..=8 within FIELD_CELLS_MAX (6,000,000).
- [pipeline.rs:trace_logo] Refuses classes exceeding MAX_LOOPS_PER_CLASS (500 in tests, 20,000 otherwise) with Err(TraceError::TooComplex { max: max_anchors }) instead of truncating.
- [pipeline.rs:keep_shape] Enforces the max_anchors budget using saturating addition and returns Err(TraceError::TooComplex { max: max_anchors }) if exceeded.
- [pipeline.rs:shape_subpaths] Discards outer outlines and holes whose |painted_area| < NO_AREA (1e-6), and discards holes if their outer outline is discarded.
- [pipeline.rs:to_subpath] Returns None if segs is empty or any resulting anchor/handle coordinate is non-finite; [pipeline.rs:style] replaces non-finite TraceParams values with defaults and clamps to [0.0, 1.0].
- [pipeline.rs:trace_logo] Emits traced paths in painter's order (descending area, then ascending class index).
- [restore.rs:restore_corners] Returns (r.to_vec(), Vec::new()) unchanged when r.len() < 16, s0.len() != r.len(), or step is NaN or <= 0.0.
- [restore.rs:restore_corners] Rejects candidate corners with line residual > p.line_res, turning angle outside [p.min_turn, 160.0] degrees, |cross| < 1e-6, non-finite intersection, distance > p.corner_dist, or overlapping replaced stretches (circular index distance <= 2 * l1 + 1).
- [unmix.rs:best_mixes] Each pixel's mix uses 1, 2, or 3 classes; multi-class solutions reject any pre-clamp weight < -0.02 or weight sum < 1e-9, clamp weights to [0.0, 1.0], and normalize weights to sum to 1 (single-class PURE pixels take weight 1.0 in [unmix.rs:unmix]).
- [unmix.rs:inv2], [unmix.rs:inv3], [unmix.rs:subsets] 2x2 and 3x3 normal-matrix inversions require det.abs() > 1e-9; degenerate subsets are omitted rather than panicking or dividing by zero.
- [unmix.rs:best_mixes], [unmix.rs:subsets] Pair and triple subsets apply ridge regularization (LAMBDA = 30.0) and complexity penalties (4e-4 for 2-class, 1.2e-3 for 3-class); Mixes::residual is clamped >= 0.0, and tied candidates only include 2-class mixes satisfying res - penalty <= REPRODUCES ((4.0 / 255.0)^2), excluding top and any pair containing a reproducing single class.
- [unmix.rs:unmix], [unmix.rs:in_flat_area], [unmix.rs:pure_runs] Flat-area pixels (all 8-neighbors within FLAT = 1.5 / 255.0) are never marked tied, and pixels within PURE (4.0 / 255.0) of a class belonging to an 8-connected same-class run of length >= LINE (2 * NEARBY + 1 = 13) keep their single-class assignment and never switch.
- [unmix.rs:unmix], [unmix.rs:across_edge], [unmix.rs:RowDistances] A tied pixel switches to a 2-class mix only when across_edge verifies an edge transition (requiring len2 > 1e-12, monotonic walks <= WALK = 5 for in-between classes, or straddled/reaches <= NEARBY = 6 for beyond classes) and the candidate's distance (capped at NEARBY + 1) is strictly less than the best mix's distance; residual retains the best mix's squared error.
- [unmix.rs:unmix], [unmix.rs:count_ambiguous], [unmix.rs:across_edge], [unmix.rs:RowDistances] Slice accesses and dimension arithmetic use saturating_mul, .get/.get_mut, and width.max(1) to avoid out-of-bounds panics or division by zero on mismatched slice lengths or zero dimensions.

## Side Effects
- [pipeline.rs:NAMED_COMPARISONS] Under `#[cfg(test)]`, increments thread-local `Cell<usize>` during named palette deduplication in `[pipeline.rs:choose_palette]`; `[field.rs:blur_plane]` mutates caller-owned `&mut [f32]` planes in place. No production I/O or global state mutations exist.

## Verification
- Run: `cargo test -p vectorcraft-trace`
