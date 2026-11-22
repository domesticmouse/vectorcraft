# crates/ui-egui/src/panel_docking

## Overview
`crates/ui-egui/src/panel_docking` implements two auxiliary panel-docking behaviors for the egui frontend: temporary edge-peeking of hidden docked panels (`peek.rs`) and cycling a panel's option/thumbnail display sizes (`sizes.rs`).

`peek.rs` lets users temporarily reveal docked panels on the left or right edge of the dock area when panels are hidden (`!app.ui.dock && app.ui.screen_mode < 3`), either by dwelling the pointer in a 6px edge band for 0.3s or via the `window.panels.peek` command. While peeked panels are shown, `canvas` preserves the canvas's full hidden-panel geometry and clips drawing/input to the uncovered region so artwork does not shift, and `update` keeps panels open while hovered, pressed, or blocked by a popup/flyout/modal before hiding them after a 0.3s grace period. `sizes.rs` maps supported panels (`align`, `attributes`, `character`, `color`, `flattener_preview`, `gradient`, `info`, `paragraph`, `stroke`, `transform`, `transparency`) to their hide-options/hide-thumbnails state flags, exposes `window.panel.cycleOptions` to step from largest to smallest and wrap back to largest, and renders the double-triangle header control (`button`) that dispatches that command.

## Interface
- [peek.rs:EDGE] pub(crate) const EDGE: f32 = 6.0 — edge trigger band width in logical pixels
- [peek.rs:DELAY] pub(crate) const DELAY: f64 = 0.3 — pointer hover dwell time in seconds before showing panels
- [peek.rs:GRACE] pub(crate) const GRACE: f64 = 0.3 — pointer leave grace period in seconds before hiding panels
- [peek.rs:Edge] pub(crate) enum Edge { Left, Right } — side of the canvas
- [peek.rs:State] pub(crate) struct State (implements Default) — session runtime state for edge-peeked panels
- [peek.rs:edge_panels] pub(crate) fn edge_panels(layout: &Layout<String>, edge: Edge) -> Vec<String> — docked panel IDs on `edge`'s side of the canvas
- [peek.rs:update] pub(super) fn update(app: &mut VectorcraftApp, ctx: &egui::Context, area: egui::Rect, layout: &Layout<String>, blocked: bool) -> Option<Edge>
- [peek.rs:shown] pub(super) fn shown(app: &VectorcraftApp) -> Option<&'static str> — active peek edge ID ("left" or "right")
- [peek.rs:canvas] pub(super) fn canvas(app: &mut VectorcraftApp, ui: &mut egui::Ui, draw: impl FnOnce(&mut VectorcraftApp, &mut egui::Ui))
- [peek.rs:command] pub(super) fn command(app: &mut VectorcraftApp, params: &Value) -> Result<Value, String> — `window.panels.peek` command handler
- [sizes.rs:CELL] pub(crate) const CELL: f32 = 20.0 — width of the cycle-sizes button cell in a group header
- [sizes.rs:has_sizes] pub(crate) fn has_sizes(panel: &str) -> bool — whether `panel` defines display sizes
- [sizes.rs:command] pub(crate) fn command(app: &mut VectorcraftApp, params: &Value) -> Result<Value, String> — `window.panel.cycleOptions` command handler
- [sizes.rs:button] pub(crate) fn button(app: &mut VectorcraftApp, ui: &mut egui::Ui, cell: egui::Rect, panel: &str) — renders and handles clicks on the double-triangle display-size cycler

## Invariants
- [peek.rs:edge_panels] Split tree walk is bounded by `depth > 2 * craft_ui::docking::MAX_PANELS` and filters out `CANVAS` from returned panel lists.
- [peek.rs:update] Edge peek is active only when `!app.ui.dock && app.ui.screen_mode < 3`; otherwise `resting`, `shown`, and `uncovered` are cleared and `None` is returned.
- [peek.rs:update] Shown panels are immediately cleared if `edge_panels(layout, shown.edge).is_empty()`.
- [peek.rs:update] Edge dwell requires `!down && !blocked && !edge_panels(layout, *e).is_empty()`, pointer inside `area` and outside the docked Tools panel rect (`tools`), and elapsed time `>= DELAY`; shown panels remain open while `over || down || blocked || flyout` and hide when `now - left >= GRACE`.
- [peek.rs:canvas] Only draws into a full-size child `egui::Ui` when `full != uncovered && full.is_positive()`, intersecting `clip_rect` with `uncovered` so the canvas does not overflow or accept input behind peeked panels.
- [peek.rs:command] Rejects with `Err` if `side` is not `Null`/omitted/`"left"`/`"right"`, if `app.ui.screen_mode >= 3` (Presentation Mode), if `app.ui.dock` is true, or if `edge_panels` on the requested side is empty.
- [sizes.rs:PANELS] Each panel's display sizes are ordered largest-first (`OPTIONS` `[false]`, `[true]`, or `transparency`'s `[false, false]`, `[false, true]`, `[true, true]`).
- [sizes.rs:command] Returns `Err` without changing state if `super::normalize(raw)` is `None`, `sizes_of(panel)` is `None`, or `app.ui_ctx` is `None`.
- [sizes.rs:command] Computes next size as `current(app, &ctx, sizes).map_or(0, |i| (i + 1) % sizes.sizes.len())`, resetting to size `0` (largest) if the current part flags match no defined size.
- [sizes.rs:button] Returns early without creating an interaction or painting if `!rect.is_positive()`.

## Side Effects
- [peek.rs:update] Mutates `app.dock_rt.peek`, clears `app.ui.open_panel = None` when the grace period expires, calls `ctx.request_repaint_after_secs(...)` for delay/grace timers, reads temp egui data at `crate::toolbar::docked_rect_id()`, and paints a foreground indicator strip via `ctx.layer_painter(layer).rect_filled(...)`.
- [peek.rs:canvas] Updates `app.dock_rt.peek.canvas` and `app.dock_rt.peek.uncovered` and draws the canvas via `draw`.
- [peek.rs:command] Mutates `app.dock_rt.peek` (`resting`, `shown`, `uncovered`) and sets `app.ui.open_panel = None` when dismissing shown panels.
- [sizes.rs:set_hidden] Mutates egui panel state via `crate::panels::set_pstate` or mutates `app.ui.color_hide_options` / `app.ui.flattener_preview.show_options`.
- [sizes.rs:command] Calls `ctx.request_repaint()` after updating panel visibility flags.
- [sizes.rs:button] Draws two convex polygons onto `ui.painter()`, registers an egui `Button` widget, and on click calls `app.run("window.panel.cycleOptions", ...)` writing any error string to `app.ui.status`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
