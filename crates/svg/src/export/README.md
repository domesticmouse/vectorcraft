# crates/svg/src/export

## Overview
The `crates/svg/src/export` submodule implements SVG serialization on `Writer<'_>` across five modules:
- `nodes.rs`: Dispatches `NodeKind` export (layers, groups, clips, paths, compounds, text, images, symbol instances, and expanded live nodes), builds appearance stacks (fills, strokes, raster effects, sliced stroke gradients, brushes), converts knockout groups and opacity masks, and performs `Reuse` transform-compatibility analysis and budgeting for `<symbol>`/`<use>` reuse.
- `output.rs`: Provides XML 1.0 validation and escaping, entity/Latin-1 reference formatting, unique sanitized ID generation, styling/attribute and foreign-namespace formatting, Dublin Core and native metadata output, basic-shape simplification, and warning/setting-note deduplication.
- `paint.rs`: Manages shared and colorized image href/blob emission, gradient and pattern `<defs>`, rasterized and wedge/quadrant gradient fallbacks, stroke alignment/brush plans, and SVG `<filter>` stacks.
- `text.rs`: Exports `TextObject` nodes as live SVG `<text>` / `<textPath>`, aligned character strokes, or glyph outlines (with automatic fallback for unsupported layout/bidi/path features) and generates CSS `@font-face` rules for embedded fonts.
- `variables.rs`: Tracks bound variable text nodes and serializes `<variableSets>` and `<v:sampleDataSets>` XML with count, size, and XML-node limits.

Node, paint, output, and variable operations mutate in-memory `Writer<'_>` buffers without I/O, process, or network side effects; text layout and font-embedding paths read the global `FontDb::global()` singleton (with `#[cfg(test)]` thread-local flags for test layout instrumentation).

## Interface
- [nodes.rs:SymbolDef] pub(super) struct tracking a symbol <symbol> def id, Reuse flags, and 9-slice placed node count.
- [nodes.rs:Reuse] pub(crate) struct encoding whether a symbol def can be <use>d under translations (moves), rigid transforms (turns), or general affines (scales).
- [nodes.rs:Reuse::of] pub(crate) fn computing Reuse capabilities for symbol art within a Document.
- [nodes.rs:Reuse::allows] pub(crate) fn returning whether an instance transform Affine is compatible with this Reuse policy.
- [nodes.rs:UNDECODED] pub(super) const &str warning message for undecodable missing images.
- [nodes.rs:MASK] pub(super) const &str ("maskUnits=\"userSpaceOnUse\" color-interpolation=\"sRGB\"") emitted on exported <mask> elements.
- [nodes.rs:MASK_FLAGS] pub(super) const &str ("data-vectorcraft-mask") storing non-default opacity mask flags (noclip, invert).
- [nodes.rs:Writer::shape] pub(super) fn writing a node's appearance stack (fills, strokes, raster effects, sliced stroke gradients, brushes) as SVG elements.
- [nodes.rs:Writer::children] pub(super) fn writing group/layer children, converting knockout groups into masked elements or plain groups when Tiny/opaque/oversized.
- [nodes.rs:Writer::node] pub(super) fn writing a Node (skipping ruler guides and wrapping visible linked nodes in <a xlink:href="...">).
- [nodes.rs:Writer::node_body] pub(super) fn dispatching export across NodeKind variants (layers, groups, clips, paths, compounds, text, images, symbol instances, and expanded live nodes).
- [nodes.rs:doc_path] pub(super) fn concatenating &[&PathData] into a single document-space BezPath.
- [output.rs:xml_attr_escape] pub(super) fn xml_attr_escape(s: &str) -> String
- [output.rs:xml_text] pub(super) fn xml_text(s: &str) -> String
- [output.rs:xml_attr_valid] pub(super) fn xml_attr_valid(s: &str) -> String
- [output.rs:valid_xml_value] pub(super) fn valid_xml_value(s: &str) -> bool
- [output.rs:xml_ncname] pub(super) fn xml_ncname(s: &str) -> bool
- [output.rs:latin1_refs] pub(super) fn latin1_refs(s: &mut String)
- [output.rs:entity_value] pub(super) fn entity_value(decl: &str) -> String
- [output.rs:sanitize_id] pub(crate) fn sanitize_id(name: &str) -> String
- [output.rs:Writer::tiny] pub(super) fn tiny(&self) -> bool
- [output.rs:Writer::num] pub(super) fn num(&self, v: f64) -> String
- [output.rs:Writer::indent] pub(super) fn indent(&self, depth: usize) -> String
- [output.rs:Writer::line] pub(super) fn line(&mut self, s: &str)
- [output.rs:Writer::def] pub(super) fn def(&mut self, depth: usize, s: &str)
- [output.rs:Writer::fresh_id] pub(super) fn fresh_id(&mut self, prefix: &str) -> String
- [output.rs:Writer::unique_id] pub(super) fn unique_id(&mut self, base: &str) -> String
- [output.rs:Writer::assign_name_ids] pub(super) fn assign_name_ids(&mut self)
- [output.rs:Writer::id_attr] pub(super) fn id_attr(&mut self, n: &Node) -> String
- [output.rs:Writer::matrix] pub(super) fn matrix(&self, m: Affine) -> String
- [output.rs:Writer::styling] pub(super) fn styling(&self) -> Styling
- [output.rs:Writer::attrs] pub(super) fn attrs(&mut self, props: &Props) -> String
- [output.rs:Writer::metadata] pub(super) fn metadata(&self, out: &mut String, native: Option<(&[u8], String)>)
- [output.rs:Writer::path_d] pub(super) fn path_d(&self, p: &PathData, m: Affine) -> String
- [output.rs:Writer::basic_shape] pub(super) fn basic_shape(&self, p: &PathData, m: Affine, dashed: bool) -> Option<(&'static str, String)>
- [output.rs:Writer::warn] pub(super) fn warn(&mut self, w: &str)
- [output.rs:Writer::note_setting] pub(super) fn note_setting(&mut self, w: &str)
- [paint.rs:StrokePlan] pub(super) enum StrokePlan { Brush(Vec<Node>), Written(Written) }
- [paint.rs:Writer::count_colorized_images] pub(super) fn count_colorized_images(&mut self, art: &Node)
- [paint.rs:Writer::colorized_image] pub(super) fn colorized_image(&mut self, n: &Node, im: &vectorcraft_doc::ImageObject, color: Color, blob: &ImageBlob)
- [paint.rs:Writer::image_href] pub(super) fn image_href(&mut self, im: &vectorcraft_doc::ImageObject) -> Option<String>
- [paint.rs:Writer::share_images] pub(super) fn share_images(&mut self, art: &Node)
- [paint.rs:Writer::paint] pub(super) fn paint(&mut self, p: &Paint, bounds: Option<Rect>) -> String
- [paint.rs:Writer::fill_props] pub(super) fn fill_props(&mut self, f: &FillLayer, rule: FillRule, bounds: Option<Rect>, p: &mut Props)
- [paint.rs:Writer::stroke_props] pub(super) fn stroke_props(&mut self, s: &StrokeLayer, width: f64, bounds: Option<Rect>, p: &mut Props)
- [paint.rs:Writer::stroke_plan] pub(super) fn stroke_plan(&mut self, st: &StrokeLayer, bp: &mut Option<BezPath>, paths: &[&PathData]) -> StrokePlan
- [paint.rs:Writer::side_attr] pub(super) fn side_attr(&mut self, side: Option<StrokeAlign>, d: &str, rule: FillRule, reach: Rect) -> String
- [paint.rs:Writer::blob_href] pub(super) fn blob_href(&mut self, b: &ImageBlob) -> String
- [paint.rs:Writer::raster_paint] pub(super) fn raster_paint(&mut self, g: &GradientPaint, bounds: Rect, area: Rect, clip: &[String], rule: FillRule, props: &Props, side: &str, fill: bool)
- [paint.rs:Writer::filtered] pub(super) fn filtered(&mut self, n: &Node)
- [paint.rs:Writer::open_filters] pub(super) fn open_filters(&mut self, n: &Node, effects: &[vectorcraft_doc::Effect]) -> usize
- [paint.rs:Writer::close_filters] pub(super) fn close_filters(&mut self, opened: usize)
- [paint.rs:pixel_gradient] pub(super) fn pixel_gradient(p: &Paint, fill: bool) -> Option<&GradientPaint>
- [paint.rs:has_raster] pub(super) fn has_raster(effects: &[vectorcraft_doc::Effect]) -> bool
- [text.rs:FontUse] pub(super) struct tracking family, weight, italic, stretch, FontFace, and used chars for @font-face embedding
- [text.rs:Writer::text_node] pub(super) fn exporting a TextObject as live SVG text or glyph outlines with object-level appearance and inline symbol instances
- [text.rs:Writer::font_faces] pub(super) fn generating CSS @font-face rules for recorded FontUse entries
- [text.rs:OUTLINE_TOLERANCE] pub(super) const f64 = 0.01 (tolerance in points for stroke outlines clipping an image)
- [variables.rs:Bound] pub(super) enum { Pending, Written(String), Outlined } tracking exported variable-bound node status
- [variables.rs:Writer::assign_bound_ids] pub(super) fn assigning unique sanitized IDs to unnamed bound text nodes when variable_data is enabled
- [variables.rs:Writer::note_bound] pub(super) fn recording the first written element ID for a variable-bound node
- [variables.rs:Writer::note_outlined] pub(super) fn marking a variable-bound text node as exported as outlines
- [variables.rs:Writer::variable_sets] pub(super) fn serializing <variableSets> and <v:sampleDataSets> XML for text variables and datasets

## Invariants
- [nodes.rs:MAX_SYMBOL_NEST] Symbol nesting depth is capped at MAX_SYMBOL_NEST (8): Reuse::scan resets to Reuse::NONE above depth 8, and Writer::node_body omits SymbolInstance nodes when self.symbol_nest > MAX_SYMBOL_NEST.
- [nodes.rs:Reuse::scan] Any pattern paint, text pattern, or unlinked mask sets Reuse::NONE; visible effects, brushes, distorted images, or live node kinds (Blend, Envelope, Mesh, Repeat, PlacedDocument, Intertwine) disallow turns and scales; visible non-zero strokes and 9-slice symbols disallow scales; Reuse::allows uses EPS = 1e-9 to classify translation and rigid transforms.
- [nodes.rs:MAX_MASKED_ELEMENTS] Knockout mask generation in Writer::knockout_masks returns None if elements.len() > MAX_MASKED_ELEMENTS (2048) or total overlapping mask shapes (checked via checked_add) exceed MAX_KNOCKOUT_MASK_SHAPES (65536), falling back in Writer::children to plain elements with the KNOCKOUT_SIZE warning.
- [nodes.rs:TINY_MASKS] Under SVG Tiny 1.2 (self.tiny()), Writer::masked strips opacity masks, Writer::children writes knockout groups as plain groups (both emitting TINY_MASKS), and Writer::symbol_use returns None (no <symbol> defs).
- [nodes.rs:MAX_REACH_DEPTH] Writer::paint_reach recursion stops at depth >= MAX_REACH_DEPTH (64) and returns None on NodeKind::Text; when any box cannot be determined or is non-finite, Writer::region_of falls back to BIG (x="-100000" y="-100000" width="200000" height="200000"), otherwise inflating painted bounds by 2.0 on each side.
- [nodes.rs:Writer::node_body] 9-slice placed symbol art and <use> instances referencing symbols with nested 9-slice art are budgeted via vectorcraft_doc::charge_symbol_art against self.symbol_nodes; over-budget instances are omitted or fall back out of <use>.
- [nodes.rs:Writer::node_body] Ruler guides, guide paths, template layers, empty paths/compounds, and hidden nodes (unless self.opts.hidden_layers is set) are omitted from output; symbol instance inverse transforms in pin_to_page are only applied when moved.determinant().abs() > 1e-12.
- [nodes.rs:Writer::node] Link URLs and symbol data-name attributes are checked with valid_xml_value; invalid XML characters are stripped via xml_attr_valid for URLs or omitted for symbol data-name with a warning logged on Writer.
- [output.rs:valid_xml_value] Rejects characters outside XML 1.0 valid ranges (\t, \n, \r, U+0020..=U+D7FF, U+E000..=U+FFFD, U+10000..=U+10FFFF).
- [output.rs:xml_text] Converts U+000B and U+000C to spaces and drops characters failing valid_xml_value before XML escaping.
- [output.rs:entity_value] Doubly escapes '&' (&#38;#38;) and '<' (&#38;#60;) along with '"' and '%' for <!ENTITY> declaration blocks.
- [output.rs:sanitize_id] Ensures generated IDs are non-empty and start with an alphabetic character or '_' by prepending '_' when needed.
- [output.rs:Writer::fresh_id] Guarantees ID uniqueness by inserting candidates into self.used_ids and incrementing per-prefix counters until unused.
- [output.rs:Writer::unique_id] Guarantees ID uniqueness by inserting base or base-N (starting at 2) into self.used_ids.
- [output.rs:Writer::assign_name_ids] Skips ID pre-assignment when ObjectIds::Minimal is set and excludes ruler guides and symbol art nodes to avoid collisions.
- [output.rs:Writer::id_attr] Returns empty when self.anonymous is true; filters out 'name' and 'vc-*' data keys, deduplicates data-* keys (keeping first valid), and strips invalid XML attributes with warnings.
- [output.rs:Writer::foreign_attrs] Requires valid xml_ncname prefix/name, non-empty valid XML namespace/value, and deduplicates attributes per (ns, name).
- [output.rs:Writer::foreign_prefix] Reserves prefixes ['svg', 'xlink', 'rdf', 'dc', 'vectorcraft'] and maps 'xml*'-prefixed namespaces to 'ns' with numeric disambiguation.
- [output.rs:Writer::event_attrs] Omits all event attributes under Profile::Tiny12 with a warning; otherwise restricts keys to SVG_EVENTS, checks valid_xml_value, and deduplicates per event name.
- [output.rs:Writer::styling] Forces Styling::PresentationAttributes under Profile::Tiny12; [output.rs:Writer::attrs] drops CSS-only properties (mix-blend-mode, isolation, font-feature-settings, font-variation-settings, font-kerning) under Tiny12 with a warning.
- [output.rs:Writer::basic_shape] Refuses <rect>/<ellipse> when dashed is true (falling back to <polygon>/<path>) and refuses zero-length <line> when formatted endpoints match.
- [output.rs:Writer::warn] and [output.rs:Writer::note_setting] Deduplicate messages before appending to self.warnings and self.setting_notes.
- [output.rs:merge_class_attrs] Merges at most two class="..." attributes within a single opening tag into one, preserving the first attribute's classes first.
- [paint.rs:Writer::colorized_image] Checks width * height * 4 <= vectorcraft_doc::MAX_RASTER_ALLOC via checked_mul; aborts with UNDECODED warning on overflow, budget exceedance, or decode/encode failure.
- [paint.rs:Writer::pattern_def] Enforces pattern nesting depth bound self.pattern_nest <= 4 (returning None above 4) and saves/restores body, xf, and depth around pattern rendering.
- [paint.rs:Writer::gradient_def] Clears focal points (geom.focal = None) on non-radial gradients and deduplicates identical gradient defs via self.gradients.
- [paint.rs:Writer::side_attr] Replaces <mask> with an evenodd bounding <clipPath> for StrokeAlign::Outside when Profile::Tiny12 is active.
- [paint.rs:Writer::raster_paint] Clamps rasterized gradient dimensions to [1, MAX_GRADIENT_PX] (4096.0) per side, uses CONIC_WEDGES (360) for opaque conic wedges, and returns early if painted_box(bounds) is None or image encoding fails.
- [paint.rs:Writer::open_filters] Omits all raster filters under Profile::Tiny12 with a warning; iterates raster effects in reverse order (first effect innermost, matching stack order); drops non-live Pixel/Rasterize effects with a warning; returns exact count of opened <g> tags for [paint.rs:Writer::close_filters].
- [paint.rs:live_svg_filter] Permits a live <filter> only when writes_live(effects) is true and the last visible raster effect is SvgFilterFx satisfying (alone || !f.measured()), writes_as_svg11(), and opens_again().
- [paint.rs:walk_drawn] Skips invisible nodes unless hidden is true and never traverses children of template layers (NodeKind::Layer { template: true, .. }).
- [text.rs:Writer::text_node] Outlines text whenever outline_text, vertical, ruby, warichu, inline graphics on a path, small caps, non-normal CharPosition, glyph_alternate, non-zero diacritic offsets, composite fonts, or non-empty tab leaders are present.
- [text.rs:Writer::text] Falls back to text_outlines with a warning for bidirectional/RTL text or on-path text with bent glyphs, end brackets, non-Baseline alignment, non-zero path_spacing, non-Rainbow path_effect, hanging glyphs, spaced line breaks, aki, tsume, non-default justification spacing/scaling, markers, or repeat_marks.
- [text.rs:Writer::text_on_path] Wraps closed-path startOffset values > 1.0 by subtracting 1.0.
- [text.rs:Writer::note_fonts] Skips font collection when !embed_fonts, outline_text, or self.tiny(), and skips colour emoji glyphs (image or colour layers) with a warning.
- [text.rs:Writer::font_faces] Warns on clashing faces sharing descriptor and overlapping chars; omits fonts whose licence forbids embedding (embed() returns None) and notes whole-font embedding when !font.subset.
- [text.rs:PLACE_TOLERANCE] Constant 1e-6 threshold for repositioning characters drawn away from reader pen expectations.
- [text.rs:repeat_widen] Returns 0.0 when font face or mark glyph is missing or computed widen value is non-finite.
- [variables.rs:written_variables] Filters variables to VariableKind::Text with xml_ncname-valid names and caps at MAX_VARIABLES (256).
- [variables.rs:bound_objects] Binds each written variable to at most one unique NodeKind::Text node ID.
- [variables.rs:Writer::note_bound] Transitions only Bound::Pending to Bound::Written, preserving the first element ID and not overwriting Bound::Outlined.
- [variables.rs:Writer::variable_sets] Drops datasets with empty, whitespace-padded, invalid-XML, or duplicate names; truncates to MAX_DATASETS (1_000); encodes CR as &#13; and splits paragraphs on LF; returns empty string with warning if Latin-1-adjusted output exceeds MAX_VARIABLE_DATA (8 MiB) or XML node count exceeds MAX_NODES (2_000_000).

## Side Effects
- [text.rs:Writer::text_node] Reads global FontDb::global() singleton (also read in text_outlines, aligned_char_strokes, note_fonts, hangs_on_path, repeat_widen, reader_advances, and test-mode handed).
- [text.rs:LAY_OUT_AGAIN] #[cfg(test)] thread_local! Cell<bool> toggled/read in handed to force layout recomputation during tests.
- [text.rs:DRAW_HANDED] #[cfg(test)] thread_local! Cell<bool> set in text_node and cleared in handed during tests.
- [text.rs:READER_LAYOUTS] #[cfg(test)] thread_local! Cell<usize> incremented in reader_advances during tests.

## Verification
- Run: `cargo test -p vectorcraft-svg`
