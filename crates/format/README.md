# crates/format

## Overview
Built on `vectorcraft-doc`, `vectorcraft-brush`, `craft-vectorcraft-format`, `craft-gzip`, `serde`, `serde_json`, `thiserror`, `flate2`, and on Unix targets (`cfg(unix)`) `rustix` with `#![forbid(unsafe_code)]`, `crates/format` groups its implementation under `src/`. The format engine (`lib.rs` and `legacy.rs`) handles `.vectorcraft` and `.drawcraft` version validation, pretty-printing and compact-compression rules, key-filtered image blob packing, bounded decompression and unpacking of JSON and v4 binary tail blobs, legacy migration and downgrades (such as guide migration, placed-document conversion, and v1 anchors), and document sanitization that clamps untrusted parameters and strips transient edit-mode state. Alongside serialization, the persistence layer (`atomic.rs`) provides crash-safe saving through atomic temporary writes with symlink resolution, stable-storage syncing, `.old` backup and in-place fallback paths, Unix permission/ownership/POSIX ACL preservation, and cancellation checks.

## Subdirectories & Boundaries
- [src](./src/README.md) - Implements native `.vectorcraft` and legacy `.drawcraft` versioned serialization, bounded decompression/unpacking of JSON and v4 binary tail blobs, legacy migration, document sanitization, and crash-safe atomic filesystem persistence.
