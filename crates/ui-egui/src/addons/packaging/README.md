# crates/ui-egui/src/addons/packaging

## Overview
The `crates/ui-egui/src/addons/packaging` directory contains `preview.rs`, which implements the Fold Preview add-on panel (`ID = "foldPreview"`) in the egui frontend. It visualizes a document's die-cut/fold blank folded in 3D using `vectorcraft_three_d::fold::{fold, pick}` and `vectorcraft_three_d::fold::raster::render`, displaying the document artwork on the outside of each panel and a configurable board inside color on the back.

Architecturally, the module separates persistent user/automation settings (`Settings` in `app.ui.fold_preview`, exposed via `command` for `ui.foldPreview`) from cached rendering state (`View` in `app.addon_panels.fold_view`). Document blanks, folded geometry, print rasters, and uploaded GPU textures in `egui::TextureStore` are incrementally memoized by document `(uid, revision)` and parameter keys, while full-document print rasterization (`vectorcraft_render::Renderer::new().render_region_with` with `print_hidden` layers excluded) is debounced via `Settle` and offloaded to a 1-lane `JobQueue` (`"fold-print"`) when host worker lanes are available. The panel provides toolbar controls (view presets, inside color/swatch selector, fold-line visibility toggle, reset, perspective), fold/zoom sliders, status diagnostics for unclosed joints or panel collisions, and direct pointer/scroll/keyboard camera and base-panel interaction.

## Interface
- [preview.rs:ID] pub const ID: &str = "foldPreview"
- [preview.rs:VIEWS] pub const VIEWS: [(&str, &str, f64, f64); 7] defining view presets ("front", "back", "left", "right", "top", "bottom", "threeQuarter") with (label, id, rotate_x, rotate_y)
- [preview.rs:FoldPreviewWords] pub struct FoldPreviewWords (i18n word set generated via `craft::ui::words!`)
- [preview.rs:Settings] pub struct Settings (Serialize/Deserialize camelCase, Default) storing `amount`, `rotate_x`, `rotate_y`, `zoom`, `pan`, `perspective`, `inside`, `show_fold_lines`, and `base`
- [preview.rs:View] pub(crate) struct View (Default) holding cached blanks, folded geometry, print raster, shown image/fold/rect, drawn key, frame timings, and background print queue
- [preview.rs:command] pub(crate) fn command(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String> handling `ui.foldPreview` updates and returning `Settings` plus frame metrics
- [preview.rs:show] pub fn show(app: &mut VectorcraftApp, ui: &mut Ui) rendering the Fold Preview panel UI, interactive 3D viewport, status lines, and sliders

## Invariants
- [preview.rs:Settings::clamped] Clamps `amount` to `0.0..=1.0`, `zoom` to `0.1..=8.0`, and `perspective` to `0.0..=160.0` (falling back to defaults when non-finite), wraps `rotate_x`/`rotate_y` into `-180.0..=180.0`, replaces non-finite `pan` coordinates with `0.0`, and drops non-finite `base` coordinates.
- [preview.rs:wrapped] Normalizes finite angles into `[-180.0, 180.0)` and returns `0.0` for non-finite inputs.
- [preview.rs:command] Validates all parameters before mutating `app.ui.fold_preview` (`amount` in `0.0..=1.0`, `view` in `VIEWS`, `rotateX`/`rotateY` in `-180.0..=180.0`, `zoom` in `0.1..=8.0`, `perspective` in `0.0..=160.0`, `inside` empty/`solid` swatch/`#rrggbb` hex, `showFoldLines` bool, `base` null or finite `[x, y]` inside a panel via `pick`), returning `Err(String)` with no state changes on invalid input; resets `pan` to `[0.0, 0.0]` when non-null `view` or `zoom` is set.
- [preview.rs:percent_slider] Clamps modified slider values to `*range.start()..=*range.end()`.
- [preview.rs:FoldView::update] Clamps scroll `zoom` to `0.1..=8.0` and wraps drag/arrow rotation via `wrapped()`.
- [preview.rs:print_region] Requires panel union bounds inflated by `1.0` to have positive finite width and height.
- [preview.rs:print_size] Scales `print_region` longest side to `PRINT_SIDE` (`2048.0`) and clamps width and height to `1..=MAX_SIDE`.
- [preview.rs:FoldView::paint] Scales `pixels_per_point` down when `w * h * ppp^2 > MAX_PIXELS` or side exceeds `MAX_SIDE`, and clamps rendered width and height to `1..=MAX_SIDE`.
- [preview.rs:FoldView::camera] Floors bounding radius at `1e-6` and, when `perspective > 0.0`, caps fit at `focal / (2.0 * radius)` so the folded blank stays in front of the camera at zoom `1.0`.
- [preview.rs:FoldView::pick] Only resolves a panel hit when `shown.fold` matches `folding.key` on `(uid, revision, blank)`.
- [preview.rs:View::print_for] Reuses a cached print only when `(uid, fold_lines, region)` matches the requested `PrintKey`.
- [preview.rs:View::update_print] Waits for `settle.settled(...)` before queueing a new print job when a print for the same `uid` already exists.

## Side Effects
- [preview.rs:print_queue] Allocates a 1-lane `JobQueue` (`"fold-print"`) on the host shared job pool (or `default_jobs`) with a `Wake` callback that calls `ctx.request_repaint()`.
- [preview.rs:View::blanks] Evaluates `vectorcraft_engine::cmd::fold_source` and mutates `self.blanks`.
- [preview.rs:View::fold] Evaluates `vectorcraft_three_d::fold::fold` and mutates `self.folded`.
- [preview.rs:View::update_print] Lazily initializes `self.prints` `JobQueue`; executes jobs inline when `default_lanes() == 0` and requests repaint via `ui.ctx().request_repaint()`; drains finished jobs into `self.print` and clears `self.pending`; cancels prior queued jobs via `reprioritize(|_, _| None)` and submits background `vectorcraft_render::Renderer::new().render_region_with` jobs on `Priority::VISIBLE`, updating `self.pending`.
- [preview.rs:View::keep] Mutates `self.shown` and `self.frame`.
- [preview.rs:command] Mutates `app.ui.fold_preview`, invokes `crate::panel_docking::reveal_panel(app, ID)`, and requests a UI repaint via `app.ui_ctx`.
- [preview.rs:show] Renders egui widgets, advances `app.addon_panels.fold_view`, and writes updated settings back to `app.ui.fold_preview`.
- [preview.rs:FoldView::paint] Renders 3D raster via `vectorcraft_three_d::fold::raster::render`, uploads/reuses GPU texture `"fold-preview"` in `egui::TextureStore` (slot 0) keyed by `DrawKey::revision()`, paints onto `PaintUi`, and updates `self.drawn`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
