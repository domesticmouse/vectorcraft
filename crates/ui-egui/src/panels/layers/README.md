# crates/ui-egui/src/panels/layers

## Overview
The `crates/ui-egui/src/panels/layers` module implements the VectorCraft Layers panel UI and its supporting row model, interaction handlers, command endpoints, and thumbnail rendering pipeline across four files:
- `controls.rs`: Provides the panel's filter popover (`filter_button`), bottom action bar (`bottom_bar`), panel menu (`menu`, `collect_for_export_menu`), and command handlers for deletion (`delete`), expansion (`expand`), and filtering (`set_filter`), enforcing isolation-mode constraints and dispatching confirmation dialogs or engine/UI commands.
- `model.rs`: Defines the flattened row representation (`Row`), placement (`Place`), filtering state (`ObjectKind`, `RowState`, `Filter`), display-name resolution (`painted_name`, `shown_name`), and cached tree construction (`list_rows`, `push_rows`, `rows_of_doc`, `isolated_root`) keyed by document revision, isolation root, search query, and filter state.
- `rows.rs`: Handles row rendering, pointer/keyboard click resolution (`resolve_click`, `resolve_target_click`), inline renaming, row context menus, drag-and-drop reordering/copying/appearance transfer, and visibility/lock/target controls for layer, object, ruler guide, and blend spine rows, reporting mutations via egui temp/DnD state and `Out::actions`.
- `thumbs.rs`: Manages per-row thumbnail caching (`THUMBS`, `Thumbs`), complexity estimation, time- and count-budgeted UI-thread vs. background `ThumbWorker` raster rendering (`real_thumb`), and a lightweight egui vector fallback painter (`thumb`).

## Interface
- [controls.rs:filter_button] pub(super) fn filter_button(app: &mut VectorcraftApp, ui: &mut Ui)
- [controls.rs:bottom_bar] pub(super) fn bottom_bar(app: &mut VectorcraftApp, ui: &mut Ui, view: &View, doc: &Document, actions: &mut Vec<(String, Value)>)
- [controls.rs:menu] pub fn menu(app: &mut VectorcraftApp, ui: &mut Ui)
- [controls.rs:collect_for_export_menu] pub(super) fn collect_for_export_menu(ui: &mut Ui, enabled: bool, mut run: impl FnMut(bool))
- [controls.rs:delete] pub fn delete(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>
- [controls.rs:new_layer_unlisted] pub(crate) fn new_layer_unlisted(st: &vectorcraft_engine::DocState, sublayer: bool, top: bool) -> bool
- [controls.rs:expand] pub fn expand(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>
- [controls.rs:set_filter] pub fn set_filter(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>
- [model.rs:Place] pub(super) enum Place { Above, Below, Inside } with fn id(self) -> &'static str
- [model.rs:painted_name] pub(super) fn painted_name(n: &Node, name: &str, lang: crate::i18n::Lang) -> String
- [model.rs:shown_name] pub(crate) fn shown_name(app: &VectorcraftApp, n: &Node, lang: crate::i18n::Lang) -> String
- [model.rs:opens] pub(super) fn opens(n: &Node, opts: &PanelOptions) -> bool
- [model.rs:Row] pub(super) struct Row
- [model.rs:ObjectKind] pub enum ObjectKind { Paths, Shapes, Text, Images, Effects, Groups, LinkedFiles, Guides } with pub const ALL: [(Self, &'static str); 8]
- [model.rs:RowState] pub enum RowState { Locked, Hidden } with pub const ALL: [(Self, &'static str); 2]
- [model.rs:Filter] pub struct Filter { pub objects: Vec<ObjectKind>, pub layers: Vec<RowState> } with pub fn is_on(&self) -> bool
- [model.rs:names] pub(super) fn names<T: Copy + PartialEq>(all: &[(T, &'static str)], on: &[T]) -> Vec<&'static str>
- [model.rs:toggled] pub(super) fn toggled<T: Copy + PartialEq>(all: &[(T, &'static str)], on: &[T], t: T) -> Vec<&'static str>
- [model.rs:parse_names] pub(super) fn parse_names<T: Copy + PartialEq>(p: &Value, key: &str, all: &[(T, &'static str)]) -> Result<Option<Vec<T>>, String>
- [model.rs:list_rows] pub(super) fn list_rows(doc: &Document, isolation: Option<NodeId>, open: &OpenRows, opts: &PanelOptions, query: &str, filter: &Filter) -> Vec<Row>
- [model.rs:isolated_root] pub(super) fn isolated_root(doc: &Document, id: NodeId) -> Option<(&Arc<Node>, bool, (Color32, bool))>
- [model.rs:push_rows] pub(super) fn push_rows(n: &Arc<Node>, depth: usize, clip_path: bool, (colour, shown): (Color32, bool), cx: (&OpenRows, &PanelOptions, &str, &Filter, &[NodeId]), out: &mut Vec<Row>)
- [model.rs:rows_of_doc] pub(super) fn rows_of_doc(ui: &Ui, st: &vectorcraft_engine::DocState, opts: &PanelOptions, query: &str, filter: &Filter) -> Arc<Vec<Row>>
- [rows.rs:key] pub(super) fn key(name: &str) -> egui::Id
- [rows.rs:rename_id] pub(super) fn rename_id() -> egui::Id
- [rows.rs:drag_ghost] pub(super) fn drag_ghost(ui: &Ui, view: &View, src: NodeId, pos: egui::Pos2)
- [rows.rs:resolve_click] pub(super) fn resolve_click(ui: &Ui, view: &View, list: &[Row], out: &mut Out)
- [rows.rs:resolve_target_click] pub(super) fn resolve_target_click(ui: &Ui, view: &View, list: &[Row], out: &mut Out)
- [rows.rs:row] pub(super) fn row(ui: &mut Ui, view: &View, item: &Row, out: &mut Out)
- [rows.rs:multi_others_action] pub(crate) fn multi_others_action(doc: &Document, ids: &[u64], eye: bool) -> (String, Value, bool)
- [rows.rs:locate_layer_listed] pub(super) fn locate_layer_listed(doc: &Document, root: Option<NodeId>) -> bool
- [rows.rs:TARGET_RING] pub(super) const TARGET_RING: f32 = 2.8
- [rows.rs:TARGET_STROKE] pub(super) const TARGET_STROKE: f32 = 1.0
- [rows.rs:TARGET_DOT] pub(super) const TARGET_DOT: f32 = 3.2
- [rows.rs:TARGET_DOT_IN_RING] pub(super) const TARGET_DOT_IN_RING: f32 = 1.5
- [rows.rs:target_marks] pub(super) fn target_marks(targeted: bool, styled: bool) -> (Option<f32>, Option<f32>)
- [thumbs.rs:ThumbSource] pub(crate) struct ThumbSource<'a> with fields uid, revision, doc, busy and pub(crate) fn of(app: &VectorcraftApp, st: &vectorcraft_engine::DocState, doc: &'a Arc<Document>) -> Self
- [thumbs.rs:node_arc] pub(crate) fn node_arc(doc: &Document, id: NodeId) -> Option<Arc<Node>>
- [thumbs.rs:Thumbs] pub(super) struct Thumbs with pub(super) fields showing, renders, #[cfg(test)] clock, pub(super) fn show(&mut self, uid: Option<u64>), and #[cfg(test)] pub(super) fn cached(&self, uid: u64) -> bool
- [thumbs.rs:THUMBS] pub(super) thread-local static THUMBS: crate::graphics::TexCache<Thumbs>
- [thumbs.rs:thumb_options] pub(crate) fn thumb_options() -> vectorcraft_render::RenderOptions
- [thumbs.rs:show_thumbs_of] pub(super) fn show_thumbs_of(uid: Option<u64>)
- [thumbs.rs:retain_open_thumbs] pub(super) fn retain_open_thumbs(uids: &[u64])
- [thumbs.rs:real_thumb] pub(super) fn real_thumb(ui: &Ui, src: &ThumbSource, n: &Arc<Node>, r: egui::Rect) -> bool
- [thumbs.rs:thumb] pub(super) fn thumb(ui: &Ui, n: &Node, r: egui::Rect)

## Invariants
- [controls.rs:delete] Returns Err if no document is open, if `doc` is not a u64 or mismatches `st.uid`, if `confirmed` is invalid, or if any target row (or default `current_layer` when no rows are highlighted) lies outside `st.isolation`; prompts via confirmation dialog when `confirmed` is false, not all top-level layers are targeted, and at least one top-level target root layer holds non-guide art.
- [controls.rs:bottom_bar] Disables New Layer and New Sublayer when `new_layer_unlisted` is true in isolation mode, ignores duplicating the isolated root (`view.root`) via drag-and-drop onto New Layer, and only accepts `LayersDrag::Guides` or `PanelDrag::Appearance` on the trash button.
- [controls.rs:set_filter] Uses `parse_names` so omitted/null keys keep existing filter lists, invalid arrays or unknown names return Err without mutating `app.ui.layers_filter`, and stored items are normalized to `ObjectKind::ALL` and `RowState::ALL` order.
- [controls.rs:expand] Returns Err when no document is open and restricts explicit `ids` to nodes existing in `st.doc`.
- [model.rs:list_rows] Restricts top-level layers to `doc.mask_edit.layer` during mask editing or to `isolated_root` in isolation mode, and lists layers in reverse document order.
- [model.rs:push_rows] Skips ruler guide nodes as object rows and skips non-layer children at `depth > 0` when `opts.layers_only` is true; lists layer ruler guides above art in descending `guide.list` index order (omitted when searching, `layers_only`, or `!filter.keeps_guides()`), lists children in reverse order, appends a `NodeKind::Blend` spine row below key objects when open and not narrowing, and truncates non-matching leaf rows when searching or filtering.
- [model.rs:opens] Compound paths never report `opens` as true, and ruler guide nodes do not count toward child-row opening.
- [model.rs:painted_name] Translates `<Kind>` names only when `n.name` is `None` and the node is not a non-empty `NodeKind::Text`; `shown_name` returns `identify_label(true)` untranslated when `identify_objects_by == "xmlId"`.
- [rows.rs:drop_target] Nodes cannot be dropped into themselves or their descendants (checked via doc.ancestry(n.id)), except Alt-dragging LayersDrag::Rows over one of its own rows copies beside it (Place::Above or Place::Below).
- [rows.rs:drop_target] In isolation mode (view.root == Some(n.id)), the isolated root row only accepts drops as Place::Inside and rejects beside_itself or non-taking targets; guides can only drop onto layers whose ancestry contains the isolation root.
- [rows.rs:takes] Groups and Intertwine nodes only accept non-layer objects (not LayersDrag::Guides or layer rows), and when inside an Intertwine group (in_intertwine(doc, n.id)) only accept members where refused_member(m).is_none(); drop_target also rejects Place::Above/Below next to an Intertwine member if any moving node has refused_member(m).is_some().
- [rows.rs:row_context_menu] Duplicate is disabled when view.root is in collect_ids, Delete is disabled if all top-level document layers are in collect_ids, and Lock Others / Unlock All Layers / Hide Others / Show All Layers are disabled while isolated (view.root.is_some()).
- [rows.rs:eye_and_lock] Alt-clicks and Ctrl/Cmd+Alt-clicks on the eye or lock columns are ignored in isolation mode (view.root.is_some()).
- [rows.rs:guide_row] Ruler guide rows only allow selection and dragging when view.doc.guide_editable(g) is true; blend spine rows in [rows.rs:spine_row] only allow selection when (view.doc.editable())(blend) is true.
- [rows.rs:row] Drag-and-drop initiation for rows/guides/appearances/columns requires egui::PointerButton::Primary, and row/guide drags do not start while a column drag is active (view.column.is_none()).
- [rows.rs:target_circle] Appearance drag-and-drop only emits appearance.transfer when PanelDrag::Appearance(source) has source != n.id.
- [thumbs.rs:MAX_THUMBS] Cache size is bounded by MAX_THUMBS (512); when exceeded in Thumbs::upload, entries are sorted by last-used pass and only entries with used >= cut (roughly the most recent 3/4) are retained.
- [thumbs.rs:THUMB_BUDGET_MS] Per-pass UI-thread rendering is bounded by THUMB_BUDGET_MS (8.0 ms) and THUMB_BUDGET_COUNT (16) in Thumbs::texture; exceeding the budget skips synchronous rendering and calls ctx.request_repaint().
- [thumbs.rs:LIGHT_THUMB_MS] A node is rendered synchronously on the UI thread in light_row only if its prior render took <= LIGHT_THUMB_MS (4.0 ms) and its complexity fits within LIGHT_THUMB_ANCHORS (2_000) weighted anchors, or for uncached nodes within LIGHT_THUMB_NODES (200) objects and LIGHT_THUMB_ANCHORS (2_000) anchors.
- [thumbs.rs:weigh] Complexity estimation uses MAX_THUMB_NESTING (8) for symbol/placed-document recursion, THUMB_COUNT_STEPS (20_000) max steps, checked_sub bounds on nodes/anchors/steps, weights of GLYPH_ANCHORS (4), MESH_POINT_ANCHORS (1), and IMAGE_PIXELS_PER_ANCHOR (100), and skips ruler guides (c.is_ruler_guide()).
- [thumbs.rs:Thumbs::texture] Cache hits require Arc pointer identity (std::ptr::eq(e.node.as_ptr(), Arc::as_ptr(n))) and matching pixel size (e.px == px); previously cached rows do not re-render while src.busy or before self.settle.settled(...) returns true.
- [thumbs.rs:Thumbs::retain_open] Closing documents purges entries, pending jobs, and worker queue items via forget/discard; Thumbs::show drops pending and queued worker jobs for documents other than the active uid; Thumbs::receive ignores results for documents not in open_docs.
- [thumbs.rs:real_thumb] Rendering is skipped when !ui.is_rect_visible(r), and thumbnail pixel size is clamped with .max(8).
- [thumbs.rs:thumb] Fallback egui vector thumbnail paints nothing unless small_node(n, usize::MAX, LIGHT_THUMB_ANCHORS, false, None) holds and caps traversal painting at count > 40 path-bearing nodes.

## Side Effects
- [controls.rs:filter_button] Executes `app.run("ui.layersFilter", ...)` when a filter checkbox or Clear All is clicked.
- [controls.rs:bottom_bar] Pushes UI and engine command pairs (`appearance.reduceToBasic`, `edit.clear`, `ui.layerDelete`, `layer.new`, `ui.newLayer`, `layer.duplicate`, `guide.remove`, `layer.newSublayer`, `layer.clippingMask.toggle`, `layer.locate`) onto `actions` on click or drag-and-drop release.
- [controls.rs:menu] Runs panel, layer, object, asset, and saved-selection commands via `app.run` or `crate::menus::invoke` and scrolls to selection via `see_selection` when menu items are clicked.
- [controls.rs:delete] Opens a modal confirmation dialog via `crate::dialogs::confirm::ask` or dispatches `app.run("layer.delete", ...)`.
- [controls.rs:expand] Mutates `st.layers_open` open state for targeted nodes in the active document state.
- [controls.rs:set_filter] Mutates `app.ui.layers_filter.objects` and `app.ui.layers_filter.layers`.
- [model.rs:rows_of_doc] Reads and writes the cached `(RowsKey, Arc<Vec<Row>>)` entry in egui temporary UI storage under `key("rows")`.
- [rows.rs:resolve_click] Writes anchor state into egui temp memory (key("anchor")), calls crate::panels::set_row_keys(ui.ctx(), ROW_KEYS, true), and queues layer.setCurrent / layer.highlight / guide.select actions into Out::actions.
- [rows.rs:resolve_target_click] Writes target anchor state into egui temp memory (key("target-anchor")) and queues layer.target actions into Out::actions.
- [rows.rs:row_name] Reads, updates, or removes inline rename buffer state in egui temp memory (rename_id()), calls te.request_focus() on open, and queues layer.setProps name updates into Out::actions.
- [rows.rs:row] Scrolls the UI with ui.scroll_to_rect when view.reveal == Some(n.id), writes key("grab") and key("grabbed") into egui temp memory, sets egui::DragAndDrop payloads (LayersDrag::Art or LayersDrag::Rows), calls crate::panels::set_row_keys, and queues layer/select/guide/view/ui/assets actions into Out::actions.
- [rows.rs:guide_row] Sets egui::DragAndDrop payload LayersDrag::Guides, sets cursor icon to CursorIcon::Grabbing while dragging, calls crate::panels::set_row_keys, and queues layer/guide/view actions into Out::actions.
- [rows.rs:spine_row] Calls crate::panels::set_row_keys and queues select/object.blend/layer.locate/ui.blendOptions actions into Out::actions.
- [rows.rs:target_circle] Sets egui::DragAndDrop payload PanelDrag::Appearance, sets cursor icon to CursorIcon::Grabbing while dragging, and queues appearance.transfer into actions.
- [thumbs.rs:THUMBS] Reads and mutates thread-local THUMBS (crate::graphics::TexCache<Thumbs>) across show_thumbs_of, retain_open_thumbs, and real_thumb.
- [thumbs.rs:Thumbs::texture] Spawns and communicates with a background ThumbWorker ("thumbnails") via ThumbWorker::spawn, poll, submit, discard, and forget.
- [thumbs.rs:Thumbs::texture] Reads and mutates thread-local RENDERER (RefCell<vectorcraft_render::Renderer>) to render node thumbnails synchronously on the UI thread, and calls ctx.request_repaint() when over budget.
- [thumbs.rs:Thumbs::upload] Allocates and updates GPU textures on egui::Context via ctx.load_texture and tex.set with egui::TextureOptions::LINEAR.
- [thumbs.rs:real_thumb] Emits image paint commands onto ui.painter().
- [thumbs.rs:thumb] Emits filled-rectangle paint commands onto ui.painter().with_clip_rect(r).
- [thumbs.rs:weigh] Queries cached placed-document data via vectorcraft_doc::placed_document::read_cached.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
