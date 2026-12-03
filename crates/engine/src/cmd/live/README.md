# crates/engine/src/cmd/live

## Overview
`crates/engine/src/cmd/live` provides the command registry (`commands.rs`), shared selection/wrapping/parameter-validation helpers (`common.rs`), live blend and blend-spine editing handlers (`blend.rs`), live envelope distortion handlers (`envelope.rs`), and gradient mesh creation and grid-editing handlers (`mesh.rs`). All operations validate inputs up front, mutate only in-memory `Session`, `Document`, `Selection`, and `s.prefs.blend_options` state via `Session::edit` (skipping undo entries on no-op edits), and have no external I/O, process, network, or global state side effects.

## Interface
- [commands.rs:specs] pub fn specs() -> Vec<CommandSpec> registering object.blend.*, object.envelope.*, and object.mesh.* commands
- [blend.rs:expand_blends] pub(crate) fn expand_blends(d: &mut Document, roots: &[NodeId]) -> Result<usize>
- [blend.rs:blend_make] pub(super) fn blend_make(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:blend_release] pub(super) fn blend_release(s: &mut Session, _: &Value) -> Result<Value>
- [blend.rs:blend_options] pub(super) fn blend_options(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:blend_set_easing] pub(super) fn blend_set_easing(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:blend_info] pub(super) fn blend_info(s: &mut Session, _: &Value) -> Result<Value>
- [blend.rs:blend_create_spine] pub(super) fn blend_create_spine(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:blend_expand] pub(super) fn blend_expand(s: &mut Session, _: &Value) -> Result<Value>
- [blend.rs:blend_replace_spine] pub(super) fn blend_replace_spine(s: &mut Session, _: &Value) -> Result<Value>
- [blend.rs:blend_reverse_spine] pub(super) fn blend_reverse_spine(s: &mut Session, _: &Value) -> Result<Value>
- [blend.rs:blend_reverse_stack] pub(super) fn blend_reverse_stack(s: &mut Session, _: &Value) -> Result<Value>
- [blend.rs:any_without_spine] pub(super) fn any_without_spine(s: &Session) -> bool
- [blend.rs:spine_move_anchor] pub(super) fn spine_move_anchor(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:spine_convert_anchor] pub(super) fn spine_convert_anchor(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:spine_reshape_segment] pub(super) fn spine_reshape_segment(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:spine_add_anchor] pub(super) fn spine_add_anchor(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:spine_remove_anchor] pub(super) fn spine_remove_anchor(s: &mut Session, p: &Value) -> Result<Value>
- [blend.rs:Session::has_selected_blend] pub fn has_selected_blend(&self) -> bool
- [blend.rs:Session::selected_blend_ids] pub fn selected_blend_ids(&self) -> Vec<NodeId>
- [common.rs:DEFAULT_STEPS] pub(super) const DEFAULT_STEPS: u32 = 5
- [common.rs:DEFAULT_DISTANCE] pub(super) const DEFAULT_DISTANCE: f64 = 10.0
- [common.rs:fix_ids] pub(in super::super) fn fix_ids(d: &mut Document, n: &mut Node)
- [common.rs:ids_json] pub(super) fn ids_json(ids: &[NodeId]) -> Value
- [common.rs:roots_param] pub(super) fn roots_param(s: &Session, p: &Value) -> Result<Vec<NodeId>>
- [common.rs:selected_of] pub(super) fn selected_of(s: &Session, pred: fn(&Node) -> bool) -> Vec<NodeId>
- [common.rs:any_selected_of] pub(super) fn any_selected_of(s: &Session, pred: fn(&Node) -> bool, test: impl Fn(&Node) -> bool) -> bool
- [common.rs:is_blend] pub(super) fn is_blend(n: &Node) -> bool
- [common.rs:is_envelope] pub(super) fn is_envelope(n: &Node) -> bool
- [common.rs:is_mesh] pub(super) fn is_mesh(n: &Node) -> bool
- [common.rs:has_blend] pub(super) fn has_blend(s: &Session) -> std::result::Result<(), String>
- [common.rs:has_envelope] pub(super) fn has_envelope(s: &Session) -> std::result::Result<(), String>
- [common.rs:has_mesh] pub(super) fn has_mesh(s: &Session) -> std::result::Result<(), String>
- [common.rs:wrap] pub(super) fn wrap(d: &mut Document, sel: &mut Selection, roots: &[NodeId], make: impl FnOnce(NodeId, Vec<Arc<Node>>) -> Node) -> Result<NodeId>
- [common.rs:replace_with] pub(super) fn replace_with(d: &mut Document, id: NodeId, nodes: Vec<Node>) -> Result<Vec<NodeId>>
- [common.rs:spacing_param] pub(super) fn spacing_param(p: &Value, cmd: &str, current: BlendSpacing) -> Result<BlendSpacing>
- [common.rs:orientation_param] pub(super) fn orientation_param(p: &Value, cmd: &str, current: BlendOrientation) -> Result<BlendOrientation>
- [common.rs:ease_param] pub(super) fn ease_param(p: &Value, cmd: &str, current: BlendEase) -> Result<BlendEase>
- [common.rs:percent_param] pub(super) fn percent_param(p: &Value, cmd: &str, key: &str, current: f64, min: f64) -> Result<f64>
- [common.rs:starts_param] pub(super) fn starts_param(p: &Value, roots: &[NodeId]) -> Result<Vec<(NodeId, u32)>>
- [envelope.rs:rows_cols] Parses and validates `rows` and `cols`/`columns` as whole numbers in 1..=50 (defaulting to `default`).
- [envelope.rs:env_make_warp] Command handler (`object.envelope.makeWithWarp`) wrapping selected nodes in a warp envelope.
- [envelope.rs:env_make_mesh] Command handler (`object.envelope.makeWithMesh`) wrapping selected nodes in a grid mesh envelope.
- [envelope.rs:outline_of] Extracts `PathData` from a `NodeKind::Path` or `NodeKind::Compound` node.
- [envelope.rs:env_make_top] Command handler (`object.envelope.makeWithTopObject`) wrapping content in a `TopObject` envelope using the last selected path node.
- [envelope.rs:env_reset_warp] Command handler (`object.envelope.resetWithWarp`) resetting selected envelopes to a warp kind.
- [envelope.rs:env_reset_mesh] Command handler (`object.envelope.resetWithMesh`) resetting selected envelopes to a mesh kind.
- [envelope.rs:env_info] Command handler returning metadata and options for the selected envelope or session envelope defaults.
- [envelope.rs:env_release] Command handler releasing selected envelopes into their content nodes (preserving transparency) and shape meshes/paths.
- [envelope.rs:env_options] Command handler (`object.envelope.options`) updating options/fidelity/warp parameters on selected envelopes or session defaults.
- [envelope.rs:expand_envelopes_under] `pub(in super::super) fn expand_envelopes_under(d: &mut Document, root: NodeId) -> Result<usize>` (`crate::cmd`-visible helper, re-exported in `live.rs` as `pub(super)`) expanding all envelopes within a document subtree and returning the expanded count.
- [envelope.rs:env_expand] Command handler expanding selected envelopes in place.
- [envelope.rs:env_edit_contents] Command handler (`object.envelope.editContents`) toggling envelope content editing and updating selection.
- [envelope.rs:env_set_mesh_point] Command handler (`object.envelope.setMeshPoint`) moving a point or handle on a mesh or warp envelope.
- [mesh.rs:mesh_create] Command handler (`object.mesh.create`) converting selected paths, compound paths, or embedded images into `GradientMesh` nodes.
- [mesh.rs:envelope_edit_grid] Extracts or constructs the editable `GradientMesh` for a mesh or warp envelope node.
- [mesh.rs:mesh_envelope] Converts a `GradientMesh` into `EnvelopeKind::Mesh` preserving points and handles.
- [mesh.rs:warp_point_stays] Checks whether moving a warp envelope point or handle to `q` leaves it at its current position.
- [mesh.rs:handle_param] Parses an optional `handle` parameter in 0..=3.
- [mesh.rs:index_param] Parses a required non-negative whole-number index parameter.
- [mesh.rs:whole] Validates that an `f64` parameter has zero fractional part (`x.fract() == 0.0`).
- [mesh.rs:mesh_set_color] Command handler (`object.mesh.setPointColor`) setting color and/or opacity on gradient mesh points.
- [mesh.rs:mesh_move_point] Command handler (`object.mesh.movePoint`) moving a single point or handle on a gradient mesh or envelope grid.
- [mesh.rs:mesh_move_points] Command handler (`object.mesh.movePoints`) translating multiple points on gradient meshes or envelope grids.
- [mesh.rs:mesh_add_line] Command handler (`object.mesh.addLine`) inserting mesh lines at a point on a gradient mesh or envelope grid.
- [mesh.rs:mesh_delete_point] Command handler (`object.mesh.deletePoint`) removing interior mesh lines at a given point index.
- [mesh.rs:mesh_expand] Command handler expanding selected `NodeKind::Mesh` nodes into groups.

## Invariants
- [blend.rs:blend_make] Requires roots.len() >= 2, rejects easingType/ramp when no_spine is true, and creates new blends with Knockout::On
- [blend.rs:finite_point] Requires x and y to be finite and satisfy abs() < 1e9
- [blend.rs:MAX_SPINE_POINTS] Bounds `with` point index lists to at most 10_000 elements in spine_points_param
- [blend.rs:spine_move_anchor] Rejects incompatible handle/point combinations (`with` with `handle`, `symmetric && independent`, `link && symmetric`, `link && independent`, or `symmetric`/`link` without `handle`) and skips recording an undo step via s.edit when `link` produces no anchor change
- [blend.rs:spine_reshape_segment] Clamps `t` to 0.05..=0.95 and requires `t`, `dx`, and `dy` to be finite with `dv.hypot() < 1e9`
- [blend.rs:spine_add_anchor] Clamps segment split parameter `t` to 1e-3..=(1.0 - 1e-3) and shifts key_anchors >= inserted index by +1
- [blend.rs:spine_remove_anchor] Refuses to delete an anchor holding a key object, or when <= 2 anchors remain, or when all remaining anchors lie within distance < 0.01 of the first remaining anchor
- [blend.rs:blend_options] Validates all parameters before mutating, rejects non-editable target blends (`!doc.is_editable(id)`), rejects easing on blends without spines or when no blend is targeted, and skips s.edit when no target BlendSpec changes
- [blend.rs:blend_set_easing] Requires `doc.is_editable(id)` and a spined blend with finite spine length > 0.0 when `easingType` or `ramp` is supplied; skips s.edit if easing and color_shift are unchanged
- [blend.rs:blend_reverse_spine] Returns an error via any_without_spine if any selected blend has `no_spine`
- [common.rs:roots_param] Verifies every explicit NodeId exists (EngineError::NoNode), excludes layer nodes, orders in paint order, and drops IDs nested inside other given IDs
- [common.rs:selected_of] Returns empty (and any_selected_of returns false) when `selection.symbol_part.is_some()`
- [common.rs:has_blend] [common.rs:has_envelope] [common.rs:has_mesh] Require an active selection, no symbol part selected, and at least one matching node in selection ancestry
- [common.rs:wrap] Fails with EngineError::Other if `roots` is empty
- [common.rs:fix_ids] Assigns fresh allocated IDs to any `NodeId(0)` node in the subtree while preserving existing non-zero IDs
- [common.rs:spacing_param] Rejects `value` without `spacing`, requires `BlendSpacing::Steps(n)` in 1..=1000, and requires `BlendSpacing::Distance(d)` to be finite and > 0.0
- [common.rs:percent_param] Enforces finite percentage values within `min..=100.0` (used for 0..=100 ramp and -100..=100 colorShift)
- [envelope.rs:warp_kind] Clamps `bend`, `h`/`horizontalDistortion`, and `v`/`verticalDistortion` to [-100.0, 100.0] and validates `style` via `live::WarpStyle::from_id`, `version` via `live::warp_version`, and `orientation` against `horizontal` or `vertical`.
- [envelope.rs:rows_cols] Enforces `rows` and `cols`/`columns` are whole numbers within 1.0..=50.0.
- [envelope.rs:env_make_warp] Returns `EngineError::Other("nothing selected")` when `roots` is empty.
- [envelope.rs:env_make_top] Requires at least two root nodes and that the last root yields a bounded `outline_of` path (`bounds().is_some()`).
- [envelope.rs:env_options] Validates `fidelity` in 0.0..=100.0, validates `preserveShape` via `PreserveShape::parse` in `[envelope.rs:options_param]`, and validates warp keys up front via `warp_kind` regardless of selection.
- [envelope.rs:carry_transparency] Preserves envelope transparency and opacity mask either directly on a single default-transparency child or on a newly allocated wrapper group.
- [envelope.rs:expand_envelope] Assigns fresh node IDs (`fix_ids` and `vectorcraft_render::effects::fresh_ids`) and adopts outlined-type emoji pixels (`d.adopt_pixels`) into the document.
- [envelope.rs:env_edit_contents] Preserves `options.bounds_margin` across `Edit Contents` unless stroke margins changed between entering and exiting editing.
- [envelope.rs:env_set_mesh_point] Skips editing if `[mesh.rs:warp_point_stays]` is true; otherwise converts a `Warp` envelope to `EnvelopeKind::Mesh` on first point edit and initializes smooth handles via `live::smooth_handles` on first handle edit.
- [mesh.rs:mesh_create] Clamps `highlight` to [0.0, 100.0] and `tolerance` to >= 0.0; forces `(1, 1)` grid when `at` is provided; skips distorted images with reasons in `skipped` and errors if `out.is_empty()`.
- [mesh.rs:image_mesh] Rejects linked images (`im.link.is_some()`), zero dimensions, non-finite transforms, unreadable pixel buffers, and transformed corners with coordinates `abs() >= 1e15`.
- [mesh.rs:MAX_POINTS] `[mesh.rs:point_items]` caps both per-item arrays and the merged total point count at `MAX_POINTS` (`1 << 20`), deduplicating and sorting indices per node via `BTreeMap<NodeId, BTreeSet<usize>>`.
- [mesh.rs:with_points] Pre-validates all target grids and point indices before editing and skips recording an undo step if no point changes.
- [mesh.rs:handle_param] `[mesh.rs:index_of]` and `[mesh.rs:whole]` require `handle` in 0..=3 and point indices to be whole numbers >= 0.
- [mesh.rs:edit_node] Converts a `Warp` envelope to `EnvelopeKind::Mesh` only when the edited grid differs from the starting grid.
- [mesh.rs:mesh_set_color] Requires at least one of `color` or `opacity`, clamps `opacity` to [0.0, 1.0], and disallows envelope grids (`envelopes: false`).
- [mesh.rs:mesh_add_line] Rejects execution with `EngineError::Busy` if `s.script_running()`, requires `tolerance >= 0.0`, omits undo step creation if the mesh (or mesh shape for envelopes) does not change, and recomputes on the live node if `n.kind` changed before `s.edit`.
- [mesh.rs:mesh_delete_point] Fails unless `m.remove_point_lines(index)` returns true (interior mesh lines only).

## Side Effects
- [blend.rs:blend_options] & [blend.rs:blend_create_spine] Mutate `Session::prefs.blend_options` (when no blend is targeted or when toggling `create_spine`), or execute `Session::edit("Blend Options", ...)` on `Document` blends.
- [blend.rs:blend_make], [blend.rs:blend_release], [blend.rs:spine_move_anchor], [blend.rs:spine_convert_anchor], [blend.rs:spine_reshape_segment], [blend.rs:spine_add_anchor], [blend.rs:spine_remove_anchor], [blend.rs:blend_set_easing], [blend.rs:blend_expand], [blend.rs:blend_replace_spine], [blend.rs:blend_reverse_spine], & [blend.rs:blend_reverse_stack] Mutate `Document` nodes/allocations and `Selection` via `Session::edit` (skipping `s.edit` on unchanged link/easing edits); `[blend.rs:expand_blends]` mutates `Document` in place.
- [envelope.rs:env_options] Mutates `Session::envelope_defaults` when no envelopes are selected, or mutates selected envelopes via `Session::edit`.
- [envelope.rs:env_make_warp], [envelope.rs:env_make_mesh], [envelope.rs:env_make_top], [envelope.rs:env_reset_warp], [envelope.rs:env_reset_mesh], [envelope.rs:env_release], [envelope.rs:env_expand], [envelope.rs:env_edit_contents], & [envelope.rs:env_set_mesh_point] Mutate `Document` envelope nodes, `Selection`, and `d.adopt_pixels` via `Session::edit` (`[envelope.rs:expand_envelopes_under]` mutates `Document` in place).
- [mesh.rs:mesh_create], [mesh.rs:mesh_set_color], [mesh.rs:mesh_move_point], [mesh.rs:mesh_move_points], [mesh.rs:mesh_add_line], [mesh.rs:mesh_delete_point], & [mesh.rs:mesh_expand] Mutate `Document` mesh/envelope nodes and `Selection` via `Session::edit` (no disk, network, or global state side effects).

## Verification
- Run: `cargo test -p vectorcraft-engine`
