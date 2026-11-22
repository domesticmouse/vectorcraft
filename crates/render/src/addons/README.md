# crates/render/src/addons

## Overview
The `crates/render/src/addons` directory bridges `vectorcraft-effects`'s Vector Halftone model with `vectorcraft-render`'s rasterization and live-dependency tracking. It provides the rendering-backed sampling step (`sample`) used both by the destructive Object > Vector Halftone operation and by live effect evaluation, and the cached live-art builder (`art`) consumed by rendering, export, and Expand Appearance.

To avoid re-rasterizing unchanged objects on every draw, measure, or export pass, `halftone.rs` maintains a small global MRU cache (`CACHE`) keyed by both the `Node` and the document dependency fingerprint (`Found`) computed by `Renderer::live_found`. When an uncached object is evaluated, it strips the effect via `split`, renders the underlying node into monochrome RGBA or CMYK ink samples, and constructs the replacement dot group via `vectorcraft_effects::addons::halftone`.

## Interface
- [halftone.rs:sample] pub fn sample(doc: &Document, nodes: Vec<Node>, region: Rect, scale: f64, mono: bool, invert: bool) -> Option<Samples> — renders `nodes` from `doc` over `region` at `scale` pixels per point into RGBA (when `mono` is true) or CMYK ink planes (when `mono` is false) and wraps them in `Samples`.
- [halftone.rs:art] pub fn art(doc: &Document, n: &Node) -> Option<Node> — builds or returns the cached Vector Halftone dot group `Node` for `n` if `Halftone::of(n)` is present and produces valid bounds, plan, and samples.
- [halftone.rs:SAMPLED] #[cfg(test)] pub(crate) static SAMPLED: std::cell::Cell<usize> — thread-local counter incremented in `make` to track live-effect sampling calls during tests.

## Invariants
- [halftone.rs:KEPT] [halftone.rs:CACHE] [halftone.rs:art] The `CACHE` `Vec<Kept>` is maintained in MRU order and bounded to at most `KEPT` (8) entries via `cache.insert(0, ...)` and `cache.truncate(KEPT)`.
- [halftone.rs:art] Mutex poison errors on `CACHE` are unwrapped via `.unwrap_or_else(PoisonError::into_inner)` rather than panicking.
- [halftone.rs:art] The `CACHE` mutex guard is explicitly dropped (`drop(cache)`) before calling `make(doc, n, &ht)` so recursive rendering of objects with live halftone effects cannot deadlock on `CACHE`.
- [halftone.rs:art] Cache lookup requires matching both the live dependency fingerprint (`was.0 == found.0` from `Renderer::live_found`) and node value equality (`node == n`).
- [halftone.rs:sample] Sampling operates on a cloned `Document` with `layers` replaced by a single temporary layer (`NodeId(u64::MAX)`, `"halftone"`, `LayerColor::Preset(0)`), leaving the input `doc` unmodified; CMYK ink sampling sets `RenderOptions { skip_templates: true, ..Default::default() }`.
- [halftone.rs:make] `split(n)` separates the un-halftoned source `object` from the output `group` before computing `drawn_bounds`, `ht.plan(bounds)`, optional `art_outline`, and `dot_nodes` (using `&mut || n.id` for dot node IDs).

## Side Effects
- [halftone.rs:CACHE] [halftone.rs:art] Mutates the process-global `static CACHE: Mutex<Vec<Kept>>` by locking it, moving cache hits to index 0, inserting newly built entries, and truncating to `KEPT` (8).
- [halftone.rs:SAMPLED] [halftone.rs:make] Under `#[cfg(test)]`, `make` increments the thread-local `std::cell::Cell<usize>` `SAMPLED`.

## Verification
- Run: `cargo test -p vectorcraft-render`
