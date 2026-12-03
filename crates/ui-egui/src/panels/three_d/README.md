# crates/ui-egui/src/panels/three_d

## Overview
`crates/ui-egui/src/panels/three_d` contains `handles.rs`, which implements the interactive canvas handles for mapped graphics when the 3D and Materials panel is open on its Materials page. It computes visible handle locations from the active object's `GraphicFrame` (cached per revision), renders circular handles via `craft::ui::contract::Component`, and translates pointer drags into live preview and single-undo-step `MappedGraphic` position updates.

## Interface
- [handles.rs:FrameKey] `pub(crate) type FrameKey = (u64, u64, u64, Option<usize>, usize)` — cache key `(uid, revision, node_id, fill_or_stroke_item, effect_index)`
- [handles.rs:graphic_handles] `pub(super) fn graphic_handles(app: &mut VectorcraftApp) -> Option<Handles>` — resolves the cached `GraphicFrame`, mapped graphics list, and visible handle positions
- [handles.rs:moved_to] `pub(super) fn moved_to(g: &MappedGraphic, x: f64, y: f64) -> Option<(f64, f64)>` — rounds drag offset to 0.1 pt and filters out stationary/unchanged coordinates
- [handles.rs:GraphicHandlesStyle] `pub(super) struct GraphicHandlesStyle` — `ComponentStyle` holding accent `ink` and panel surface `edge` colors
- [handles.rs:GraphicHandlesOutput] `pub(super) struct GraphicHandlesOutput` — `Outcome` carrying `egui::Response` and `Option<HandleEdit>`
- [handles.rs:GraphicHandles] `pub(super) struct GraphicHandles<'a>` — canvas `Component` painting handles and tracking drag presses
- [handles.rs:show] `pub(crate) fn show(app: &mut VectorcraftApp, ui: &mut Ui, space: &CanvasSpace)` — renders handles over the canvas and applies grab/drag/end edits

## Invariants
- [handles.rs:graphic_handles] Returns `None` unless `app.three_d.page == "materials"`, `crate::panel_docking::visible(app, super::ID)` is true, the first selected node has a 3D `Target` whose fill/stroke item (if any) is visible, no selected node has `vectorcraft_effects::graphics_reshaped_after`, `mapped_graphics` is non-empty, and all selected objects share the exact same `mapped_graphics` list.
- [handles.rs:graphic_handles] Reuses `app.three_d.frames` when `FrameKey` matches and includes only graphics whose `GraphicFrame::handle` reports `seen == true`.
- [handles.rs:GraphicHandles] Uses `HANDLE_REACH` (`8.0` screen pt) hit circles; grabs only on `PointerButton::Primary`; and terminates active grabs (`HandleEdit::End`) on `PressPhase::Cancel` or whenever `held.owner != self.owner` (document UID or selection IDs changed).
- [handles.rs:moved_to] Rounds `(x, y)` to 0.1 pt and returns `None` when `(x - g.x).abs() < 1e-6 && (y - g.y).abs() < 1e-6` or the rounded pair equals `(g.x, g.y)`, so plain handle clicks emit no undo step.
- [handles.rs:show] Disables handle interaction while `egui::Key::Space` is held or `app.session.tool_id()` is `"hand"`, `"zoom"`, or `"rotateView"`, and sends `send(app, Map::new(), Live::Released)` when `graphic_handles(app)` returns `None`.

## Side Effects
- [handles.rs:graphic_handles] Populates `app.three_d.frames` on cache miss.
- [handles.rs:GraphicHandles] Reads/mutates `cx.press_slot::<Held>()`, paints handle circles (`SELECTED_RADIUS` 6.0 / `RADIUS` 4.5) into `PaintUi`, and exposes AccessKit `Role::BUTTON` nodes.
- [handles.rs:show] Updates the active graphic selection via `super::set_selected_graphic` on grab and dispatches live/committed `GRAPHICS` updates via `super::send`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
