# crates/tools/src/addons/trim

## Overview
`crates/tools/src/addons/trim` implements the pure planning logic for the "Trim at Crossings" feature in `plan.rs`. It separates hit detection and crossing-span computation from document mutation so that both the `addon.pathtools.trim` command and interactive tool previews compute identical trim plans against a `vectorcraft_doc::Document`.

Given a `Pick` (single point with tolerance, rectangle, or polyline), optional isolation-mode scope, and explicit `Limits` budgets, `plan` discovers editable non-mask paths, filters targets, delegates crossing and span splitting to `vectorcraft_pathops::addons::pathtools`, and caches per-path crossing spans and over-budget failures in `Stretches` for reuse across repeated picks on an unchanged document.

## Interface
- [plan.rs:Pick] enum Pick { At(Point, f64), Rect(Rect), Line(Vec<Point>, Rect) }
- [plan.rs:TooMuch] enum TooMuch { Crossings, Line, Paths }
- [plan.rs:TooMuch::message] fn message(self) -> &'static str
- [plan.rs:Limits] struct Limits { pub paths: usize, pub box_tests: usize, pub line_tests: usize, pub crossings: pt::Work }
- [plan.rs:Limits::COMMAND] const COMMAND: Limits
- [plan.rs:Trimmed] struct Trimmed { pub id: NodeId, pub pieces: Vec<PathData>, pub removed: Vec<SubPath>, pub count: usize }
- [plan.rs:Stretches] struct Stretches (with #[derive(Default)])
- [plan.rs:Stretches::clear] fn clear(&mut self)
- [plan.rs:plan] fn plan(d: &Document, isolation: Option<NodeId>, pick: &Pick, limits: Limits, stretches: &mut Stretches) -> Result<Vec<Trimmed>, TooMuch>

## Invariants
- [plan.rs:parts] Filters document nodes bottom-to-top to include only editable NodeKind::Path nodes with control_bounds(), guide == false, clipping == false, and outside the first-child mask subtree of any node where n.clips() is true.
- [plan.rs:plan] When isolation is Some(r), only paths equal to r or with r in d.ancestry(id) are eligible trim targets, while all other parts overlapping b.inflate(1e-3, 1e-3) still participate as crossing paths.
- [plan.rs:plan] For Pick::At(at, tolerance), selects at most one target path with path.nearest(*at) distance <= tolerance, breaking equal-distance ties in favor of the topmost (later in parts) path.
- [plan.rs:plan] Returns Err(TooMuch::Paths) if targets.len() > limits.paths or targets.len().saturating_mul(parts.len()) > limits.box_tests.
- [plan.rs:crossed_by_line] Inflates each subpath cubic segment's control-point box by (1e-9, 1e-9) and decrements the shared line-test budget (initialized to limits.line_tests) via checked_sub(1) per line-segment pair and segment test, returning Err(TooMuch::Line) via [plan.rs:touches] when exhausted.
- [plan.rs:plan] Shares a single crossing work budget (limits.crossings) across all targets in a pick and returns Err(TooMuch::Crossings) if cached draw or pt::crossings_on_within exhausts it; resets stretches.too_much whenever stretches.whole != Some(limits.crossings) and caches a failed path in stretches.too_much only when it started with the full whole budget.
- [plan.rs:trimmed] Skips computing crossings for Pick::Rect or Pick::Line if no subpath of the target path is touched, omits paths with count == 0 from the returned Vec<Trimmed>, and retains only removed subpaths with at least 2 anchors.
- [plan.rs:plan] Output pieces per Trimmed: empty when no subpaths remain, one PathData::single per remaining subpath when the source path had 1 subpath, or a single PathData::new(subs) when the source path had multiple subpaths.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-tools`
