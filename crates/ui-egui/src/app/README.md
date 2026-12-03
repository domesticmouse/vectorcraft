# crates/ui-egui/src/app

## Overview
The `crates/ui-egui/src/app` module decomposes `VectorcraftApp` host-integration, automation, and view-management responsibilities across focused submodules:
- **Commands & Tool Selection (`commands.rs`)**: Dispatches and replays engine/UI commands (`run`, `replay`), validates parameters in debug builds, flushes background tool edits, tracks recent fonts, reports replace-font/Pathfinder/trace warnings, and switches tools with eyedropper fallback recovery.
- **Automation Control & Captures (`control.rs`)**: Polls control channels (`run_control`), issues/finishes viewport captures (`issue_captures`), resolves synthetic input waits (`poll_input`), polls background tool edits for `ui.pointer` waits (`answer_pointer_waits`), writes captured PNGs inside automation write roots, and tracks `(uid, revision)` document identity.
- **Files, Fonts, Frame, Input, Links & Preferences (`files.rs`, `fonts.rs`, `frame.rs`, `input.rs`, `links.rs`, `prefs.rs`)**: Reports file-dialog/sheet open state and drains service/page inboxes (`drain_inbox`), watches/rescans installed fonts (`watch_fonts`, `follow_fonts`), converts canvas screen frames and checks viewport visibility (`screen_frame`, `viewport_hidden`), sequences per-pass label-copy/clipboard/native-menu/window-key input (`handle_input`, `window_keys`), guards external URL opening against automation while polling disk link updates (`open_url`, `open_document_url`, `tick_link_updates`), and consumes `prefs_changed` (`take_prefs_changed`).
- **View Synchronization & Cached Queries (`view.rs`)**: Synchronizes `View` instances 1:1 with session documents, tracks Artboard tool selection changes, manages per-window display print-size PPI readings and zoom rescaling, dispatches/eases `ViewCommands`, syncs host Caps Lock state, builds `ViewInfo`, and serves revision-cached selection and content bounds.

## Interface
- [commands.rs:VectorcraftApp::run] `pub fn run(&mut self, id: &str, params: Value) -> Result<Value, String>`
- [commands.rs:VectorcraftApp::replay] `pub fn replay(&mut self, id: &str, params: Value) -> Result<Value, String>`
- [commands.rs:VectorcraftApp::refresh_replace_font_warning] `pub(super) fn refresh_replace_font_warning(&mut self, force: bool)`
- [commands.rs:VectorcraftApp::select_tool] `pub fn select_tool(&mut self, id: &str)`
- [commands.rs:VectorcraftApp::try_select_tool] `pub(crate) fn try_select_tool(&mut self, id: &str) -> Result<(), String>`
- [commands.rs:VectorcraftApp::return_to_tool] `pub(crate) fn return_to_tool(&mut self, id: &str)`
- [commands.rs:VectorcraftApp::status] `pub fn status(&mut self, s: impl Into<String>)`
- [commands.rs:VectorcraftApp::begin_interaction] `pub(crate) fn begin_interaction(&mut self, label: &str) -> Result<(), String>`
- [commands.rs:VectorcraftApp::keep_typing] `pub(crate) fn keep_typing(&mut self) -> Result<(), String>`
- [control.rs:VectorcraftApp::run_control] `pub(crate) fn run_control(&mut self, ctx: &egui::Context)`
- [control.rs:VectorcraftApp::issue_captures] `pub(crate) fn issue_captures(&mut self, ctx: &egui::Context)`
- [control.rs:VectorcraftApp::poll_input] `pub(crate) fn poll_input(&mut self, ctx: &egui::Context)`
- [control.rs:VectorcraftApp::document_identity] `pub(super) fn document_identity(&self) -> Option<DocumentId>`
- [files.rs:VectorcraftApp::file_dialog_open] `pub fn file_dialog_open(&self) -> bool`
- [files.rs:VectorcraftApp::file_sheet_open] `pub fn file_sheet_open(&self) -> bool`
- [files.rs:VectorcraftApp::file_dialog_kind] `pub(crate) fn file_dialog_kind(&self) -> Option<&'static str>`
- [files.rs:VectorcraftApp::drain_inbox] `pub(crate) fn drain_inbox(&mut self)`
- [fonts.rs:MAX_RECENT_FONTS] `pub const MAX_RECENT_FONTS: usize = 15`
- [fonts.rs:VectorcraftApp::recent_fonts] `pub fn recent_fonts(&self) -> &[String]`
- [fonts.rs:VectorcraftApp::watch_fonts] `pub(super) fn watch_fonts(&mut self, ctx: &egui::Context)`
- [fonts.rs:VectorcraftApp::follow_fonts] `pub(super) fn follow_fonts(&mut self)`
- [frame.rs:VectorcraftApp::screen_frame] `pub fn screen_frame(&self) -> Option<vectorcraft_tools::ScreenFrame>`
- [frame.rs:VectorcraftApp::viewport_hidden] `pub(crate) fn viewport_hidden(&self, ctx: &egui::Context) -> bool`
- [input.rs:VectorcraftApp::handle_input] `pub(super) fn handle_input(&mut self, ctx: &egui::Context)`
- [input.rs:VectorcraftApp::window_keys] `pub(super) fn window_keys(&mut self, ctx: &egui::Context)`
- [links.rs:VectorcraftApp::open_url] `pub fn open_url(&mut self, url: &str)`
- [links.rs:VectorcraftApp::open_document_url] `pub(crate) fn open_document_url(&mut self, url: &str) -> Result<(), String>`
- [links.rs:VectorcraftApp::refuse_automation] `pub(crate) fn refuse_automation(&self, id: &str) -> Result<(), String>`
- [links.rs:VectorcraftApp::automation_is_acting] `pub(crate) fn automation_is_acting(&self) -> bool`
- [links.rs:VectorcraftApp::automation_asked] `pub(crate) fn automation_asked(&self) -> bool`
- [links.rs:VectorcraftApp::open_link] `pub fn open_link(&mut self, id: &str)`
- [links.rs:VectorcraftApp::tick_link_updates] `#[cfg(not(target_arch = "wasm32"))] pub(super) fn tick_link_updates(&mut self, ctx: &egui::Context, now: f64)`
- [prefs.rs:VectorcraftApp::take_prefs_changed] `pub fn take_prefs_changed(&mut self) -> bool`
- [view.rs:navigation] `pub(crate) fn navigation(p: &Prefs) -> NavigationOptions`
- [view.rs:zoom_scheme] `pub(crate) fn zoom_scheme(print: Option<f64>, native_ppp: f32) -> ZoomScheme`
- [view.rs:fits_window] `pub(crate) fn fits_window(command: ViewCommands) -> Option<bool>`
- [view.rs:VectorcraftApp::sync_views] `pub fn sync_views(&mut self)`
- [view.rs:VectorcraftApp::artboard_tool_state] `pub(super) fn artboard_tool_state(&self) -> (Option<u64>, u64, Value)`
- [view.rs:VectorcraftApp::follow_artboard_tool] `pub(super) fn follow_artboard_tool(&mut self, before: (Option<u64>, u64, Value))`
- [view.rs:VectorcraftApp::view] `pub fn view(&self) -> Option<&View>`
- [view.rs:VectorcraftApp::outline_view] `pub fn outline_view(&self) -> bool`
- [view.rs:VectorcraftApp::ruler_origin] `pub(crate) fn ruler_origin(&self) -> vectorcraft_geom::Point`
- [view.rs:VectorcraftApp::print_ppi] `pub(crate) fn print_ppi(&self) -> Option<f64>`
- [view.rs:VectorcraftApp::print_ppi_of] `pub(crate) fn print_ppi_of(&self, w: Option<crate::doc_windows::Win>) -> Option<f64>`
- [view.rs:VectorcraftApp::set_screen_ppi] `pub fn set_screen_ppi(&mut self, ppi: Option<f64>) -> bool`
- [view.rs:VectorcraftApp::set_screen_reading] `pub fn set_screen_reading(&mut self, ppi: crate::ScreenPpi) -> bool`
- [view.rs:VectorcraftApp::settle_screen_ppi] `pub(crate) fn settle_screen_ppi(&mut self)`
- [view.rs:VectorcraftApp::settle_window_ppi] `pub(crate) fn settle_window_ppi(&mut self, w: crate::doc_windows::Win, keep: bool)`
- [view.rs:VectorcraftApp::settle_screen_ppi_if_changed] `pub(crate) fn settle_screen_ppi_if_changed(&mut self)`
- [view.rs:VectorcraftApp::view_mut] `pub fn view_mut(&mut self) -> Option<&mut View>`
- [view.rs:VectorcraftApp::canvas_view] `pub fn canvas_view(&self) -> Option<CanvasView>`
- [view.rs:VectorcraftApp::ui_scaling] `pub(crate) fn ui_scaling(&self) -> f32`
- [view.rs:VectorcraftApp::request_view] `pub(crate) fn request_view(&mut self, request: ViewRequest, bounds: Option<vectorcraft_geom::Rect>)`
- [view.rs:VectorcraftApp::ease_view] `pub(crate) fn ease_view(&mut self, before: View)`
- [view.rs:VectorcraftApp::view_now] `pub(crate) fn view_now(&mut self, command: ViewCommands, bounds: Option<vectorcraft_geom::Rect>)`
- [view.rs:VectorcraftApp::before_view_command] `pub(crate) fn before_view_command(&mut self, w: crate::doc_windows::Win, command: ViewCommands)`
- [view.rs:VectorcraftApp::after_view_command] `pub(crate) fn after_view_command(&mut self, w: crate::doc_windows::Win, command: ViewCommands)`
- [view.rs:VectorcraftApp::view_info] `pub fn view_info(&self) -> ViewInfo`
- [view.rs:VectorcraftApp::precise_cursors] `pub(crate) fn precise_cursors(&self) -> bool`
- [view.rs:VectorcraftApp::follow_caps_lock] `pub(crate) fn follow_caps_lock(&mut self, on: bool)`
- [view.rs:VectorcraftApp::selection_box] `pub fn selection_box(&mut self) -> Option<vectorcraft_doc::OrientedBox>`
- [view.rs:VectorcraftApp::selection_bounds] `pub fn selection_bounds(&mut self) -> Option<vectorcraft_geom::Rect>`
- [view.rs:VectorcraftApp::content_bounds] `pub fn content_bounds(&mut self) -> Option<vectorcraft_geom::Rect>`
- [view.rs:VectorcraftApp::content_bounds_of] `pub(crate) fn content_bounds_of(&mut self, index: usize) -> Option<vectorcraft_geom::Rect>`

## Invariants
- [commands.rs:VectorcraftApp::run] Rejects commands with `EngineError::PluginBusy` when `crate::plugin_runs::holds_documents(self)` is `true`, except `"plugin.cancelRuns"` and commands matching `self.session.plugin_calls_end_with(id)`.
- [commands.rs:VectorcraftApp::replay] Restores the outer `session.replaying` flag after executing `run(id, params)`.
- [commands.rs:VectorcraftApp::run_now] Validates parameters via `menus::check_params` when `cfg!(debug_assertions) && !self.session.replaying()`, aborts before engine execution if `panels::actions::before_recorded_command` returns `Err`, and deduplicates `recent_fonts` case-insensitively up to `MAX_RECENT_FONTS` (`15`).
- [commands.rs:VectorcraftApp::wait_for_tool_edit] Flushes any in-flight background tool edit (`finish_tool_edit`) before UI commands or commands matching `waits_for_tool_edit` execute.
- [commands.rs:VectorcraftApp::try_select_tool] Restores the previous eyedropper back-tool via `return_to_tool` on `activate_tool` error while eyedropper is active, and updates `touch_drawing_tool`/`quick_pen_bar`/`group_tool` only after `activate_tool` succeeds.
- [control.rs:write_automation_file] Confines PNG writes via `file_access::confine(roots, ...)` and hides leaked root paths from returned errors via `hiding.hide_error`.
- [control.rs:VectorcraftApp::run_control] Answers expired requests (`instant >= deadline`) with `expired_error()`, defers `ui.pointer`/`ui.tool.select` while `!host.injected_idle()` and all queued requests while `self.session.plugins_loading()`, and executes requests inside `file_access::confine` and `vectorcraft_engine::guard::catch_panic` (resetting `session.set_replaying(false)` on panic).
- [files.rs:VectorcraftApp::drain_inbox] Skips inbox draining while `self.session.plugin_calls_open()` is `true` and recovers poisoned mutexes via `unwrap_or_else(|e| e.into_inner())`.
- [fonts.rs:VectorcraftApp::recent_fonts] Clamps `recent_fonts_count` to `1..=MAX_RECENT_FONTS` (`15`) when slicing `ui.recent_fonts`.
- [input.rs:VectorcraftApp::window_keys] Guards `shortcuts::escape(self, ctx)` behind `!craft::menu::bar::is_open(ctx) && !craft::menu::bar::is_focused(ctx)`.
- [links.rs:VectorcraftApp::open_document_url] Validates document-origin URLs with `browsable_url(url)?` before calling `open_url`.
- [links.rs:VectorcraftApp::refuse_automation] Refuses commands that open external apps when `automation_is_acting()` (`answering_control || WindowHost::of(ctx).injected_pass()`) is `true`.
- [links.rs:VectorcraftApp::tick_link_updates] Polls disk link changes at most once every `2.0` seconds (or on focus gain) and skips starting scans while `self.any_dialog_open()` or `self.session.active().is_none()`.
- [prefs.rs:VectorcraftApp::take_prefs_changed] Consumes `prefs_changed` once via `std::mem::take`.
- [view.rs:VectorcraftApp::sync_views] Synchronizes `self.views` and `self.view_uids` 1:1 with `session.documents()` by `uid`, clamps `view.artboard` to `doc.doc.artboards.len().saturating_sub(1)`, and repairs out-of-range Artboard tool `"selected"` indices when the tool is idle.
- [view.rs:VectorcraftApp::settle_window_ppi] Rescales zoom across `Read` density transitions only when `print_ppi` is `Some`, clamping resulting `v.zoom` to `[0.0313, 640.0]`.
- [view.rs:VectorcraftApp::view_info] Gates `show_bbox` and `corner_widgets` on `self.ui.view.edges`.
- [view.rs:VectorcraftApp::selection_box], [view.rs:VectorcraftApp::selection_bounds], [view.rs:VectorcraftApp::content_bounds_of]: Cache bounds keyed by `(st.uid, st.revision)` (plus `bounds_measure()` for `selection_box`) and evict stale/closed UIDs in `content_bounds_of`.

## Side Effects
- [commands.rs:VectorcraftApp::run_now] Records telemetry in `self.beacon`, mutates `self.run_count`, `ui.recent_fonts`, `ui.status`, `ui.replace_font_warning`, executes session/UI commands, publishes clipboard on copy/cut, syncs views/panels, and may start web worker plugin runs.
- [control.rs:VectorcraftApp::run_control] / [control.rs:VectorcraftApp::issue_captures] / [control.rs:VectorcraftApp::answer_pointer_waits] Dequeue/reply on `self.channel`, toggle `ui.answering_control`, trigger `host.paint_while_hidden()`, write PNG captures via `WriteFn`, poll `session.tool_poll`, and schedule repaints.
- [files.rs:VectorcraftApp::drain_inbox] Drains `services.inbox` and `services.page_inbox`, opens payloads via `io::open_bytes_reporting`, and drains pending place operations.
- [fonts.rs:VectorcraftApp::watch_fonts] / [fonts.rs:VectorcraftApp::follow_fonts] Starts a background native font watcher (`self.font_watch`) setting `self.fonts_changed` and calling `ctx.request_repaint()`, then runs `"text.rescanFonts"` when changed.
- [input.rs:VectorcraftApp::handle_input] / [input.rs:VectorcraftApp::window_keys] Runs deferred label copy/cut, writes clipboard formats, polls native menus, flushes clipboard out, and handles escape/held-tool/macOS settings shortcuts.
- [links.rs:VectorcraftApp::open_url] / [links.rs:VectorcraftApp::tick_link_updates] Sets `self.pending_url`, starts `session.start_link_scan()`, opens `missing_links` dialogs, updates egui temp data, and schedules repaints.
- [view.rs:VectorcraftApp::sync_views] / [view.rs:VectorcraftApp::follow_caps_lock] Prunes `image_trace_panel` and `panels::layers` caches, synchronizes `doc_windows`, runs `"view.capsLock"` on host Caps Lock mismatch, and updates view caches.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
