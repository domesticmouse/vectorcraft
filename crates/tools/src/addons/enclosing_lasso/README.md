# crates/tools/src/addons/enclosing_lasso

## Overview
The `crates/tools/src/addons/enclosing_lasso` directory contains `region.rs`, which implements a prepared spatial acceleration structure (`Region`) for a freehand Enclosing Lasso selection loop. Upon construction from a `BezPath`, it validates that the loop encloses a non-empty region under the even-odd fill rule (`vectorcraft_pathops::try_normalize`) and consists solely of line segments, storing both the original `BezPath` and converted `PathData` alongside an axis-aligned bounding box and edge list.

To accelerate repeated geometric queries during a lasso gesture, `Region` partitions the vertical bounding span into 1 to 256 horizontal row buckets (`rows`). This enables fast single-row even-odd point-in-polygon tests with boundary tolerance (`contains`), deduplicated conservative edge-to-rectangle queries (`near`), and uniform box containment classification (`box_coverage`) for quickly accepting or rejecting rectangular bounds without full intersection checks.

## Interface
- [region.rs:Region] pub(super) struct with pub(super) fields path: BezPath and data: PathData
- [region.rs:Region::new] pub(super) fn new(path: BezPath) -> Option<Self>
- [region.rs:Region::contains] pub(super) fn contains(&self, p: Point) -> bool
- [region.rs:Region::near] pub(super) fn near(&self, b: Rect) -> impl Iterator<Item = &Line>
- [region.rs:Region::box_coverage] pub(super) fn box_coverage(&self, b: Rect) -> Option<bool>

## Invariants
- [region.rs:Region::new] Returns None unless try_normalize(&data, FillRule::EvenOdd) succeeds with a non-empty result, bounds width and height are finite and > 0.0, and every segment in path.segments() is a PathSeg::Line.
- [region.rs:Region::new] Spatial row bucket count is clamped via edges.len().clamp(1, 256), and every edge is registered across rows spanning [min_y - 1e-7, max_y + 1e-7].
- [region.rs:Region::row] Row index calculation clamps the scaled y value to [0.0, self.rows.len() as f64 - 1.0].
- [region.rs:Region::contains] Returns false for non-finite points or points outside bounds expanded by 1e-7; returns true if edge.nearest(p, 1e-9).distance_sq <= 1e-14; otherwise applies even-odd ray-crossing within the single row for p.y.
- [region.rs:Region::near] Yields each candidate edge at most once by checking first + offset == first.max(start), and filters to edges whose bounding box overlaps b expanded by 1e-7.
- [region.rs:Region::box_coverage] Returns Some(false) if !b.is_finite(); otherwise returns Some(self.contains(b.origin())) when near(b) is empty and None when edges are near b.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-tools`
