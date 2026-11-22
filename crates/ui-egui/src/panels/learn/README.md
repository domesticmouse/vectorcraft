# crates/ui-egui/src/panels/learn

## Overview
The `crates/ui-egui/src/panels/learn` directory provides the backing data, learner progress tracking, practice SVG samples, and tool-highlighting logic for the Learn panel. `catalog.rs` defines the static skill and tutorial hierarchy (`SKILLS`) along with lookup helpers and step-text parsing for bracketed tool references, while `samples.rs` embeds minimal inline SVG documents keyed by tutorial id (`SAMPLES`) for opening practice art.

`progress.rs` tracks completed steps and finished tutorials in `Progress` with lenient, bounded JSON deserialization that discards unknown tutorial ids and out-of-bounds step indices. `locate.rs` implements the `learn.locateTool` action and transient UI highlight lifecycle (`Locate`, `find`, `mark`, `tidy`), locating a requested tool across the main toolbar, custom toolbars, or the All Tools drawer, painting a timed selection-colored outline in egui, and clearing it on timeout, Escape, or invisibility.

## Interface
- [catalog.rs:Step]
- [catalog.rs:Step::tool_name]
- [catalog.rs:Step::plain]
- [catalog.rs:Tutorial]
- [catalog.rs:Skill]
- [catalog.rs:SKILLS]
- [catalog.rs:skill]
- [catalog.rs:tutorial]
- [catalog.rs:next]
- [locate.rs:LIFETIME]
- [locate.rs:MARK_WIDTH]
- [locate.rs:Target]
- [locate.rs:Locate]
- [locate.rs:wanted]
- [locate.rs:wanted_in_drawer]
- [locate.rs:scroll_once]
- [locate.rs:reveal_once]
- [locate.rs:raise_once]
- [locate.rs:unmarked]
- [locate.rs:mark]
- [locate.rs:outline]
- [locate.rs:tidy]
- [locate.rs:locate_tool]
- [locate.rs:Found]
- [locate.rs:find]
- [progress.rs:Progress]
- [progress.rs:Progress::is_empty]
- [progress.rs:Progress::is_finished]
- [progress.rs:Progress::completed_steps]
- [progress.rs:Progress::step_done]
- [progress.rs:Progress::mark]
- [progress.rs:Progress::finish]
- [progress.rs:Progress::done]
- [samples.rs:MAX_SAMPLE_BYTES]
- [samples.rs:SAMPLES]
- [samples.rs:sample]

## Invariants
- [catalog.rs:Step::tool_name] returns None unless self.tool is Some and self.text contains a '[' followed by ']'.
- [catalog.rs:next] returns None when the tutorial id is unknown or is the last tutorial in its skill.
- [locate.rs:LIFETIME] and [locate.rs:mark] expire an active Locate mark by setting app.ui.learn_locate = None once now - since >= 3.0 seconds.
- [locate.rs:UNSEEN] and [locate.rs:tidy] clear app.ui.learn_locate to None immediately when an Escape Key event appears in egui raw events or after the mark fails to draw for more than UNSEEN (3) passes.
- [locate.rs:scroll_once], [locate.rs:reveal_once], and [locate.rs:raise_once] use std::mem::replace(..., true) so each returns true at most once per Locate.
- [locate.rs:locate_tool] rejects missing, null, non-string, or unknown tool ids (via vectorcraft_tools::tool_info) with Err without mutating app.
- [locate.rs:find] returns Err when app.ui.screen_mode >= 3 or when app.ui.tab_hid.is_some() && !app.ui.toolbar, and otherwise resolves Tools/Custom/AllTools deterministically without opening or showing UI.
- [locate.rs:wanted_in_drawer] only matches when target == Target::AllTools, ui.tools_drawer is true, and ui.drawer_toolbar is None.
- [progress.rs:Progress::finish] keeps finished tutorial ids unique and removes any per-step entry for that id from steps.
- [progress.rs:Progress::mark] keeps step indexes sorted and unique per tutorial via binary_search and removes the tutorial key from steps when empty.
- [progress.rs:Progress::from_value] and [progress.rs:MAX_READ] bound deserialized finished/steps maps and step arrays to MAX_READ (1024) entries, skip unknown tutorial ids, skip steps for already-finished tutorials, and discard out-of-range step indexes (>= tutorial.steps.len()).
- [samples.rs:MAX_SAMPLE_BYTES] specifies a 16 KiB (16 * 1024) per-sample size constant; [samples.rs:SAMPLES] holds static inline SVGs keyed by tutorial id.

## Side Effects
- [locate.rs:locate_tool] and [locate.rs:start] mutate app.ui.learn_locate, clear app.ui.flyout, may close app.ui.tools_drawer when replacing an AllTools locate, may set app.ui.toolbar = true for Target::Tools, and may execute app.run("window.editToolbar", json!({"open": true})) for Target::AllTools.
- [locate.rs:mark] and [locate.rs:outline] draw a clipped rounded-rectangle outline onto the egui layer painter and schedule a repaint via ctx.request_repaint_after_secs.
- [locate.rs:tidy], [locate.rs:scroll_once], [locate.rs:reveal_once], and [locate.rs:raise_once] mutate UiState / Locate tracking flags.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
