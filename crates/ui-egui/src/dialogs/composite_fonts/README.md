# crates/ui-egui/src/dialogs/composite_fonts

## Overview
This directory contains `sample.rs`, which implements the "Show Sample" preview panel inside the Composite Fonts egui dialog. It constructs a representative sample string (`TEXT` plus unique leading characters from any valid custom character sets) and lays out and renders the composite font using `vectorcraft_text` and `vectorcraft_render` so that glyph rendering matches the main canvas, including color and bitmap glyphs.

Alongside the rendered preview, the module computes typographic reference heights (`Heights`) relative to the baseline—including the Kanji part's em box and ICF box, Roman cap height and x-height, minimum/maximum ascent and descent across all resolved and fallback faces, and ink ascender bounds—and overlays selectable horizontal guide lines with a zoom selector (`ZOOMS`) and dialog field validation.

## Interface
- [sample.rs:TEXT] pub(super) const TEXT: &str = "永国あア、。※Agh12"
- [sample.rs:ZOOMS] pub(super) const ZOOMS: [u64; 7] = [25, 50, 75, 100, 200, 400, 800]
- [sample.rs:Mark] pub(super) enum Mark { IcfBox, EmBox, Baseline, CapHeight, AscentDescent, Ascender, XHeight } with ALL, field(), shown_at_first()
- [sample.rs:Heights] pub(super) struct Heights { em_box, icf_box, cap_height, x_height, ascent_descent, ascender }
- [sample.rs:defaults] pub(super) fn defaults(fields: &mut serde_json::Map<String, Value>)
- [sample.rs:check_field] pub(super) fn check_field(d: &Dialog, field: &str) -> Result<(), String>
- [sample.rs:text] pub(super) fn text(f: &CompositeFont) -> String
- [sample.rs:measure] pub(super) fn measure(f: &CompositeFont, size: f64) -> (BezPath, Heights)
- [sample.rs:show] pub(super) fn show(ui: &mut Ui, d: &mut Dialog, f: &CompositeFont)
- [sample.rs:draw] pub(super) fn draw(f: &CompositeFont, size: f64, baseline: f64, px: (u16, u16), ppp: f32, ink: Color32) -> vectorcraft_render::Rendered

## Invariants
- [sample.rs:check_field] Enforces that `"sample"` and all `Mark::field()` entries in `Dialog::fields` are booleans, and `"zoom"` is a `u64` contained in `ZOOMS`, returning `Err` otherwise.
- [sample.rs:zoom] Defaults zoom to `100` if the `"zoom"` field is missing, non-`u64`, or not in `ZOOMS`.
- [sample.rs:sample_font] Renames the cloned `CompositeFont` to `NAME` (`"VectorCraft Composite Sample"`) and clears its `custom` sets if `CompositeFont::check()` fails.
- [sample.rs:text] Appends the first character of each custom set in `f.custom` to `TEXT` only if not already present (`!t.contains(c)`).
- [sample.rs:show] Clamps preview width to `WIDTH` (`240.0..=720.0`) with fixed `HEIGHT` (`150.0`).
- [sample.rs:render] Skips texture allocation and returns `None` when rounded pixel width or height is `< 1.0`, exceeds `max_texture_side`, or exceeds `u16::MAX`.
- [sample.rs:draw] Returns a zero-filled RGBA buffer of `w * h * 4` bytes if `Renderer::render_node` returns `None`.
- [sample.rs:paint] Keys the cached sample texture and `Heights` on the hash of serialized `f`, `zoom`, `ppp`, `rect` dimensions, `ink`, and `FontDb::global().generation()`.

## Side Effects
- [sample.rs:DRAWN] Reads and updates the thread-local `TexCache<Option<Drawn>>` in `paint`.
- [sample.rs:RENDERER] Borrows and mutates the thread-local `RefCell<vectorcraft_render::Renderer>` via `render_node` in `draw`.
- [sample.rs:measure] Temporarily registers the sample `CompositeFont` on the global `FontDb` via `FontDb::global().lend_composite_fonts(...)`.
- [sample.rs:render] Uploads a GPU texture named `"composite-font-sample"` to the egui context via `ctx.load_texture`.
- [sample.rs:defaults] Mutates `Dialog::fields` to initialize `"sample"`, `"zoom"`, and mark visibility flags; `show` mutates `Dialog::fields` on button or dropdown interaction.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
