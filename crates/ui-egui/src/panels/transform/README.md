# crates/ui-egui/src/panels/transform

## Overview
`crates/ui-egui/src/panels/transform` contains `shape.rs`, which renders the shared Live Shape Properties controls (Rectangle, Polygon, Ellipse, and Line properties) reused across the Transform panel, Properties panel, and Contextual Task Bar. It computes shared live-shape angles, renders length/degree/corner/pie/polygon fields and toggles, and dispatches `object.setLiveShape` commands for both discrete edits and live slider previews.

## Interface
- [shape.rs:live_shape_rows] `pub(crate) fn live_shape_rows(app: &mut VectorcraftApp, ui: &mut Ui, n: &Node, live: &LiveShape, headed: bool) -> bool` — renders Rectangle, Polygon, Ellipse, or Line live-shape controls; returns `false` without drawing for unsupported shapes or mixed non-line selections

## Invariants
- [shape.rs:live_shape_rows] [shape.rs:line_rows] [shape.rs:only_lines_selected] Renders `Line Properties:` only when selection is non-empty and every selected object is a `NodeKind::Path` with `LiveShape::Line`, returning `false` otherwise.
- [shape.rs:shared_shape_angle] Caches shared angle on `app.canvas.shape_angle` keyed by `(st.uid, st.revision, std::mem::discriminant(live))`, considers angles equal within `1e-9` degrees modulo `360.0` (`rem_euclid(360.0)`), and returns `None` (blank field) when selected shapes of that kind differ.
- [shape.rs:sides_row] [shape.rs:SIDES_SLIDER] Restricts the Sides `NumberField` to `3.0..=1000.0` (0 decimals) and clamps the slider to `SIDES_SLIDER` (`3.0..=20.0`, step `1.0`) while reporting the actual `sides` count via `value_text`.
- [shape.rs:polygon_rows] Computes polygon side length using `(*sides).max(3)` and enables `Make Sides Equal` only when `!live.polygon_sides_equal()`.
- [shape.rs:pie_rows] Passes `"constrainPie": true` in `object.setLiveShape` params only when `app.ui.constrain_pie_angle` is true.

## Side Effects
- [shape.rs:shared_shape_angle] Writes `(key, angle)` into `app.canvas.shape_angle`.
- [shape.rs:pie_rows] Mutates `app.ui.constrain_pie_angle` via `link_toggle`.
- [shape.rs:set_live_shape] [shape.rs:sides_row] Dispatch `"object.setLiveShape"` via `app.run` (for `EditPath::Scope`) and `crate::panels::live_run` (for the `Sides` slider `EditPath::Preview`), reporting errors to `app.status`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
