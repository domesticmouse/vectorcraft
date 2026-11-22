# crates/ui-egui/src/shortcuts

## Overview
The `crates/ui-egui/src/shortcuts` module houses specialized keyboard, IME, clipboard, and input-routing state machines that run inside the egui frontend's frame input handling. Rather than performing OS-level I/O or global shortcuts itself, this submodule normalizes and dispatches `egui::Context` event queues around egui's and platform backends' quirks—such as distinguishing standalone Alt taps, managing temporary vs. permanent single-key tool holds (`HeldTool`) and dual-role hold-shortcut keys (`HoldKeys`), routing Copy/Cut across label text selections and floating viewports (`labels.rs`), and recovering non-text paste or modified Copy/Cut/Paste chords (`paste.rs`).

It also provides mode-specific input pipelines for Presentation Mode (`presentation.rs`) and active Type-tool text/IME entry (`typing.rs`). In text editing, it preserves event ordering across keyboard-hook IMEs, synthesized Windows/Linux Alt-character chords, and system IME composition/reset fences (`crate::ime`), gating engine mutations (`app.session`) and UI commands (`app.run`, `crate::menus::invoke`) so each input mode behaves consistently without leaking suppressed events into dialogs, panels, or the canvas.

## Interface
- [alt_tap.rs:AltTap] pub(crate) struct tracking Alt press/release state with methods modifiers(&mut self, alt: bool, alone: bool) -> bool and other(&mut self)
- [alt_tap.rs:follow] pub(super) fn follow(tap: &mut AltTap, ctx: &egui::Context, focused: bool) -> bool
- [held_tool.rs:HOLD_SECONDS] pub(crate) const HOLD_SECONDS: f64 = 0.25
- [held_tool.rs:HeldTool] pub(crate) struct representing a held single-key tool shortcut
- [held_tool.rs:choose] pub(super) fn choose(app: &mut VectorcraftApp, ctx: &egui::Context, tool: &str, key: Option<Key>, repeat: bool)
- [held_tool.rs:note_tool_use] pub(crate) fn note_tool_use(app: &mut VectorcraftApp)
- [held_tool.rs:note_enter_dialog] pub(super) fn note_enter_dialog(app: &mut VectorcraftApp, key: Key)
- [held_tool.rs:follow] pub(super) fn follow(app: &mut VectorcraftApp, ctx: &egui::Context, focused: bool)
- [hold_keys.rs:Pending] pub(crate) struct holding an in-flight key press waiting for hold delay or release
- [hold_keys.rs:HoldKeys] pub(crate) struct holding pending and swallowed key state across frames
- [hold_keys.rs:guard] pub(super) fn guard(app: &mut VectorcraftApp, ctx: &egui::Context, focused: bool)
- [hold_keys.rs:intake] pub(super) fn intake(app: &mut VectorcraftApp, ctx: &egui::Context) -> bool
- [labels.rs:LeftToLabels] pub(super) struct storing a deferred Copy or Cut command and document selection snapshot
- [labels.rs:note_copies_before_labels] pub(super) fn note_copies_before_labels(ctx: &egui::Context)
- [labels.rs:watch_label_copies] pub(super) fn watch_label_copies(ctx: &egui::Context)
- [labels.rs:leave_to_labels] pub(crate) fn leave_to_labels(app: &VectorcraftApp, ctx: &egui::Context, command: &'static str) -> bool
- [labels.rs:left_to_labels] pub(super) fn left_to_labels(ctx: &egui::Context) -> Option<&'static str>
- [labels.rs:take_command_after_labels] pub(super) fn take_command_after_labels(ctx: &egui::Context) -> Option<LeftToLabels>
- [labels.rs:run_after_labels] pub(super) fn run_after_labels(app: &mut VectorcraftApp, c: LeftToLabels)
- [labels.rs:note_copied_in_window] #[cfg(test)] pub(crate) fn note_copied_in_window(ctx: &egui::Context)
- [labels.rs:take_copied_in_window] pub(crate) fn take_copied_in_window(ctx: &egui::Context) -> bool
- [paste.rs:paste_command] pub(crate) fn paste_command(held: Modifiers) -> &'static str
- [paste.rs:unclip_chords] pub(super) fn unclip_chords(i: &mut egui::InputState)
- [paste.rs:PasteChord] pub(crate) struct with method textless_paste(&mut self, events: &[egui::Event]) -> Option<Modifiers>
- [presentation.rs:escape_resets_rotation] pub(super) fn escape_resets_rotation(app: &VectorcraftApp, ctx: &egui::Context) -> bool
- [presentation.rs:presentation_keys] pub(super) fn presentation_keys(app: &mut VectorcraftApp, ctx: &egui::Context)
- [presentation.rs:presentation_step] pub(crate) fn presentation_step(app: &mut VectorcraftApp, next: bool)
- [typing.rs:drop_typing_presses] pub(super) fn drop_typing_presses(i: &mut egui::InputState)
- [typing.rs:keep_marked_text] pub(crate) fn keep_marked_text(app: &mut VectorcraftApp)
- [typing.rs:is_shortcut_chord] pub(super) fn is_shortcut_chord(m: egui::Modifiers) -> bool
- [typing.rs:type_text] pub(super) fn type_text(app: &mut VectorcraftApp, ctx: &egui::Context) -> bool

## Invariants
- [alt_tap.rs:AltTap::modifiers] and [alt_tap.rs:follow]: Alt tap only returns true when Alt is pressed and released without Shift, Ctrl, Command, or mac_cmd held and without any intervening Key press, PointerButton, MouseWheel, or Touch event; unfocused frames reset AltTap to default.
- [held_tool.rs:HOLD_SECONDS], [held_tool.rs:choose], and [held_tool.rs:follow]: Releasing a held tool shortcut reverts to the previous tool only if held.used is true or released - held.since >= HOLD_SECONDS (0.25s); key repeats are ignored when hold_tool_keys is enabled, holds are scoped to the originating viewport, and holds clear if focus is lost, the preference turns off, or the active tool changes.
- [hold_keys.rs:HoldKeys] and [hold_keys.rs:guard]: At most one Pending hold key is tracked at a time; repeats and typed Text events for pending or swallowed keys are stripped from ctx input until release, focus loss, or a new press on the same viewport.
- [hold_keys.rs:intake]: A key wait starts only when hold_shortcuts is enabled, !blocked(app, ctx), no command/ctrl/alt/mac_cmd modifier is held, the press typed a Text event matching shortcut_holds, and tool_takes is false; if a wait starts and ends in the same frame, chord_before restores it to the frame when preceded by a modifier chord or tool-claimed key, otherwise run_typed_before executes earlier typed shortcuts in arrival order and truncates remaining key/text events at or after stop_at when a dialog or palette opens.
- [hold_keys.rs:press_chords]: Alphabetic keys only match hold chords with their exact Shift state (c.mods.shift == m.shift), and the Shift+key chord is checked ahead of text-derived chords.
- [labels.rs:leave_to_labels] and [labels.rs:CopyAfterLabels]: Copy/Cut deferral to labels only activates when LabelSelectionState::has_selection() is true and the CopyAfterLabels plugin is registered; CopyAfterLabels::on_end_pass subtracts prior CopyText command counts so artwork copies are not misattributed to labels, and re-queues LeftToLabels for the next pass only when no label copied text.
- [labels.rs:run_after_labels]: Deferred Copy/Cut skips execution if no document is active or the active document uid differs from the captured selection; if the selection changed in the meantime, it restores the captured selection to run the command and then restores the newer selection plus any newly created node IDs when an original object was acted on.
- [paste.rs:unclip_chords] and [paste.rs:PasteChord::textless_paste]: unclip_chords restores Event::Copy/Cut to Key::C/Key::X only when held.matches_exact(sc.modifiers) matches a non-copy/cut shortcut; PasteChord::textless_paste fires only on a PASTE_KEYS ([Key::V, Key::Paste]) release with no matching tracked press and no intervening Event::Paste, and resets on WindowFocused(false).
- [presentation.rs:escape_resets_rotation] and [presentation.rs:presentation_step]: Escape resets rotation only when view rotation is nonzero and no popup, modal, transient panel, prior-frame text focus, pointer press/release, ruler-origin drag, or cancelled floating-tool move is active; presentation_step only steps within artboard bounds 0..n.
- [typing.rs:drop_typing_presses] and [typing.rs:is_shortcut_chord]: Ctrl+Alt key presses immediately followed by non-empty Event::Text are dropped so AltGr text does not trigger shortcuts, and is_shortcut_chord excludes Alt chords ((m.command || m.ctrl) && !m.alt).
- [typing.rs:type_text] and [typing.rs:apply_type_event]: Text, IME, unmodified Backspace/Delete, non-command Enter, and editing/clipboard events are processed in arrival order; application text/erase/edit mutations are skipped while an IME composition is active or pending retirement (or under IncomingComposition::Stale / ime::deferred), and Seq::Commit only records an InputMethod receipt when tool_ime_session_matches(view) and tool_typed_text_is_verbatim are both true.

## Side Effects
- [held_tool.rs:choose] and [held_tool.rs:follow]: Mutate app.held_tool, switch active tools via app.select_tool / app.return_to_tool, and call ctx.request_repaint().
- [hold_keys.rs:guard] and [hold_keys.rs:intake]: Strip or retain events in ctx.input_mut, write temporary state to ctx.data_mut, schedule repaints via ctx.request_repaint_after_secs, and invoke shortcuts via super::run_hit and super::run_single_key.
- [labels.rs:watch_label_copies], [labels.rs:leave_to_labels], [labels.rs:run_after_labels], and [labels.rs:CopyAfterLabels]: Register the CopyAfterLabels egui::Plugin on ctx, read/write temporary ctx.data_mut entries, call ctx.request_repaint(), mutate selection via app.session.select, report errors via app.status, and invoke commands via crate::menus::invoke.
- [paste.rs:unclip_chords]: Mutates egui::InputState::events in place to replace Event::Copy / Event::Cut with key events.
- [presentation.rs:presentation_keys] and [presentation.rs:presentation_step]: Filter events out of ctx.input_mut, dispatch engine commands view.presentation and view.goToArtboard via app.run, and report errors via app.status.
- [typing.rs:drop_typing_presses], [typing.rs:keep_marked_text], [typing.rs:type_text], [typing.rs:type_sequence], and [typing.rs:apply_type_event]: Drain and rewrite ctx.input_mut events, mutate app.ime_marked / app.ime_discard / app.ime_compositions, mutate document/tool state via app.session (tool_typed_text, tool_preedit, tool_key, tool_ime_delete_surrounding), update IME tracking via crate::ime, apply character edits via crate::panels::character::apply_type_input and crate::canvas::apply_requests, and report errors via app.status. (No file I/O, network, env vars, globals/atomics, GPU, or process calls occur in any file.)

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
