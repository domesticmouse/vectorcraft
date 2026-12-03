# crates/ui-egui/src/chrome

## Overview
`crates/ui-egui/src/chrome` contains the workspace chrome bars and document-navigation widgets for `vectorcraft-ui-egui`, built on `egui`, `craft::ui`, `vectorcraft_engine`, and `vectorcraft_tools`:
- **Control bar (`control_bar.rs`)**: Renders the dockable (`top`, `bottom`, or `float`) context-sensitive Control bar (`BarKind::Options`) with rank-based responsive layout (`rank`), 15 toggleable control groups (`CONTROL_BAR_GROUPS`), anchor controls (`AnchorControls`), isolation/snapping actions, and panel menu handling.
- **Hint bar (`hints.rs`)**: Renders the read-only bottom hint bar (`BarKind::Status`, `HINT_SLOT`), resolving and formatting platform shortcut chords and deduplicated hint strings across 32 mapped tools, `ANIMATED_ZOOM_HINT`, and active 3D dialog overrides.
- **Status bar (`status_bar.rs`)**: Renders the bottom status bar with memoized `ZoomControls` and `Navigation` (zoom field/presets, rotation selector, artboard navigator), configurable `StatusBarShow` info readouts, script Stop button, progress/status message with capped notes tooltip, pointer/FPS readouts, and snapping controls.
- **Document tabs & navigation (`tabs.rs`)**: Implements the docked and floating `DocumentTabs` strips (drag-reordering, tear-off, docking, middle/close-button closing, carry-over switching), document activation/stepping (`show_document`, `step_document`), and the canvas-overlay isolation/pattern-editing breadcrumb bar (`isolation_bar`, `leave_isolation`).

## Interface
- [control_bar.rs:rank] `pub(crate) mod rank` (`SELECT_SIMILAR = 1`, `FIELDS = 2`, `TYPE = 3`, `DETAIL = 4`, `OPACITY = 5`, `GROUP = 6`)
- [control_bar.rs:AnchorControls] `pub enum AnchorControls { None, Convert, All }`
- [control_bar.rs:anchor_controls] `pub fn anchor_controls(app: &VectorcraftApp) -> AnchorControls`
- [control_bar.rs:anchor_buttons] `pub fn anchor_buttons(app: &mut VectorcraftApp, ui: &mut Ui, controls: AnchorControls)`
- [control_bar.rs:snapping_menu_contents] `pub(super) fn snapping_menu_contents(app: &VectorcraftApp, ui: &mut Ui) -> Option<(&'static str, Value)>`
- [control_bar.rs:CONTROL_BAR_EDGES] `pub const CONTROL_BAR_EDGES: [&str; 3] = ["top", "bottom", "float"]`
- [control_bar.rs:control_bar_placement] `pub fn control_bar_placement(ui: &crate::state::UiState) -> &'static str`
- [control_bar.rs:control_bar_place] `pub(crate) fn control_bar_place(ui: &crate::state::UiState) -> OptionsBarPlace`
- [control_bar.rs:set_control_bar_place] `pub(crate) fn set_control_bar_place(ui: &mut crate::state::UiState, place: OptionsBarPlace)`
- [control_bar.rs:CONTROL_BAR_GROUPS] `pub const CONTROL_BAR_GROUPS: [&str; 15]`
- [control_bar.rs:group_on] `pub(crate) fn group_on(app: &VectorcraftApp, group: &str) -> bool`
- [control_bar.rs:read_hidden_groups] `pub fn read_hidden_groups<'de, D: serde::Deserializer<'de>>(d: D) -> Result<std::collections::BTreeSet<String>, D::Error>`
- [control_bar.rs:control_bar] `pub fn control_bar(app: &mut VectorcraftApp, ui: &mut Ui)`
- [hints.rs:HINT_SLOT] `pub const HINT_SLOT: craft::ui::runtime::env::SlotKey = "hints"`
- [hints.rs:hint_strings] `pub fn hint_strings() -> Vec<&'static str>`
- [hints.rs:hint_segments] `pub(super) fn hint_segments(app: &VectorcraftApp, tool: &str) -> Vec<(Cow<'static, str>, bool)>`
- [hints.rs:tool_hint] `pub(crate) fn tool_hint(tool: &str, animated_zoom: bool) -> Option<Vec<(Cow<'static, str>, bool)>>`
- [hints.rs:hint_bar] `pub fn hint_bar(app: &mut VectorcraftApp, ui: &mut Ui)`
- [status_bar.rs:status_bar] `pub fn status_bar(app: &mut VectorcraftApp, ui: &mut Ui)`
- [status_bar.rs:StatusBarShow] `pub enum StatusBarShow { ArtboardName, CurrentTool, DateTime, Undos, ColorProfile }` with `ALL`, `param`, `from_param`, `label`
- [status_bar.rs:deserialize_status_bar_show] `pub fn deserialize_status_bar_show<'de, D>(d: D) -> Result<StatusBarShow, D::Error>`
- [status_bar.rs:set_status_bar_show] `pub fn set_status_bar_show(app: &mut VectorcraftApp, p: &serde_json::Value) -> Result<serde_json::Value, String>`
- [status_bar.rs:info_text] `pub(super) fn info_text(app: &VectorcraftApp, held: &vectorcraft_tools::Mods) -> (String, Option<u64>)`
- [status_bar.rs:color_profile_name] `pub(super) fn color_profile_name(doc: &vectorcraft_doc::Document) -> String`
- [status_bar.rs:date_time_label] `pub(super) fn date_time_label([y, mo, d, h, mi, _]: [i64; 6]) -> String`
- [status_bar.rs:status_message] `pub(crate) fn status_message(app: &VectorcraftApp) -> String`
- [status_bar.rs:listed_notes] `pub(super) fn listed_notes(notes: &[String], most: usize) -> String`
- [status_bar.rs:ANIMATED_ZOOM_HINT] `pub(super) const ANIMATED_ZOOM_HINT: &str = "zoom.animated"`
- [tabs.rs:document_window_title] `pub(crate) fn document_window_title(app: &VectorcraftApp, w: crate::doc_windows::Win) -> Option<String>`
- [tabs.rs:reorder_target] `pub(super) fn reorder_target(app: &VectorcraftApp, from: usize, before: Option<Win>) -> usize`
- [tabs.rs:doc_tabs] `pub fn doc_tabs(app: &mut VectorcraftApp, ui: &mut Ui)`
- [tabs.rs:window_tab] `pub(crate) fn window_tab(app: &VectorcraftApp, ui: &mut Ui, w: Win) -> bool`
- [tabs.rs:show_document] `pub(crate) fn show_document(app: &mut VectorcraftApp, i: usize)`
- [tabs.rs:step_document] `pub fn step_document(app: &mut VectorcraftApp, forward: bool) -> Result<serde_json::Value, String>`
- [tabs.rs:isolation_bar] `pub fn isolation_bar(app: &mut VectorcraftApp, ui: &mut Ui, area: egui::Rect)`

## Invariants
- [control_bar.rs:anchor_controls] Returns `None` without an active session, `All` when `!st.selection.anchors.is_empty()`, and `Convert` only when a selected node is `Path`/`Blend` and `edits_anchors(tool_id)` is `true`.
- [control_bar.rs:corner_radius] / [control_bar.rs:opacity_field] Clamps live-corner radius via `radius.max(0.0)` and opacity via `o.clamp(0.0, 100.0)` (range `0.0..=100.0`).
- [control_bar.rs:isolation_action] Exits pattern-free isolation via `"symbol.exitEditing"` or `"object.exitIsolation"`, or isolates a single selected object passing `select::isolates` without an envelope.
- [control_bar.rs:set_control_bar_place] Persists `place.at` into `control_bar_float_pos` only when all coordinates satisfy `v.is_finite()`.
- [control_bar.rs:read_hidden_groups] Filters deserialized JSON array items to IDs present in `CONTROL_BAR_GROUPS` (ignoring unknown/non-string items).
- [control_bar.rs:members] Suppresses Fill and Stroke whenever an image or Image Trace is selected or `!group_on(app, "fillStroke")`.
- [hints.rs:hint_strings] / [hints.rs:shown_segments] Collects unique non-empty, non-all-digit segments across `catalog::all_tools()` and `ANIMATED_ZOOM_HINT`; formats modifier prefixes via `crate::keymap::chord_text` and translates only the action suffix after `rsplit_once('+')`.
- [status_bar.rs:set_status_bar_show] Rejects unknown `show` strings with `Err`; [status_bar.rs:deserialize_status_bar_show] defaults unknown values to `StatusBarShow::CurrentTool`.
- [status_bar.rs:zoom_presets] Filters presets to `WindowView::ZOOM_RANGE` within `1e-9` tolerance and marks checked within `0.01`.
- [status_bar.rs:date_time_now] Clamps seconds to `0..=59` so next-minute repaint delays stay in `1..=60` seconds.
- [status_bar.rs:listed_notes] Caps rendered note lines at `most.min(MAX_LISTED_NOTES)` (`MAX_LISTED_NOTES = 30`) and only surfaces notes when `ui.status_notes` matches `ui.status` and `notes.len() > 1`.
- [tabs.rs:doc_tabs] Suppresses active tab selection while `app.ui.home.is_some()` and defers press-selection switching until pointer release without drag.
- [tabs.rs:step_document] Returns `Err("no document open")` when `doc_windows::windows(app)` is empty, wrapping index modulo window count.
- [tabs.rs:leave_isolation] Caps iterative `"object.exitIsolation"` exits at `MAX_STEPS` (`64`), stopping on errors, pattern edit, or unchanged state.

## Side Effects
- [control_bar.rs:control_bar] / [control_bar.rs:members] Renders Control bar widgets into `ui`, stores/reads popover open state in `ui.data`, updates `app.ui.open_panel`, sets picked corners, and dispatches commands via `crate::menus::invoke` and `app.run`.
- [hints.rs:hint_bar] Renders `Bar` (`BarKind::Status`) with `"dc-help"` icon and styled `Text` into `ui` without mutating engine state.
- [status_bar.rs:status_bar] Requests timed repaints for `DateTime`, renders status bar widgets, sets `app.session.script_interrupt().set()` on Stop, mutates `app.ui.status_bar_show` via `set_status_bar_show`, reads wall-clock time (`chrono::Local::now` / `web_time::SystemTime::now`), and dispatches view/snapping commands via `app.run` and `crate::menus::invoke`.
- [tabs.rs:doc_tabs] / [tabs.rs:show_document] / [tabs.rs:step_document] / [tabs.rs:isolation_bar] Reads/mutates egui temp memory (`"vectorcraft.tabPressed"`), mutates `app.canvas.carry_target` and `app.ui.home`, switches/closes windows via `doc_windows::{show_window, close_window}`, updates artboard panel selection, and dispatches document/window/isolation/pattern commands via `app.run` and `app.status`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
