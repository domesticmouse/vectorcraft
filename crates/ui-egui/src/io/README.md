# crates/ui-egui/src/io

## Overview
`crates/ui-egui/src/io` implements the egui frontend's file I/O orchestration across four non-test modules:
- **Open (`open.rs`)**: Handles document, preset, script, template, and library opening by path or bytes; extension-based routing (`OpensAs`); plug-in inspection and approval-gated installation (`install_module_as`); importer size and read-root checks; duplicate-tab activation and deferred activation when switching is blocked; recent-file tracking; revert confirmation; and embedded byte placement.
- **Save (`save.rs`)**: Orchestrates Save, Save As, Save a Copy, Save as Template, and auxiliary file-write workflows across desktop (`Saves`, `SaveFlow`, `FileWatch`, `pump`, native pickers, changed-on-disk prompts, background worker writes/streams, unasked-overwrite and data-loss confirmations, format option dialogs, and status/hover-note reporting) and web (browser downloads and Save As options).
- **Read-Only Save Retry (`read_only_save.rs`)**: Implements the desktop Save As fallback (`Retry`) when `file.save` encounters a read-only location, activating the target document, releasing its `SaveFlow`, and reopening Save As with the original format/options.
- **Export (`export.rs`)**: Handles synchronous and background document/selection/PDF/screen/asset/command-output exports, cancellation/progress hiding, overwrite/loss prompts, browser downloads, and host reveal/open-original dispatch.

## Interface
- [export.rs:EXPORT_CANCELLED] `pub const EXPORT_CANCELLED: &str = "Export cancelled"`
- [export.rs:EXPORT_SELECTION] `pub(crate) const EXPORT_SELECTION: &str = "exportSelection"`
- [export.rs:take_selection] `pub(crate) fn take_selection(params: &Value) -> Result<(bool, Value), String>`
- [export.rs:cancel_exports] `pub fn cancel_exports(app: &mut VectorcraftApp) -> Value`
- [export.rs:hide_exports] `pub fn hide_exports(app: &mut VectorcraftApp) -> Value`
- [export.rs:export] `pub fn export(app: &mut VectorcraftApp, format: Option<&str>, path: Option<String>, params: &Value) -> Result<Value, String>`
- [export.rs:exported_with_notes] `pub(crate) fn exported_with_notes(what: &str, n: usize, first: &str) -> String`
- [export.rs:save_command_output] `pub fn save_command_output(app: &mut VectorcraftApp, id: &str, ext: &str, params: Value, then: impl FnOnce(&mut VectorcraftApp, String) -> Result<Value, String> + 'static) -> Result<Value, String>`
- [export.rs:save_command_output_named] `pub(crate) fn save_command_output_named(app: &mut VectorcraftApp, id: &str, name: &str, params: Value, then: impl FnOnce(&mut VectorcraftApp, String) -> Result<Value, String> + 'static) -> Result<Value, String>`
- [export.rs:selection_path] `pub(crate) fn selection_path(app: &mut VectorcraftApp, then: impl FnOnce(&mut VectorcraftApp, String) -> Result<Value, String> + 'static) -> Result<Value, String>`
- [export.rs:run_to_file] `pub(crate) fn run_to_file(app: &mut VectorcraftApp, id: &str, ext: &str, mut params: Value, then: impl FnOnce(&mut VectorcraftApp, String, Value) -> Result<Value, String> + 'static) -> Result<Value, String>`
- [export.rs:export_pdf] `pub fn export_pdf(app: &mut VectorcraftApp, mut params: Value) -> Result<Value, String>`
- [export.rs:file_url] `pub(crate) fn file_url(path: &str) -> String`
- [export.rs:reveal] `pub fn reveal(app: &mut VectorcraftApp) -> Result<Value, String>`
- [export.rs:reveal_path] `pub(crate) fn reveal_path(app: &mut VectorcraftApp, path: &str) -> Result<(), String>`
- [export.rs:open_in_app] `pub(crate) fn open_in_app(app: &mut VectorcraftApp, path: &str) -> Result<(), String>`
- [export.rs:open_original] `pub(crate) fn open_original(app: &mut VectorcraftApp, path: &str) -> Result<(), String>`
- [export.rs:export_for_screens] `pub fn export_for_screens(app: &mut VectorcraftApp, params: Value) -> Result<Value, String>`
- [export.rs:export_files] `pub(crate) fn export_files(app: &mut VectorcraftApp, id: &str, params: Value) -> Result<Value, String>`
- [open.rs:open_bytes] `pub fn open_bytes(app: &mut VectorcraftApp, name: &str, bytes: &[u8], path: Option<String>) -> Result<Value, String>`
- [open.rs:OpensAs] `pub enum OpensAs { Plugin, ShortcutSet, Script, Presets { import: &'static str, what: &'static str }, Library, SwatchLibrary, StyleLibrary }`
- [open.rs:EXPORT_PRESETS] `pub(crate) const EXPORT_PRESETS: &str = "export presets"`
- [open.rs:import_presets] `pub(crate) fn import_presets(app: &mut VectorcraftApp, import: &str, what: &str, p: Value) -> Result<Value, String>`
- [open.rs:opens_as] `pub fn opens_as(name: &str) -> Option<OpensAs>`
- [open.rs:open_document] `pub fn open_document(app: &mut VectorcraftApp, name: &str, bytes: &[u8], path: Option<String>, p: &Value) -> Result<Value, String>`
- [open.rs:asks_first] `pub(crate) fn asks_first(r: &Value) -> bool`
- [open.rs:opened] `pub(crate) fn opened(app: &mut VectorcraftApp, r: &Value)`
- [open.rs:show_opened] `pub(crate) fn show_opened(app: &mut VectorcraftApp, notice: Option<String>, notes: Vec<String>)`
- [open.rs:open_notes] `pub(crate) fn open_notes(app: &VectorcraftApp, r: &Value) -> Vec<String>`
- [open.rs:opened_with_notes] `pub(crate) fn opened_with_notes(n: usize, first: &str) -> String`
- [open.rs:opened_after_notice] `pub(crate) fn opened_after_notice(notice: &str, n: usize, first: &str) -> String`
- [open.rs:install_plugin] `pub fn install_plugin(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>`
- [open.rs:install_module] `pub fn install_module(app: &mut VectorcraftApp, module: Value) -> Result<Value, String>`
- [open.rs:install_module_as] `pub(crate) fn install_module_as(app: &mut VectorcraftApp, module: Value, automated: bool) -> Result<Value, String>`
- [open.rs:report_installed] `pub(crate) fn report_installed(app: &mut VectorcraftApp, r: &Value)`
- [open.rs:open_dialog] `pub fn open_dialog(app: &mut VectorcraftApp) -> Result<Value, String>`
- [open.rs:open_with] `pub fn open_with(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>`
- [open.rs:open_with_on] `pub(crate) fn open_with_on(app: &mut VectorcraftApp, p: &Value, background: bool) -> Result<Value, String>`
- [open.rs:report_open_error] `pub fn report_open_error(app: &mut VectorcraftApp, name: &str, e: &str)`
- [open.rs:open_bytes_reporting] `pub fn open_bytes_reporting(app: &mut VectorcraftApp, name: &str, bytes: &[u8])`
- [open.rs:open_reporting] `pub fn open_reporting(app: &mut VectorcraftApp, path: &str) -> Result<Value, String>`
- [open.rs:open_path] `pub fn open_path(app: &mut VectorcraftApp, path: &str) -> Result<Value, String>`
- [open.rs:open_path_with] `pub fn open_path_with(app: &mut VectorcraftApp, path: &str, params: &Value) -> Result<Value, String>`
- [open.rs:open_file] `pub(crate) fn open_file(app: &mut VectorcraftApp, path: &str, background: bool) -> Result<Value, String>`
- [open.rs:new_from_template] `pub fn new_from_template(app: &mut VectorcraftApp, path: Option<String>) -> Result<Value, String>`
- [open.rs:MAX_RECENT_FILES] `pub const MAX_RECENT_FILES: usize = 30`
- [open.rs:note_recent] `pub fn note_recent(app: &mut VectorcraftApp, path: &str)`
- [open.rs:recent_files] `pub fn recent_files(app: &VectorcraftApp) -> &[String]`
- [open.rs:ask_revert] `pub fn ask_revert(app: &mut VectorcraftApp) -> Result<Value, String>`
- [open.rs:place_bytes] `pub fn place_bytes(app: &mut VectorcraftApp, name: &str, bytes: &[u8]) -> Result<(), String>`
- [read_only_save.rs:Retry] `pub(super) struct Retry` with `pub(super) fn new` (`#[cfg(not(target_arch = "wasm32"))]`) and `pub(super) fn instead`
- [save.rs:Done] `#[cfg(not(target_arch = "wasm32"))] pub(crate) type Done = Box<dyn FnOnce(&mut VectorcraftApp, Result<Value, String>)>`
- [save.rs:Saves] `pub(crate) struct Saves` with `pub(crate) watch: FileWatch<u64>`, `pub(crate) written_beside: HashMap<u64, Vec<String>>`, `pub(crate) replace_files_ok: Vec<String>`, `pub(crate) fn new(wake: Wake) -> Self`, and `pub(super) fn release(&mut self, uid: u64)` (`not(wasm32)`)
- [save.rs:allow_replacing] `pub(crate) fn allow_replacing(app: &mut VectorcraftApp, files: &[String])`
- [save.rs:pump] `pub(crate) fn pump(app: &mut VectorcraftApp, _ctx: &egui::Context)`
- [save.rs:SAVE_CANCELED] `pub const SAVE_CANCELED: &str = "Save canceled"`
- [save.rs:cancel_saves] `pub fn cancel_saves(app: &mut VectorcraftApp) -> Value`
- [save.rs:hide_saves] `pub fn hide_saves(app: &mut VectorcraftApp) -> Value`
- [save.rs:report_write_error] `pub(crate) fn report_write_error(app: &mut VectorcraftApp, export: bool, path: &str, e: &str)`
- [save.rs:write_reporting] `pub(crate) fn write_reporting(app: &mut VectorcraftApp, path: &str, bytes: &[u8]) -> Result<(), String>`
- [save.rs:write_to] `pub(crate) fn write_to(services: &mut Services, path: &str, bytes: &[u8]) -> Result<(), String>`
- [save.rs:is_web] `pub(crate) fn is_web(app: &VectorcraftApp) -> bool`
- [save.rs:write_named] / [save.rs:write_named_over] / [save.rs:write_named_as] `pub(crate) fn` byte-writing helpers with save-panel fallback
- [save.rs:suggested] `pub(super) fn suggested(app: &VectorcraftApp, ext: &str) -> (String, Option<String>)`
- [save.rs:FILE_TYPES] `pub(crate) const FILE_TYPES: &[(&str, &[&str])]`
- [save.rs:target_path] / [save.rs:export_path] / [save.rs:target_path_keeping] target path resolution helpers
- [save.rs:remember_view] `pub fn remember_view(app: &mut VectorcraftApp)`
- [save.rs:remember_active_artboard] `pub fn remember_active_artboard(app: &mut VectorcraftApp)`
- [save.rs:write_encoded] `pub(super) fn write_encoded(write: Writer, doc: &vectorcraft_doc::Document, path: &str, enc: &fileio::Encoded) -> Result<Vec<String>, String>`
- [save.rs:save_current] / [save.rs:save_current_in] / [save.rs:save] / [save.rs:save_suggesting] document save entry points
- [save.rs:with_path] / [save.rs:replaced_files] / [save.rs:checks_replaced] / [save.rs:ask_to_replace_files] / [save.rs:ask_before_losing] sidecar/loss guard helpers
- [save.rs:ask_format_options] / [save.rs:ask_pdf_options] / [save.rs:save_pdf] format option dialog and PDF save handlers
- [save.rs:view_file] / [save.rs:report_saved] / [save.rs:notes_of] / [save.rs:show_with_notes] / [save.rs:clear_notes_left] / [save.rs:saved_status] post-save viewer and status/notes helpers

## Invariants
- [export.rs:take_selection] Rejects non-boolean, non-null `exportSelection` values; when `true`, strips `exportSelection`, `fileio::ARTBOARD_PARAMS`, `"useArtboards"`, and `"selectedOnly"` from top-level params and any nested `"svg"` object.
- [export.rs:write_export] Checks `ask_before_losing` before writing, promotes `"svg"` to `"svgz"` for `.svgz` targets, checks `cancel::check()` before and after `fileio::encode_all`, returns `{ "replaces": replaced }` without writing when `replaced_files(...)` is non-empty, and disables `viewAfterSaving` and `unused_option_notes` when `app.automation_asked()` is `true`.
- [export.rs:take_output] Requires an object containing valid base64 `"dataBase64"` or `"data"` string (`Err("no data")` otherwise).
- [export.rs:guarded_selection_path] Snapshots `(state.uid, state.reverts, sorted selection.objects)` on dialog open and aborts if the selection changed by the time the path is chosen.
- [export.rs:file_url] Normalizes `\` to `/` and percent-encodes bytes outside ASCII alphanumerics and `/-._~:`.
- [export.rs:export_files] Uses background execution only when `prefs.background_export && services.write_shared.is_some() && !is_web(app) && !folder.is_empty() && id != "assets.export3D"`; synchronous runs call `background::wait_all(app)` first.
- [open.rs:install_module_as] Ignores caller-supplied `grant` and `allowHeavy`, pins `install["hash"]` to `info["hash"]`, gates `needsApproval`, `budget == "heavy"`, and `needsReplace` (preventing automated `replace: true` bypass) through `dialogs::plugin::ask_install`, and escapes/caps manifest strings with `permissions::display_text`.
- [open.rs:check_import_size] On non-`wasm32` targets, rejects files exceeding `vectorcraft_plugins::import::MAX_INPUT_BYTES` when `explicit` is `true` or no built-in format matches the extension or initial 64 KiB header.
- [open.rs:open_file_with] Enforces `file_access::check_read(path)` before and after `finish_plugin_loads()`, deduplicates already-open documents (`same_file`) and `app.opening.pending`, defers activation to `app.opening.activate` when `!opening::may_switch(app)`, and skips `note_recent` while `asks_first(&r)` is `true`.
- [open.rs:note_recent] Deduplicates entries, inserts at index `0`, and truncates `app.ui.recent_files` to `MAX_RECENT_FILES` (`30`); `recent_files` caps the slice by `prefs.recent_files_count as usize`.
- [read_only_save.rs:Retry::instead] Returns `None` if `app.automation_asked() || app.file_dialog_open() || is_web(app)` is `true` or no open document matches `(uid, self.path)`.
- [save.rs:pump] Polls only busy `SaveFlow`s, terminates closed-document flows with `file_asks::closed()`, runs steps inside captured `ScopeHandle` and `automated` state, and is a no-op on `wasm32`.
- [save.rs:write_plan] Serializes saves per document via `background::wait_all(app)` if `app.background.busy_with(uid)`, enables background save only when `prefs.background_save && target.is_some()`, skips `done.complete` on cancellation or pending `replaces`, updates `note_recent` and `written_beside` only when `retargets`, and suppresses UI error dialogs when `app.ui.answering_control` is `true`.
- [save.rs:checks_replaced] Disables sidecar existence checks on web (`is_web(app)`) and drains `app.saves.replace_files_ok` per save (`allow_replacing` deduplicates entries).
- [save.rs:save_current_in] Enters `SaveFlow` with `SaveTarget::InPlace` and `Retry` only on non-`wasm32` when `!automation_asked() && !is_web(app)` and `p["path"]` is absent/null for an unmodified-format non-converted/non-recovered saved document.
- [save.rs:writer_error] Maps string errors to `EngineError::Cancelled` only when `cancel::is_cancelled()` is `true` and the string matches `EngineError::Cancelled` or `cancel::Cancelled`.

## Side Effects
- [export.rs:export] / [export.rs:export_files] / [export.rs:export_pdf] Finish plugin loads and tool edits, apply canvas requests, open confirmation/save dialogs, encode and write files synchronously or via `background::run_with_progress`, trigger web downloads (`services.download`), launch system viewers (`view_file`), reveal/open files (`services.reveal`, `services.open_file`, `original_editor::try_open`, `services.open_in_photocraft`), and update `app.status` / `ui.status_notes`.
- [export.rs:cancel_exports] / [export.rs:hide_exports] Mutate `app.background` export state and `app.status`.
- [open.rs:open_file_with] / [open.rs:open_bytes_with] / [open.rs:install_module_as] Read files via `app.services.read` (and `std::fs::metadata`/`File::open` in `check_import_size`), activate documents (`"document.activate"`), mutate `app.ui.recent_files`, `app.ui.home`, and `app.opening.activate`, start background opens (`opening::start_with`), start web worker plugin checks (`plugin_runs::check_install`), run `"plugin.inspect"`/`"plugin.install"`, open import/mismatch/missing-link/approval dialogs, and update `app.status`.
- [read_only_save.rs:Retry::instead] Activates matching document, sets `app.status`, releases `app.saves` flow on native, and opens Save As picker (`save_suggesting`).
- [save.rs:pump] / [save.rs:start_flow] / [save.rs:write_plan] Mutate `app.saves` (`flows`, `watch`, `done`, `written_beside`, `replace_files_ok`), open `StandardPrompt::changed_on_disk`, file pickers (`file_asks::ask*`), overwrite/loss/format-options dialogs, schedule/execute background saves (`background::run_saving`), write via `services.{write, download, save_stream, save_write, stream_shared}`, commit `done.complete` to `app.session`, launch `view_file`, and update `app.ui.status` / `status_notes`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
