# crates/ui-egui/src/addons/packaging

## Overview
The `crates/ui-egui/src/addons/packaging` directory contains `preview.rs`, which implements the Fold Preview add-on panel (`ID = "foldPreview"`) in the egui frontend. It visualizes a document's die-cut/fold blank folded in 3D using `vectorcraft_three_d::fold::{fold, pick}` and `vectorcraft_three_d::fold::raster::render`, displaying the document artwork on the outside of each panel and a configurable board inside color on the back.

Architecturally, the module separates persistent user/automation settings (`Settings` in `app.ui.fold_preview`, exposed via `command` for `ui.foldPreview`) from per-frame rendering caches (`Cache` in thread-local `CACHE`). Document blanks, folded geometry, print rasters, and uploaded egui textures are incrementally memoized by document `(uid, revision)` and parameter keys, while full-document print rasterization (`vectorcraft_render::Renderer::render_region_with` with `print_hidden` layers excluded) is debounced via `Settle` and offloaded to a `ThumbWorker` background thread when available. The panel provides toolbar controls (view presets, inside color/swatch selector, fold-line visibility toggle, reset, perspective), fold/zoom sliders, status diagnostics for unclosed joints or panel collisions, and direct pointer/scroll/keyboard camera and base-panel interaction.

## Interface
- [preview.rs:ID] pub const ID: &str = "foldPreview"
- [preview.rs:VIEWS] pub const VIEWS: [(&str, &str, f64, f64); 7] defining view presets ("front", "back", "left", "right", "top", "bottom", "threeQuarter") with (label, id, rotate_x, rotate_y)
- [preview.rs:Settings] pub struct Settings (Serialize/Deserialize camelCase, Default) storing amount, rotate_x, rotate_y, zoom, pan, perspective, inside, show_fold_lines, and base
- [preview.rs:command] pub(crate) fn command(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String> handling ui.foldPreview updates and returning Settings plus frame metrics
- [preview.rs:show] pub fn show(app: &mut VectorcraftApp, ui: &mut Ui) rendering the Fold Preview panel UI, interactive 3D viewport, status lines, and sliders
- [preview.rs:prints_rendered] #[cfg(test)] pub(crate) fn prints_rendered() -> u64
- [preview.rs:last_image] #[cfg(test)] pub(crate) fn last_image() -> Option<Image>
- [preview.rs:work_done] #[cfg(test)] pub(crate) fn work_done() -> (u64, u64) returning (folds, renders)
- [preview.rs:last_rect] #[cfg(test)] pub(crate) fn last_rect() -> Option<Rect>

## Invariants
- [preview.rs:Settings::clamped] Clamps amount to 0.0..=1.0, zoom to 0.1..=8.0, and perspective to 0.0..=160.0 (falling back to defaults when non-finite), wraps rotate_x/rotate_y into [-180.0, 180.0], replaces non-finite pan coordinates with 0.0, and filters out non-finite base coordinates
- [preview.rs:wrapped] Normalizes finite angles into [-180.0, 180.0) and returns 0.0 for non-finite inputs
- [preview.rs:command] Validates all fields (range bounds, valid VIEWS id, valid inside color/swatch, boolean showFoldLines, finite 2D base point inside a panel via pick) before mutating app.ui.fold_preview, returning Err(String) with no state changes on invalid input; resets pan to [0.0; 2] when non-null view or zoom is set
- [preview.rs:sliders] Clamps slider-edited amount to 0.0..=1.0 and zoom to 0.1..=8.0
- [preview.rs:interact] Clamps scroll zoom to 0.1..=8.0, wraps drag/arrow rotation via wrapped, and restricts double-click panel picking via Image::panel_at to frames whose drawn DrawKey matches the current (uid, revision, blank_index)
- [preview.rs:print_size] Scales print_region longest side to PRINT_SIDE (2048.0) and clamps width and height to 1..=MAX_SIDE
- [preview.rs:draw] Clamps viewport raster width and height to 1..=MAX_SIDE and scales pixels_per_point so w * h * ppp^2 <= MAX_PIXELS; when perspective > 0.0, caps fit to focal / (2.0 * radius.max(1e-6)) so the folded blank stays in front of the camera at zoom 1.0
- [preview.rs:Cache::print_for] Reuses a cached Print across document revisions only when (uid, fold_lines, region) match the requested PrintKey
- [preview.rs:Cache::fold] Folds blanks with fixed TOLERANCE (0.1) and memoizes by (uid, revision, blank_index, base_panel, amount.to_bits())
- [preview.rs:show] Allocates a viewport of at least 64.0 x 64.0 points

## Side Effects
- [preview.rs:CACHE] Maintains thread-local TexCache<Cache> holding cached blanks, Folded geometry, Print rasters, DrawKey, Image/Rect pick data, Frame timing stats, egui TextureHandle, and fold/render/print counters
- [preview.rs:RENDERER] Lazily initializes a thread-local RefCell<vectorcraft_render::Renderer> used for synchronous print rasterization fallback
- [preview.rs:Cache::update_print] Spawns a background ThumbWorker thread ("fold-preview") via ThumbWorker::spawn and submits off-thread render_region_with tasks
- [preview.rs:draw] Allocates or updates the GPU texture "fold-preview" via ui.ctx().load_texture and TextureHandle::set, and paints into the egui Ui
- [preview.rs:command] Mutates app.ui.fold_preview, invokes crate::panel_docking::reveal_panel(app, ID), and requests a UI repaint via app.ui_ctx
- [preview.rs:interact] Mutates app.ui.fold_preview on pointer/scroll/key/double-click interactions, calls response.request_focus(), locks arrow-key focus filtering in egui memory (ui.memory_mut), and consumes arrow-key inputs (ui.input_mut)

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
