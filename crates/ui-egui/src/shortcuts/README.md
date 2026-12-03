# crates/ui-egui/src/shortcuts

## Overview
The `crates/ui-egui/src/shortcuts` module provides specialized input-routing and shortcut state helpers used by `crates/ui-egui/src/shortcuts.rs`: temporary vs. permanent single-key tool holds (`held_tool.rs`), Copy/Cut deferral across label text selections and floating viewports (`labels.rs`), and Presentation Mode view-rotation reset and artboard stepping (`presentation.rs`).

## Interface
- [held_tool.rs:HOLD_SECONDS] `pub(crate) const HOLD_SECONDS: f64 = 0.25`
- [held_tool.rs:HeldTool] `pub(crate) struct HeldTool` representing a held single-key tool shortcut
- [held_tool.rs:choose] `pub(super) fn choose(app: &mut VectorcraftApp, ctx: &egui::Context, fired: &Fired)`
- [held_tool.rs:note_tool_use] `pub(crate) fn note_tool_use(app: &mut VectorcraftApp)`
- [held_tool.rs:release] `pub(super) fn release(app: &mut VectorcraftApp, ctx: &egui::Context, fired: &Fired)`
- [held_tool.rs:follow] `pub(super) fn follow(app: &mut VectorcraftApp, ctx: &egui::Context)`
- [labels.rs:run_left_by_labels] `pub(crate) fn run_left_by_labels(app: &mut VectorcraftApp, ctx: &egui::Context)`
- [labels.rs:leave_to_labels] `pub(crate) fn leave_to_labels(app: &mut VectorcraftApp, ctx: &egui::Context)`
- [presentation.rs:escape_resets_rotation] `pub(super) fn escape_resets_rotation(app: &VectorcraftApp, ctx: &egui::Context) -> bool`
- [presentation.rs:presentation_step] `pub(crate) fn presentation_step(app: &mut VectorcraftApp, next: bool)`

## Invariants
- [held_tool.rs:choose] Starts a `HeldTool` entry only when `fired.command.id` starts with `"tool:"`, `app.session.prefs.hold_tool_keys` is `true`, `fired.source == FireSource::Key`, `fired.phase != FirePhase::Repeat`, and `select_tool` changes the active tool to the requested tool; otherwise clears `app.held_tool`.
- [held_tool.rs:release] and [held_tool.rs:follow]: Clears holds on `Event::WindowFocused(false)` (only for the unfocused viewport in `follow`), scopes holds to the originating `viewport`, defers revert while `gesture || dialog` (`tool_busy() || pointer_held() || any_dialog_open() || canvas::in_gesture`), clears without reverting if `!hold_tool_keys` or `active != held.tool`, defers same-pass pointer/Enter presses until the next pass, and reverts via `return_to_tool(previous)` only when `held.used || released - held.since >= HOLD_SECONDS` (`0.25s`).
- [labels.rs:leave_to_labels] and [labels.rs:CopyAfterLabels]: Leaves `Event::Copy` / `Event::Cut` to labels only when `LabelSelectionState::has_selection()` is `true`, `!WindowHost::of(ctx).typing()`, and `CopyAfterLabels` is registered; `CopyAfterLabels::on_end_pass` compares total `OutputCommand::CopyText` counts against `copies_before_labels_id(viewport)` and queues `LeftToLabels` into `after_labels_id()` only when `copies(ctx) == before`.
- [labels.rs:run_after_labels] When `c.given` is `None`, still executes `crate::menus::invoke(app, c.id, json!({}))` and calls `app.flush_clipboard_out()`; skips execution only when `c.given` is `Some((doc, _))` and `active_selection(app)` is `None` or `active != doc`; if selection changed in the meantime, restores `given` to invoke the command and restores the newer selection plus any newly created `NodeId` pieces when `given` overlapped `now`.
- [presentation.rs:escape_resets_rotation] Returns `true` only when `app.view()` has `rotation != 0.0` and no pointer button is down or released in the current frame.
- [presentation.rs:presentation_step] Steps only within artboard bounds `0..n` (no-op at first artboard going back or last artboard going forward).

## Side Effects
- [held_tool.rs:choose], [held_tool.rs:release], and [held_tool.rs:follow]: Mutate `app.held_tool`, switch active tools via `app.select_tool` / `app.return_to_tool`, and call `ctx.request_repaint()`.
- [labels.rs:run_left_by_labels], [labels.rs:leave_to_labels], and [labels.rs:CopyAfterLabels]: Register the `CopyAfterLabels` `egui::Plugin`, read/write `ctx.data_mut` temp storage, drop unwritten clipboard formats (`app.drop_unwritten_formats()`), mutate selection via `app.session.select`, invoke `crate::menus::invoke`, flush clipboard out (`app.flush_clipboard_out()`), report errors via `app.status`, and call `ctx.request_repaint()`.
- [presentation.rs:presentation_step] Dispatches `"view.goToArtboard"` via `app.run` and reports errors via `app.status`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
