# crates/ui-egui/src/panels/layers

## Overview
The `crates/ui-egui/src/panels/layers` module implements the VectorCraft egui Layers panel's cell components, command/menu/footer controls, tree model, interaction dispatch, and thumbnail rendering pipeline across five files:
- `cells.rs`: Defines the `craft::ui::contract::Component` widgets (`TargetCircle`, `SelectionSquare`, `Cells`) rendered in each layer/object row, handling primary-drag initiation for `PanelDrag::Appearance` and `ArtDrag`, drop acceptance (`accepts_art`), and output translation (`output`).
- `controls.rs`: Provides panel menu rows/states (`menu_rows`, `menu_states`), row context menus (`row_menu`), footer bar pick/drop/rendering (`footer_pick`, `footer_drop`, `footer`), and command endpoints for recalling saved selections (`run`), deletion (`delete`), expansion (`expand`), and filtering (`set_filter`).
- `model.rs`: Defines the flattened row tree model (`RowId`, `LayerRows`, `DocLayers`) implementing `LayerTree`, display-name resolution (`painted_name`, `shown_name`), opening heuristics (`opens`), and filter parameter parsing (`parse_names`).
- `rows.rs`: Implements `LayersEvent` application (`apply`), range/multi-selection click math (`target_click`, `art_click`), drop-target eligibility (`takes`), full-layer/holding selection summaries (`full_layers`, `holding`), and target/appearance mark geometry (`target_marks`, `has_styled_target`).
- `thumbs.rs`: Provides per-document and link thumbnail stores (`layer_thumbnails`, `link_thumbnails`, `forget`, `retain_open`), `ThumbSource` adapters (`LayerThumbs`, `NodeThumbs`), complexity-budgeted UI vs. background rendering (`render`, `weigh`), and render options (`thumb_options`).

## Interface
- [cells.rs:ArtDrag] `pub(super) struct ArtDrag { pub(super) document: (u64, u64), pub(super) ids: Vec<NodeId> }`
- [cells.rs:CellStyle] `pub(super) struct CellStyle`
- [cells.rs:CellOutput] `pub(super) struct CellOutput`
- [cells.rs:TargetCircle] `pub(super) struct TargetCircle` (implements `Component`, `Props`)
- [cells.rs:SelectionSquare] `pub(super) struct SelectionSquare` (implements `Component`, `Props`)
- [cells.rs:Cells] `pub(super) struct Cells` (implements `Component`, `Props`)
- [cells.rs:CellsOutput] `pub(super) struct CellsOutput`
- [cells.rs:square_marks] `pub(super) fn square_marks(tree: &DocLayers<'_>, n: &Node) -> (bool, bool)`
- [cells.rs:build] `pub(super) fn build(tree: &DocLayers<'_>, row: &RowId, info: &LayerInfo) -> Cells`
- [cells.rs:output] `pub(super) fn output(out: &mut Vec<(String, Value)>, target: &mut Option<(NodeId, Mods)>, art: &mut Option<(NodeId, Mods)>, row: &RowId, shown: CellsOutput)`
- [cells.rs:accepts_art] `pub(super) fn accepts_art<'a>(tree: &'a DocLayers<'a>) -> impl Fn(&ArtDrag, &RowId, LayerPosition) -> bool + 'a`
- [controls.rs:LOCATE] `pub(super) const LOCATE: usize = 4`
- [controls.rs:menu_rows] `pub(crate) fn menu_rows(app: &VectorcraftApp) -> Vec<PanelRow>`
- [controls.rs:menu_states] `pub(crate) fn menu_states(app: &VectorcraftApp, states: &mut CommandStates)`
- [controls.rs:run] `pub(crate) fn run(app: &mut VectorcraftApp, id: &str, params: &Value) -> Option<Result<Value, String>>`
- [controls.rs:row_menu] `pub(crate) fn row_menu(tree: &DocLayers, target: &MenuTarget<RowId>) -> Vec<MenuRow<String>>`
- [controls.rs:FooterPayload] `pub(super) enum FooterPayload<'a> { Rows(&'a [&'a RowId]), Appearance(u64) }`
- [controls.rs:footer_pick] `pub(super) fn footer_pick(tree: &DocLayers, index: usize, mods: Mods) -> Option<(String, Value)>`
- [controls.rs:footer_drop] `pub(super) fn footer_drop(tree: &DocLayers, index: usize, drop: FooterPayload<'_>) -> Option<(String, Value)>`
- [controls.rs:footer] `pub(crate) fn footer(tree: &DocLayers, ui: &mut Ui, out: &mut Vec<(String, Value)>)`
- [controls.rs:delete] `pub fn delete(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>`
- [controls.rs:new_layer_unlisted] `pub(crate) fn new_layer_unlisted(st: &vectorcraft_engine::DocState, sublayer: bool, top: bool) -> bool`
- [controls.rs:expand] `pub fn expand(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>`
- [controls.rs:set_filter] `pub fn set_filter(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>`
- [model.rs:FilterObject] `pub(super) use craft::layers::ui::filter::FilterObject`
- [model.rs:FilterState] `pub(super) use craft::layers::ui::filter::FilterState`
- [model.rs:painted_name] `pub(super) fn painted_name(n: &Node, name: &str, lang: crate::i18n::Lang) -> String`
- [model.rs:shown_name] `pub(crate) fn shown_name(app: &VectorcraftApp, n: &Node, lang: crate::i18n::Lang) -> String`
- [model.rs:opens] `pub(super) fn opens(n: &Node, opts: &PanelOptions) -> bool`
- [model.rs:FilterName] `pub(super) trait FilterName: Copy + PartialEq` (implemented for `FilterObject`, `FilterState`)
- [model.rs:names] `pub(super) fn names<T: FilterName>(all: &[T], on: &[T]) -> Vec<&'static str>`
- [model.rs:parse_names] `pub(super) fn parse_names<T: FilterName>(p: &Value, key: &str, all: &[T]) -> Result<Option<Vec<T>>, String>`
- [model.rs:isolated_root] `pub(super) fn isolated_root(doc: &Document, id: NodeId) -> Option<(&Arc<Node>, bool, (Color32, bool))>`
- [model.rs:RowId] `pub enum RowId { Node(NodeId), Guide(usize), Spine(NodeId) }`
- [model.rs:LayerRows] `pub(super) struct LayerRows` (implements `LayerTree<Id = RowId>`) with `new`, `key`, `doc`, `root`, `layers_only`, `guides`, `is_selected`, `is_full`, `holds_selected`, `targets`, `node_of`, `color`, `lands_in`
- [model.rs:DocLayers] `pub(super) struct DocLayers<'a>` (implements `Deref<Target = LayerRows>`) with `new`, `of`, `state`
- [rows.rs:takes] `pub(super) fn takes(n: &Node, objects: bool, moving: &[NodeId], doc: &Document) -> bool`
- [rows.rs:multi_others_action] `pub(crate) fn multi_others_action(doc: &Document, ids: &[u64], eye: bool) -> (String, Value, bool)`
- [rows.rs:locate_layer_listed] `pub(super) fn locate_layer_listed(doc: &Document, root: Option<NodeId>) -> bool`
- [rows.rs:shows_targeted] `pub(super) fn shows_targeted(tree: &DocLayers<'_>, n: &Node, is_sel: bool) -> bool`
- [rows.rs:full_layers] `pub(super) fn full_layers(doc: &Document, sel: &HashSet<NodeId>) -> HashSet<NodeId>`
- [rows.rs:holding] `pub(super) fn holding(doc: &Document, sel: &HashSet<NodeId>) -> HashSet<NodeId>`
- [rows.rs:target_click] `pub(super) fn target_click(tree: &DocLayers<'_>, filter: &LayerFilter, anchor: Option<NodeId>, id: NodeId, mods: Mods) -> ((String, Value), bool)`
- [rows.rs:art_click] `pub(super) fn art_click(tree: &DocLayers<'_>, filter: &LayerFilter, anchor: Option<NodeId>, id: NodeId, mods: Mods) -> ((String, Value), bool)`
- [rows.rs:TARGET_RADIUS] `pub(super) const TARGET_RADIUS: f32 = 5.0`
- [rows.rs:TARGET_RING] `pub(super) const TARGET_RING: f32 = 2.8`
- [rows.rs:APPEARANCE_MARK] `pub(super) const APPEARANCE_MARK: f32 = 2.5`
- [rows.rs:APPEARANCE_MARK_IN_RING] `pub(super) const APPEARANCE_MARK_IN_RING: f32 = 1.0`
- [rows.rs:target_marks] `pub(super) fn target_marks(targeted: bool, styled: bool) -> (Option<f32>, Option<f32>)`
- [rows.rs:has_styled_target] `pub(super) fn has_styled_target(n: &Node) -> bool`
- [rows.rs:apply] `pub(super) fn apply(app: &mut VectorcraftApp, events: Vec<LayersEvent<RowId>>)`
- [thumbs.rs:node_arc] `pub(crate) fn node_arc(doc: &Document, id: NodeId) -> Option<Arc<Node>>`
- [thumbs.rs:NodeThumb] `pub(crate) struct NodeThumb { pub uid: u64, pub node: NodeId }`
- [thumbs.rs:layer_thumbnails] `pub(crate) fn layer_thumbnails(ctx: &egui::Context, uid: u64) -> Thumbnails<LayerThumb<RowId>>`
- [thumbs.rs:link_thumbnails] `pub(crate) fn link_thumbnails(ctx: &egui::Context) -> Thumbnails<NodeThumb>`
- [thumbs.rs:forget] `pub(crate) fn forget(ctx: &egui::Context, uid: u64)`
- [thumbs.rs:retain_open] `pub(crate) fn retain_open(ctx: &egui::Context, uids: &[u64])`
- [thumbs.rs:LayerThumbs] `pub(crate) struct LayerThumbs<'a> { pub doc: &'a Arc<Document> }` (implements `ThumbSource<LayerThumb<RowId>>`)
- [thumbs.rs:NodeThumbs] `pub(crate) struct NodeThumbs<'a, F: Fn(NodeId) -> Option<Arc<Node>>>` (implements `ThumbSource<NodeThumb>`) with `new`
- [thumbs.rs:render] `pub(crate) fn render(node: Arc<Node>, doc: Arc<Document>, request: &ThumbRequest, light: bool) -> ThumbRender`
- [thumbs.rs:thumb_options] `pub(crate) fn thumb_options() -> vectorcraft_render::RenderOptions`

## Invariants
- [cells.rs:TakesAppearance::accept] [cells.rs:SelectionSquare] [cells.rs:accepts_art] `TargetCircle` accepts `PanelDrag::Appearance` only from the same `(uid, reverts)` document and a different node (`*source != self.own`); drags start only on `PressPhase::DragStart` with `PointerButton::Primary`; `Guide` and `Spine` rows build non-interactive cells (`circle: None`, `SelectionSquare` with `id: None`); `ArtDrag` drops require matching `(uid, reverts)`, `LayerPosition::Into`, and `tree.lands_in(id, &art.ids, true)`.
- [controls.rs:run] [controls.rs:footer] [controls.rs:footer_drop] `run` handles only `"ui.layers.recall"` with a string `name`; `footer` skips appending commands during `ui.is_sizing_pass()`; `footer_drop` onto `NEW_LAYER` rejects empty node sets or sets containing `tree.root()`.
- [controls.rs:delete] [controls.rs:object_menu] [controls.rs:set_filter] `delete` rejects missing documents, mismatched `uid`/`reverts`, or targets outside `st.isolation`, and prompts via `confirm::ask` when `!confirmed`, not all top-level layers are targeted, and at least one root target is a layer holding non-guide art; `object_menu` disables Duplicate on `tree.root()`, Delete when all top-level layers are targeted, and Lock/Hide Others while isolated; `set_filter` validates both `"objects"` and `"layers"` before mutating `app.ui.layers_ui.filter`.
- [model.rs:LayerRows::doc] [model.rs:opens] [model.rs:LayerRows::rows_in] [model.rs:LayerRows::lands_in] [model.rs:LayerRows::accepts_drop] Assumes `Document` is immutable behind its `Arc`; `NodeKind::Compound` never reports `opens`; ruler guide rows appear only on layer nodes when `!layers_only` sorted by descending index before reverse-ordered art children and trailing `RowId::Spine`; `lands_in` prevents dropping into self/descendants or outside the isolated root; `accepts_drop` rejects mixed guide/art drops, `Spine` drops, and top-level drops while isolated or for guides.
- [rows.rs:takes] [rows.rs:full_layers] [rows.rs:drop_command] [rows.rs:art_drop] [rows.rs:select_commands] Group/Intertwine nodes accept only objects (and valid Intertwine members per `refused_member`); `full_layers` marks a layer full iff it has >= 1 editable art item and every such item is in `sel`; `RowId::Spine` accepts drops only at `LayerPosition::Before` (landing `After` the blend's first child); `art_drop` checks `(st.uid, st.reverts)`; guide/spine selections check `doc.guide_editable` / `doc.editable()`.
- [thumbs.rs:node_revision] [thumbs.rs:LayerThumbs::node] [thumbs.rs:weigh] [thumbs.rs:render] Keys thumbnail revisions by `(Arc::as_ptr(node) as usize, request.side)`; resolves only `LayerThumbKind::Pixels` with `RowId::Node(id)`; bounds UI-thread rendering by `LIGHT_THUMB_NODES=200`, `LIGHT_THUMB_ANCHORS=2000`, `MAX_THUMB_NESTING=8`, and `THUMB_COUNT_STEPS=20000`; and checks `cancel.is_cancelled()` in off-thread `ThumbRender::Later` jobs.

## Side Effects
- [cells.rs:TargetCircle::update] [cells.rs:SelectionSquare::update] [cells.rs:Cells::paint] [cells.rs:output] Start `PanelDrag::Appearance` / `ArtDrag` drags via `cx.start_drag`, paint target/selection shapes onto `PaintUi`, and push `"appearance.transfer"`, `Target`, and `SelectArt` entries.
- [controls.rs:menu_states] [controls.rs:run] [controls.rs:footer] [controls.rs:delete] [controls.rs:expand] [controls.rs:set_filter] Mutate `CommandStates`, run `"select.recall"` and `"layer.delete"` via `app.run`, open confirmation dialogs via `crate::dialogs::confirm::ask`, mutate `st.layers_open` and `app.ui.layers_ui.filter`, and append commands to `out`.
- [rows.rs:apply] [rows.rs:apply_toggle] [rows.rs:set_open] Dispatch layer, guide, select, undo, and UI commands via `app.run`, `crate::menus::invoke`, and `crate::panels::live_run`, and mutate `layers_open` directly.
- [thumbs.rs:layer_thumbnails] [thumbs.rs:link_thumbnails] [thumbs.rs:forget] [thumbs.rs:retain_open] [thumbs.rs:render] Store/evict thumbnails in `egui::Context` under `("vc-layer-thumbs", uid)` and `"vc-link-thumbs"`, mutate thread-local `RENDERER` for synchronous light renders or return off-thread render closures, and query `vectorcraft_doc::placed_document::read_cached`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
