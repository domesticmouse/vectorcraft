# crates/engine/src/cmd/typecmd

## Overview
The `crates/engine/src/cmd/typecmd` module currently contains `block.rs`, which implements Dynamic Text ("Block") fitting for area type (`TextObject::dynamic_text` with `TextKind::Area`). Its goal is to size each typed line (delimited by `\n` or U+2028) so that the line fills the available horizontal or vertical cell width of the area frame after subtracting frame inset, column/row gutters, and paragraph indents.

To measure line widths without wrapping, `block.rs` probes `TextObject` layout as `TextKind::Point` using `vectorcraft_text::layout` and `FontDb::global()`, computes target sizes in 0.1 pt increments within `[0.1, 1296.0]`, and scales each line's `TextRun` styles proportionally from the initial run state. Up to `BLOCK_PASSES` (4) refinement passes correct lines whose widths scale non-linearly (such as fixed tab stops) or that still wrap into multiple laid-out lines due to frame shape or list markers, while `needed_room` exposes the frame width required to preserve the widest line at its current size.

## Interface
- [block.rs:BLOCK_PASSES] pub(crate) const BLOCK_PASSES: usize = 4 — maximum number of refinement passes run in block_fit.
- [block.rs:size_at] pub(crate) fn size_at(runs: &[TextRun], byte: usize) -> f64 — returns the font size of the run covering byte, falling back to vectorcraft_text::edit::style_at(runs, byte).size.
- [block.rs:needed_room] pub(crate) fn needed_room(t: &TextObject) -> Option<(f64, usize, usize)> — returns the widest typed line's required frame room (plus indents and a 0.04 * width / size margin), its starting byte offset, and its paragraph index, or None if no valid line width or point scale exists.
- [block.rs:block_fit] pub(crate) fn block_fit(t: &mut TextObject) -> bool — fits Dynamic Text area frames by scaling each non-empty typed line's font size and related metrics to fill available cell width, returning true when t.runs changed.

## Invariants
- [block.rs:SIZES] Fitted font sizes in document points are clamped to [0.1, 1296.0] and rounded down to 0.1 pt steps via [block.rs:tenths] (((points * 10.0 + 1e-6).floor() / 10.0).clamp(SIZES.0, SIZES.1)).
- [block.rs:BLOCK_PASSES] Refinement in [block.rs:block_fit] executes at most BLOCK_PASSES (4) passes; per-line too_wide tracks the smallest size measured above avail + 1e-6 so later passes clamp downward to tenths(*wide - 0.1) and never revisit too-wide sizes.
- [block.rs:block_fit] No changes are made to t.runs unless t.dynamic_text is true, t.kind is TextKind::Area with finite frame bounds, style_scale().points is finite and > 1e-12, and computed cell width is finite and > 1e-9.
- [block.rs:block_fit] Empty typed lines (l.content == l.start) or lines without finite positive widths/sizes retain their original size; scaled runs always compute leading as Some((st.size + gap).max(SIZES.0 / points)), clear glyph_alternate on split continuation pieces (at > off), and pass through vectorcraft_text::edit::normalize.
- [block.rs:needed_room] Requires finite style_scale().points > 1e-12, non-empty line content, finite width > 1e-9, and finite size > 0.0; when negative indents make width + indents <= 1e-9, room falls back to width before adding 0.04 * width / size.

## Side Effects
- [block.rs:block_fit] Mutates t.runs in place (splitting runs at typed-line boundaries, scaling style.size, baseline_shift, tcy_up_down, tcy_left_right, warichu_gap, and inline.baseline_shift, setting style.leading, clearing glyph_alternate on continuation splits, and normalizing runs).
- [block.rs:needed_room] Reads the global font database singleton via vectorcraft_text::FontDb::global().
- [block.rs:block_fit] Reads the global font database singleton via vectorcraft_text::FontDb::global() and invokes vectorcraft_text::layout across probe and area layouts.

## Verification
- Run: `cargo test -p vectorcraft-engine`
