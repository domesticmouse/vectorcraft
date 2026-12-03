# crates/ui-egui/src/menus

## Overview
The `crates/ui-egui/src/menus` module implements VectorCraft's menu subsystem for `vectorcraft-ui-egui`, spanning menu structure, localization, state/shortcut caching, UI command dispatch, and native macOS menu integration:
- **Menu structure & dynamic submenus (`tree.rs`, `submenus.rs`)**: Build the 10-root application menu tree (`VectorCraft`, `File`, `Edit`, `Object`, `Type`, `Select`, `Effect`, `View`, `Window`, `Help`) with platform/role tags (`Listed`, `menu_tree_named`), shared Transform/Arrange builders, cached Font submenus (`font_items`), and partitioned Vector/Raster Effect menus (`effect_menu`).
- **Context menus, entry flattening & macOS native menu (`context.rs`, `entries.rs`, `native.rs`)**: Build selection/artboard/spelling/unlock context menus (`context_items`, `prune`), flatten/filter menu entries for control inspection and Actions insertion (`menu_entries`, `context_entries`, `insertable_items`), and install/poll/sync the native macOS `MenuBar` (`native::{install, run, sync}`).
- **Menu model, labels, slots & state (`model.rs`, `labels.rs`, `slots.rs`, `state.rs`)**: Maintain `Menus` frame-level state-keyed `MenuBar`, `Tracked<MenuBar>`, `Tracked<CommandStates>`, and `AppCatalog` caches (`refresh`, `command_input`, `gate_lets`); resolve dynamic/localized labels and translatable strings (`menu_strings`); look up 1-based recent/saved slots with read-root checks; and evaluate checked/visibility/IME-suppression/enabledness states (`checked`, `shown_state_with`, `why_off`).
- **UI command registry & dispatch (`ui_commands.rs`, `run.rs`, `invoke.rs`)**: Declare `UI_COMMANDS`, validate parameters (`check_params`), execute UI-side commands (`run_ui_command`), and intercept menu invocations for dialog prompts, external links, and background tasks (`invoke`).

## Interface
- [context.rs:context_items] `pub fn context_items(app: &VectorcraftApp) -> Vec<Node>`
- [context.rs:shown_labels] `pub(crate) fn shown_labels(app: &VectorcraftApp, items: &mut [Node])`
- [entries.rs:shown_label] `pub fn shown_label(app: &VectorcraftApp, id: &str, p: &Value, label: &str) -> String`
- [entries.rs:MenuEntry] `pub struct MenuEntry` (`Serialize`: `path`, `label`, `command`, `params`, `enabled`, `shortcut`, `#[serde(skip)] shown_path`)
- [entries.rs:menu_entries] `pub fn menu_entries(app: &VectorcraftApp) -> Vec<MenuEntry>`
- [entries.rs:context_entries] `pub fn context_entries(app: &VectorcraftApp) -> Vec<MenuEntry>`
- [entries.rs:InsertableItem] `pub struct InsertableItem` (`path`, `label`, `command`, `params`)
- [entries.rs:plays_in_app] `pub fn plays_in_app(id: &str) -> bool`
- [entries.rs:insertable] `pub fn insertable(title: &str, label: &str, id: &str, p: &Value) -> bool`
- [entries.rs:insertable_items] `pub fn insertable_items(english_names: bool, listed: &Listed) -> Vec<InsertableItem>`
- [entries.rs:flatten] `pub(super) fn flatten(...)`
- [invoke.rs:click_target] `pub fn click_target(label: &str, id: &str, p: &Value) -> (String, Value)`
- [invoke.rs:open_menu_dialog] `pub(super) fn open_menu_dialog(app: &mut VectorcraftApp, id: &str) -> Option<Result<Value, String>>`
- [invoke.rs:graph_dialog] `pub(crate) fn graph_dialog(app: &mut VectorcraftApp, id: &str) -> Result<Value, String>`
- [invoke.rs:invoke] `pub fn invoke(app: &mut VectorcraftApp, id: &str, p: Value)`
- [labels.rs:dynamic_label] `pub fn dynamic_label(app: &VectorcraftApp, id: &str, label: &str) -> String`
- [labels.rs:shows_a_name] `pub(crate) fn shows_a_name(id: &str, label: &str) -> bool`
- [labels.rs:lists_plugin] `pub(crate) fn lists_plugin(id: &str, params: &Value) -> bool`
- [labels.rs:display_label] `pub fn display_label(app: &VectorcraftApp, id: &str, label: &str) -> String`
- [labels.rs:effect_item_label] `pub(crate) fn effect_item_label(id: &str, p: &Value, lang: crate::i18n::Lang) -> Option<String>`
- [labels.rs:unlock_item_label] `pub(super) fn unlock_item_label(...) -> Option<String>`
- [labels.rs:spelling_item_label] `pub(super) fn spelling_item_label(id: &str, p: &Value) -> Option<String>`
- [labels.rs:item_shortcut] `pub fn item_shortcut(app: &VectorcraftApp, id: &str, p: &Value) -> Option<Chord>`
- [labels.rs:item_shortcut_in] `pub(crate) fn item_shortcut_in(chord: &dyn Fn(&CommandRef) -> Option<Chord>, id: &str, p: &Value) -> Option<Chord>`
- [labels.rs:CONTEXT_LABELS] `pub const CONTEXT_LABELS: &[&str]`
- [labels.rs:DYNAMIC_LABELS] `pub const DYNAMIC_LABELS: &[&str]`
- [labels.rs:holds_plugin_commands] `pub(crate) fn holds_plugin_commands(children: &[Node]) -> bool`
- [labels.rs:menu_strings] `pub fn menu_strings() -> std::collections::BTreeSet<String>`
- [model.rs:APP_NAME] `pub(crate) const APP_NAME: &str`
- [model.rs:MAC_LABELS] `pub(crate) const MAC_LABELS: &[&str]`
- [model.rs:Menus] `pub(crate) struct Menus` (`bar`, `laid: Tracked<MenuBar>`, `states: Tracked<CommandStates>`, `catalog_generation`)
- [model.rs:home_key] / [model.rs:home_showing] / [model.rs:translate_label] / [model.rs:state_key]
- [model.rs:refresh] / [model.rs:last_press] / [model.rs:recording_shortcut] / [model.rs:command_input] / [model.rs:gate_lets] / [model.rs:off_reason] / [model.rs:item_title]
- [native.rs:options] `pub(crate) fn options() -> LayoutOptions<'static>`
- [native.rs:install] `pub fn install(ctx: &egui::Context, app: &mut VectorcraftApp) -> Option<NativeMenu>`
- [native.rs:run] `pub(crate) fn run(app: &mut VectorcraftApp, ctx: &egui::Context)`
- [native.rs:sync] `pub(crate) fn sync(app: &mut VectorcraftApp, ctx: &egui::Context)`
- [run.rs:normalize_panel] `pub(crate) fn normalize_panel(input: &str) -> Option<&str>`
- [run.rs:toolbar_panel] `pub(super) fn toolbar_panel(ui: &UiState, p: &Value) -> Result<String, String>`
- [run.rs:toolbar_double] `pub(super) fn toolbar_double(ui: &UiState, panel: &str) -> bool`
- [run.rs:opt_bool] / [run.rs:opt_number] / [run.rs:opt_index] parameter parsing helpers
- [run.rs:check_params] `pub fn check_params(session: &vectorcraft_engine::Session, id: &str, params: &Value) -> Result<(), String>`
- [run.rs:run_ui_command] `pub fn run_ui_command(app: &mut VectorcraftApp, id: &str, p: &Value) -> Option<Result<Value, String>>`
- [run.rs:TRIM_VIEW_HIDES] `pub(crate) const TRIM_VIEW_HIDES: &str`
- [slots.rs:RECENT_IDS] / [slots.rs:PERSPECTIVE_SLOTS] / [slots.rs:SAVED_SELECTION_IDS] / [slots.rs:SAVED_VIEW_IDS] / [slots.rs:RECENT_FONT_IDS]
- [slots.rs:perspective_grid] / [slots.rs:saved_selection_name] / [slots.rs:recent_slot] / [slots.rs:recent_readable] / [slots.rs:saved_view_slot] / [slots.rs:saved_view] / [slots.rs:saved_selection_slot]
- [state.rs:checked] / [state.rs:hidden_when_disabled] / [state.rs:shown_state] / [state.rs:shown_state_with]
- [state.rs:plugin_revision] / [state.rs:shortcut_of] / [state.rs:command_shortcuts] / [state.rs:waits_for_ime]
- [state.rs:SUBJECT_COMMANDS] / [state.rs:has_subject] / [state.rs:enabled] / [state.rs:why_off] / [state.rs:selected_image]
- [submenus.rs:TYPE_SIZES] / [submenus.rs:PATH_EFFECTS] / [submenus.rs:INSERT_SPECIAL] / [submenus.rs:INSERT_WHITESPACE] / [submenus.rs:INSERT_BREAK]
- [submenus.rs:insert_items] / [submenus.rs:font_items] / [submenus.rs:effect_menu]
- [tree.rs:Listed] `pub struct Listed { pub workspaces: Vec<String>, pub toolbars: Vec<String>, pub svg_filters: Vec<String> }` with `Listed::of`
- [tree.rs:menu_tree] / [tree.rs:menu_tree_named] / [tree.rs:transform_items] / [tree.rs:arrange_items]
- [ui_commands.rs:UI_COMMANDS] `pub const UI_COMMANDS: &[(&str, &str, &str, &str)]`

## Invariants
- [context.rs:context_items] / [context.rs:retain_runnable] Returns empty when no document is active; switches exclusively to `artboard_items` when `tool_id() == "artboard"`; retains `"edit.undo"`, `"edit.redo"`, `"view.guides"`, and `"view.grid"` even when disabled before `tidy` strips empty submenus and dangling separators; verifies spelling range bounds and unlock node lock flags against active `st.uid`.
- [entries.rs:insertable] / [entries.rs:flatten] Excludes `"VectorCraft"`, `"File"`, `"Window"`, `"Help"`, `'…'` items, `MENU_ONLY_COMMANDS`, undo/redo/batch/paste/prefs/action/slot/plugin items from Actions; skips `Node::Submenu` with `role: Some(_)`, unreadable script/proof/recent-file slots (`scripts_menu::readable`, `slots::recent_readable`), and hidden `shown_state` items during flattening.
- [invoke.rs:click_target] / [invoke.rs:invoke] Rewrites `'…'` items with non-empty object params (outside exempted ids) to `"ui.paramDialog"`; guards `invoke` against `waits_for_ime`, disabled `"plugin.dialog"`, and empty `SUBJECT_COMMANDS`; intercepts dialogs only when `p` is null/empty (except `find_replace::NEXT` with `p.len() <= 1` and empty `"find"`), stripping `queried_dialog` read-only keys.
- [labels.rs:display_label] / [labels.rs:menu_strings] Passes user/file/plugin/font/custom-workspace names (`shows_a_name`) through untranslated; `lists_plugin` depends only on `id` and `params["effect"]`; `menu_strings` excludes user-data slots, plugin items, point sizes, degree angles, language self-names, `'—'`, and `Type -> Font` children.
- [model.rs:refresh] / [model.rs:gate_open] / [model.rs:build_catalog] Skips full rebuild when `(key, target)` matches, refreshing shortcuts only if `keymap` differs; blocks commands during `file_dialog_open() || recording_shortcut(app)` and restricts `screen_mode == 3` to `"view.presentation"`; configures `AppCatalog` with `TypingRule::AllWait` and keeps the prior catalog if `AppCatalog::new` errors.
- [native.rs:run] / [native.rs:sync] Gates native clicks with `modal(file_dialog_open())`, `recording_shortcut`, and `text_editing(egui_wants_keyboard_input())`; takes/restores `app.services.native_menu` across `mac_layout(&stated(app), &options)`.
- [run.rs:check_params] / [run.rs:run_ui_command] Maps `"file.save"` -> `"document.save"` and `"file.exportForScreens"` -> `"document.exportForScreens"` and skips `session.check_params` for `UI_COMMANDS`; refuses `view.guides`/`view.grid` under `trim_view` (`TRIM_VIEW_HIDES`), clamps zoom to `[0.0313, 640.0]` and `screenMode` to `0..=3`, and clamps artboard navigation to `0..=(n - 1)`.
- [slots.rs:recent_slot] All 1-based slot lookups use `checked_sub(1)` before indexing; `recent_readable` enforces `vectorcraft_engine::file_access::check_read(path)`.
- [state.rs:checked] / [state.rs:shown_state_with] / [state.rs:why_off] Returns `Some(bool)` for all toggles regardless of document state; omits hidden slots, swapped-out Envelope items, and East Asian items when `show_east_asian_options` is `false`; enforces `waits_for_ime` during composition, `SUBJECT_COMMANDS`, and engine/UI enabledness precedence.
- [submenus.rs:font_items] / [submenus.rs:effect_menu] Caches `font_items` in a `Mutex` keyed by `(generation, english_names, cataloged)` and always sets `"font"` to the canonical English family name; partitions vector vs raster effects disjointly via `PIXEL_EFFECTS`.
- [tree.rs:menu_tree_named] Places `"VectorCraft"` first (`Platforms::MAC`), tags platform-specific roles (`Quit`, `Settings`, `About`, `Language`, `Appearance`), and sorts Window panels/libraries deterministically via `i18n::name_sort_key`.

## Side Effects
- [context.rs:shown_labels] / [context.rs:prune] Mutate `Vec<Node>` labels and structure in place.
- [invoke.rs:invoke] Finishes tool edits and plugin loads (`finish_tool_edit`, `finish_plugin_loads`), opens UI dialogs/panels/URLs, spawns `trace_runs` / `retype_runs` / `retype::find_in_background`, toggles `app.placing.for_user`, runs `app.run`, and sets `app.status`.
- [model.rs:refresh] / [model.rs:rebuild] Mutate `app.menus` (`bar`, `laid`, `states`, `catalog`, `rows`, `key`, `target`, `keymap`, `pressed`), update `app.shortcut_overrides` and panel symbol/glyph caches, and log `AppCatalog` errors to stderr (`eprintln!`).
- [native.rs:install] / [native.rs:run] / [native.rs:sync] Install, gate, poll clicks, and sync the macOS AppKit menu bar (`app.services.native_menu`), refresh `scripts_menu`, dispatch `shortcuts::run_fired`, and log shortcut conflict notices via `log::info!`.
- [run.rs:run_ui_command] Mutates `app.ui` (views, `screen_mode`, bars/docking/panels, brightness, recent lists), `app.session` (prefs, views, tools, commands), and `app.canvas.key`; triggers `deselect_hidden_guides`, `display_profile.request_read`, file open/save/export/print/reveal I/O, clipboard copies, and modal dialogs.
- [state.rs:style_tab_resets] / [submenus.rs:font_items] Borrow dialog host state mutably (`can_reset_tab`) and acquire/update the static `ITEMS` font-menu `Mutex`.
- [tree.rs:menu_tree_named] Mutates the constructed tree in place via `crate::dialogs::plugin::place_commands` while reading runtime plugin, script, preset, workspace, toolbar, and library providers.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
