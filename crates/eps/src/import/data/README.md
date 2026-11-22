# crates/eps/src/import/data

## Overview
`crates/eps/src/import/data` implements PostScript stream and filter decoding (`filters.rs`), the interpreter's file, `eexec`, `token`, and raster image operators (`ops.rs`), and raster pixel/mask decoding helpers (`pixels.rs`). `filters.rs` handles ASCIIHex, ASCII85, RunLength, Flate, LZW, DCT/JPEG, CCITT fax, SubFileDecode, and TIFF/PNG predictors; `ops.rs` dispatches stream, file, and `image`/`imagemask`/`colorimage` operations under strict memory, pixel, and filter-chain resource bounds; and `pixels.rs` defines `Spec` and `Pixels` along with `pub(super)` helpers for resolving image data sources, splitting ImageType 3 row- or sample-interleaved mask and color streams, and evaluating `MaskColor` transparency matches.

## Interface
- [filters.rs:Stream] Crate-visible stream representation (`Current`, `Pending`, `Buf`) for PostScript files and decoded filter buffers.
- [filters.rs:io] Crate-super helper returning an `ioerror` `Res<T>` for a given operator/filter name.
- [filters.rs:Filter] Crate-visible decoding filter specification holding filter name, `SubFileDecode` bounds, `Predictor`, and `CcittParams`.
- [filters.rs:Predictor] Module-visible TIFF/PNG predictor configuration with `Predictor::of(&DictRef) -> Res<Option<Self>>`.
- [filters.rs:fax_settings] Module-visible parser validating and returning `CcittParams` from an optional PostScript dictionary.
- [filters.rs:decode] Module-visible filter decoder returning `(Vec<u8>, usize, Option<u8>)` for decoded bytes, consumed input length, and optional JPEG channel count.
- [ops.rs:MAX_DATA] Module-visible constant (`1 << 28`) capping bytes read or decoded by a filter or image plane.
- [ops.rs:Source] Module-visible enum (`File`, `Str`, `Proc`) representing an image data source.
- [ops.rs:Interp::data_op] Public method dispatching PostScript file, stream, `token`, `eexec`, `image`/`imagemask`/`colorimage`, and fallback `text_op` operators.
- [ops.rs:Interp::next_in] Parent-module method materializing a `Stream` and lexing the next object and `//name` immediate flag.
- [ops.rs:Interp::read] Parent-module method reading up to `n` bytes from a materialized `Stream`.
- [ops.rs:Interp::read_line] Parent-module method reading a line up to `n` bytes with CR/LF handling and termination flag.
- [ops.rs:Interp::read_hex] Parent-module method reading up to `n` bytes of hex-encoded digits from a `Stream`.
- [ops.rs:Interp::skip_hex_end] Parent-module method skipping trailing whitespace/NULs and an optional closing `>` on a `Stream`.
- [ops.rs:Interp::peek_all] Parent-module method materializing a `Stream` and cloning its remaining unread bytes without advancing position.
- [ops.rs:Interp::materialize] Parent-module method decoding a `Stream::Pending` filter chain into `Stream::Buf`.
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
- [filters.rs:lzw] Bounds the LZW dictionary to 4096 entries (9–12 bit codes) and decoded output to `MAX_DATA`, returning `ioerror` on invalid codes.
- [filters.rs:dct] Inspects JPEG dimensions before full decoding and rejects images exceeding `MAX_DCT_PIXELS` (`1 << 27`) with `PsError::Limit`.
- [filters.rs:fax] Bounds decoded row counts and output bytes to `MAX_DATA`, returns `PsError::Limit` on overflow/codec limit errors, and returns `ioerror` only when damage occurs on row 0 (`rows_decoded == 0`).
- [filters.rs:Predictor::of] Enforces `Predictor` kind in `{<=1, 2, 10..=15}`, `Colors` in `1..=32`, `BitsPerComponent` in `{1, 2, 4, 8, 16}`, and `Columns` in `1..=1e6`, returning `rangecheck` otherwise.
- [filters.rs:fax_settings] Enforces finite `K`, `Columns` in `1..=65_535`, and `Rows` in `0..=u32::MAX`, returning `rangecheck` otherwise.
- [ops.rs:Interp::data_op] Rejects OS filesystem access: `File` only opens `%stdout`, `%stderr`, `%stdin`, `%lineedit`, or `%statementedit` (else `invalidfileaccess`), `Status` returns `false` for strings, and `DeleteFile`/`Run`/`RenameFile` fail with `undefinedfilename`.
- [ops.rs:Interp::filter] Bounds stacked pending filter chains to `MAX_FILTER_CHAIN` (`64`), returning `PsError::Limit`, and charges memory/time budgets for copied filter delimiters and decoded bytes.
- [ops.rs:Interp::materialize] Converts failed `Stream::Pending` streams into an empty `Stream::Buf` and charges input bytes via `spend_bytes` so caught errors cannot repeatedly re-trigger decoding.
- [ops.rs:Interp::image_dict] Enforces `ImageType` in `{1, 4}` (or `3` in `image`), `Width`/`Height` in `1..=65_535`, and `MultipleDataSources` array length `<= MAX_SOURCES` (`32`).
- [ops.rs:Interp::decode_image] Enforces `BitsPerComponent` in `{1, 2, 4, 8, 12, 16}`, skips images exceeding `MAX_PIXELS` (`1 << 26`) with a warning and `skip_data`, caps plane size at `MAX_DATA`, caps tint cache entries at `MAX_TINTS` (`1 << 16`), and balances temporary plane `alloc`/`unalloc`.
- [ops.rs:Interp::place_image] Skips image placement if the image matrix or composite transform is singular (`determinant().abs() < 1e-12`), non-finite, or `self.g.null` is active.
- [pixels.rs:Spec::row_bytes] Row byte size is rounded up to whole bytes via `(self.w * n * usize::from(self.bpc)).div_ceil(8)`.
- [pixels.rs:by_rows] Guards against division by zero with `dh.max(1)` / `mh.max(1)`, caps pre-allocated capacities with `saturating_mul(...).min(raw.len())`, and uses `raw.get(at..at + n).unwrap_or_default()` so truncated input does not panic.
- [pixels.rs:by_samples] Reads and writes bits MSB-first (`0x80 >> (at % 8)`) with byte-aligned rows (`.div_ceil(8)`) and bounds-checked `.get(...)` / `.get_mut(...)` indexing.
- [pixels.rs:source] Accepts only `Obj::File`, `Obj::Str`, or `Obj::Array` (wrapping arrays with `exec: true`); all other object variants return `ps_err("typecheck", "DataSource")`.
- [pixels.rs:masked] Matches `MaskColor` only when `m.len() == raw.len()` (exact per-component equality) or `m.len() == raw.len() * 2` (inclusive `[min, max]` range per component), returning `false` otherwise.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-eps`
