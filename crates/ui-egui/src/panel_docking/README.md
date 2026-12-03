# crates/ui-egui/src/panel_docking

## Overview
`crates/ui-egui/src/panel_docking` implements two auxiliary panel-docking command handlers for `vectorcraft-ui-egui`: edge-peeking hidden docked panels (`peek.rs`) and cycling panel display sizes (`sizes.rs`).

`peek.rs` resolves which non-rail panels are docked on the left or right side of the canvas (`edge_panels`) and handles `window.panels.peek` by requesting a `ChromeToggle::Reveal` on `egui::ViewportId::ROOT` while panels are hidden via Tab or Shift+Tab. `sizes.rs` maps supported panels (`align`, `attributes`, `character`, `color`, `flattener_preview`, `gradient`, `info`, `paragraph`, `stroke`, `transform`, `transparency`) to their hide-options and hide-thumbnails flags and implements `window.panel.cycleOptions`, stepping from largest to smallest and wrapping back to largest.

## Interface
- [peek.rs:Edge] `pub(crate) enum Edge { Left, Right }` with `pub(super) fn id(self) -> &'static str` and `pub(super) fn of_reveal(edge: RevealEdge) -> Option<Edge>`
- [peek.rs:edge_panels] `pub(crate) fn edge_panels(layout: &Layout<String>, edge: Edge) -> Vec<String>`
- [peek.rs:command] `pub(super) fn command(app: &mut VectorcraftApp, params: &Value) -> Result<Value, String>`
- [sizes.rs:has_sizes] `pub(crate) fn has_sizes(panel: &str) -> bool`
- [sizes.rs:command] `pub(crate) fn command(app: &mut VectorcraftApp, params: &Value) -> Result<Value, String>`

## Invariants
- [peek.rs:Edge::of_reveal] Maps only `RevealEdge::Start` (`Edge::Left`) and `RevealEdge::End` (`Edge::Right`), returning `None` for other shell edges.
- [peek.rs:edge_panels] Collects panels from `super::edge_columns(layout, edge.dock())` plus side-by-side (`Axis::X`) split subtrees opposite `CANVAS` on `edge`, deduplicating IDs and retaining only `!super::is_rail(p)`.
- [peek.rs:command] Rejects `side` values other than omitted/`Null`/`"left"`/`"right"`, rejects when `app.ui.screen_mode >= 3` (Presentation Mode) or `super::panels_shown(app)` is `true`, and rejects when `edge_panels(super::layout_of(&app.ui), edge).is_empty()`.
- [sizes.rs:PANELS] Defines display sizes largest-first (`OPTIONS` `[false]`, `[true]`, or `transparency`'s `[false, false]`, `[false, true]`, `[true, true]`) for `align`, `attributes`, `character`, `color`, `crate::panels::flattener_preview::ID`, `gradient`, `info`, `paragraph`, `stroke`, `transform`, and `transparency`.
- [sizes.rs:command] Returns `Err` without mutating state when `super::normalize(raw)` or `sizes_of(panel)` is `None`, and computes `current(app, sizes).map_or(0, |i| (i + 1) % sizes.sizes.len())` so unrecognized part combinations reset to size `0` (largest).

## Side Effects
- [peek.rs:command] Clears `app.ui.open_panel = None` when dismissing an open reveal (`edge.is_none()` while `chrome_state(&ctx, ViewportId::ROOT).revealed.is_some()`), and dispatches `request_chrome_toggle(&ctx, egui::ViewportId::ROOT, ChromeToggle::Reveal(...))`.
- [sizes.rs:set_hidden] Mutates panel part visibility via `crate::panels::set_part_hidden` or directly updates `app.ui.color_panel.hide_options`, `app.ui.info_hide_options`, or `app.ui.flattener_preview.show_options`.
- [sizes.rs:command] Calls `ctx.request_repaint()` when `app.ui_ctx` is `Some`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
