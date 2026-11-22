# crates/affinity/src

## Overview
`crates/affinity/src` acts as a thin compatibility facade for the `vectorcraft-affinity` crate, re-exporting the entire public API of the external `craft-affinity` dependency. Per the module documentation in `lib.rs`, the actual Affinity reader implementation lives in `craft-affinity` (from `storytold/craft-libs`), while this crate retains its package name and structure so existing corpus tests, fuzz targets, and CI jobs continue to build without modification.

The directory contains only `lib.rs`, which defines no local types, functions, or runtime state. Its primary responsibilities beyond re-exporting `craft_affinity::*` are enforcing strict compile-time safety and non-panicking lint attributes (`forbid(unsafe_code)` and `deny` on clippy panic-inducing macros/methods).

## Interface
- [lib.rs:craft_affinity::*] Re-exports all public items from the external `craft_affinity` crate.

## Invariants
- [lib.rs:#![forbid(unsafe_code)]] Forbids all unsafe code within the crate.
- [lib.rs:#![deny(clippy::unwrap_used, clippy::expect_used, clippy::panic, clippy::unimplemented, clippy::todo, clippy::unreachable)]] Enforces panic-free lints at compile time via clippy denies on unwrap, expect, panic, unimplemented, todo, and unreachable.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-affinity`
