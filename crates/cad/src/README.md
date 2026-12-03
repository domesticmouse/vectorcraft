# crates/cad/src

## Overview
`crates/cad/src` (`vectorcraft-cad`) implements VectorCraft's in-memory CAD interchange layer for DXF and HP-GL/HP-GL/2 files. `lib.rs` defines the public DXF export API (`export`, `export_drawings`), version/color-depth/raster/preset types (`DxfVersion`, `ColorDepth`, `RasterFormat`, `Preserve`, `DxfOptions`, `DxfPreset`, `DxfOutput`, `DxfImage`), and re-exports the `aci`, `hpgl`, and `import` APIs. `aci.rs` maps between RGB colors and AutoCAD Color Index (ACI) palettes across depth modes. `scene.rs` provides the `Scene` walker that traverses a `vectorcraft_doc::Document` in paint order—expanding symbols and brush art and fitting lines, bulged polylines, circles, arcs, ellipses, splines, solid hatches, text runs, and encoded raster images—into an in-memory `DxfOutput` under strict entity, point, coordinate, nesting, and pixel-count budgets. `hpgl.rs` and `import.rs` provide detection, inspection, and resource-bounded import/export wrappers backed by the `hpgl/` submodule (HP-GL/HP-GL/2 lexer re-exports, plotter state machine, and multi-region plot writer) and `import/` submodule (DXF/CAD tag parsing, entity and `kurbo::BezPath` curve conversion, text escape decoding, and bounded `Document` assembly).

## Interface
- [lib.rs:hpgl] pub mod hpgl (HP-GL/2 import and export module)
- [lib.rs:import] pub mod import (DXF import module)
- [lib.rs:aci_rgb] pub use aci::aci_rgb (maps ACI index u8 to [u8; 3] RGB)
- [lib.rs:nearest_aci] pub use aci::nearest_aci (finds nearest ACI index for RGB within a ColorDepth)
- [lib.rs:DxfInfo] pub use import::DxfInfo (DXF metadata summary)
- [lib.rs:ImportOptions] pub use import::ImportOptions (DXF import configuration)
- [lib.rs:Imported] pub use import::Imported (imported Document and warnings)
- [lib.rs:import] pub use import::import (imports DXF bytes into Imported)
- [lib.rs:info] pub use import::info (inspects DXF bytes into DxfInfo)
- [lib.rs:is_dxf] pub use import::is_dxf (checks whether bytes look like ASCII or binary DXF)
- [lib.rs:DxfVersion] pub enum DxfVersion { R12, R13, R14, R2000, R2004, R2007, R2010, R2013, R2018 } with ALL, id, label, acadver, from_id, utf8, and From<DxfVersion> for craft_dxf::drawing::Format
- [lib.rs:ColorDepth] pub enum ColorDepth { Aci8, Aci16, Aci256, True } with ALL, id, label, from_id
- [lib.rs:RasterFormat] pub enum RasterFormat { Png, Jpeg } with ALL, id, label, extension, from_id
- [lib.rs:Preserve] pub enum Preserve { Appearance, Editability } with ALL, id, label, from_id
- [lib.rs:DxfOptions] pub struct DxfOptions (DXF export settings, implements Default)
- [lib.rs:DxfPreset] pub enum DxfPreset { Custom, Cnc } with ALL, id, label, from_id, options, of
- [lib.rs:DxfImage] pub struct DxfImage { pub name: String, pub bytes: Vec<u8> }
- [lib.rs:DxfOutput] pub struct DxfOutput { pub bytes: Vec<u8>, pub images: Vec<DxfImage>, pub warnings: Vec<String>, pub setting_notes: Vec<String> }
- [lib.rs:SCALE_RANGE] pub const SCALE_RANGE: std::ops::RangeInclusive<f64> = 1e-6..=1e6
- [lib.rs:export] pub fn export(doc: &Document, opts: &DxfOptions) -> Result<DxfOutput, String>
- [lib.rs:export_drawings] pub fn export_drawings(doc: &Document, opts: &DxfOptions, drawings: &[(Rect, bool)]) -> Result<Vec<DxfOutput>, String>
- [aci.rs:aci_rgb] pub fn aci_rgb(i: u8) -> [u8; 3]
- [aci.rs:nearest_aci] pub fn nearest_aci(rgb: [u8; 3], depth: ColorDepth) -> u8
- [hpgl.rs:write] pub mod write (HP-GL/2 export module)
- [hpgl.rs:HpglOptions] pub use write::HpglOptions
- [hpgl.rs:HpglOutput] pub use write::HpglOutput
- [hpgl.rs:Origin] pub use write::Origin
- [hpgl.rs:Version] pub use write::Version
- [hpgl.rs:export] pub use write::export
- [hpgl.rs:export_regions] pub use write::export_regions
- [hpgl.rs:is_hpgl] pub fn is_hpgl(bytes: &[u8]) -> bool
- [hpgl.rs:import] pub fn import(bytes: &[u8]) -> Result<Imported, String>
- [import.rs:BINARY_SENTINEL] pub use reader::BINARY_SENTINEL
- [import.rs:FIT_TO] pub const FIT_TO: (f64, f64) = (612.0, 792.0)
- [import.rs:ImportOptions] pub struct ImportOptions (DXF import configuration, implements Default)
- [import.rs:Imported] pub struct Imported { pub document: Document, pub warnings: Vec<String> }
- [import.rs:DxfInfo] pub struct DxfInfo { pub version: String, pub units: String, pub layouts: Vec<String>, pub layers: Vec<String>, pub unit: Unit, pub scale: f64 }
- [import.rs:is_dxf] pub fn is_dxf(bytes: &[u8]) -> bool
- [import.rs:info] pub fn info(bytes: &[u8]) -> Result<DxfInfo, String>
- [import.rs:import] pub fn import(bytes: &[u8], o: &ImportOptions) -> Result<Imported, String>
- [scene.rs:Scene] pub(crate) struct Scene<'a> (document-to-DXF scene walker holding drawing state, tables, extents, warnings, setting notes, and traversal budgets)
- [scene.rs:Scene::new] pub fn new(doc: &'a Document, o: &'a DxfOptions) -> Self (initializes the DXF scene walker with document-to-DXF affine transform, default layers/styles, and symbol node budget)
- [scene.rs:Scene::run] pub fn run(mut self) -> DxfOutput (walks doc.layers and returns serialized DXF bytes, encoded DxfImage payloads, warnings, and setting_notes)

### Subdirectories
- [hpgl](./hpgl/README.md) — Implements bounded HP-GL/HP-GL/2 import (via craft-plotter lexer re-exports and an in-memory plotter state machine) and multi-region vector plot export with budget-bounded clipping and nesting helpers.
- [import](./import/README.md) — `crates/cad/src/import` implements DXF/CAD drawing parsing (`reader.rs`), entity and `kurbo::BezPath` curve conversion (`entity.rs`, `curve.rs`), CAD text/MTEXT escape decoding (`text.rs`), and resource-bounded `vectorcraft_doc::Document` construction (`build.rs`).

## Invariants
- [lib.rs:export_drawings_with] Rejects non-finite opts.scale or values outside SCALE_RANGE (1e-6..=1e6) with Err, rejects any non-finite region coordinates in drawings with Err, and returns Ok(vec![]) when drawings is empty.
- [lib.rs:bake_for_drawings] Bakes live geometry effects and places unclipped symbol art once across all drawings via vectorcraft_effects::bake_document_placing_symbols.
- [lib.rs:DxfPreset::of] Classifies DxfOptions as DxfPreset::Cnc only when all 11 preset options match DxfPreset::Cnc.options(), ignoring region and crop.
- [aci.rs:candidates] Constrains nearest_aci index search to 1..=8 (Aci8), 1..=9 / 30 / 250..=255 (Aci16), or 1..=255 (Aci256 and True).
- [hpgl.rs:holds_instructions] Inspects up to 8 instructions or 4096 bytes past the first instruction; requires at least one known PLAYED/IGNORED opcode, requires the first opcode to be in FIRST when strict is true (is_hpgl), and accepts unknown opcodes only when followed by semicolon-terminated parameters (closed_params).
- [hpgl.rs:import] Stops parsing and executing instructions once plot.full becomes true, and returns Err if holds_instructions(..., false) fails.
- [hpgl.rs:build] Filters out shapes with non-finite visual_bounds, defaults empty/non-finite artboards to 612.0 x 792.0, and clamps Document width and height to at least 1.0 pt.
- [hpgl.rs:node] Scales plotter units to points by PT_PER_PLU (72.0 / 1016.0) with Y-axis inversion and clamps stroke width to at least THINNEST (0.25 pt).
- [import.rs:is_dxf] Checks for reader::BINARY_SENTINEL or inspects up to the first 1024 bytes (stripping leading UTF-8 BOM, empty lines, and 999 comment tag pairs) requiring the first non-comment tag pair to be ("0", "SECTION").
- [import.rs:tags] Rejects DWG headers (b"AC10" or b"AC1."), empty tag streams, and parse errors with Err, while forwarding any parse_recovering line truncation as a warning string.
- [import.rs:info] Rejects parsed drawings with d.sections == 0 as Err("not a DXF drawing").
- [import.rs:import] Validates fit_to dimensions are positive with max <= build::MAX_EXTENT, validates optional scale is finite within SCALE_RANGE (1e-6..=1e6), requires d.sections > 0 and an existing layout, and caps document nesting depth via document.limit_depth_noting.
- [scene.rs:Scene::run] Emits `NO_TRUE_COLOR` if `colors == ColorDepth::True && !version.true_color()`, writes `$INSUNITS` only when `(o.scale - 1.0).abs() < 1e-12` (else `0`), defaults empty extents to `[0.0, 0.0, r.width() * k, r.height() * k]`, and sets metric only for `Millimeters`/`Centimeters`/`Meters`.
- [scene.rs:Scene::node] Stops traversing and warns once emitted handles beyond `fixed::FIRST_FREE` exceed `MAX_ENTITIES` (`10_000_000`); skips ruler guides, template nodes, guide paths, invisible non-layer nodes (unless forced), and cropped non-overlapping/unboundable non-container nodes when `o.crop && !layer`; enforces `MAX_NEST` and `vectorcraft_doc::MAX_SYMBOL_NODES` (initialized from `crate::expansion_test::initial_used()` under `cfg!(test)` or `0` otherwise in `[scene.rs:Scene::new]`) for `SymbolInstance` expansion; warns `CLIPPING` in `[scene.rs:Scene::children]` and `note_losses` for non-Normal blend modes, active opacity masks, and visible raster effects.
- [scene.rs:Scene::stroke] Caps recursive brush art expansion in `Preserve::Appearance` at `self.nest < MAX_NEST`; outlines strokes via `stroke::outline_region` when `o.alter_paths && !(lined && line_keeps_width)` or `Preserve::Appearance && !lined` (`lined` requires `stroke::is_plain` and `starts_with_pattern`), and warns `STROKE_EXTRAS` on non-plain lines.
- [scene.rs:polygons] Drops paths whose `control_box` coordinates are non-finite or exceed `MAX_COORD` (`1e9`) and caps curve flattening at `MAX_POINTS` (`100_000` in tests, `4_000_000` otherwise) kept points and `MAX_FLATTEN_SEGMENTS` (`4 * MAX_POINTS`) segments at `FLATNESS` (`0.05 pt`), retaining loops with `>= 2` points (`>= 3` points in `[scene.rs:Scene::area]`, which warns `NO_FILLS` on R12, normalizes multi-subpath `NonZero` fills via `try_normalize`, and emits `HATCHES_OFF` when `!o.include_hatches`).
- [scene.rs:circular_subpath] Requires strictly cubic segments within radial tolerance `(radius.min(extent) * 5e-4).max(1e-6)`, monotonic angular progression, and turn within `1e-3` of `TAU` (closed) or in `[1e-6, TAU - 1e-3)` (open); `[scene.rs:Scene::circular]` also requires `sub.closed == geometrically_closed` (`<= 1e-9`) and finite radius `> 1e-12` before emitting `CIRCLE` or `ARC`.
- [scene.rs:elliptical_subpath] Fits only closed 4-cubic subpaths whose inverse-transformed unit circle passes `circular_subpath` with center offset `<= 5e-4` and `|radius - 1.0| <= 5e-4`; `[scene.rs:Scene::elliptical]` falls back to `SPLINE` when minor/major ratio `< 1e-6` or non-finite.
- [scene.rs:bulged_subpath] Limits each fitted circular bulge arc run to at most `MAX_ARC_RUN` (`64`) consecutive cubic segments.
- [scene.rs:symbol_name] Sanitizes and truncates DXF layer and text style names to 255 chars (DXF 2000+) or 31 uppercase `[A-Z0-9$-_]` chars (pre-R2000); `[scene.rs:Names::unique]` replaces empty bases with `"Layer"` and guarantees case-insensitive uniqueness via `_N` suffixes while preserving reserved names (`"0"`, `"Defpoints"`, `STANDARD_STYLE`).
- [scene.rs:Scene::text] Outlines text via `vectorcraft_effects::outline_text` when `Preserve::Appearance`, `o.outline_text`, or `TextKind::OnPath`, otherwise truncates emitted `TEXT` entity strings to `MAX_TEXT` (`250`) chars, warns `TYPE_ITEMS` on non-empty appearance items, and skips text objects whose baseline scale `along <= 1e-12`.
- [scene.rs:Scene::lineweight] Snaps stroke widths to the 24 discrete DXF `LINEWEIGHTS` (`0..=211` hundredths of a mm, ending at `211` = 2.11 mm), and checks `hundredths > f64::from(max) + 5.0` before warning `WIDE_LINES` (warning only above 2.16 mm due to `+ 5.0` rounding slack).
- [scene.rs:Scene::encode_image] Checks header dimensions via `vectorcraft_doc::header_size` before decoding and rejects images exceeding `MAX_IMAGE_PIXELS` (`64 << 20` pixels), empty/undecodable blobs, or encoding failures with `Err(String)`, which `[scene.rs:Scene::image_def]` caches as `None` in `by_key` and warns once without panicking (`[scene.rs:Scene::image]` warns `NO_IMAGES` on R12 and records `IMAGES_OFF` when `!o.include_images`).
- [scene.rs:Scene::style] Clamps accumulated container and item opacity to `0.0..=1.0` and only emits DXF alpha when `version.true_color()` is true and `opacity < 0.998` (warning `NO_TRANSPARENCY` otherwise).
- [scene.rs:Scene::handle] Allocates non-decreasing DXF handles from `fixed::FIRST_FREE` using `saturating_add(1)`.

## Side Effects
- [scene.rs:Scene::text] Reads the global font database singleton via `vectorcraft_text::FontDb::global()` for font height resolution and text layout; under `#[cfg(test)]`, `[scene.rs:Scene::new]` reads thread-local `crate::expansion_test::initial_used()`. No file I/O, network, env var, or process side effects exist in `lib.rs`, `aci.rs`, `hpgl.rs`, `import.rs`, or `scene.rs`.
- [import/build.rs:fill_span] Reads the global font database singleton via vectorcraft_text::FontDb::global() to measure laid-out text lines for Span::Fit and Span::Aligned scaling; no file I/O, network, env var, or process side effects exist in `import/build.rs` or `import/curve.rs`.

## Verification
- Run: `cargo test -p vectorcraft-cad`
