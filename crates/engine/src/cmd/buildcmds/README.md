# crates/engine/src/cmd/buildcmds

## Overview
`crates/engine/src/cmd/buildcmds` implements the engine's interactive vector construction and image vectorization commands across three modules:
- `live_paint.rs`: Live Paint group creation, merging, releasing, expanding, isolation-mode merging, move coordination (`LivePaintMove`), gap detection/options, bucket face filling, edge stroking, and inspection commands.
- `shape_builder.rs`: Shape Builder region merging/erasing/splitting (`sb_merge`), enclosed region fill-area copying (`sb_copy_region`), and region listing (`sb_regions`).
- `trace.rs`: Image Trace command handlers (`make`, `makeAndExpand`, `setView`, `release`, `expand`), off-thread preparation/execution (`TraceRun`, `Traced`), seam-fill/auto-grouping/by-color node construction, and saved tracing preset management (`save`, `delete`, `export`, `import`).

## Interface
- [live_paint.rs:clear_part_name] pub(crate) fn clear_part_name(d: &Document, parent: Option<NodeId>, n: &mut Node)
- [live_paint.rs:check_part_name] pub(crate) fn check_part_name(d: &Document, ids: &[NodeId], name: &str) -> Result<()>
- [live_paint.rs:lp_make] pub(super) fn lp_make(s: &mut Session, p: &Value) -> Result<Value>
- [live_paint.rs:lp_merge] pub(super) fn lp_merge(s: &mut Session, p: &Value) -> Result<Value>
- [live_paint.rs:isolated_live_paints] pub(crate) fn isolated_live_paints(d: &Document, isolated: NodeId) -> Vec<NodeId>
- [live_paint.rs:merge_drawn_in_isolation] pub(crate) fn merge_drawn_in_isolation(s: &mut Session, g: NodeId) -> Result<bool>
- [live_paint.rs:LivePaintMove] pub(crate) struct LivePaintMove with plan, joins, and finish methods
- [live_paint.rs:lp_release] pub(super) fn lp_release(s: &mut Session, p: &Value) -> Result<Value>
- [live_paint.rs:lp_expand] pub(super) fn lp_expand(s: &mut Session, p: &Value) -> Result<Value>
- [live_paint.rs:live_paint_gaps] pub fn live_paint_gaps(group: &Node) -> Vec<[Point; 2]>
- [live_paint.rs:lp_gap_options] pub(super) fn lp_gap_options(s: &mut Session, p: &Value) -> Result<Value>
- [live_paint.rs:lp_fill] pub(super) fn lp_fill(s: &mut Session, p: &Value) -> Result<Value>
- [live_paint.rs:lp_stroke_edge] pub(super) fn lp_stroke_edge(s: &mut Session, p: &Value) -> Result<Value>
- [live_paint.rs:lp_info] pub(super) fn lp_info(s: &mut Session, p: &Value) -> Result<Value>
- [shape_builder.rs:sb_merge] pub(super) fn sb_merge(s: &mut Session, p: &Value) -> Result<Value>
- [shape_builder.rs:sb_copy_region] pub(super) fn sb_copy_region(s: &mut Session, p: &Value) -> Result<Value>
- [shape_builder.rs:sb_regions] pub(super) fn sb_regions(s: &mut Session, p: &Value) -> Result<Value>
- [trace.rs:is_trace_group] pub(crate) fn is_trace_group(n: &Node) -> bool — returns `true` for non-clip groups named `"Image Trace"` whose first child is a `NodeKind::Image`.
- [trace.rs:is_trace_source] pub(crate) fn is_trace_source(d: &Document, id: NodeId) -> bool — returns `true` when `id` is the first child of a parent passing `is_trace_group`.
- [trace.rs:is_seam_fills] pub(crate) fn is_seam_fills(n: &Node) -> bool — detects Image Trace seam-fill helper groups.
- [trace.rs:TracePreset] Public serde-serializable struct holding a saved Image Trace preset `name` and `params: tr::TraceParams`.
- [trace.rs:TracePresetChange] Public struct recording a preset mutation (`revision`, `name`, `renamed_from`, `deleted`).
- [trace.rs:TracePresetChanges] Crate-internal tracker with `replaced(&mut self)` for preset revision counters and change history.
- [trace.rs:Session::trace_presets_revision] Public method returning the current `u64` revision of saved tracing presets.
- [trace.rs:Session::trace_preset_changes_since] Public method returning an iterator of `&TracePresetChange` after a given `revision`.
- [trace.rs:Session::trace_preset] Public method looking up a saved `TracePreset` case-insensitively by name.
- [trace.rs:Session::trace_preset_taken] Public method checking whether a preset name is taken case-insensitively (excluding an optional index).
- [trace.rs:Session::new_trace_preset_name] Public method generating the first unused `"Tracing Preset N"` name.
- [trace.rs:TRACE_PRESET_FORMAT] Public constant `"vctracepresets"`.
- [trace.rs:TRACE_PRESET_EXTS] Public constant `&[TRACE_PRESET_FORMAT]`.
- [trace.rs:TRACE_PRESET_MAX_BYTES] Public constant `4 << 20` (4 MiB).
- [trace.rs:MAX_TRACE_ANCHORS] Public constant bounding traced anchor count (`8_000_000` on non-`wasm32`, `2_000_000` on `wasm32`).
- [trace.rs:LARGE_TRACE_SIDE] Public constant `1500` pixels threshold for large-image trace warnings.
- [trace.rs:image_trace_target] Public function resolving the target `NodeId` for `imageTrace.make`.
- [trace.rs:Traced] Public struct holding decoded raster dimensions, `tr::TraceResult`, and optional `tr::SeamFills`, with `hand_in(self, s: &mut Session)`.
- [trace.rs:TraceRun] Public struct for off-thread tracing with `prepare`, `command`, `params`, `target`, `image_size`, `current`, `reverted`, `run`, and `#[cfg(test)] pub(crate) fn traces_on_this_thread`.
- [trace.rs:trace_warnings] Crate-internal function generating large-image, Flat Logo downsampling, and `tr::MAX_PIXELS` scaling warnings.
- [trace.rs:keep_warnings] Crate-internal function generating warnings for `keepColors` mismatches or empty outputs.
- [trace.rs:trace_presets_save] Command handler (`pub(super)`) for `imageTrace.presets.save`.
- [trace.rs:trace_presets_delete] Command handler (`pub(super)`) for `imageTrace.presets.delete`.
- [trace.rs:trace_presets_export] Command handler (`pub(super)`) for `imageTrace.presets.export`.
- [trace.rs:trace_presets_import] Command handler (`pub(super)`) for `imageTrace.presets.import`.
- [trace.rs:trace_make] Command handler (`pub(super)`) for `imageTrace.make` and `imageTrace.makeAndExpand`.
- [trace.rs:trace_set_view] Command handler (`pub(super)`) for `imageTrace.setView`.
- [trace.rs:trace_release] Command handler (`pub(super)`) for releasing Image Trace groups back to the source image.
- [trace.rs:trace_expand] Command handler (`pub(super)`) for `imageTrace.expand`.

## Invariants
- [live_paint.rs:check_live_paint_takes] Rejects any root node for which `b::live_paint_takes` is false before mutating the document.
- [live_paint.rs:check_part_name] Rejects renaming a path directly inside a Live Paint group to `FACE_NAME` or `EDGE_NAME` unless it already bears that name.
- [live_paint.rs:merged_gap_options] Uses the bottom-most group's `GapOptions` when its `detect` is true, or enables `detect` with `GapSize::Small` if any merged group has `detect` enabled.
- [live_paint.rs:ON_OLD_EDGE] Matches rebuilt edges to old edges when their midpoint is within `1e-3` points (`ON_OLD_EDGE`) to preserve edge styling.
- [live_paint.rs:LivePaintMove::plan] Refuses moving a Live Paint group's sources group outside the Live Paint group (when not copying) and validates `check_live_paint_takes` on entering nodes.
- [live_paint.rs:LivePaintMove::finish] Keeps the group's own sources group at child index 0 ahead of any moved node named `SOURCES_NAME` and rebuilds changed and enclosing Live Paint groups innermost first.
- [live_paint.rs:lone_live_group] Avoids recording an undo step in `lp_make`, `lp_merge`, `lp_gap_options`, `lp_fill`, `lp_stroke_edge`, and `merge_drawn_in_isolation` when no document change is needed (e.g., all target faces/edges satisfy `bucket_keeps` or options/gaps are unchanged).
- [live_paint.rs:path_param] Enforces that each drag chunk contains `1..=b::LP_FILL_CHUNK_POINTS` finite `[x, y]` canvas points starting at the previous boundary point, disallows points when `scope != LpScope::One`, and rejects continuation without points.
- [live_paint.rs:lp_fill] Enforces finite point parameters and rejects `match` unless `scope` is `"samePaint"`.
- [live_paint.rs:lp_stroke_edge] Enforces `width` in `0.0..=1000.0`, clamps `tolerance` to `0.0..=1000.0`, rejects `match` when `scope` is `"one"`, and restricts `through` to at most 4096 unique edge IDs of the target group with `scope` `"connected"`.
- [shape_builder.rs:sb_merge] Requires finite `[x, y]` points (non-empty unless `marquee` is present), clamps `tolerance` to `0.0..=1000.0`, validates `pickColorFrom` is `"artwork"` or `"swatches"`, and returns an error if `map.shapes` or touched regions/lines/edges are empty.
- [shape_builder.rs:sb_copy_region] Requires a finite `[x, y]` point and `gap` in `0.0..=po::SHAPE_BUILDER_MAX_GAP`, returning an error if no enclosed area is found at `point`.
- [trace.rs:trace_presets_save] Built-in preset names and `"Custom"` (case-insensitive) cannot be saved, deleted, or imported; saved presets are capped at `TRACE_PRESET_MAX_COUNT` (1000).
- [trace.rs:trace_presets_export] Export refuses empty preset lists, more than `TRACE_PRESET_MAX_COUNT` (1000) presets, or serialized JSON exceeding `TRACE_PRESET_MAX_BYTES` (4 MiB).
- [trace.rs:trace_presets_import] Import rejects files exceeding `TRACE_PRESET_MAX_BYTES` (4 MiB), non-matching format (`"vctracepresets"`), unsupported versions outside `1..=TRACE_PRESET_VERSION` (1), duplicate names, or counts exceeding `TRACE_PRESET_MAX_COUNT`, validating all entries before mutating session preferences.
- [trace.rs:trace_params] Requires at least one of `fills` or `strokes` to be true, `strokeWidth` to be finite and `> 0.0`, and `colorGroup` to be used only with `mode: "color"`, `palette: "documentLibrary"`, and `library: "document"`.
- [trace.rs:split_param] Rejects `split` values outside `0.0..=1.0` or non-numeric types.
- [trace.rs:MAX_TRACE_ANCHORS] Trace generation and `seams_within` bound total anchors (including `SEAM_CLIP_ANCHORS` = 8 and seam outlines) to `MAX_TRACE_ANCHORS` (8M native, 2M `wasm32`); `trace_now` and `outline_seams` cancel with `EngineError::Cancelled` if `steps(0, 0)` returns `false`.
- [trace.rs:TraceInputs] A handed-in `Traced` result is reused by `trace_make` only if `doc` UID, `reverts` count, `target`, `image`, `params`, `swatches`, and image `bytes` all match identically.
- [trace.rs:prepare] Refuses distorted images (`is_distorted_image()`) and refuses `byColor` expansion when `autoGrouping` is enabled or a live Pathfinder effect (`LIVE_PATHFINDER_BY_COLOR`) is present.
- [trace.rs:color_groups] `byColor` expansion refuses Auto Grouping sub-groups and non-bottom `Seam Fills` groups, and only merges a path into its paint's latest group when no bounding box in a later group intersects its `1.0`-inflated bounds.

## Side Effects
- [trace.rs:trace_presets_export] Writes serialized preset JSON bytes to disk via `crate::cmd::fileio::write_file` when `path` is specified.
- [trace.rs:trace_preset_file] Reads up to `TRACE_PRESET_MAX_BYTES + 1` bytes from disk via `crate::cmd::fileio::read_file_head` when `path` is specified.
- [trace.rs:trace_presets_save] Mutates `Session.prefs.trace_presets` and appends revisioned `TracePresetChange` entries to `Session.trace_preset_changes` (same for `trace_presets_delete` and `trace_presets_import`).
- [trace.rs:trace_make] Mutates the active `Document` and `Selection` via `Session::edit`, records `"savedPreset"` in the session journal via `Session::note_journal`, and takes `Session.trace_hand_off`.
- [trace.rs:trace_set_view] Mutates the active `Document` (and `Selection` for `trace_release` and `trace_expand`) via `Session::edit`.
- [trace.rs:BOX_TESTS] Under `#[cfg(test)]`, `BOX_TESTS`, `CANDIDATE_VISITS`, and `TRACES_ON_THIS_THREAD` mutate thread-local `Cell<usize>` counters.

## Verification
- Run: `cargo test -p vectorcraft-engine`
