# crates/trace/src/quantize

## Overview
`crates/trace/src/quantize` implements raster quantization support modules for `vectorcraft-trace`, covering palette generation, rare-color preservation, anti-aliased and cut-edge pixel settling, and region-based denoising:
- Palette construction (`palette.rs`): Otsu median-cut (`median_cut`), 1D/Oklab k-means/Lloyd refinement (`kmeans_1d`, `color_palette`), flat-color detection (`flat_colors`, `flat_palette`, `flat_count`), and document swatch library selection.
- Rare colors (`rare.rs`): Coherent rare-color detection outside palette centers (`rare_colours`), cut-edge anti-aliasing blend tracing (`TracedAs`, `TracedAsColor`), rare-color budgeting (`kept_rare`), and k-means refinement around fixed rare centers (`refine_around`).
- Cut-edge & blend settling (`cut_edge.rs`): Continuous-tone detection (`continuous_tone`), pixel selection filtering (`choosing_pixels`), narrow/wide anti-aliased and cut-edge pixel settling (`settled`, `settled_wide`, `settle_cut_edges`), and label/palette compaction (`compact`).
- Denoising (`denoise.rs`): 4-connected region denoising via union-find and min-heap merging (`denoise`, `denoise_keeping`, `denoise_nearest`) with optional Oklab/source-guided merging (`Source`) and transparent barrier preservation.

## Interface
- [cut_edge.rs:settled] pub(super) fn settled(q: Quantized, img: &Raster, own: &[bool]) -> Quantized
- [cut_edge.rs:settles_wide] pub(super) fn settles_wide(params: &TraceParams) -> bool
- [cut_edge.rs:settled_wide] pub(super) fn settled_wide(q: Quantized, img: &Raster, own: &[bool], gray: bool) -> Quantized
- [cut_edge.rs:continuous_tone] pub(crate) fn continuous_tone(img: &Raster) -> bool
- [cut_edge.rs:compact] pub(super) fn compact(mut labels: Vec<u16>, palette: Vec<[u8; 3]>) -> Quantized
- [cut_edge.rs:settle_cut_edges] pub(crate) fn settle_cut_edges(q: &mut Quantized, img: &Raster, gray: bool) -> Vec<bool>
- [cut_edge.rs:choosing_pixels] pub(super) fn choosing_pixels(img: &Raster, gray: bool) -> Vec<bool>
- [denoise.rs:denoise] pub fn denoise(labels: &mut [u16], w: usize, h: usize, min_area: usize)
- [denoise.rs:NEAREST_APART] pub(crate) const NEAREST_APART: f64 = 10.0
- [denoise.rs:NEAREST_BORDER] pub(crate) const NEAREST_BORDER: f64 = 0.1
- [denoise.rs:NEAREST_PIXELS] pub(crate) const NEAREST_PIXELS: u32 = 2
- [denoise.rs:Source] pub(crate) struct Source<'a> { labs, rgba, blended, gray }
- [denoise.rs:denoise_keeping] pub(crate) fn denoise_keeping(labels: &mut [u16], w: usize, h: usize, min_area: usize, keep: &[bool])
- [denoise.rs:denoise_nearest] pub(crate) fn denoise_nearest(labels: &mut [u16], w: usize, h: usize, min_area: usize, keep: &[bool], source: Option<&Source>)
- [palette.rs:Bin] pub(super) struct Bin { pub(super) n: u64, add(), mean() }
- [palette.rs:HistKey] pub(super) struct HistKey { new(), key() }
- [palette.rs:nearest_1d] pub(super) fn nearest_1d(levels: &[f64], v: f64) -> usize
- [palette.rs:kmeans_1d] pub(super) fn kmeans_1d(hist: &[u64; 256], k: usize) -> Vec<f64>
- [palette.rs:nearest_lab] pub(super) fn nearest_lab(labs: &[[f64; 3]], c: [f64; 3]) -> usize
- [palette.rs:nearest_library] pub(super) fn nearest_library(labs: &[[f64; 3]], c: [f64; 3]) -> usize
- [palette.rs:LIBRARY_COMPARISONS] #[cfg(test)] pub(crate) thread_local static LIBRARY_COMPARISONS: std::cell::Cell<usize>
- [palette.rs:SWATCH_LOOKUPS] #[cfg(test)] pub(crate) thread_local static SWATCH_LOOKUPS: std::cell::Cell<usize>
- [palette.rs:labs] pub(super) fn labs(colors: &[[f64; 3]]) -> Vec<[f64; 3]>
- [palette.rs:FULL_TONE_MAX] pub const FULL_TONE_MAX: usize = 256
- [palette.rs:full_tone_least] pub(super) fn full_tone_least(detail: f64) -> usize
- [palette.rs:Used] pub(super) type Used = (usize, [f64; 3], f64)
- [palette.rs:TracedAs] pub(super) type TracedAs = ([f64; 3], usize, usize)
- [palette.rs:color_palette] pub(super) fn color_palette(used: &[Used], params: &TraceParams) -> Vec<[f64; 3]>
- [palette.rs:flat_colors] pub(super) fn flat_colors(used: &[Used], detail: f64) -> Option<usize>
- [palette.rs:flat_palette] pub(super) fn flat_palette(used: &[Used], n: usize) -> Vec<[f64; 3]>
- [palette.rs:flat_count] pub(super) fn flat_count(used: &[Used], detail: f64) -> Option<(usize, Option<usize>)>
- [palette.rs:ColorBox] pub(super) struct ColorBox
- [palette.rs:centers] pub(super) fn centers(boxes: &[ColorBox]) -> Vec<[f64; 3]>
- [palette.rs:median_cut] pub(super) fn median_cut(used: &[Used], k: usize, spread: f64) -> Vec<ColorBox>
- [rare.rs:RARE_ISLAND] pub(crate) const RARE_ISLAND: usize = 4 — minimum 4-connected region pixel count used for multi-island rare-color coherence (and referenced for noise removal)
- [rare.rs:rare_colours] pub(super) fn rare_colours(img: &Raster, own: &[bool], choose: &[bool], hk: &HistKey, centers: &[[f64; 3]]) -> (Vec<[f64; 3]>, Vec<TracedAs>) — detects rare coherent colors outside `centers` and separates cut-edge anti-aliased blends (`TracedAs`)
- [rare.rs:kept_rare] pub(crate) fn kept_rare(colors: impl IntoIterator<Item = ([f64; 3], Option<[f64; 3]>, Option<usize>)>) -> (Vec<[f64; 3]>, Vec<TracedAsColor>) — caps kept rare colors at `RARE_BUDGET` spaced by `RARE_APART` while preserving all traced blend mappings
- [rare.rs:TracedAsColor] pub(crate) type TracedAsColor = ([f64; 3], [f64; 3], Option<usize>) — `(color, target_rare_color, optional_other_side_source)`
- [rare.rs:refine_around] pub(super) fn refine_around(used: &[Used], mut centers: Vec<[f64; 3]>, fixed: usize) -> Vec<[f64; 3]> — 4-iteration Oklab k-means refinement over `used` that updates `centers[..fixed]` while keeping `centers[fixed..]` fixed

## Invariants
- [cut_edge.rs:settled_by] Returns `q` unchanged if `q.labels.len() != w * h || own.len() != w * h`; computes updates against the pre-pass `q.labels` snapshot and compacts the palette only when labels change.
- [cut_edge.rs:Changes] Bounds per-band memory by switching from `(usize, u16)` pairs to a full `Vec<u16>` slice copy once pairs exceed `self.len * size_of::<u16>() / size_of::<(usize, u16)>()`.
- [cut_edge.rs:settles_wide] Returns `true` only for `Mode::Grayscale` with `colors <= 16` (`LIMITED_COLORS`), or `Mode::Color | Mode::Logo` with `Palette::Limited` and `colors <= 16`; `false` for `Mode::BlackAndWhite`.
- [cut_edge.rs:settled_wide_by] Returns `q` unchanged if dimensions are zero or buffer lengths do not equal `w * h`; processes strips of `BLEND_STRIP` (7) columns in parallel via `crate::parallel_map` when multiple column groups exist, keeping `OWN_NEAR = 4`, `BLEND_REACH = 8`, `NEAR_COLORS = 8`, `BETTER_FIT = 0.25`, and `ON_THE_LINE = 0.15`.
- [cut_edge.rs:on_one_curve] Returns `0` when there are no opaque pixels (`alpha >= 128`) or covariance spread is `<= 1e-9` across 64 power-iteration steps in `main_direction`.
- [cut_edge.rs:compact] Preserves `TRANSPARENT` labels unchanged while removing unused palette entries and deduplicating identical `[u8; 3]` colors.
- [cut_edge.rs:settle_cut_edges] Returns an empty `Vec` if `q.labels.len() != w * h || px.len() != w * h`; leaves non-cut-edge pixels, `TRANSPARENT` pixels, and pixels reaching a fully opaque (`alpha == 255`) pixel of their own label within 2 steps unchanged, and only settles blends within `EDGE_BLEND = 8.0` in Oklab x 100.
- [cut_edge.rs:choosing_pixels] Excludes cut-edge blend pixels and semi-transparent (`128..=254`) pixels within `CUT_EDGE_BAND` (2) 4-connected steps of them that also pass `edge_blend_of`, falling back to all `alpha >= 128` pixels if none remain.
- [denoise.rs:denoise_nearest] Early-returns without modifying `labels` if `min_area <= 1`, `w == 0`, `h == 0`, `w * h != labels.len()`, or `labels.len() >= u32::MAX` (`NONE`).
- [denoise.rs:denoise_nearest] Treats `TRANSPARENT` as a barrier (never merged or overwritten); merges 4-connected regions in strict ascending `(area, id)` order, retaining regions with `area >= RARE_ISLAND` whose color is marked in `keep` and leaving opaque islands surrounded only by transparency intact.
- [denoise.rs:denoise_nearest] Ignores `source` unless `s.labs` covers all region labels and `s.rgba.len() == labels.len() * 4`; excludes `source.blended` pixels from `mean_lab` and applies `NEAREST_APART` (10.0) / `NEAREST_BORDER` (0.1) only when `area >= NEAREST_PIXELS` (2) or the longest border is unique.
- [palette.rs:HistKey::new] Maps opaque pixel channels (`alpha >= 128`) with shift in `0..=3` so `HistKey::key` is always within `0..(1 << 15)` (32,768 bins).
- [palette.rs:Bin::mean] Guards against zero division with `self.n.max(1) as f64`.
- [palette.rs:color_palette] Clamps `params.colors` to `2..=256` and `params.color_detail / 100.0` to `0.0..=1.0`; falls back to `Limited` behavior when `Palette::DocumentLibrary` has empty `swatches`.
- [palette.rs:flat_count] Returns `Some((2, None))` when total bin weight `<= 0.0`, enforces at least 2 colors (`colours.len().max(2)`), and rejects continuous-tone distributions exceeding `FLAT_BINS` (96) or 32 boxes or failing the 90% weight / 50% peak thresholds.
- [palette.rs:clean_levels] Requires `(2..=16)` bins (`CLEAN_LEVELS`), each with weight `>= min_share` and pairwise channel separation `>= 12.0` (`LEVELS_APART`).
- [palette.rs:library_colors] Deduplicates `swatches` in input order and returns at most `k.max(1)` swatches ranked by weighted assignment using `LIBRARY_CHROMA_WEIGHT` (3.0) on Oklab a/b channels.
- [palette.rs:median_cut_apart] Returns a single white `ColorBox` when `used.is_empty()`; cuts at most `k` boxes by Otsu between-side variance, splitting boxes narrower than `spread` only while `boxes.len() < least` and scaling gain by `(d / apart)^2` for dark grays (`L < 30.0`, `chroma < 3.0`) when `apart > 0.0`.
- [palette.rs:refine] Caps Lloyd refinement at 12 iterations, stopping early when max squared center shift `< 0.25`.
- [rare.rs:rare_colours] Returns `(vec![], vec![])` immediately if `centers.is_empty()` or `own.len() != pixels.len()`.
- [rare.rs:rare_groups] Only counts pixels with `*own && pixel[3] >= 128` into `1 << 15` histogram bins; keeps bins with Oklab distance `>= RARE_APART` (2.5) from all `center_labs` and each center's heaviest bin, sorted by descending count, and caps grouping at 64 groups (`groups.len() < 64`) with members within `< RARE_APART` of the group's first member.
- [rare.rs:choose_rare_groups] Requires `weight > 0.0`, flatness `heaviest >= 0.5 * weight`, coherence (`largest >= RARE_REGION` (8) or `islands >= RARE_ISLANDS` (3 regions >= `RARE_ISLAND` (4))), and `inner >= RARE_ISLAND` when `is_mix(mean, centers)` (`t` in `0.12..=0.88`, squared sRGB off-line distance `< 144.0`); sorts candidates by descending region size, descending weight, then mean sRGB order.
- [rare.rs:trace_edge_blends] Only evaluates edge blends for groups with `beside_left_out` and `inner < RARE_ISLAND`; `[rare.rs:best_blend_target]` requires `count > 0 && count * CUT_EDGE_MIX_TOUCH >= pixel_count` (`CUT_EDGE_MIX_TOUCH = 32`) and projection `along >= CUT_EDGE_MIX_FROM` (`0.45`), selecting the target with minimum Oklab distance.
- [rare.rs:kept_rare] Keeps at most `RARE_BUDGET` (6) non-traced rare colors each at Oklab distance `>= RARE_APART` (2.5) from prior kept colors, while emitting all traced colors in `traced_as` regardless of `RARE_BUDGET`.
- [rare.rs:refine_around] Runs 4 iterations and updates only `centers[..fixed]` where assigned bin weight `k > 0.0`, leaving `centers[fixed..]` unchanged; indexing across slices uses bounds-checked `.get`/`.get_mut` without panicking.

## Side Effects
- [palette.rs:LIBRARY_COMPARISONS] / [palette.rs:SWATCH_LOOKUPS] Under `#[cfg(test)]`, thread-local `Cell<usize>` counters incremented in `[palette.rs:nearest_library]` and `[palette.rs:library_colors]`.
- [cut_edge.rs:settle_cut_edges] / [denoise.rs:denoise_nearest] Mutate caller-owned `&mut Quantized` and `&mut [u16]` buffers in place (and dispatch via `crate::parallel_map` in `[cut_edge.rs:settled_wide_by]`); no file I/O, network, or non-test global state side effects exist.

## Verification
- Run: `cargo test -p vectorcraft-trace`
