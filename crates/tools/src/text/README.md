# crates/tools/src/text

## Overview
The `crates/tools/src/text` chunk implements the Type tool's `Tool` trait behavior alongside supporting modules for missing-font edit confirmation, plain-text/IME offset arithmetic across text runs, and text-threading port geometry, hit-testing, and overlays. Together these modules handle pointer and keyboard editing (horizontal/vertical, RTL-aware movement, attribute stepping), IME composition and surrounding-text deletions, tool options serialization and validation, and canvas overlays for carets, selections, constrained text frames, and threaded story ports.

Architecturally, `tool.rs` wires `TypeTool` into the `crate::Tool` lifecycle while delegating UTF-8-safe multi-segment boundary math to `plain.rs`, missing-font story inspection and dialog payload formatting to `missing.rs`, and port placement, overflow caching, and hit-testing to `ports.rs` (which is also re-exported from `crates/tools/src/text.rs` via `thread_ports`, `port_at`, and `port_near`).

## Interface
- [missing.rs:MISSING_FONT_EDIT] - public `&str` constant (`"missingFontEdit"`) naming the missing-font edit confirmation dialog kind (re-exported by `text.rs`)
- [missing.rs:PendingEdit] - `pub(super)` struct tracking a deferred edit (`token`, `revision`, `id`, `byte`, `accepted`) awaiting missing-font dialog confirmation
- [missing.rs:unavailable_fonts] - `pub(super)` function collecting up to `LISTED` distinct non-exact fonts across a text object's threaded story and the count of remaining fonts
- [missing.rs:question] - `pub(super)` function serializing the missing-font confirmation payload (`token`, `id`, `missing`, `style`, `more`) as `serde_json::Value`
- [plain.rs:step_key] - public function (re-exported by `text.rs`) mapping Alt+arrow keys (with shift/caret/vertical orientation flags) to type attribute step names (`"kerning"`, `"tracking"`, `"leading"`, `"baselineShift"`) and signed step deltas
- [plain.rs:char_range_to_bytes] - `pub(super)` function converting a character `Range<usize>` into a UTF-8 byte `Range<usize>`
- [plain.rs:common_affixes] - `pub(super)` function computing non-overlapping common prefix (bounded by `max_prefix`) and suffix byte lengths on char boundaries
- [plain.rs:plain_len] - `pub(super)` function returning the total byte length of `&[&str]` segments
- [plain.rs:plain_is_boundary] - `pub(super)` function testing whether a byte offset is a UTF-8 char boundary across concatenated `&[&str]` segments
- [plain.rs:plain_floor_boundary] - `pub(super)` function clamping and rounding a byte offset backward to a UTF-8 boundary across `&[&str]` segments
- [plain.rs:plain_ceil_boundary] - `pub(super)` function clamping and rounding a byte offset forward to a UTF-8 boundary across `&[&str]` segments
- [plain.rs:plain_chars_before] - `pub(super)` function finding the byte offset `n` characters before `at` across `&[&str]` segments
- [plain.rs:plain_chars_after] - `pub(super)` function finding the byte offset `n` characters after `at` across `&[&str]` segments
- [ports.rs:PORT_RISE_PX] - public `f64` constant (`12.0`) for screen-pixel offset of area/path text ports from frame corners or brackets (re-exported by `text.rs`)
- [ports.rs:PORTS_MAX] - public `usize` constant (`1_000`) capping how many selected threadable text objects display or accept clicks on ports (re-exported by `text.rs`)
- [ports.rs:Port] - public enum (`In`, `Out`) identifying a text frame's threading port (re-exported by `text.rs`)
- [ports.rs:PortState] - public enum (`Empty`, `Threaded`, `Overflow`) representing a port's visual state (re-exported by `text.rs`)
- [ports.rs:port_centre] - public function computing the document-space centre `Point` of a `Port` on a `TextObject` (re-exported by `text.rs`)
- [ports.rs:port_states] - public function computing `(PortState, PortState)` for a frame's in and out ports from `Document::text_threads` and overflow state (re-exported by `text.rs`)
- [ports.rs:push_port] - public function appending port box, outline, and arrow/overflow `Overlay` primitives (re-exported by `text.rs`)
- [ports.rs:ports] - `pub(super)` function pushing both `In` and `Out` port overlays for a text object
- [ports.rs:ported] - public function returning `Some(&TextObject)` if a node is threadable area or on-path text (re-exported by `text.rs`)
- [ports.rs:ports_shown] - public function returning whether at most `PORTS_MAX` selected nodes are `ported` (re-exported by `text.rs`)
- [ports.rs:port_at] - `pub(crate)` function hit-testing the nearest selected port at `p` (re-exported by `text.rs`)
- [ports.rs:port_near] - `pub(crate)` function finding the closest selected port within hit tolerance of `p` along with its distance (re-exported by `text.rs`)
- [ports.rs:PortMarks] - public `Default` struct caching per-frame layout overflow verdicts keyed by `NodeId`, `layout_inputs`, and `TextObject` (re-exported by `text.rs`)
- [ports.rs:thread_ports] - public function rendering port overlays for selected threadable text objects using `PortMarks` (re-exported by `text.rs`)
- [tool.rs:TypeTool] - `impl Tool for TypeTool` implementing `id`, `busy`, `wants_text`, `claims_key`, `drop_press`, `pointer`, `text_input`, `key`, `ime_preedit`, `ime_delete_surrounding`, `ime_target`, `composing`, `ime_caret`, `deactivate`, `waiting`, `poll`, `after_command`, `notify`, `options`, `set_option`, `check_option`, `overlays`, and `cursor`

## Invariants
- [missing.rs:unavailable_fonts] - collects at most `LISTED` (8) distinct `(family, style)` entries via `BTreeSet` across `doc.story_of(id)`, counting additional non-exact fonts in `more`, and skips empty/inline runs ([missing.rs:run_fonts]), blank or generic CSS families, and names longer than `MAX_NAME` (256 bytes)
- [missing.rs:PendingEdit] - pairs each deferred edit with `revision: (u64, u64)` so callers can ensure an answer for a modified document does not start editing
- [plain.rs:char_range_to_bytes] - returns `None` when character indices exceed `s` or `r.start > r.end`
- [plain.rs:common_affixes] - bounds prefix length by `max_prefix` and suffix length by `(a.len() - p).min(b.len() - p)` so prefix and suffix lie on UTF-8 boundaries and never overlap
- [plain.rs:plain_floor_boundary] - clamps byte offsets to `plain_len(segments)` and aligns to a UTF-8 boundary across segment edges ([plain.rs:plain_ceil_boundary])
- [ports.rs:port_centre] - returns `None` for `TextKind::Point` or empty `ArcPath`/missing bounds or span, clamps area-port rise to `len / 2.0`, and guards vector normalization with `len > 1e-9 && len.is_finite()`
- [ports.rs:ports_shown] - caps port rendering and hit-testing at `PORTS_MAX` (1,000) selected threadable objects; when exceeded, [ports.rs:port_near] returns `None` and [ports.rs:thread_ports] returns an empty overlay list and clears cached marks
- [ports.rs:thread_ports] - invalidates cached overflow results in [ports.rs:PortMarks] whenever `vectorcraft_text::layout_inputs()` or the `TextObject` changes, and drops entries for unselected nodes
- [tool.rs:TypeTool] - `Tool::key` ignores keys while `self.preedit.is_some()` and clamps `caret` and `anchor` to `text.len()`
- [tool.rs:TypeTool] - `Tool::ime_delete_surrounding` aborts if `self.editing` is `None` or the typing session is stale (`ty.cur != t.runs`), rounds `SurroundingUnit::Bytes` inward to UTF-8 boundaries so scalar characters are not split, and never deletes inside the active selection or pre-edit range
- [tool.rs:TypeTool] - `Tool::ime_preedit` ignores empty clears when `self.preedit.is_none()`, strips control characters, and clears typing + emits `Action::Cancel` if `text` becomes empty at `ty.cur == ty.base`
- [tool.rs:TypeTool] - `Tool::check_option` validates JSON schemas for `"textSelection"`, `"select"`, `"prevTool"`/`"previousTool"`, `"copy"`, and `"missingFontEdit"`, accepts any value for `"commitTyping"`, `"endTyping"`, `"selectAll"`, and `"stopEditing"`, and rejects unknown keys
- [tool.rs:TypeTool] - `Tool::overlays` and `Tool::deactivate` recover from a poisoned `self.frames` mutex via `unwrap_or_else(|e| e.into_inner())` without panicking

## Side Effects
- [missing.rs:unavailable_fonts] - reads process-global font database `FontDb::global()`
- [ports.rs:thread_ports] - mutates `&mut PortMarks` (`marks.seen` overflow cache) and reads `FontDb::global()` on cache misses
- [tool.rs:TypeTool::overlays] - acquires `self.frames` `Mutex` and replaces cached frame-layout entries in place

## Verification
- Run: `cargo test -p vectorcraft-tools`
