# crates/ui-egui/src/panels/swatches

## Overview
`crates/ui-egui/src/panels/swatches` implements the egui Swatches panel and swatch-library integration for VectorCraft. It separates UI rendering and input handling across five focused modules: `body.rs` lays out the panel header (paint proxy, list/grid toggles, optional recent-colors bar, optional find field), scrollable tile/list viewport, AccessKit list metadata, and click/focus/kept-swatch synchronization; `tiles.rs` provides shared thumbnail, list-row, icon, tooltip description, and cached pattern-swatch rendering primitives reused by both the panel and library panels; and `actions.rs` builds the panel menu and bottom toolbar (library menu, kind filter, options, new group, new swatch, and delete), dispatching all state-changing operations through `VectorcraftApp::run` commands or confirmation dialogs.

Drag-and-drop and library management are isolated in `dnd.rs` and `libraries.rs`. `dnd.rs` handles multi-selection (`click_selection`), cross-panel drag initiation (`drag_of`), layer-aware drop targeting on tiles and the list viewport (`tile_input`, `zone_input`, `apply_drop`), and global pointer-following drag previews (`drag_preview`) across paint, art, graphic-style, symbol, brush, and library drags. `libraries.rs` implements `LibraryKind` via `SwatchLibraries`, provides color-library filtering and key resolution (`colour_libraries`, `limit_key`), and wires `Window -> Swatch Libraries` menu entries and file-picker commands (`open_library`, `load_library`, `other_library`).

## Interface
- [actions.rs:menu] pub fn menu(app: &mut VectorcraftApp, ui: &mut Ui) — Swatches panel menu builder
- [actions.rs:DRAG_DOC] pub(super) const DRAG_DOC: &str — panel state key for drag source document uid
- [actions.rs:bottom] pub(super) fn bottom(app: &mut VectorcraftApp, ui: &mut Ui, sel: &[String]) — panel bottom action bar with drop targets
- [actions.rs:new_swatch] pub(super) fn new_swatch(app: &mut VectorcraftApp, sel: &[String], m: egui::Modifiers) — new swatch dialog or immediate creation
- [actions.rs:delete] pub(super) fn delete(app: &mut VectorcraftApp, names: Vec<String>, now: bool) — swatch/group deletion with optional confirmation
- [actions.rs:edit_group] pub(super) fn edit_group(app: &mut VectorcraftApp, group: &str) — opens recolor dialog for a color group
- [actions.rs:deletable] pub(super) fn deletable(app: &VectorcraftApp, sel: &[String]) -> Vec<String>
- [actions.rs:editable] pub(super) fn editable(app: &VectorcraftApp, sel: &[String]) -> Option<String>
- [actions.rs:mergeable] pub(super) fn mergeable(app: &VectorcraftApp, sel: &[String]) -> Vec<String>
- [actions.rs:selected_group] pub(super) fn selected_group(app: &VectorcraftApp, sel: &[String]) -> Option<String>
- [actions.rs:sole_group] pub(super) fn sole_group(app: &VectorcraftApp, sel: &[String]) -> Option<String>
- [body.rs:body] pub(super) fn body(app: &mut VectorcraftApp, ui: &mut Ui, salt: &'static str) — main Swatches panel UI layout and event loop
- [body.rs:find_id] pub(super) fn find_id() -> egui::Id
- [body.rs:kept_swatch] pub(super) fn kept_swatch(app: &VectorcraftApp, ui: &Ui, active: Option<String>) -> Option<String>
- [body.rs:focus_swatch] pub(super) fn focus_swatch(app: &VectorcraftApp, ui: &Ui, active: Option<&str>) -> Option<String>
- [body.rs:selection_is_current] pub(super) fn selection_is_current(app: &VectorcraftApp, ctx: &egui::Context) -> bool
- [body.rs:active_swatch] pub(super) fn active_swatch(app: &VectorcraftApp) -> Option<String>
- [dnd.rs:click_selection] pub(crate) fn click_selection(ui: &Ui, anchor_key: &str, mut sel: Vec<String>, order: &[&str], name: &str, m: egui::Modifiers) -> Vec<String>
- [dnd.rs:drag_preview] pub(crate) fn drag_preview(app: &VectorcraftApp, ctx: &egui::Context) — pointer-following drag chip renderer
- [dnd.rs:Drop] pub(super) enum Drop { Move { .. }, New { .. }, Pattern { .. } }
- [dnd.rs:TileEvents] pub(super) struct TileEvents { clicked, edit, drop, started, .. }
- [dnd.rs:selection] pub(super) fn selection(app: &VectorcraftApp, ui: &Ui) -> Vec<String>
- [dnd.rs:highlighted] pub(super) fn highlighted<'a>(d: &'a Document, sel: &'a [String]) -> Vec<&'a str>
- [dnd.rs:drag_of] pub(super) fn drag_of(e: &Entry, names: Vec<String>) -> PanelDrag
- [dnd.rs:tile_input] pub(super) fn tile_input(ui: &Ui, resp: Response, e: &Entry, items: &[Entry], sel: &[String], list: bool, ev: &mut TileEvents)
- [dnd.rs:zone_input] pub(super) fn zone_input(ui: &Ui, zone: &Response, ev: &mut TileEvents)
- [dnd.rs:group_of] pub(super) fn group_of(d: &Document, name: &str) -> Option<String>
- [dnd.rs:apply_drop] pub(super) fn apply_drop(app: &mut VectorcraftApp, drop: Drop)
- [libraries.rs:DOCUMENT_SWATCHES] pub(crate) const DOCUMENT_SWATCHES: &str = "Document Swatches"
- [libraries.rs:USER_SLOT] pub(crate) const USER_SLOT: &str = "window.userSwatchLibrary"
- [libraries.rs:SwatchLibraries] pub(crate) struct SwatchLibraries (impl LibraryKind)
- [libraries.rs:colour_libraries] pub(crate) fn colour_libraries(app: &VectorcraftApp) -> Vec<LibraryRef>
- [libraries.rs:library_label] pub(crate) fn library_label(app: &VectorcraftApp, key: &str) -> String
- [libraries.rs:library_list] pub(crate) fn library_list(app: &VectorcraftApp, ui: &mut Ui, current: &str) -> Option<String>
- [libraries.rs:limit_name] pub(crate) fn limit_name(app: &VectorcraftApp, key: &str) -> Option<String>
- [libraries.rs:limit_key] pub(crate) fn limit_key(app: &VectorcraftApp, l: &str) -> Result<String, String>
- [libraries.rs:open_library] pub(crate) fn open_library(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>
- [libraries.rs:load_library] pub(crate) fn load_library(app: &mut VectorcraftApp, params: Value) -> Result<Value, String>
- [libraries.rs:other_library] pub(crate) fn other_library(app: &mut VectorcraftApp, path: Option<String>) -> Result<Value, String>
- [libraries.rs:user_library] pub(crate) fn user_library(app: &VectorcraftApp, id: &str) -> Option<swatchlib::LibraryInfo>
- [libraries.rs:window_menu] pub(crate) fn window_menu() -> Vec<Item>
- [tiles.rs:CMYK_INKS] pub(crate) const CMYK_INKS: [Color32; 4]
- [tiles.rs:draw_folder] pub(crate) fn draw_folder(ui: &Ui, r: Rect)
- [tiles.rs:describe] pub(crate) fn describe(paint: &Paint, global: bool, spot: bool) -> String
- [tiles.rs:list_icons] pub(crate) fn list_icons(ui: &Ui, r: Rect, paint: &Paint, global: bool, spot: bool)
- [tiles.rs:tile_grid] pub(crate) fn tile_grid<'a, T>(ui: &mut Ui, items: &'a [T], view: View, is_folder: impl Fn(&T) -> bool) -> Vec<(&'a T, Rect)>
- [tiles.rs:list_row] pub(crate) fn list_row(ui: &mut Ui, id: egui::Id, view: View, selected: bool) -> (Rect, Response, Rect)
- [tiles.rs:list_row_name] pub(crate) fn list_row_name(ui: &Ui, r: Rect, chip: Rect, name: &str)
- [tiles.rs:global_mark] pub(crate) fn global_mark(ui: &Ui, cell: Rect, spot: bool)
- [tiles.rs:folder_tile] pub(crate) fn folder_tile(ui: &Ui, cell: Rect, selected: bool)
- [tiles.rs:pattern_thumb] pub(super) fn pattern_thumb(app: &VectorcraftApp, ui: &Ui, r: Rect, paint: &Paint)
- [tiles.rs:pattern_thumb_in] pub(super) fn pattern_thumb_in(doc: &Document, ui: &Ui, r: Rect, paint: &Paint)
- [tiles.rs:draw_registration] pub(super) fn draw_registration(ui: &Ui, r: Rect)
- [tiles.rs:tile_id] pub(super) fn tile_id(salt: &'static str, e: &Entry) -> egui::Id

## Invariants
- [actions.rs:deletable] Excludes reserved swatches (`!w.is_reserved()`) and names absent from the active document's swatches and swatch groups.
- [actions.rs:editable] Returns `Some` only when `sel` contains exactly one name matching a non-reserved swatch in the active document.
- [actions.rs:mergeable] Includes only swatches with `w.paint.color().is_some()` in selection order; [actions.rs:menu] enables Merge Swatches only when `merge.len() > 1`.
- [actions.rs:sole_group] Returns `Some` only when `sel` has length 1 and names a color group.
- [actions.rs:dragged_rows] Requires `pstate::<Option<u64>>(ctx, DRAG_DOC) == Some(st.uid)`, ignoring drags initiated in other documents.
- [actions.rs:drop_on_delete] Always passes `now = false` to `delete`, so dropping onto the delete button never skips confirmation even when Alt is held.
- [body.rs:body] Returns early with an empty-state placeholder if `app.session.active().is_none()`, bounds drop zone `zone` to `out.inner_rect.intersect(ui.min_rect())`, and applies a swatch only on non-Shift/non-Command plain clicks.
- [body.rs:focus_swatch] Clears `swatch-selected` and `swatch-anchor` when the active document uid or selected object set changes, and returns a scroll target only once per change.
- [body.rs:active_swatch] Returns `None` when selected art consists solely of `NodeKind::Image` or `NodeKind::PlacedDocument` nodes.
- [dnd.rs:selection] Retains only names matching `REGISTRATION` or `st.doc.swatch_name_taken(n)` in the active document.
- [dnd.rs:takes] Restricts panel drag handling strictly to `PanelDrag::Paint` and `PanelDrag::Art`.
- [dnd.rs:released_over] Matches a primary pointer release only when `rect.is_positive()`, the release point is inside `rect`, and `ctx.layer_id_at(up.0) == Some(resp.layer_id)`.
- [dnd.rs:tile_input] Suppresses double-click edit for `Registration` and triggers single-click selection/apply only when `resp.clicked() && !resp.double_clicked() && !resp.triple_clicked()`.
- [dnd.rs:move_params] Returns `None` if `target` is inside `names` or no movable swatches remain; keeps `Paint::None` and `REGISTRATION` out of color groups and permits only solid colors (`w.paint.color().is_some()`) to move into a group.
- [dnd.rs:replaces] Allows Alt-drop paint replacement only between distinct non-reserved swatches of the same non-None `Paint` discriminant (`same_kind`) where `target` is not a tint swatch (`t.tint_of().is_none()`).
- [dnd.rs:pointer_chip] Renders a fixed 16x16 non-interactable tooltip area offset by `+vec2(12.0, 12.0)` from pointer hover position.
- [libraries.rs:colour_libraries] Filters out `"gradients"` category libraries and any library lacking at least one solid-color swatch (`w.paint.color().is_some()`).
- [libraries.rs:limit_key] Returns `Err` with an informative message when a swatch library key/name cannot be resolved, except `DOCUMENT_SWATCHES`.
- [libraries.rs:rows] Omits color group headers whose filtered swatch list is empty (`items.peek().is_some()`).
- [libraries.rs:window_menu] Exposes exactly 10 fixed User Defined library command slots (`window.userSwatchLibrary1`..`window.userSwatchLibrary10`).
- [tiles.rs:pattern_thumb_in] Clamps rendered raster width `px` to at least `4` pixels and clears the thread-local `CACHE` whenever `c.len() > 256`.
- [tiles.rs:tile_grid] Ensures `per_row >= 1` and forces any entry where `is_folder(e)` is true to start on a new row when the current row is non-empty.

## Side Effects
- [actions.rs:bottom] Mutates egui panel state (`swatch-kind`, `swatch-selected`) via `set_pstate` and dispatches engine/UI commands via `app.run` (`ui.recolorDialog`, `ui.swatchOptions`, `ui.newColorGroup`, `swatch.duplicate`, `command.batch`, `ui.newSwatch`, `swatch.new`, `swatch.delete`).
- [actions.rs:delete] Opens a modal confirmation dialog via `crate::dialogs::confirm::ask` when `now` is false, or runs `"swatch.delete"` immediately when `now` is true.
- [actions.rs:duplicate] Writes error messages to the status bar via `app.status` on command failure.
- [actions.rs:menu] Mutates `app.ui.swatches_show_recent_colors`, updates egui state (`swatch-selected`, `swatch-show-find`), and executes swatch/UI commands via `app.run`.
- [body.rs:body] Updates AccessKit node role/label/bounds via `ui.ctx().accesskit_node_builder`, sets `DRAG_DOC` and `swatch-selected` via `set_pstate`, invokes `crate::panels::color_guide::choose_base` and `crate::panels::apply_click` on recent-color clicks, and runs `ui.panelView` / `ui.swatchOptions`.
- [body.rs:kept_swatch] Reads and updates egui context state key `"swatch-kept"` via `pstate`/`set_pstate`.
- [body.rs:focus_swatch] Reads and updates egui context state keys `"swatch-focus"`, `"swatch-selected"`, and `"swatch-anchor"`.
- [dnd.rs:click_selection] Writes `anchor_key` into egui context state via `set_pstate`.
- [dnd.rs:tile_input] Sets `egui::DragAndDrop` payload `PanelDrag` when a primary-button drag starts.
- [dnd.rs:tile_drop] Takes `egui::DragAndDrop` payload on release and draws drop indicator strokes onto `ui.painter()`.
- [dnd.rs:zone_input] Takes `egui::DragAndDrop` payload on viewport release and draws drop outline strokes onto `ui.painter()`.
- [dnd.rs:apply_drop] Dispatches `"swatch.edit"`, `"swatch.move"`, `"swatch.new"`, `"object.pattern.replaceArt"`, or `"object.pattern.make"` via `app.run`, reporting failures via `app.status`.
- [dnd.rs:drag_preview] Spawns an `egui::Area` overlay at `egui::Order::Tooltip` following the pointer while a drag is active.
- [libraries.rs:SwatchLibraries] In `click`, `add`, `menu_head`, and `menu_tail`, updates Color Guide base color (`choose_base`), runs `"swatch.library.add"`, `"swatch.resetDefaults"`, `"window.swatchLibrary.other"`, and `"ui.saveSwatchLibrary"`, and logs errors via `app.status`.
- [libraries.rs:open_library] Opens or closes swatch library panel windows via `library_panel::open_command::<SwatchLibraries>`.
- [libraries.rs:load_library] Runs `"swatch.library.load"` via `app.run` and opens the resulting library panel.
- [libraries.rs:other_library] Opens a file-picker dialog via `library_panel::pick_library_file` (loading from disk or awaiting web upload) before calling `load_library`.
- [tiles.rs:pattern_thumb_in] Maintains a `thread_local!` `TexCache` of pattern thumbnails, renders pattern swatches via `vectorcraft_render::render_pattern_swatch`, and uploads GPU textures via `ui.ctx().load_texture`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
