# crates/render/examples

## Overview
`crates/render/examples` contains a standalone developer benchmarking example (`bench.rs`) for `vectorcraft-render`. Its goal is to measure frame rendering throughput and culling counts (`Renderer::stats.drawn` and `Renderer::stats.culled`) on a reproducibly generated synthetic vector document.

Architecturally, the directory sits outside the library crate and exercises the public APIs of `vectorcraft-color`, `vectorcraft-doc`, `vectorcraft-geom`, and `vectorcraft-render` to build a `1600.0 x 1200.0` document of ellipses, rectangles, stars, and point text nodes, then benchmarks `Renderer::render` across fit, 400% zoom, and thumbnail viewports.

## Interface
- [bench.rs:main] Example binary entry point (`cargo run --release -p vectorcraft-render --example bench`) accepting an optional first positional CLI argument (`std::env::args().nth(1)`) for shape count `n` (default `20_000`).
- [bench.rs:THREADS] Optional environment variable parsed to set `Renderer::threads` (defaults to `0` on parse failure).
- [bench.rs:ITERS] Optional environment variable parsed as `usize` for the number of timed `Renderer::render` iterations per viewport (default `5`).

## Invariants
- [bench.rs:rng] Deterministic xorshift sequence seeded at `42u64` in `[bench.rs:main]`, returning values in `[0.0, 1.0)` via `(*seed % 1_000_000) as f64 / 1_000_000.0`.
- [bench.rs:main] Populates `Document::new(1600.0, 1200.0)` with `n` path nodes (cycling `i % 3` across ellipses, rectangles with `opacity = 0.8`, and 5-point stars) plus `n / 20` `TextObject::point` nodes, panicking on `Document::insert` errors via `.unwrap()` under `#![allow(clippy::unwrap_used, clippy::expect_used, clippy::panic)]`.
- [bench.rs:main] Executes 1 warm-up `Renderer::render` pass before measuring `iters` passes for each fixed viewport (`fit 2880x1800`, `zoom 400% 2880x1800`, `thumb 400x300`).

## Side Effects
- [bench.rs:main] Reads process CLI arguments (`std::env::args().nth(1)`) and environment variables (`THREADS`, `ITERS`).
- [bench.rs:main] Writes per-viewport frame timing (`ms/frame`) and render statistics (`drawn`, `culled`) to stdout via `println!`.

## Verification
- Run: `cargo test -p vectorcraft-render`
