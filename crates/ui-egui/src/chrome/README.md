# crates/ui-egui/src/chrome

## Overview
`crates/ui-egui/src/chrome` contains the workspace chrome bars and document-navigation widgets for `vectorcraft-ui-egui`, built on `egui`, `theme::Tokens`, `vectorcraft_engine`, and `vectorcraft_tools`:

- **Control bar (`control_bar.rs`)**: Renders the dockable (`top`, `bottom`, or `float`) context-sensitive Control bar with gripper dragging/docking, toggleable control groups (`CONTROL_BAR_GROUPS`), anchor controls (`AnchorControls`), right-trimming overflow layout (`Fit`, `erase_trailing`), and panel menu handling.
- **Hint bar (`hints.rs`)**: Renders the bottom tool/gizmo hint bar, resolving and formatting shortcut-chord segments and deduplicated hint strings across `vectorcraft_tools::catalog::all_tools()` and `ANIMATED_ZOOM_HINT`.
- **Status bar (`status_bar.rs`)**: Renders the bottom status bar with zoom/rotation selectors, artboard navigation, configurable `StatusBarShow` info readouts, bounded coordinate/diagnostic/message fields, status notes, and script-interrupt handling.
- **Document tabs & navigation (`tabs.rs`)**: Implements the document/view tab strip (overflow scrolling, title elision, drag-reordering, tear-off floating windows, platform close-box placement, middle-click close), document switching/stepping (`show_document`, `step_document`), the isolation/pattern-editing breadcrumb bar (`isolation_bar`), and the virtualized artboard selector popup (`artboard_list`).

## Interface
- [control_bar.rs:AnchorControls] Public enum (`None`, `Convert`, `All`) selecting which anchor controls appear in the Control bar and Properties panel
- [control_bar.rs:anchor_controls] `pub fn anchor_controls(app: &VectorcraftApp) -> AnchorControls`
- [control_bar.rs:anchor_buttons] `pub fn anchor_buttons(app: &mut VectorcraftApp, ui: &mut Ui, controls: AnchorControls)`
- [control_bar.rs:ISOLATION_BUTTON] `pub(super) const ISOLATION_BUTTON: &str = "cb-isolation"`
- [control_bar.rs:Fit] `pub(crate) struct Fit` with `new`, `room`, `room_at_end`, `set_reserve`, and `separator` for right-trimming Control bar groups
- [control_bar.rs:link_reserve] `pub(crate) fn link_reserve(ui: &Ui) -> f32`
- [control_bar.rs:left_out] `pub(crate) fn left_out(ui: &Ui)`
- [control_bar.rs:group_separator] `pub(crate) fn group_separator(ui: &mut Ui)`
- [control_bar.rs:CONTROL_BAR_EDGES] `pub const CONTROL_BAR_EDGES: [&str; 3] = ["top", "bottom", "float"]`
- [control_bar.rs:CONTROL_BAR_FLOAT_AT] `pub const CONTROL_BAR_FLOAT_AT: [f32; 2] = [60.0, 80.0]`
- [control_bar.rs:control_bar_placement] `pub fn control_bar_placement(ui: &crate::state::UiState) -> &'static str`
- [control_bar.rs:CONTROL_BAR_GROUPS] `pub const CONTROL_BAR_GROUPS: [&str; 15]` listing all toggleable Control bar group ids
- [control_bar.rs:group_on] `pub(crate) fn group_on(app: &VectorcraftApp, group: &str) -> bool`
- [control_bar.rs:read_hidden_groups] `pub fn read_hidden_groups<'de, D: serde::Deserializer<'de>>(d: D) -> Result<std::collections::BTreeSet<String>, D::Error>`
- [control_bar.rs:control_bar_moving] `pub fn control_bar_moving(ctx: &egui::Context) -> bool`
- [control_bar.rs:control_bar] `pub fn control_bar(app: &mut VectorcraftApp, ui: &mut Ui)`
- [hints.rs:hint_strings] `pub fn hint_strings() -> Vec<&'static str>`
- [hints.rs:hint_segments] `pub(super) fn hint_segments(tool: &str) -> Vec<(Cow<'static, str>, bool)>`
- [hints.rs:tool_hint] `pub(crate) fn tool_hint(tool: &str, animated_zoom: bool) -> Option<Vec<(Cow<'static, str>, bool)>>`
- [hints.rs:hint_bar] `pub fn hint_bar(app: &mut VectorcraftApp, ui: &mut Ui)`
- [status_bar.rs:status_bar] `pub fn status_bar(app: &mut VectorcraftApp, ui: &mut Ui)`
- [status_bar.rs:StatusBarShow] `pub enum StatusBarShow { ArtboardName, CurrentTool, DateTime, Undos, ColorProfile }` with `ALL`, `param`, `from_param`, `label`
- [status_bar.rs:deserialize_status_bar_show] `pub fn deserialize_status_bar_show<'de, D>(d: D) -> Result<StatusBarShow, D::Error>`
- [status_bar.rs:set_status_bar_show] `pub fn set_status_bar_show(app: &mut VectorcraftApp, p: &serde_json::Value) -> Result<serde_json::Value, String>`
- [status_bar.rs:info_text] `pub(super) fn info_text(app: &VectorcraftApp) -> (String, Option<u64>)`
- [status_bar.rs:color_profile_name] `pub(super) fn color_profile_name(doc: &vectorcraft_doc::Document) -> String`
- [status_bar.rs:date_time_label] `pub(super) fn date_time_label([y, mo, d, h, mi, _]: [i64; 6]) -> String`
- [status_bar.rs:clipped_label] `pub(super) fn clipped_label(ui: &mut Ui, text: impl Into<egui::WidgetText>) -> egui::Response`
- [status_bar.rs:full_text_tooltip] `pub(super) fn full_text_tooltip(response: egui::Response, text: impl Into<egui::WidgetText>) -> egui::Response`
- [status_bar.rs:StatusReadoutWidths] `pub(super) struct StatusReadoutWidths`
- [status_bar.rs:status_readouts] `pub(super) fn status_readouts(app: &VectorcraftApp, ui: &mut Ui, t: &Tokens)`
- [status_bar.rs:status_message] `pub(crate) fn status_message(app: &VectorcraftApp) -> String`
- [status_bar.rs:listed_notes] `pub(super) fn listed_notes(notes: &[String], most: usize) -> String`
- [status_bar.rs:ANIMATED_ZOOM_HINT] `pub(super) const ANIMATED_ZOOM_HINT: &str = "zoom.animated"`
- [tabs.rs:tab_title] `#[cfg(test)] pub(super) fn tab_title(d: &vectorcraft_engine::DocState, zoom: f64, outline: bool, display_print_size: bool) -> String`
- [tabs.rs:document_window_title] `pub(crate) fn document_window_title(app: &VectorcraftApp, w: crate::doc_windows::Win) -> Option<String>`
- [tabs.rs:window_tab] `pub(crate) fn window_tab(app: &VectorcraftApp, ui: &mut Ui, w: crate::doc_windows::Win) -> egui::Response`
- [tabs.rs:tab_groups] `pub(super) fn tab_groups(slots: &[(usize, egui::Rect)]) -> Vec<(usize, egui::Rangef)>`
- [tabs.rs:tab_drop] `pub(super) fn tab_drop(groups: &[(usize, egui::Rangef)], from: usize, x: f32) -> Option<(usize, f32)>`
- [tabs.rs:CLOSE_BEFORE_TITLE] `pub(super) const CLOSE_BEFORE_TITLE: bool = cfg!(target_os = "macos")`
- [tabs.rs:first_tab_shown] `pub(super) fn first_tab_shown(widths: &[f32], active: Option<usize>, room: f32) -> usize`
- [tabs.rs:leading_tab] `pub(super) fn leading_tab(widths: &[f32], first: usize, room: f32, least: f32) -> (usize, Option<f32>)`
- [status_bar.rs:status_bar] / [tabs.rs:artboard_list] `pub(super) fn artboard_list(app: &VectorcraftApp, ui: &mut Ui, cur: usize) -> Option<usize>`
- [tabs.rs:tab_room] `pub(super) fn tab_room(lead: Option<f32>, leading: bool, w: f32, left: f32) -> f32`
- [tabs.rs:shortened_title] `pub(super) fn shortened_title(ctx: &egui::Context, title: &str, font: egui::FontId, color: egui::Color32, max_width: f32) -> (std::sync::Arc<egui::Galley>, bool)`
- [tabs.rs:doc_tabs] `pub fn doc_tabs(app: &mut VectorcraftApp, ui: &mut Ui)`
- [tabs.rs:show_document] `pub(crate) fn show_document(app: &mut VectorcraftApp, i: usize)`
- [tabs.rs:step_document] `pub fn step_document(app: &mut VectorcraftApp, forward: bool) -> Result<serde_json::Value, String>`
- [tabs.rs:isolation_bar] `pub fn isolation_bar(app: &mut VectorcraftApp, ui: &mut Ui, area: egui::Rect)`

## Invariants
- [control_bar.rs:read_hidden_groups] Filters deserialized JSON values to strings present in `CONTROL_BAR_GROUPS`, treating non-arrays or unknown ids as ignored rather than failing deserialization
- [control_bar.rs:release_at] Returns `None` when the pointer position `at` is outside `window` or non-finite; forces edge docking when `room.height() < 2.0 * DOCK_ZONE + HEIGHT` (`24.0 * 2.0 + 34.0`), and otherwise docks within `DOCK_ZONE` of top/bottom or clamps floating coordinates inside `room` via `float_rect`
- [control_bar.rs:float_width] Bounds floating Control bar width to `FLOAT_WIDTH` (`800.0`), capped by `room.width()` and floored at `2.0 * MARGIN + MENU_BUTTON + 6.0` (`42.0`)
- [control_bar.rs:corner_radius] Clamps live-corner radius with `radius.max(0.0)` before running `object.setLiveShape`
- [control_bar.rs:opacity_and_style] Clamps opacity input with `o.clamp(0.0, 100.0)` before running `transparency.set`
- [control_bar.rs:Fit::fits] Monotonically latches `self.full` to `true` once `ui.available_width() < width + self.reserve` so trailing controls in the group are omitted from the right and recorded via `left_out(ui)` for the current `cumulative_pass_nr()`
- [control_bar.rs:erase_trailing] Replaces painted shapes of a `Boundary` on the same `cumulative_pass_nr()` with `egui::Shape::Noop` if no widget was emitted after it (`b.after == ui.next_auto_id()`) or `b.at_end` is true
- [control_bar.rs:contents] Reserves `MENU_BUTTON` (`16.0`) at the right end of the Control bar; when docked, omits `panel_menu` if controls overflow past `menu.left()`, whereas when `floating`, clips controls to `room` and always renders `panel_menu`
- [control_bar.rs:gripper] Cancels an active gripper drag on `Escape` or window focus loss (`!i.focused`) and clears temporary drag state on stop or cancellation
- [hints.rs:shown_segments] For chord segments containing `+`, translates only the action suffix after the last `+` while formatting modifiers through `menus::shown_shortcut`
- [hints.rs:hint_strings] Deduplicates non-empty, non-all-digit hint fragments across `vectorcraft_tools::catalog::all_tools()` and `ANIMATED_ZOOM_HINT`
- [status_bar.rs:MESSAGE_MIN] Info field width is clamped to `(ui.available_width() - MESSAGE_MIN - item_spacing.x).max(0.0)` so the status message retains at least `MESSAGE_MIN` (180.0 pt); empty info displays `"–"` to stay clickable.
- [status_bar.rs:set_status_bar_show] Rejects unknown `show` values with `Err`; [status_bar.rs:deserialize_status_bar_show] defaults unknown values to `StatusBarShow::CurrentTool`.
- [status_bar.rs:status_readout_widths] Caches a single `StatusReadoutWidths` entry per UI keyed by `(lang, unit, pixels_per_point)` measured outside the `ui.data` lock, with `axis_width >= 100.0`.
- [status_bar.rs:status_readouts] Shows coordinates only when `area.width() >= MESSAGE_MIN + coord_width + gap` and diagnostics only when `area.width() >= MESSAGE_MIN + coord_width + perf_width + 2.0 * gap`, reserving 18 pt on the left for the spinner slot even when idle.
- [status_bar.rs:MAX_LISTED_NOTES] Caps listed status notes at 30 (`listed_notes`), and [status_bar.rs:status_notes] only surfaces notes when `notes.len() > 1` and the stored status matches `ui.status`.
- [status_bar.rs:status_field_with_notes] Skips rendering when `rect.width() <= 0.0 || rect.height() <= 0.0` and clips painting to `ui.clip_rect().intersect(rect)`.
- [tabs.rs:first_tab_shown] Increments `first` while `widths[first..=active].sum() > room` so the active tab always fits within `room`.
- [tabs.rs:tab_close_box] Returns `None` without drawing or creating a hit target when tab width `w < CLOSE_ROOM` (25.0 pt).
- [tabs.rs:shortened_title] Floors `max_width.max(0.0)` before egui single-line wrapping with `'…'` and returns whether `galley.size().x <= max_width`.
- [tabs.rs:doc_tabs] Omits non-active tabs when remaining width `left < TAB_PADDING + MIN_TITLE` (90.0 pt), and suppresses tab reordering while carrying artwork or when torn off the strip.
- [tabs.rs:tab_drop] Returns `None` when dropping leaves document `from` unchanged or no other tab group exists.
- [tabs.rs:step_document] Returns `Err("no document open")` when `doc_windows::windows(app)` is empty, otherwise wraps index modulo total window count.
- [tabs.rs:leave_isolation] Exits isolation levels in at most `MAX_STEPS` (64) iterations, stopping when `isolation` is `None`, `pattern_edit` is active, `app.run` errors, or state does not change.
- [tabs.rs:artboard_list] Uses `ScrollArea::show_rows` (virtualized rows of 24.0 pt height, min list width 220.0 pt) and scrolls to center `cur` only when the popup opens (`last + 1 < pass || last == 0`).

## Side Effects
- [status_bar.rs:status_bar] Schedules `ui.ctx().request_repaint_after` when `StatusBarShow::DateTime` is active, sets `widgets::set_menu_floor`, dispatches `view.setZoom`, `view.fitArtboard`, `view.fitAll`, `view.rotate`, `view.goToArtboard`, and `view.statusBarShow` via `app.run`, and sets status errors via `app.status`.
- [status_bar.rs:set_status_bar_show] Mutates `app.ui.status_bar_show`.
- [status_bar.rs:date_time_now] Reads system wall-clock time via `chrono::Local::now()` (native) or `web_time::SystemTime::now()` (wasm32).
- [status_bar.rs:status_readout_widths] / [status_bar.rs:status_readouts] Stores `StatusReadoutWidths` and last `hover_doc` `Point` in egui temp data; clicking Stop triggers `app.session.script_interrupt().set()`.
- [tabs.rs:doc_tabs] Updates `app.canvas.windows.strip`, sets `CursorIcon::Grabbing` during tab drag, delegates artwork tab hover/finish to `crate::document_drag`, closes/activates windows via `crate::doc_windows::{close_window, show_window}`, and runs `window.arrange.floatInWindow` or `document.move` via `app.run` (reporting errors via `app.status`).
- [tabs.rs:show_document] Clears `app.ui.home = None`, switches the active document via `app.session.set_active`, and synchronizes artboard selection via `crate::panels::artboards::select` when the active tool is `"artboard"`.
- [tabs.rs:step_document] Switches the active window via `crate::doc_windows::show_window`.
- [tabs.rs:isolation_bar] / [tabs.rs:leave_isolation] Dispatches `object.exitIsolation`, `object.isolate`, `object.pattern.cancel`, `object.pattern.done`, and `object.pattern.saveCopy` via `app.run`.
- [tabs.rs:artboard_list] Reads/writes `cumulative_pass_nr()` in egui temp data under `"artboard-list"`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
