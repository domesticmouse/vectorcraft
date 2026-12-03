# crates/eps/src/ai_editing

## Overview
`crates/eps/src/ai_editing` implements `.ai` editing-data serialization for `vectorcraft-eps`. `[writer.rs:Writer]` orchestrates top-level layer, clipping group, path, paint, opacity mask, text, palette/swatch, graph, dictionary, and live-object serialization, managing object (`MAX_EDITING_OBJECTS`), symbol-node (`MAX_SYMBOL_NODES`), and nesting (`MAX_NEST`) budgets alongside transactional charge rollbacks (`give_back`), `%_` line hiding (`hide`), bounded image decoding (`decode_bounded`), and drawn-art or outlined-text fallbacks. The child `crates/eps/src/ai_editing/writer` subdirectory supplies specialized serializers across blends, brushes, envelopes, raster images, gradient meshes, paints, art styles, symbols, text documents, and variables with `crate::import` round-trip verification and rollback/fallback guarantees.

## Interface
- [writer.rs:Writer] pub(super) struct Writer<'a> with pub(super) fields body, warnings, max_objects, payloads, texts, wraps_held, symbols_live, symbol_doc, styled, symbol_styled, pattern_styled, brushes_live, meshes_live, blends_live, unbaked_blends
- [writer.rs:Writer::new] pub(super) fn new(doc: &'a Document, to_art: Affine, origin: (f64, f64)) -> Self
- [writer.rs:Writer::wrapped_type_cut] pub(super) fn wrapped_type_cut(&self) -> bool
- [writer.rs:Writer::layer] pub(super) fn layer(&mut self, n: &Node)
- [writer.rs:Writer::palette] pub(super) fn palette(&mut self, s: &mut String)
- [writer.rs:Writer::spot_swatches] pub(super) fn spot_swatches(&self) -> Vec<(String, [f32; 4])>
- [writer.rs:hide] pub(super) fn hide(text: &str, out: &mut String)
- [writer.rs:MAX_NEST] pub(super) const MAX_NEST: u32 = 8
- [writer.rs:TYPE] pub(super) const TYPE: &str (plus warning constants PATTERNS, PATTERN_TILES, CLIPPING, CLIP_PAINT, CLIP_PAINT_MASKS, LIVE, DEEP_DISTORTED, GRAPHS, STROKES, ITEM_TRANSPARENCY, LAYER_MASKS, DEEP_MASKS, EFFECTS, SWATCHES, SYMBOL_LIMIT, OBJECT_LIMIT, DYNAMIC_TEXT)
- [writer.rs:unbaked_blends], [writer.rs:LARGE_CANVAS_STYLES], [writer.rs:style_links], [writer.rs:styled_definitions], [writer.rs:styled_objects], [writer.rs:wraps_held], [writer.rs:PAYLOAD] `pub(super)` re-exports from writer submodules, plus `pub(crate)` re-exports [writer.rs:DYNAMIC_KEY], [writer.rs:OVERRIDES_KEY], and [writer.rs:hex_decode]
- [writer/blends.rs:BLENDS] pub(in crate::ai_editing) const BLENDS: &str (child writer module)
- [writer/blends.rs:LiveBlend] pub(super) struct LiveBlend (child writer module)
- [writer/blends.rs:Writer::live_blend] pub(super) fn live_blend(&mut self, n: &Node) -> Option<LiveBlend> (child writer module)
- [writer/blends.rs:Writer::blend] pub(super) fn blend(&mut self, n: &Node, xy: Xy) -> bool (child writer module)
- [writer/blends.rs:unbaked_blends] pub(in crate::ai_editing) fn unbaked_blends(doc: &Document) -> HashSet<NodeId> (child writer module)
- [writer/brushes.rs:BRUSHES] pub(in crate::ai_editing) const BRUSHES: &str (child writer module)
- [writer/brushes.rs:BrushOut] pub(super) struct BrushOut { pub brush, pub plugin, pub params, pub art, pub live } (child writer module)
- [writer/brushes.rs:Brushes] pub(super) struct Brushes { pub written, pub live_written } (child writer module)
- [writer/brushes.rs:Writer::brush_set] pub(super) fn brush_set(&mut self) (child writer module)
- [writer/brushes.rs:Writer::live_brush] pub(super) fn live_brush(&self, name: &str) -> Option<&BrushOut> (child writer module)
- [writer/brushes.rs:Writer::brush_filter] pub(super) fn brush_filter(&mut self, s: &mut String, st: &StrokeLayer, visible: bool) -> Option<()> (child writer module)
- [writer/brushes.rs:Writer::brushed_style_reads] pub(super) fn brushed_style_reads(&mut self, text: &str) -> bool (child writer module)
- [writer/brushes.rs:Writer::brush_blocks] pub(in crate::ai_editing) fn brush_blocks(&mut self) -> (String, String) (child writer module)

### Subdirectories
- [writer](./writer/README.md) — `crates/eps/src/ai_editing/writer` implements `.ai` editing-data serialization on `Writer` across blends, brushes, envelopes, raster images, gradient meshes, paints, art styles, symbols, text documents, and variables, enforcing structural/size budgets, `crate::import` round-trip verification, and transactional rollback or drawn-art fallback on failure.

## Invariants
- [writer.rs:Writer::new] Initializes max_objects to crate::import::MAX_EDITING_OBJECTS, checks_left to crate::import::ENVELOPE_CHECKS, blend_budget to crate::import::BLEND_BUDGET, block_end to usize::MAX, and gs to Some(Xy::OPAQUE).
- [writer.rs:MAX_NEST] Nesting across symbols, live objects, and pattern tiles is capped at MAX_NEST (8); deeper masks ([writer.rs:Writer::dictionary]), distorted images ([writer.rs:Writer::distorted_image]), live symbol instances ([writer.rs:Writer::node]), live objects ([writer.rs:Writer::drawn_art]), brush art ([writer.rs:Writer::brush_art]), pattern fills ([writer.rs:Writer::fill_object]), and inline text graphics ([writer.rs:Writer::outlined_text]) are flattened, omitted, or skipped with warnings.
- [writer.rs:Writer::take_objects] Enforces self.objects.saturating_add(count) <= self.max_objects; exceeding the limit increments self.left_out, emits OBJECT_LIMIT, and returns false without charging objects.
- [writer.rs:Writer::take_symbol] Enforces self.symbol_nodes.saturating_add(art.count() as u64) <= vectorcraft_doc::MAX_SYMBOL_NODES, emitting SYMBOL_LIMIT and returning false when exceeded.
- [writer.rs:Writer::give_back] Restores objects, symbol_nodes, and styles.links_written to baseline Charges plus kept definition charges (keep_since), empties self.payloads entries tagged by PAYLOAD markers in lines, and removes emptied payload indices from self.whole_images.
- [writer.rs:Writer::live_instance_in_room] Reserves 1 object via take_objects(1) before live_instance and decrements self.objects by 1 if live_instance returns false.
- [writer.rs:Writer::wrapped_type_cut] Returns `true` only when `self.wrapped_typed && self.left_out > 0`.
- [writer.rs:Writer::layer] Merges outer names into unnamed child layers (warning `GROUPED_LAYER` when outer transparency/mask exists) or wraps top-level non-layer nodes in synthetic layers preserving `visible` and `locked`.
- [writer.rs:Writer::write_layer] Filters out ruler guides (!c.is_ruler_guide()), warns `TEMPLATES`/`LAYER_MASKS`, writes a native clipping layer only when *clip && after.is_empty() && self.clip.is_none() and the first child satisfies clip_path(c).is_some() (else falling back to `clip_group`), and resets self.state = None before and after layer contents.
- [writer.rs:Writer::set_object_xy] and [writer.rs:Writer::state_block] Emits `0 XR` before `write_xy(xy)` when `self.gs != Some(xy)`; writes `9 () XW` when `xy == Xy::PLAIN`, else `write_xy(xy)` + `0 0 Xd` + `6 () XW`.
- [writer.rs:Writer::node] Restricts art-style emission to !self.in_look, self.clip.is_none(), and either (self.hidden == 0 && self.nest == 0 && !self.in_symbol) or self.mask_level == Some((self.hidden, self.nest)); forces xy.knockout = Knockout::Off for masked_warp_pieces(n); uses `charge_symbol_art` (accounting for 9-slice `symbol_slice_map`) on `SymbolInstance` fallback; places any /ArtDictionary before a trailing state_block, restores whole image output via `write_whole` if `mask_window` was captured and `dictionary` returns false, and emits envelopes::plugin_line() after the state block when self.deform was set.
- [writer.rs:Writer::mask] Saves/restores state, clip, shown, mask_level, and bound, unwraps plain group mask roots only when `children.len() != 1`, initializes mask art with `state = Some((false, false))` and `gs = Some(Xy::OPAQUE)`, sets gs = None and block_end = usize::MAX, forces hidden mask roots visible, increments nest and hidden, and if self.left_out_since(charges) triggers, rolls back charges via give_back, truncates bound, and returns false to omit the mask (and an otherwise empty /ArtDictionary in [writer.rs:Writer::dictionary]).
- [writer.rs:Writer::dictionary] Omits text wrap unless `self.drawn == 0 && !self.in_look && !self.wrap_moved`, omits opacity masks when self.nest >= MAX_NEST (warning DEEP_MASKS) or when self.mask(m) returns false, and truncates the entire /ArtDictionary if no UID, entries, text wrap, or blend role were written.
- [writer.rs:Writer::wrap_on_bounds] Emits `wrap_bounds` only when `n.extras().wrap.is_some() && self.drawn == 0 && !self.in_look && finite_bounds(n).is_some()`.
- [writer.rs:Writer::graph_records] Emits live graph records only when self.hidden == 0 && self.nest == 0 && self.drawn == 0 && self.clip.is_none() && !self.in_symbol && !self.in_graph and no node in the subtree is present in self.styled.
- [writer.rs:Writer::graph_end] Removes all inserted Go series-tag lines (graph_tags) in reverse order and warns GRAPHS if the graph body is empty past start or self.left_out_since(charged) is true.
- [writer.rs:Writer::clip_group] and [writer.rs:Writer::clip_contents] Emits a q/Q clipping group only when self.clip.is_none() and the first child satisfies clip_path(c).is_some() (restoring state and gs at Q); otherwise warns (`warn_cut` / `CLIPPING`) and falls back to a u/U group via clip_contents (`object_carrier` + `clip_outline`).
- [writer.rs:Writer::clipped] Charges clip_object_count(&subpaths, fill, stroke) via take_objects before writing clipped children (accounting for extra compound-path copies when a multi-subpath filled clipping path has a gradient fill or stroke), placing un-inlineable fills before the clipped children and strokes after them.
- [writer.rs:Writer::object_carrier] Truncates the carrier path and restores (state, gs, objects) if take_objects rejects the path or if dictionary(first) produces no entries.
- [writer.rs:Writer::distorted_image] Expands distorted images as drawn art only while self.nest < MAX_NEST; otherwise falls back to a single image at image_quad::nearest_affine(n) and warns DEEP_DISTORTED.
- [writer.rs:Writer::drawn_art] Expands live node art via vectorcraft_effects::expand_live_deep only when self.nest < MAX_NEST, NodeKind::Mesh(_), or n.is_distorted_image().
- [writer.rs:Writer::brush_art] Returns false if self.nest >= MAX_NEST or the stroke's brush name is absent from vectorcraft_brush::library(doc).
- [writer.rs:Writer::fill_object] Falls back to a solid Color::gray(0.5) fill when self.nest >= MAX_NEST, the pattern is missing, or def.instances_in returns empty for non-empty pattern art (warning PATTERN_TILES).
- [writer.rs:Writer::item], [writer.rs:Writer::path_object], [writer.rs:Writer::paint_state], and [writer.rs:Writer::plain_object] Outlines non-direct strokes (`STROKES`, setting `wrote_fixed = true`); intersects paths with `self.clip` via `cut`; emits `XR` before `set_xy` when both fill and stroke are `None`; filters non-empty subpaths in `plain_object`, charges `object_count`, and attaches gradients only to the last subpath in `*u`/`*U`.
- [writer.rs:Writer::text] Writes a live text stub only when (self.hidden == 0 || `contents_level` matches `(self.hidden, self.nest)`), self.clip.is_none(), !self.in_symbol, and either part of a thread or texts::holds succeeds; reserves stub_objects(t) + `copied` via take_objects, links type colors via `link_type_colors`, and refunds self.objects -= stub to fall back to outlined_text if adding the story/thread to self.texts fails.
- [writer.rs:Writer::outlined_text] Emits inline symbol art only while self.nest < MAX_NEST and self.take_symbol(&sym.art) succeeds, ordered between under glyph pieces and over appearance pieces.
- [writer.rs:Writer::text_wrap] Replaces non-finite AI11TextWrapOffset values with TextWrap::default().offset and clamps finite offsets to -1000.0..=1000.0.
- [writer.rs:Writer::take_id] Guarantees XML ID uniqueness across self.ids by appending _{next:020}_ suffixes using a per-base counter in self.next.
- [writer.rs:Xy::of] Clamps finite node opacity to [0.0, 1.0] and defaults non-finite opacity to 1.0.
- [writer.rs:Writer::plain_color] Clamps/normalizes components via unit(...) and converts Gray ink coverage k to lightness 1.0 - unit(k).
- [writer.rs:Writer::palette] Emits %AI5_BeginPalette\n0 0 Pb\n, writes the Registration cell first before ungrouped swatches and Pg-prefixed swatch groups, ends with PB\n%AI5_EndPalette\n, and resets self.in_palette to false.
- [writer.rs:Writer::swatch] Skips REGISTRATION and Paint::None swatches (returning false), restores self.body around plain_color via std::mem::take/std::mem::replace, and records SWATCHES warning and returns false if swatch_paint rejects the paint.
- [writer.rs:Writer::named] Clamps input colors via ai_ops::as_written and unit, writes 1.0 - unit(tint), selects operator x/Xx/Xk by color model and spot, and uppercases the operator when stroke is true.
- [writer.rs:visible_items] Excludes invisible items, Paint::None, and strokes where !(s.width > 0.0 && s.width.is_finite()).
- [writer.rs:finite_bounds] Returns n.geometric_bounds() only when x0, y0, x1, and y1 are all finite.
- [writer.rs:clip_object_count] Adds reader-copied compound path and anchor counts via saturating_add when subpaths.len() > 1, fill.is_some(), and either fill or stroke is a gradient.
- [writer.rs:clip_path] Returns Some((path, rule)) only for non-guide NodeKind::Path or NodeKind::Compound nodes that have at least one subpath with non-empty anchors.
- [writer.rs:hide] Prefixes lines with %_ unless already starting with %_, except images::SAMPLES_LINE lines which stay unprefixed at the start and get %_ inserted before a trailing %%EndData unless already ending with %_%%EndData.
- [writer.rs:decode_bounded] Rejects images whose header pixel count u64::from(w) * u64::from(h) exceeds max and sets image::Limits::max_alloc = Some(max * 8) before decoding.
- [writer/blends.rs:live_blend] Rejects live blends unless self.blends_live is true, self.hidden == 0, !self.in_symbol, self.clip.is_none(), self.nest < MAX_NEST, and n.id is in self.unbaked_blends; requires 2..=IDS.len().min(MAX_BLEND_KEYS) (62) visible plain keys without left-out fill/stroke mismatches, default ease, zero color_shift, empty starts, no blend-level appearance/effects/mask, and <= 1 spine subpath; enforces object budget (objects <= MAX_BLEND_OBJECTS and objects.saturating_mul(2) <= self.blend_budget), f32 distance decimal round-trip equality, step stability within SETTLE_LENGTH (0.01 + segments * SETTLE_SEGMENT) and SETTLE_COLOR (0.001), and exact round-trip via crate::import::blend_reads.
- [writer/blends.rs:plain_key] Key subtrees may only contain non-guide single-subpath Path, non-empty Compound of single-subpath paths, or non-clip Group, each with <= 1 fill, <= 1 plain stroke (fill before stroke), visible solid non-Lab or None paints, dash pattern length <= MAX_DASH_LENGTHS (64) with finite non-negative lengths and finite offset, no effects, opacity >= 1.0, BlendMode::Normal, and no opacity mask.
- [writer/blends.rs:blend] Rolls back body, object charges, bound, state, gs, `blend_budget`, and warnings (only when `!self.left_out_since(charges)`), and resets `block_end = usize::MAX` if opening key/steps groups fails or self.left_out_since(charges) triggers.
- [writer/blends.rs:unbaked_blends] Includes only Blend nodes with !vectorcraft_effects::needs_bake(n) that have no ancestor whose own stripped node needs baking.

## Side Effects
- [writer.rs:Writer::outlined_text] Reads the process-global font database singleton via `vectorcraft_text::FontDb::global()`; [writer.rs:Writer::brush_art] lazily populates `self.brushes` via `vectorcraft_brush::library(doc)`.
- [writer.rs:Writer] Mutates `Writer` state (`body`, `payloads`, `warnings`, `objects`, `symbol_nodes`, `state`, `gs`, `clip`, `nest`, `hidden`, `ids`/`next`, `bound`, `texts`) and caller `&mut String` buffers (`palette`, `hide`) in memory.
- [writer/images.rs:SAMPLE_READS] Under #[cfg(test)], thread_local Cell<usize> is incremented in [writer/images.rs:Samples::of] (child writer module).
- [writer/images.rs:LAST_SAMPLES_ONLY] Under #[cfg(test)], thread_local Cell<bool> controls caching behavior in [writer/images.rs:Writer::samples] (child writer module).
- [writer/images.rs:SAMPLE_LIMITS] Under #[cfg(test)], thread_local Cell<(usize, usize)> supplies cache limits in [writer/images.rs:sample_limits] (child writer module).
- [writer/images.rs:SAMPLES_KEPT] Under #[cfg(test)], thread_local Cell<(usize, usize, bool)> records peak cache usage in [writer/images.rs:SampleCache::keep] (child writer module).
- [writer/paints.rs:SCANNED_DEFINITIONS] Test-only thread_local! Cell<bool> toggled in tests to switch GradientDefs/PatternDefs lookup to linear scans (child writer module).
- [writer/paints.rs:GRADIENT_COMPARISONS] Test-only thread_local! Cell<usize> incremented by same_gradient on each gradient equality check during tests (child writer module).
- [writer/styles.rs:REPARSE] Test-only thread_local! Cell<bool> read in `Parsed::get` to bypass caching in tests (child writer module).
- [writer/texts.rs:RESOLVE_EACH_RUN] / [writer/texts.rs:FONT_RESOLVES] Test-only thread_local! Cells (`RESOLVE_EACH_RUN` read, `FONT_RESOLVES` incremented) during font resolution in tests (child writer module).

## Verification
- Run: `cargo test -p vectorcraft-eps`
