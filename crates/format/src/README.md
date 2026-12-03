# crates/format/src

## Overview
`crates/format/src` (`vectorcraft-format`) provides the `.vectorcraft` (and legacy `.drawcraft`) persistence and format layer. It handles versioned save-option validation, legacy document migration (including v1 anchor conversion via [legacy.rs:anchors_to_v1]), compact or pretty-printed JSON envelope streaming ([stream.rs:Out]), and packing/unpacking of v4 binary tail blobs. On load, [unpack.rs:Unpacked] separates compressed or uncompressed JSON payloads from binary tail entries while enforcing decompression size, overlap, reservation, and work-budget bounds, and [lib.rs:load_unpacked] sanitizes parameters and enforces parsing budgets. On non-WASM targets, [atomic.rs:write_atomic] and [atomic.rs:write_new_with] coordinate crash-safe temporary-file staging, permission/ACL preservation, and `.old` fallback recovery.

## Interface
- [lib.rs:MAX_JSON]
- [lib.rs:MAX_BLOB]
- [lib.rs:MAX_BLOBS]
- [lib.rs:MAX_PRECISION]
- [lib.rs:PRETTY_MAX_OBJECTS]
- [lib.rs:PRETTY_MAX_BYTES]
- [lib.rs:is_native_ext]
- [lib.rs:is_native_name]
- [lib.rs:FormatError]
- [lib.rs:SaveOptions]
- [lib.rs:SaveOptions::check]
- [lib.rs:SaveOptions::for_doc]
- [lib.rs:SaveOptions::pretty_fits]
- [lib.rs:with_brush_art]
- [lib.rs:placed_as_groups]
- [lib.rs:save]
- [lib.rs:save_file]
- [lib.rs:save_with]
- [lib.rs:save_to]
- [lib.rs:load]
- [lib.rs:NativeFile]
- [lib.rs:FileInfo]
- [lib.rs:FileInfo::is_old]
- [lib.rs:load_info]
- [lib.rs:load_file]
- [lib.rs:load_file_capped]
- [lib.rs:preview]
- [lib.rs:pdf_content]
- [lib.rs:base64_decode]
- [lib.rs:base64_decoded_len]
- [lib.rs:base64_encode]
- [lib.rs:BLOB_MAGIC]
- [lib.rs:COMPRESSED_SINCE]
- [lib.rs:EXTENSION]
- [lib.rs:ICC_MIME]
- [lib.rs:INLINE_MAX]
- [lib.rs:LEGACY_EXTENSION]
- [lib.rs:MIN_VERSION]
- [lib.rs:PREVIEW_MAX]
- [lib.rs:VERSION]
- [lib.rs:is_compressed]
- [lib.rs:json_part]
- [lib.rs:sniff]
- [atomic.rs:read_only_location]
- [atomic.rs:write_atomic]
- [atomic.rs:write_atomic_checked]
- [atomic.rs:write_atomic_with]
- [atomic.rs:write_new_with]
- [atomic.rs:sync_parent]
- [atomic.rs:sync_file]
- [atomic.rs:keep_permissions]
- [legacy.rs:anchors_to_v1]
- [stream.rs:Out] pub(crate) enum Out<W: Write> (Plain, Gz) with pub(crate) methods packed, written, finish and std::io::Write impl (write, write_all, flush)
- [unpack.rs:Entry] pub(crate) type Entry = Option<Arc<Vec<u8>>> — shared optional byte buffer for a decoded tail entry
- [unpack.rs:Unpacked] pub(crate) struct Unpacked<'a> — opened file handle separating JSON bytes from tail entry data with decompression bounds
- [unpack.rs:Unpacked::new] pub(crate) fn new(bytes: &'a [u8]) -> Result<Self, FormatError> — opens compressed or uncompressed bytes with default MAX_JSON/MAX_UNPACKED/MAX_BLOBS limits
- [unpack.rs:Unpacked::within_capped] pub(crate) fn within_capped(bytes: &'a [u8], max_json: u64, max_whole: u64, max_blobs: u64) -> Result<Self, FormatError> — opens bytes with custom JSON, whole-unpack, and tail-blob caps, enforcing streamed tail termination within max_blobs
- [unpack.rs:Unpacked::json] pub(crate) fn json(&self) -> &[u8] — returns the extracted JSON slice
- [unpack.rs:Unpacked::entries] pub(crate) fn entries(self, wanted: &[[u64; 2]]) -> Result<Vec<Entry>, FormatError> — reads requested [offset, length] tail entries in offset order into deduplicated Arc<Vec<u8>> buffers

## Invariants
- [lib.rs:#![forbid(unsafe_code)]] Forbids unsafe code across the crate.
- [lib.rs:SaveOptions::check] Rejects versions outside MIN_VERSION..=VERSION (FormatError::BadVersion) and rejects compress when version < COMPRESSED_SINCE (FormatError::CompressedTooOld).
- [lib.rs:SaveOptions::pretty_fits] Limits automatic pretty-printing to documents with at most PRETTY_MAX_OBJECTS (2000) objects and PRETTY_MAX_BYTES (1 MiB) of indented JSON ([lib.rs:pretty_size_at_most]).
- [lib.rs:save_to] Forces compact JSON when compressing, writes only image blobs referenced by keys found via KeyScan, and rejects compressed output exceeding MAX_JSON, MAX_BLOB per entry, or MAX_BLOBS total with FormatError::TooBigToCompress.
- [lib.rs:body] Strips edit-mode working copies, migrates guides, converts placed documents to groups (or drops placed resources) and legacy profiles/halftone radii/twist angles/v1 anchors ([legacy.rs:anchors_to_v1]) when targeting older versions, and caps geometry rounding at MAX_PRECISION (9).
- [lib.rs:load_unpacked] Enforces anchor, node, and buffered-value read budgets; clamps untrusted setup, view, selection, ruler guide, ruby, raster effect, and type parameters; rejects files whose artboards all exceed MAX_COORD (FormatError::NotVectorcraft); and tracks spare bytes across shared tail entries so duplicated profile copies cannot exceed the unpacked blob budget (FormatError::TooBig).
- [lib.rs:load_file_capped] Caps compressed JSON at max.min(MAX_JSON), un-markered payloads at max.min(MAX_UNPACKED), and tail blobs at max.min(MAX_BLOBS).
- [atomic.rs:write_atomic_stepping] Stages writes in a temporary file, flushes via sync_file, aborts and unlinks the temp file if cancelled ([atomic.rs:not_cancelled]) or if filling/syncing fails, and falls back to [atomic.rs:write_over_in] (backing up non-empty targets to .old and wrapping failures in RecoveryError) when temp creation or rename is refused.
- [atomic.rs:write_atomic_checked] On Unix, rejects trailing '/', '/.', or '.', resolves at most one initial symlink, opens and pins the parent directory fd by (st_dev, st_ino) with O_NOFOLLOW/AtFlags::SYMLINK_NOFOLLOW, and re-runs allowed/still_allowed checks before permission preservation, renameat, and overwrite fallback.
- [atomic.rs:keep_permissions] / [atomic.rs:keep_permissions_at] On Unix, drop group/other mode bits (mode &= !0o077 / Mode::RWXG | Mode::RWXO) when the replaced file's group or Linux POSIX ACL ([atomic.rs:keep_acl], [atomic.rs:keep_acl_at]) cannot be preserved on the temp file.
- [atomic.rs:write_new_linking] Atomically links a flushed temp file to path without overwriting existing files/links, falling back to create_new + [atomic.rs:copy_new] on non-AlreadyExists link errors and deleting the temp file in all outcomes.
- [atomic.rs:read_only_location] Treats RecoveryError-wrapped PermissionDenied errors as false so recovery file paths are not suppressed.
- [legacy.rs:anchor_to_v1] Leaves non-v2 anchor objects unchanged and converts v2 [x, y] points to {x, y} objects with missing in/out handles defaulting to p and missing kind defaulting to "Corner".
- [unpack.rs:Unpacked::open] Compressed input is scanned in CHUNK (64 KiB) steps for a NUL byte and BLOB_MAGIC; exceeding max_json + CHUNK while scanning, exceeding max_json for JSON/marker offset, or exceeding max_whole when falling back to whole-file decompression returns Err(FormatError::TooBig).
- [unpack.rs:within] Tail entry requests are validated before reading: Tail::Slice caps each entry at u64::MAX and total at max_blobs.max(tail.len() as u64), while Tail::Whole and Tail::Stream cap each entry at MAX_BLOB and total at max_blobs, returning Err(FormatError::TooBig) if exceeded.
- [unpack.rs:Unpacked::entries_within] In Tail::Stream, entries are sorted by offset, identical [offset, length] pairs share a single Arc<Vec<u8>>, total copied bytes must not exceed the furthest stream offset seen (preventing overlapping-entry amplification), and the remainder of the gzip stream is drained to verify checksums (enforcing end within max_blobs when capped).
- [unpack.rs:Stream::spend] Decompression work across gaps, entries, and backward-offset stream restarts is bounded by left (capped at MAX_WORK = MAX_BLOBS + MAX_JSON); Stream::spend uses checked_sub and Stream::skip/entry read at most left.saturating_add(1) bytes, returning Err(FormatError::TooBig) on budget exhaustion.
- [unpack.rs:Stream::entry] Initial entry buffer reservation is capped via try_reserve_exact(n.min(RESERVE_MAX)) (64 MiB), and truncated streams where fewer than offset + len bytes exist return Ok(None).
- [unpack.rs:damaged] Gzip decoding and I/O read failures are converted into Err(FormatError::NotVectorcraft(...)) rather than panicking.

## Side Effects
- [atomic.rs:write_atomic_stepping] Creates, writes, renames, unlinks, and resolves symlinks on files; falls back to std::env::temp_dir() when the target directory refuses temp file creation.
- [atomic.rs:write_over] Opens and truncates target files in place, creates/deletes .old backup copies, and copies file contents on fallback saves.
- [atomic.rs:keep_permissions] Reads metadata and modifies Unix file permissions (set_permissions), group ownership (chown), and Linux extended attributes (system.posix_acl_access via getxattr/setxattr/removexattr).
- [atomic.rs:sync_file] Flushes file descriptors to stable storage via File::sync_all, falling back to rustix::fs::fsync on Apple platforms for ENOTSUP/ENOTTY.
- [atomic.rs:temp_path] Reads std::process::id() and increments global static NEXT (AtomicU64) to generate unique temp filenames.
- [atomic.rs:not_cancelled] Queries cancellation state via vectorcraft_doc::cancel::check().
- [lib.rs:load_unpacked] Sets scoped parsing budgets via vectorcraft_doc::geom::path::with_anchor_budget, vectorcraft_doc::node::with_node_budget, and vectorcraft_doc::node::with_buffered_value_budget.
- [lib.rs:with_brush_art] Temporarily mounts and writes back stored brush art on the mutable Document.
- [lib.rs:save_to] Streams serialized JSON and binary tail entries into the caller-provided std::io::Write sink (plain or gzip-compressed via [stream.rs:Out]).

## Verification
- Run: `cargo test -p vectorcraft-format`
