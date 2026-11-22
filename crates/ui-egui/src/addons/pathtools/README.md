# crates/ui-egui/src/addons/pathtools

## Overview
This directory implements the egui frontend panels, inspector sections, and live-preview modal dialogs for VectorCraft's Path Precision Tools (`addon.pathtools.*`) in `crates/ui-egui`. Each module bridges user-facing egui controls—using shared dialog specifications (`DialogSpec`, `form`), unit-aware numeric widgets, and translation macros—to engine commands (`app.run`, `form::preview`, `form::commit_preview`, `menus::invoke`) and tool options (`tool.setOption`).

Specifically, `bridge.rs`, `dashes.rs`, `set_corners.rs`, and `tangent_circle.rs` define `DialogSpec` forms with initial field builders (`fields`) and canvas preview/commit lifecycles for Smooth Bridge, Divide into Dashes, Set Corners, and Tangent Circle. `corner.rs` and `shared_edge.rs` provide Anchor Inspector subsections (`section`) and menu entry points (`open`) that activate the Corner Tool and Shared Edge Merge Tool and reveal their docked panel, while `shape.rs` implements the standalone Parametric Shape panel (`ID = "parametricShape"`) for editing or converting parametric shapes.

## Interface
- [bridge.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.bridge"
- [bridge.rs:KIND] pub const KIND: &str = "smoothBridge"
- [bridge.rs:fields] pub(crate) fn fields() -> Value
- [bridge.rs:SPEC] pub(crate) const SPEC: DialogSpec
- [corner.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.cornerTool"
- [corner.rs:open] pub fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [corner.rs:section] pub(super) fn section(app: &mut VectorcraftApp, ui: &mut Ui)
- [dashes.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.divideDashes"
- [dashes.rs:KIND] pub const KIND: &str = "divideDashes"
- [dashes.rs:fields] pub(crate) fn fields() -> Value
- [dashes.rs:SPEC] pub(crate) const SPEC: DialogSpec
- [set_corners.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.cornerSet"
- [set_corners.rs:KIND] pub const KIND: &str = "setCorners"
- [set_corners.rs:fields] pub(crate) fn fields(app: &VectorcraftApp) -> Value
- [set_corners.rs:SPEC] pub(crate) const SPEC: DialogSpec
- [shape.rs:ID] pub const ID: &str = "parametricShape"
- [shape.rs:show] pub fn show(app: &mut VectorcraftApp, ui: &mut Ui)
- [shared_edge.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.sharedEdgeTool"
- [shared_edge.rs:open] pub fn open(app: &mut VectorcraftApp) -> Result<Value, String>
- [shared_edge.rs:section] pub(super) fn section(app: &mut VectorcraftApp, ui: &mut Ui)
- [tangent_circle.rs:COMMAND] pub const COMMAND: &str = "addon.pathtools.tangentCircle"
- [tangent_circle.rs:KIND] pub const KIND: &str = "tangentCircle"
- [tangent_circle.rs:fields] pub(crate) fn fields(app: &VectorcraftApp) -> Value
- [tangent_circle.rs:SPEC] pub(crate) const SPEC: DialogSpec

## Invariants
- [bridge.rs:RADII] Radius percentage is bounded to 1.0..=1000.0 (default 100.0); [bridge.rs:GAPS] gap is bounded to 0.0..=1000.0 pt (default 4.0); [bridge.rs:REACHES] reach is bounded to 0.0..=10000.0 pt (default 10.0)
- [bridge.rs:body] Caches "many" (selection.objects.len() > 2, defaulting to true if no doc) on first render before preview alters selection, and disables the Reach field when "many" is false
- [bridge.rs:params] Emits either "gap" (when "constantGap" is true) or "radius" (otherwise), never both
- [corner.rs:open] Selects tool vectorcraft_tools::addons::corner_tool::ID via app.try_select_tool(ID)? before revealing the parent panel super::ID
- [corner.rs:section] Clamps corner radius edits to 0.0..=MAX_RADIUS and disables Apply and Set Corners buttons when selected_corners(app) == 0
- [corner.rs:selected_corners] Counts LiveCorners::corners_of for non-empty partial anchor selections or all LiveCorners::corners for whole-object selections (0 when no document is active)
- [dashes.rs:DASHES] Dash length is bounded to 0.01..=1e6 pt (default 10); [dashes.rs:GAPS] gap length is bounded to 0.0..=1e6 pt (default 0); [dashes.rs:body] disables Remove Gaps when gap <= 0.0
- [set_corners.rs:body] Constrains radius to 0.0..=MAX_RADIUS and minAngle/maxAngle to ANGLES (0.0..=180.0°), maintaining minAngle <= maxAngle by advancing the opposing bound when crossed
- [set_corners.rs:fields] Seeds initial radius and kind from app.session.tool_options_of(ID) (defaulting to RADIUS and "round"), with every="all", minAngle=0.0, maxAngle=180.0, and preview=true
- [shape.rs:show] Targets a document node via addon.pathtools.shape.set only when exactly one selected object yields parametric_shape::read; otherwise edits tool.setOption for tool::ID and enables Convert to Parametric Shape only when selection is non-empty with no parametric shape selected
- [shape.rs:show] Bounds count to MIN_COUNT..=MAX_COUNT, converts kind-specific parameters a/b between [0..1] fractions and percentage ranges (r.min*100.0..=r.max*100.0), and clamps corner radius to 0.0..=MAX_SIZE
- [shape.rs:run] Catches Err from app.run and reports it via app.status without panicking
- [shared_edge.rs:open] Selects tool vectorcraft_tools::addons::shared_edge::ID via app.try_select_tool(ID)? before revealing panel super::ID
- [shared_edge.rs:section] Bounds brush diameter to DIAMETER_RANGE.0..=DIAMETER_RANGE.1 and coincidence tolerance to 0.0..=MAX_COINCIDENCE
- [tangent_circle.rs:RADII] Radius is bounded to 0.01..=1e6 pt (default 36) and [tangent_circle.rs:params] includes "radius" only when __shapes (selection count captured at dialog open) == 2; [tangent_circle.rs:body] disables the Radius input otherwise
- [tangent_circle.rs:body] Caps displayed/selected circle count at MAX_CIRCLES (64); when a fresh parameter set with preview enabled yields None, resets __found to 0 and resets "circle" to 0 ("All") if pick > 0

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
