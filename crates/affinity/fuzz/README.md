# crates/affinity/fuzz

## Overview
Configured as a standalone `cargo-fuzz` package (`vectorcraft-affinity-fuzz` in `crates/affinity/fuzz/Cargo.toml`) depending on `libfuzzer-sys` and `vectorcraft-affinity` (with the `synth` feature), this directory organizes fuzzing binaries under `fuzz_targets/`. Within `fuzz_targets/`, the `container.rs` target feeds arbitrary byte slices into `vectorcraft_affinity::container::header`, `vectorcraft_affinity::preview`, and `vectorcraft_affinity::read`, while the `stream.rs` target parses arbitrary streams via `vectorcraft_affinity::stream::parse`, wraps them in synthesized containers (`("doc.dat", stream, Method::Stored)` with `None` preview) using `vectorcraft_affinity::synth::container`, and passes them to `vectorcraft_affinity::read`; both targets discard return values and enforce bounded reads using `vectorcraft_affinity::Limits { max_entry: 16 << 20, max_total: 64 << 20 }` (16 MiB per entry, 64 MiB total).

## Subdirectories & Boundaries
- [fuzz_targets](./fuzz_targets/README.md) - Contains two `libfuzzer-sys` fuzz targets (`container.rs` and `stream.rs`) that exercise `vectorcraft-affinity` container decoding, preview extraction, stream parsing, and bounded document reading on arbitrary byte slices.
