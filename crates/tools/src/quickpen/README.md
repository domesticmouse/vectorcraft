# crates/tools/src/quickpen

## Overview
`crates/tools/src/quickpen` provides the editing and endpoint-length submodules supporting `QuickPenTool` (`crates/tools/src/quickpen.rs`):

- `edit.rs`: Implements idle-state selection and dragging of anchors and segments on already-selected paths (`Grab`, `grab_at`, `cursor`, `Edit`), snapping moved anchors via `PointSnap` and emitting `select.anchors`, `select.segments`, and `path.moveAnchors` (`"interpolate": true`) actions while guarding against concurrent document or selection mutations.
- `length.rs`: Implements pure geometric inspection and resizing for straight line or circular arc ends of open subpaths (`EndShape`, `EndPiece`, `end_piece`, `with_length`), used both by Quick Pen length-handle drags and the `path.quickPenLength` command.

## Interface
- [edit.rs:MOVED] pub(super) const MOVED: &str = "moved"
- [edit.rs:Grab] pub(super) enum Grab { Anchor { id: NodeId, si: usize, ai: usize, at: Point, end: bool }, Segment { id: NodeId, si: usize, seg: usize } } with pub(super) fn id(self) -> NodeId
- [edit.rs:grab_at] pub(super) fn grab_at(cx: &ToolContext, p: Point, tol: f64) -> Option<Grab>
- [edit.rs:cursor] pub(super) fn cursor(cx: &ToolContext, grab: Grab) -> Cursor
- [edit.rs:Edit] pub(super) struct Edit with pub(super) fields (grab, start, shift, began, moved, revision, interrupted, guides) and pub(super) methods new, open, finish, unchanged, drag
- [length.rs:MIN_LENGTH] pub const MIN_LENGTH: f64 = 0.001
- [length.rs:MAX_LINE_LENGTH] pub const MAX_LINE_LENGTH: f64 = 1e6
- [length.rs:EndShape] pub enum EndShape { Line, Arc { center: Point, radius: f64, sweep: f64 } }
- [length.rs:EndPiece] pub struct EndPiece { pub shape: EndShape, pub fixed: Point, pub end: Point, pub out: Vec2, pub length: f64 } with pub fn max_length(&self) -> f64, pub fn length_toward(&self, p: Point, near: f64) -> f64, pub fn length_dragged(&self, press: Point, p: Point, near: f64) -> f64
- [length.rs:end_piece] pub fn end_piece(sp: &SubPath, at_start: bool) -> Option<EndPiece>
- [length.rs:with_length] pub fn with_length(sp: &SubPath, at_start: bool, length: f64) -> Option<SubPath>

## Invariants
- [edit.rs:grab_at] Queries `shown_paths(cx)` with anchors checked before segments; marks `Grab::Anchor::end` true only when `!sp.closed && (ai == 0 || ai + 1 == sp.anchors.len())`.
- [edit.rs:Edit::open] Latches `self.interrupted = true` whenever `self.began && self.revision.is_some_and(|r| r != cx.revision)` so external document or selection changes stop subsequent drag previews.
- [edit.rs:Edit::drag] Starts a move only when `self.unchanged(cx)` confirms the grabbed node (`same_node`) and `*cx.selection` match press time; emits `Action::Preview("path.moveAnchors", ...)` with `"interpolate": true` only when `d.x.is_finite() && d.y.is_finite()`.
- [edit.rs:Edit::finish] Emits `Some(Action::Cancel)` only when `self.began && self.open(cx) && !self.moved`; otherwise returns `Some(Action::Commit)` when `self.began` is true.
- [length.rs:EndPiece::length_toward] Clamps computed length to `[MIN_LENGTH, self.max_length()]` (`0.001..=1e6` for `Line`, `0.001..=MAX_TURN.to_radians() * radius` for `Arc`) and returns `near` or `self.length` when the arc radius/offset (`b.hypot() <= 1e-12 || radius <= 0.0`) or line direction is degenerate.
- [length.rs:end_piece] and [length.rs:last_piece] Return `None` for closed subpaths (`sp.closed`), fewer than two anchors, straight chords with length `<= 1e-9` or non-finite, or segments failing circularity (`turn.abs() <= 1e-9 || turn.abs() > FRAC_PI_2 + 1e-6`, `MAX_TURN.to_radians() * r < MIN_LENGTH`, or deviations beyond `ARC_TOL`); stop accumulating multi-segment arcs when `(sweep + t).abs() >= 2.0 * PI - 1e-9`.
- [length.rs:with_length] Returns `None` if `sp.closed` is true, `last_piece(sp, at_start)` fails, or `length` falls outside `MIN_LENGTH..=piece.max_length()`; redraws arcs in cubic segments of at most `FRAC_PI_2` radians each.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-tools`
