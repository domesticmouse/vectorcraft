# crates/engine/src/cmd/addons/document

## Overview
The `crates/engine/src/cmd/addons/document` directory contains `batch_trace.rs`, which implements the `addon.document.batchTraceFolder` engine command. Its architectural role is to expose a bounded, session-driven batch workflow that discovers supported raster and layered image files in a source folder (optionally recursively), runs image tracing on each inside a temporary document tab, and saves the vectorized results to a destination directory.

On `wasm32` targets the command immediately fails because no filesystem is available; on native targets it validates all untrusted JSON payload parameters, enforces read/write permissions via `fileio` and file/depth caps (`MAX_FILES`, `MAX_DEPTH`), orchestrates existing engine commands (`imageTrace.presets`, `document.open`, `select.all`, `imageTrace.make` / `imageTrace.makeAndExpand`, `document.save`, `file.close`) on `Session`, and returns a per-file report of `traced` outputs and `failed` errors while preserving the caller's active tab when possible.

## Interface
- [batch_trace.rs:ID] pub(super) const ID: &str = "addon.document.batchTraceFolder" — command identifier for batch folder image tracing.
- [batch_trace.rs:MAX_FILES] pub(super) const MAX_FILES: usize = 500 — maximum image count cap per batch (non-wasm32).
- [batch_trace.rs:batch_trace_folder] pub(super) fn batch_trace_folder(s: &mut Session, p: &Value) -> Result<Value> — command entry point; on non-wasm32 validates parameters, scans images in `folder`, opens/traces/saves/closes each image into `destinationFolder`, and returns `{ "traced", "failed", "format" }`; on `wasm32` returns `Err(bad(ID, "no file system here"))`.

## Invariants
- [batch_trace.rs:batch_trace_folder] On `target_arch = "wasm32"`, always returns `Err(bad(ID, "no file system here"))`.
- [batch_trace.rs:batch_trace_folder] Requires `"folder"` and `"destinationFolder"` string parameters (resolved via `fileio::absolute_path`); `"format"` defaults to `"vectorcraft"` and must be in `FORMATS` (`["vectorcraft", "svg", "pdf", "ai", "eps"]`); `"preset"` defaults to `"Default"` and must match (ASCII case-insensitive) a preset name returned by `imageTrace.presets`; `"expand"` and `"includeSubdirs"` default to `false` and must be booleans if present.
- [batch_trace.rs:batch_trace_folder] Verifies `fileio::may_read(&folder)` and `fileio::may_write(&dest)` before reading directories or creating the destination directory, and returns an error if zero matching images are found.
- [batch_trace.rs:images] Enforces recursion depth `<= MAX_DEPTH` (8), requests at most `MAX_FILES.saturating_mul(2)` (1000) entries from `fileio::list_dir` and rejects truncated listings, ignores empty or `.`-prefixed names, filters files by `IMAGE_EXTS` (`["png", "jpg", "jpeg", "tif", "tiff", "bmp", "gif", "webp", "psd", "psb"]`), errors if `out.len() > MAX_FILES` (500), and `batch_trace_folder` sorts collected paths lexicographically before processing.
- [batch_trace.rs:batch_trace_folder] Opens each image with `"layers": false`, chooses a unique output path via `super::free_name` avoiding both previously generated `taken` paths and existing files on disk, closes any newly opened document (`s.documents().len() > opened_before`) via `file.close` regardless of trace/save outcome, records per-file errors in `"failed"` without aborting remaining files, and restores the prior `active` document index if still `< s.documents().len()`.

## Side Effects
- [batch_trace.rs:images] Reads filesystem directory listings via `fileio::list_dir(folder, max)`.
- [batch_trace.rs:batch_trace_folder] Performs filesystem permission checks (`fileio::may_read`, `fileio::may_write`), creates the destination directory tree via `std::fs::create_dir_all(&dest)`, and probes existing output paths via `std::path::Path::new(o).exists()`.
- [batch_trace.rs:batch_trace_folder] Mutates `Session` document state and triggers document/file I/O by executing `"imageTrace.presets"`, `"document.open"`, `"select.all"`, `"imageTrace.make"` or `"imageTrace.makeAndExpand"`, `"document.save"` (writing traced files to `destinationFolder`), and `"file.close"`, as well as calling `s.set_active(i)`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
