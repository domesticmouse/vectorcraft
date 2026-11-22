# crates/metafile/src

## Overview
`vectorcraft-metafile` (`crates/metafile/src`) implements metafile export and import for VectorCraft documents across EMF, EMF+, WMF, and QuickDraw PICT v1/v2 formats:
- **Public API (`lib.rs`)**: Exposes format sniffing (`sniff`, `is_pict`), region-validated export (`export`, `check_regions`, `export_regions`) returning `Output`, and bounded document import (`import`, `import_pict`) returning `Imported` or `Picture` with warnings.
- **Export pipeline (`scene.rs`, `emf.rs`, `wmf.rs`, `dib.rs`, `bytes.rs`)**: `Scene` walks visible document nodes in paint order over a region—flattening/rasterizing gradients, pattern fills, dashed strokes, clips, and decoded images into `Op` primitives—with bounded nesting, tile/pixel budgets, and deduplicated loss warnings. `emf.rs` and `wmf.rs` serialize `Op` streams into EMF and placeable WMF binary records using little-endian buffer helpers (`bytes.rs`) and DIB pixel encoders (`dib.rs`).
- **Import pipeline (`import.rs`, `import/`)**: `import.rs` provides the shared `Player` state machine enforcing node, clip-depth, coordinate, and pixel budgets, delegating to `./import/` for bounded QuickDraw PICT v1/v2 playback (`pict.rs`) and `craft_metafile`-backed EMF/EMF+/WMF translation (`picture.rs`) into `vectorcraft_doc::Document` nodes and import warnings.

## Interface
- [lib.rs:Kind] pub enum Kind { Emf, Wmf } with pub fn id(self) -> &'static str
- [lib.rs:sniff] pub fn sniff(bytes: &[u8]) -> Option<Kind>
- [lib.rs:Output] pub struct Output { pub bytes: Vec<u8>, pub warnings: Vec<String> }
- [lib.rs:export] pub fn export(doc: &Document, region: Rect, kind: Kind) -> Result<Output, String>
- [lib.rs:check_regions] pub fn check_regions(regions: &[Rect]) -> Result<(), String>
- [lib.rs:export_regions] pub fn export_regions(doc: &Document, regions: &[Rect], kind: Kind) -> Result<Vec<Output>, String>
- [lib.rs:Imported] pub struct Imported { pub document: Document, pub kind: Kind, pub warnings: Vec<String> }
- [lib.rs:import] pub fn import(bytes: &[u8]) -> Result<Imported, String>
- [lib.rs:Picture] pub struct Picture { pub document: Document, pub warnings: Vec<String> }
- [lib.rs:is_pict] pub fn is_pict(bytes: &[u8]) -> bool
- [lib.rs:import_pict] pub fn import_pict(bytes: &[u8]) -> Result<Picture, String>
- [bytes.rs:Out] pub(crate) struct Out(pub Vec<u8>) with len, u16, i16, u32, i32, f32, bytes, pad, set_u32, set_i32
- [dib.rs:MAX_READ_SIDE] pub(crate) const MAX_READ_SIDE: u32 = 1 << 15
- [dib.rs:MAX_READ_PIXELS] pub(crate) const MAX_READ_PIXELS: u64 = 1 << 26
- [dib.rs:MAX_FILE_PIXELS] pub(crate) const MAX_FILE_PIXELS: u64 = 1 << 28
- [dib.rs:OVER_BUDGET] pub(crate) const OVER_BUDGET: &str
- [dib.rs:Rgba] pub(crate) struct Rgba { pub width: u32, pub height: u32, pub pixels: Vec<u8> } with fitted, opaque, to_png
- [dib.rs:rgb24] pub(crate) fn rgb24(img: &Rgba, opacity: f32) -> (Vec<u8>, Vec<u8>)
- [dib.rs:bgra32] pub(crate) fn bgra32(img: &Rgba, opacity: f32) -> (Vec<u8>, Vec<u8>)
- [dib.rs:charge] pub(crate) fn charge(w: u32, h: u32, left: &mut u64) -> Result<(), String>
- [scene.rs:Pen] pub(crate) struct Pen { pub rgb: [u8; 3], pub width: f64, pub cap: LineCap, pub join: LineJoin, pub miter: f64, pub dash: Option<Dash> }
- [scene.rs:Op] pub(crate) enum Op { Fill { path: BezPath, rule: FillRule, rgb: [u8; 3] }, Stroke { path: BezPath, pen: Pen }, Image { image: Arc<Rgba>, xf: Affine, opacity: f32 }, Clip { path: BezPath, rule: FillRule }, Unclip }
- [scene.rs:dashed] pub(crate) fn dashed(bp: &BezPath, dash: Option<&Dash>) -> BezPath: cuts a path into dash segments using vectorcraft_effects::stroke::dash when a dash pattern applies.
- [scene.rs:Scene] pub(crate) struct Scene<'a> with pub fn new(doc: &'a Document, region: Rect, clips: bool) -> Self and pub fn run(mut self) -> (Vec<Op>, Vec<String>): walks visible document nodes in paint order over a region to produce Ops and loss warnings.
- [emf.rs:HEADER] pub(crate) EMF record type constants (HEADER, POLYBEZIERTO, POLYLINETO, EOF, SETBKMODE, SETPOLYFILLMODE, MOVETOEX, SAVEDC, RESTOREDC, SETWORLDTRANSFORM, MODIFYWORLDTRANSFORM, SELECTOBJECT, CREATEBRUSHINDIRECT, DELETEOBJECT, SETMITERLIMIT, BEGINPATH, ENDPATH, CLOSEFIGURE, FILLPATH, STROKEPATH, SELECTCLIPPATH, STRETCHDIBITS, EXTCREATEPEN, ALPHABLEND)
- [emf.rs:SIGNATURE] pub(crate) const SIGNATURE: u32 = 0x464D_4520; also PS_GEOMETRIC, PS_USERSTYLE, PS_ENDCAP_SQUARE, PS_ENDCAP_FLAT, PS_JOIN_BEVEL, PS_JOIN_MITER, SRCCOPY, UNITS_PER_PT
- [emf.rs:is_emf] pub(crate) fn is_emf(bytes: &[u8]) -> bool
- [emf.rs:colorref] pub(crate) fn colorref(rgb: [u8; 3]) -> u32
- [emf.rs:write] pub(crate) fn write(ops: &[Op], region: Rect, title: &str) -> Vec<u8>
- [wmf.rs:PLACEABLE_KEY] pub(crate) const PLACEABLE_KEY: u32 = 0x9AC6_CDD7: magic key for a placeable WMF header.
- [wmf.rs:EOF] pub(crate) const EOF: u16 = 0x0000; [wmf.rs:SETBKMODE] 0x0102; [wmf.rs:SETMAPMODE] 0x0103; [wmf.rs:SETPOLYFILLMODE] 0x0106; [wmf.rs:SETWINDOWORG] 0x020B; [wmf.rs:SETWINDOWEXT] 0x020C; [wmf.rs:SELECTOBJECT] 0x012D; [wmf.rs:DELETEOBJECT] 0x01F0; [wmf.rs:CREATEPENINDIRECT] 0x02FA; [wmf.rs:CREATEBRUSHINDIRECT] 0x02FC; [wmf.rs:POLYGON] 0x0324; [wmf.rs:POLYLINE] 0x0325; [wmf.rs:POLYPOLYGON] 0x0538; [wmf.rs:STRETCHDIB] 0x0F43: MS-WMF record function constants.
- [wmf.rs:is_wmf] pub(crate) fn is_wmf(bytes: &[u8]) -> bool: detects placeable or memory/disk WMF headers.
- [wmf.rs:units_per_inch] pub(crate) fn units_per_inch(w: f64, h: f64) -> u16: computes logical units per inch up to MAX_INCH (1440) fitting within 16-bit signed bounds.
- [wmf.rs:checksum] pub(crate) fn checksum(header: &[u8]) -> u16: computes the XOR checksum of the first ten 16-bit LE words of a placeable WMF header.
- [wmf.rs:write] pub(crate) fn write(ops: &[Op], region: Rect, warnings: &mut Vec<String>) -> Vec<u8>: serializes flattened Ops into a placeable WMF byte buffer and appends image-loss warnings.
- [import.rs:pict] pub(crate) mod pict
- [import.rs:SRCCOPY] pub(crate) const SRCCOPY: u32 = 0x00CC_0020
- [import.rs:PS_NULL] pub(crate) const PS_NULL: u32 = 5
- [import.rs:PenObj] pub(crate) struct PenObj { pub style: u32, pub width: f64, pub color: [u8; 3], pub entries: Vec<f64> } with solid
- [import.rs:FontObj] pub(crate) struct FontObj { pub height: f64, pub escapement: f64, pub weight: i32, pub italic: bool, pub face: String }
- [import.rs:Player] pub(crate) struct Player { pub pixels_left: u64, ... } with warn, flush, image, image_xf, text
- [import.rs:round_rect] pub(crate) fn round_rect(r: Rect, rx: f64, ry: f64) -> BezPath
- [import.rs:import] pub(crate) fn import(bytes: &[u8]) -> Result<Imported, String>
- [import/pict.rs:is_pict] pub(crate) fn is_pict(bytes: &[u8]) -> bool: checks if bytes contain a QuickDraw PICT v2 signature at offset 512 (after file header) or 0 with a positive-area frame.
- [import/pict.rs:play] pub(crate) fn play(bytes: &[u8]) -> Result<Imported, String>: decodes a QuickDraw PICT v1/v2 byte stream into an Imported document with warnings.
- [import/picture.rs:import] pub(crate) fn import(bytes: &[u8]) -> Result<Imported, String>: parses an EMF or WMF byte slice via craft_metafile and maps its items and diagnostics into an Imported document.

### Subdirectories
- [import](./import/README.md) — Bounded QuickDraw PICT v1/v2 playback (`pict.rs`) and `craft_metafile` EMF/WMF translation (`picture.rs`) producing `vectorcraft_doc::Document` nodes and import warnings.

## Invariants
- [lib.rs:check_regions] and [lib.rs:export_regions] reject any region whose normalized bounds have non-finite coordinates or width <= 0.0 or height <= 0.0 ("the export region is empty") before writing any output; empty region slices return Ok(Vec::new()).
- [lib.rs:import] and [lib.rs:import_pict] enforce document nesting limits on the imported Document via limit_depth_noting(&mut warnings).
- [bytes.rs:Out::set_u32] and [bytes.rs:Out::set_i32] use bounds-checked get_mut(at..at + 4) so out-of-range writes are no-ops without panicking; [bytes.rs:Out::pad] pads to a multiple of n bytes.
- [dib.rs:Rgba::fitted] downscales images exceeding MAX_SIDE (8192) per side or MAX_PIXELS (1 << 24) total pixels while clamping target dimensions to >= 1.
- [dib.rs:stride] computes 4-byte-padded row stride using checked_mul and usize::try_from, returning None on overflow.
- [dib.rs:rgb24] and [dib.rs:bgra32] clamp opacity to 0.0..=1.0 and write rows bottom-up using checked_sub and get_mut.
- [dib.rs:charge] deducts w * h from the pixel budget via checked_sub, returning Err(OVER_BUDGET) if insufficient budget remains.
- [scene.rs:MAX_NEST] Recursion across symbol instances, brush art, and pattern tiles in Scene::node, Scene::fill, and Scene::stroke is bounded by nest < MAX_NEST (8).
- [scene.rs:MAX_TILES] Total pattern tile instances across a scene are budgeted by tiles_left starting at MAX_TILES (250_000); fills exceeding tiles_left zero the budget, warn TOO_MANY_TILES, and fall back to flat_fill.
- [scene.rs:Scene::run] and [scene.rs:Scene::children] When clips is true, Op::Clip is always paired with a matching Op::Unclip; clipping containers hide all clipped art if vectorcraft_effects::clip_outline returns None.
- [scene.rs:Scene::gradient] Skips degenerate/non-finite areas (long <= 1e-9 or !long.is_finite()), clamps raster grid dimensions to 1..=MAX_GRADIENT_PX (512.0), and clamps non-freeform gradient parameter t to 0.0..=1.0 (0.0 if non-finite).
- [scene.rs:Scene::node] and [scene.rs:Scene::shape] Skip ruler guides, template nodes, invisible non-forced nodes, guide paths, out-of-region non-layer nodes (unless whole_tiles is set), empty paths, and non-positive or non-finite stroke widths.
- [scene.rs:Scene::decoded] Caches decoded/fitted images (and None failures) by key in self.images, rejecting empty blobs or zero-dimension images and emitting UNDECODED once on failure.
- [scene.rs:cropped] Returns the original image when xf.determinant() is < 1e-12 or non-finite, returns None if the inverse-projected clip does not overlap the image bounds, and bounds pixel slicing with .get(...).
- [scene.rs:merge_tiles] and [scene.rs:plain_fills] Merge grid/brick pattern tiles (tiles_apart) only when all non-empty tiles emit identical (FillRule, [u8; 3]) sequences of plain fills and any tile clip is a convex polygon (convex_polygon) containing all path control points within INSIDE_TOL (1e-6).
- [emf.rs:is_emf] validates HEADER (1) at offset 0 and SIGNATURE (0x464D_4520) at offset 40 using bounds-checked .get(...) slicing.
- [emf.rs:Writer::record] pads every EMF record to a 4-byte boundary and patches the computed byte size at record offset 4..8; [emf.rs:Writer::header] caps UTF-16 title length at 200 chars.
- [emf.rs:Writer::finish] intersects accumulated device bounds with frame and writes [0, 0, -1, -1] when empty or inverted; [emf.rs:Writer::dev] maps non-finite coordinates to 0 and clamps finite coordinates to [-MAX_COORD, MAX_COORD] (1e9).
- [emf.rs:Writer::pen] uses native PS_USERSTYLE only when dash offset < 1e-9, entry count <= MAX_STYLE (16), and all entries round to >= 1 unit (otherwise falls back to scene::dashed); clamps miter limit to 1.0..=1000.0 and pen width to 1.0..=1e9.
- [emf.rs:Writer::release] reselects stock WHITE_BRUSH/NULL_PEN and deletes custom BRUSH/PEN slots before SAVEDC, RESTOREDC, and EOF; [emf.rs:Writer::image] skips zero-sized images, opacity <= 0.0, non-finite transforms, or near-singular transforms (|det| < 1e-12), and restores identity world transform afterwards.
- [wmf.rs:is_wmf] Reads header fields via slice .get(...) without panicking.
- [wmf.rs:units_per_inch], [wmf.rs:Writer::dev], and [wmf.rs:Writer::image] Clamp units per inch to 1..=MAX_INCH (1440) and finite device coordinates to -MAX_I16..=MAX_I16 (-32767.0..=32767.0), mapping non-finite coordinates in dev() to 0 and skipping images with non-finite transforms, zero dimensions, or opacity <= 0.0.
- [wmf.rs:Writer::points] Drops consecutive duplicate device coordinates and downsamples point slices exceeding MAX_POINTS (32767) while retaining the final point.
- [wmf.rs:Writer::record], [wmf.rs:write], and [wmf.rs:Writer::fill] Pad every WMF record to 2-byte alignment, reserve slots 0 (NULL_PEN) and 1 (NULL_BRUSH), delete allocated pen/brush slots before EOF, chunk POLYPOLYGON records to at most u16::MAX polygons, and deduplicate warning strings.
- [import.rs:Player::new] initializes pixels_left to dib::MAX_FILE_PIXELS (1 << 28) and clamps artboard dimensions to 1.0..=LIMIT (1e6), defaulting non-finite dimensions to 1.0.
- [import.rs:Player::push] caps emitted nodes at MAX_NODES (1 << 20) and drops nodes whose visual_bounds fail sane() (non-finite or |coord| > LIMIT = 1e6), emitting FAR_AWAY warning.
- [import.rs:Player::push_clip] drops non-sane clip bounds (FAR_AWAY), skips full-frame upright rectangle clips (around()), and caps clip stack depth at MAX_NEST.
- [import.rs:Player::image] skips raster operations other than SRCCOPY (warning SKIPPED_ROPS), maps OVER_BUDGET to TOO_MANY_PIXELS and other image errors to BAD_IMAGE; [import.rs:Player::image_xf] skips zero-sized images and non-finite or near-singular transforms (|det| < 1e-12), clamping opacity to 0.0..=1.0.
- [import/pict.rs:Be] Big-endian slice reader uses checked_add and slice .get(...), returning Option without panicking or reading past buffer bounds.
- [import/pict.rs:header] Valid PICT headers require positive frame width and height (frame.width() > 0.0 && frame.height() > 0.0) plus either v1 opcode [0x11, 0x01] or v2 signature [0x00, 0x11, 0x02, 0xFF, 0x0C, 0x00].
- [import/pict.rs:is_pict] probes offsets FILE_HEADER (512) and 0 and returns true only for version 2 PICT headers ([0x00, 0x11, 0x02, 0xFF, 0x0C, 0x00]).
- [import/pict.rs:play] Opcode loop is bounded by MAX_OPS (1 << 22), aligns v2 opcodes to even byte offsets, stops cleanly on end opcode 0x00FF or truncated data (emitting NOT_PICT error if no header, CUT_SHORT or TOO_MANY_OPS warnings, and NOTHING if output is empty), and flushes pending lines on completion.
- [import/pict.rs:region] Region scanline decompression charges steps via spend against MAX_REGION_WORK (1 << 28) and caps decomposed/emitted rectangles at MAX_RECTS (1 << 16), aborting oversized regions with a warning ([import/pict.rs:bands]).
- [import/pict.rs:PixMap] Restricts decodable bit depths to 1, 2, 4, 8, 16, or 32 with unpacked row lengths within need..=need + ROW_SLACK (64).
- [import/pict.rs:Pict::charge] and [import/pict.rs:Pict::bits] bound row and pixel allocations via MAX_FILE_ROW_BYTES (1 << 30), MAX_ROW_BYTES (1 << 28), dib::MAX_READ_PIXELS, and p.pixels_left, while [import/pict.rs:Pict::pix_pat] enforces MAX_PATTERN_PIXELS (1 << 16) and MAX_PATTERN_ROW_BYTES (1 << 20).
- [import/pict.rs:Pict::jpeg] QuickTime JPEG decoding enforces craft_image_codecs::DecodeOptions limits (dib::MAX_READ_SIDE and dib::MAX_READ_PIXELS.min(self.p.pixels_left)) and deducts decoded dimensions from self.p.pixels_left.

## Side Effects
- [import.rs:Player::text] reads the process-global font database singleton via vectorcraft_text::FontDb::global() during text layout.
- [import/picture.rs:Mapper::text] and [import/picture.rs:Mapper::line] access the process-global font database singleton via vectorcraft_text::FontDb::global() for font style lookup and text layout.

## Verification
- Run: `cargo test -p vectorcraft-metafile`
