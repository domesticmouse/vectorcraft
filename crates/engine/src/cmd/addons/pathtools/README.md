# crates/engine/src/cmd/addons/pathtools

## Overview
The `crates/engine/src/cmd/addons/pathtools` directory implements the Path Precision Tools command suite for `vectorcraft-engine`. Across its command modules—bounding geometry (`bounding.rs`), smooth circle bridging (`bridge.rs`), live corner editing (`corners.rs`), inscribed circles (`inscribed.rs`), parametric shapes (`shape.rs`), shared-edge operations (`shared_edge.rs`), tangent circles (`tangent_circle.rs`), common tangents (`tangents.rs`), and crossing-based trimming (`trim.rs`)—each command validates geometric, numeric, and selection preconditions, delegates geometric computation or planning to `vectorcraft_pathops`, `vectorcraft_geom`, or `vectorcraft_tools::addons::trim::plan`, and commits document, selection, or tool-option mutations onto `Session`.

## Interface
- [bounding.rs:RECTANGLE] `pub(crate) const RECTANGLE: &str = "addon.pathtools.boundingRectangle"`
- [bounding.rs:CIRCLE] `pub(crate) const CIRCLE: &str = "addon.pathtools.boundingCircle"`
- [bounding.rs:whole_objects] `pub(super) fn whole_objects(s: &Session) -> std::result::Result<(), String>` (enabled predicate combining `has_selection` and `no_symbol_part`)
- [bounding.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.boundingRectangle"`, `"addon.pathtools.boundingCircle"`)
- [bridge.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.bridge"`)
- [bridge.rs:bridge] `pub(super) fn bridge(s: &mut Session, p: &Value) -> Result<Value>` (joins 2+ circles into metaball outlines)
- [corners.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.cornerSet"`, `"addon.pathtools.cornerRemove"`)
- [inscribed.rs:COMMAND] `pub(crate) const COMMAND: &str = "addon.pathtools.inscribedCircle"`
- [inscribed.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.inscribedCircle"`, enabled by `whole_objects`)
- [shape.rs:specs] `pub fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.shape.create"`, `"addon.pathtools.shape.set"`, `"addon.pathtools.shape.convert"`)
- [shared_edge.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.mergeEdge"`, `"addon.pathtools.movePointsTogether"`)
- [shared_edge.rs:SharedPoints] `pub(super) type SharedPoints = Vec<(NodeId, AnchorRef, Vec2)>`
- [shared_edge.rs:shared_points] `pub(super) fn shared_points<'a>(s: &Session, changed: impl IntoIterator<Item = (NodeId, &'a PathData)>) -> Result<SharedPoints>`
- [shared_edge.rs:move_shared] `pub(super) fn move_shared(d: &mut Document, shared: SharedPoints)`
- [tangent_circle.rs:COMMAND] `pub(crate) const COMMAND: &str = "addon.pathtools.tangentCircle"`
- [tangent_circle.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.tangentCircle"`)
- [tangents.rs:COMMON_TANGENTS] `pub const COMMON_TANGENTS: &str = "addon.pathtools.commonTangents"`
- [tangents.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` (registers `"addon.pathtools.commonTangents"`)
- [trim.rs:specs] `pub(super) fn specs() -> Vec<CommandSpec>` — registers `"addon.pathtools.trim"` (`"Trim at Crossings"`) enabled by `has_doc`, accepting `{at, tolerance?}`, `{rect}`, or `{points}` and returning `{ids, removed}`

## Invariants
- [bounding.rs:whole_objects] Selection must be non-empty (`has_selection`) and cannot include parts of symbol instances (`no_symbol_part`).
- [bounding.rs:add] `offset` must be finite and `>= 0.0`; errors if no valid shapes are produced (`"the shape would have no size"` or `"nothing to enclose"`) or if any resulting shape fails `rect_in_range` (`"the shape would reach past the edge of the canvas"`).
- [bounding.rs:shape_around] Bounding circle radius adds `FLATNESS` (`0.01` pt) plus `offset` to the convex-hull `enclosing_circle` radius so curves themselves remain enclosed.
- [bounding.rs:curve_points] Non-finite `CubicBez` points are ignored; curve subdivision is bounded by `MAX_SPLITS` (`10`), `TOTAL_SPLITS` (`1 << 20`), `EARLY_SPLITS` (`7 << 20`), and `MIN_SPLITS` (`3`) shared across `each` groups via `split_share`, and `Gathered::compact` reduces points via convex hull above `COMPACT_AT` (`1 << 16`).
- [bounding.rs:outline_points] Nesting traversal stops at `vectorcraft_doc::MAX_DEPTH`, falling back to `geometric_bounds_with` corners.
- [bridge.rs:bridge] `radius` (`1.0..=1000.0`) and `gap` (`0.0..=1000.0`) are mutually exclusive; `reach` must be in `0.0..=10000.0`; deduplicated node IDs must not exceed `pt::MAX_BRIDGED_CIRCLES` (`2000`), and every input node must be an editable, non-guide, non-clipping circle path with at least 2 circles total.
- [corners.rs:corner_set] `radius` must be in `0.0..=MAX_RADIUS` (`1000000.0`); `Pick::of` enforces finite `minAngle`/`maxAngle` in `0.0..=180.0` with `minAngle <= maxAngle` and tests corner angles using `ANGLE_SLACK` (`1e-6`).
- [corners.rs:named_corners] Enforces path size limits via `check_size`, skips non-editable paths, validates explicit anchor indices are `< lc.base.anchor_count()`, and errors (`NO_CORNER` or `pick.none()`) if no corner anchors match.
- [corners.rs:edit_corners] Skips `Session::edit` when all selected corners already match `radius` within `1e-9` and `kind`.
- [inscribed.rs:inscribed_circle] [inscribed.rs:outline] Explicitly rejects selected layers in `st.selection.objects`, accepts only `NodeKind::Path` or `NodeKind::Compound` with at least one non-empty subpath and no open non-empty subpaths, shares one `pt::MAX_INSCRIBED_WORK` budget across all selected objects, and shrinks the resulting circle radius by `1.0 + CIRCLE_BULGE` (`3e-4`) so the Bezier ellipse stays inside the shape.
- [shape.rs:create] Requires a non-null `center` and valid `ParametricShape` bounds checked by `apply` and `outline`.
- [shape.rs:set] Target node must be editable (`d.is_editable(id)`) and carry valid parametric shape data (`read`), validates post-edit coordinates via `crate::sanity::objects_in_range`, and skips `Session::edit` when `shape == old`.
- [shape.rs:convert] Only converts editable, non-guide, non-clipping closed paths that do not already carry parametric shape data and pass `recognise`; errors if none qualify.
- [shape.rs:shape_node] Replaces `NodeKind::Path::live` with `None` and stores serialized parametric data under `KEY` in `attrs.data`.
- [shared_edge.rs:merge_edge] Requires two distinct (`a != b`), editable, non-guide paths (`merge_path`), finite 2D `at`, `diameter` in `DIAMETER_RANGE` (`0.25..=200.0`), `tolerance` in `0.0..=pt::MAX_COINCIDENCE` (`0.0..=3.0`), and valid `follow` (`"average" | "a" | "b"`).
- [shared_edge.rs:shared_points] Only collects anchors on editable, non-guide paths within `tol` of moved anchors in `changed` when tool `ID` option `"together"` is `Some(true)`, skipping anchors already moved and subpaths whose anchor count changed.
- [tangent_circle.rs:tangent_circle] Rejects duplicate IDs in `ids`, requires 2 or 3 path or compound-path nodes with non-empty outlines, caps total segments at `pt::MAX_TANGENT_CIRCLE_SEGMENTS` (`2000`), requires `radius` in `0.01..=1e6` for 2 shapes and rejects `radius` for 3 shapes, and bounds `circle` index to `0..=pt::MAX_TANGENT_CIRCLES` (`64`) and `<= found.len()`.
- [tangents.rs:outline_of] Accepts only `Path` nodes with a single subpath; single-anchor paths map to `pt::Outline::point`, full live ellipses (`span < 1e-9 || 360.0 - span < 1e-9`) map to exact `pt::Outline::ellipse`, and others must pass `pt::Outline::convex`.
- [tangents.rs:common_tangents] Requires `tangents` in `KINDS`, enforces curved-mode restrictions when `curved` is true, requires exactly 2 ordered paths when `curved` is false, rejects two single-anchor point paths, omits the centerline when `(a.center() - b.center()).hypot() <= 1e-9 * a.size().max(b.size())`, and returns early with `warning` without editing the document when `lines.is_empty()`.
- [trim.rs:pick] Mutually exclusive mode: rejects requests unless exactly one non-null parameter among `at`, `rect`, and `points` is provided; `rect` `[x, y, width, height]` is normalized with `Rect::abs()`.
- [trim.rs:MAX_COORD] All parsed coordinates for `at`, `rect`, and `points` must be finite and have `abs() <= 1e7` (`MAX_COORD`).
- [trim.rs:TOLERANCE] [trim.rs:MAX_TOLERANCE] `tolerance` defaults to `3.0` (`TOLERANCE`) and must satisfy `0.0..=100.0` (`MAX_TOLERANCE`).
- [trim.rs:MAX_POINTS] `points` must be an array with length in `2..=100_000` (`MAX_POINTS`).
- [trim.rs:trim] Queries `crate::cmd::ordinary_isolation(st)` and runs `plan::plan` with `Limits::COMMAND`, returning `Result<Value>` without panicking; when `plan.is_empty()`, returns `{ "ids": [], "removed": 0 }` without invoking `s.edit` (no undo step). Non-empty trims mutate the document in a single `s.edit(LABEL, ...)` step, remove empty `NodeKind::Compound` parent nodes, and preserve selection membership only for pieces originating from previously selected paths.

## Side Effects
- [bounding.rs:add] Mutates `Document` via `Session::edit` by inserting `LiveShape` rectangle/ellipse nodes into `target_parent()` and updating `Selection`.
- [bridge.rs:bridge] Mutates `Document` via `Session::edit`: either clones and inserts new path nodes via `Beside::above` (`keepOriginals = true`) or mutates the topmost circle of each joined group in place (clearing `live`) and removes remaining member nodes via `remove_each` plus emptied non-layer ancestor groups, then updates `Selection`.
- [corners.rs:edit_corners] Mutates `Document` paths/live shapes and clears `sel.segments` / updates `sel.anchors` via `recut` inside `Session::edit` when corners change.
- [inscribed.rs:inscribed_circle] Mutates `Document` via `Session::edit` by inserting `LiveShape::Ellipse` path nodes (`s.new_art_look`) into `target_parent_for_path()` and setting `Selection` to the created node IDs.
- [shape.rs:create] Mutates `Document` via `Session::edit` by inserting a new parametric `Path` node into `target_parent()` and selecting it.
- [shape.rs:set] Mutates the target node's path, clears `live`, updates `attrs.data` under `KEY`, and removes `id` from `sel.anchors` and `sel.segments` via `Session::edit`.
- [shape.rs:convert] Mutates converted nodes via `shape_node` (clearing `live` and storing `KEY` in `attrs.data`) and clears their `sel.anchors` and `sel.segments` via `Session::edit`.
- [shared_edge.rs:merge_edge] Mutates modified paths in `Document` via `edit_whole`.
- [shared_edge.rs:move_points_together] Mutates `Session` tool options (persisted with preferences) by setting `"together"` on tool `sharedEdge` (`ID`) via `Session::set_tool_options`.
- [shared_edge.rs:move_shared] Mutates `Document` anchor positions in place and calls `set_path` (which strips live-shape status).
- [tangent_circle.rs:tangent_circle] Mutates `Document` via `Session::edit` by inserting `LiveShape::Ellipse` path nodes into `target_parent_for_path()` and updating `Selection`.
- [tangents.rs:common_tangents] Delegates to `bridge::bridge` when `curved` is true; otherwise mutates `Document` via `Session::edit` by inserting open polyline path nodes (and optional centerline) above the upper path in its parent and setting `Selection`.
- [trim.rs:trim] For non-empty plans, mutates `Document` in a single `s.edit(LABEL, ...)` transaction to apply piece replacements, remove empty `NodeKind::Compound` parent nodes, and update selection membership for pieces from previously selected paths.

## Verification
- Run: `cargo test -p vectorcraft-engine`
