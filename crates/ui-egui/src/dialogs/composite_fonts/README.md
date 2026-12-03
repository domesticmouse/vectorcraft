# crates/ui-egui/src/dialogs/composite_fonts

## Overview
This directory contains `sample.rs`, which implements the "Show Sample" preview panel inside the Composite Fonts egui dialog. It constructs a representative sample string (`TEXT` plus unique leading characters from any valid custom character sets) and lays out and renders the composite font using `vectorcraft_text` and `vectorcraft_render` so that glyph rendering matches the main canvas, including color and bitmap glyphs.

Alongside the rendered preview, the module computes typographic reference heights (`Heights`) relative to the baseline—including the Kanji part's em box and ICF box, Roman cap height and x-height, minimum/maximum ascent and descent across all resolved and fallback faces, and ink ascender bounds—and overlays selectable horizontal guide lines with a zoom selector (`ZOOMS`) and dialog field validation.

## Interface
- [sample.rs:TEXT] `pub(super) const TEXT: &str = "永国あア、。※Agh12"`
- [sample.rs:ZOOMS] `pub(super) const ZOOMS: [u64; 7] = [25, 50, 75, 100, 200, 400, 800]`
- [sample.rs:Mark] `pub(super) enum Mark { IcfBox, EmBox, Baseline, CapHeight, AscentDescent, Ascender, XHeight }` with `ALL`, `field()`, `shown_at_first()`
- [sample.rs:Heights] `pub(super) struct Heights { pub em_box: Option<(f64, f64)>, pub icf_box: Option<(f64, f64)>, pub cap_height: Option<f64>, pub x_height: Option<f64>, pub ascent_descent: Option<(f64, f64)>, pub ascender: Option<f64> }`
- [sample.rs:defaults] `pub(super) fn defaults(fields: &mut Map<String, Value>)`
- [sample.rs:is_field] `pub(super) fn is_field(field: &str) -> bool`
- [sample.rs:check_field] `pub(super) fn check_field(field: &str, value: &Value) -> Result<(), String>`
- [sample.rs:shown] `pub(super) fn shown(fields: &Map<String, Value>) -> bool`
- [sample.rs:text] `pub(super) fn text(f: &CompositeFont) -> String`
- [sample.rs:measure] `pub(super) fn measure(f: &CompositeFont, size: f64) -> (BezPath, Heights)`
- [sample.rs:show] `pub(super) fn show(ui: &mut Ui, fields: &mut Map<String, Value>, f: &CompositeFont)`
- [sample.rs:draw] `pub(super) fn draw(f: &CompositeFont, size: f64, baseline: f64, px: (u16, u16), ppp: f32, ink: Color32) -> vectorcraft_render::Rendered`

## Invariants
- [sample.rs:check_field] Enforces that `"zoom"` is a `u64` contained in `ZOOMS` and all other sample/mark fields are booleans, returning `Err` otherwise.
- [sample.rs:zoom] Defaults zoom to `100` if the `"zoom"` field is missing, non-`u64`, or not in `ZOOMS`.
- [sample.rs:Mark::shown_at_first] Only `IcfBox`, `EmBox`, and `Baseline` start visible; `defaults` initializes `"sample"` to `false`, `"zoom"` to `100`, and each mark field to `shown_at_first()`.
- [sample.rs:sample_font] Renames the cloned `CompositeFont` to `NAME` (`"VectorCraft Composite Sample"`) and clears its `custom` sets if `CompositeFont::check()` fails.
- [sample.rs:text] Always begins with `TEXT` and appends the first character of each custom set in `f.custom` only if not already present (`!t.contains(c)`).
- [sample.rs:measure] Computes `em_box` and `icf_box` from the first character of `TEXT`, `cap_height` and `x_height` from `'A'`, `ascent_descent` across distinct `(face.id(), em.to_bits(), shift.to_bits(), v.to_bits())` of non-whitespace characters, and `ascender` only when `ink.height() > 0.0`.
- [sample.rs:image] Clamps rounded pixel dimensions `(points * ppp).round()` to `[1.0, f32::from(u16::MAX)]` before converting to `u16` (`WIDTH = 720.0`, `HEIGHT = 150.0`).
- [sample.rs:mark_line] Ignores non-finite or negative `y` rows and bounds row/slice writes to image dimensions using saturating arithmetic.
- [sample.rs:draw] Returns a zero-filled RGBA buffer of `w * h * 4` bytes if `Renderer::render_node` returns `None`.
- [sample.rs:show] Keys the `Picture` `Revision` on serialized `f`, `zoom_now`, `ppp`, `ink`, `FontDb::global().generation()`, and active mark fields.

## Side Effects
- [sample.rs:defaults] Mutates `fields` to insert `"sample"`, `"zoom"`, and all `Mark::field()` keys.
- [sample.rs:measure] Reads `FontDb::global()` and temporarily lends the sample `CompositeFont` via `FontDb::global().lend_composite_fonts(...)`.
- [sample.rs:RENDERER] Borrows and mutates the thread-local `RefCell<vectorcraft_render::Renderer>` via `render_node` in `draw`.
- [sample.rs:mark_line] Mutates `image.pixels` in place to draw horizontal colored guide lines.
- [sample.rs:show] Reads `FontDb::global().generation()` and `ui.ctx().pixels_per_point()`, renders `Picture`, `Swatch`, `ToggleButton`, `Text`, and `Select` widgets into `ui`, and mutates `fields` in place on toggle or zoom changes.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
