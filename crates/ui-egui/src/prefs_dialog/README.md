# crates/ui-egui/src/prefs_dialog

## Overview
`crates/ui-egui/src/prefs_dialog` implements the Preferences dialog data model, setting help text, runtime synchronization, and Script File Access UI for `vectorcraft-ui-egui`:
- **Help Descriptions (`descriptions.rs`)**: Provides the static English description catalog (`DESCRIPTIONS`) and key lookup helper (`description`) displayed beneath hovered or focused preference controls.
- **Dialog Model (`model.rs`)**: Implements `Live<'a>` (`PreferencesModel` and `PreferencesDraft` for `craft::ui::patterns::preferences`) bridging engine `Prefs` and UI-only settings, cross-setting enablement and platform visibility guards, unit conversions, warning-dialog reset controls, and preference import/export.
- **Runtime Synchronization (`runtime.rs`)**: Handles `UiState::engine_prefs` snapshot/restore migration (`snapshot`, `restore`), canvas background color mapping (`canvas_color`), and per-frame synchronization of UI brightness, renderer thread counts, and touch-screen workspace state (`apply_runtime`).
- **Script File Access (`script_access.rs`)**: Loads, filters, renders, and revokes persisted script filesystem grants (`load`, `inspect`, `show`, `revoke`) in the General preferences page.

## Interface
- [descriptions.rs:DESCRIPTIONS] `pub(crate) const DESCRIPTIONS: &[(&str, &str)]` — static slice of `(preference_key, English_description)` pairs in dialog display order
- [descriptions.rs:description] `pub(crate) fn description(key: &str) -> Option<&'static str>`
- [model.rs:WARNING_DIALOGS] `pub(super) const WARNING_DIALOGS: &[&str]`
- [model.rs:reset_warning_dialogs] `pub(super) fn reset_warning_dialogs(w: &mut PrefsWindow, keys: &[&str])`
- [model.rs:Live] `pub(super) struct Live<'a> { pub(super) app: &'a mut VectorcraftApp, pub(super) w: &'a mut PrefsWindow }` with `pub(super) fn take_answers(&mut self)` and `impl PreferencesModel`, `impl PreferencesDraft`
- [runtime.rs:snapshot] `pub fn snapshot(app: &mut VectorcraftApp)`
- [runtime.rs:restore] `pub fn restore(app: &mut VectorcraftApp)`
- [runtime.rs:Applied] `pub(crate) struct Applied` (`#[derive(Clone, Copy, PartialEq)]`)
- [runtime.rs:canvas_color] `pub(crate) fn canvas_color(key: &str) -> Option<egui::Color32>`
- [runtime.rs:apply_runtime] `pub fn apply_runtime(app: &mut VectorcraftApp, ctx: &egui::Context)`
- [script_access.rs:KEY] `pub(super) const KEY: &str = "scriptAccess"`
- [script_access.rs:ROWS] `pub(super) const ROWS: &str = "__scriptAccess"`
- [script_access.rs:ERROR] `pub(super) const ERROR: &str = "__scriptAccessError"`
- [script_access.rs:Grant] `pub(super) struct Grant`
- [script_access.rs:Access] `pub(super) struct Access`
- [script_access.rs:load] `pub(super) fn load(app: &mut VectorcraftApp) -> Option<Access>`
- [script_access.rs:shown] `pub(super) fn shown(path: &str) -> String`
- [script_access.rs:inspect] `pub(super) fn inspect(access: Option<&Access>, fields: &mut Map<String, Value>)`
- [script_access.rs:show] `pub(super) fn show(app: &mut VectorcraftApp, access: &mut Option<Access>, ui: &mut egui::Ui)`
- [script_access.rs:revoke] `pub(super) fn revoke(app: &mut VectorcraftApp, access: &mut Option<Access>, i: usize)`

## Invariants
- [model.rs:PIXELS_PER_INCH] Uses `72.0` (`f64`) for all `LengthUnits` conversions in `Live::spec_row`.
- [model.rs:intern] Deduplicates interned description/keyword strings in `static POOL: Mutex<BTreeSet<&'static str>>` (recovering poisoned locks) before leaking via `Box::leak`.
- [model.rs:Live::enabled] Enforces cross-setting guards: `numbersWithoutUnitsArePoints` requires `picas_in_use()`, `showToolCards` requires `showToolTips`, `animatedZoom` requires `gpuPerformance`, `fontSamplesOnWhite` requires `fontPreview`, `keyHoldDelay` requires `holdShortcuts`, `systemTitleBar` requires `!app.titlebar_from_env`, `appTitleBar` requires `!app.titlebar_from_env && !systemTitleBar`, `uiAccent` requires `Scheme::Modern`, and `editOriginal` requires `!editOriginalSystemDefaults`.
- [model.rs:Live::visible] Gates platform/capability visibility: `systemTitleBar` (non-wasm32, non-macOS), `appTitleBar` (`APP_TITLE_BAR_SHOWN`), `linuxDisplayServer` (`target_os = "linux"`), `monitorProfileDisplay` and `lowLatencyDrawing` (non-wasm32), `script_access::KEY` (`w.script_access.is_some()`), and `editOriginal` (when both `check_application` and `open_in_application` services exist).
- [model.rs:Live::custom_row] Clamps `uiScaling` slider to `0.75..=2.0` (step `0.05`) and `anchorSize` slider to `1.0..=7.0` (step `1.0`), enables Reset All Warning Dialogs only when `!turned_off.is_empty()`, and hides Import Preferences on web (`crate::io::is_web(self.app)`).
- [model.rs:Live::set] Strips alpha from `PrefValue::Color` (`&color.to_hex()[..7]`).
- [model.rs:Live::apply] Filters changed keys via `w.edited(k)` (preserving externally modified `keyHoldDelay` unless explicitly edited), strips `"__*"` UI-only keys from `"prefs.set"`, orders `__taskBar` updates relative to `sync_touch_workspace`, and clears `w.touched` and `w.reset_units` after commit.
- [runtime.rs:restore] Falls back to `Prefs::default()` on invalid `app.ui.engine_prefs` JSON, preserves `app.ui.brightness` only when `engine_prefs.is_null()`, migrates `legacy_language` only when `interface_language == "auto"` and `code != "en"` is valid, and replaces unrecognized `gpu_preference` values with `Prefs::default().gpu_preference`.
- [runtime.rs:canvas_color] Maps `"white"`, `"lightGray"`, `"mediumGray"`, and `"darkGray"` to fixed `Color32` values and returns `None` for any other key.
- [runtime.rs:apply_runtime] Records initial `Applied { threads }` on first frame without resetting the renderer/worker, resets only when `threads` subsequently changes (mapping negative values to `None`), and invokes `sync_touch_workspace` only when `has_touch_screen()` changes.
- [script_access.rs:shown] Caps displayed path strings at `MAX_SHOWN_PATH` (`1024` chars) via `permissions::display_text`.
- [script_access.rs:load] Returns `None` when `script.grants` returns `v["file"].is_null()`.
- [script_access.rs:rows] Drops entries missing non-empty script or path, sorts by `(script, path)` in a `BTreeMap`, keeps the widest access (`"folder" > "write" > "read"`), and counts versions; `as_listed` exposes full paths only when `file_access::check_read(path).is_ok()`, falling back to the final filename segment otherwise.
- [script_access.rs:revoke] No-ops when `access` is `None` or `i` is out of bounds, clamps post-revoke focus to `i.min(state.rows.len() - 1)`, and preserves existing rows on error.

## Side Effects
- [model.rs:intern] Locks `POOL` and leaks distinct UI strings via `Box::leak`.
- [model.rs:Live::apply] Executes `"prefs.set"` via `self.app.run`, mutates `app.ui.{task_bar, view.smart_guides, view.snap_to_grid}`, calls `workspaces::sync_touch_workspace`, `original_editor::commit`, and `super::snapshot`, sets `app.prefs_changed = true`, and updates `PrefsWindow` draft/source state.
- [model.rs:Live::custom_row] / [model.rs:Live::reset_page] / [model.rs:Live::cancel] May trigger preference export/import file dialogs, warning resets, `original_editor::{reset, cancel}`, and `PrefsWindow` state updates.
- [runtime.rs:snapshot] / [runtime.rs:restore] Serializes `app.session.prefs` to `app.ui.engine_prefs` or restores `shortcut_editor::use_active_set`, `app.ui.legacy_language`, and `app.session.apply_prefs`.
- [runtime.rs:apply_runtime] Mutates `app.ui.brightness`, `app.applied_prefs`, `app.touch_screen`, global `vectorcraft_render::set_default_threads`, `app.canvas.renderer.threads` (clearing `worker`, `worker_started`, and `key`), and triggers `workspaces::sync_touch_workspace`.
- [script_access.rs:load] / [script_access.rs:revoke] Executes `"script.grants"` (inside `file_access::unconfined`) and `"script.grants.revoke"`, checks read access via `file_access::check_read`, updates focus/status (`app.status`), and renders egui list/button widgets.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
