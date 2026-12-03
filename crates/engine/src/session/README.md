# crates/engine/src/session

## Overview
`crates/engine/src/session` organizes `Session` across four modules:

- **Document & Global Hook Management (`documents.rs`)**: Initializes `Session` and registers crate/global hooks (`Session::new`), manages multi-document tab state (`add_document`, `replace_document`, `close_document`, `move_document`, `set_active`, `doc`/`doc_mut`), resets tool state across tab switches (`reset_tool`, `reset_tool_for_doc_switch`), and synchronizes color profiles, composite fonts, and text bounds (`sync_front_profiles`, `refresh_text_bounds`, `refresh_document_text_bounds`, `measure_back_document`).
- **Editing, Selection & Live Interactions (`edit.rs`)**: Provides transactional document edits (`edit`, `edit_named`) with post-edit propagation passes, validation/rollback on errors or bounds/depth violations, and selection sanitization (`select`). Manages interactive preview lifecycles (`begin_interaction`, `begin_interaction_warned`, `preview`, `commit_interaction`, `cancel_interaction`, `keep_typing`), settled warnings (`note_settled_warning`, `collect_settled_warnings`), and overlay/image caches.
- **Command Dispatch, Journaling & Panic Guarding (`execute.rs`)**: Implements command execution (`execute`, `execute_step`, `replay`, `run_nested`) with script/tool-edit gating, parameter/schema/ID/layer validation, selection pre-binding, action journaling (`note_journal`, `journal_query`, `noted`, `journal_for_action`), shape-drawn tracking (`note_shape_drawn`, `take_shape_drawn`), and panic-guarded snapshot rollback (`run_guarded`).
- **Multi-Document Undo Groups & Scopes (`undo.rs`)**: Manages explicit and scoped undo grouping across documents (`begin_undo_group`, `begin_named_undo_group`, `end_undo_group`, `begin_undo_scope`, `end_undo_scope`), opens groups in newly created documents (`open_undo_groups_in_new_documents`), lists open group documents (`undo_group_docs`), and tracks/rewrites journal and `command.batch` step associations (`journal_in_undo_groups`, `close_undo_groups`).

## Interface
- [documents.rs:Session::new] pub fn new() -> Self
- [documents.rs:Session::documents] pub fn documents(&self) -> &[DocState]
- [documents.rs:Session::document_mut] pub fn document_mut(&mut self, uid: u64) -> Option<&mut DocState>
- [documents.rs:Session::active_index] pub fn active_index(&self) -> Option<usize>
- [documents.rs:Session::active] pub fn active(&self) -> Option<&DocState>
- [documents.rs:Session::active_mut] pub fn active_mut(&mut self) -> Option<&mut DocState>
- [documents.rs:Session::doc] pub fn doc(&self) -> Result<&DocState>
- [documents.rs:Session::doc_mut] pub fn doc_mut(&mut self) -> Result<&mut DocState>
- [documents.rs:Session::reset_tool] pub fn reset_tool(&mut self)
- [documents.rs:Session::front_order] pub fn front_order(&self) -> Vec<usize>
- [documents.rs:Session::set_active] pub fn set_active(&mut self, index: usize) -> bool
- [documents.rs:Session::sync_front_profiles] pub(crate) fn sync_front_profiles(&mut self)
- [documents.rs:Session::peek_untitled] pub fn peek_untitled(&self) -> String
- [documents.rs:Session::next_untitled] pub fn next_untitled(&mut self) -> String
- [documents.rs:Session::refresh_text_bounds] pub(crate) fn refresh_text_bounds(doc: &mut Document) -> Vec<String>
- [documents.rs:Session::refresh_document_text_bounds] pub(crate) fn refresh_document_text_bounds(&mut self, index: usize, mut stale: impl FnMut(&TextObject) -> bool)
- [documents.rs:Session::add_document] pub fn add_document(&mut self, mut doc: Document, path: Option<String>) -> usize
- [documents.rs:Session::replace_document] pub fn replace_document(&mut self, index: usize, mut doc: Document) -> bool
- [documents.rs:Session::measure_back_type] pub(crate) fn measure_back_type(&mut self, uid: u64)
- [documents.rs:Session::close_document] pub fn close_document(&mut self, index: usize) -> bool
- [documents.rs:Session::move_document] pub fn move_document(&mut self, from: usize, to: usize) -> bool
- [documents.rs:Session::commands] pub fn commands(&self) -> Vec<CommandInfo>
- [edit.rs:Session::edit] pub fn edit<T>(&mut self, label: &str, f: impl FnOnce(&mut Document, &mut Selection) -> Result<T>) -> Result<T>
- [edit.rs:Session::edit_named] pub fn edit_named<T>(&mut self, template: &'static str, name: &str, built_in: bool, f: impl FnOnce(&mut Document, &mut Selection) -> Result<T>) -> Result<T>
- [edit.rs:Session::edit_effect] pub(crate) fn edit_effect<T>(&mut self, effect: &str, f: impl FnOnce(&mut Self) -> Result<T>) -> Result<T>
- [edit.rs:Session::select] pub fn select(&mut self, f: impl FnOnce(&Document, &mut Selection)) -> Result<()>
- [edit.rs:Session::clear_deferred_overlay_cache] pub(crate) fn clear_deferred_overlay_cache(&mut self)
- [edit.rs:Session::unapplied_interaction_preview] pub(crate) fn unapplied_interaction_preview(&self) -> Option<(String, Value)>
- [edit.rs:Session::note_settled_warning] pub(crate) fn note_settled_warning(&mut self, warning: &str)
- [edit.rs:Session::collect_settled_warnings] pub(crate) fn collect_settled_warnings<R>(&mut self, f: impl FnOnce(&mut Self) -> R) -> (R, Vec<String>)
- [edit.rs:Session::outside_interaction] pub(crate) fn outside_interaction(&mut self, id: &str, params: &Value, f: impl FnOnce(&mut Self) -> Result<Value>) -> Result<Value>
- [edit.rs:Session::put_back_interaction] pub(crate) fn put_back_interaction(&mut self)
- [edit.rs:Session::holds_interaction] pub(crate) fn holds_interaction(&self) -> bool
- [edit.rs:Session::begin_interaction_warned] pub fn begin_interaction_warned(&mut self, label: &str) -> Result<Vec<String>>
- [edit.rs:Session::keep_typing] pub fn keep_typing(&mut self) -> Result<Vec<String>>
- [edit.rs:Session::begin_interaction] pub fn begin_interaction(&mut self, label: &str) -> Result<()>
- [edit.rs:Session::preview] pub fn preview(&mut self, cmd: &str, params: &Value) -> Result<Value>
- [edit.rs:Session::commit_interaction] pub fn commit_interaction(&mut self) -> Result<()>
- [edit.rs:Session::remember_pending_paint] pub(crate) fn remember_pending_paint(&mut self)
- [edit.rs:Session::cancel_interaction] pub fn cancel_interaction(&mut self) -> Result<()>
- [edit.rs:Session::in_interaction] pub fn in_interaction(&self) -> bool
- [execute.rs:Session::execute] pub fn execute(&mut self, id: &str, params: &Value) -> Result<Value>: Top-level and nested command dispatch entry point.
- [execute.rs:Session::revealing] pub(super) fn revealing<T>(&mut self, f: impl FnOnce(&mut Self) -> T) -> T: Tracks Layers panel reveal state across a command.
- [execute.rs:Session::reveal_since] pub(super) fn reveal_since(&mut self, before: &crate::doc_state::LayersView): Requests Layers panel reveal when layer view state changed.
- [execute.rs:Session::japanese_interface] pub fn japanese_interface(&self) -> bool: Returns whether the active UI language (falling back to prefs.interface_language) is Japanese ("ja").
- [execute.rs:Session::note_journal] pub fn note_journal(&mut self, key: &str, value: Value): Records a resolved parameter key/value into journal_note when depth == note_depth.
- [execute.rs:Session::journal_query] pub(crate) fn journal_query(&mut self): Marks a top-level (depth == 1) query command to be recorded in the journal.
- [execute.rs:Session::execute_step] pub(crate) fn execute_step(&mut self, id: &str, params: &Value) -> Result<(Value, Value)>: Executes a batch step command and returns its result alongside its noted parameters.
- [execute.rs:Session::replay] pub fn replay(&mut self, id: &str, params: &Value) -> Result<Value>: Executes a saved command step with replaying enabled.
- [execute.rs:Session::set_replaying] pub fn set_replaying(&mut self, on: bool) -> bool: Sets the replaying flag and returns its previous value.
- [execute.rs:Session::replaying] pub fn replaying(&self) -> bool: Returns whether saved steps are currently replaying.
- [execute.rs:Session::note_shape_drawn] pub(crate) fn note_shape_drawn(&mut self, id: &str, params: &Value): Sets shape_drawn when a shape-drawing command executes outside replay and script runs.
- [execute.rs:Session::take_shape_drawn] pub fn take_shape_drawn(&mut self) -> bool: Returns and clears shape_drawn.
- [execute.rs:Session::journal_for_action] pub fn journal_for_action(&self, start: usize) -> Vec<(String, Value)>: Returns journal entries from index `start` onward with replay-only parameters stripped.
- [execute.rs:Session::noted] pub(super) fn noted(&mut self, params: &Value) -> Value: Merges drained journal_note entries into params (noted values fill null or absent keys).
- [execute.rs:Session::run_nested] pub(crate) fn run_nested(&mut self, f: impl FnOnce(&mut Self) -> Result<Value>) -> Result<Value>: Increments execution depth around `f` and restores it afterward.
- [execute.rs:Session::run_guarded] pub(crate) fn run_guarded(&mut self, id: &str, f: impl FnOnce(&mut Self) -> Result<Value>) -> Result<Value>: Runs `f` inside guard::catch_panic with full document snapshot rollback on panic.
- [undo.rs:Session::begin_undo_group] pub fn begin_undo_group(&mut self): Opens an unnamed undo group on the active document.
- [undo.rs:Session::begin_named_undo_group] pub fn begin_named_undo_group(&mut self, label: Option<String>): Opens an undo group with an optional label on the active document if none is open.
- [undo.rs:Session::open_undo_groups_in_new_documents] pub(super) fn open_undo_groups_in_new_documents(&mut self, open: &[u64]): Opens undo groups using explicit_undo_group in documents opened during the last top-level command.
- [undo.rs:Session::undo_group_docs] pub(super) fn undo_group_docs(&self) -> Vec<(u64, *const Document)>: Lists (uid, Document pointer) pairs for documents currently holding an open undo group.
- [undo.rs:Session::journal_in_undo_groups] pub(super) fn journal_in_undo_groups(&mut self, doc: Option<u64>, grouped: &[(u64, *const Document)], from: usize): Associates journal entries and command.batch steps from index `from` onward with affected open undo groups.
- [undo.rs:Session::end_undo_group] pub fn end_undo_group(&mut self, cancel: bool): Clears explicit_undo_group and closes all open undo groups, committing or canceling them.
- [undo.rs:Session::begin_undo_scope] pub fn begin_undo_scope(&mut self) -> Option<UndoScope>: Opens or joins an undo group in the active document and captures a rollback scope, returning None if no document is active.
- [undo.rs:Session::end_undo_scope] pub fn end_undo_scope(&mut self, scope: UndoScope, cancel: bool): Closes an opened undo group or, when canceling a joined scope on the newest step, restores the captured snapshot and truncates the journal.

## Invariants
- [documents.rs:Session::doc] and [documents.rs:Session::doc_mut] return Err(EngineError::NoDocument) when no active document is selected.
- [documents.rs:Session::set_active], [documents.rs:Session::replace_document], [documents.rs:Session::close_document], and [documents.rs:Session::move_document] bounds-check tab indices against self.docs.len() and return false without mutating state when out of range.
- [documents.rs:Session::reset_tool_for_doc_switch] finishes pending tool edits, returns any lent tool, deactivates the tool, cancels non-batch interactions (preserving interactions when batch_stash.is_some()), saves tool settings, and constructs a fresh tool of the same ID so uncommitted state cannot leak across document switches.
- [documents.rs:Session::add_document] and [documents.rs:Session::replace_document] enforce doc.limit_depth(), filter loaded composite fonts, resolve inline art, convert ruler guides into nodes, conform dimensions, and end perspective automatic plane positioning before installing the document.
- [documents.rs:Session::replace_document] preserves uid, history.limit, opened_as_tab, format, save_options, converted, imported_from, import_losses, view, and layers_open while incrementing reverts and revision, and clears ARTBOARD_PARAMS from save_options if artboard IDs/order changed.
- [documents.rs:Session::close_document] and [documents.rs:Session::move_document] return false when the tab index is out of range, preserve the active document uid and its tool state when closing or moving an inactive tab, and on closing the active tab reset the tool and update `active` to `index.min(docs.len() - 1)` or `None` if empty.
- [documents.rs:Session::refresh_document_text_bounds] leaves the document untouched if no text matches the predicate and otherwise updates bounds via change_unsaved without dirtying save state or recording undo history.
- [documents.rs:Session::measure_back_type] skips active documents and documents whose measured_in_own weak pointer already matches Arc::as_ptr(&st.doc).
- [edit.rs:Session::edit], [edit.rs:Session::begin_interaction], and [edit.rs:Session::preview] return Err(EngineError::Busy) while self.script_running() is true or Err(EngineError::PluginBusy) while plugin_calls_open() is true.
- [edit.rs:Session::edit] settles typing in progress (when !self.previewing), runs propagation passes (global edit, pixel alignment, color masks, objects on path, dimensions, shaper, symbol/mask sync, inline graphics, text wrap, list counts, threaded text reflow, asset/variable pruning), and rolls back doc, selection, and global-edit history state on any error, too-deep tree (TOO_DEEP), or out-of-range coordinates (doc_sane / objects_in_range).
- [edit.rs:Session::edit] and [edit.rs:Session::select] prune invalid node IDs, deselect hidden/locked guides and slices, and protect locked artboards from retaining unintended selection; [edit.rs:Session::edit] pushes an undo step only when st.interaction.is_none() and trims histories when depth == 0 && !in_tool_actions.
- [edit.rs:Session::edit_named] attaches NamedStep metadata only to an undo entry newly recorded by that edit (matching the pre-edit doc pointer and label).
- [edit.rs:Session::begin_interaction] settles typing in progress unless label == "Typing", finishes pending async tool edits outside an existing interaction, and is a no-op if an interaction is already active.
- [edit.rs:Session::preview] fails with Err(EngineError::Other) if no interaction is in progress, restores the interaction snapshot before invoking execute with self.previewing = true (restored afterward), and clears it.preview to None if execution fails.
- [edit.rs:Session::put_back_interaction] drops a held tool interaction without recording a step if selected path anchors/segments renumbered beyond a whole move, the document closed, or the command started a new interaction; strips removed/hidden/locked objects from it.selection and it.preview.
- [edit.rs:Session::commit_interaction] clears deferred_overlay_cache and decoded_images, records last_transform/last_perspective only when the document changed (or path.moveAnchors moved non-zero distance), appends to self.journal and active undo groups, and trims histories when depth == 0.
- [edit.rs:Session::cancel_interaction] restores the pre-interaction snapshot via st.undo_interaction(), deselects hidden/locked items, and re-syncs front profiles and new-art appearance.
- [edit.rs:Session::note_settled_warning] deduplicates and stores warnings only while self.settled_warnings is Some(...) inside [edit.rs:Session::collect_settled_warnings].
- [execute.rs:Session::execute] At depth == 0, if script_key is set and the command matches waits_for_tool_edit(id) or starts with "clipboard.import", returns Err(EngineError::Busy); if plugin_calls_open() and mutating/selection/clipboard-import (unless plugin_calls_end_with(id)), returns Err(EngineError::PluginBusy); if script_in_run and crate::script::refused_to_scripts(id) (unless script_unfenced == Some(id)), returns Err(EngineError::Other(...)).
- [execute.rs:Session::execute] At depth == 0, commands matching waits_for_tool_edit(id) call finish_tool_edit_later()? before executing; reading is set to !spec.journal || JOURNALED_READS.contains(&id) for the call and always restored afterward.
- [execute.rs:Session::execute_spec] Unknown parameter keys are rejected by check_params unless replaying is true, and schema validation/defaults (crate::schemas::check) always run prior to ID validation, layer/ruler-guide checks, and enabled checks (returning Err(EngineError::Disabled) on failure).
- [execute.rs:Session::execute_spec] For SELECTS_GIVEN_IDS commands, given IDs are checked against layers (check_given_ids), selected via select.set before cmd::run_spec, and if cmd::run_spec returns Err, selection, active_layer, and revision (+1) are restored.
- [execute.rs:Session::run_guarded] On panic inside guard::catch_panic, depth resets to 0, journal_note clears, remaining open documents restore their pre-command (doc, selection, interaction, and history unless script_in_run) with revision incremented, active index is restored, and Err(EngineError::Internal) is returned; sync_new_art() runs on all docs afterward.
- [execute.rs:Session::execute_spec] Only top-level (depth == 0) commands with spec.journal or journal_query (and active interaction.is_none()) push entries to self.journal; after depth == 0 execution, sync_front_profiles(), compositefonts::sync, journal_in_undo_groups, trim_histories, and after_command run.
- [execute.rs:Session::note_shape_drawn] shape_drawn is only set to true when !self.replaying && !self.script_in_run for commands in DRAWS_SHAPE, perspective.draw targeting one, or command.batch containing one.
- [undo.rs:Session::begin_named_undo_group] An UndoGroup is only created if the active document currently has undo_group.is_none().
- [undo.rs:Session::close_undo_groups] Canceling an undo group only pops and rolls back history.undo if g.first matches st.history.undo.last() via Arc::ptr_eq; canceled entries that switched the active document are rewritten as document.activate rather than deleted, remaining open groups renumber journal and batch step indices, trim_histories runs only when depth == 0, and sync_front_profiles runs on cancel.
- [undo.rs:Session::begin_undo_scope] Calls finish_tool_edit_later() before snapshotting state and returns None if no document is active.
- [undo.rs:Session::end_undo_scope] When canceling a joined UndoScope, rollback and journal truncation to scope.journal only proceed if g.first matches st.history.undo.last() via Arc::ptr_eq; all remaining open undo groups drop entries >= scope.journal, and sync_front_profiles() runs.

## Side Effects
- [documents.rs:Session::new] registers global/crate callback hooks in vectorcraft_doc::placed_document (set_loader, set_file_reader, set_read_check), vectorcraft_render::placed_document::set_scope_capture, vectorcraft_doc::hit (set_image_paint, set_clip_region, set_drawn_art, set_live_art), vectorcraft_text (register_envelope_ink, set_svg_glyph_reader), and vectorcraft_render::effects::addons::halftone::set_art.
- [documents.rs:Session::sync_front_profiles], [documents.rs:Session::set_active], [documents.rs:Session::add_document], [documents.rs:Session::replace_document], [documents.rs:Session::close_document], [edit.rs:Session::preview], and [edit.rs:Session::cancel_interaction] update active color profiles via cmd::colormgmt::use_front_profiles and composite font registrations in vectorcraft_text::FontDb::global().
- [documents.rs:Session::measure_back_document] temporarily lends composite fonts to FontDb::global(), updates uncached text bounds, drops the loan, and records st.measured_in_own.
- [documents.rs:Session::close_document] deletes recovery state for the closed document via cmd::recovery::forget.
- [documents.rs:Session::replace_document] and [documents.rs:Session::close_document] push replaced or closed DocState values onto self.batch_stash when a batch is active.
- [edit.rs:Session::outside_interaction] and [edit.rs:Session::put_back_interaction] stash an active tool interaction in self.held_interaction around top-level external commands and restore/rebase it onto the updated document afterward.
- [edit.rs:Session::preview] dispatches command execution via self.execute(cmd, params) and [edit.rs:Session::commit_interaction] commits new-art color state via cmd::colormgmt::commit_new_art_colors, appends to self.journal, and empties self.decoded_images.
- [execute.rs:Session::execute] blocks on background plugin loads (finish_plugin_loads) and updates Layers panel reveal state via [execute.rs:Session::revealing] and [execute.rs:Session::reveal_since].

## Verification
- Run: `cargo test -p vectorcraft-engine`
