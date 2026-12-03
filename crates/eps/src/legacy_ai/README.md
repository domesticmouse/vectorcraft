# crates/eps/src/legacy_ai

## Overview
`crates/eps/src/legacy_ai` implements the legacy Adobe Illustrator PostScript exporter across three modules:
- `prolog.rs`: Defines the PostScript DSC header (`PS_HEADER`), the `VectorCraft_Legacy 1 0` procset resource (`PROLOG`), and font `%%IncludeFont` / encoding setup emitters (`fonts`).
- `encoding.rs`: Provides helper predicates (`invertible`, `writable`, `rotated`, `holds_as_text`, `lost_attributes`, `direct_fill`, `direct_stroke`), Windows-1252 string encoding (`latin_string`), gradient serialization (`gradient_def`), font metric lookup (`font_of`), numeric sanitization (`finite`), and path arc-length parameterization (`segment_point`).
- `writer.rs`: Implements `Writer<'a>` and `Numbered` to serialize `Document` layers, paths, gradients, spot colors, text/outlines, and raster images into legacy Adobe Illustrator PostScript syntax while enforcing image pixel budgets, live-object nesting limits, gradient stop caps, and unique Windows-1252-safe resource naming.

## Interface
- [encoding.rs:gradient_def] pub(super) fn gradient_def(s: &mut String, w: &Writer, name: &str, g: &Gradient)
- [encoding.rs:Ink] pub(super) enum Ink { Gray(f32), Cmyk([f32; 4]), Rgb([f32; 4], [f32; 3]), Spot { cmyk: [f32; 4], name: String, tint: f32 } }
- [encoding.rs:average] pub(super) use crate::ai_ops::average
- [encoding.rs:unit] pub(super) use crate::ai_ops::unit
- [encoding.rs:invertible] pub(super) fn invertible(a: Affine) -> bool
- [encoding.rs:latin_string] pub(super) fn latin_string(name: &str) -> String
- [encoding.rs:writable] pub(super) fn writable(doc: &Document, t: &TextObject) -> bool
- [encoding.rs:rotated] pub(super) fn rotated(t: &TextObject) -> bool
- [encoding.rs:holds_as_text] pub(super) fn holds_as_text(t: &TextObject) -> bool
- [encoding.rs:lost_attributes] pub(super) fn lost_attributes(t: &TextObject) -> bool
- [encoding.rs:font_of] pub(super) fn font_of(st: &CharStyle) -> (String, bool, f64, f64)
- [encoding.rs:finite] pub(super) fn finite(v: f64, default: f64) -> f64
- [encoding.rs:segment_point] pub(super) fn segment_point(path: &BezPath, fraction: f64) -> f64
- [encoding.rs:direct_fill] pub(super) fn direct_fill(p: &Paint) -> bool
- [encoding.rs:direct_stroke] pub(super) fn direct_stroke(s: &StrokeLayer) -> bool
- [prolog.rs:fonts] pub(super) fn fonts(s: &mut String, fonts: &[(String, bool)])
- [prolog.rs:PROCSET] pub(crate) const PROCSET: &str = "VectorCraft_Legacy 1 0"
- [prolog.rs:PROLOG] pub(super) const PROLOG: &str
- [prolog.rs:PS_HEADER] pub(super) const PS_HEADER: &str = "%!PS-Adobe-3.0"
- [writer.rs:Writer] pub(super) struct Writer<'a> holding serialization state with pub(super) fields body, gradients, spots, warnings, setting_notes, and fonts
- [writer.rs:Writer::new] pub(super) fn new(doc: &'a Document, to_art: Affine, o: &LegacyAiOptions) -> Self
- [writer.rs:Writer::latin_name] pub(super) fn latin_name(&mut self, name: &str, warning: &str) -> String
- [writer.rs:Writer::spot_name] pub(super) fn spot_name<'n>(&'n self, name: &'n str) -> &'n str
- [writer.rs:Writer::layer] pub(super) fn layer(&mut self, n: &Node) -> bool
- [writer.rs:Writer::hidden_layer] pub(super) fn hidden_layer(&mut self, n: &Node) -> bool
- [writer.rs:Writer::ink] pub(super) fn ink(&self, p: &Paint) -> Ink
- [writer.rs:Writer::push_hex] pub(super) fn push_hex(s: &mut String, samples: &[u8])
- [writer.rs:Numbered] pub(super) struct Numbered (#[derive(Default)]) with pub(super) fn take(&mut self, base: String) -> String
- [writer.rs:COVERAGE_RUNS] #[cfg(test)] pub(super) thread-local Cell<usize> counting Writer::coverage calls
- [writer.rs:SCANNED_NAMES] #[cfg(test)] pub(super) thread-local Cell<bool> toggling linear name scanning in Numbered::take
- [writer.rs:SCANNED_DEFINITIONS] #[cfg(test)] pub(super) thread-local Cell<bool> toggling linear gradient definition scanning in Writer::defined
- [writer.rs:GRADIENT_COMPARISONS] #[cfg(test)] pub(super) thread-local Cell<usize> counting gradient equality checks in same_gradient

## Invariants
- [encoding.rs:gradient_def] Reverses stop order for non-radial gradients, preserves stop order for radial gradients, encodes spot tint as `1.0 - tint`, and formats stop offset percentages to 5 decimal places.
- [encoding.rs:invertible] Requires `det.is_finite() && det.abs() > 1e-12` for an `Affine` transform to be treated as invertible.
- [encoding.rs:latin_string] Drops characters that `latin::encode` cannot map to Windows-1252 before PostScript byte escaping.
- [encoding.rs:writable] Text is writable only when `holds_as_text(t)` is true, `!rotated(t)` is true (no non-whitespace run with finite `rotation.rem_euclid(360.0) != 0.0`), and no run uses a `CompositeFont` defined in `doc.composite_fonts`.
- [encoding.rs:holds_as_text] Requires horizontal text (`!t.vertical`), empty `ruby`, `!t.stacks_warichu()`, at least one non-empty run, no inline graphics, `Paint::Solid` or `Paint::None` fill/stroke, and all characters (uppercased when `all_caps` is set) accepted by `latin::encode`.
- [encoding.rs:end_bracket] Considers `OnPath` text to end early when `reach < 1.0 - 1e-9` (where `reach` is `end - start` for closed paths or `end` for open paths).
- [encoding.rs:font_of] Clamps `face.units_per_em()` with `.max(1.0)` before dividing ascent/descent, and falls back to `("Helvetica", false, 0.75, 0.25)` if no matching font face is found and ASCII-alphanumeric filtering yields an empty name.
- [encoding.rs:segment_point] Returns `0.0` when total curve arc length is non-finite or `<= 0.0`; clamps `fraction` to `[0.0, 1.0]` and each segment parameter `t` to `[0.0, 0.9999]` using `ACCURACY = 1e-3`.
- [encoding.rs:direct_fill] Accepts `Paint::Solid` or non-empty `Paint::Gradient` excluding `Freeform`, `Conic`, and `Diamond` kinds.
- [encoding.rs:direct_stroke] Accepts only `Paint::Solid` strokes where `stroke::is_plain(s)` is true.
- [prolog.rs:fonts] Emits no output when `fonts` is empty; re-encodes TrueType fonts with `0 0 0 TZ` and custom encoding pairs, and non-TrueType fonts with `0 0 1 TZ`.
- [prolog.rs:PROLOG] Defines the `VectorCraft_Legacy 1 0` PostScript procset inside a fixed 96-entry dictionary (`/VCLegacy 96 dict def`).
- [writer.rs:Writer::push_hex] Compile-time assertion `assert!(HEX_LINE > 0 && HEX_LINE.is_multiple_of(2))`; empty samples appends no lines.
- [writer.rs:Writer::node] Recursive expansion of `SymbolInstance` and live/distorted nodes is bounded by `self.nest < MAX_NEST`; ruler guides (`is_ruler_guide` / `NodeKind::RulerGuide`) are omitted.
- [writer.rs:Writer::image] Skips images with non-invertible pixel-to-art transform (`!invertible(m)`), empty byte blobs, zero dimensions, or pixel count `> MAX_IMAGE_PIXELS`; colorized images require coverage dimensions `(cw, ch) == (w, h)`.
- [writer.rs:Writer::decoded] Rejects images whose `header_size` or decoded dimensions have 0 width/height or exceed `MAX_IMAGE_PIXELS`, decoding within `MAX_IMAGE_PIXELS.saturating_mul(8)`.
- [writer.rs:Writer::gradient] Radial highlight fraction is clamped to at most `1.0` (`off` scaled by `fraction.max(1.0)`, defaulting to `0 0 0 0 Bh` at center); non-classic and spread gradients are fitted/padded/unrolled within `crate::import::MAX_GRADIENT_STOPS`.
- [writer.rs:Writer::define] Deduplicates gradient definitions via `gradient_key` and `same_gradient`, assigning unique names via `Numbered::take`.
- [writer.rs:Writer::spot] Maps each swatch name deterministically to one Windows-1252-safe unique written name in `spot_names` and records each written spot color at most once in `spots`/`spot_set`.
- [writer.rs:Numbered::take] Guarantees unique returned names by appending sequential suffixes (`"{base} {i}"`) searching `(from..tries)` where `from = next.get(&base).copied().unwrap_or(2)` and `tries = from.saturating_add(self.taken.len())`.
- [writer.rs:Writer::text] Skips text objects with non-invertible `t.xf`; [writer.rs:Writer::text_object] closes any open kumi block with `"0 TY"` before emitting `"TO"`; [writer.rs:Writer::char_style] sanitizes non-finite numeric fields via `finite(...)`.
- [writer.rs:Writer::warn] Deduplicates entries in `warnings` (and [writer.rs:Writer::note_setting] in `setting_notes`).

## Side Effects
- [encoding.rs:font_of] Accesses the global `vectorcraft_text::FontDb::global()` singleton to query `face_version`.
- [writer.rs:Writer::new] Reads global active color management state via `vectorcraft_color::cms::active()`.
- [writer.rs:Writer::text_object] Queries global font database `vectorcraft_text::FontDb::global().font_heights_resolved(...)` (and [writer.rs:Writer::outlines] queries `vectorcraft_text::FontDb::global()` for text layout).
- [writer.rs:same_gradient] Under `#[cfg(test)]`, increments thread-local `GRADIENT_COMPARISONS`; [writer.rs:Writer::coverage] increments `COVERAGE_RUNS`; [writer.rs:Writer::defined] reads `SCANNED_DEFINITIONS`; [writer.rs:Numbered::take] reads `SCANNED_NAMES`.

## Verification
- Run: `cargo test -p vectorcraft-eps`
