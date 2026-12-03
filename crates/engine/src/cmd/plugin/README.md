# crates/engine/src/cmd/plugin

## Overview
`crates/engine/src/cmd/plugin` implements the read-only document context builder (`_context.document`) passed to plug-ins when their manifest requests `ContextSection` metadata. `context.rs` serializes a bounded JSON snapshot of document settings, artboards, layers, and swatches from `DocState` without exposing document art objects, file paths, or link targets.

## Interface
- [context.rs:MAX_CONTEXT_ITEMS] `pub const MAX_CONTEXT_ITEMS: usize = 10_000` — maximum combined count of artboards, layers/sublayers, and swatches allowed in a single document context.
- [context.rs:MAX_CONTEXT_BYTES] `pub const MAX_CONTEXT_BYTES: usize = 4 * 1024 * 1024` — maximum serialized JSON byte budget (4 MiB) across document context rows.
- [context.rs:CONTEXT_FUEL_PER_ITEM] `pub const CONTEXT_FUEL_PER_ITEM: u64 = 1_000` — instruction fuel cost charged per context item against a plug-in run's budget.
- [context.rs:DocumentContext] `pub(super) struct DocumentContext { pub value: Value, pub items: usize }` — serialized `_context.document` JSON value and total item count.
- [context.rs:document_context] `pub(super) fn document_context(st: &DocState, sections: &[ContextSection], c: &str) -> Result<DocumentContext>` — builds the `{revision}` plus requested `ContextSection` JSON payload for command `c` from `st`.

## Invariants
- [context.rs:document_context] Only plain metadata values (names, flags, bounds, colors, units, revision) are emitted; art objects, file paths, and link targets are never included.
- [context.rs:MAX_CONTEXT_ITEMS] & [context.rs:document_context] Rejects requests via `bad(c, ...)` before building rows if total artboard, layer, and swatch counts across `sections` exceed `MAX_CONTEXT_ITEMS` (10,000).
- [context.rs:MAX_CONTEXT_BYTES] & [context.rs:document_context] Accumulates `serde_json::to_vec(&v).len() + 1` per emitted row and returns an error if total serialized size exceeds `MAX_CONTEXT_BYTES` (4 MiB).
- [context.rs:layer_rows] Traverses `d.layers` in bottom-first document order using an explicit heap `Vec` stack so arbitrarily deep sublayer nesting cannot overflow the call stack.
- [context.rs:active_artboard] Resolves the active artboard from `st.active_artboard`, falling back to `d.opened_artboard`, then index `0` when artboards are present, or `None` when empty.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-engine`
