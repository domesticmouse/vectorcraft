# crates/ui-egui/src/panels/learn

## Overview
The `crates/ui-egui/src/panels/learn` directory provides the backing data, learner progress tracking, practice SVG samples, and tool-highlighting state for the Learn panel. `catalog.rs` defines the static skill and tutorial hierarchy (`SKILLS`) along with lookup helpers and step-text parsing for bracketed tool references, while `samples.rs` embeds minimal inline SVG documents keyed by tutorial id (`SAMPLES`) for opening practice art.

`progress.rs` tracks completed steps and finished tutorials in `Progress` with lenient, bounded JSON deserialization that discards unknown tutorial ids and out-of-bounds step indices. `locate.rs` implements the `learn.locateTool` command and transient locate lifecycle (`Locate`, `Home`, `wanted`, `take_reveal`, `tidy`, `find`), resolving where a requested tool lives across the main toolbar, custom toolbars, torn-off strips, or the All Tools drawer and coordinating reveal/expiry across frames.

## Interface
- [catalog.rs:Step] `pub struct Step { pub text: &'static str, pub tool: Option<&'static str>, pub command: Option<&'static str> }`
- [catalog.rs:Step::tool_name] `pub fn tool_name(&self) -> Option<(&'static str, &'static str, &'static str)>`
- [catalog.rs:Step::plain] `pub fn plain(&self) -> String`
- [catalog.rs:Tutorial] `pub struct Tutorial { pub id: &'static str, pub title: &'static str, pub steps: &'static [Step] }`
- [catalog.rs:Skill] `pub struct Skill { pub id: &'static str, pub title: &'static str, pub tutorials: &'static [Tutorial] }`
- [catalog.rs:SKILLS] `pub const SKILLS: &[Skill]`
- [catalog.rs:skill] `pub fn skill(id: &str) -> Option<&'static Skill>`
- [catalog.rs:tutorial] `pub fn tutorial(id: &str) -> Option<(&'static Skill, &'static Tutorial)>`
- [catalog.rs:next] `pub fn next(id: &str) -> Option<&'static Tutorial>`
- [locate.rs:LIFETIME] `pub const LIFETIME: f64 = 3.0`
- [locate.rs:Target] `pub enum Target { Tools, Custom(String), AllTools }`
- [locate.rs:Locate] `pub struct Locate { pub tool: &'static str, pub target: Target, .. }`
- [locate.rs:Home] `pub(crate) enum Home<'a> { Rail(&'a Owner), Drawer }`
- [locate.rs:wanted] `pub(crate) fn wanted(ui: &UiState, home: &Home) -> Option<String>`
- [locate.rs:take_reveal] `pub(crate) fn take_reveal(ui: &mut UiState, home: &Home, holds: impl Fn(&str) -> bool) -> Option<String>`
- [locate.rs:tidy] `pub(crate) fn tidy(app: &mut VectorcraftApp, ctx: &Context)`
- [locate.rs:locate_tool] `pub(crate) fn locate_tool(app: &mut VectorcraftApp, p: &Value) -> Result<Value, String>`
- [locate.rs:Found] `pub(crate) struct Found { pub target: Target, pub location: &'static str, pub shown: Option<&'static str>, pub panel: Option<String> }`
- [locate.rs:find] `pub(crate) fn find(app: &VectorcraftApp, tool: &'static str, shown_first: bool) -> Result<Found, &'static str>`
- [progress.rs:Progress] `pub struct Progress { pub finished: Vec<&'static str>, pub steps: BTreeMap<&'static str, Vec<usize>> }`
- [progress.rs:Progress::is_empty] `pub fn is_empty(&self) -> bool`
- [progress.rs:Progress::is_finished] `pub fn is_finished(&self, id: &str) -> bool`
- [progress.rs:Progress::completed_steps] `pub fn completed_steps(&self, tutorial: &catalog::Tutorial) -> Vec<usize>`
- [progress.rs:Progress::step_done] `pub fn step_done(&self, tutorial: &catalog::Tutorial, step: usize) -> bool`
- [progress.rs:Progress::mark] `pub fn mark(&mut self, id: &'static str, step: usize, complete: bool)`
- [progress.rs:Progress::finish] `pub fn finish(&mut self, id: &'static str)`
- [progress.rs:Progress::done] `pub fn done(&self, skill: &catalog::Skill) -> usize`
- [samples.rs:MAX_SAMPLE_BYTES] `pub const MAX_SAMPLE_BYTES: usize = 16 * 1024`
- [samples.rs:SAMPLES] `pub const SAMPLES: &[(&str, &str)]`
- [samples.rs:sample] `pub fn sample(id: &str) -> Option<&'static str>`

## Invariants
- [catalog.rs:Step::tool_name] Returns `None` unless `self.tool` is `Some` and `self.text` contains a `'['` followed by `']'`.
- [catalog.rs:next] Returns `None` when the tutorial id is unknown or is the last tutorial in its skill.
- [locate.rs:LIFETIME] [locate.rs:tidy] Expire an active `Locate` mark by setting `app.ui.learn_locate = None` once `now - started >= LIFETIME` (3.0 seconds), immediately when `keys::with_window_intents` takes `Intent::Cancel` (Escape), or when `l.target == Target::AllTools && (!app.ui.tools_drawer || app.ui.drawer_toolbar.is_some())`.
- [locate.rs:wanted] Matches `(Target::Tools, Home::Rail)` when `base(owner)` is `Owner::Tools`, `(Target::Custom(name), Home::Rail)` when `custom_toolbars::find(ui, name)` matches `Owner::Toolbar(id)`, and `(Target::AllTools, Home::Drawer)` only when `ui.tools_drawer && ui.drawer_toolbar.is_none()`.
- [locate.rs:take_reveal] Uses `std::mem::replace(&mut l.reveal, false)` only when `wanted(ui, home)` matches and `holds(&tool)` is true, so the reveal request is consumed at most once per locate by the rail or drawer containing the tool.
- [locate.rs:locate_tool] Rejects missing, null, non-string, or unknown tool ids (`vectorcraft_tools::tool_info`) with `Err` without mutating `app`, and returns `Ok` with `location: "unavailable"` when `find` returns `Err`.
- [locate.rs:find] Returns `Err` when `app.ui.screen_mode >= 3` or `crate::panel_docking::tab_hidden(app)` is true, and otherwise resolves `Tools` (toolbar/flyout/strip), visible `custom_toolbars`, or `AllTools` deterministically without opening or showing UI.
- [progress.rs:Progress::finish] Keeps finished tutorial ids unique and removes any per-step entry for that id from `steps`.
- [progress.rs:Progress::mark] Keeps step indexes sorted and unique per tutorial via `binary_search` and removes the tutorial key from `steps` when empty.
- [progress.rs:Progress::from_value] [progress.rs:MAX_READ] Bound deserialized `finished`/`steps` maps and step arrays to `MAX_READ` (1024) entries, skip unknown tutorial ids, skip steps for already-finished tutorials, and discard out-of-range step indexes (`>= tutorial.steps.len()`).
- [samples.rs:MAX_SAMPLE_BYTES] Specifies a 16 KiB (`16 * 1024`) per-sample size constant; [samples.rs:SAMPLES] holds static inline SVGs keyed by tutorial id.

## Side Effects
- [locate.rs:locate_tool] [locate.rs:start] Mutate `app.ui.learn_locate`, may close `app.ui.tools_drawer` when replacing an earlier `Target::AllTools` locate, may call `crate::toolbar::set_shown(app, true)` for `Target::Tools`, may call `crate::panel_docking::reveal_panel`, and may execute `app.run("window.editToolbar", json!({"open": true}))` for `Target::AllTools`.
- [locate.rs:tidy] Clears `app.ui.learn_locate` on cancel, drawer close, or timeout, sets `l.started` on first pass, and schedules a repaint via `ctx.request_repaint_after_secs`.
- [locate.rs:take_reveal] Clears `l.reveal` on `UiState::learn_locate` when taken.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
