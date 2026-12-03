# crates/metafile/src

## Overview
`vectorcraft-metafile` (`crates/metafile/src`) implements metafile export and import for VectorCraft documents across EMF, EMF+, WMF, and QuickDraw PICT v1/v2 formats:
- **Public API (`lib.rs`)**: Exposes format sniffing (`sniff`, `is_pict`), region-validated export (`export`, `check_regions`, `export_regions`, `painted_layers`) returning `Output` or `PaintedLayers`, and depth-limited document import (`import`, `import_pict`) returning `Imported` or `Picture` with warnings.
- **Export pipeline (`scene.rs`, `encode.rs`, `dib.rs`)**: `Scene` walks visible document nodes in paint order over a region—baking/expanding live art, rasterizing gradients, tiling or merging grid/brick pattern fills, flattening dashed/non-plain strokes, cropping distorted images, and decoding images via `dib::fitted` into `Op` primitives—with bounded nesting, tile budgets, and deduplicated loss warnings. `encode::write` converts `Op` streams into `craft_metafile::write::{Op, Pen, Dash}` operations and delegates binary serialization to `craft_metafile::write::{emf, wmf}`.
- **Import pipeline (`import.rs`, `import/`)**: `import.rs` defines shared coordinate, node, and hairline limits (`LIMIT`, `MAX_NODES`, `HAIRLINE`), bounds/clip helpers (`sane`, `around`), and `import_pict` (calling `craft_metafile::parse_pict`), delegating EMF/EMF+/WMF parsing and `craft_metafile::Picture` translation to `./import/`. (`bytes.rs` is compiled only under `#[cfg(test)]` for hand-built little-endian import fixtures.)

## Interface
- [lib.rs:Kind] `pub enum Kind { Emf, Wmf }` with `pub fn id(self) -> &'static str`
- [lib.rs:sniff] `pub fn sniff(bytes: &[u8]) -> Option<Kind>`
- [lib.rs:Output] `pub struct Output { pub bytes: Vec<u8>, pub warnings: Vec<String> }`
- [lib.rs:export] `pub fn export(doc: &Document, region: Rect, kind: Kind) -> Result<Output, String>`
- [lib.rs:check_regions] `pub fn check_regions(regions: &[Rect]) -> Result<(), String>`
- [lib.rs:export_regions] `pub fn export_regions(doc: &Document, regions: &[Rect], kind: Kind) -> Result<Vec<Output>, String>`
- [lib.rs:Painted] `pub enum Painted { Fill { path, rule, rgb, paint }, Stroke { path, rgb, paint, width, cap, join, miter, dash } }`
- [lib.rs:PaintedLayers] `pub struct PaintedLayers { pub layers: Vec<(String, Vec<Painted>)>, pub warnings: Vec<String>, pub images: bool, pub swatches: Vec<vectorcraft_color::Swatch> }`
- [lib.rs:painted_layers] `pub fn painted_layers(doc: &Document, region: Rect) -> Result<PaintedLayers, String>`
- [lib.rs:Imported] `pub struct Imported { pub document: Document, pub kind: Kind, pub warnings: Vec<String> }`
- [lib.rs:import] `pub fn import(bytes: &[u8]) -> Result<Imported, String>`
- [lib.rs:Picture] `pub struct Picture { pub document: Document, pub warnings: Vec<String> }`
- [lib.rs:is_pict] `pub fn is_pict(bytes: &[u8]) -> bool`
- [lib.rs:import_pict] `pub fn import_pict(bytes: &[u8]) -> Result<Picture, String>`
- [dib.rs:Rgba] `pub(crate) struct Rgba { pub width: u32, pub height: u32, pub pixels: Vec<u8> }` with `pub fn to_png(&self) -> Result<Vec<u8>, String>`
- [dib.rs:fitted] `pub(crate) fn fitted(img: image::RgbaImage) -> craft_metafile::write::Image`
- [encode.rs:write] `pub(crate) fn write(ops: Vec<scene::Op>, region: Rect, kind: Kind, title: &str, warnings: &mut Vec<String>) -> Result<Vec<u8>, String>`
- [scene.rs:DISTORTED_IMAGES_NOTE] `pub(crate) const DISTORTED_IMAGES_NOTE: &str`
- [scene.rs:Pen] `pub(crate) struct Pen { pub rgb: [u8; 3], pub paint: Option<Paint>, pub width: f64, pub cap: LineCap, pub join: LineJoin, pub miter: f64, pub dash: Option<Dash> }`
- [scene.rs:Op] `pub(crate) enum Op { Fill { path, rule, rgb, paint }, Stroke { path, pen }, Image { image, xf, opacity }, Clip { path, rule }, Unclip }`
- [scene.rs:Scene] `pub(crate) struct Scene<'a>` with `pub fn new(doc: &'a Document, region: Rect, clips: bool) -> Self`, `pub fn run(mut self) -> (Vec<Op>, Vec<String>)`, and `pub fn run_by_layer(mut self) -> (Vec<Vec<Op>>, Vec<String>)`
- [import.rs:import] `pub(crate) use picture::import`
- [import.rs:import_pict] `pub(crate) fn import_pict(bytes: &[u8]) -> Result<crate::Picture, String>`
- [import.rs:sane] `fn sane(r: Rect) -> bool` and [import.rs:around] `fn around(path: &BezPath, frame: Rect) -> bool`

### Subdirectories
- [import](./import/README.md) — `craft_metafile`-backed EMF, EMF+, WMF, and QuickDraw PICT v1/v2 document mapping (`picture.rs`) producing `vectorcraft_doc::Document` nodes and import warnings.

## Invariants
- [lib.rs:check_regions], [lib.rs:export_regions], and [lib.rs:painted_layers] reject any region whose normalized bounds (`r.abs()`) have non-finite coordinates or width <= 0.0 or height <= 0.0 (`"the export region is empty"`) before writing any output; empty `regions` slices in `export_regions` return `Ok(Vec::new())`.
- [lib.rs:export_regions] and [lib.rs:painted_layers] bake live geometry effects and place symbols once via `vectorcraft_effects::bake_document_placing_symbols` with `WrittenLayers { hidden: false, non_printing: true, hidden_objects: false }`; `painted_layers` strips `scene::DISTORTED_IMAGES_NOTE` since images are omitted (`out.images = true`).
- [lib.rs:import] and [lib.rs:import_pict] enforce document nesting limits on the imported `Document` via `limit_depth_noting(&mut warnings)`.
- [dib.rs:fitted] downscales images exceeding `MAX_SIDE` (`8192`) per side or `MAX_PIXELS` (`1 << 24`) total pixels using `Resample::Filter(FilterType::Triangle)` while clamping target dimensions to `>= 1`.
- [dib.rs:Rgba::to_png] validates pixel buffer length against `width * height` via `craft_image_codecs::Image::from_u8` before PNG encoding.
- [encode.rs:convert] keeps native `craft_metafile::write::Dash` only when `kind == Kind::Emf && native.emf_pen_draws()`, and otherwise flattens dashes via `vectorcraft_effects::stroke::dash` to preserve corner alignment; [encode.rs:write] deduplicates WMF loss warnings returned by `craft_metafile::write::wmf`.
- [scene.rs:MAX_NEST] Recursion across symbol instances, brush art, and pattern tiles in `Scene::node`, `Scene::fill`, and `Scene::stroke` is bounded by `nest < MAX_NEST` (`8`).
- [scene.rs:MAX_TILES] Total pattern tile instances across a scene are budgeted by `tiles_left` starting at `MAX_TILES` (`250_000`); fills exceeding `tiles_left` zero the budget, warn `TOO_MANY_TILES`, and fall back to `flat_fill`.
- [scene.rs:Scene::run] and [scene.rs:Scene::children] When `clips` is true, `Op::Clip` is always paired with a matching `Op::Unclip`; clipping containers hide all clipped art if `vectorcraft_effects::clip_outline` returns `None`.
- [scene.rs:Scene::gradient] Skips degenerate/non-finite areas (`long <= 1e-9 || !long.is_finite()`), clamps raster grid dimensions to `1..=MAX_GRADIENT_PX` (`512.0`), and clamps non-freeform gradient parameter `t` to `0.0..=1.0` (`0.0` if non-finite).
- [scene.rs:Scene::node] and [scene.rs:Scene::shape] Skip ruler guides, template nodes, invisible non-forced nodes, guide paths, out-of-region non-layer nodes (unless `whole_tiles` is set), empty paths, and non-positive or non-finite stroke widths.
- [scene.rs:Scene::decoded] Caches decoded/fitted images (and `None` failures) by key in `self.images`, rejecting empty blobs or zero-dimension images and emitting `UNDECODED` once on failure.
- [scene.rs:cropped] Returns the original image when `xf.determinant().abs() < 1e-12` or non-finite, returns `None` if the inverse-projected clip does not overlap the image bounds, and bounds pixel slicing with `.get(...)`.
- [scene.rs:merge_tiles] and [scene.rs:plain_fills] Merge grid/brick pattern tiles (`tiles_apart`) only when all non-empty tiles emit identical `(FillRule, [u8; 3])` sequences of plain fills and any tile clip is a convex polygon (`convex_polygon`) containing all path control points within `INSIDE_TOL` (`1e-6`).
- [import.rs:sane] and [import.rs:around] Reject non-finite or `> LIMIT` (`1e6`) coordinates (`FAR_AWAY`) and identify single-figure upright rectangles enclosing `frame` (within `1e-6` / `0.5` pt tolerance) as non-clipping full-frame rects.

## Side Effects
- [import/picture.rs:Mapper::text] and [import/picture.rs:Mapper::line] access the process-global font database singleton via `vectorcraft_text::FontDb::global()` for font style lookup and text layout.

## Verification
- Run: `cargo test -p vectorcraft-metafile`
