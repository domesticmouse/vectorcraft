# crates/effects/src/addons

## Overview
`crates/effects/src/addons` implements VectorCraft's built-in add-on effects across two effect families: Color Effects (`color.rs`, `duotone.rs`, `halftone.rs`) and Path Effects (`path.rs`). Each module exposes its effect ID constants, catalogue metadata (`catalog()`) with parameter documentation and JSON defaults, and parameter-clamped evaluation entry points consumed by `crates/effects`.

The colour add-ons provide both per-colour adjustments and vector halftone generation. `color.rs` implements `Adjust` for Exposure (linear-light gain/offset/gamma), Desaturate, Invert, and Duotone, delegating Duotone's multi-ink (up to four tones), curve LUT sampling, CMYK overprint mixing, and swatch-link preservation to `duotone.rs`. `halftone.rs` converts sampled art (`Samples`) into rotated vector dot grids (`DotShape`, `Halftone::layers`) for mono or CMYK-separated screens, optionally clipped to `art_outline`, and uses a `OnceLock` hook (`set_art` / `halftone_art`) so higher layers (the renderer) can supply pixel sampling without violating crate layering. `path.rs` dispatches live geometry effects (`dashes`, `addAnchors`, `extend`, `close`, `smooth`, `retract`, `reverse`, `simplify`, `split`) to `vectorcraft_pathops::addons` and `crate::stroke::dash` while guarding against non-finite coordinates, oversized paths, and out-of-range JSON parameters.

## Interface
- [color.rs:EXPOSURE] pub const EXPOSURE: &str = "addon.color.exposure"
- [color.rs:DESATURATE] pub const DESATURATE: &str = "addon.color.desaturate"
- [color.rs:INVERT] pub const INVERT: &str = "addon.color.invert"
- [color.rs:DUOTONE] pub use super::duotone::DUOTONE
- [color.rs:EFFECTS] pub const EFFECTS: [&str; 4]
- [color.rs:is_color_effect] pub fn is_color_effect(id: &str) -> bool
- [color.rs:catalog] pub(crate) fn catalog() -> Vec<EffectInfo>
- [color.rs:Adjust] pub(crate) enum Adjust { Exposure { gain, offset, gamma }, Desaturate, Invert, Duotone(Duotone) } with parse/apply
- [duotone.rs:DUOTONE] pub const DUOTONE: &str = "addon.color.duotone"
- [duotone.rs:MAX_TONES] pub const MAX_TONES: usize = 4
- [duotone.rs:MAX_CURVE_POINTS] pub const MAX_CURVE_POINTS: usize = 64
- [duotone.rs:PARAMS] pub(crate) const PARAMS: &str
- [duotone.rs:defaults] pub(crate) fn defaults() -> Value
- [duotone.rs:SwatchKinds] pub type SwatchKinds<'a> = dyn Fn(&str) -> Option<bool> + 'a
- [duotone.rs:swatch_kind] pub fn swatch_kind(d: &Document, name: &str) -> Option<bool>
- [duotone.rs:swatch_kinds] pub fn swatch_kinds(d: &Document) -> HashMap<String, bool>
- [duotone.rs:tone_curve_points] pub fn tone_curve_points(v: Option<&Value>) -> Vec<(f32, f32)>
- [duotone.rs:Duotone] pub struct Duotone with pub(crate) parse, apply_rgb, map_link
- [halftone.rs:HALFTONE] pub const HALFTONE: &str = "addon.color.halftone"
- [halftone.rs:MAX_CELLS] pub const MAX_CELLS: f64 = 100_000.0
- [halftone.rs:MAX_SAMPLE_PIXELS] pub const MAX_SAMPLE_PIXELS: f64 = 16.0e6
- [halftone.rs:catalog] pub(crate) fn catalog() -> Vec<EffectInfo>
- [halftone.rs:has_halftone] pub fn has_halftone(n: &Node) -> bool
- [halftone.rs:DotShape] pub enum DotShape { Circle, Ellipse, Square, Diamond, Line, Euclidean, Elliptical } with DotShape::parse
- [halftone.rs:Samples] pub struct Samples with Samples::new
- [halftone.rs:Halftone] pub struct Halftone with of, cell, plan, layers
- [halftone.rs:art_outline] pub fn art_outline(nodes: &[Node]) -> Option<(BezPath, FillRule)>
- [halftone.rs:dot_nodes] pub fn dot_nodes(layers: Vec<(PathData, Color)>, mono: bool, id: &mut dyn FnMut() -> NodeId) -> Vec<Arc<Node>>
- [halftone.rs:split] pub fn split(n: &Node) -> (Node, Node)
- [halftone.rs:reach] pub fn reach(n: &Node) -> f64
- [halftone.rs:ArtHook] pub type ArtHook = fn(&Document, &Node) -> Option<Node>
- [halftone.rs:set_art] pub fn set_art(f: ArtHook)
- [halftone.rs:halftone_art] pub fn halftone_art(d: &Document, n: &Node) -> Option<Node>
- [path.rs:PREFIX] pub const PREFIX: &str = "addon.path."
- [path.rs:DASHES] pub const DASHES: &str = "addon.path.dashes"
- [path.rs:ADD_ANCHORS] pub const ADD_ANCHORS: &str = "addon.path.addAnchors"
- [path.rs:EXTEND] pub const EXTEND: &str = "addon.path.extend"
- [path.rs:CLOSE] pub const CLOSE: &str = "addon.path.close"
- [path.rs:SMOOTH] pub const SMOOTH: &str = "addon.path.smooth"
- [path.rs:RETRACT] pub const RETRACT: &str = "addon.path.retract"
- [path.rs:REVERSE] pub const REVERSE: &str = "addon.path.reverse"
- [path.rs:SIMPLIFY] pub const SIMPLIFY: &str = "addon.path.simplify"
- [path.rs:SPLIT] pub const SPLIT: &str = "addon.path.split"
- [path.rs:catalog] pub(crate) fn catalog() -> Vec<EffectInfo>
- [path.rs:apply] pub(crate) fn apply(id: &str, p: &Value, path: &PathData, max: usize) -> PathData

## Invariants
- [color.rs:Adjust::parse] Clamps exposure to -20.0..=20.0, offset to -0.5..=0.5, and gamma to 0.1..=10.0; returns None for unknown effect IDs or when Duotone::parse returns None.
- [color.rs:to_linear] / [color.rs:to_srgb] / [color.rs:Adjust::apply] Clamps sRGB/linear channel inputs to 0.0..=1.0 and clamps (to_linear(v) * gain + offset).max(0.0) before applying gamma exponent 1.0 / gamma.
- [duotone.rs:Duotone::parse] Reads at most MAX_TONES (4) tones, filters to object entries with active=true (default true), returns None if no active tones remain, clamps CMYK components to 0.0..=1.0 (0.0 if non-finite), and precomputes a LUT-length RGB lookup table.
- [duotone.rs:tone_curve_points] Caps curve parsing at MAX_CURVE_POINTS (64) points scaled on 100.0.
- [duotone.rs:finite] / [duotone.rs:tone] Replaces non-finite colour components with valid lower bounds, clamps colour components to model bounds (0.0..=1.0, or 0.0..=100.0 / -128.0..=127.0 for Lab), and clamps luma-based tone to 0.0..=1.0 (0.0 if non-finite).
- [duotone.rs:Duotone::map_link] Leaves colours linked to a spot swatch (swatches(name) == Some(true)) unchanged when skip_spot is true, and preserves a swatch link and curve tint only for single-tone configurations whose swatch exists in swatches.
- [halftone.rs:Samples::new] Validates pixel buffer length with checked multiplication (px.len() >= w * h * 4), returning None on overflow or insufficient bytes.
- [halftone.rs:Halftone::from_params] Clamps frequency to 1.0..=300.0 and defaults unrecognised dot shapes to DotShape::Circle.
- [halftone.rs:Halftone::plan] Returns None if bounds have non-positive width/height, non-finite area, or estimated rotated cell count > MAX_CELLS (100_000.0); clamps sample scale to 0.01..=16.0 bounded by MAX_SAMPLE_PIXELS (16.0e6).
- [halftone.rs:screen_dots] / [halftone.rs:Halftone::layers] Clamps cell tone to 0.0..=1.0, skips cells with tone < MIN_TONE (0.01), and retains only non-empty layer paths.
- [halftone.rs:dot_nodes] Sets BlendMode::Multiply on generated path nodes when mono is false.
- [halftone.rs:split] Moves node visibility, lock state, name, opacity, blend, isolate, mask, and attrs onto the returned container group while resetting the sampled object to visible with opacity 1.0 and all HALFTONE effects removed.
- [halftone.rs:set_art] / [halftone.rs:halftone_art] ART is a write-once OnceLock<ArtHook> (first registration stays); halftone_art returns None if has_halftone(n) is false or ART is unset.
- [path.rs:measurable] / [path.rs:apply] Leaves path unchanged if any anchor p, h_in, or h_out coordinate is non-finite or has absolute value > MAX_COORDINATE (1e12).
- [path.rs:apply] / [path.rs:add_anchors] Leaves path unchanged when SIMPLIFY anchor count exceeds MAX_SIMPLIFY_ANCHORS (50_000) or when ADD_ANCHORS exceeds the caller-supplied max anchor budget.
- [path.rs:apply] / [path.rs:dashes] / [path.rs:add_anchors] / [path.rs:extend] Clamps numeric parameters to fixed ranges: dashes/offset to 0..=10_000.0 / -10_000.0..=10_000.0, extend length to ±100_000.0 and percent to ±1000.0, add-anchor count/maxCount to 1..=1000 and distance to 0.01..=100_000.0, smooth ratio to 0.01..=0.5, retract handle length to 0..=100_000.0, and simplify tolerance to 0..=200.0.

## Side Effects
- [halftone.rs:ART] / [halftone.rs:set_art] Writes once to a process-global static OnceLock<ArtHook> (ART) to register the renderer callback used by [halftone.rs:halftone_art].
- [halftone.rs:EUCLIDEAN] / [halftone.rs:ELLIPTICAL] / [halftone.rs:CELL_CIRCLE] / [halftone.rs:CELL_ELLIPSE] / [halftone.rs:CELL_DIAMOND] Lazily initializes process-global static OnceLock<Vec<f64>> dot-size lookup tables on first use of each halftone dot shape.

## Verification
- Run: `cargo test -p vectorcraft-effects`
