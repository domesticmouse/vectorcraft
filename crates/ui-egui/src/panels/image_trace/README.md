# crates/ui-egui/src/panels/image_trace

## Overview
`crates/ui-egui/src/panels/image_trace` contains `rows.rs`, which implements the shared tracing-settings form rows reused by the Image Trace panel, preset editor, and Tracing Presets dialogs. It renders Mode, Palette, Swatch Library, Color Group, threshold/color-count, and Advanced tracing controls while writing edits directly into a mutable `serde_json::Value` parameter map and returning a `RowsOutput` summary so each host controls when tracing or preset saving executes.

## Interface
- [rows.rs:RowsHost] `pub(crate) enum RowsHost { Panel, Dialog }` — controls whether missing document color groups fall back to All (`Panel`) or keep their preset name (`Dialog`)
- [rows.rs:RowsData] `pub(crate) struct RowsData { pub(crate) libraries: Vec<Entry<String>>, pub(crate) groups: Vec<String> }` with `pub(crate) fn of(app: &VectorcraftApp) -> Self`
- [rows.rs:RowsOutput] `pub(crate) struct RowsOutput { pub(crate) changed: bool, pub(crate) committed: bool, pub(crate) color_opened: bool, pub(crate) sampler_toggled: bool }`
- [rows.rs:Sampler] `pub(crate) struct Sampler { pub(crate) enabled: bool, pub(crate) armed: bool }` — state for the Ignore Color eyedropper toggle button
- [rows.rs:swatch_groups] `pub(super) fn swatch_groups(app: &VectorcraftApp) -> Vec<String>` — lists color group names in the active document
- [rows.rs:known_group] `pub(super) fn known_group<'a>(groups: &[String], params: &'a Value) -> Option<&'a str>` — resolves `params["colorGroup"]` against `groups` case-insensitively
- [rows.rs:settings_group] `pub(crate) fn settings_group<R: Default>(ui: &mut Ui, rows: impl FnMut(&mut Ui) -> R) -> R` — wraps main and advanced rows in a shared `FieldGroup`
- [rows.rs:main_rows] `pub(crate) fn main_rows(ui: &mut Ui, params: &mut Value, data: &RowsData, host: RowsHost) -> RowsOutput` — renders Mode, Palette, Library, Colors, and primary threshold/count slider
- [rows.rs:advanced_rows] `pub(crate) fn advanced_rows(ui: &mut Ui, params: &mut Value, _data: &RowsData, _host: RowsHost, sampler: Option<Sampler>) -> RowsOutput` — renders Paths, Corners, Noise, Method, Create (Fills/Strokes/Stroke), boolean toggles, and Ignore Color controls

## Invariants
- [rows.rs:main_rows] Clears `params["colorGroup"]` to `Value::Null` whenever `mode` changes away from `"color"`, `palette` changes away from `"documentLibrary"`, or `library` changes away from `DOCUMENT_SWATCHES`.
- [rows.rs:main_rows] Shows `Palette` only when `mode == "color"`, shows `Library` only when `palette == "documentLibrary"`, and shows `Colors` (color group selector) only when `library == DOCUMENT_SWATCHES`; in `RowsHost::Panel`, `known_group` resolves `colorGroup` case-insensitively against `data.groups` and falls back to `"All"` when absent.
- [rows.rs:main_rows] [rows.rs:number] Bounds `threshold` to `0.0..=255.0`, `colors` to `2.0..=10.0` for `"logo"` or `2.0..=256.0` otherwise, and `colorDetail` to `0.0..=100.0` for `"fullTone"`/`"automatic"` palettes; stores `threshold`, `colors`, and `noise` as rounded `u64` JSON integers.
- [rows.rs:advanced_rows] Bounds `paths` and `corners` to `0.0..=100.0` and `noise` and `strokeWidth` to `1.0..=100.0`; hides `Method`, `Create` (`Fills`/`Strokes`), and `Stroke` when `mode == "logo"`; keeps at least one of `fills` or `strokes` checked (`!on || other`); enables `strokeWidth` only when `strokes` is true and `gradients` only when `mode` is `"grayscale"` or `"color"`.
- [rows.rs:advanced_rows] Displays the Ignore Color `ColorPopover` and optional `Sampler` toggle button only when `params["ignoreWhite"]` is true, and formats picked colors as lowercase `#rrggbb` hex strings (`hex`).

## Side Effects
- [rows.rs:main_rows] [rows.rs:advanced_rows] [rows.rs:slider_row] Mutate `params: &mut Value` in place and render `egui` / `craft::ui` widgets into `ui: &mut Ui` without directly dispatching engine commands or performing I/O.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
