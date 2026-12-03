# crates/render/src/renderer

## Overview
`crates/render/src/renderer` houses the core `Renderer` drawing and caching pipelines on top of `vello_cpu`: `images.rs` manages raster image pixmap lookup, color adjustments, tinting, distorted frames, and per-tile viewport window rendering; `nodes.rs` handles document tree traversal, bounds/clip/symbol/plugin cache invalidation, viewport culling, isolation paths, opacity masks, and knockout groups; `paint.rs` handles shape fills, hairlines, strokes (including arrowheads and inside/outside alignment), path-gradient slicing, tolerance-bucketed outline caching, viewport stroke cropping, and translation-reuse for moved paths; `text.rs` handles text layout caching (`text_geom_of`), symbol/9-slice/inline/COLR art placement (`placed_art`, `sliced_art`), standard and outline text rendering (`draw_text_geom`), and offscreen pixel-edge anti-aliasing (`None`, `Crisp`, `Strong`) via `draw_type_edges` and `draw_type_pixels`.

## Interface
- [images.rs:image_tint] pub(super) fn image_tint(doc: &Document, n: &Node, ink: Ink) -> Option<[u8; 3]>
- [images.rs:Renderer::shows_outline_images] pub(crate) fn shows_outline_images(&self, f: &Frame) -> bool
- [images.rs:Renderer::cross_linked_image] pub(crate) fn cross_linked_image(&mut self, ctx: &mut RenderContext, f: &Frame, n: &Node)
- [images.rs:Renderer::draw_crossed_box] pub(crate) fn draw_crossed_box(&mut self, ctx: &mut RenderContext, f: &Frame, q: [Point; 4])
- [images.rs:Renderer::draw_image] pub(crate) fn draw_image(&mut self, ctx: &mut RenderContext, f: &Frame, im: &vectorcraft_doc::ImageObject, tint: Option<[u8; 3]>)
- [images.rs:Renderer::draw_distorted_frame] pub(crate) fn draw_distorted_frame(&mut self, ctx: &mut RenderContext, f: &Frame, n: &Arc<Node>, cache: bool)
- [images.rs:Renderer::draw_image_in] pub(super) fn draw_image_in(&mut self, ctx: &mut RenderContext, f: &Frame, im: &vectorcraft_doc::ImageObject, area: Option<&(BezPath, FillRule)>, tint: Option<[u8; 3]>, pixelated: bool)
- [images.rs:Renderer::adjusted_image] pub(crate) fn adjusted_image(&mut self, key: &str, derived: String, hash: u64, map: &vectorcraft_effects::ColorMap)
- [images.rs:Renderer::image_pixmap] pub(crate) fn image_pixmap(&mut self, doc: &Document, key: &str, own: Option<&vectorcraft_doc::ImageBlob>, grey: bool, touch: bool) -> Option<(images::ImageKey, Arc<Pixmap>)>
- [nodes.rs:Renderer::bounds_of] pub(crate) fn bounds_of(&mut self, symbols: &SymbolBoxes, a: &Arc<Node>) -> Option<Rect>
- [nodes.rs:Renderer::frame_bounds_of] pub(crate) fn frame_bounds_of(&mut self, f: &Frame, a: &Arc<Node>) -> Option<Rect>
- [nodes.rs:Renderer::check_symbols] pub(crate) fn check_symbols(&mut self, doc: &Document)
- [nodes.rs:Renderer::layer_mode] pub(crate) fn layer_mode(&self, f: &Frame) -> LayerMode
- [nodes.rs:Renderer::cross_placed] pub(crate) fn cross_placed(&self, f: &Frame) -> InMode
- [nodes.rs:Renderer::check_plugins] pub(crate) fn check_plugins(&mut self, doc: &Document)
- [nodes.rs:Renderer::clip_of] pub(crate) fn clip_of(&mut self, a: &Arc<Node>) -> Option<Arc<(BezPath, FillRule)>>
- [nodes.rs:Renderer::draw_arc] pub(crate) fn draw_arc(&mut self, ctx: &mut RenderContext, f: &Frame, a: &Arc<Node>)
- [nodes.rs:Renderer::draw_forced_arc] pub(crate) fn draw_forced_arc(&mut self, ctx: &mut RenderContext, f: &Frame, a: &Arc<Node>)
- [nodes.rs:Renderer::mask_values] pub(super) fn mask_values(&mut self, f: &Frame, m: &vectorcraft_doc::OpacityMask, w: u16, h: u16) -> Option<Vec<u8>>
- [nodes.rs:Renderer::draw_node] pub(crate) fn draw_node(&mut self, ctx: &mut RenderContext, f: &Frame, n: &Node, force: bool)
- [nodes.rs:Renderer::isolation_path] pub(crate) fn isolation_path(&mut self, f: &Frame) -> Option<(NodeId, Vec<NodeId>)>
- [nodes.rs:Renderer::draw_placed_art] pub(crate) fn draw_placed_art(&mut self, ctx: &mut RenderContext, f: &Frame, art: &Arc<Node>, kept: bool)
- [nodes.rs:Renderer::draw_kept_node] pub(crate) fn draw_kept_node(&mut self, ctx: &mut RenderContext, f: &Frame, a: &Arc<Node>)
- [nodes.rs:Renderer::draw_children] pub(crate) fn draw_children(&mut self, ctx: &mut RenderContext, f: &Frame, children: &[Arc<Node>], knockout: bool)
- [nodes.rs:Renderer::draw_knockout] pub(crate) fn draw_knockout(&mut self, ctx: &mut RenderContext, f: &Frame, children: &[Arc<Node>])
- [nodes.rs:Renderer::is_shape] pub(super) fn is_shape(&self, n: &Node) -> bool
- [paint.rs:Renderer::opacity_of] pub(crate) fn opacity_of(&self, n: &Node) -> f32
- [paint.rs:Renderer::hairline] pub(crate) fn hairline(&mut self, ctx: &mut RenderContext, f: &Frame, bp: &BezPath, rgba: [u8; 4])
- [paint.rs:Renderer::draw_shape] pub(super) fn draw_shape(&mut self, ctx: &mut RenderContext, f: &Frame, n: &Node, bp: &BezPath, rule: FillRule)
- [paint.rs:Renderer::fold_alpha] pub(super) fn fold_alpha(&self, ctx: &mut RenderContext, ink: Ink, p: &vectorcraft_color::Paint)
- [paint.rs:Renderer::draw_stroke] pub(super) fn draw_stroke(&mut self, ctx: &mut RenderContext, f: &Frame, xf: Affine, bp: &BezPath, rule: FillRule, st: &StrokeLayer, chars: Option<(&Arc<TextGeom>, usize)>, bounds: Rect)
- [paint.rs:CROP_ELEMENTS] pub(crate) const CROP_ELEMENTS: usize = 1024
- [paint.rs:CROP_STROKES] #[cfg(test)] pub(crate) static CROP_STROKES: std::cell::Cell<bool>
- [paint.rs:STROKES_OUTLINED] #[cfg(test)] pub(crate) static STROKES_OUTLINED: std::cell::Cell<usize>
- [paint.rs:SLICES_MADE] #[cfg(test)] pub(crate) static SLICES_MADE: std::cell::Cell<usize>
- [paint.rs:CONTROL_BOXES_MEASURED] #[cfg(test)] pub(crate) static CONTROL_BOXES_MEASURED: std::cell::Cell<usize>
- [paint.rs:offset_between] pub(crate) fn offset_between(was: &BezPath, now: &BezPath) -> Option<kurbo::Vec2>
- [paint.rs:anchors_moved] pub(crate) fn anchors_moved(was: &Node, now: &Node) -> bool
- [paint.rs:crop_reach] pub(crate) fn crop_reach(st: &StrokeLayer, width: f64, px: f64, tol: f64) -> f64
- [paint.rs:crop_line] pub(crate) fn crop_line(line: &BezPath, region: Rect, reach: f64, width: f64) -> Option<BezPath>
- [text.rs:Renderer::draw_text] pub(super) fn draw_text(&mut self, ctx: &mut RenderContext, f: &Frame, n: &Node, t: &TextObject)
- [text.rs:Renderer::placed_art] pub(super) fn placed_art(&mut self, art: &Arc<Node>, xf: Affine, scale_strokes: bool, inst: Option<&Node>) -> (Arc<Node>, bool)
- [text.rs:Renderer::sliced_art] pub(super) fn sliced_art(&mut self, doc: &vectorcraft_doc::Document, art: &Arc<Node>, map: &vectorcraft_doc::NineSliceMap, xf: Affine, inst: &Node, used: &mut u64) -> Option<(Arc<Node>, bool)>
- [text.rs:Renderer::text_geom_of] pub(super) fn text_geom_of(&mut self, a: &Arc<Node>, t: &TextObject) -> (Arc<TextGeom>, bool)
- [text.rs:Renderer::draw_text_geom] pub(super) fn draw_text_geom(&mut self, ctx: &mut RenderContext, f: &Frame, n: &Node, t: &TextObject, g: &Arc<TextGeom>, kept: bool)
- [text.rs:edge_coverage] pub(crate) fn edge_coverage(m: TypeAntiAlias, c: u8) -> u8
- [text.rs:type_reach] pub(crate) fn type_reach(n: &Node, t: &TextObject, g: &TextGeom) -> Rect
- [text.rs:edge_grid] pub(crate) fn edge_grid(on: Rect, grid: Affine) -> Affine

## Invariants
- [images.rs:Renderer::adjusted_image] Clears `self.adjusts` and `self.fx_arts` once `self.adjusts.len() >= 1024`.
- [images.rs:Renderer::draw_image_in] Disables mips for `pixelated` images, suppresses tinting and `dim_images` overlays in `outline` mode, and never decodes or touches LRU entries when `f.opts.kept_images_only` is set (`nearest_kept` and `noted_undecodable` only peek).
- [images.rs:in_view] Only selects per-tile window rendering when pixels are re-made (`!grey && (tint.is_some() || ink_key differs || f.plates.is_some())`), the pixmap exceeds `images::TILE`, `!ink::shows_own_inks(key)`, projected bounds are finite, and not all tiles are in view.
- [nodes.rs:Renderer::draw_node] Returns immediately when `f.patch_rejected()`, `f.patch.is_some() && measures_three_d(n) && f.reject_patch()`, or `vectorcraft_doc::cancel::is_cancelled()` is true; culls leaf nodes outside `f.visible.inflate(f.px * 2.0, f.px * 2.0)` or smaller than `f.px * 0.25` in both width and height (`[nodes.rs:Renderer::skipped]`).
- [nodes.rs:Renderer::mask_values] Preserves and restores `self.knockout`, `self.nested`, `self.backdrop`, `self.clip_paths`, `self.picture`, and `self.image_left_out` around offscreen mask rendering, and returns `None` when `f.reject_patch()` is true or when any image or pattern image is left out or fails to decode (unless `f.opts.mark_undecoded_images`).
- [nodes.rs:Renderer::draw_arc_body] Restores `self.cur`, `self.alpha`, `ctx` blend mode (`Normal`), `self.isolation_settled`, and `self.fx_owner` after drawing.
- [nodes.rs:Renderer::check_symbols] Drops `holds_instance` bounds from `self.geom` when `doc.symbols` names or `Arc` pointers change, and drops `holds_measured_three_d` bounds when `self.brushes.library_key_now` changes.
- [nodes.rs:Renderer::check_plugins] Retains only non-plugin-affected entries in `fx_geom`, `fx_stages`, `geom`, `fx_arts`, and `clips` when `effects::plugin_revision()` changes or (with `painting_plugins`) `fx::paint_names(doc)` changes.
- [nodes.rs:Renderer::draw_knockout] Preserves `self.backdrop` and only skips the `Compose::DestOut` + add/over passes when `f.opts.anti_alias == AntiAlias::None` and `opaque_knockout_fill(c)`.
- [paint.rs:Renderer::draw_shape] Skips drawing when `!drawable(self.control_box(n, bp), f.view, n)`, delegates to `draw_shape_fx` when `fx::has_fx(n)`, draws a black `[0, 0, 0, 255]` hairline when `f.opts.outline` is set, and skips invisible/`Paint::None` items and strokes with `st.width <= 0.0`.
- [paint.rs:Renderer::draw_stroke] Clamps effective/rendered stroke width to at least `f.px * 0.5 / xf.determinant().abs().sqrt().max(1e-9) / widest` (`widest = profile.widest().max(1e-3)`) to prevent division by zero and keep hairlines visible; isolates overlapping arrowheads in a single opacity/blend layer by saving and restoring `self.alpha` around `pieces.heads`; applies `Inside`/`Outside` clip/punchout only when `is_closed(bp)`, balancing every pushed clip/opacity layer and resetting `BlendMode::default()` after `Compose::DestOut` interior punch-out for `StrokeAlign::Outside`.
- [paint.rs:Renderer::fill_path_gradient] Clips each non-empty, finite-bounds stroke piece and draws gradient slices with `Compose::Copy` (restoring `BlendMode::default()` before popping each clip layer) so adjacent slices do not double-blend or leave seams.
- [paint.rs:Renderer::cached_stroke] Buckets outline tolerance to powers of two (`tol = 2f64.powi((f.px * 0.25).log2().floor() as i32)`) and separates fine vs non-fine outlines in `slot`; crops stroke outlines only when `crops()` and `line.elements().len() > CROP_ELEMENTS` (1024) to `f.visible.inflate(v.width(), v.height())` plus `crop_reach`, invalidates cached cropped entries when `f.visible` extends outside the stored `crop` rect, and reuses moved outlines (`[paint.rs:Renderer::moved_outline]`) only when `own` is true, node IDs and non-paint `StrokeLayer` fields match, `anchors_moved` holds, `offset_between` returns a translation, and the translated crop region contains `f.visible`.
- [paint.rs:Renderer::moved_slices] Reuses previous gradient slices only when `e.own` is true, fill rules and node IDs match, `StrokeLayer` fields ignoring gradient geom/angle match, `anchors_moved` holds, and `offset_between` succeeds on the node stroke path.
- [paint.rs:Renderer::stroke_owner] Collapses cache owner addresses to `0` whenever `self.made_again` is true.
- [paint.rs:offset_between] Returns `None` unless `was` begins with `PathEl::MoveTo` and both paths have matching element kinds/counts with every point pair within `3.0 * ulp(max_coord)` of the axis offsets measured at the smallest-coordinate pair.
- [paint.rs:anchors_moved] Returns `false` for non-Path nodes or mismatched subpath counts/closed flags/anchor counts, and checks anchor/handle pairs within the same `3.0 * ulp` tolerance.
- [paint.rs:crop_line] Preserves subpaths untouched when all segments are near `region + reach` or when a closed subpath has `width >= b.width().min(b.height())`, converts partially cropped subpaths into open `MoveTo` runs of kept segments, and returns `None` if no subpath is cut.
- [text.rs:Renderer::draw_inlines] Stops recursion over inline symbol graphics once `self.inline_depth >= MAX_INLINE_DEPTH` and restores `self.inline_depth` after iterating inline graphics.
- [text.rs:Renderer::placed_art] Caches placed symbol art in `self.placed_arts` only for `NodeKind::Group`, `NodeKind::Layer`, or `vectorcraft_doc::live::is_live` nodes without `symbol_overrides` or `fx::has_object_fx`, checking pointer equality, `vectorcraft_text::layout_inputs()`, and `slice.is_none()`.
- [text.rs:Renderer::sliced_art] Enforces the per-frame symbol node budget via `vectorcraft_doc::charge_symbol_art(used, ...)` before placing 9-slice symbol art, and caches 9-sliced art only when `e.slice.as_ref() == Some(map)` under the same eligibility rules as `placed_art`.
- [text.rs:Renderer::keep_placed] Nodes where `depends_on_document(art)` is true store `placed: None` so they are re-placed on every frame rather than retained.
- [text.rs:Renderer::text_geom_of] Clears `self.texts`, `self.text_ids`, and `self.char_strokes` whenever `vectorcraft_text::layout_inputs() != self.text_fonts`; only caches geometry when `t` matches the node's own `TextObject` pointer, and only reuses prior node-ID entries when linear transform coefficients `..4` and non-translation fields match.
- [text.rs:Renderer::draw_type_edges] Returns `true` immediately without drawing on `f.reject_patch()` or zero-area visible clip; falls back to Sharp rendering (returns `false`) for overprinting text/runs under Overprint Preview (`proof::overprints`), inline graphics, visible non-`Normal` appearance blend modes or brush strokes, bitmap/COLR color glyphs, active substitution highlights, non-finite bounds, `u16::MAX` dimension overflow, or raster dimensions exceeding `MAX_RASTER_SIDE` per side or `fx::PIXEL_BUDGET` total pixels; reuses `self.type_edges` pixmaps only for own `TextObject` nodes when `linear`, `settings`, `inputs`, and `node` match, translation delta is within `1e-6` of whole pixels, and the cached pixmap fully covers the required target rect.
- [text.rs:edge_grid] Returns `Affine::IDENTITY` instead of `grid` if transforming `on` exceeds `area(on).max(fx::PIXEL_BUDGET)` or `MAX_RASTER_SIDE` on either axis.
- [text.rs:edge_coverage] Output coverage is clamped to `0..=255`; `[text.rs:edge_pixel]` keeps `c == 0` and `c == 255` pixels unchanged and enforces premultiplied RGBA bounds by clamping scaled `r`, `g`, and `b` to `<= a`.
- [text.rs:type_paints] Returns `None` when grouping yields more than `MAX_TYPE_PAINTS` (8) paint groups, and never merges a run's stroke into its own fill group (`!own_fill`).

## Side Effects
- [images.rs:Renderer::image_pixmap] Inserts adjusted and greyscale pixmaps into the global shared store (`images::store()`); `[images.rs:window_pixmap]` and `[images.rs:colorized_pixmap]` insert tiled and colorized pixmaps into `images::store()`.
- [images.rs:Renderer::draw_image_in] Updates `self.image_left_out` when an undecoded image is omitted; `[images.rs:Renderer::adjusted_image]` inserts into `self.adjusts` and may clear `self.adjusts` and `self.fx_arts`.
- [nodes.rs:Renderer::bounds_of] Mutates `self.geom`, `self.kept`, and `self.brush_library`; `[nodes.rs:Renderer::clip_of]` and `[nodes.rs:Renderer::clip_paint_of]` insert into `self.clips` and `self.clip_paints`; `[nodes.rs:Renderer::isolation_path]` caches ancestry in `self.isolation`.
- [nodes.rs:Renderer::draw_arc] / `draw_node` / `draw_layer_node_now` / `skipped` increment `self.stats.drawn` and `self.stats.culled` and update `self.symbol_nodes` and `self.dim_images`.
- [nodes.rs:Renderer::mask_values] Allocates and renders an offscreen `RenderContext` (`f.offscreen_context`, `self.finish`) and updates `self.image_left_out`.
- [paint.rs:Renderer::hairline] Emits transform, stroke, paint, and `stroke_path` commands to `RenderContext`.
- [paint.rs:Renderer::draw_shape] Emits transform, blend/opacity layers, paint, fill rule, and `fill_path` commands to `RenderContext`.
- [paint.rs:Renderer::fold_alpha] Mutates `RenderContext` paint when `self.alpha < 1.0` on solid paints.
- [paint.rs:Renderer::draw_stroke] Emits layers, clips, blend modes, paints, and `fill_path` commands to `RenderContext`, temporarily mutates and restores `self.alpha` when `pieces.heads` is non-empty, and populates `self.char_strokes`, `self.strokes`, `self.moved_strokes`, `self.stroke_slices`, and `self.moved_slices`.
- [paint.rs:Renderer::fill_path_gradient] Inserts/updates entries in `self.stroke_slices` and `self.moved_slices` and emits clip layers, `Compose::Copy` blend mode, paints, and `fill_path` commands to `RenderContext`.
- [paint.rs:Renderer::cached_stroke] Inserts/updates entries and LRU timestamps in `self.char_strokes`, `self.strokes`, and `self.moved_strokes` (via `keep_stroke`).
- [paint.rs:CROP_STROKES] Test-only thread-local `Cell<bool>` read by `crops()` to toggle viewport stroke cropping.
- [paint.rs:STROKES_OUTLINED] Test-only thread-local `Cell<usize>` incremented when `cached_stroke` outlines a node stroke.
- [paint.rs:SLICES_MADE] Test-only thread-local `Cell<usize>` incremented when `fill_path_gradient` generates gradient slices.
- [paint.rs:CONTROL_BOXES_MEASURED] Test-only thread-local `Cell<usize>` incremented when `control_box` falls back to `bp.control_box()`.
- [text.rs:Renderer::draw_inlines] Atomically swaps the global `MISSING_INLINE_LOGGED` flag and emits a one-time `log::warn!` when an inline graphic references a symbol absent from `f.symbols`, and increments/decrements `self.inline_depth` or swaps `self.made_again` in `draw_inlines` / `draw_colour_glyph`.
- [text.rs:Renderer::draw_type_edges] Allocates and renders offscreen `single_threaded_context` (`vello_cpu`) and `Pixmap` buffers (`draw_type_pixels`), temporarily mutates `self.alpha` during coverage rendering, caches results in `self.type_edges`, `self.texts`, `self.text_ids`, `self.char_strokes`, and `self.placed_arts`, and increments `self.stats.type_edges`.
- [text.rs:Renderer::text_geom_of] Mutates `self.texts`, `self.text_ids`, `self.char_strokes`, and `self.text_fonts` caches on font/layout changes or insertions.
- [text.rs:Renderer::keep_placed] Inserts entries into `self.placed_arts` LRU cache.
- [text.rs:Renderer::draw_text_geom] Issues path, stroke, layer, and image drawing commands to `ctx: &mut RenderContext`.

## Verification
- Run: `cargo test -p vectorcraft-render`
