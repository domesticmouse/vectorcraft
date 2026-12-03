# crates/ui-egui/src/addons/select

## Overview
`crates/ui-egui/src/addons/select` contains the egui menu entries, Links panel rows, dialogs, and command dispatch for two selection add-ons: Select by Link Status (`link_status.rs`, `addon.select.byLinkStatus`) and Edit Points Only (`points_only.rs`, `addon.select.editPointsOnly`).

`link_status.rs` constructs menu items and Links panel rows for per-status selection (`linked`, `embedded`, `missing`, `modified`, supporting Shift-to-add via `with_shift`), throttles background status polling via `Present` and `refresh` to keep command enabled states accurate, and hosts the filterable `LinkStatusDialog` (`open`, `pump`), optionally calling `crate::addons::arrange::zoom` and reporting localized status summaries (`message`). `points_only.rs` exposes the menu item and live-preview parameter dialog for `addon.select.editPointsOnly`.

## Interface
- [link_status.rs:COMMAND] pub const COMMAND: &str = "addon.select.byLinkStatus"
- [link_status.rs:KIND] pub const KIND: &str = "selectByLinkStatus"
- [link_status.rs:STATUSES] pub const STATUSES: [(&str, &str, &str); 4]
- [link_status.rs:menu] pub fn menu() -> Vec<Node>
- [link_status.rs:rows] pub(crate) fn rows() -> Vec<PanelRow>
- [link_status.rs:states] pub(crate) fn states(app: &VectorcraftApp, states: &mut CommandStates)
- [link_status.rs:Present] pub struct Present (with pub has: [bool; 4], derives Clone, Debug, Default)
- [link_status.rs:statuses_in] pub(crate) fn statuses_in(list: &Value) -> [bool; 4]
- [link_status.rs:refresh] pub fn refresh(app: &mut VectorcraftApp, now: f64)
- [link_status.rs:enabled] pub(crate) fn enabled(app: &VectorcraftApp, p: &Value) -> bool
- [link_status.rs:with_shift] pub(crate) fn with_shift(mut p: Value) -> Value
- [link_status.rs:run] pub(crate) fn run(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>
- [link_status.rs:message] pub(crate) fn message(statuses: &[&str], count: u64, reasons: &[&str]) -> String
- [link_status.rs:Fields] pub(crate) struct Fields (with pub(crate) ids, show, search, zoom)
- [link_status.rs:LinkStatusDialog] pub(crate) struct LinkStatusDialog (with pub(crate) fields, rows; implements StackDialog)
- [link_status.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [link_status.rs:shown] pub(crate) fn shown<'a>(rows: &'a [Value], query: &str, show: &str, folder: &Folder) -> Vec<&'a Value>
- [link_status.rs:choose_shown] pub(crate) fn choose_shown(chosen: &mut Vec<u64>, shown: &[u64], on: bool)
- [link_status.rs:params] pub(crate) fn params(fields: &Fields) -> Value
- [link_status.rs:pump] pub(crate) fn pump(app: &mut VectorcraftApp, _: &egui::Context)
- [points_only.rs:COMMAND] pub const COMMAND: &str = "addon.select.editPointsOnly"
- [points_only.rs:menu] pub fn menu() -> Vec<Node>
- [points_only.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>

## Invariants
- [link_status.rs:STATUSES] Status presence arrays (`Present::has` and `statuses_in`) maintain the fixed 4-element `STATUSES` order (`linked`, `embedded`, `missing`, `modified`), mapping `links.list` row status `"ok"` to `"linked"` via `[link_status.rs:command_status]`.
- [link_status.rs:canvas_rows] Filters `links.list` rows to `r["owner"].is_null()` so only layer-tree objects (not symbols, graph designs, patterns, or opacity masks) are treated as selectable.
- [link_status.rs:refresh] Throttles `links.list` polling to `RECHECK` (`2.0` s) when document `(uid, revision)` is unchanged and non-embedded links exist, and to `SETTLE` (`0.5` s) while revision changes on the same document (immediate only when switching documents).
- [link_status.rs:run] Empty or non-object params open `LinkStatusDialog` (`open(app)`) instead of executing `addon.select.byLinkStatus`; `zoom` runs only when `r["zoom"] == true && count > 0`.
- [link_status.rs:open] Requires an active document (`Err("no document")`) and window dialog host (`Err("no window")`); initializes `show` to `"all"`, `search` to `""`, `zoom` to `true`, and `ids` to currently selected layer-tree link ids.
- [link_status.rs:LinkStatusDialog] `show` and `confirm` allow OK/confirmation only when `!fields.ids.is_empty()`; table height is bounded by `LIST_ROWS` (`9` rows).
- [link_status.rs:choose_shown] Bulk selection (`All`/`None`) deduplicates added IDs and only mutates IDs present in `shown`, preserving selection state for rows hidden by search or filter (`[link_status.rs:shown]`).
- [link_status.rs:with_shift] Shift-modifier augmentation inserts `"add": true` only if `p` is a JSON object containing a `"status"` key.
- [points_only.rs:open] Requires an active document (`Err("no document")`) and initializes `segmentEnds` to `false`.

## Side Effects
- [link_status.rs:states] Mutates `CommandStates` with enabled flags and translated titles for each status command and its Shift-added alternate.
- [link_status.rs:refresh] Executes `"links.list"` on `app.session` when due and overwrites `app.ui.link_statuses`.
- [link_status.rs:open] Executes `"links.list"` on `app.session` and opens `LinkStatusDialog` on the dialog host.
- [link_status.rs:run] Opens `LinkStatusDialog` on empty params; otherwise executes `addon.select.byLinkStatus` via `app.session.execute`, optionally calls `crate::addons::arrange::zoom(app)`, and updates the status bar via `app.status`.
- [link_status.rs:body] Mutates `Fields` (`search`, `show`, `ids`, `zoom`) and renders egui widgets.
- [link_status.rs:LinkStatusDialog] `set_json_field` mutates `self.fields` via `set_serde_field`.
- [link_status.rs:pump] Consumes `DialogResult::Ok` for `LinkStatusDialog`, calls `run(app, &params(&fields))`, and reports errors via `app.status`.
- [points_only.rs:open] Opens a preview-enabled `ParamDialog` via `crate::addons::dialogs::open` bound to `SPEC` (`addon.select.editPointsOnly`).

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
