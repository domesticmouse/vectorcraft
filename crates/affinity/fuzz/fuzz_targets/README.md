# crates/affinity/fuzz/fuzz_targets

## Overview
This directory provides two `libfuzzer-sys` fuzz targets (`#![no_main]`) for the `vectorcraft-affinity` crate. `[container.rs:fuzz_target!]` targets the outer container format and full document pipeline by passing raw fuzzer bytes directly into `vectorcraft_affinity::container::header`, `vectorcraft_affinity::preview`, and `vectorcraft_affinity::read`.

`[stream.rs:fuzz_target!]` targets the inner `doc.dat` object stream grammar and model construction. It feeds raw fuzzer bytes into `vectorcraft_affinity::stream::parse`, wraps those same bytes into an uncompressed (`Method::Stored`) `"doc.dat"` archive entry using `vectorcraft_affinity::synth::container`, and passes the synthesized container to `vectorcraft_affinity::read` so fuzzer mutations reach stream and model parsing rather than failing at container checksums.

## Interface
- [container.rs:fuzz_target!] libFuzzer `#![no_main]` entry point accepting `bytes: &[u8]` and exercising `vectorcraft_affinity::container::header`, `vectorcraft_affinity::preview`, and `vectorcraft_affinity::read`
- [stream.rs:fuzz_target!] libFuzzer `#![no_main]` entry point accepting `stream: &[u8]` and exercising `vectorcraft_affinity::stream::parse`, `vectorcraft_affinity::synth::container`, and `vectorcraft_affinity::read`

## Invariants
- [container.rs:fuzz_target!] caps `vectorcraft_affinity::read` with `vectorcraft_affinity::Limits { max_entry: 16 << 20, max_total: 64 << 20 }` (16 MiB per entry, 64 MiB total) and discards returned results via `let _ =`
- [stream.rs:fuzz_target!] synthesizes an archive with a single `("doc.dat", stream, vectorcraft_affinity::synth::Method::Stored)` entry and `None` preview via `vectorcraft_affinity::synth::container`, then caps `vectorcraft_affinity::read` with `vectorcraft_affinity::Limits { max_entry: 16 << 20, max_total: 64 << 20 }` while discarding returned results via `let _ =`

## Side Effects
- None

## Verification
- Run: `cd crates/affinity && cargo +nightly fuzz run container` (and `cargo +nightly fuzz run stream`)
