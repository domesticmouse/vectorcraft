# crates/engine/src/cmd/clipboard

## Overview
`crates/engine/src/cmd/clipboard` organizes clipboard format handling, resource dependency management, and tabular text conversion across three modules:
- `flavours.rs`: Defines MIME flavour constants (`TEXT`, `SVG`, `PDF`, `PNG`, `BITMAP`, `EMF`, `EPS`, `AI`), `PASTE_ORDER`, address/picture/file sniffing (`is_address`, `names_a_picture`, `file_flavour`), `Clipboard` and `Session` export/import methods, and headless `CommandSpec` registrations (`specs`) for `clipboard.exportPng`, `clipboard.exportPdf`, `clipboard.exportText`, `clipboard.flavours`, `clipboard.importImage`, `clipboard.importText`, `clipboard.importPdf`, `clipboard.importEmf`, and `clipboard.importEps`.
- `resources.rs`: Handles transitive resource traversal and cache-key computation (`art_resources`, `ArtResources`, `Used`), lazy index structures (`DefIndex`, `Brushes`), clipboard resource gathering (`Clipboard::gather`, `Clipboard::used`), dependency-ordered acyclic and cyclic matching (`use_order`, `components`, `names_of_loop`), swatch conflict parsing and resolution (`SwatchChoice`, `SwatchChoices`, `Clipboard::conflicts`), node/resource relinking and import (`Clipboard::import_into`, `Relink`, `Imported::apply`, `Clipboard::show_merged_colors`), plus text style and graph design library imports (`import_text_styles`, `graph_design_library`, `import_graph_designs`).
- `table.rs`: Parses tab-separated spreadsheet text (`parse`) within row/column/cell limits (`MAX_ROWS`, `MAX_COLUMNS`, `MAX_CELLS`) and generates laid-out table node hierarchies (`table`).

## Interface
- [flavours.rs:TEXT] pub const TEXT: &str ("text/plain")
- [flavours.rs:SVG] pub const SVG: &str ("image/svg+xml")
- [flavours.rs:PDF] pub const PDF: &str ("application/pdf")
- [flavours.rs:PNG] pub const PNG: &str ("image/png")
- [flavours.rs:BITMAP] pub const BITMAP: &str ("image/*")
- [flavours.rs:EMF] pub const EMF: &str ("image/emf")
- [flavours.rs:EPS] pub const EPS: &str ("application/postscript")
- [flavours.rs:AI] pub const AI: &str ("application/x-ai")
- [flavours.rs:PASTE_ORDER] pub const PASTE_ORDER: [&str; 6]
- [flavours.rs:FILE_HEAD] pub const FILE_HEAD: usize (4096)
- [flavours.rs:is_address] pub fn is_address(text: &str) -> bool
- [flavours.rs:names_a_picture] pub fn names_a_picture(text: &str) -> bool
- [flavours.rs:file_flavour] pub fn file_flavour(name: &str, head: &[u8], mimes: &[&str]) -> Option<&'static str>
- [flavours.rs:Flavour] pub struct Flavour { pub mime: &'static str, pub data: Vec<u8> }
- [flavours.rs:specs] pub fn specs() -> Vec<CommandSpec> (registers clipboard.exportPng, clipboard.exportPdf, clipboard.exportText, clipboard.flavours, clipboard.importImage, clipboard.importText, clipboard.importPdf, clipboard.importEmf, clipboard.importEps)
- [flavours.rs:Png] pub type Png = (Vec<u8>, u32, u32, Vec<String>)
- [flavours.rs:ImageRead] pub struct ImageRead(fileio::RasterImage)
- [flavours.rs:read_image] pub fn read_image(bytes: &[u8]) -> Result<ImageRead>
- [flavours.rs:Clipboard::text] pub fn text(&self) -> Option<String>
- [flavours.rs:Clipboard::png] pub fn png(&self, scale: f64) -> Result<Option<Png>>
- [flavours.rs:Clipboard::pdf] pub fn pdf(&self) -> Result<Option<(Vec<u8>, Vec<String>)>>
- [flavours.rs:Clipboard::flavour_types] pub fn flavour_types(&self, svg: bool, pdf: bool) -> Vec<&'static str>
- [flavours.rs:Clipboard::flavours] pub fn flavours(&self, svg: bool, pdf: bool) -> Vec<Flavour>
- [flavours.rs:Clipboard::flavours_with_warnings] pub fn flavours_with_warnings(&self, svg: bool, pdf: bool) -> (Vec<Flavour>, Vec<String>)
- [flavours.rs:Session::clipboard_text] pub fn clipboard_text(&self) -> Option<String>
- [flavours.rs:Session::clipboard_png] pub fn clipboard_png(&self, scale: f64) -> Result<Option<Png>>
- [flavours.rs:Session::clipboard_pdf] pub fn clipboard_pdf(&self) -> Result<Option<(Vec<u8>, Vec<String>)>>
- [flavours.rs:Session::clipboard_flavour_types] pub fn clipboard_flavour_types(&self) -> Vec<&'static str>
- [flavours.rs:Session::clipboard_flavours] pub fn clipboard_flavours(&self) -> Vec<Flavour>
- [flavours.rs:Session::load_clipboard] pub(super) fn load_clipboard(&mut self, mut clip: Clipboard, p: &Value) -> Result<usize>
- [flavours.rs:Session::import_image_read] pub fn import_image_read(&mut self, read: ImageRead, p: &Value) -> Result<Value>
- [resources.rs:Used] pub(super) struct tracking used named resources, swatch tints (< 1.0), and graphic style IDs
- [resources.rs:ArtResources] pub struct holding cache `key: u64` and weak `Arc` handles (`Node`, `Vec<u8>`) for preview invalidation
- [resources.rs:art_resources] pub fn computing `ArtResources` hash key over all resources transitively referenced by an iterator of `&Node` in a `Document`
- [resources.rs:SymbolOptions] pub struct storing per-symbol options (`size`, `registration`, `export_type`, `nine_slice`, `pixel_aligned`)
- [resources.rs:SwatchChoice] pub(crate) enum (`Merge`, `Add`) for swatch name conflict resolution
- [resources.rs:SwatchChoices] pub(crate) struct with `parse(cmd, p) -> Result<Self>`, `add_all() -> Self`, and `reserving(self, names: &Arc<BTreeMap<String, Swatch>>) -> Self` ([resources.rs:SwatchChoices::reserving]) for `swatchConflict` parameter handling and numbered-name reservations
- [resources.rs:Imported] pub(crate) struct summarizing resource import counts/renames (`added`, `merged`, `renamed`, `warnings`, `kept_designs`, `added_symbols`, `added_designs`, `reserved_named`) with `apply(&mut self, n: &mut Node, d: &Document)`
- [resources.rs:Clipboard::gather] pub(crate) fn gather(src: &Document, nodes: Vec<Node>) -> Self
- [resources.rs:Clipboard::used] pub(super) fn used(&self, d: &Document) -> Used
- [resources.rs:Clipboard::conflicts] pub(super) fn conflicts<'a, 'd>(&'a self, d: &'d Document, used: &Used) -> Vec<(&'a Swatch, &'d Swatch)>
- [resources.rs:Clipboard::import_into] pub(crate) fn import_into(&self, d: &mut Document, choices: &SwatchChoices, same_doc: bool) -> Result<Imported>
- [resources.rs:Clipboard::show_merged_colors] pub(crate) fn show_merged_colors(&mut self, d: &Document, choices: &SwatchChoices, same_doc: bool)
- [resources.rs:LoadedStyle] pub(crate) struct LoadedStyle { pub para: bool, pub name: String, pub added: bool }
- [resources.rs:import_text_styles] pub(crate) fn import_text_styles(src: &Document, d: &mut Document, chars: bool, paras: bool) -> Result<Vec<LoadedStyle>>
- [resources.rs:import_looks] pub(crate) fn import_looks(src: &Document, d: &mut Document, look: &Appearance, attrs: &Map<String, Value>) -> Result<(Appearance, Map<String, Value>)>
- [resources.rs:graph_design_library] pub(crate) fn graph_design_library(src: &Document) -> Option<Document>
- [resources.rs:import_graph_designs] pub(crate) fn import_graph_designs(src: &Document, d: &mut Document, names: &[String]) -> Result<Imported>
- [resources.rs:numbered_name] pub(crate) fn numbered_name(name: &str) -> bool
- [table.rs:MAX_ROWS] pub(crate) const MAX_ROWS: usize = 1000
- [table.rs:MAX_COLUMNS] pub(crate) const MAX_COLUMNS: usize = 256
- [table.rs:MAX_CELLS] pub(crate) const MAX_CELLS: usize = 20_000
- [table.rs:parse] pub(crate) fn parse(text: &str) -> Option<Vec<Vec<String>>>
- [table.rs:table] pub(crate) fn table(rows: &[Vec<String>], style: &CharStyle, layout: impl Fn(&mut TextObject)) -> Node

## Invariants
- [flavours.rs:PASTE_ORDER] Paste priority is ordered [SVG, PDF, EPS, EMF, TEXT, BITMAP] (vector formats before text, text before bitmaps).
- [flavours.rs:is_address] Matches only trimmed non-whitespace strings longer than a case-insensitive scheme prefix among http://, https://, file://, ftp://, data:, blob:; nothing is fetched.
- [flavours.rs:file_flavour] Detects file flavours from name and up to FILE_HEAD (4096) bytes via fileio::detect; svgz must decompress (bounded to FILE_HEAD bytes via unpacks_to_svg) to SVG-like UTF-16/UTF-8 text, ai/ait map to AI when starting with %PDF or EPS when PostScript, and a MIME is returned only if its requested category is in mimes.
- [flavours.rs:COPY_PNG_SIDE] Clipboard PNG flavours are scaled down to fit within 4096.0 px on the longest side and omitted if the needed scale is below MIN_COPY_PNG_SCALE (0.01), adding TOO_LARGE_FOR_PNG to warnings in Clipboard::flavours_with_warnings.
- [flavours.rs:export_png] Rejects scale values outside (0.0, 64.0].
- [flavours.rs:Clipboard::flavour_types] PDF and PNG flavours require bounds with width > 0.0 and height > 0.0; TEXT is offered only when every node satisfies type_only or when svg is true and total clipboard image bytes <= COPY_TEXT_IMAGE_BYTES (1 MiB).
- [flavours.rs:Session::clipboard_svg_offered] Withholds SVG (and SVG markup as TEXT) unless prefs.copy_as_svg is true and !self.clipboard_svg_refused().
- [flavours.rs:Clipboard::text] Returns None unless clipboard nodes are non-empty and every node satisfies type_only (Text or non-empty Group recursively containing only type_only children).
- [flavours.rs:Clipboard::flavours_with_warnings] Deduplicates encoder warnings from PDF and PNG generation and skips individual PDF/PNG flavours on error instead of failing.
- [flavours.rs:import_image] Rejects explicit mime parameters that do not start with "image/" or equal SVG; read_image checks readability via links::readable_and_kept(..., false).
- [flavours.rs:import_text] Rejects text longer than MAX_TEXT (1 MiB) or empty/whitespace-only after trimming trailing newlines; requires table (when non-null) to be boolean.
- [flavours.rs:import_pdf] Restricts page (when non-null) to 1..=100_000 and editingData (when non-null) to boolean; falls back to loading .ai editing data on placeholder PDF errors.
- [flavours.rs:import_emf] Requires vectorcraft_metafile::sniff(&bytes).is_some() before loading.
- [flavours.rs:import_eps] Requires bytes starting with "%!" or passing vectorcraft_pdf::is_postscript(&bytes) before loading.
- [flavours.rs:import_loaded] Drops edit modes, marks objects from hidden layers as visible = false, and errors if the resulting Clipboard is empty.
- [flavours.rs:specs] All clipboard.import* commands require an active document (has_doc), while clipboard.export* and clipboard.flavours run under always.
- [flavours.rs:Session::load_clipboard] Translates imported nodes so their visual bounds center aligns with the requested center or the first artboard's center (defaulting to origin).
- [resources.rs:Used] `carries` excludes reserved swatches (`!w.is_reserved()`) and only includes base global/spot swatches (`is_base`), gradient swatches, or tints recorded with `tint < 1.0`.
- [resources.rs:art_resources] Hashes image `mime` and `Arc::as_ptr` addresses (never reading image bytes) while holding `Weak` references in `ArtResources._kept` so allocation addresses cannot be reused while the key is alive.
- [resources.rs:DefIndex] and [resources.rs:Brushes] Lazily build name/ID `HashMap` indices and parse `vectorcraft_brush::library(d)` at most once via `OnceCell`.
- [resources.rs:numbered_kinsoku_name] and [resources.rs:unique_kinsoku_name] Bound generated Kinsoku Shori copy names to `KINSOKU_NAME_MAX` characters by truncating and right-trimming the base name before appending `" {i}"`.
- [resources.rs:SwatchChoices::parse] Enforces `swatchConflict` to be missing/`null`, `"merge"`, `"add"`, or a JSON object of `"merge"`/`"add"` values, returning an `EngineError` via `bad` otherwise.
- [resources.rs:Relink::appearance] Updates 3D effect `"symbol"` references in `GRAPHICS`/`MAP_ART` arrays in a single lookup pass so chained renames do not apply twice.
- [resources.rs:components] Computes strongly connected components iteratively using an explicit call stack rather than recursion.
- [resources.rs:names_of_loop] Caps backtracking comparisons for cyclic resource dependencies at a budget of `1usize << 16` (65,536), returning `None` if exhausted or no valid assignment fits.
- [resources.rs:same_art], [resources.rs:same_brush], and [resources.rs:without_ids] Compare pasted vs. document definitions structurally after relinking without graphic style links and with `NodeId(0)` across subtrees and opacity masks.
- [resources.rs:Imported::apply] Relinks nodes only when `self.relinks` is true and preserves/reapplies pie graph wedge label contrast via `wedge_shades` and `follow_wedge_shades`.
- [resources.rs:Clipboard::with_used] Excludes graphic styles with id == 0 when gathering clipboard resources.
- [resources.rs:Clipboard::show_merged_colors] Performs no modifications when same_doc is true.
- [resources.rs:Clipboard::import_used_with_images] Validates filter_links and checks that d.graph_designs.len().saturating_add(new_designs) <= GraphDesign::MAX before mutating d; orders acyclic definitions after dependencies via use_order, groups cycles via loop_groups, and relinks newly added styles/symbols/patterns/brushes after all names and graphic style IDs are assigned.
- [resources.rs:Clipboard::filter_links] Ensures any renamed SVG filter XML passes vectorcraft_render::effects::svg_filter::with_id and check with matching id, returning Err(EngineError::Other) without mutating d if no free name fits.
- [resources.rs:Clipboard::import_kinsoku_sets] Adds new custom Kinsoku sets only while d.kinsoku_sets.len() < KINSOKU_SETS_MAX and name.chars().count() <= KINSOKU_NAME_MAX, otherwise mapping to None (Hard) in Relink::kinsoku.
- [resources.rs:Clipboard::import_swatches] Imports base (global/spot) swatches and resolves their colors before relinking and importing tint and gradient swatches.
- [resources.rs:Clipboard::import_graph_designs] Enforces d.graph_designs.len() < GraphDesign::MAX before adding each new design and assigns fresh node IDs via d.reid.
- [resources.rs:graph_design_library] Returns None when src.graph_designs is empty.
- [table.rs:parse] Returns Some only when text contains '\t', has no unclosed double quotes, has >= 2 uniform columns per row, <= MAX_ROWS (1000) rows, <= MAX_COLUMNS (256) columns, <= MAX_CELLS (20_000) cells, and non-whitespace content in both the first and last columns.
- [table.rs:table] Filters out non-finite cell bounds and enforces minimum cell dimension style.size.max(1.0) * 1.2 + 2.0 * PAD (PAD = 4.0) with 0.5 pt black Gridlines strokes.

## Side Effects
- [flavours.rs:Session::load_clipboard] Mutates `Session::clipboard` by replacing it with the imported and recentered `Clipboard`.
- [flavours.rs:Session::import_image_read] Temporarily populates and clears `Session::image_hand_off` while executing `clipboard.importImage`.
- [flavours.rs:read_image] Validates and retains raster blobs via `links::readable_and_kept`.
- [flavours.rs:Clipboard::flavours_with_warnings] Logs warnings via `log::warn!` if PDF or PNG encoding returns an `Err`.
- [resources.rs:Imported::apply] & [resources.rs:Relink::node] Mutate pasted/relinked `Node` trees, read `vectorcraft_text::FontDb::global()` to bind file fonts, update pie-chart wedge label shades via `cmd::graph::{wedge_shades, follow_wedge_shades}`, and call `refresh_bounds` on text nodes whose Kinsoku sets changed.
- [resources.rs:Clipboard::show_merged_colors] Mutates `self.nodes` in place when `!same_doc` and merged swatch conflicts exist.
- [resources.rs:Clipboard::import_into] Mutates target `Document` `d` (inserting images, swatches, Kinsoku sets, SVG filters, text styles, symbols/options, patterns, brushes via `vectorcraft_brush::store`, graphic styles, and graph designs) and binds file fonts via `vectorcraft_text::FontDb::global().bind_document_file_fonts(d)`.
- [resources.rs:import_text_styles] & [resources.rs:import_looks] Mutate target `Document` `d` and redraw symbol graphs via `crate::cmd::graph::redraw_symbols_with_designs`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
