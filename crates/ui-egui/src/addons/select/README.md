# crates/ui-egui/src/addons/select

## Overview
`crates/ui-egui/src/addons/select` contains `link_status.rs`, which implements the egui UI integration for selecting placed images and documents by link status (`linked`, `embedded`, `missing`, `modified`). It constructs menu items for direct per-status selection (supporting Shift-to-add via `with_shift`), throttles background status checks via `Present` and `refresh` to keep menu item enabled states accurate without checking the filesystem every frame, and provides the `selectByLinkStatus` dialog (`SPEC`, `body`, `confirm`).

All selection execution flows through the `addon.select.byLinkStatus` session command (`COMMAND`) and reads link metadata from `links.list`. After executing selection, `run` optionally triggers `crate::addons::arrange::zoom` when requested by the command result and formats a localized status-bar summary (`message`) detailing selected counts and skipped-object reasons (`hidden`, `locked`, `template`, `isolation`).

## Interface
- [link_status.rs:COMMAND] pub const COMMAND: &str = "addon.select.byLinkStatus"
- [link_status.rs:KIND] pub const KIND: &str = "selectByLinkStatus"
- [link_status.rs:STATUSES] pub const STATUSES: [(&str, &str, &str); 4]
- [link_status.rs:menu] pub fn menu() -> Vec<Item>
- [link_status.rs:Present] pub struct Present (with pub has: [bool; 4], derives Clone, Debug, Default)
- [link_status.rs:statuses_in] pub(crate) fn statuses_in(list: &Value) -> [bool; 4]
- [link_status.rs:refresh] pub fn refresh(app: &mut VectorcraftApp, now: f64)
- [link_status.rs:enabled] pub(crate) fn enabled(app: &VectorcraftApp, p: &Value) -> bool
- [link_status.rs:with_shift] pub(crate) fn with_shift(mut p: Value) -> Value
- [link_status.rs:run] pub(crate) fn run(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>
- [link_status.rs:message] pub(crate) fn message(statuses: &[&str], count: u64, reasons: &[&str]) -> String
- [link_status.rs:fields] pub(crate) fn fields(app: &mut VectorcraftApp) -> Value
- [link_status.rs:SPEC] pub(crate) const SPEC: DialogSpec
- [link_status.rs:chosen] pub(crate) fn chosen(d: &Dialog) -> Vec<u64>
- [link_status.rs:shown] pub(crate) fn shown<'a>(rows: &'a [Value], query: &str, show: &str) -> Vec<&'a Value>
- [link_status.rs:choose_shown] pub(crate) fn choose_shown(chosen: &mut Vec<u64>, shown: &[u64], on: bool)
- [link_status.rs:toggle] pub(crate) fn toggle(chosen: &mut Vec<u64>, id: u64)
- [link_status.rs:params] pub(crate) fn params(d: &Dialog) -> Value

## Invariants
- [link_status.rs:STATUSES] Status presence arrays (`Present::has` and `statuses_in`) maintain the fixed 4-element `STATUSES` order (`linked`, `embedded`, `missing`, `modified`), mapping `links.list` row status `"ok"` to `"linked"` via `[link_status.rs:command_status]`.
- [link_status.rs:canvas_rows] Only `links.list` entries whose `owner` field is JSON `null` are included in status availability checks (`statuses_in`) and dialog row initialization (`fields`).
- [link_status.rs:refresh] Status polling is throttled: it refreshes immediately when the active document `uid` changes, no more often than `SETTLE` (0.5 s) while the document revision changes, and every `RECHECK` (2.0 s) on the same revision only when non-embedded link statuses are present (`[link_status.rs:RECHECK]`, `[link_status.rs:SETTLE]`).
- [link_status.rs:run] Opening the dialog (empty or null params) requires an active document and returns `Err("no document")` otherwise.
- [link_status.rs:SPEC] The dialog enforces `min_width: 420.0`, `max_width: Some(480.0)`, and keeps the `"Select"` confirmation button disabled unless `!chosen(d).is_empty()` (`[link_status.rs:chosen]`).
- [link_status.rs:choose_shown] Bulk selection (`All`/`None`) deduplicates added IDs and only mutates IDs present in `shown`, preserving selection state for rows hidden by search or filter (`[link_status.rs:shown]`).
- [link_status.rs:with_shift] Shift-modifier augmentation inserts `"add": true` only if `p` is a JSON object containing a `"status"` key.

## Side Effects
- [link_status.rs:refresh] Executes `"links.list"` on `app.session` and overwrites `app.ui.link_statuses`.
- [link_status.rs:fields] Executes `"links.list"` on `app.session` to populate initial dialog rows.
- [link_status.rs:run] Mutates `app.ui.dialog` to open the dialog, or executes `addon.select.byLinkStatus` via `app.session.execute`, optionally calls `crate::addons::arrange::zoom(app)`, and updates the status bar via `app.status`.
- [link_status.rs:confirm] Clears `app.ui.dialog` to `None` and invokes `app.run(COMMAND, params(d))`.
- [link_status.rs:body] Mutates `d.fields` (`__search`, `show`, `ids`, `zoom`) and renders egui widgets.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
