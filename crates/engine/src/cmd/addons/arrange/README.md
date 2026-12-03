# crates/engine/src/cmd/addons/arrange

## Overview
`crates/engine/src/cmd/addons/arrange` contains `marks.rs`, which implements the `addon.arrange.markBounds` ("Mark Bounds of Each") command for `vectorcraft-engine`. It reads the geometric or visual bounding boxes of selected root objects and inserts non-filling stroked corner L-marks or full bounding rectangles directly above each object (or above its outermost non-top-level clipping ancestor) in a single undoable `Session::edit` transaction.

## Interface
- [marks.rs:COMMAND] `pub const COMMAND: &str = "addon.arrange.markBounds"` — command identifier for Mark Bounds of Each.
- [marks.rs:specs] `pub fn specs() -> Vec<CommandSpec>` — registers `"addon.arrange.markBounds"` under `Object › Plug-ins › Arrange Tools`, enabled by `has_selection`, accepting `style?` (`"corners" | "rectangle"`, default `"corners"`), `bounds?` (`"geometric" | "visual"`, default `"geometric"`), `length?` (`0.001..=1000000` pt, default `10`), `weight?` (`0.01..=1000` pt, default `1`), and `color?` (default `"#ff0000"`), returning `{ ids, count }`.

## Invariants
- [marks.rs:mark_bounds] Rejects selections where `roots.len() > MAX_OBJECTS` (`20000`).
- [marks.rs:MIN_WEIGHT] [marks.rs:MAX_WEIGHT] [marks.rs:mark_bounds] Requires `style` in `["corners", "rectangle"]`, `bounds` in `["geometric", "visual"]`, `length` in `(LEAST, LIMIT)`, `weight` in `0.01..=1000.0` (`MIN_WEIGHT..=MAX_WEIGHT`), and a valid `color`.
- [marks.rs:FLAT] [marks.rs:mark_bounds] Skips guides (`n.is_guide()`) and objects lacking finite bounds with `width > FLAT || height > FLAT` (`1e-9`); in `"corners"` mode, skips objects where `!(lx > FLAT || ly > FLAT)`.
- [marks.rs:mark_bounds] Fails with `bad(COMMAND, ...)` without recording an undo step if no objects produce marks (`"nothing to mark: the selection is too small for corner marks"` when `too_small`, else `"nothing to mark: the selection has no bounds"`).
- [marks.rs:legs] Clamps each corner leg length to `(length.min(r.width() / 2.0), length.min(r.height() / 2.0))`.
- [marks.rs:corners] [marks.rs:corner_paths] Deduplicates coincident rectangle corners where both `|dx| <= FLAT` and `|dy| <= FLAT` relative to an earlier corner, emitting open 3-point polylines or single segments when one leg `<= FLAT`.
- [marks.rs:anchor] Walks enclosing clipping ancestors only while `d.parent_of(up).is_some()`, escaping nested clip groups/sublayers without escaping a top-level clipping layer.
- [marks.rs:mark_bounds] Gives every generated mark `Appearance` a `Paint::None` fill and `Paint::solid(color)` stroke at `weight`.

## Side Effects
- [marks.rs:mark_bounds] Executes a single `s.edit("Mark Bounds of Each", ...)` undo transaction when at least one mark is created, allocating IDs via `d.alloc_id()`, creating `"Bounds"` `Path` nodes (`"rectangle"`) or `"Corner Marks"` `Group` nodes (`"corners"`), inserting them above each resolved anchor via `d.insert_beside(lists, false)`, and replacing the `Selection` via `sel.set(...)`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
