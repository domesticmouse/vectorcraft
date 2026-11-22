# crates/cad/src/hpgl/write

## Overview
The `crates/cad/src/hpgl/write` module provides two self-contained geometric helper submodules supporting HPGL output preparation: floating-point polyline clipping against closed regions (`clip.rs`) and integer-coordinate path nesting analysis in plotter units (`nest.rs`).

`clip.rs` builds a `Region` from `vectorcraft_geom` primitives (`FillRule`, `Point`, `Rect`) to split polylines at ring boundary crossings and retain segments whose midpoints fall inside or on edges under NonZero or EvenOdd fill rules, merging contiguous or closed-loop pieces. `nest.rs` operates directly on `(i64, i64)` plotter-unit coordinates using `i128` geometric predicates and a bounded spatial `Grid` to determine which paths lie inside which larger closed paths so inner paths can be ordered before outer ones. Both modules bound execution cost via mutable `u64` work budgets that abort cleanly with `None` if exhausted.

## Interface
- [clip.rs:Region] pub(super) struct representing a clipping region of closed Point rings under a vectorcraft_geom::FillRule
- [clip.rs:Region::new] pub fn new(rings: Vec<Vec<Point>>, rule: FillRule) -> Option<Self>
- [clip.rs:Region::cut] pub fn cut(&self, line: &[Point], budget: &mut u64) -> Option<Vec<Vec<Point>>>
- [nest.rs:bounds] pub(super) fn bounds(p: &[(i64, i64)]) -> [i64; 4]
- [nest.rs:outer] pub(super) fn outer(paths: &[Vec<(i64, i64)>], boxes: &[[i64; 4]], work: &mut u64) -> Option<Vec<Vec<usize>>>

## Invariants
- [clip.rs:Region::new] Filters out rings with fewer than 3 points and returns None if no valid ring remains so Region always has at least one ring and valid bounds.
- [clip.rs:Region::cut] Enforces a caller-supplied u64 work budget via [clip.rs:spend] (checked_sub), returning None when exhausted; costs edges per overlapping segment plus edges.saturating_mul(2) per sub-segment midpoint test.
- [clip.rs:Region::cut] Emits only polylines with at least 2 points (via [clip.rs:flush]), joins consecutive inside segments within distance 1e-9, and stitches closed input polylines (line.len() > 2 && line.first() == line.last()) when the first and last output endpoints are within 1e-9.
- [clip.rs:Region::crossings] Restricts edge intersection parameters t strictly to (1e-12, 1.0 - 1e-12), sorted with f64::total_cmp and deduplicated within 1e-12; [clip.rs:intersect] rejects near-parallel denominators and requires t, u in 0.0..=1.0.
- [clip.rs:Region::on_edge] Treats points within Euclidean distance <= 1e-6 of any ring edge as inside in [clip.rs:Region::contains], otherwise evaluating NonZero or EvenOdd winding.
- [nest.rs:closed] Defines a closed path strictly as p.len() > 3 && p.first() == p.last().
- [nest.rs:outer] Enforces strict size ordering (size.get(a), a) < (size.get(r), r) (bounding-box i128 area, then [nest.rs:twice_area], then path index) and bounding-box containment so nesting is acyclic and identical outlines are not nested inside each other.
- [nest.rs:spend] Enforces the work: &mut u64 budget via checked_sub, setting *work = 0 and returning None on exhaustion without panicking.
- [nest.rs:Grid] Clamps grid resolution per side to 1..=512 ([nest.rs:MAX_GRID_SIDE]) and routes closed paths covering more than 4 cells ([nest.rs:MAX_CELLS_PER_PATH]) into Grid.wide instead of replicating them across cells.
- [nest.rs:inside] Requires no segment crossings, every sub-segment midpoint (tested exactly in doubled i128 coordinates by [nest.rs:locate] under the even-odd rule) to lie inside or on the boundary of ring, and at least one sub-segment midpoint to lie strictly inside.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-cad`
