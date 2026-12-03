# crates/cad/src/import

## Overview
`crates/cad/src/import` implements the CAD/DXF import pipeline in five modules. `reader.rs` parses DXF data into a `Drawing` structure containing header settings, uppercase-indexed tables (layers, linetypes, text styles, blocks), entities, and ordered layouts (`Model` plus paper-space layouts). `entity.rs` converts entity records into resolved properties (`Props`), geometries (`Geom`), block inserts, and deduplicated warnings under coordinate and array-copy budgets, delegating curve conversion (polylines, arcs, ellipses, NURBS, fit-point splines) to `curve.rs` and single-line/MTEXT control-code and escape decoding to `text.rs`. Finally, `build.rs` transforms the parsed `Drawing` and `ImportOptions` into a `vectorcraft_doc::Document` with layers, symbols, paths, and text under strict scale, extent, nesting, node, block-visit, path-element, dash-pattern, and text-byte budgets. All operations are pure in-memory transformations aside from reading the global font database singleton in `build.rs` for text span measurement.

## Interface
- [build.rs:MAX_EXTENT] pub(crate) const MAX_EXTENT: f64 = 4.0e6 (canvas extent limit in points)
- [build.rs:insunits_points] pub(crate) fn insunits_points(code: i64) -> Option<f64> (converts DXF $INSUNITS codes 1..=24 to points)
- [build.rs:Build] pub(crate) struct Build<'d, 'a> (builder turning a parsed Drawing and ImportOptions into a vectorcraft_doc::Document)
- [build.rs:Build::new] pub fn new(d: &'d Drawing<'a>, o: &'d ImportOptions) -> Self
- [build.rs:Build::run] pub fn run(mut self, layout: &LayoutDef, natural: f64, ratio: f64) -> Result<(Document, Vec<String>), String>
- [curve.rs:Vertex] pub(crate) struct Vertex { pub p: Point, pub bulge: f64 }
- [curve.rs:polyline] pub(crate) fn polyline(verts: &[Vertex], closed: bool) -> Option<BezPath>
- [curve.rs:arc] pub(crate) fn arc(centre: Point, radius: f64, start: f64, sweep: f64) -> Option<BezPath>
- [curve.rs:ellipse] pub(crate) fn ellipse(frame: Affine, start: f64, sweep: f64) -> Option<BezPath>
- [curve.rs:nurbs] pub(crate) fn nurbs(degree: usize, knots: &[f64], ctrl: &[Point], weights: Option<&[f64]>) -> Option<BezPath>
- [curve.rs:through] pub(crate) fn through(pts: &[Point], closed: bool) -> Option<BezPath>
- [curve.rs:bounds] pub(crate) fn bounds(bp: &BezPath) -> Option<vectorcraft_geom::Rect>
- [entity.rs:Col] Crate-internal enum representing entity colour resolution (ByLayer, ByBlock, Rgb([u8; 3])).
- [entity.rs:Lw] Crate-internal enum representing entity lineweight (ByLayer, ByBlock, Default, Hundredths(i32)).
- [entity.rs:Alpha] Crate-internal enum representing entity opacity (ByLayer, ByBlock, Opacity(f32)).
- [entity.rs:Props] Crate-internal struct holding resolved/inherited entity properties (layer, color, lineweight, upper-cased linetype, ltscale, alpha).
- [entity.rs:TextItem] Crate-internal struct for imported single-line or multiline text geometry and styling metadata.
- [entity.rs:Span] Crate-internal enum (Fit(f64), Aligned(f64)) with pub fn scale(self, natural: f64) -> Option<f64>.
- [entity.rs:InsertItem] Crate-internal struct for a block reference (upper-cased block name, cell transforms, attribute items).
- [entity.rs:Geom] Crate-internal enum of converted entity geometries (Path { bp, fill, width }, Text(TextItem), Insert(InsertItem)).
- [entity.rs:Item] Crate-internal struct pairing Props and Geom for a converted entity.
- [entity.rs:Converter] Crate-internal entity converter tracking skipped entity counts (skipped), deduplicated warnings (warnings), and array cell count; exposes pub fn items(&mut self, records: &[EntityRecord<'_>]) -> Vec<Item>.
- [reader.rs:BINARY_SENTINEL] Public &[u8] constant for the AutoCAD Binary DXF file header signature.
- [reader.rs:Header] Crate-internal struct holding DXF header variables (acadver, insunits, measurement, ltscale, lwdefault).
- [reader.rs:LayerDef] Crate-internal struct describing a DXF LAYER table entry.
- [reader.rs:BlockDef] Crate-internal struct describing a DXF block definition (name, base, records, xref).
- [reader.rs:LayoutDef] Crate-internal struct representing a layout (name and optional upper-cased paper block name).
- [reader.rs:MODEL] Crate-internal &str constant "Model" for model space layout name.
- [reader.rs:Drawing] Crate-internal struct aggregating header, layers, linetypes, text styles, blocks, entities, layouts, and section count; exposes read, layout, layout_records, and layer.
- [reader.rs:aci_paper] Crate-internal fn(u8) -> [u8; 3] mapping AutoCAD Color Index to RGB on paper.
- [reader.rs:point] Crate-internal fn(model::Point) -> Point projecting a 3D model point to 2D.
- [text.rs:plain] Crate-internal fn(&str) -> String decoding single-line CAD text (TEXT/ATTRIB) to plain text.
- [text.rs:mtext] Crate-internal fn(&str) -> (String, Option<String>) decoding MTEXT formatting into plain text and the first named font family.

## Invariants
- [build.rs:Build::placement] Scale k must be finite and > 0.0, and transformed bounds plus artboard size must stay within MAX_EXTENT (4.0e6 pt), otherwise returns Err.
- [build.rs:Build::enter] Block nesting rejects depth >= MAX_NEST or cycles present in stack, emitting NESTED warning.
- [build.rs:Build::block] External reference blocks (def.xref) are skipped with XREFS warning.
- [build.rs:MAX_NODES] Total counted nodes (`Path`/`Text` items in `Build::item`, compound subpath children + 1 in `Build::path`, and `SymbolInstance` cells in `Build::insert`; `Group` wrappers do not increment `nodes`) are capped at `MAX_NODES` (`2_000_000`), emitting `TOO_MANY` warning when reached.
- [build.rs:MAX_VISITS] Block placement work in `Build::art` is bounded by `MAX_VISITS` (`1_000_000` in tests, `20_000_000` otherwise), charging `1 + items.len()` per placement and emitting `TOO_MUCH_BLOCK_WORK` warning when exceeded.
- [build.rs:MAX_ELEMENTS] Total `BezPath` elements in `Build::path` are bounded by `MAX_ELEMENTS` (`1_000_000` in tests, `4_000_000` otherwise), emitting `TOO_MANY_POINTS` warning when exceeded.
- [build.rs:MAX_DASH_VALUES] Kept dash pattern values in `Build::path` (multiplied by `subpaths.len() + 1` for compound paths) are bounded by `MAX_DASH_VALUES` (`1_000` in tests, `4_000_000` otherwise; falling back to solid strokes with `TOO_MANY_DASHES`), and `Build::dash` takes at most 64 pattern entries requiring `d.is_dashed()`, finite values, and at least one gap `> 1e-9`.
- [build.rs:MAX_TEXT_BYTES] Copied text, font family, and symbol name bytes are bounded via checked addition in `Build::charge_text` by `MAX_TEXT_BYTES` (`64 KiB` in tests, `64 MiB` otherwise), and font family names longer than `MAX_FAMILY_BYTES` (`256`) are ignored.
- [build.rs:Build::text] Text objects require a finite positive transform scale determinant sqrt `> 1e-12`; lineweight 0 with no explicit width falls back to `THINNEST` (`0.25 pt`) in `Build::path`.
- [build.rs:Build::run] Calls `doc.fix_next_id()` after constructing layers and updates the first artboard rect if present.
- [curve.rs:polyline] Requires at least 1 vertex; `bulge_to` falls back to `line_to` when `|bulge| < 1e-12`, chord length `< 1e-12`, or bulge is non-finite.
- [curve.rs:arc] Requires finite positive radius and finite sweep; clamps sweep to `[-TAU, TAU]`, closes path when `|sweep| >= TAU - 1e-9`, and approximates within `(radius * ARC_TOLERANCE).max(1e-12)` (`ARC_TOLERANCE = 1e-6`).
- [curve.rs:ellipse] Requires finite frame axis norm size `> 1e-12`; clamps sweep to `[-TAU, TAU]` and closes path when `|sweep| >= TAU - 1e-9`.
- [curve.rs:nurbs] Requires `1 <= degree <= MAX_DEGREE` (`11`), `ctrl.len() > degree`, `knots.len() == ctrl.len() + degree + 1`, non-decreasing knots, and `bp.elements().len() > 1`; normalizes positive finite weights with floor `MIN_RELATIVE_WEIGHT` (`1e-100`), skips knot spans with `t1 - t0 <= 1e-12 * (1.0 + t0.abs())`, and bounds rational or `degree > 3` fit subdivision by `SPLINE_TOLERANCE` (`1e-6`), `MAX_DEPTH` (`12`), and `MAX_ELEMENTS` (`200_000`).
- [curve.rs:through] Requires at least 2 points (`pts.len() >= 2`).
- [curve.rs:bounds] Returns `None` if `BezPath` is empty or any bounding-box coordinate is non-finite.
- [entity.rs:MAX_CELLS] Single array insert (`MINSERT`) is capped at `10_000` copies in `Converter::insert`, clamping `(cols, rows)` and recording `BIG_ARRAY` warning.
- [entity.rs:MAX_TOTAL_CELLS] Total array insert copies across a file are budgeted at `2_000_000` in `Converter::insert`; once exhausted, each insert retains at least 1 copy and records `MANY_ARRAYS` warning.
- [entity.rs:MAX_COORD] Entities and `ATTRIB` items with path bounds, path width, text origin/height, or insert transforms exceeding `1e12` (or non-finite insert coefficients) are rejected by `in_range` and emit `FAR_AWAY` warning.
- [entity.rs:SPAN_SCALE] `Span::scale` returns `None` when `d / natural` is non-finite or `<= 0.0`, and clamps valid scales to `[0.01, 100.0]`.
- [entity.rs:Props::read] `Lineweight::Hundredths` values outside `0..=211` fall back to `Lw::ByLayer`, linetype defaults to `"BYLAYER"` uppercased, and `Transparency::Alpha` is normalized by `255.0`.
- [entity.rs:Converter::items] Invisible entities (`!m.common.visible`) are skipped; known non-drawable entities (`is_known`) are ignored while unknown kinds increment `skipped`.
- [entity.rs:Converter::insert] Block inserts with empty/whitespace block names or scale components `|sx| < 1e-12` or `|sy| < 1e-12` return `None`.
- [entity.rs:Converter::polyline] 3D polygon/polyface meshes are dropped with `MESHES` warning, and spline frame/polyface face vertices (`flags & (16 | 128) != 0`) are excluded.
- [entity.rs:Converter::hatch] Empty hatch boundaries return `None`; pattern hatches (`!h.solid` without gradient) emit `PATTERN_HATCH` and return `fill: false`, while gradient hatches emit `GRADIENT_HATCH` and return `fill: true`.
- [entity.rs:Converter::warn] Duplicate warning strings are suppressed before pushing to `Converter::warnings`.
- [entity.rs:ccw_sweep] Counter-clockwise arc sweep angles are normalized to `(0, 360]`, treating `rem_euclid(360.0) < 1e-9` as `360.0`.
- [entity.rs:text] Hidden `ATTRIB`s (flag bit 1 in group 70), whitespace-only text, and non-positive height return `None`; non-positive (or NaN) `width_factor` defaults to `1.0`.
- [entity.rs:mtext] Whitespace-only `MTEXT` and non-positive height return `None`; non-positive (or NaN) `line_spacing` defaults to `1.0`.
- [reader.rs:aci_paper] AutoCAD Color Index 7 maps to black [0, 0, 0] for paper output; all other indices delegate to craft_dxf::model::aci::rgb.
- [reader.rs:layer] The "Defpoints" layer (case-insensitive) always sets plot = false; lineweight falls back to -3 on conversion error.
- [reader.rs:Drawing::read] Layer, linetype, text style, and block lookup maps normalize keys to uppercase; empty-named blocks and text styles are skipped.
- [reader.rs:MAX_LAYOUT_NAME_BYTES] layouts caps total retained paper layout + block name bytes at 4 MiB (4 << 20) and skips duplicate names (ASCII case-insensitive); skipped layouts do not consume budget.
- [reader.rs:layouts] Model space (block: None) is always placed first, followed by paper layouts sorted by tab_order; if no paper layouts exist but paper-space entities are present, a synthetic "Layout1" (*PAPER_SPACE) is added.
- [text.rs:unicode_escape] Decodes 4-hex-digit \U+XXXX/\u+XXXX escapes and pairs high surrogates (0xD800..=0xDBFF) with immediately following low-surrogate escapes (0xDC00..=0xDFFF); unpaired surrogates yield None.
- [text.rs:escapes] Decodes ^  -> ^, ^I -> \t, drops other ^ escapes and control chars except \t; in mtext mode preserves \\ and \S...; stacked fractions for mtext parsing.
- [text.rs:mtext] Strips {/} braces, converts \P/\X/\N to \n and \~ to NBSP, drops formatting toggles and parameterized codes up to ';', converts \Snum^den; fractions, and captures only the first \f family name (before '|').
- [text.rs:percent_codes] Converts %%d/%%p/%%c/%%% to °/±/⌀/%, drops %%u/%%o/%%k, and decodes %%nnn (1-3 ASCII digits) to non-control chars; other %% sequences remain literal.

## Side Effects
- [build.rs:fill_span] Reads the global font database singleton via vectorcraft_text::FontDb::global() to measure laid-out text lines for Span::Fit and Span::Aligned scaling; no file I/O, network, env var, or process side effects exist in build.rs or curve.rs.

## Verification
- Run: `cargo test -p vectorcraft-cad`
