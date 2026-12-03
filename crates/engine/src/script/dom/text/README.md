# crates/engine/src/script/dom/text

## Overview
`crates/engine/src/script/dom/text` implements ExtendScript DOM bindings for document text styles (`styles.rs`) and threaded text frames/stories (`threads.rs`) in `vectorcraft-engine`. `styles.rs` exposes `CharacterStyle`, `ParagraphStyle`, `CharacterStyles`, `ParagraphStyles`, and their attribute classes on `Document` and `TextRange` while tracking per-run handle slots and style-staleness trails. `threads.rs` exposes `Story`, `StoryRange`, `StoryCharacters`, `StoryWords`, `StoryParagraphs`, `Stories`, `TextFrame` thread neighbors, and `TextRange.story`, keeping story text-index logs synchronized across edits and document reverts.

## Interface
- [styles.rs:STALE_STYLE] `pub const STALE_STYLE: &str = "Stale style"`
- [styles.rs:MAX_STYLE_NAME] `pub const MAX_STYLE_NAME: usize = 256`
- [styles.rs:MAX_HELD] `pub const MAX_HELD: usize = 4096`
- [styles.rs:StyleState] `pub(super) struct StyleState` holding `slots: RefCell<Vec<Slot>>` and `seen: RefCell<Vec<Seen>>`
- [styles.rs:after_command] `pub(in crate::script) fn after_command(h: &Host)`
- [styles.rs:Mark] `pub(in crate::script) struct Mark` snapshotting `slots` and `seen`
- [styles.rs:mark] `pub(in crate::script) fn mark(h: &Host) -> Mark`
- [styles.rs:put_back] `pub(in crate::script) fn put_back(h: &Host, mark: Mark)`
- [styles.rs:doc_members] `pub(in crate::script) fn doc_members(l: &Link) -> Vec<Described>` exposing `Document.characterStyles` and `Document.paragraphStyles`
- [styles.rs:range_members] `pub(super) fn range_members(l: &Link) -> Vec<Described>` exposing `TextRange.characterStyles` and `TextRange.paragraphStyles`
- [styles.rs:classes] `pub(super) fn classes(l: &Link) -> Vec<HostClass>` registering `CharacterStyle`, `ParagraphStyle`, `CharacterStyles`, `ParagraphStyles`, `CharacterStyleAttributes`, and `ParagraphStyleAttributes`
- [threads.rs:STALE_STORY] `pub const STALE_STORY: &str = "Stale story"`
- [threads.rs:StoryState] `pub(in crate::script) struct StoryState` holding `logs: RefCell<HashMap<(u64, u64), Log>>` and `list: RefCell<Option<StoryList>>`
- [threads.rs:base_frame] `pub(super) fn base_frame(h: &Host, doc: Doc, base: &Data, post: &Data) -> Result<Option<(Item, bool)>, HostError>`
- [threads.rs:check_base_path] `pub(super) fn check_base_path(h: &Host, path: Item) -> Result<(), HostError>`
- [threads.rs:thread_new] `pub(super) fn thread_new(h: &Host, base: Item, id: NodeId, postfix: bool) -> Result<(), HostError>`
- [threads.rs:doc_stories] `pub(in crate::script::dom) fn doc_stories(link: &Link) -> HostMember` exposing `Document.stories`
- [threads.rs:frame_members] `pub(super) fn frame_members(l: &Link) -> Vec<Described>` exposing `TextFrame.nextFrame`, `TextFrame.previousFrame`, and `TextFrame.story`
- [threads.rs:range_member] `pub(super) fn range_member(l: &Link) -> Described` exposing `TextRange.story`
- [threads.rs:classes] `pub(super) fn classes(l: &Link) -> Vec<HostClass>` registering `Story`, `StoryRange`, `StoryCharacters`, `StoryWords`, `StoryParagraphs`, and `Stories`

## Invariants
- [styles.rs:MAX_HELD], [styles.rs:style_ref], and [styles.rs:list_add] A script run can allocate at most `MAX_HELD` (4,096) slots in `StyleState.slots`; exceeding this fails with `HostError::Range`.
- [styles.rs:style_ref] Each live `(uid, reverts, para, name)` style maps to a single shared `Slot` index in `StyleState.slots` for the run.
- [styles.rs:style_name] A style name must be a string `<= MAX_TEXT_BYTES`, non-empty and `<= MAX_STYLE_NAME` (256) chars after trimming, and contain no `char::is_control` characters.
- [styles.rs:after_command], [styles.rs:style_of], and [styles.rs:STALE_STYLE] A style object becomes permanently stale (`live = false`, throwing `STALE_STYLE`) when its document closes, its `reverts` count changes, the style is absent from its document, or its non-Normal name appears in `script_style_trail.gone` or document `uid` in `script_style_trail.reverted`.
- [styles.rs:style_name_set], [styles.rs:style_remove], and [styles.rs:list_remove_all] Normal styles (`NORMAL_CHAR` / `NORMAL_PARA`) cannot be renamed or removed; [styles.rs:style_name_set] and [styles.rs:list_add] enforce style-name uniqueness per document and kind (`para`).
- [styles.rs:put_back] Restoring a `Mark` keeps post-mark slots live only if no older live slot names the same `(uid, para, name)` and the document still exists with matching `reverts` and style.
- [styles.rs:names], [styles.rs:listed], [styles.rs:list_at], and [styles.rs:changed_doc] Document style collections list the Normal style at index 0 followed by other definitions in order; `TextRange` style collections are read-only (rejecting `add` and `removeAll`), deduplicate styles in order of first use, and fall back to the Normal style when empty or missing.
- [styles.rs:style_apply_to] Requires target text in the same document (`target.item.doc.uid == style.doc.uid`) and is a no-op for character styles on an empty selection inside non-empty text (`s == e && index.len() > 0`).
- [styles.rs:redefine], [styles.rs:JUSTIFY], [styles.rs:read_para], and [styles.rs:write_para] `redefine` dispatches `setAttrs` only when `attrs != *old`; paragraph justification maps internal `"Auto"` to `"Justification.LEFT"` on read and translates only the 7 `JUSTIFY` pairs.
- [threads.rs:frames_of] and [threads.rs:threadable] `frames_of` deduplicates `story_of(&st.doc, id)` in order and falls back to `vec![id]` when fewer than 2 frames remain; only non-point text frames (`!matches!(t.kind, TextKind::Point)`) are threadable.
- [threads.rs:set_neighbor] `nextFrame`/`previousFrame` values must be `Data::Null` or a threadable `TextFrame` handle in the same document (`o.doc.uid == item.doc.uid`); assigning the current neighbor or null when unlinked is a no-op.
- [threads.rs:base_frame] and [threads.rs:check_base_path] Non-null/non-undefined `baseFrame` must be a threadable `TextFrame` in the same document whose story frames all satisfy `st.doc.editable()`, `postFix` defaults to `true` when `Undefined`, and `in_compound(h, path)` is rejected.
- [threads.rs:story_of_data] Story handles must contain 4 fields (`run`, `uid`, `high`, `low`) resolving to a live document and a frame with `text_of(st, id).is_some()`, otherwise returning `STALE_STORY`.
- [threads.rs:observe], [threads.rs:resolve], and [threads.rs:record] Cached `StoryState.logs` entries match `Arc::as_ptr(&st.doc)` and `st.reverts`, share another frame's `Index` only when `frames.len() > 1` and `charged_frames` matches, increment `stamp` / reset `floor = stamp` / clear `edits` on revert or text mismatch, reject `StorySpan` with `STALE_RANGE` outside `l.floor <= r.stamp <= l.stamp`, and clamp resolved endpoints via `e.min(index.len())` and `s.min(e)`.
- [threads.rs:heads] Assigns each live threadable frame to at most the first thread in `st.doc.text_threads` listing it, ignores threads with fewer than 2 live threadable frames, and caches `StoryList` only while `uid == st.uid` and `doc.as_ptr() == Arc::as_ptr(&st.doc)`.
- [threads.rs:range_later] and [threads.rs:story_later] Unavailable `StoryRange` and `Story` members validate/resolve the target first and then return `HostError::Error("<Type>.<name> is not available yet")`.

## Side Effects
- [styles.rs:after_command] Drains `h.session.borrow_mut().script_style_trail`, marks invalid/gone/reverted/closed-doc slots in `StyleState.slots` as `live = false`, and updates `StyleState.seen`.
- [styles.rs:put_back], [styles.rs:style_ref], [styles.rs:style_of], and [styles.rs:forget] Mutate `StyleState.slots` and `StyleState.seen`.
- [styles.rs:style_name_set], [styles.rs:style_remove], [styles.rs:style_apply_to], [styles.rs:redefine], [styles.rs:list_add], and [styles.rs:list_remove_all] Execute `charStyle.*` / `paraStyle.*` commands (`rename`, `delete`, `apply`, `setAttrs`, `new`) on the target document and update/forget `StyleState.slots`.
- [threads.rs:set_neighbor], [threads.rs:thread_new], [threads.rs:replace], [threads.rs:write_contents], [threads.rs:span_set_contents], and [threads.rs:span_remove] Mutate document threading and text via `edit_item` (`text.thread.setNeighbor`, `text.thread.add`, `text.editRange` from last affected frame backwards) and update `StoryState.logs` via `record`.
- [threads.rs:observe], [threads.rs:record], and [threads.rs:heads] Mutate `h.dom.text.stories.logs` (`RefCell<HashMap<(u64, u64), Log>>`) and `h.dom.text.stories.list` (`RefCell<Option<StoryList>>`).
- [styles.rs:charged], [styles.rs:listed], [styles.rs:style_apply_to], [threads.rs:charged_frames], [threads.rs:observe], [threads.rs:record], [threads.rs:heads], [threads.rs:stories_index], [threads.rs:range_later], and [threads.rs:story_later] Deduct script execution budget via `h.charge_call`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
