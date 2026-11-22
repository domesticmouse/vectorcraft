# crates/metafile/src/import

## Overview
`crates/metafile/src/import` implements QuickDraw PICT v1/v2 decoding (`pict.rs`) and `craft_metafile` EMF/WMF-to-Document mapping (`picture.rs`). Together they translate vector primitives, patterns, raster bitmaps and QuickTime JPEGs, clip paths/regions, and text runs with advance tracking and decorations into `vectorcraft_doc::Document` nodes with accumulated import warnings under strict memory, recursion, and opcode/node budgets.

## Interface
- [pict.rs:is_pict] pub(crate) fn is_pict(bytes: &[u8]) -> bool: checks if bytes contain a QuickDraw PICT v2 signature at offset 512 (after file header) or 0 with a positive-area frame.
- [pict.rs:play] pub(crate) fn play(bytes: &[u8]) -> Result<Imported, String>: decodes a QuickDraw PICT v1/v2 byte stream into an Imported document with warnings.
- [picture.rs:import] pub(crate) fn import(bytes: &[u8]) -> Result<Imported, String>: parses an EMF or WMF byte slice via craft_metafile and maps its items and diagnostics into an Imported document.

## Invariants
- [pict.rs:Be] Big-endian slice reader uses checked_add and slice .get(...), returning Option without panicking or reading past buffer bounds.
- [pict.rs:header] Valid PICT headers require positive frame width and height (frame.width() > 0.0 && frame.height() > 0.0) plus either v1 opcode [0x11, 0x01] or v2 signature [0x00, 0x11, 0x02, 0xFF, 0x0C, 0x00]; [pict.rs:is_pict] probes offsets FILE_HEADER (512) and 0 and returns true only for version 2 PICT headers ([0x00, 0x11, 0x02, 0xFF, 0x0C, 0x00]).
- [pict.rs:play] Opcode loop is bounded by MAX_OPS (1 << 22), aligns v2 opcodes to even byte offsets, stops cleanly on end opcode 0x00FF or truncated data (emitting NOT_PICT error if no header, CUT_SHORT or TOO_MANY_OPS warnings, and NOTHING if output is empty), and flushes pending lines on completion.
- [pict.rs:region] Region scanline decompression charges steps via spend against MAX_REGION_WORK (1 << 28) and caps decomposed/emitted rectangles at MAX_RECTS (1 << 16), aborting oversized regions with a warning ([pict.rs:bands]).
- [pict.rs:PixMap] Restricts decodable bit depths to 1, 2, 4, 8, 16, or 32 with unpacked row lengths within need..=need + ROW_SLACK (64); [pict.rs:Pict::charge] and [pict.rs:Pict::bits] bound row and pixel allocations via MAX_FILE_ROW_BYTES (1 << 30), MAX_ROW_BYTES (1 << 28), dib::MAX_READ_PIXELS, and p.pixels_left, while [pict.rs:Pict::pix_pat] enforces MAX_PATTERN_PIXELS (1 << 16) and MAX_PATTERN_ROW_BYTES (1 << 20).
- [pict.rs:Pict::jpeg] QuickTime JPEG decoding enforces craft_image_codecs::DecodeOptions limits (dib::MAX_READ_SIDE and dib::MAX_READ_PIXELS.min(self.p.pixels_left)) and deducts decoded dimensions from self.p.pixels_left.
- [pict.rs:Pict::op] Flushes pending joined line strokes (self.p.flush()) before executing any non-line opcode (!matches!(op, 0x20..=0x23)).
- [picture.rs:import] Validates format via crate::sniff and craft_metafile::parse, returning Err(String) only on NotMetafile, BadHeader, or NoRecords; truncated or partially unsupported streams return Ok(Imported) with accumulated warnings.
- [picture.rs:wmf_metric] WMF metric-mode scan caps SAVEDC nesting levels at SAVED_LEVELS (1024) and terminates on function == 0, invalid record size (< 6), or out-of-bounds record offsets.
- [picture.rs:Mapper::new] Clamps computed document width and height to [1.0, LIMIT], defaulting non-finite values to 1.0.
- [picture.rs:Mapper::chain] Deduplicates clip paths by pointer address while retaining Arc<ClipPath>, rejects non-sane bounding boxes (FAR_AWAY), omits full-frame clips (around), and truncates clip nesting to MAX_NEST ([picture.rs:Mapper::item] reserves 1 slot via MAX_NEST.saturating_sub(1) when pushing a text item's own clip).
- [picture.rs:Mapper::push] Enforces MAX_NODES object budget (TOO_MANY) and filters out nodes whose visual bounds fail sane (FAR_AWAY); [picture.rs:Mapper::add_text] emits background cell nodes before text nodes and trims background nodes first if MAX_NODES would be exceeded.
- [picture.rs:Mapper::item] Joins consecutive open strokes in Pending only when Pen and clip chain match, alpha == u8::MAX, dash is empty, caps/joins are Cap::Round/Join::Round, and the new MoveTo matches the pending path's endpoint; flushes Pending before any other item.
- [picture.rs:Mapper::image] Rejects zero-dimension, non-finite, or near-singular transforms (determinant().abs() < 1e-12) and reports BAD_IMAGE if PNG encoding fails.
- [picture.rs:Mapper::text] Clamps computed font size to [0.5, 5000.0] (default 12.0) and h_scale to [1.0, 10000.0]; [picture.rs:advanced] and [picture.rs:retracked] clamp tracking to TRACKING (-1000.0..=10000.0), run at most ADVANCE_PASSES (3) layout passes per attempt, and disable standard ligatures (-liga) once if clusters miss c.em * 1e-4.

## Side Effects
- [picture.rs:Mapper::text] Accesses the process-global font database singleton via vectorcraft_text::FontDb::global() for font style lookup and text layout (likewise in [picture.rs:Mapper::line]).

## Verification
- Run: `cargo test -p vectorcraft-metafile`
