# crates/ui-egui/src/addons/color

## Overview
The `crates/ui-egui/src/addons/color` directory implements the egui dialog interfaces for color add-on commands in VectorCraft. Each module defines command constants, initial dialog fields, UI form layout/validation, and confirmation handlers that translate dialog state into engine command executions (`addon.color.*`).

`legend.rs` provides the "Create Swatch Legend" dialog (`addon.color.swatchLegend`), configuring grid columns, chip size, spacing gap, displayed color model labels, and restricting output to swatches currently selected in the Swatches panel, with live canvas preview support. `nearest.rs` provides the "Find Nearest Swatch" dialog (`addon.color.applyNearestSwatch`), querying `addon.color.nearestSwatch` against a chosen swatch library for the active selection's fills and strokes, displaying up to three closest swatch matches with ΔE values, and applying the nearest swatch on confirmation. `random_fill.rs` provides the "Randomize Fill Colors" dialog (`addon.color.randomFill`), configuring randomization scheme (`color`, `tint`, `gray`), tint swatch, percentage bounds, and deterministic seed with live canvas preview.

## Interface
- [legend.rs:COMMAND] pub const COMMAND: &str = "addon.color.swatchLegend"
- [legend.rs:VALUES] pub const VALUES: [(&str, &str); 5] mapping command value keys ("hex", "rgb", "cmyk", "lab", "gray") to UI labels
- [legend.rs:SPEC] pub(crate) static SPEC: Spec defining the "Create Swatch Legend" parameter dialog
- [legend.rs:params] pub(crate) fn params(fields: &DialogFields) -> Value building command parameters from dialog state
- [legend.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [nearest.rs:COMMAND] pub const COMMAND: &str = "addon.color.applyNearestSwatch"
- [nearest.rs:KIND] pub const KIND: &str = "nearestSwatch"
- [nearest.rs:Fields] pub(crate) struct Fields { pub(crate) library: String, pub(crate) fill: bool, pub(crate) stroke: bool }
- [nearest.rs:NearestDialog] pub(crate) struct NearestDialog { pub(crate) fields: Fields, pub(crate) found: Option<(QueryKey, Result<Value, String>)>, .. } (implements StackDialog)
- [nearest.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [nearest.rs:pump] pub(crate) fn pump(app: &mut VectorcraftApp, _: &egui::Context)
- [random_fill.rs:COMMAND] pub const COMMAND: &str = "addon.color.randomFill"
- [random_fill.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>

## Invariants
- [legend.rs:open] Bounds UI inputs to 1..=50 (default 4) for columns, 8.0..=1000.0 (default 72.0) for size, and 0.0..=1000.0 (default 12.0) for gap.
- [legend.rs:open] Shows the "selectedOnly" checkbox only when `names` (active document color swatches matching `panels::swatches::selected(app)` at open time) is non-empty.
- [legend.rs:params] Omits `"values"` unless at least one `VALUES` flag is true, and omits `"names"` unless `"selectedOnly"` is true and `names` is non-empty.
- [nearest.rs:open] Requires an open window (`app.dialogs().ok_or("no window")?`) and snapshots `selected` (`!st.selection.is_empty()`) when the modal dialog opens.
- [nearest.rs:NearestDialog] Sets `ok_enabled(selected)` in `show` and returns `None` from `confirm` when `!self.selected`, preventing Apply without an initial selection.
- [nearest.rs:body] Renders cached query results in `found` only when `key.2 == fields.library && key.3 == fields.fill && key.4 == fields.stroke`.
- [nearest.rs:pump] Re-queries `FIND` (`"addon.color.nearestSwatch"`, `count: 3`) only when `selected` is true, an active session exists, and `(st.uid, st.revision, fields.library, fields.fill, fields.stroke)` changed since the last query.
- [random_fill.rs:open] Requires an active document (`app.session.active().ok_or("no document")?`); initializes `seed` to `st.revision % SEEDS` (`SEEDS = 1_000_000`) and populates `swatch` options from swatches where `st.doc.global_color(&w.name).is_some()`.
- [random_fill.rs:percent] / [random_fill.rs:rows] Bounds `min` and `max` percentages to 0.0..=100.0 (enabled only when `scheme` is `"tint"` or `"gray"`), enables `swatch` only when `scheme == "tint"`, and bounds `seed` to 0..=999_999.
- [random_fill.rs:refusal] Disables OK (`ok_enabled(false)` with `ok_reason`) when `scheme == "tint"` with an empty/missing `swatch`, or when `scheme != "color"` and `min > max`.
- [random_fill.rs:params] Strips `"swatch"` when `scheme != "tint"` and strips `"min"` and `"max"` when `scheme == "color"`.

## Side Effects
- [legend.rs:open] Reads swatch selection via `crate::panels::swatches::selected(app)` and opens a previewing `ParamDialog` via `crate::addons::dialogs::open(app, &SPEC, ...)` (`.previews(true)`), running `"addon.color.swatchLegend"` on OK.
- [nearest.rs:open] Reads `swatches::library_entries(app)` and opens modal `NearestDialog` on `app.dialogs()`.
- [nearest.rs:NearestDialog::set_json_field] Mutates `self.fields` via `set_serde_field`.
- [nearest.rs:body] Renders egui `FormDialog`, `Select`, `Checkbox`, `Text`, and `List` with `SwatchFace` thumbnails.
- [nearest.rs:pump] On `DialogResult::Ok(fields)`, executes `app.run("addon.color.applyNearestSwatch", params(&fields))` and reports any error via `app.status(e)`; while open, executes `app.session.execute("addon.color.nearestSwatch", &p)` and mutates `NearestDialog::found` on the dialog host.
- [random_fill.rs:open] Opens a previewing `ParamDialog` via `super::super::dialogs::open(app, &SPEC, ...)` (`.previews(true)`), running `"addon.color.randomFill"` on OK.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
