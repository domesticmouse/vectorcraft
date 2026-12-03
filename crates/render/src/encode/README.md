# crates/render/src/encode

## Overview
`crates/render/src/encode` is the raster encoding and palette-processing subsystem of `vectorcraft-render`. It is organized into three functional groups:

1. **Standard Raster Image Encoders (`bmp.rs`, `gif.rs`, `jpeg.rs`, `png.rs`, `tga.rs`, `tiff.rs`)**:
   - Validate pixel dimensions, bit depths, color models, and buffer sizes before generating in-memory encoded byte streams.
   - `bmp.rs` supports Windows and OS/2 BMP depths with optional RLE, top-down ordering, and grayscale output; `gif.rs` encodes indexed buffers with optional interlacing; `png.rs` encodes RGBA, gray+alpha, and indexed PNGs with `pHYs`, `sRGB`, `tEXt`/`iTXt` chunk helpers.
   - `jpeg.rs` supports RGB, CMYK, and Gray encoding across Baseline, Optimized, and Progressive scan methods, replacing JFIF with Exif resolution headers for CMYK and reading global CMS state for color separation and ICC profile embedding.
   - `tga.rs` encodes uncompressed 16/24/32-bit Targa images; `tiff.rs` implements baseline TIFF 6.0 encoding with None/LZW/PackBits compression, little/big-endian byte order, strip chunking, and optional ICC profiles.

2. **PSD Encoding and Type Layer Export (`psd.rs`, `psd_type.rs`)**:
   - `psd.rs` encodes flat and layered 8-bpc RGB, Gray, and CMYK PSD files with PackBits RLE, optional ICC profiles, and slice resource 1050, and exports `Document` regions via a `Renderer`.
   - `psd_type.rs` validates `TextObject` eligibility and serializes editable `TySh` type tool descriptors and `EngineData` blocks for point-type layers, querying the global font database for glyph coverage.

3. **Palette Quantization and Web Post-Processing (`quantize.rs`, `web.rs`)**:
   - `quantize.rs` performs pure in-memory color reduction, palette locking, fixed-palette mapping, and dithering (`None`, `Diffusion`, `Pattern`, `Noise`) to produce `Indexed` images.
   - `web.rs` provides web-safe snapping, transparency index normalization, lossy error diffusion, palette sorting, and GIF/JPEG comment injection without I/O or global state mutation.

## Interface
- [bmp.rs:DEPTHS] `pub const DEPTHS: [u8; 6]` ([1, 4, 8, 16, 24, 32])
- [bmp.rs:OS2_DEPTHS] `pub const OS2_DEPTHS: [u8; 4]` ([1, 4, 8, 24])
- [bmp.rs:BmpOptions] `pub struct BmpOptions` (fields: `os2`, `depth`, `rle`, `top_down`, `gray`; `Default`, `pub fn check(&self) -> Result<(), String>`)
- [bmp.rs:encode] `pub fn encode(rgba: &[u8], width: u32, height: u32, ppi: f64, o: &BmpOptions, palette: &PaletteOptions) -> Result<Vec<u8>, String>`
- [gif.rs:encode] `pub fn encode(img: &Indexed, interlaced: bool) -> Result<Vec<u8>, String>`
- [jpeg.rs:ColorModel] `pub enum ColorModel` (`Rgb`, `Cmyk`, `Gray`; `ALL`, `id`, `label`, `from_id`, `channels`, `pub(crate) fn profile`)
- [jpeg.rs:Method] `pub enum Method` (`Baseline`, `Optimized`, `Progressive`; `ALL`, `id`, `label`, `from_id`)
- [jpeg.rs:SCANS] `pub const SCANS: std::ops::RangeInclusive<u8>` (`3..=5`)
- [jpeg.rs:JpegOptions] `pub struct JpegOptions` (fields: `color_model`, `method`, `scans`, `embed_icc`; `Default`)
- [jpeg.rs:encode] `pub fn encode(px: &[u8], width: u32, height: u32, quality: u8, ppi: Option<f64>, o: &JpegOptions) -> Result<Vec<u8>, String>`
- [jpeg.rs:screen_pixels] `pub(crate) fn screen_pixels(img: &Rendered, gray: bool) -> Vec<u8>`
- [jpeg.rs:to_gray] `pub(crate) fn to_gray() -> impl Fn([u8; 3]) -> u8`
- [jpeg.rs:separated] `pub(crate) fn separated(img: &Rendered) -> Vec<u8>`
- [png.rs:PngOptions] `pub struct PngOptions` (fields: `ppi`, `interlaced`; `Default`)
- [png.rs:pixels_per_metre] `pub fn pixels_per_metre(ppi: f64) -> u32`
- [png.rs:phys_chunk] `pub fn phys_chunk(x: f64, y: f64) -> Vec<u8>`
- [png.rs:encode] `pub fn encode(rgba: &[u8], width: u32, height: u32, o: &PngOptions) -> Result<Vec<u8>, String>`
- [png.rs:encode_gray] `pub fn encode_gray(gray_alpha: &[u8], width: u32, height: u32, o: &PngOptions) -> Result<Vec<u8>, String>`
- [png.rs:encode_indexed] `pub fn encode_indexed(img: &Indexed, o: &PngOptions) -> Result<Vec<u8>, String>`
- [png.rs:with_text] `pub fn with_text(png: Vec<u8>, entries: &[(&str, Cow<str>)]) -> Vec<u8>`
- [png.rs:with_srgb] `pub fn with_srgb(png: Vec<u8>) -> Vec<u8>`
- [png.rs:pack] `pub(super) fn pack(px: &[u8], w: u32, h: u32, bits: u8) -> Cow<'_, [u8]>`
- [psd.rs:MAX_SIDE] pub const MAX_SIDE: u32 = 30_000 (maximum pixels per side for PSD)
- [psd.rs:PsdOptions] pub struct PsdOptions (options for color_model, layers, max_editability, preserve_text, hidden_layers, embed_icc; implements Default)
- [psd.rs:encode] pub fn encode(img: &Rendered, ppi: f64, o: &PsdOptions) -> Result<Vec<u8>, String> (encodes a flat PSD from a Rendered buffer)
- [psd.rs:export] pub(crate) fn export(r: &mut Renderer, doc: &Document, region: Rect, opts: &RasterExportOptions) -> Result<Vec<u8>, String> (exports a Document region as a flat or layered PSD with optional slices and type layers)
- [psd.rs:MAX_SLICES] pub(crate) const MAX_SLICES: usize = 10_000
- [psd.rs:MAX_SLICE_TEXT] pub(crate) const MAX_SLICE_TEXT: usize = 65_536
- [psd.rs:room] pub(crate) fn room(len: usize, units: usize) -> Result<(), String> (checks 4 GB limit for slice UTF-16 strings)
- [psd_type.rs:editable] pub(super) fn editable(n: &Node) -> Option<&TextObject> (checks whether a text Node qualifies for an editable PSD TySh type layer)
- [psd_type.rs:type_block] pub(super) fn type_block(t: &TextObject, origin: Point, px: f64, ink: Rect, aa: TypeAntiAlias) -> Vec<u8> (builds the PSD TySh type tool descriptor and EngineData block)
- [quantize.rs:Reduction] enum (Perceptual, Selective, Adaptive, Web, BlackWhite, Gray) with ALL, id, label, from_id
- [quantize.rs:Dither] enum (None, Diffusion, Pattern, Noise) with ALL, id, label, from_id
- [quantize.rs:PaletteOptions] struct (colors, reduction, dither, dither_amount, transparency, matte, transparency_dither, transparency_dither_amount) and Default impl
- [quantize.rs:Indexed] struct (width, height, palette, transparent, indices)
- [quantize.rs:quantize] fn(rgba, width, height, o) -> Indexed
- [quantize.rs:quantize_locked] fn(rgba, width, height, o, locked) -> Indexed
- [quantize.rs:quantize_to] fn(rgba, width, height, o, palette) -> Indexed
- [quantize.rs:nearest_entries] pub fn nearest_entries(rgba: &[u8], width: u32, o: &PaletteOptions, palette: &[[u8; 3]], mut f: impl FnMut(Option<usize>))
- [quantize.rs:clear_mask] pub fn clear_mask(rgba: &[u8], width: u32, o: &PaletteOptions) -> Vec<bool>
- [quantize.rs:luma] pub(super) fn([r, g, b]) -> u8
- [quantize.rs:web_safe] fn([u8; 3]) -> [u8; 3]
- [tga.rs:DEPTHS] pub const [u8; 3] = [16, 24, 32]
- [tga.rs:TgaOptions] struct (depth) with Default and check(&self) -> Result<(), String>
- [tga.rs:encode] fn(rgba, width, height, o) -> Result<Vec<u8>, String>
- [tiff.rs:ByteOrder] enum (Little, Big) with ALL, id, label, from_id
- [tiff.rs:Compression] enum (None, Lzw, PackBits)
- [tiff.rs:Photometric] enum (WhiteIsZero, BlackIsZero, Rgb, Separated)
- [tiff.rs:Image] struct (width, height, data, photometric, samples, bits, alpha)
- [tiff.rs:Layout] struct (byte_order, compression, ppi, icc)
- [tiff.rs:write] fn(img: &Image, l: &Layout) -> Result<Vec<u8>, String>
- [tiff.rs:packbits] fn(data: &[u8], out: &mut Vec<u8>)
- [tiff.rs:TiffOptions] struct (color_model, lzw, byte_order, embed_icc) and Default impl
- [tiff.rs:encode] fn(img: &Rendered, ppi, o) -> Result<Vec<u8>, String>
- [tiff.rs:encode_samples] pub(crate) fn(px, width, height, ppi, o) -> Result<Vec<u8>, String>
- [web.rs:ColorSort] enum (None, Hue, Luminance, Popularity) with ALL, id, label, from_id
- [web.rs:snap] fn(c, tolerance) -> Option<[u8; 3]>
- [web.rs:to_transparent] fn(ix: &mut Indexed, mapped) -> Vec<Option<u8>>
- [web.rs:lossy] fn(ix: &mut Indexed, rgba, amount, fixed)
- [web.rs:sort] fn(ix: &mut Indexed, order: ColorSort) -> Vec<usize>
- [web.rs:gif_comment] fn(gif: Vec<u8>, text: &str) -> Vec<u8>
- [web.rs:jpeg_comment] fn(jpeg: Vec<u8>, text: &str) -> Vec<u8>

## Invariants
- [bmp.rs:BmpOptions::check] `depth` must be in `DEPTHS` ([1, 4, 8, 16, 24, 32]); `os2` only allows `OS2_DEPTHS` ([1, 4, 8, 24]); `rle` requires `!os2` and `depth` of 4 or 8; `top_down` is rejected when `rle || os2`.
- [bmp.rs:encode] Requires non-zero `width` and `height` bounded by `u16::MAX` (OS/2) or `i32::MAX` (Windows), and `rgba.len() == width * height * 4` via `checked_mul`; depths below 32 composite partly transparent pixels over white (`on_white`).
- [bmp.rs:header] File size (`offset + data.len()`) and pixel data length (`data.len()`) must fit in `u32`, returning `Err` otherwise.
- [gif.rs:encode] Requires `width` and `height` in `1..=u16::MAX`, `img.indices.len() == width * height`, and `1..=256` palette entries, returning `Err` otherwise.
- [jpeg.rs:encode] Requires `width` and `height` to fit in `u16` (<= 65535) and `px.len() == width * height * color_model.channels()`; clamps `quality` to `1..=100`, `ppi` to `1.0..=u16::MAX`, and progressive scans to `SCANS` (`3..=5`).
- [jpeg.rs:unlabel_jfif] For `ColorModel::Cmyk`, strips the leading `APP0/JFIF` segment and replaces it with an `APP1/Exif` resolution segment when `ppi` is finite and `>= 1.0`.
- [png.rs:check_size] Requires `width` and `height` in `1..=i32::MAX as u32`.
- [png.rs:encode] Requires `rgba.len() == width * height * 4` and emits RGB (color type 2) instead of RGBA (color type 6) when every pixel has alpha 255.
- [png.rs:encode_gray] Requires `gray_alpha.len() == width * height * 2` and emits grey-only (color type 0) instead of grey+alpha (color type 4) when every pixel has alpha 255.
- [png.rs:encode_indexed] Requires `img.indices.len() == width * height` and `1..=256` palette entries; selects 1, 2, 4, or 8 bits per pixel from palette length and writes `PLTE` plus `tRNS` when `transparent` is `Some`.
- [png.rs:write] Splits compressed image data across `IDAT` chunks of at most `IDAT_MAX` (1 MiB) bytes.
- [png.rs:with_text] Filters out keywords outside `1..=79` printable ASCII bytes (`32..=126`), writing `tEXt` for Latin-1 text and uncompressed UTF-8 `iTXt` otherwise.
- [png.rs:with_chunks] Leaves input unchanged when `chunks` is empty or the input lacks `SIGNATURE` and `IHDR` within `HEADER` (33 bytes), and skips chunks whose length exceeds `u32::MAX`.
- [psd.rs:check_size] [psd.rs:MAX_SIDE] Rejects images where width or height exceeds MAX_SIDE (30,000) with Err.
- [psd.rs:File::write] Rejects zero-pixel images (w * h == 0) or merged plane buffers whose length mismatches width * height; clamps non-finite or non-positive ppi to 72.0 and caps ppi at 30,000.0 for 16.16 fixed-point encoding.
- [psd.rs:File::write_layers] [psd.rs:len32] Rejects layer counts exceeding i16::MAX (32,767) and returns Err if layer/block/resource byte lengths overflow u32 (4 GB limit).
- [psd.rs:block] [psd.rs:resource] [psd.rs:File::write_layers] Tagged layer blocks, image resources, and the layer info section are padded to even byte lengths (next_multiple_of(2)).
- [psd.rs:Record::write] Truncates layer ASCII names to 255 bytes (padded to 4-byte boundary) and UTF-16 luni names to at most 255 UTF-16 code units without splitting surrogate pairs.
- [psd.rs:planes] Encodes CMYK channels as 255 - ink, straightening premultiplied inks by alpha for non-matte layer planes while keeping merged matte planes composited on white.
- [psd.rs:export] Drops the merged alpha plane when no layer records are written (records.is_empty()) so flat PSDs do not emit an extra channel.
- [psd.rs:slices] [psd.rs:MAX_SLICES] [psd.rs:MAX_SLICE_TEXT] [psd.rs:unicode] [psd.rs:room] Excludes SliceSource::Auto slices, rejects non-finite slice bounds, clamps clipped slices to at least 1x1 canvas pixels, errors above MAX_SLICES (10,000) slices, errors if slice text exceeds MAX_SLICE_TEXT (65,536) UTF-16 units, and errors if the slices resource would exceed u32::MAX bytes.
- [psd.rs:Parts::add] [psd.rs:splits] [psd.rs:holds_type] Skips template and guide nodes; refuses to split layers with clipping masks, opacity masks, Knockout::On, or object fx; refuses to split layers into type layers if sibling non-type art blends through (Node::blends_through).
- [psd_type.rs:editable] [psd_type.rs:flat] [psd_type.rs:carried] Accepts only non-empty TextKind::Point nodes without system layout, optical margin, ruby, warichu, RTL paragraphs, appearance items/effects, opacity masks, object fx, inline graphics, strokes, non-solid fills, fractional tracking, non-en-US language, uncarried style/paragraph fields, or drawn characters missing from the resolved font face.
- [psd_type.rs:real] Substitutes "0.0" for non-finite f64 values and formats finite numbers to at most 5 decimal places.
- [psd_type.rs:type_block] Falls back to [0.0; 4] bounds if xf.determinant().abs() <= 1e-12 or ink coordinates are non-finite.
- [quantize.rs:quantize_locked] clamps palette size to 2..=256, reserves 1 entry for transparency when o.transparency is enabled and any pixel has alpha < 128, keeps at least 1 non-locked reduction slot (lock.len() + 1 < k), and forces Dither::None when distinct() produces an exact palette
- [quantize.rs:quantize_to] truncates the fixed palette to at most 256 (or 255 when transparent pixels exist) and inserts the matte color if the palette is empty
- [quantize.rs:finish] prunes unused palette entries, maps all transparent pixels to index 0 (transparent: Some(0) and palette[0] = o.matte.unwrap_or([255; 3]) when any pixel is transparent), clamps dither_amount to 0..=100, and bounds error-diffusion row width by (width as usize).min(px.len()).max(1)
- [quantize.rs:clear_mask] returns all false when !o.transparency; marks alpha == 0 transparent and alpha == 255 opaque; clamps transparency_dither_amount to 100 (falling back to Dither::None when 0 with Diffusion) using deterministic Bayer/noise thresholds
- [quantize.rs:nearest_entries] emits None when palette is empty or clear_mask marks the pixel transparent, and Some(index) via PaletteIndex without dithering
- [quantize.rs:PaletteIndex::search] uses linear scan for <= 12 entries (SCAN_CUTOFF) and a median-split k-d tree otherwise, breaking equal-distance ties deterministically in favor of the smallest palette index (d == best.0 && n.index < best.1)
- [tga.rs:TgaOptions::check] restricts Targa depth to DEPTHS ([16, 24, 32])
- [tga.rs:encode] rejects width or height > u16::MAX, zero dimensions, or buffer length != width * height * 4 via checked arithmetic, returning Err
- [tiff.rs:write] rejects zero width/height, bits not in {1, 8}, samples == 0, buffer length != row_bytes * height, or total TIFF size/counts exceeding u32::MAX (4 GB)
- [tiff.rs:write] targets ~8 KiB strips (STRIP_BYTES = 8 << 10, clamped to 1..=h rows), pads strips and >4-byte IFD values to 2-byte word boundaries, and sets InkSet=1 for Separated and ExtraSamples=2 when alpha is true
- [tiff.rs:resolution] substitutes 72.0 PPI when ppi is non-finite or <= 0.0 and clamps rational values to 1..=u32::MAX (in hundredths of a PPI)
- [tiff.rs:encode_samples] emits alpha only for ColorModel::Rgb when any pixel has alpha < 255; Gray composites over white without alpha and Cmyk writes Separated without alpha
- [web.rs:snap] clamps tolerance at 100 and returns None if tolerance == 0 or any channel exceeds tolerance.min(100) * 26 / 100 distance from web_safe(c)
- [web.rs:to_transparent] keeps or moves the transparent entry to index 0, never removes an existing transparent entry, and remaps all indices
- [web.rs:lossy] skips execution if amount == 0, width == 0, or rgba.len() != ix.indices.len() * 4, clamps amount to 100, and never alters pixels whose current or left-neighbor index is transparent or in fixed
- [web.rs:sort] preserves ix.transparent at index 0 when present and remaps ix.indices to match the sorted palette
- [web.rs:gif_comment] leaves input unchanged unless text is non-empty, gif starts with b"GIF8", and gif ends with 0x3B; splits comment data into <=255-byte sub-blocks
- [web.rs:jpeg_comment] leaves input unchanged unless text is non-empty, jpeg starts with [0xFF, 0xD8], and the post-APP0 offset is in bounds; truncates text to <=65533 bytes at a UTF-8 char boundary

## Side Effects
- [jpeg.rs:ColorModel::profile] Reads global CMS configuration via `vectorcraft_color::cms::active_settings()` to resolve the working CMYK profile.
- [jpeg.rs:encode] Loads ICC profile bytes via `vectorcraft_color::cms::icc_bytes(...)` when `o.embed_icc` is true.
- [jpeg.rs:separated] Reads the global active CMS instance (`vectorcraft_color::cms::active()`) for sRGB-to-CMYK color separation.
- [psd_type.rs:face] Reads the global font database via vectorcraft_text::FontDb::global().face_version to resolve font faces and glyph coverage.
- [psd.rs:export] [psd.rs:Parts::draw] Mutates the passed Renderer via render_region_with and render_region_inks to rasterize merged and per-layer images.
- [psd.rs:icc] Queries vectorcraft_color::cms::icc_bytes when embed_icc is enabled.
- [quantize.rs:nearest_entries] Invokes caller-provided callback `mut f: impl FnMut(Option<usize>)` once per pixel.
- [web.rs:to_transparent] [web.rs:lossy] [web.rs:sort] Mutate `ix: &mut Indexed` in place (`to_transparent` also invokes `mapped: impl Fn(usize) -> bool`).

## Verification
- Run: `cargo test -p vectorcraft-render`
