# crates/plugins/src/objects

## Overview
`crates/plugins/src/objects` implements validated write-back support (`writes.rs`) for `vectorcraft-plugins` object filters whose manifest declares `writes` access on `Type`, `Image`, or `SymbolInstance` inputs. It computes minimal per-object change maps against the input JSON snapshot—rejecting edits to read-only fields or truncated text—and validates transforms, opacity, symbol names, character/paragraph styles, and text runs before mutating `Document` nodes.

## Interface
- [writes.rs:changes] `pub(super) fn changes(o: &Map<String, Value>, given: &Value, kind: InputKind, at: &str, text: &mut usize) -> Result<Option<Map<String, Value>>>` — computes validated write deltas for an output entry of `kind` (`Type`, `Image`, `SymbolInstance`) against `given`, accumulating changed text bytes into `text`.
- [writes.rs:apply] `pub(super) fn apply(doc: &Document, n: &mut Node, changes: &Map<String, Value>, at: &str) -> Result<()>` — applies validated `transform`, `opacity`, `symbolId`, `runs`/`paragraphs`, and `name` changes to `&mut Node`.

## Invariants
- [writes.rs:writable] / [writes.rs:changes] Restricts writable top-level keys per `InputKind` (`Type`: `name`, `transform`, `text`; `Image`: `name`, `transform`, `opacity`; `SymbolInstance`: `name`, `transform`, `symbolId`) and rejects any change to other keys (or `text` keys other than `runs`/`paragraphs`) via `read_only_changed`.
- [writes.rs:text_changes] Rejects text modifications when `given["truncated"] == true`, requires non-empty `runs`, caps `runs`, `paragraphs`, and paragraph counts at `MAX_INPUT_RUNS`, caps per-run text bytes at `MAX_INPUT_TEXT`, and caps cumulative output text bytes at `MAX_INPUT_TEXT_TOTAL`.
- [writes.rs:strict] / [writes.rs:known_keys] / [writes.rs:check_paint_keys] Uses serde field probing (`attr_names`) to reject unknown JSON keys on character styles, paragraph styles, nested style structs (`Dash`, `HyphenationOptions`, `JustificationOptions`, `TabStop`, `ParaList`), run objects (`text`, `style`, `inline`), and paint objects (`solid`, `gradient`, `pattern`).
- [writes.rs:decode_transform] Requires 6 finite coordinates within `±MAX_COORD` and `|determinant| >= MIN_DETERMINANT` (`1e-12`), and `[writes.rs:apply]` refuses transforming an object whose existing `given_transform` is degenerate.
- [writes.rs:apply] Requires `opacity` within `0.0..=1.0`, verifies `symbolId` exists in `doc.symbols`, clears `symbol_overrides` when switching symbols, and validates `name` via `decode_name`.
- [writes.rs:set_text] Forbids `INLINE_CHAR` in non-inline runs, forbids adding/removing/reordering/editing inline graphics, forbids character text edits on threaded stories or ruby text, enforces `CharStyle::check_ranges` and `ParaStyle::check_ranges`, validates non-own run styles (`MAX_FAMILY` = 256 printable non-control characters and `admit_paint` on `fill`/`stroke`), resolves `kinsoku_set` from `doc.kinsoku_sets`, remaps paragraph styles via bounded LCS (`MAX_MATCHED_PAIRS` = `1 << 18`, clearing `list.start` on unmatched copies), and requires `paragraphs.len() == t.paragraph_count()` when `paragraphs` is supplied.

## Side Effects
- [writes.rs:apply] Mutates `n` in place (`n.transform`, `n.kind`, `n.opacity`, `n.name`, `n.extras_mut().symbol_overrides`) and, via `[writes.rs:set_text]`, updates `TextObject::runs`, paragraph styles, and clears `cached_bounds`, `cached_baselines`, and `cached_ink`.

## Verification
- Run: `cargo test -p vectorcraft-plugins`
