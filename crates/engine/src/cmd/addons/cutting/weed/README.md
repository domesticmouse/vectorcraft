# crates/engine/src/cmd/addons/cutting/weed

## Overview
This directory implements the geometric core for the cutting weeding-lines feature (`Weed Box and Lines`) within `vectorcraft-engine`. It converts selected document nodes—including paths, compound paths, text, images, symbol instances, placed documents, live objects, groups, and nested clip groups—into a flattened polygonal `Region` representation (`Reader`), computes the visible outline segments of clipped and grouped art (`Region::outline`), and slices evenly spaced horizontal and vertical weeding lines across a bounding frame (`lines`) so they stop outside filled areas and at a configurable gap from cut outlines.

The design emphasizes deterministic scanline evaluation and bounded computational cost. Rather than performing general 2D boolean polygon clipping, `Region` evaluates filled intervals along individual weeding lines (`spans`, `crossings`, and `spans_on` indexed via `Layout`), and enforces explicit budgets (`MAX_POINTS`, `MAX_DEPTH`, `MAX_PAIRS`, `MAX_NEAR`, and `max_pieces`) with `Result<_, String>` error returns on complex selections.

## Interface
- [geometry.rs:MAX_POINTS] pub(super) const MAX_POINTS: usize = 200_000
- [geometry.rs:MAX_DEPTH] pub(super) const MAX_DEPTH: usize = vectorcraft_doc::depth::MAX_DRAWN_DEPTH
- [geometry.rs:Segment] pub(super) type Segment = (Point, Point)
- [geometry.rs:Poly] pub(super) struct Poly
- [geometry.rs:Region] pub(super) enum Region { Shape { polys: Vec<Poly>, rule: FillRule }, Union(Vec<Region>), Clip { clip: Box<Region>, content: Box<Region> } }
- [geometry.rs:Region::spans] pub(super) fn spans(&self, vertical: bool, c: f64) -> Vec<(f64, f64)>
- [geometry.rs:Region::spans_on] pub(super) fn spans_on(&self, layout: &Layout, line: &[(usize, f64, i32)], base: usize) -> Vec<(f64, f64)>
- [geometry.rs:Region::outline] pub(super) fn outline(&self) -> Result<Vec<Segment>, String>
- [geometry.rs:Reader] pub(super) struct Reader<'a>
- [geometry.rs:Reader::new] pub(super) fn new(doc: &'a Document) -> Self
- [geometry.rs:Reader::read] pub(super) fn read(&mut self, nodes: &[&Node]) -> Result<Option<Region>, String>
- [geometry.rs:Reader::read_ids] pub(super) fn read_ids(&mut self, ids: &[NodeId]) -> Result<Option<Region>, String>
- [geometry.rs:Crossings] pub(super) type Crossings = Vec<Vec<(usize, f64, i32)>>
- [geometry.rs:Layout] pub(super) enum Layout { Shape, Union { starts: Vec<usize>, parts: Vec<Layout> }, Clip { clip_shapes: usize, clip: Box<Layout>, content: Box<Layout> } }
- [geometry.rs:Layout::of] pub(super) fn of(region: &Region) -> (Layout, usize)
- [geometry.rs:crossings] pub(super) fn crossings(region: &Region, vertical: bool, v0: f64, step: f64, count: usize) -> Result<Crossings, String>
- [geometry.rs:Counts] pub(super) struct Counts { pub horizontal: usize, pub vertical: usize }
- [geometry.rs:lines] pub(super) fn lines(region: &Region, outline: &[Segment], frame: Rect, n: Counts, gap: f64, max_pieces: usize) -> Result<Vec<Segment>, String>

## Invariants
- [geometry.rs:Reader::node] Returns Err if group/expansion nesting depth exceeds MAX_DEPTH (vectorcraft_doc::depth::MAX_DRAWN_DEPTH); skips invisible nodes, guide paths, and ruler guides.
- [geometry.rs:Reader::read_ids] Deduplicates and drops descendant paths when an ancestor is selected, skips nodes inside hidden ancestor containers, promotes standalone clip-path selections to their enclosing clip group/layer, and wraps selected content in enclosing clip regions.
- [geometry.rs:Reader::clip_region] Forces all clipping subpaths to closed = true so open clipping paths clip as closed regions.
- [geometry.rs:Reader::count] Enforces total flattened point budget MAX_POINTS (200_000) across Reader::shape, Reader::polygon, and Reader::polys (curve flattening tolerance TOLERANCE = 0.02), returning Err when exceeded.
- [geometry.rs:poly] Rejects subpaths with fewer than 2 points or any non-finite coordinate (returns None).
- [geometry.rs:within] Bounds clip-group outline intersection work across Region::outline by MAX_PAIRS (40_000_000), returning Err when exceeded.
- [geometry.rs:crossings] Returns Err if total candidate segment-line intersection pairs exceed MAX_NEAR (10_000_000); sorts each line's crossings by shape index then position along the line to match Layout::of numbering for Region::spans_on.
- [geometry.rs:lines] Skips horizontal/vertical passes with step <= 0.0, returns Err if outline-to-line proximity candidate pairs exceed MAX_NEAR (10_000_000) or emitted segments exceed max_pieces, omits pieces shorter than MIN_PIECE (0.01), and emits horizontal lines top-to-bottom followed by vertical lines.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-engine`
