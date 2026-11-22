# crates/engine/src/cmd/addons/cutting

## Overview
This directory implements the four engine commands of the built-in Cutting Tools add-on (`addon.cutting.*`), exposing each command's metadata and execution handler via a `specs() -> Vec<CommandSpec>` function for registration in the engine command registry. Each module validates JSON parameters against explicit geometric and complexity bounds, computes cutting geometry or layout in memory, and applies document changes as a single undoable `Session::edit` transaction.

Architecturally, `banner.rs` generates stroked hem lines and circular cross-marked grommets on selected art or artboards; `nest.rs` performs bottom-left skyline bounding-box packing onto an artboard sheet or infinite roll (with optional 90-degree rotation via a cloned document for bounds measurement and pixel-grid snapping preservation); `stencil.rs` extracts visible leaf outlines and delegates island-bridging geometry to `vectorcraft_pathops::addons::stencil`, optionally archiving originals into a hidden layer; and `weed.rs` builds a weed box and scanline-clipped weeding lines around cut outlines extracted via its `geometry` submodule (`weed/geometry.rs`) while placing marks outside enclosing clip containers.

## Interface
- [banner.rs:BANNER] pub const BANNER: &str = "addon.cutting.banner"
- [banner.rs:specs] pub fn specs() -> Vec<CommandSpec>
- [nest.rs:NEST] pub const NEST: &str = "addon.cutting.nest"
- [nest.rs:specs] pub fn specs() -> Vec<CommandSpec>
- [stencil.rs:BRIDGES] pub const BRIDGES: &str = "addon.cutting.bridges"
- [stencil.rs:DIRECTIONS] pub const DIRECTIONS: [&str; 3] = ["vertical", "horizontal", "shortest"]
- [stencil.rs:DEFAULT_WIDTH] pub const DEFAULT_WIDTH: f64 = 2.0
- [stencil.rs:specs] pub fn specs() -> Vec<CommandSpec>
- [weed.rs:WEED] pub const WEED: &str = "addon.cutting.weed"
- [weed.rs:DIRECTIONS] pub const DIRECTIONS: [&str; 3] = ["horizontal", "vertical", "both"]
- [weed.rs:outside_clips] pub(super) fn outside_clips(d: &Document, parent: Option<NodeId>) -> Option<NodeId>
- [weed.rs:specs] pub fn specs() -> Vec<CommandSpec>

### Subdirectories
- [weed](./weed/README.md) — Provides polygonal region extraction from document nodes and scanline-based weeding line generation around cut areas and outline gaps with explicit complexity budgets.

## Invariants
- [banner.rs:distance] Bounds hem and grommetInset to 0.0..=MAX_DISTANCE (100_000.0) pt when provided, returning Err otherwise.
- [banner.rs:size] Bounds diameter and weight to 0.01..=1000.0 pt when provided, returning Err otherwise.
- [banner.rs:banner] Bounds spacing to (0.0, MAX_DISTANCE] (100_000.0), requires at least one side enabled and either hem > 0.0 or grommets enabled, requires finite positive banner width/height, checks fits() so hems and grommet insets stay inside each banner without opposite-side overlap, and caps total grommets across all banners at MAX_GROMMETS (100_000).
- [banner.rs:grommet_centers] Deduplicates shared corner grommets within SAME (1e-6) and returns None if gaps is non-finite or exceeds limit, or if total centers exceed limit.
- [nest.rs:length] Bounds width/height to 0.0..=MAX_SIZE (1_000_000.0) pt and margin/spacing to 0.0..=MAX_GAP (100_000.0) pt when provided.
- [nest.rs:nest] Caps selected objects to nest at MAX_SHAPES (10_000), requires positive remaining sheet dimensions (room_w > 0.0, room_h > 0.0), skips objects without finite bounds (listed in skipped), returns Err if no nestable items exist or none fit on the sheet, and skips s.edit when all moves are identity within EPS (1e-9).
- [nest.rs:nest] Keeps paths inside pixel-aligned compound paths unrotated (via in_aligned_compound), adds 1.0 pt slack and ceiling-rounds shifts to whole points for pixel-snapping objects (snaps), and calls keep_compound_aligned after each transform step.
- [nest.rs:pack] Orders boxes deterministically via lead() using total_cmp (longest side or height descending, then secondary side) and places each at the lowest-y, leftmost Skyline::find slot (within EPS = 1e-9).
- [stencil.rs:bridges] Validates width within vectorcraft_pathops::addons::stencil::BRIDGE_WIDTH_RANGE and count as a whole number in 1..=MAX_BRIDGES_PER_ISLAND, mapping PathOpsError::TooComplex to an explicit error.
- [stencil.rs:shown_leaves] Excludes invisible nodes (!n.visible) and children of hidden groups/layers from stencil outline extraction.
- [stencil.rs:bridges] Returns Ok with a warning and performs no document edit when bridged.islands == 0 or bridged.bridges == 0; sets a warning when bridged.unbridged > 0.
- [stencil.rs:hide_originals] Picks a non-colliding layer name starting at ORIGINAL_LAYER ("Stencil Original", then numbered suffixes), moves nodes in order, and sets visible = false on the new layer.
- [weed.rs:distance] Bounds margin and gap to 0.0..=MAX_DISTANCE (100_000.0) pt when provided.
- [weed.rs:lines_across] Caps spacing-derived weeding line count per axis at MAX_COUNT (1000).
- [weed.rs:weed] Validates count as a whole number in 0..=MAX_COUNT (1000), spacing in (0.0, MAX_DISTANCE], rejects providing both count and spacing, validates weight in 0.01..=1000.0, requires non-empty outlines and finite frame dimensions, rejects pieces.is_empty() && !with_box, and caps total generated line pieces at MAX_PIECES (100_000).
- [weed.rs:outside_clips] Resolves target parent above the outermost editable clipping Group or Layer so marks are not clipped.

## Side Effects
- [banner.rs:banner] Mutates the Session document and selection inside s.edit("Banner Hems and Grommets", ...) by inserting "Banner Marks" groups into the resolved parent container.
- [nest.rs:nest] Clones the Document in memory when rotate is enabled to measure transformed bounds, and mutates the Session document inside s.edit("Nest Shapes", ...) via transform_node and keep_compound_aligned when at least one object moves beyond EPS.
- [stencil.rs:bridges] Mutates the Session document and selection inside s.edit("Stencil Bridges", ...) by wrapping selected roots into the bridged path node and optionally creating a hidden "Stencil Original" layer via hide_originals.
- [weed.rs:weed] Calls d.with_placed_art() to resolve placed-file art for outline reading and mutates the Session document and selection inside s.edit("Weed Box and Lines", ...) by inserting a "Weeding" group outside enclosing clip containers.

## Verification
- Run: `cargo test -p vectorcraft-engine`
