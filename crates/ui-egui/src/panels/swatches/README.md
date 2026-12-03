# crates/ui-egui/src/panels/swatches

## Overview
`crates/ui-egui/src/panels/swatches` implements the actions, drag-and-drop, and library integration subsystems for the egui Swatches panel in `vectorcraft-ui-egui`. `actions.rs` builds the panel menu rows/states (`menu_rows`, `menu_states`) and executes swatch/group actions (`run`, `new_swatch`, `delete`, `duplicate`, `edit_group`) via `VectorcraftApp::run` commands or document-scoped confirmation dialogs.

Drag-and-drop and library management are isolated in `dnd.rs` and `libraries.rs`. `dnd.rs` validates cross-panel drags (`accepts`), tracks dragged swatch rows across undo/redo history (`DragStart`, `HeldRows`, `follow`, `follow_drag`), and translates tile, reorder, and footer drops (`on_dropped`, `on_reorder`, `on_footer_drop`, `apply_drop`) into swatch or pattern commands. `libraries.rs` implements `LibraryKind` via `SwatchLibraries` with cached pattern source documents (`PatternSources`), provides color-library filtering and key resolution (`colour_libraries`, `library_entries`, `limit_key`, `limit_name`), and wires `Window -> Swatch Libraries` menu nodes and file-picker commands (`open_library`, `load_library`, `other_library`).

## Interface
- [actions.rs:deletable] `pub(super) fn deletable(app: &VectorcraftApp, sel: &[String]) -> Vec<String>`
- [actions.rs:editable] `pub(super) fn editable(app: &VectorcraftApp, sel: &[String]) -> Option<String>`
- [actions.rs:mergeable] `pub(super) fn mergeable(app: &VectorcraftApp, sel: &[String]) -> Vec<String>`
- [actions.rs:selected_group] `pub(super) fn selected_group(app: &VectorcraftApp, sel: &[String]) -> Option<String>`
- [actions.rs:sole_group] `pub(super) fn sole_group(app: &VectorcraftApp, sel: &[String]) -> Option<String>`
- [actions.rs:edit_group] `pub(super) fn edit_group(app: &mut VectorcraftApp, group: &str)` — opens recolor dialog for a color group
- [actions.rs:delete] `pub(super) fn delete(app: &mut VectorcraftApp, names: Vec<String>, now: bool)` — swatch/group deletion with optional confirmation
- [actions.rs:duplicate] `pub(super) fn duplicate(app: &mut VectorcraftApp, names: &[String])`
- [actions.rs:new_swatch] `pub(super) fn new_swatch(app: &mut VectorcraftApp, sel: &[String], m: Mods)` — new swatch dialog or immediate creation
- [actions.rs:menu_rows] `pub(crate) fn menu_rows(app: &VectorcraftApp) -> Vec<PanelRow>` — Swatches panel menu row definitions
- [actions.rs:menu_states] `pub(crate) fn menu_states(app: &VectorcraftApp, states: &mut CommandStates)` — Swatches panel menu command enablement/checked states
- [actions.rs:run] `pub(crate) fn run(app: &mut VectorcraftApp, row: &str, params: &Value) -> Option<Result<Value, String>>` — `ui.swatches.*` menu command dispatcher
- [dnd.rs:accepts] `pub(super) fn accepts(drag: &PanelDrag, document: u64, reverts: u64) -> bool`
- [dnd.rs:Drop] `pub(super) enum Drop { Move { .. }, New { .. }, Pattern { .. } }`
- [dnd.rs:drag_of] `pub(super) fn drag_of(start: &DragStart, key: &SwatchKey, names: Vec<String>) -> PanelDrag`
- [dnd.rs:DragStart] `pub(super) struct DragStart` with `pub(super) fn of(st: &DocState) -> Self` and `pub(super) fn version(&self, revision: u64) -> u64`
- [dnd.rs:HeldRows] `pub(crate) struct HeldRows`
- [dnd.rs:follow] `pub(super) fn follow(app: &mut VectorcraftApp, r: &SwatchRows) -> Vec<String>`
- [dnd.rs:follow_drag] `pub(super) fn follow_drag(app: &mut VectorcraftApp)`
- [dnd.rs:on_dropped] `pub(super) fn on_dropped(app: &mut VectorcraftApp, shown: &[SwatchKey], at: &DropAt<SwatchKey>, drag: &PanelDrag, mods: Mods)`
- [dnd.rs:on_reorder] `pub(super) fn on_reorder(app: &mut VectorcraftApp, shown: &[SwatchKey], mv: &ReorderMove<SwatchKey>)`
- [dnd.rs:FooterTarget] `pub(super) enum FooterTarget { New, Delete }`
- [dnd.rs:on_footer_drop] `pub(super) fn on_footer_drop(app: &mut VectorcraftApp, target: FooterTarget, drag: &PanelDrag)`
- [dnd.rs:group_of] `pub(super) fn group_of(d: &Document, name: &str) -> Option<String>`
- [dnd.rs:apply_drop] `pub(super) fn apply_drop(app: &mut VectorcraftApp, drop: Drop)`
- [libraries.rs:colour_libraries] `pub(crate) fn colour_libraries(app: &VectorcraftApp) -> Vec<LibraryRef>`
- [libraries.rs:library_entries] `pub(crate) fn library_entries(app: &VectorcraftApp) -> Vec<Entry<String>>`
- [libraries.rs:DOCUMENT_SWATCHES] `pub(crate) const DOCUMENT_SWATCHES: &str = "Document Swatches"`
- [libraries.rs:limit_name] `pub(crate) fn limit_name(app: &VectorcraftApp, key: &str) -> Option<String>`
- [libraries.rs:limit_key] `pub(crate) fn limit_key(app: &VectorcraftApp, l: &str) -> Result<String, String>`
- [libraries.rs:SwatchLibraries] `pub(crate) struct SwatchLibraries` (implements `LibraryKind` with `KIND = "swatches"`, `OPEN = "window.swatchLibrary"`, `LIST = "swatch.library.list"`, `LOAD = "swatch.library.load"`, `MENU = "Swatch Libraries Menu"`, `ADD = "Add to Swatches"`)
- [libraries.rs:PatternSources] `pub(crate) struct PatternSources(HashMap<String, Arc<Document>>)` (implements `MemoProps`)
- [libraries.rs:open_library] `pub(crate) fn open_library(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>`
- [libraries.rs:load_library] `pub(crate) fn load_library(app: &mut VectorcraftApp, params: Value) -> Result<Value, String>`
- [libraries.rs:other_library] `pub(crate) fn other_library(app: &mut VectorcraftApp, path: Option<String>) -> Result<Value, String>`
- [libraries.rs:USER_SLOT] `pub(crate) const USER_SLOT: &str = "window.userSwatchLibrary"`
- [libraries.rs:user_library] `pub(crate) fn user_library(app: &VectorcraftApp, id: &str) -> Option<swatchlib::LibraryInfo>`
- [libraries.rs:window_menu] `pub(crate) fn window_menu() -> Vec<Node>`

## Invariants
- [actions.rs:deletable] Excludes reserved swatches (`!w.is_reserved()`) and names absent from the active document's swatches and swatch groups.
- [actions.rs:editable] Returns `Some` only when `sel` contains exactly one name matching a non-reserved swatch (`!w.is_reserved()`) in the active document.
- [actions.rs:mergeable] Includes only swatches with `w.paint.color().is_some()` in selection order; [actions.rs:menu_states] enables Merge Swatches only when `mergeable(app, &sel).len() > 1`.
- [actions.rs:sole_group] Returns `Some` only when `sel` has length 1 and names a color group in `d.swatch_groups`.
- [actions.rs:new_swatch] Attaches a target color group only when `active_paint(app).color().is_some()`, setting `spot = m.cmd && !m.shift` and `global = m.cmd && m.shift`.
- [actions.rs:menu_states] Gates duplicate/options on `editable(app, &sel).is_some()`, delete on `!deletable(app, &sel).is_empty()`, editGroup/ungroup on `selected_group(app, &sel).is_some()`, groupOptions on `sole_group(app, &sel).is_some()`, addSelectedColors on `!st.selection.objects.is_empty()`, and spotColors on an active session.
- [actions.rs:run] Handles only rows prefixed with `"ui.swatches."`, returning `None` for other prefixes or unrecognized row names.
- [dnd.rs:accepts] Accepts row drags (`PanelDrag::Paint { rows: Some(rows), .. }`) only when `(rows.document, rows.reverts) == (document, reverts)`, accepts non-row `Paint` drags unconditionally, and requires `drag.artwork_for(document, reverts).is_some()` for non-Paint drags.
- [dnd.rs:checked] [dnd.rs:follow] Retains a `HeldRow` across undo/redo history only if it stayed unchanged across all observed document and history states (dropping unverified rows if >1 step was undone or history rolled past `st.history.limit.min(History::MIN_STEPS)`); returns empty if `st.uid != r.held.uid || st.reverts != r.held.reverts`.
- [dnd.rs:on_footer_drop] Ignores non-row drags, drags from another `(uid, reverts)`, and drags with empty `follow(app, r)`; excludes reserved swatches (`!w.is_reserved()`) on `FooterTarget::New`.
- [dnd.rs:move_params] Returns `None` if `target` is inside `names`; keeps `Paint::None` swatches out of moves, and permits only solid-color swatches (`w.paint.color().is_some()`) to move into a color group.
- [dnd.rs:replaces] [dnd.rs:apply_drop] Allows Alt-drop replacement only between distinct non-reserved swatches of the same `Paint` discriminant (`same_kind`) where `target` is not a tint swatch (`t.tint_of().is_none()`); `Drop::New` attaches `group` only when `paint.color().is_some()` and `spot` only when `spot && !paint.is_registration()`.
- [libraries.rs:colour_libraries] Filters out `"gradients"` category libraries and any library lacking at least one solid-color swatch (`w.paint.color().is_some()`).
- [libraries.rs:limit_name] [libraries.rs:limit_key] `limit_name` returns `None` for `""`, `DOCUMENT_SWATCHES` for `swatchlib::DOCUMENT_SWATCHES`, or the library's `info.name`; `limit_key` returns `Ok(swatchlib::DOCUMENT_SWATCHES)` verbatim or resolves via `swatchlib::library`, returning `Err` if not found.
- [libraries.rs:SwatchLibraries::rows] Emits ungrouped `lib.swatches` first, followed by each non-empty group's folder row (`item: None`) and its swatches.
- [libraries.rs:SwatchLibraries::label] Localizes labels via `crate::i18n::numbered_label` only for built-in libraries (`SWATCH_LIBRARIES`, `GRADIENT_LIBRARIES`, `PATTERN_LIBRARIES`); other libraries return `Cow::Borrowed(name)`.
- [libraries.rs:window_menu] Exposes 10 fixed User Defined library slots (`window.userSwatchLibrary1`..`window.userSwatchLibrary10`).

## Side Effects
- [actions.rs:edit_group] [actions.rs:delete] [actions.rs:duplicate] [actions.rs:new_swatch] [actions.rs:run] Open modal confirmation dialogs via `crate::dialogs::confirm::ask_in_document_contents`, dispatch `"ui.recolorDialog"`, `"swatch.*"`, `"ui.*"`, and `"command.batch"` via `app.run`, update `app.ui.swatches_panel` selection/find flags and `app.ui.swatches_show_recent_colors`, and report errors via `app.status`.
- [dnd.rs:follow] [dnd.rs:follow_drag] Read active drag state from `app.ui_ctx` (`craft::ui::runtime::drag::active::<PanelDrag>`) and update `app.ui.swatches_panel.drag`.
- [dnd.rs:on_dropped] [dnd.rs:on_reorder] [dnd.rs:on_footer_drop] [dnd.rs:apply_drop] Dispatch `"swatch.edit"`, `"swatch.move"`, `"swatch.new"`, `"object.pattern.replaceArt"`, or `"object.pattern.make"` via `app.run`, delegate to `actions::delete`/`actions::duplicate`, and report failures via `app.status`.
- [libraries.rs:SwatchLibraries] Updates Color Guide base color (`crate::panels::color_guide::choose_base`), runs `"swatch.library.add"`, `"swatch.resetDefaults"`, `"window.swatchLibrary.other"`, and `"ui.saveSwatchLibrary"` via `app.run`, and reports errors via `app.status`.
- [libraries.rs:open_library] [libraries.rs:load_library] [libraries.rs:other_library] Open or close swatch library panel windows via `library_panel::open_command::<SwatchLibraries>`, run `"swatch.library.load"` via `app.run`, and open file pickers via `library_panel::pick_library_file`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
