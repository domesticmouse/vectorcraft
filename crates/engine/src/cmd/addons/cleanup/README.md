# crates/engine/src/cmd/addons/cleanup

## Overview
`crates/engine/src/cmd/addons/cleanup` is split into two modules:
- `checks.rs` provides the internal `Kind` catalog (16 document, path, structure, and artboard cleanup checks), `Scope` and `Outcome` types, and bounded in-memory fix routines (`Kind::fix`, `restructure`, `reshape`, `near_points`, `artboards`) that inspect and repair `Document`, `Selection`, and `Scope` within strict object, anchor, and pass caps.
- `text.rs` exports `specs()` to register eight Artwork Cleanup text commands (`addon.cleanup.*`) covering breaking, combining, joining, removing breaks, splitting, aligning in place, resetting transforms, and replacing missing fonts. Each command validates editability, layout/transform tolerances, and object/piece/break/try budgets before mutating `Document`, art texts, and `Selection` inside single-step `Session::edit` transactions.

## Interface
- [checks.rs:Kind] pub(super) enum with 16 variants: EmptyText, StrayPoints, Unpainted, ZeroOpacity, DuplicateObjects, OffArtboard, DuplicateAnchors, TinyHandles, CollinearAnchors, NearPoints, NearlyClosed, FilledOpenPaths, NeedlessClipGroups, NeedlessCompounds, NeedlessGroups, EmptyArtboards
- [checks.rs:Kind::ALL] pub(super) const [Kind; 16]
- [checks.rs:Kind::id] pub(super) fn id(self) -> &'static str
- [checks.rs:Kind::label] pub(super) fn label(self) -> &'static str
- [checks.rs:Kind::parse] pub(super) fn parse(id: &str) -> Option<Kind>
- [checks.rs:Kind::fix] pub(super) fn fix(self, d: &mut Document, sel: &mut Selection, scope: &mut Scope) -> Result<Outcome>
- [checks.rs:Outcome] pub(super) struct { count: usize, ids: Vec<NodeId>, artboards: Vec<usize> }
- [checks.rs:Scope] pub(super) enum { Document, Objects(Vec<NodeId>) }
- [checks.rs:MAX_OBJECTS] pub(super) const usize = 250_000
- [checks.rs:replace_roots] pub(super) fn replace_roots(roots: &[NodeId], found: &[(NodeId, Vec<Node>)]) -> Vec<NodeId>
- [checks.rs:set_path] pub(super) fn set_path(d: &mut Document, id: NodeId, p: PathData)
- [checks.rs:ROOTS_SEEN] #[cfg(test)] pub(super) thread_local! Cell<usize>
- [text.rs:specs] pub fn specs() -> Vec<CommandSpec> registering 8 commands: "addon.cleanup.breakText" (params: by?: "lines"|"paragraphs"|"words"|"glyphs", ids?: [id…]), "addon.cleanup.combineText" (params: ids?: [id…]), "addon.cleanup.joinText" (params: ids?: [id…]), "addon.cleanup.removeBreaks" (params: kind: "line"|"paragraph", ids?: [id…]), "addon.cleanup.splitText" (params: {}, enabled by editing_text), "addon.cleanup.alignInPlace" (params: align: "left"|"center"|"right", ids?: [id…]), "addon.cleanup.resetTextTransform" (params: scale?: bool, ids?: [id…]), and "addon.cleanup.replaceFonts" (params: font?: family)

## Invariants
- [checks.rs:MAX_OBJECTS] caps [checks.rs:visit] at 250_000 objects; [checks.rs:MAX_ANCHORS] caps [checks.rs:near_points] at 1_000_000 anchors; [checks.rs:MAX_PASSES] bounds [checks.rs:restructure] to 64 rounds.
- [checks.rs:objects] and [checks.rs:visit] traverse only visible, unlocked, non-ruler-guide, editable nodes (`d.editable()`) and skip children of generated groups (`is_generated`).
- [checks.rs:Kind::replacement] never removes clipping paths (`!place.clips`) or guides/clipping paths (`!is_guide_or_clip`), restricts `Unpainted`/`ZeroOpacity` to non-compound members (`!place.in_compound`), and restricts `OffArtboard` to `place.top`.
- [checks.rs:reshape] and [checks.rs:near_points] skip guide paths (`guide: false`), and [checks.rs:set_path] clears `*live = None` when replacing path geometry.
- [checks.rs:restructure] replaces only outermost matching nodes per pass (`outermost`) and updates `Scope::Objects` in place via [checks.rs:replace_roots] in a single pass over `roots`.
- [checks.rs:artboards] deletes empty artboards only when `scope` is `Scope::Document`.
- [checks.rs:COLLINEAR] (0.005), [checks.rs:NEAR] (0.01 pt), and [checks.rs:DOUBLED_TYPE] (1.0 pt) define geometric tolerances; [checks.rs:near_points] excludes immediate path neighbors and sorts modified `NodeId`s before applying translations.
- [text.rs:MAX_TEXTS] [text.rs:texts_under] Target text resolution deduplicates `NodeId`s, restricts to `d.editable()` unless explicit `ids` are given (which includes locked/hidden objects except those on locked artboards via `d.locked_artboards()`), and returns `Err` if count > `MAX_TEXTS` (10_000).
- [text.rs:MAX_PIECES] [text.rs:break_text] Piece generation across target objects is bounded by `MAX_PIECES` (20_000), returning `Err` if exceeded or if no eligible items are produced.
- [text.rs:MAX_BREAKS] [text.rs:remove_breaks] Requires at least 1 matching break and fails with `Err` if total cuts exceed `MAX_BREAKS` (200_000).
- [text.rs:MAX_JOIN_TRIES] [text.rs:combine_text] Merge attempts across chains are capped at `MAX_JOIN_TRIES` (200_000), truncating further merges rather than failing if partial merges already succeeded; requires `!made.is_empty()`.
- [text.rs:TOLERANCE] [text.rs:TRACKING] [text.rs:merge] Runs up to 4 tracking-adjustment iterations requiring tracking to stay within `TRACKING` (-1000.0..=10000.0) and every glyph pen x-position to stay within `TOLERANCE` (0.01 pt) of its original relative offset, otherwise returning `Err(k)` to split the chain.
- [text.rs:SAME_LINE] [text.rs:MAX_GAP] [text.rs:MAX_OVERLAP] [text.rs:Piece] [text.rs:combine_text] [text.rs:join_text] Pieces share a line only if turn/shear match within 1e-6 relative tolerance, ancestry (visible, unlocked) state matches (plus `same_look` in `combine_text`), and baseline delta <= `SAME_LINE * min(size)` (0.4 em); `combine_text` splits chains when horizontal gap > `MAX_GAP * prev.size` (10.0 em) or < `-MAX_OVERLAP * prev.size` (-1.0 em); `join_text` requires >= 2 eligible pieces.
- [text.rs:Source] [text.rs:Piece] `Source::of` excludes vertical text, `TextKind::OnPath`, threaded text, and overflowing layouts (`lay.overflow`); `Piece::of` excludes vertical, non-point, blank, break-containing, RTL, multi-line, non-finite position, or `size <= 0.0` text.
- [text.rs:editing_text] [text.rs:split_text] Requires non-null `"editing"` tool option, active `editing_range`, an editable non-threaded horizontal point/area source that fits, and >= 2 non-empty trimmed pieces.
- [text.rs:align_in_place] [text.rs:reset_transform] [text.rs:replace_fonts] Command handlers return `Result<Value>` using checked indexing without panics: `align_in_place` preserves the longest line's `x0` and rejects already-aligned targets; `reset_transform` requires finite non-singular transforms (`sx > 1e-12`, `|det| > 1e-12`) and preserves layout bounds center; `replace_fonts` requires the target font family to resolve via `FontDb::global().stored_family` and at least one `FontMatch::Missing` or `None` run.

## Side Effects
- [checks.rs:Kind::fix], [checks.rs:restructure], [checks.rs:reshape], [checks.rs:set_path], [checks.rs:near_points], and [checks.rs:artboards] mutate `Document` (and `Selection` / `Scope` where passed by `&mut`) in memory.
- [checks.rs:ROOTS_SEEN] is a `#[cfg(test)]` `thread_local!` `Cell<usize>` incremented on each root inspected in [checks.rs:replace_roots].
- [text.rs:THREAD_SCANS] is a `#[cfg(test)]` `thread_local!` `Cell<usize>` incremented in `thread_index` to count document thread scans in tests.
- [text.rs:layout] and [text.rs:replace_fonts] read the process-global `FontDb::global()` singleton for text layout and font resolution.
- [text.rs:replace_with_pieces], [text.rs:combine_text], [text.rs:join_text], [text.rs:remove_breaks], [text.rs:set_texts], and [text.rs:replace_fonts] mutate `Document` nodes, art texts (`edit_art_texts_of`), and `Selection` inside single-step `Session::edit` undo transactions.
- [text.rs:split_text] updates tool state via `Session::set_tool_option("stopEditing", &Value::Bool(true))`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
