# crates/engine/src/cmd/addons/color

## Overview
`crates/engine/src/cmd/addons/color` implements four color-focused add-on command modules for the `vectorcraft-engine` command layer: swatch legend generation (`legend.rs`), nearest-swatch lookup and recoloring (`nearest.rs`), CMYK print-preparation fixes (`print_fixes.rs`), and randomized fill coloring (`random_fill.rs`). Each module parses and validates JSON parameters from `Session` commands, delegates geometry/color/overprint/swatch operations to `vectorcraft-color`, `vectorcraft-doc`, `vectorcraft-geom`, and sibling engine command helpers (`colorcmds`, `overprint`, `swatchlib`, `menucmds`, `create`, `typecmd`, `paint`), and returns structured JSON results.

A central architectural pattern across the mutating modules is single-step undo atomicity and swatch-link preservation. `legend.rs` builds a grid of rectangle chips and shrinking area-text labels linked to document swatches inside one `s.edit` call; `nearest.rs` computes perceptual CIEDE2000 matches, imports external library swatches into the document when needed, recolors art links, and squashes history via `squash`; `print_fixes.rs` applies CMYK total-ink limiting, white-overprint clearing, and black-overprint rules across the document or selection inside a single `edit_counted` transaction; and `random_fill.rs` assigns random color, tint, or grayscale fills across eligible filled targets in one `edit_if_changed` transaction.

## Interface
- [legend.rs:specs] `pub fn specs() -> Vec<CommandSpec>` — returns the `CommandSpec` registration for `"addon.color.swatchLegend"` (menu path `Object › Plug-ins › Color Effects`).
- [legend.rs:COMMAND] `pub const COMMAND: &str = "addon.color.swatchLegend"` — command identifier constant for Create Swatch Legend.
- [nearest.rs:find] `pub(super) fn find(s: &mut Session, p: &Value) -> Result<Value>` — handler for `"addon.color.nearestSwatch"` finding closest swatches (CIEDE2000) to a given colour or selected objects.
- [nearest.rs:apply] `pub(super) fn apply(s: &mut Session, p: &Value) -> Result<Value>` — handler for `"addon.color.applyNearestSwatch"` recoloring selected objects to their nearest swatches in a library or the document.
- [print_fixes.rs:run] `pub(super) fn run(s: &mut Session, p: &Value) -> Result<Value>` — handler for `"addon.color.printFixes"` applying CMYK ink limiting, white overprint removal, and black overprint rules.
- [random_fill.rs:SCHEMES] `pub const SCHEMES: [&str; 3] = ["color", "tint", "gray"]` — supported random fill schemes.
- [random_fill.rs:run] `pub(super) fn run(s: &mut Session, p: &Value) -> Result<Value>` — handler for `"addon.color.randomFill"` randomizing fill color, tint, or gray level across eligible targets and returning `{ "count": usize }`.

## Invariants
- [legend.rs:number] Rejects non-finite or out-of-range numeric parameters via `Result` error; [legend.rs:legend] enforces whole-number `columns` in `1..=50`, `size` in `8..=1000`, `gap` in `0..=1000`, and `x`/`y` in `-1e6..=1e6`.
- [legend.rs:VALUES] Value display keys are restricted to `["hex", "rgb", "cmyk", "lab", "gray"]` with duplicates rejected ([legend.rs:legend]); [legend.rs:value_lines] clamps RGB/CMYK/Gray channels to `0.0..=1.0`.
- [legend.rs:MAX_CHIPS] Swatch legend generation fails if the resolved colour swatch list is empty or exceeds `MAX_CHIPS` (`2000`) ([legend.rs:legend]).
- [legend.rs:legend] Label text colour switches on Lab lightness (`Color::WHITE` when `L < 50.0`, else `Color::BLACK`), text size is clamped to `4.0..=12.0`, padding to `1.0..=8.0`, inner area width/height to `>= 1.0` with `AreaFit::ShrinkText`, and all nodes are inserted as one `"Swatch Legend"` group inside a single `s.edit` undo step.
- [nearest.rs:find] Validates `count` in `1..=50` (default `5`) and requires either a valid `color` parameter or a non-empty selection/ID list; [nearest.rs:apply] requires a non-empty selection/ID list.
- [nearest.rs:candidates] Filters out reserved swatches (`!w.is_reserved()`) and non-colour swatches (`w.paint.color()?`), returning an error if the target library is missing or has no colours.
- [nearest.rs:MAX_COLORS] Caps unique solid and gradient-stop colours extracted from fills/strokes/text runs at `100` ([nearest.rs:art_colors]); [nearest.rs:nearest] sorts matches ascending by CIEDE2000 (`delta_e2000` with `f32::total_cmp`) and truncates to `count`.
- [nearest.rs:apply] Adds external library swatches to the document via `swatch.library.add` before recoloring so global/spot swatch links remain valid, then squashes all history steps into one `"Apply Nearest Swatch"` undo step.
- [print_fixes.rs:run] Requires `doc.color_mode == ColorMode::Cmyk`; validates `scope` as `"selection"`, `"document"`, or omitted (defaulting to selection if non-empty, else document layers).
- [print_fixes.rs:percent] Validates `inkLimit` in `0..=400` (%) and `overprintBlack` in `0..=100` (%); [print_fixes.rs:Fixes::of] rejects calls where `ink_limit <= 0.0`, `overprint_black <= 0.0`, and `!remove_white_overprint`.
- [print_fixes.rs:Fixes::limit] Scales CMYK channels proportionally to `ink_limit` only when `total > max` and `total.is_finite()`, preserving pure black (CMYK with `c`/`m`/`y <= 0.005` and Gray) when `exclude_pure_black` is true; [print_fixes.rs:run] preserves `REGISTRATION` and document spot swatch links (`!spots.contains`), clearing swatch links on modified process colours.
- [print_fixes.rs:Fixes::overprint] Skips ruler guides (`!c.is_ruler_guide()`), restricts black overprint to `NodeKind::Text` when `text_only` is true, and executes all changes inside one `edit_counted` (`"Print Ink Fixes"`) undo transaction.
- [random_fill.rs:scheme] Validates `scheme` in `SCHEMES` (`["color", "tint", "gray"]`, default `"color"`), `min`/`max` percentages in `0.0..=100.0` with `min <= max` (disallowed for `"color"`), and requires `swatch` only when `scheme == "tint"` (must resolve via `swatch_solid` and support `d.tint_paint(&base, 1.0)`).
- [random_fill.rs:run] Skips hidden/locked nodes and descendants, locked artboards, clipping paths, guides, unfilled objects, text/images/symbols/blends/envelopes, and graph design art (unless `series_compound`), deduplicates targets, returns `{ "count": 0 }` without editing when empty, and records an undo step only when at least one fill paint changes.

## Side Effects
- [legend.rs:legend] Calls `s.edit("Create Swatch Legend", ...)` to allocate node IDs, insert a `"Swatch Legend"` `Group` (rectangle chips and area-text labels linked to swatches) into `target_parent`, replace `Selection` with `[gid]`, and record one undo step.
- [nearest.rs:find] None (read-only query).
- [nearest.rs:apply] When used swatches are non-empty, invokes `"swatch.library.add"` if `library != DOCUMENT_SWATCHES`, recolors via `recolor_links`, and squashes history into one `"Apply Nearest Swatch"` undo step.
- [print_fixes.rs:run] Calls `edit_counted(s, "Print Ink Fixes", ...)` to mutate node fills/strokes, clear paper-white overprints, and apply black overprint inside one undo transaction.
- [random_fill.rs:run] Calls `edit_if_changed(s, "Randomize Fill Colors", ...)` and `keeping_series_paint` to mutate `n.appearance.set_fill(paint)` on eligible targets whose fill paint changes, recording one undo step when `count > 0`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
