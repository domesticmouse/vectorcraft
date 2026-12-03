# crates/svg/src

## Overview
`crates/svg/src` implements the `vectorcraft-svg` crate (`#![forbid(unsafe_code)]`), providing SVG and SVGZ import/export, CSS rule extraction, OpenType SVG glyph art extraction, and bounded XML/entity/SVGZ guards. Top-level entrypoints in `lib.rs` define export/import configuration and error types, SVGZ compression and bounded decompression, embedded VectorCraft editing-metadata extraction (`EDITING_NS`) with FNV-1a integrity verification, and formatting helpers. `export.rs` orchestrates live-geometry baking and delegates to the `./export` submodule (`Writer<'_>` across `nodes.rs`, `output.rs`, `paint.rs`, `text.rs`, and `variables.rs`) for node/symbol/mask serialization, XML/ID/metadata formatting, paint/gradient/filter emission, text/`@font-face` output, and variable libraries. `import.rs` orchestrates entity/depth/budget pre-validation and `usvg`-backed conversion via the `./import` submodule (bounded CSS/text/XML prepasses, external file link checks, and `vectorcraft_doc` tree construction). `css.rs`, `glyph.rs`, and `entities.rs` provide CSS rule generation (`css_rules`), OpenType SVG glyph extraction (`glyph_art`), and DOCTYPE entity-expansion guards.

## Interface
- [lib.rs:Styling] pub enum Styling { PresentationAttributes, InlineStyle, StyleEntities, InternalCss } (default PresentationAttributes) controlling SVG style serialization.
- [lib.rs:ObjectIds] pub enum ObjectIds { LayerNames, Minimal, Unique } (default LayerNames) controlling emitted id attributes.
- [lib.rs:ImageMode] pub enum ImageMode { Embed, Link } (default Embed) selecting embedded data URLs or linked raster image files.
- [lib.rs:Encoding] pub enum Encoding { Utf8, Utf16, Latin1 } (default Utf8) with pub fn xml_name(self) -> &'static str.
- [lib.rs:Profile] pub enum Profile { Svg11, Tiny12 } (default Svg11) selecting SVG 1.1 or SVG Tiny 1.2 output.
- [lib.rs:SizeUnit] pub enum SizeUnit { Px, Pt, Mm, Cm, In } (default Px) with pub fn length(self, points: f64, decimals: u8) -> String.
- [lib.rs:ExportOptions] pub struct configuring SVG export (artboard, artboard_title, styling, decimals, object_ids, images, minify, responsive, units: Option<SizeUnit>, outline_text, preserve_editing, metadata, fewer_tspans, hidden_layers, encoding, profile, embed_fonts, variable_data) with Default and pub fn check(&self) -> Result<(), String>.
- [lib.rs:DECIMALS] pub const DECIMALS: std::ops::RangeInclusive<u8> = 1..=7 bounding ExportOptions::decimals.
- [lib.rs:Output] pub struct Output { pub svg: String, pub linked: Vec<LinkedImage>, pub warnings: Vec<String>, pub setting_notes: Vec<String>, pub encoding: Encoding } with bytes(&self) -> Vec<u8> and take_bytes(&mut self) -> Vec<u8>.
- [lib.rs:LinkedImage] pub struct LinkedImage { pub name: String, pub bytes: Arc<Vec<u8>> } for externally linked image outputs.
- [lib.rs:SvgError] pub enum SvgError deriving thiserror::Error with variants Parse(String), TooDeep(usize), TooBig(String), TooLarge(usize), TooLargeForMemory(usize, u64), TooManyImages(usize), StylesTooLarge(usize), StylesTooComplex.
- [lib.rs:export] pub fn export(doc: &Document, opts: &ExportOptions) -> String returning exported SVG text.
- [lib.rs:export_with_report] pub fn export_with_report(doc: &Document, opts: &ExportOptions) -> (String, Vec<String>) returning SVG text plus warnings followed by setting_notes.
- [lib.rs:export_full] pub fn export_full(doc: &Document, opts: &ExportOptions, native: Option<&[u8]>) -> Output returning full export Output including linked images and optional embedded native document bytes.
- [lib.rs:EDITING_NS] pub const EDITING_NS: &str = "urn:vectorcraft:editing" XML namespace for embedded native editing data.
- [lib.rs:Editing] pub struct Editing { pub data: String, pub intact: bool } representing extracted base64 native editing payload and markup integrity.
- [lib.rs:editing] pub fn editing(svg: &str) -> Option<Editing> extracting embedded native document data and checking body_hash integrity.
- [lib.rs:editing_data] pub fn editing_data(svg: &str) -> Option<String> returning embedded base64 native document data from editing(svg).
- [lib.rs:body_hash] pub(crate) fn(parts: &[&str]) -> String computing whitespace-normalized 64-bit FNV-1a hex digest over markup outside <metadata>; [lib.rs:fnv1a] pub(crate) fn(bytes: &[u8]) -> u64.
- [lib.rs:is_svgz] pub fn is_svgz(bytes: &[u8]) -> bool checking gzip magic bytes via craft_svg::sniff::is_svgz.
- [lib.rs:compress] pub fn compress(svg: &str) -> Vec<u8> compressing SVG text as SVGZ via craft_svg::svgz::compress; [lib.rs:compress_bytes] pub fn compress_bytes(svg: &[u8]) -> Vec<u8>.
- [lib.rs:MAX_SVGZ] pub(crate) const u64 = 512 << 20 (512 MiB) decompression cap for SVGZ data.
- [lib.rs:text_of] pub fn text_of(bytes: &[u8]) -> Result<Cow<'_, str>, SvgError> decoding SVG or SVGZ bytes (UTF-8, UTF-16, or ISO 8859-1); [lib.rs:text_within] pub(crate) fn<'a>(bytes: &'a [u8], unpacked: &AtomicU64) -> Result<Cow<'a, str>, SvgError> enforces remaining MAX_SVGZ budget.
- [lib.rs:import] pub fn import(svg: &str) -> Result<Document, SvgError> importing SVG text with default ImportOptions.
- [lib.rs:import_with_report] pub fn import_with_report(svg: &str) -> Result<(Document, Vec<String>), SvgError> importing SVG text and returning warnings.
- [lib.rs:svg_filters] pub fn svg_filters(svg: &str, room: usize, taken: impl Fn(&str) -> bool) -> Result<(Vec<(String, String)>, usize), SvgError> extracting valid <filter> elements up to room, skipping taken names.
- [lib.rs:import_with] pub fn import_with(svg: &str, opts: &ImportOptions) -> Result<(Document, Vec<String>), SvgError> importing SVG text with linked-file options.
- [lib.rs:import_within] pub fn import_within(svg: &str, opts: &ImportOptions, max_nodes: usize) -> Result<(Document, Vec<String>), SvgError> importing SVG text capped at max_nodes objects.
- [lib.rs:import_finding] pub fn import_finding(svg: &str, opts: &ImportOptions, ids: &HashSet<String>) -> Result<(Document, Vec<String>, Found), SvgError> importing SVG text and mapping requested element ids to NodeIds.
- [lib.rs:Found] pub type Found = HashMap<String, vectorcraft_doc::NodeId>.
- [lib.rs:ReadFile] pub type ReadFile<'a> = &'a (dyn Fn(&str) -> Option<(Vec<u8>, vectorcraft_doc::LinkInfo)> + Sync).
- [lib.rs:ImportOptions] pub struct ImportOptions<'a> { pub folder: Option<&'a str>, pub read: Option<ReadFile<'a>> } configuring external file resolution during import.
- [lib.rs:base64_encode] pub fn base64_encode(data: &[u8]) -> String encoding unwrapped single-line standard RFC 4648 base64 via craft_mime::transfer::base64.
- [lib.rs:xml_escape] pub fn xml_escape(s: &str) -> String escaping &, <, >, ", and ' for XML.
- [lib.rs:fmt_num] pub fn fmt_num(v: f64, decimals: u8) -> String and [lib.rs:push_num] pub fn push_num(out: &mut String, v: f64, decimals: u8) formatting finite numbers up to decimals places with trimmed trailing zeros.
- [lib.rs:Document] Re-exports Document and TextObject (vectorcraft_doc), CssOptions/CssRule/CssSheet/CssUnits/css_rules (css), glyph_art (glyph), and MAX_DATA_URL_BYTES/MAX_ELEMENT_DEPTH/MAX_FOREIGN/MAX_FOREIGN_VALUE/MAX_NESTED_SVG_IMAGES/MAX_NESTED_SVG_READS/MAX_NESTED_SVG_TEXT/MAX_NODES/max_elements (import).
- [css.rs:CssUnits] pub enum CssUnits { Px, Pt, Mm, Cm, In } with ALL and name(self) -> &'static str.
- [css.rs:CssOptions] pub struct CssOptions { pub units: CssUnits, pub position: bool, pub dimensions: bool, pub unnamed: bool, pub rasterize: bool }.
- [css.rs:CssRule] pub struct CssRule { pub id: NodeId, pub selector: String, pub props: Vec<(&'static str, String)>, pub unsupported: Option<&'static str>, pub image: Option<String> } with text(&self) -> String.
- [css.rs:CssSheet] pub struct CssSheet { pub rules: Vec<CssRule>, pub skipped: usize, pub warnings: Vec<String> } with text(&self) -> String.
- [css.rs:css_rules] pub fn css_rules(doc: &Document, ids: &[NodeId], opts: &CssOptions) -> CssSheet generating CSS rules for Document nodes.
- [css.rs:Props] pub(crate) type alias Vec<(&'static str, String)> with crate-internal helpers declarations, css_string, blend_css, transparency, font_descriptor, font_stretch, font_props, and type_props.
- [entities.rs:expansion_too_large] pub(crate) fn expansion_too_large(svg: &str) -> bool checking whether DTD entity expansion exceeds craft_svg::guard::MAX_ENTITY_EXPANSION.
- [export.rs:export] pub(crate) fn export(doc: &Document, opts: &ExportOptions, native: Option<&[u8]>) -> Output baking live geometry effects and writing SVG output; re-exports pub(crate) MASK_FLAGS, Reuse, and sanitize_id.
- [glyph.rs:glyph_art] pub fn glyph_art(document: &[u8], gid: u32, upem: f64, fill: Color, stroke: Option<Color>) -> Option<(Node, bool)> extracting OpenType SVG glyph art for gid scaled to upem with fill and optional stroke.
- [import.rs:MAX_NODES] pub const MAX_NODES: usize (500_000 on wasm32, 2_000_000 otherwise), [import.rs:max_elements] pub fn max_elements() -> usize, plus re-exported limits and crate-internal xml_too_deep, BLEND, SUBLAYER, import, import_finding, and svg_filters.

### Subdirectories
- [export](./export/README.md) — Consolidated SVG export implementation on `Writer<'_>` in `crates/svg/src/export`, covering document node/symbol/mask serialization (`nodes.rs`), XML/ID/attribute/metadata formatting (`output.rs`), paint/image/gradient/filter emission (`paint.rs`), live/outlined text and `@font-face` embedding (`text.rs`), and variable library XML serialization (`variables.rs`).
- [import](./import/README.md) — `crates/svg/src/import` implements bounded SVG pre-validation, XML/CSS/text/asset preprocessing (including `prepass/id_styles.rs`), and `usvg`-backed conversion into `vectorcraft_doc` node trees, artboards, effects, and text objects.

## Invariants
- [lib.rs:#![forbid(unsafe_code)]] Forbids all unsafe code across the vectorcraft-svg crate.
- [lib.rs:ExportOptions] Uses #[serde(default, rename_all = "camelCase", deny_unknown_fields)] so unknown JSON fields fail deserialization; artboard and artboard_title are #[serde(skip)]; [lib.rs:ExportOptions::check] rejects decimals outside [lib.rs:DECIMALS] (1..=7).
- [lib.rs:Encoding::encode_str] Utf16 output always begins with big-endian BOM [0xfe, 0xff] followed by UTF-16BE code units; Latin1 maps each char via u8::try_from(c).unwrap_or(b'?'), assuming non-Latin-1 characters were pre-escaped as character references.
- [lib.rs:editing] Guards XML parsing with !svg.contains(EDITING_NS) || import::xml_too_deep(svg) || entities::expansion_too_large(svg) before parsing with allow_dtd: true; returns None if <document> under EDITING_NS has empty stripped text; sets intact=true when hash is absent, intact=false if hash lacks a parent element, and otherwise verifies against [lib.rs:body_hash] of slices outside the parent <metadata> range.
- [lib.rs:body_hash] Computes FNV-1a (FNV_SEED = 0xcbf29ce484222325) stripping ASCII whitespace adjacent to '>' or '<' and collapsing other ASCII whitespace runs to a single b' '.
- [lib.rs:text_within] Bounds SVGZ inflation to [lib.rs:MAX_SVGZ].saturating_sub(unpacked.load(Ordering::Relaxed)) (512 MiB total cap), returning SvgError::TooBig on overflow and SvgError::Parse on corrupt gzip or non-UTF-8/UTF-16/ISO-8859-1 content.
- [lib.rs:import_within] Runs import::import (and import_finding runs import::import_finding) inside vectorcraft_doc::depth::with_deep_stack to guarantee stack headroom matching MAX_ELEMENT_DEPTH across threads.
- [lib.rs:push_num] Formats non-finite values as "0", strips trailing fractional zeros and '.', normalizes "-0" and "" to "0", and restricts the integer fast path push_num_scaled to decimals <= 9, scaled values < 9.0e15, non-NaN, and values outside x * f64::EPSILON of halfway ties before falling back to std::fmt::Write.
- [entities.rs:expansion_too_large] Rejects DOCTYPE entity expansions exceeding craft_svg::guard::MAX_ENTITY_EXPANSION via craft_svg::guard::entities_expand_past before XML parsing in import::parse, glyph::glyph, and lib::editing.
- [glyph.rs:glyph_art_with] Caps unpacked glyph SVG text at [glyph.rs:MAX_SVG_GLYPH_BYTES] (1 MiB) via MAX_SVGZ.saturating_sub(MAX_SVG_GLYPH_BYTES); [glyph.rs:glyph] checks xml_too_deep and expansion_too_large before roxmltree parsing, strips LEFT_OUT elements (text, foreignObject, script), non-raster data: <image> elements, root width/height/color, and on* event attributes, while referred falls back to full-document defs if DOCTYPE, xml:base, duplicate ids, missing/cut/ancestor refs, external URLs, escapes, or non-plain_sheet CSS selectors are present; [glyph.rs:own_art] sets NodeId(u64::MAX), strips node URLs, drops ruler guides, and excludes linked or empty/missing-blob ImageObjects.
- [import.rs:MAX_NODES] Node expansion limit is 500_000 on wasm32 and 2_000_000 on other targets.
- [import.rs:convolve_matrices_ok] Rejects SVG <feConvolveMatrix> elements whose positive order x * y overflows u32::checked_mul before usvg::Tree::from_str parses them.
- [import.rs:import_finding] Enforces depth::prescan, entities::expansion_too_large, budget::check (budget::Cost::limits() and MAX_ELEMENT_DEPTH), depth::height, and convolve_matrices_ok before usvg parsing, re-runs budget::check if prepass/text preparation rewrote XML, caps nodes at max_nodes/MAX_NODES, checks files.refused(), and applies doc.limit_depth_noting.
- [export.rs:export] For ObjectIds::Unique, renders with UNIQUE_PLACEHOLDER, derives a 40-bit FNV-1a prefix, substitutes it, and calls update_editing_hash if preserve_editing is set; [export.rs:write] falls back from Encoding::Latin1 to Encoding::Utf8 with a setting note when non_latin1_names is true.
- [css.rs:type_props] Filters OpenType font-feature-settings tags to 4 ASCII alphanumeric bytes; font_descriptor clamps weight to 1.0..=1000.0; period_decimals clamps decimal places to least..=12.

## Side Effects
- [lib.rs:export_full] Borrows/mutably lends doc.composite_fonts to the global vectorcraft_text::FontDb::global() singleton for the duration of export::export.
- [lib.rs:text_within] Atomically adds inflated SVGZ byte count to the caller-provided unpacked: &AtomicU64 via fetch_add(raw.len() as u64, Ordering::Relaxed).
- [lib.rs:import_within] Executes import::import (and import_finding runs import::import_finding) inside vectorcraft_doc::depth::with_deep_stack and propagates ImportOptions::read (ReadFile callback).
- [import.rs:import_finding] Resolves external <image> links during usvg::Tree::from_str through files.resolver(height), invoking the caller's ImportOptions::read callback and filesystem canonicalization/path checks in files.rs.
- [css.rs:generic_fallback] Reads the global vectorcraft_text::FontDb::global() singleton (family_traits); Rules::type_art also reads font_heights_resolved from FontDb::global().

## Verification
- Run: `cargo test -p vectorcraft-svg`
