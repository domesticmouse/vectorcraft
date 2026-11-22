# crates/ui-egui/src/panels/actions

## Overview
`crates/ui-egui/src/panels/actions/files.rs` implements serialization, deserialization, validation, and command handlers for saving, loading, and replacing action sets in the Actions panel (`ui.actionSet.save`, `ui.actionSet.load`, and `ui.actionSet.replace`). It defines the native `.vcactions` JSON schema across versions 1 through 7, ensuring backward-compatibility rejections on older builds when newer step semantics (exclusions, stops, select-object, select-path, View-menu UI steps, or automatic alignment) are used, and enforces size/count budgets and parameter invariants on both read and write paths.

In addition to native `.vcactions` files, the module supports importing legacy `.aia` action set text files by delegating parsing to the engine's `actionSet.read` command, safely mapping a restricted subset of unambiguous, value-free menu commands and `adobe_setSelection` note-selection steps while preserving excluded state and reporting skipped steps or unknown commands to callers and the status bar.

## Interface
- [files.rs:SAVE_SET] pub const SAVE_SET: &str = "ui.actionSet.save" — command ID for saving an action set to a file
- [files.rs:LOAD_SET] pub const LOAD_SET: &str = "ui.actionSet.load" — command ID for loading an action set from a file or data
- [files.rs:REPLACE_SET] pub const REPLACE_SET: &str = "ui.actionSet.replace" — command ID for replacing all action sets with one from a file or data
- [files.rs:ACTIONS_EXT] pub const ACTIONS_EXT: &str = "vcactions" — file extension and format header string for native action set files
- [files.rs:MAX_SET_FILE] pub(super) const MAX_SET_FILE: usize = 8 << 20 — 8 MiB maximum action set file size
- [files.rs:MAX_SET_ACTIONS] pub(super) const MAX_SET_ACTIONS: usize = 1000 — maximum number of actions in one file
- [files.rs:MAX_ACTION_STEPS] pub(super) const MAX_ACTION_STEPS: usize = 10_000 — maximum number of steps in one action
- [files.rs:EXCLUDED_BYTES] pub(super) const EXCLUDED_BYTES: usize = 28 — serialized byte overhead of an excluded step
- [files.rs:FIRST_STEP_BYTES] pub(super) const FIRST_STEP_BYTES: usize = 6 — extra serialized byte overhead for an action's first step
- [files.rs:is_false] pub(super) fn is_false(value: &bool) -> bool — serde skip predicate
- [files.rs:step_bytes] pub(super) fn step_bytes(command: &str, params: &Value) -> usize — computes serialized byte size contribution of a step
- [files.rs:write_set] pub fn write_set(set: &ActionSet) -> String — serializes an ActionSet to pretty-printed .vcactions JSON with version 1..=7
- [files.rs:read_set] pub fn read_set(text: &str, name: &str) -> Result<ActionSet, String> — parses and validates .vcactions JSON text into an ActionSet
- [files.rs:free_set_name] pub(super) fn free_set_name(sets: &[ActionSet], name: &str) -> String — returns name or numbered suffix (name 2, name 3, ...) not present in sets
- [files.rs:set_file_stem] pub(super) fn set_file_stem(name: &str) -> String — sanitizes a set name into a cross-platform file stem
- [files.rs:save_set] pub fn save_set(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String> — ui.actionSet.save handler
- [files.rs:can_load] pub(crate) fn can_load(app: &VectorcraftApp) -> bool — checks whether open file picking is supported on the current host
- [files.rs:step_command] #[cfg(test)] pub(super) fn step_command(label: &str) -> Option<&'static str> — test-only lookup of mapped command IDs for .aia step labels
- [files.rs:load_set] pub fn load_set(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String> — ui.actionSet.load handler
- [files.rs:replace_set] pub fn replace_set(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String> — ui.actionSet.replace handler

## Invariants
- [files.rs:MAX_SET_FILE] [files.rs:read_set] [files.rs:read_file] Action set text or byte payloads exceeding MAX_SET_FILE (8 MiB) are rejected; read_file uses app.services.read_head(..., MAX_SET_FILE + 1) when available to detect oversized files without reading them in full.
- [files.rs:MAX_SET_ACTIONS] [files.rs:MAX_ACTION_STEPS] [files.rs:read_set] Files with more than MAX_SET_ACTIONS (1,000) actions or any action with more than MAX_ACTION_STEPS (10,000) steps are rejected.
- [files.rs:MAX_SKIPPED] [files.rs:aia_set] [files.rs:unknown_commands] At most MAX_SKIPPED (1,000) skipped .aia step entries or unknown-command entries are returned in result arrays, while full counts are tracked in leftOut and unknownCount.
- [files.rs:step_bytes] Returns MAX_SET_FILE + 1 if JSON serialization fails so size-budget checks reject unserializable steps.
- [files.rs:read_set] Strips an optional leading UTF-8 BOM (\u{feff}), requires format == ACTIONS_EXT ("vcactions"), requires version in 1..=7, and falls back to the caller-supplied name if f.name is blank.
- [files.rs:write_set] Computes the minimum schema version required for features present (7 for automaticAlignTo or object.align to:"auto" including in excluded/command.batch/action.batch steps; 6 for crate::menus::plays_in_app steps; 5 for SELECT_PATH_STEP; 4 for SELECT_OBJECT_STEP; 3 for STOP_STEP; 2 for excluded steps; 1 otherwise).
- [files.rs:read_set] Validates all stop steps (super::stop_params), select-path steps (vectorcraft_engine::stored_path_params), select-object steps (super::select_object_params), and View-menu UI steps (params.is_object()), including those nested inside command.batch.
- [files.rs:save_set] Rejects saving any set containing a prefs.set step (directly or inside command.batch) that names a folder per vectorcraft_engine::cmd::prefscmds::names_a_folder, and validates serialized output by round-tripping through read_set(&text, "") before writing.
- [files.rs:set_file_stem] Replaces control characters and /\:*?"<>| with '-', trims leading/trailing '.' and spaces (defaulting empty to "Actions"), and appends '-' after Windows device names (CON, PRN, AUX, NUL, COM1..COM9, LPT1..LPT9, including superscripts ¹/²/³) before the first '.'.
- [files.rs:load_set] [files.rs:replace_set] Verifies the loaded set remains within loadable limits via super::edit_keeps_set_loadable(app, None, &set) before mutating app.ui.action_sets.
- [files.rs:replace_set] Rejects params that are not null or an object with only optional string keys path/data, refuses to run while app.ui.recording.is_some() or app.ui.action_playing.is_some(), and leaves app state unchanged on any error or cancelled pick.
- [files.rs:is_aia] [files.rs:read_aia] Detects .aia text files by a leading /version (after optional UTF-8 BOM and ASCII whitespace) and rejects results where actionSet.read sets truncated: true.
- [files.rs:may_stand_for] [files.rs:step_commands] [files.rs:step_name] Maps .aia steps only when they have a label, params == 0, and uniquely match a top-level (menu.len() == 1) journaled menu command without '…' that takes no values (runs_with_no_values) and is not file.*, document.*, addon.*, edit.paste*, edit.undo, or edit.redo.
- [files.rs:select_object_step] Maps adobe_setSelection steps to SELECT_OBJECT_STEP only when params == 3, values has length 3 with unique NOTE_KEY (ustring), WHOLE_WORD_KEY (boolean 0/1), and CASE_SENSITIVE_KEY (boolean 0/1), and super::select_object_params succeeds.

## Side Effects
- [files.rs:save_set] Invokes crate::io::write_named (native save dialog / file write / web download) and updates the application status bar via app.status.
- [files.rs:read_file] May prompt a file-open dialog via crate::picks::open and reads file bytes via app.services.read_head or app.services.read.
- [files.rs:read_aia] Invokes the engine command actionSet.read via app.run("actionSet.read", params).
- [files.rs:loaded] Updates the application status bar via app.status when .aia steps are left out or .vcactions steps contain unknown commands.
- [files.rs:load_set] Appends the loaded ActionSet to app.ui.action_sets and sets status via loaded.
- [files.rs:replace_set] Replaces app.ui.action_sets and resets associated panel references via super::replace_sets(app, vec![set]), and sets status via loaded.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
