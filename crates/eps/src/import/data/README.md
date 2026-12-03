# crates/eps/src/import/data

## Overview
`crates/eps/src/import/data` implements PostScript stream and filter decoding (`filters.rs`), the interpreter's file, `eexec`, `token`, and raster image operators (`ops.rs`), and raster pixel/mask decoding helpers (`pixels.rs`). `filters.rs` handles ASCIIHex, ASCII85, RunLength, Flate, LZW, DCT/JPEG, CCITT fax, SubFileDecode, and TIFF/PNG predictors; `ops.rs` dispatches stream, file, and `image`/`imagemask`/`colorimage` operations under strict memory, pixel, and filter-chain resource bounds; and `pixels.rs` defines `Spec` and `Pixels` along with `pub(super)` helpers for resolving image data sources, splitting ImageType 3 row- or sample-interleaved mask and color streams, and evaluating `MaskColor` transparency matches.

## Interface
- [filters.rs:Stream] `pub(crate) enum Stream { Current, Pending { chain: Vec<Filter>, from: Option<Rc<RefCell<Stream>>> }, Buf { data: Vec<u8>, pos: usize, rgb: Option<u8> } }` — PostScript stream and decoded filter buffer representation.
- [filters.rs:io] `pub(super) fn io<T>(at: &str) -> Res<T>` — returns an `ioerror` `Res<T>` for a given operator/filter name.
- [filters.rs:decode_into] `pub(super) fn decode_into(f: &Filter, raw: &[u8], sink: &mut dyn FnMut(&[u8]) -> Res) -> Option<Res<usize>>` — streams `FlateDecode` or `LZWDecode` (without predictor) directly into `sink`.
- [filters.rs:encoded_len] `pub(super) fn encoded_len(f: &Filter, raw: &[u8], most: usize) -> (Option<usize>, usize)` — measures encoded input length for `FlateDecode`/`LZWDecode`/`RunLengthDecode`/`DCTDecode` without allocating full decoded buffers.
- [filters.rs:Filter] `pub(crate) struct Filter { pub(super) name: Rc<str>, pub(super) sub: (usize, Vec<u8>), pub(super) predictor: Option<Predictor>, pub(super) fax: Option<CcittParams> }` — decoding filter specification.
- [filters.rs:Predictor] `pub(super) struct Predictor` with `pub(super) fn of(d: &DictRef) -> Res<Option<Self>>` — TIFF/PNG predictor configuration.
- [filters.rs:fax_settings] `pub(super) fn fax_settings(d: Option<&DictRef>) -> Res<CcittParams>` — parses and validates CCITT fax parameters from an optional PostScript dictionary.
- [filters.rs:decode] `pub(super) fn decode(f: &Filter, raw: &[u8]) -> Res<(Vec<u8>, usize, Option<u8>)>` — decodes a filter into `(decoded_bytes, consumed_input_len, optional_jpeg_channels)`.
- [ops.rs:MAX_DATA] `pub(super) const MAX_DATA: usize = 1 << 28` — caps bytes read or decoded by a filter, gathered proc array, or image plane.
- [ops.rs:Source] `pub(super) enum Source { File(Rc<RefCell<Stream>>), Str(Vec<u8>), Proc(Obj) }` — image data source.
- [ops.rs:Interp::data_op] `pub fn data_op(&mut self, op: Op) -> Res` — dispatches PostScript file, stream, `token`, `eexec`, `image`/`imagemask`/`colorimage`, and fallback `text_op` operators.
- [ops.rs:Interp::next_in] `pub(in super::super) fn next_in(&mut self, f: &Rc<RefCell<Stream>>) -> Res<(Option<Obj>, bool)>` — materializes `f` and lexes the next object and `//name` immediate flag.
- [ops.rs:Interp::read] `pub(in super::super) fn read(&mut self, f: &Rc<RefCell<Stream>>, n: usize) -> Res<Vec<u8>>` — materializes `f` and reads up to `n` bytes.
- [ops.rs:Interp::read_line] `pub(in super::super) fn read_line(&mut self, f: &Rc<RefCell<Stream>>, n: usize) -> Res<(Vec<u8>, bool)>` — reads up to `n` bytes until CR/LF/CRLF or EOF.
- [ops.rs:Interp::read_hex] `pub(in super::super) fn read_hex(&mut self, f: &Rc<RefCell<Stream>>, n: usize) -> Res<Vec<u8>>` — decodes up to `n` hex-paired bytes from `f`.
- [ops.rs:Interp::skip_hex_end] `pub(in super::super) fn skip_hex_end(&mut self, f: &Rc<RefCell<Stream>>) -> Res` — skips ASCII whitespace/NULs and an optional closing `>`.
- [ops.rs:Interp::peek_all] `pub(in super::super) fn peek_all(&mut self, f: &Rc<RefCell<Stream>>) -> Res<Vec<u8>>` — materializes `f` and clones remaining unread bytes without advancing position.
- [ops.rs:Interp::materialize] `pub(in super::super) fn materialize(&mut self, f: &Rc<RefCell<Stream>>) -> Res` — decodes a `Stream::Pending` filter chain into `Stream::Buf`.
- [pixels.rs:Spec] `pub(super)` struct describing an image to decode (dimensions, bpc, color space, decode array, matrix, sources, mask_color, stencil).
- [pixels.rs:Spec::row_bytes] `pub(super) fn row_bytes(&self, n: usize) -> usize`
- [pixels.rs:by_rows] `pub(super) fn by_rows(raw: &[u8], (mrow, mh): (usize, usize), (drow, dh): (usize, usize)) -> (Vec<u8>, Vec<u8>)`
- [pixels.rs:by_samples] `pub(super) fn by_samples(raw: &[u8], w: usize, h: usize, n: usize, bpc: u8) -> (Vec<u8>, Vec<u8>)`
- [pixels.rs:Pixels] `pub(super)` struct holding decoded `w`, `h`, `rgba`, optional CMYK inks, and `matrix`.
- [pixels.rs:source] `pub(super) fn source(o: &Obj) -> Res<Source>`
- [pixels.rs:masked] `pub(super) fn masked(m: &[u32], raw: &[u32]) -> bool`

## Invariants
- [filters.rs:run_length] Caps decoded output at `MAX_DATA` (`1 << 28`), returning `PsError::Limit` if exceeded and `ioerror` on truncated runs.
- [filters.rs:flate] Caps inflated output at `MAX_DATA`, returning `PsError::Limit` if exceeded and `ioerror` on zlib failures.
- [filters.rs:lzw] and [filters.rs:lzw_into] Bound the LZW dictionary to 4096 entries (9–12 bit codes) and buffered output to `MAX_DATA`, returning `ioerror` on invalid codes (`decode_into` streams `FlateDecode` and `LZWDecode` only when `f.predictor.is_none()`).
- [filters.rs:encoded_len] Bounds streamed `FlateDecode`/`LZWDecode` output by `most` (`PsError::Limit`), walks `RunLengthDecode` run headers without checking truncation, and scans `DCTDecode` for `[0xFF, 0xD9]`.
- [filters.rs:dct] Returns inverted 4-channel samples immediately for 4-component CMYK JPEGs handled by `ImageBlob::cmyk()` before checking dimensions; for other JPEGs, checks header dimensions against `MAX_DCT_PIXELS` (`1 << 27`) and returns `PsError::Limit` if exceeded.
- [filters.rs:fax] Bounds decoded row counts and output bytes to `MAX_DATA`, returns `PsError::Limit` on overflow/codec limit errors, and returns `ioerror` only when damage occurs on row 0 (`rows_decoded == 0`).
- [filters.rs:Predictor::of] Enforces `Predictor` kind in `{<=1, 2, 10..=15}`, `Colors` in `1..=32`, `BitsPerComponent` in `{1, 2, 4, 8, 16}`, and `Columns` in `1..=1e6`, returning `rangecheck` otherwise.
- [filters.rs:fax_settings] Enforces finite `K`, `Columns` in `1..=65_535`, and `Rows` in `0..=u32::MAX`, returning `rangecheck` otherwise.
- [filters.rs:decode] Supports `NullEncode`/`ReusableStreamDecode` pass-through, requires `f.fax.is_some()` for `CCITTFaxDecode` (else `ioerror`), and returns `undefined` for unknown filter names.
- [ops.rs:Interp::data_op] Rejects OS filesystem access: `File` only opens `%stdout`, `%stderr`, `%stdin`, `%lineedit`, or `%statementedit` (else `invalidfileaccess`), `Status` returns `false` for strings, and `DeleteFile`/`Run`/`RenameFile` fail with `undefinedfilename`.
- [ops.rs:Interp::filter] Bounds stacked pending filter chains to `MAX_FILTER_CHAIN` (`64`), returning `PsError::Limit`, and charges memory/time budgets for copied filter delimiters and decoded bytes.
- [ops.rs:Interp::materialize] Converts failed `Stream::Pending` streams into an empty `Stream::Buf` and charges input bytes via `spend_bytes` so caught errors cannot repeatedly re-trigger decoding.
- [ops.rs:Interp::image_dict] Enforces `ImageType` in `{1, 4}` (while `Interp::image` dispatches `ImageType == 3`), `Width`/`Height` in `1..=65_535`, and `MultipleDataSources` array length `<= MAX_SOURCES` (`32`).
- [ops.rs:Interp::decode_image] Enforces `BitsPerComponent` in `{1, 2, 4, 8, 12, 16}`, downsamples images exceeding `MAX_PIXELS` (`1 << 26`) via `reduction(w, h)` with a `REDUCED` warning (skipping via `leave_out` with `TOO_LARGE` + `skip_data` when a reduced image hits `PsError::Limit` or `row * h > MAX_DATA`), caps plane size at `MAX_DATA`, caps tint cache entries at `MAX_TINTS` (`1 << 16`), and balances temporary plane `alloc`/`unalloc`.
- [ops.rs:Interp::place_image] Skips image placement if the image matrix or composite transform is singular (`determinant().abs() < 1e-12`), non-finite, or `self.g.null` is active.
- [pixels.rs:Spec::row_bytes] Row byte size is rounded up to whole bytes via `(self.w * n * usize::from(self.bpc)).div_ceil(8)`.
- [pixels.rs:by_rows] Guards against division by zero with `dh.max(1)` / `mh.max(1)`, caps pre-allocated capacities with `saturating_mul(...).min(raw.len())`, and uses `raw.get(at..at + n).unwrap_or_default()` so truncated input does not panic.
- [pixels.rs:by_samples] Reads and writes bits MSB-first (`0x80 >> (at % 8)`) with byte-aligned rows (`.div_ceil(8)`) and bounds-checked `.get(...)` / `.get_mut(...)` indexing.
- [pixels.rs:source] Accepts only `Obj::File`, `Obj::Str`, or `Obj::Array` (wrapping arrays with `exec: true`); all other object variants return `ps_err("typecheck", "DataSource")`.
- [pixels.rs:masked] Matches `MaskColor` only when `m.len() == raw.len()` (exact per-component equality) or `m.len() == raw.len() * 2` (inclusive `[min, max]` range per component), returning `false` otherwise.

## Side Effects
- [ops.rs:Interp::read] / [ops.rs:Interp::materialize] / [ops.rs:Interp::filter] / [ops.rs:Interp::data_op] Mutate `Stream` `Rc<RefCell<Stream>>` states and cursors, `Shared<u8>` string buffers (`fill`), `self.stack`, `self.lex`, `self.fonts` (`eexec`), `self.out.doc.images` and `self.out` nodes/warnings (`add_image`, `leave_out`, `decode_image`), and interpreter allocation/operation budgets (no OS filesystem, network, or stdio I/O occurs).

## Verification
- Run: `cargo test -p vectorcraft-eps`
