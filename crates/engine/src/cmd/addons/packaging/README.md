# crates/engine/src/cmd/addons/packaging

## Overview
This directory implements the engine command layer for packaging fold-line authoring, per-line fold angles, validation, and 3D fold preview in `vectorcraft_engine`, connecting document appearance/swatch state in `vectorcraft_doc` and `vectorcraft_color` with the blank-detection and 3D folding algorithms in `vectorcraft_three_d::fold`.

`roles.rs` manages the mapping between the four fold roles (`Cut`, `Crease`, `PartialCut`, `Perforation`) and document swatches stored under `Document::unknown["packagingRoles"]`, provides hooks for swatch edits and merges, and exposes `addon.packaging.setRole`, `addon.packaging.roles`, and `addon.packaging.setRoleSwatch`. `angle.rs` stores and inspects per-node fold angle overrides under `"vc-fold-angle"` (`addon.packaging.setFoldAngle`, `selection_fold_angles`, `selection_fold_lines`). `check.rs` gathers visible role-tagged paths within the requested scope (`ids`, `selection`, or `document`), runs `vectorcraft_three_d::fold::blanks` with tolerance and segment-limit guards, and reports geometry and non-printing-layer issues via `addon.packaging.check`. `fold.rs` builds on `check.rs` to power `addon.packaging.fold` and exports `fold_source` and `print_hidden` for the Fold Preview UI.

## Interface
- [angle.rs:KEY] `pub(crate) const KEY: &str = "vc-fold-angle"` — node attribute key storing per-fold-line angle overrides in degrees.
- [angle.rs:specs] `pub fn specs() -> Vec<CommandSpec>` — registers `"addon.packaging.setFoldAngle"` (enabled by `has_fold_line`, params `{ angle?, reset?, ids? }`, returns `{ ids, changed, skipped }`).
- [angle.rs:own_angle] `pub(super) fn own_angle(n: &Node) -> Option<f64>` — reads a node's stored fold angle override if finite and within `-180.0..=180.0`.
- [angle.rs:folds] `pub(super) fn folds(role: Role) -> bool` — returns `true` for folding roles (`Crease`, `PartialCut`, `Perforation`).
- [angle.rs:FoldAngles] `pub struct FoldAngles { pub lines: usize, pub angle: Option<f64>, pub own: usize, pub stored: usize }` with `pub(super) fn add(&mut self, n: &Node, role: Role)`.
- [angle.rs:selection_fold_angles] `pub fn selection_fold_angles(s: &Session) -> FoldAngles` — summarizes fold-angle state across the active selection.
- [angle.rs:selection_fold_lines] `pub fn selection_fold_lines(s: &Session) -> Vec<NodeId>` — returns foldable line IDs in the active selection.
- [angle.rs:fold_angles] `pub(super) fn fold_angles(d: &Document, roots: &[NodeId]) -> FoldAngles` — summarizes fold angles under `roots`.
- [check.rs:TOLERANCE] `pub(super) const TOLERANCE: (f64, f64, f64) = (0.01, 0.1, 10.0)`
- [check.rs:kind] `pub(super) fn kind(role: Role) -> LineKind`
- [check.rs:Lines] `pub(super) struct Lines { pub scope: &'static str, pub lines: Vec<FoldLine>, pub non_printing: Vec<u64> }`
- [check.rs:tolerance] `pub(super) fn tolerance(p: &Value, cmd: &str) -> Result<f64>`
- [check.rs:lines] `pub(super) fn lines(s: &Session, p: &Value, cmd: &str) -> Result<Lines>`
- [check.rs:document_lines] `pub(super) fn document_lines(d: &Document) -> Lines`
- [check.rs:found] `pub(super) fn found(lines: &Lines, tolerance: f64) -> (Vec<Blank>, Vec<Issue>)`
- [check.rs:issue_rows] `pub(super) fn issue_rows(issues: &[Issue], scope: &str) -> Vec<Value>`
- [check.rs:specs] `pub fn specs() -> Vec<CommandSpec>` — registers `"addon.packaging.check"`.
- [fold.rs:specs] `pub fn specs() -> Vec<CommandSpec>` — registers `"addon.packaging.fold"`.
- [fold.rs:fold_source] `pub fn fold_source(d: &Document) -> (Vec<Blank>, Vec<Issue>)`
- [fold.rs:print_hidden] `pub fn print_hidden(d: &Document, fold_lines: bool) -> Vec<NodeId>`
- [roles.rs:ROLES_KEY] `pub(crate) const ROLES_KEY: &str = "packagingRoles"` — key in `Document::unknown` storing the `{ role_id: swatch_name }` table.
- [roles.rs:Role] `pub(crate) enum Role { Cut, Crease, PartialCut, Perforation }` with `ALL`, `id`, `name`, and `from_id`.
- [roles.rs:RoleTable] `pub(crate) struct RoleTable([String; 4])` with `of`, `swatch`, `role_of_swatch`, and `role_of`.
- [roles.rs:role_swatch_edited] `pub(crate) fn role_swatch_edited(d: &mut Document, from: &str, to: &str, global: bool)`
- [roles.rs:role_swatches_merged] `pub(crate) fn role_swatches_merged(d: &mut Document, merged: &[String], kept: &str, linked: bool)`
- [roles.rs:can_carry] `pub(super) fn can_carry(n: &Node) -> bool`
- [roles.rs:taken_roots] `pub(super) fn taken_roots(s: &Session, p: &Value, command: &str) -> Result<(Vec<NodeId>, usize)>`
- [roles.rs:editable_members] `pub(super) fn editable_members(d: &Document, ids: Vec<NodeId>) -> (Vec<NodeId>, usize)`
- [roles.rs:role_targets] `pub(super) fn role_targets(d: &Document, roots: &[NodeId], editable: bool) -> (Vec<NodeId>, usize)`
- [roles.rs:specs] `pub fn specs() -> Vec<CommandSpec>` — registers `"addon.packaging.setRole"`, `"addon.packaging.roles"`, and `"addon.packaging.setRoleSwatch"`.

## Invariants
- [angle.rs:RANGE] [angle.rs:own_angle] [angle.rs:set_fold_angle] Fold angles must be finite and within `-180.0..=180.0` degrees (normalizing `-0.0` via `+ 0.0`); `set_fold_angle` requires exactly one of `angle` or `reset: true`.
- [angle.rs:folds] [angle.rs:set_fold_angle] [angle.rs:has_fold_line] Only `Crease`, `PartialCut`, and `Perforation` fold (`Cut` does not); symbol parts, layers, clipping paths (`clipping: true`), and non-editable objects are excluded, and `set_fold_angle` errors (`NO_FOLD_LINE`) when no editable folding line remains.
- [angle.rs:has_fold_line] [angle.rs:FoldAngles::add] `has_fold_line` caches selection checks in `LAST_ANSWER` keyed by `(Weak<Document>, revision, objects)` (treating missing `NodeId`s as found so `set_fold_angle` can report them); `FoldAngles.angle` is `Some(a)` iff `lines > 0` and all counted folding lines resolve to the identical effective angle.
- [check.rs:tolerance] Requires optional `tolerance` parameter to be within `TOLERANCE.0..=TOLERANCE.2` (`0.01..=10.0` pt), defaulting to `TOLERANCE.1` (`0.1` pt), otherwise returning `Err(bad(...))`.
- [check.rs:lines_of] Caps collected geometry at `vectorcraft_three_d::fold::MAX_SEGMENTS` using `saturating_add` and stops copying remaining lines once `segments > MAX_SEGMENTS`.
- [check.rs:found] Appends `IssueCode::NonPrinting` after all issues returned by `vectorcraft_three_d::fold::blanks`.
- [check.rs:shown_targets] Excludes hidden nodes and hidden ancestors (only traverses visible layers/groups and checks `d.is_visible` in `check.rs:lines`).
- [fold.rs:fold_command] Requires `amount` in `0.0..=1.0` (default `1.0`), requires non-null `base` to be 2 finite numbers `[x, y]`, and returns `Err(bad(...))` if `base` does not hit any panel.
- [roles.rs:RoleTable::of] Guarantees four distinct non-empty swatch names across `Role::ALL`, falling back to `Role::name()` or `"<name> 2"`, `"<name> 3"`, ... when entries are missing, non-string, empty, or duplicated.
- [roles.rs:role_swatch_edited] Preserves uniqueness of swatch names across roles when a role swatch is renamed or stops being global, moving conflicting or unlinked roles to `free_role_name`.
- [roles.rs:unfit_swatch] Rejects `[Registration]`, `[None]`, missing swatches, tint swatches (`Paint::Solid` with `swatch: Some(_)`), non-global process colors, and non-solid paints from carrying a role.
- [roles.rs:set_role_swatch] Rejects unfit swatches and swatches already assigned to another role.
- [roles.rs:can_carry] Only non-clipping, non-guide `NodeKind::Path` nodes and `NodeKind::Compound` nodes can carry a fold line role; compound child paths are deduplicated onto their parent compound in [roles.rs:role_targets].
- [roles.rs:set_role] Skips non-editable targets via `role_targets(..., true)`, errors if no editable carry-capable targets exist, and [roles.rs:give_role] ensures assigned role strokes have `width >= 1.0` (when `<= 0.0`) and `visible = true` while leaving `vc-fold-angle` untouched when removing a role (`"none"`).

## Side Effects
- [angle.rs:has_fold_line] Updates thread-local `RefCell` cache `LAST_ANSWER` on cache miss.
- [angle.rs:set_fold_angle] Mutates node attributes (`n.edit_attrs`) to set or remove `KEY` (`"vc-fold-angle"`) inside one `edit_counted` undo step (omitting undo when zero nodes change).
- [check.rs:check] Mutates `Session` selection via `s.select` when `select` is `true` and issues reference existing document nodes; makes no `Document` edits.
- [roles.rs:set_role] Mutates `Document` state inside `edit_counted` (creating missing global spot swatches in `d.swatches`, updating `d.unknown[ROLES_KEY]`, and updating node appearance/stroke paint, width, visibility, and overprint) and reads global color management state via `vectorcraft_color::cms::active()`.
- [roles.rs:set_role_swatch] Mutates `Document::unknown[ROLES_KEY]` inside `s.edit` when the assigned swatch changes.
- [roles.rs:role_swatch_edited] Mutates `Document::unknown[ROLES_KEY]` when a role swatch is renamed, unlinked from global, or collides.
- [roles.rs:role_swatches_merged] Mutates `Document::unknown[ROLES_KEY]` when linked swatches are merged into an unassigned kept swatch.
- [fold.rs:fold_command] Read-only query (no document or session mutations).

## Verification
- Run: `cargo test -p vectorcraft-engine`
