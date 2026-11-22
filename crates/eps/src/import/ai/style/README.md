# crates/eps/src/import/ai/style

## Overview
The `crates/eps/src/import/ai/style` directory contains a single module, `adapter.rs`, which decodes binary filter-gallery effect descriptors embedded in Adobe Illustrator art style blocks and maps supported effect parameters to `serde_json::Value` structures.

`adapter.rs` provides a bounded, non-panicking big-endian binary reader (`decode`) that parses versioned descriptor headers into typed `Value` trees (`Long`, `Doub`, `Bool`, `Enum`, `Object`), along with effect-specific extraction (`bas_relief`) that checks the `GEfk`/`GEft` effect identifier and validates required parameter fields, ranges, and enumerations before emitting JSON.

## Interface
- [adapter.rs:MAX_ENCODED] pub(super) const MAX_ENCODED: usize = 6 * 1024 — maximum encoded block byte count
- [adapter.rs:MAX_DECODED] pub(super) const MAX_DECODED: usize = 4 * 1024 — maximum decoded byte count
- [adapter.rs:Key] pub(super) type Key = [u8; 4] — four-byte descriptor field key
- [adapter.rs:Value] pub(super) enum Value { Long(i32), Doub(f64), Bool(bool), Enum([u8; 4], [u8; 4]), Object([u8; 4], Vec<(Key, Value)>) } — decoded descriptor field value
- [adapter.rs:decode] pub(super) fn decode(data: &[u8]) -> Option<Vec<(Key, Value)>> — decodes big-endian binary descriptor bytes into key-value fields
- [adapter.rs:bas_relief] pub(super) fn bas_relief(fields: &[(Key, Value)]) -> Option<serde_json::Value> — validates and converts Bas Relief descriptor fields into JSON parameters

## Invariants
- [adapter.rs:MAX_ENCODED] and [adapter.rs:MAX_DECODED] define byte-size budgets of 6 * 1024 (encoded) and 4 * 1024 (decoded) for filter-gallery blocks.
- [adapter.rs:MAX_FIELDS] and [adapter.rs:MAX_DEPTH] cap total parsed fields per descriptor (including nested objects) at 32 and object nesting depth at 2.
- [adapter.rs:fields] requires big-endian descriptor version == 1, restricts field markers to 0 (long/doub/bool with byte 0 or 1), 0x2000 (enum), and 0x8000_0000 (object when depth < MAX_DEPTH), and rejects trailing or truncated data.
- [adapter.rs:Value::finite] rejects non-finite f64 values (!v.is_finite() returns None).
- [adapter.rs:Reader::take] and [adapter.rs:fields] enforce bounds-safe, non-panicking slicing via checked_add, slice::get, and usize::try_from, returning Option on overflow or out-of-bounds reads.
- [adapter.rs:gallery] requires a leading GEfk enum field, if present, to have enum type b"GEft" matching the target effect code (b"BsRl" in [adapter.rs:bas_relief]).
- [adapter.rs:bas_relief], [adapter.rs:long], and [adapter.rs:light_direction] require Dtl , Smth, and LghD to each appear exactly once with no extra or duplicate keys, constrain Dtl  and Smth to Value::Long in 1..=15, and constrain LghD to Value::Enum(b"LghD", ...) with one of the 8 supported direction codes.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-eps`
