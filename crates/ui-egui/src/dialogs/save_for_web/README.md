# crates/ui-egui/src/dialogs/save_for_web

## Overview
Implements the Save for Web colour table model in `color_table.rs` over the engine's JSON `colorTable` value (`serde_json::Value`). It applies `ColorTableEdit` mutations (locking, transparency, web-safe shifting, manual hand shifting, unshifting, sorting, deleting, and restoring) while enforcing palette and shift table constraints, and extracts deduplicated `TableMarks` for the Save for Web dialog UI.

## Interface
- [color_table.rs:apply] `pub(crate) fn apply(table: &mut Value, edit: &ColorTableEdit, colors: &[[u8; 3]], shown: &[[u8; 3]]) -> Result<(), String>`
- [color_table.rs:shift] `pub(crate) fn shift(table: &mut Value, from: [u8; 3], to: [u8; 3]) -> Result<(), String>`
- [color_table.rs:restore] `pub(crate) fn restore(table: &mut Value)`
- [color_table.rs:marks] `pub(crate) fn marks(table: &Value) -> TableMarks`

## Invariants
- [color_table.rs:parse] Colour parsing trims input, rejects 4- or 8-digit hex strings with alpha, and parses RGB via `vectorcraft_color::Color::from_hex`.
- [color_table.rs:hex] Newly written colour entries are formatted as lowercase `#rrggbb`.
- [color_table.rs:same] Colour entries compare equal by parsed `[u8; 3]` RGB value regardless of hex casing or shorthand; non-colour strings fall back to ASCII case-insensitive comparison.
- [color_table.rs:set_table] Any write to `table` converts a non-object `serde_json::Value` into `{}` before setting `table[key]`.
- [color_table.rs:apply] Selected `colors` not present in `shown` are ignored; if none remain (or for `ColorTableEdit::Shift`, if no selected colour is in `shown`), `apply` is a no-op returning `Ok(())`.
- [color_table.rs:apply] `Lock`, `Transparent`, and `WebShift` add missing colours if any picked colour is absent and remove all picked colours if all are already present; `Lock` skips colours with an active hand shift in `shifted`; `WebShift` clears hand shifts via `unshift` when adding colours; `Shift(to)` operates only on the first selected colour present in `shown`.
- [color_table.rs:delete] Refuses deletion with `Err(webexport::KEEP_ONE.into())` without mutating `table` if every colour in `customPalette` (seeded from `shown` when empty) would be either in `deleted` or remaining in `transparent`.
- [color_table.rs:shift] Refuses with `Err(webexport::too_many("shifted"))` without mutating `table` when `from != to` and live entries in `shifted` (excluding the source colour if already live) are at or above `webexport::MAX_TABLE` (`256`).
- [color_table.rs:shift] Drops identity shifts (`to == key`) and `deleted` keys when writing a new shift only if the existing `shifted` map is valid (length `<= webexport::MAX_TABLE`, all keys/values parse as colours, no duplicate `[u8; 3]` keys), otherwise preserving existing entries for engine validation; shifting a colour to itself removes its `shifted` entry, and every `shift` removes `source` from `webShift`.
- [color_table.rs:marks] Returns `TableMarks` containing `locked`, `transparent`, and `shifted` with invalid/non-colour entries skipped and `locked`/`transparent` deduplicated by parsed `[u8; 3]`.

## Side Effects
- [color_table.rs:apply] Mutates the passed `&mut serde_json::Value` (`table`) in-memory across keys `shifted`, `webShift`, `sort`, `locked`, `transparent`, `customPalette`, and `deleted`.
- [color_table.rs:shift] Mutates `&mut Value` (`table`) keys `shifted` and `webShift` in-memory.
- [color_table.rs:restore] Mutates `&mut Value` (`table`) in-memory by setting `deleted` and `customPalette` to `[]`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
