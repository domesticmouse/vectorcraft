# crates/engine/src/cmd/distortcmds

## Overview
The `crates/engine/src/cmd/distortcmds` directory contains `perspective.rs`, which implements the engine's perspective grid, plane, and perspective-object editing commands on top of `Session`, `Document`, and `PerspectiveGrid`. It handles defining and toggling the perspective grid, switching and moving planes, matching planes to attached objects, attaching and releasing nodes, and executing perspective-aware moves, affine/depth transforms, nudges, shape drawing, and Transform Again replay.

Architecturally, the module isolates perspective command logic from UI tool state while coordinating with `Session` undo/interaction lifetimes: view-only changes mutate the document and active interaction silently without undo entries, no-op commands detect unchanged grids or sub-epsilon moves to avoid polluting undo history, `perspective_rewrite`/`perspective_click` intercept `shape.*` commands when a grid plane is active, and `edit_text`/`finish_edit_text` temporarily flatten perspective text in isolation mode and restore projection across all history states on exit.

## Interface
- [perspective.rs:grid_of] pub(crate) fn grid_of(d: &Document) -> PerspectiveGrid
- [perspective.rs:store_grid] pub(crate) fn store_grid(d: &mut Document, g: &PerspectiveGrid)
- [perspective.rs:grid_kept] pub(crate) fn grid_kept(d: &Document, g: &PerspectiveGrid) -> bool
- [perspective.rs:silent] pub(crate) fn silent(s: &mut Session, f: impl FnOnce(&mut PerspectiveGrid)) -> Result<PerspectiveGrid>
- [perspective.rs:grid_set] pub(super) fn grid_set(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:grid_show] pub(super) fn grid_show(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:plane_set] pub(super) fn plane_set(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:roots] pub(super) fn roots(s: &Session, p: &Value) -> Result<Vec<NodeId>>
- [perspective.rs:attach] pub(super) fn attach(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:release] pub(super) fn release(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:persp_move] pub(super) fn persp_move(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:persp_transform] pub(super) fn persp_transform(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:transform_again] pub(crate) fn transform_again(s: &mut Session, again: &Value) -> Result<Value>
- [perspective.rs:plane_move] pub(super) fn plane_move(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:plane_match] pub(super) fn plane_match(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:persp_nudge] pub(super) fn persp_nudge(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:persp_draw] pub(super) fn persp_draw(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:perspective_rewrite] pub(crate) fn perspective_rewrite(s: &Session, cmd: &str, params: &Value) -> Option<(String, Value)>
- [perspective.rs:perspective_click] pub fn perspective_click(s: &Session, cmd: &str, params: &Value, at: Point) -> Option<(String, Value)>
- [perspective.rs:edit_text] pub(super) fn edit_text(s: &mut Session, p: &Value) -> Result<Value>
- [perspective.rs:finish_edit_text] pub(crate) fn finish_edit_text(st: &mut crate::DocState, id: NodeId)

## Invariants
- [perspective.rs:warp_checked] Rejects projections via Err if any collected point maps to None under Homography::apply or if project_node returns false (horizon crossing / non-finite projection).
- [perspective.rs:persp_transform] Requires finite matrix coefficients, |determinant| >= 1e-12, finite depth dz, and resulting depth.abs() <= persp::MAX_DEPTH.
- [perspective.rs:persp_move] Requires finite from/to coordinates; treats non-copy moves with plane-axis or depth deltas <= 1e-9 as no-ops that leave the document and undo history unchanged via unmoved.
- [perspective.rs:persp_nudge] Requires finite, non-zero (dx, dy) and clamps each axis to [-1.0, 1.0] before scaling by keyboard_increment (10x when big is true).
- [perspective.rs:grid_set] Preserves document and undo history as a no-op when grid_kept holds; with reproject enabled, rejects grid edits if any attached root lacks a valid checked_then_after homography.
- [perspective.rs:grid_show] Clears g.inferred to None whenever visibility becomes false; updates via silent without creating an undo entry.
- [perspective.rs:plane_set] Clears g.inferred when the active plane is set to Plane::None or g.validate() fails.
- [perspective.rs:persp_draw] Requires command to start with "shape."; when outside an interaction, collapses shape creation and attachment into a single undo entry labeled "Draw in Perspective" and recosts the entry.
- [perspective.rs:perspective_rewrite] Rewrites only the 10 listed shape.* commands to perspective.draw, and only when PerspectiveGrid::current has visible == true and plane != Plane::None.
- [perspective.rs:finish_edit_text] Clears perspective editing flags across the live document (via change_unsaved), all undo/redo history entries (preserving saved_doc identity and dropping lookup caches), and any active interaction doc without adding an undo step.

## Side Effects
- [perspective.rs:silent], [perspective.rs:grid_show], & [perspective.rs:plane_set] Mutate `st.doc`, `st.interaction`, and `st.revision` in place without creating an undo entry.
- [perspective.rs:grid_set], [perspective.rs:attach], [perspective.rs:release], [perspective.rs:persp_move], [perspective.rs:persp_transform], [perspective.rs:plane_move], [perspective.rs:plane_match], & [perspective.rs:persp_draw] Execute `Session::edit` transactions updating document geometry, perspective attachments, `Document.unknown["perspectiveGrid"]`, and selection; `attach`, `persp_edit`, and `persp_draw` also notify `crate::cmd::perspgrid::plane_positioning_used`, and `persp_move`/`persp_transform` update `last_perspective`/`perspective_again` via `record_again`.
- [perspective.rs:edit_text] & [perspective.rs:finish_edit_text] Mutate `st.isolation`, `st.selection`, `st.revision`, `st.history.rewrites`, undo/redo snapshots, `st.saved_doc`, and `st.interaction`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
