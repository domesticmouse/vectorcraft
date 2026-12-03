# crates/brush/src

## Overview
`vectorcraft-brush` (`crates/brush/src`) implements VectorCraft's five brush types—Calligraphic, Scatter, ArtBrush, PatternBrush, and Bristle—along with their serialization, library management, and stroke geometry expansion. `crates/brush/src/lib.rs` defines the public brush data model, JSON parsing/sanitization, per-stroke option overrides, document brush library helpers, and cycle-safe stroke expansion and reach queries. Supporting modules provide arc-length parameterized path flattening and deterministic RNG/hashing ([track.rs]), calligraphic nib and bristle strand sweep generation ([calli.rs]), path-warping and tile/copy placement along tracks with affine fast-paths, cubic fitting, and anchor/iteration budgets ([warp.rs]), brush colorization and hue jitter ([colorize.rs]), built-in default presets ([defaults.rs]), and document-mounted brush asset ID/link tracking ([stored_art.rs]).

## Interface
- [lib.rs:stored_art] public submodule for stored brush art resource IDs
- [lib.rs:track] public submodule for path track flattening and RNG seeding
- [lib.rs:art_colors] [lib.rs:colorize] [lib.rs:instance_art] [lib.rs:stain] [lib.rs:tint_node] [lib.rs:defaults] [lib.rs:serde_json] public re-exports
- [lib.rs:DOC_KEY] const &str = "brushes" (Document::unknown library key)
- [lib.rs:CURRENT_KEY] const &str = "currentBrush" (Document::unknown current brush key)
- [lib.rs:Brush] struct with name and BrushKind; methods art, art_mut, from_json, sanitize, with_stroke_options, stroke_options_that_differ
- [lib.rs:BrushKind] tagged enum (Calligraphic, Scatter, Art, Pattern, Bristle); methods label, type_id, colorization, stroke_option_keys
- [lib.rs:Colorization] enum (None, Tints, TintsAndShades, HueShift); const IDS; methods id, parse
- [lib.rs:Calligraphic] struct (angle, roundness, size, variation, modes); consts RANGES, MAX_VARIATION; methods modes, uses_pressure, uses_pen, moved
- [lib.rs:Variation] enum (Fixed, Random, Pressure, Tilt, Bearing, Rotation, StylusWheel); consts ALL, OTHER; methods offered, id, label, parse, follows_pen
- [lib.rs:PenAt] pub(crate) struct; methods uniform, of, control
- [lib.rs:Scatter] struct (art, size, spacing, scatter, rotation, rotation_relative_to_path, colorization, hue_jitter, saturation_jitter, brightness_jitter, modes); consts RANGES, HUE_JITTER_RANGE, SATURATION_JITTER_RANGE, BRIGHTNESS_JITTER_RANGE; methods values, modes
- [lib.rs:Direction] enum (LeftToRight, RightToLeft, TopToBottom, BottomToTop)
- [lib.rs:ArtScale] tagged enum (Proportional, Stretch, BetweenGuides { start, end })
- [lib.rs:ArtBrush] struct (art, direction, scale, width, width_mode, width_max, flip_along, flip_across, overlap, colorization); const WIDTH_RANGE; method width_range
- [lib.rs:PatternFit] enum (Stretch, AddSpace, Approximate)
- [lib.rs:CornerSource] enum (None, AutoCentered, AutoBetween, AutoSliced, AutoOverlap); const ALL; methods id, parse
- [lib.rs:PatternBrush] struct (side, outer_corner, inner_corner, start, end, frames/swatches/sources, scale, scale_mode: Option<Variation>, scale_max: Option<f64>, spacing, fit, flip_along, flip_across, colorization); consts SCALE_RANGE, SPACING_RANGE; method scale_range(&self) -> (f64, f64)
- [lib.rs:BristleShape] enum (RoundPoint, FlatPoint, RoundBlunt, FlatBlunt, RoundCurve, FlatCurve, RoundAngle, FlatAngle, RoundFan, FlatFan)
- [lib.rs:Bristle] struct (shape, size, length, density, thickness, opacity, stiffness); consts SIZE_RANGE, LENGTH_RANGE, PERCENT_RANGE, MAX_NAME_CHARS
- [lib.rs:keep_items] pub fn merging null array slots from current options into new options
- [lib.rs:library] [lib.rs:parse_library] [lib.rs:store] [lib.rs:find] [lib.rs:current] [lib.rs:unique_name] public brush library management functions
- [lib.rs:stroke_pieces] [lib.rs:node_pieces] [lib.rs:node_bezpath] [lib.rs:has_brush] [lib.rs:keeps_brush_size] [lib.rs:reach] [lib.rs:reach_within] [lib.rs:expand] [lib.rs:preview_path] [lib.rs:pieces_bounds] public brush geometry and query functions
- [lib.rs:filled] pub(crate) fn creating a filled Path node with NodeId(0)
- [calli.rs:Nib] pub(crate) struct Nib with new and support methods
- [calli.rs:sweep] pub(crate) fn sweep(t: &Track, nib: &dyn Fn(f64) -> Nib, step: Option<f64>) -> Vec<SubPath>
- [calli.rs:calligraphic] pub(crate) fn calligraphic(c: &Calligraphic, bp: &BezPath, weight: f64, stroke: &StrokeLayer, name: &str) -> Vec<Node>
- [calli.rs:bristle] pub(crate) fn bristle(b: &Bristle, bp: &BezPath, weight: f64, stroke: &StrokeLayer, name: &str) -> Vec<Node>
- [colorize.rs:colorize] pub fn colorize(n: &mut Node, mode: Colorization, stroke: &Paint)
- [colorize.rs:jitter_hues] pub(crate) fn jitter_hues(copies: &mut [Node], amount: f64, seed: u64)
- [colorize.rs:jitter_saturations] pub(crate) fn jitter_saturations(copies: &mut [Node], amount: f64, seed: u64)
- [colorize.rs:jitter_brightnesses] pub(crate) fn jitter_brightnesses(copies: &mut [Node], amount: f64, seed: u64)
- [colorize.rs:instance_art] pub use vectorcraft_doc::symbol_overrides::instance_art
- [colorize.rs:stain] pub use vectorcraft_doc::symbol_overrides::stain
- [colorize.rs:tint_node] pub use vectorcraft_doc::symbol_overrides::tint_node
- [colorize.rs:art_colors] pub fn art_colors<'a>(nodes: impl IntoIterator<Item = &'a Node>) -> Vec<Color>
- [defaults.rs:dot_art] pub(crate) fn dot_art() -> Node
- [defaults.rs:taper_art] pub(crate) fn taper_art() -> Node
- [defaults.rs:stitch_tile] pub(crate) fn stitch_tile() -> Node
- [defaults.rs:defaults] pub fn defaults() -> &'static [Brush]
- [stored_art.rs:holds_files] pub(crate) fn holds_files(n: &Node) -> bool
- [stored_art.rs:StoredArt] pub struct StoredArt with read, persist_ids, is_empty, mount, mount_as_stored, and write_back methods
- [track.rs:CORNER_DEG] pub const CORNER_DEG: f64 = 30.0
- [track.rs:Track] pub struct Track (fields verts, cum, closed, dirs, tangents, corner, curved; methods len, is_empty, segments, in_out, corner_positions, frame, frame_in, map, is_straight)
- [track.rs:normal] pub fn normal(t: Vec2) -> Vec2
- [track.rs:tracks] pub fn tracks(bp: &BezPath, tol: f64) -> Vec<Track>
- [track.rs:Rng] pub struct Rng with new, next_u64, unit, and range methods
- [track.rs:seed_of] pub fn seed_of(bp: &BezPath, salt: &str) -> u64
- [warp.rs:warp_node] pub(crate) fn warp_node(n: &Node, f: &dyn Fn(Point) -> Point, flat_tol: f64, max_du: f64, doc_tol: f64, width_scale: f64, breaks: &[f64]) -> Option<Node>
- [warp.rs:AlongMap] pub(crate) struct AlongMap (with pub fn at(&self, x: f64) -> f64)
- [warp.rs:art] pub(crate) fn art(a: &ArtBrush, bp: &BezPath, weight: f64, stroke: &StrokeLayer) -> Vec<Node>
- [warp.rs:scatter] pub(crate) fn scatter(sc: &Scatter, bp: &BezPath, weight: f64, stroke: &StrokeLayer, name: &str) -> Vec<Node>
- [warp.rs:pattern] pub(crate) fn pattern(pb: &PatternBrush, bp: &BezPath, weight: f64, stroke: &StrokeLayer) -> Vec<Node>

## Invariants
- [lib.rs:unsafe_code] Crate forbids unsafe code via #![forbid(unsafe_code)].
- [lib.rs:Brush::sanitize] Untrusted brush parameters are clamped to finite ranges (Calligraphic::RANGES, Calligraphic::MAX_VARIATION, Scatter::RANGES, Scatter::HUE_JITTER_RANGE, Scatter::SATURATION_JITTER_RANGE, Scatter::BRIGHTNESS_JITTER_RANGE, ArtBrush::WIDTH_RANGE, BetweenGuides [0.0, 1.0], PatternBrush::SCALE_RANGE, PatternBrush::SPACING_RANGE, Bristle::SIZE_RANGE/LENGTH_RANGE/PERCENT_RANGE), non-finite values fall back to defaults, non-pen ArtBrush::width_mode becomes None, invalid PatternBrush tile frames (non-finite or width/height <= 1e-9 via valid_tile_frame) become None, and non-finite HueShift keys become Color::BLACK.
- [lib.rs:Brush::from_json] Applies Brush::sanitize and populates a missing/null HueShift key from art_colors or Color::BLACK.
- [lib.rs:Calligraphic::moved] Wraps angle via vectorcraft_geom::normalize_deg, clamps roundness/size to Calligraphic::RANGES, and falls back to clamped value if non-finite.
- [lib.rs:PenAt::control] Clamps finite pen readings to [0.0, 1.0] and maps non-finite values to 0.5.
- [lib.rs:parse_library] Skips malformed entries and enforces unique brush names via number_repeated_names (keeping the first occurrence and numbering subsequent duplicates "Name 2", "Name 3", ...); unique_name guarantees a name not in lib.
- [lib.rs:Brush::stroke_options_that_differ] Rejects option keys not in BrushKind::stroke_option_keys (and all keys for Bristle) with Err.
- [lib.rs:stroke_pieces] Generated pieces use NodeId(0), carry no brushed strokes, and strip SymbolInstance nodes, Pattern paints, or mask roots that transitively draw a brushed stroke (leave_out_brushed, draws_brushed), using a visited set to terminate on symbol/pattern reference cycles.
- [lib.rs:tolerance] Flattening tolerance (0.02 * scale) is clamped to [0.01, 0.25].
- [lib.rs:reach] Returns 0.0 when no visible painted brushed stroke is present, otherwise 16.0 * w + 8.0 with w >= 1.0; reach_within inspects only the first child (clipping path) of clipped groups/layers and ignores Compound children.
- [calli.rs:MAX_STEPS] Segment subdivision for varying nibs and posed bristle strands is capped at 1024.0 steps per segment with a minimum sampling step of 0.25.
- [calli.rs:Nib::new] Semi-axes are floored at 1e-4, roundness is clamped to [0.01, 1.0], and [calli.rs:Nib::support] floors the denominator at 1e-12.
- [calli.rs:randomized] and [calli.rs:pressured] Clamp roundness to [1.0, 100.0] and size to >= 0.05; [calli.rs:bristle] clamps size >= 0.1, density/thickness/stiffness/opacity to [1.0, 100.0], length to [25.0, 300.0], strand trims to 0.3 * track length, and node opacity to [0.0, 1.0].
- [calli.rs:offset_track] and [calli.rs:posed_bristle_track] Return None when untrimmed track length s1 - s0 < 1e-6.
- [colorize.rs:colorize] Recursively strips brushes (s.brush = None) from all strokes including mask art via [colorize.rs:strip_brushes] so brush output never recurses, and leaves mask art colors and non-solid paints unmodified.
- [colorize.rs:map_paint] Preserves CMYK/Gray color models for tints/shades via [colorize.rs:map_color] and clamps linked-swatch tint factors to [0.0, 1.0].
- [colorize.rs:turned] Returns None for non-finite degrees, neutral colors (Neutral::of), Color::Gray, or zero-saturation colors.
- [colorize.rs:jitter_hues] / [colorize.rs:jitter_saturations] / [colorize.rs:jitter_brightnesses] Mix distinct axis salts (HUE_JITTER_SALT, SATURATION_JITTER_SALT, BRIGHTNESS_JITTER_SALT) into the stroke seed so each jitter axis's RNG stream is independent of copy placement and other axes.
- [stored_art.rs:StoredArt::read] Ignores malformed brush JSON entries and only tracks brushes whose art contains NodeKind::Image or NodeKind::PlacedDocument (including opacity masks).
- [stored_art.rs:StoredArt::persist_ids] Is a no-op when !doc.mounted_art.is_empty().
- [stored_art.rs:StoredArt::write_back] Only writes back brushes whose mounted Arc<Node> pointers changed (skipping Arc::ptr_eq matches), preserves renamed library entries, and runs [stored_art.rs:StoredArt::persist_ids] if the stored brush array length changed.
- [track.rs:Track::new] Deduplicates consecutive vertices closer than 1e-9, requires >= 2 vertices (and > 2 to remain closed), never marks open track endpoints as corners, and constrains curved vertex tangents within TURN_PER_TOL (6.0) * tol / len.
- [track.rs:Track::is_straight] Fails closed (false) on non-finite bounds, empty tracks, closed tracks extending past [0, len], or any touched segment whose direction or end tangents are not aligned within dot > 1.0 - 1e-12.
- [track.rs:tracks] Floors flattening tolerance at 1e-4, returns empty for paths with NaN or control-box extent > 1e9, and caps collected flattened elements at MAX_FLATTENED (4_000_000).
- [track.rs:seed_of] Produces a deterministic FNV-1a hash from the salt and path coordinates quantized to 1/64 pt.
- [warp.rs:warp_node] [warp.rs:prepared] Only Path, Group, Layer, and Compound nodes are preserved (text, images, symbol instances, empty paths, and empty containers return None); live path data is cleared (*live = None), strokes are scaled by width_scale, and linked opacity masks (m.linked) are mapped recursively via [warp.rs:map_mask] (falling back to an empty Group if None).
- [warp.rs:fitted] [warp.rs:fit_into] [warp.rs:warp_path] Cubic curve fitting requires finite tol > 0.0, enforces tolerance [warp.rs:fit_tol] ((doc_tol * FIT_SHARE).max(TRACK_TOL), with FIT_SHARE = 0.25 and TRACK_TOL = 0.05), bounds recursion to FIT_DEPTH = 12, checks FIT_CHECKS = 8 interior points, and aborts to flattened polyline chords via [warp.rs:densified] (flatten tolerance >= 1e-4, subdivisions per segment clamped to 1..=MAX_SUB where MAX_SUB = 4000) if anchor count would exceed the chord count or any point is non-finite.
- [warp.rs:bend] [warp.rs:affine_fit] [warp.rs:affine_node] Affine fast-path transformation (preserving original curves) is taken only when structural straightness holds (AlongMap::is_linear() && t.is_straight(s_lo, s_hi)) and [warp.rs:affine_fit] verifies a 5x5 grid over bounds b within tol (requiring w > 1e-9, h > 1e-9, finite tol > 0.0).
- [warp.rs:Budget] [warp.rs:anchors_of] [warp.rs:MAX_ANCHORS] [warp.rs:MAX_WALK] Emitted anchors per brushed stroke are capped at MAX_ANCHORS = 2_000_000 (pieces are accepted whole and generation stops once anchors >= MAX_ANCHORS); [warp.rs:anchors_of] uses an explicit stack rather than recursion and returns MAX_ANCHORS if more than MAX_WALK = 10_000 nodes are visited.
- [warp.rs:scatter] Per-track copy loop is capped at 20,000 iterations (guard > 20000), clamps size and spacing to >= 1.0 (before / 100.0), and stops on closed tracks once pos >= l - 1e-9 after the first copy.
- [warp.rs:pattern] [warp.rs:auto_corner] [warp.rs:masked] Pattern tile placement skips tracks with len <= 1e-9 and runs with avail <= 1e-6, caps side tiles per run at 20,000, clamps scale >= 1.0 and spacing >= 0.0, places start/end tiles only on open tracks when b - a > w, emits no corner pieces for CornerSource::None or turns with a_dir.dot(bt) < 1e-3, limits corner tile reach to room, and clips AutoSliced corners with MASK_STEPS = 32 samples per box side (returning None if < 3 clipped vertices remain).

## Side Effects
- [defaults.rs:defaults] Lazily initializes a process-wide static OnceLock<Vec<Brush>> on first invocation.
- [stored_art.rs:StoredArt::mount] Mutates doc.mounted_art and increments the document's mounted-art ID counter via doc.number_mounted_art(); [stored_art.rs:StoredArt::write_entries] mutates doc.mounted_art and doc.unknown[DOC_KEY].

## Verification
- Run: `cargo test -p vectorcraft-brush`
