# crates/ui-egui/src/addons/pathtools

## Overview
This directory implements the egui frontend panels, inspector sections, and live-preview modal dialogs for VectorCraft's Path Precision Tools (`addon.pathtools.*`) in `crates/ui-egui`. Each module bridges user-facing egui controls—using shared parameter dialog specifications (`Spec`, `dialogs::open`, `HostedParamDialog`), unit-aware numeric widgets, and translation macros—to engine commands (`app.run`, `LivePreview`, `menus::invoke`) and tool options (`tool.setOption`).

Specifically, `dashes.rs`, `set_corners.rs`, `tangent_circle.rs`, and `tangents.rs` define `Spec` forms with parameter mappers (`params`) and live-preview lifecycles for Divide into Dashes, Set Corners, Tangent Circle, and Common Tangents / Smooth Bridge. `tangent_circle_radius.rs` handles the held live-preview radius prompt (`tangent_circle::RADIUS_DIALOG`) for the interactive Tangent Circle tool. `corner.rs` and `shared_edge.rs` provide Anchor Inspector subsections (`section`) and menu entry points (`open`) that activate the Corner Tool and Shared Edge Merge Tool and reveal their docked panel, while `shape.rs` implements the standalone Parametric Shape panel (`ID = "parametricShape"`) for editing or converting parametric shapes.

## Interface
- [corner.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.cornerTool"
- [corner.rs:open] pub fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [corner.rs:selected_corners] pub(super) fn selected_corners(app: &VectorcraftApp) -> usize
- [corner.rs:section] pub(super) fn section(app: &mut VectorcraftApp, ui: &mut Ui)
- [dashes.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.divideDashes"
- [dashes.rs:SPEC] pub(crate) static SPEC: Spec
- [dashes.rs:params] pub(crate) fn params(fields: &DialogFields) -> Value
- [dashes.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [set_corners.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.cornerSet"
- [set_corners.rs:SPEC] pub(crate) static SPEC: Spec
- [set_corners.rs:params] pub(crate) fn params(fields: &DialogFields) -> Value
- [set_corners.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [shape.rs:ID] pub const ID: &str = "parametricShape"
- [shape.rs:target] pub(super) fn target(app: &VectorcraftApp) -> (Option<NodeId>, ParametricShape)
- [shape.rs:plain_selected] pub(super) fn plain_selected(app: &VectorcraftApp) -> bool
- [shape.rs:show] pub fn show(app: &mut VectorcraftApp, ui: &mut Ui)
- [shared_edge.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.sharedEdgeTool"
- [shared_edge.rs:open] pub fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [shared_edge.rs:section] pub(super) fn section(app: &mut VectorcraftApp, ui: &mut Ui)
- [tangent_circle.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.tangentCircle"
- [tangent_circle.rs:SPEC] pub(crate) static SPEC: Spec
- [tangent_circle.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [tangent_circle_radius.rs:KIND] pub const KIND: &str = tangent_circle::RADIUS_DIALOG
- [tangent_circle_radius.rs:Open] pub(crate) struct Open
- [tangent_circle_radius.rs:open] pub(crate) fn open(app: &mut VectorcraftApp, p: &Value)
- [tangent_circle_radius.rs:pump] pub(crate) fn pump(app: &mut VectorcraftApp, _ctx: &egui::Context)
- [tangents.rs:BRIDGE] pub const BRIDGE: &str = "addon.pathtools.bridge"
- [tangents.rs:SPEC] pub(crate) static SPEC: Spec
- [tangents.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [tangents.rs:open_connected] pub(crate) fn open_connected(app: &mut VectorcraftApp) -> Result<Value, String>

## Invariants
- [corner.rs:selected_corners] Counts `lc.corners_of(a).len()` when `selection.partial(id)` is non-empty, otherwise `lc.corners.len()`, summing over `selection.objects` with `LiveCorners`; returns `0` when no session is active.
- [corner.rs:section] Clamps corner radius edits to `0.0..=MAX_RADIUS` (falling back to `RADIUS`), falls back to `CornerKind::default()`, and enables Apply and Set Corners buttons only when `selected_corners(app) > 0`.
- [dashes.rs:DASHES] Dash length is bounded to `0.01..=1e6` pt (fallback `10.0`); [dashes.rs:GAPS] gap length is bounded to `0.0..=1e6` pt (fallback `0.0`); [dashes.rs:open] `removeGaps` is enabled only when `gap > 0.0` (`.enabled_above("gap", 0.0)`).
- [set_corners.rs:ANGLES] Corner angle range is `0.0..=180.0` degrees; [set_corners.rs:open] seeds `radius` and `kind` from `corner_tool` options (defaulting to `RADIUS` and `"round"`), clamps `minAngle` to `0.0..=maxAngle` and `maxAngle` to `minAngle..=180.0`.
- [shape.rs:selected] Matches only when `st.selection.objects` contains a single node readable as a `ParametricShape`; [shape.rs:target] falls back to a `100.0 x 100.0` `ShapeKind::Polygon` at `Point::ZERO` with `tool_options_of(tool::ID)`.
- [shape.rs:plain_selected] True only when the active selection is non-empty and `selected(app)` is `None`.
- [shape.rs:set] Attaches `"reference": app.ui.transform_panel.reference_point` when setting `width` or `height` unless `anchors_selected(app)` is true.
- [shape.rs:show] Shows an empty state when `app.session.active().is_none()`; bounds `Count` to `MIN_COUNT..=MAX_COUNT` when `s.kind.counted()`, `W`/`H` to `MIN_SIZE..=MAX_SIZE`, kind-specific `a`/`b` to `r.min * 100.0..=r.max * 100.0` (percent), `Corner Radius` to `0.0..=MAX_SIZE` when `s.kind.rounds()`, and enables Convert only when `plain_selected(app)` is true.
- [shared_edge.rs:section] Bounds `Diameter` to `DIAMETER_RANGE.0..=DIAMETER_RANGE.1` (default `DIAMETER`) and `Coincidence` to `0.0..=MAX_COINCIDENCE` (default `COINCIDENCE`).
- [tangent_circle.rs:RADII] Radius is bounded to `0.01..=1e6` pt; [tangent_circle.rs:open] captures `twoShapes` (`selection.objects.len() == 2`) at open and enables the `radius` row and emits `"radius"` in `params` only when `twoShapes` is true.
- [tangent_circle.rs:MAX_CIRCLES] Caps the `circle` choice list at `MAX_CIRCLES` (64), and [tangent_circle.rs:found] resets `found` to `0` and `circle` to `"0"` on preview error.
- [tangent_circle_radius.rs:radius] Valid radius must satisfy `tangent_circle::RADIUS_RANGE` (`in_range`) or equal the click-found radius in `open.click`; otherwise returns `Err(RADIUS_RANGE)`.
- [tangent_circle_radius.rs:circle] Circle lookup requires active document `uid == open.doc`, `tangent_circle::segments_unchanged(doc, &open.click)`, and `tangent_circle::radius_circle(&open.click, r)` returning `Some(...)`; `open.tried` caches only the last exact `*tried == r` lookup.
- [tangent_circle_radius.rs:take_preview] Returns the stored `LivePreview` only when `open.shown_in == active_uid(app)`, avoiding rolling back another document's interaction.
- [tangent_circle_radius.rs:ok] Restores `open` into `app.addon_dialogs.tangent_radius` and returns `Err` if `circle` or `preview.commit` fails; updates `tangent_circle::ID`'s `"radius"` option only when `autoUpdateDefault == true` and `in_range(r)`.
- [tangents.rs:RADII] Bounds `radius` to `1.0..=1000.0` (%); [tangents.rs:GAPS] `gap` to `0.0..=1000.0` (pt); [tangents.rs:REACHES] `reach` to `0.0..=10000.0` (pt).
- [tangents.rs:open_with] Captures `many` once at open (`members(&doc.doc, &doc.selection.objects) > 2`, expanding non-clipping groups and deduplicating by `NodeId`); resets `sides` to `"straight"` when `tangents` changes and disables `connect` when `sides != "straight"`.
- [tangents.rs:params] Emits curved bridge parameters (`curved: true`, `reach`, `keepOriginals`, and `gap` or `radius`) iff `curved(fields)` (`tangents == "external" && sides == "curved"`); otherwise emits `tangents`, `centerline`, `connect`.

## Side Effects
- [corner.rs:open] Selects `corner_tool::ID` via `app.try_select_tool(ID)` and reveals panel `super::ID` via `crate::panel_docking::reveal_panel`.
- [corner.rs:section] Executes `tool.setOption` for `corner_tool::ID`, `addon.pathtools.cornerSet`, or invokes `super::set_corners::COMMAND` via `crate::menus::invoke`.
- [dashes.rs:open] Opens a live-preview `ParamDialog` via `crate::addons::dialogs::open` targeting `addon.pathtools.divideDashes`.
- [set_corners.rs:open] Opens a live-preview `ParamDialog` via `crate::addons::dialogs::open` targeting `addon.pathtools.cornerSet`.
- [shape.rs:show] Executes `addon.pathtools.shape.set` via `apply_event` when editing a parametric shape, `tool.setOption` for `tool::ID` otherwise, and `addon.pathtools.shape.convert` on Convert.
- [shared_edge.rs:open] Selects `shared_edge::ID` via `app.try_select_tool(ID)` and reveals panel `super::ID` via `crate::panel_docking::reveal_panel`.
- [shared_edge.rs:section] Executes `tool.setOption` for `shared_edge::ID` and `addon.pathtools.movePointsTogether`.
- [tangent_circle.rs:found] / [tangent_circle.rs:open] Opens a live-preview `ParamDialog` targeting `addon.pathtools.tangentCircle` and mutates `HostedParamDialog` fields `"found"` and `"circle"`.
- [tangent_circle_radius.rs:open] / [tangent_circle_radius.rs:pump] / [tangent_circle_radius.rs:ok] Cancels/replaces `app.addon_dialogs.tangent_radius`, opens a held `HostedParamDialog` via `open_held_with`, runs/commits `LivePreview` for `"shape.circleThroughPoints"`, updates hosted dialog notes/readiness, and conditionally runs `tool.setOption`.
- [tangents.rs:open] / [tangents.rs:open_connected] Opens a live-preview `ParamDialog` targeting `addon.pathtools.commonTangents`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
