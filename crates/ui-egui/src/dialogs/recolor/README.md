# crates/ui-egui/src/dialogs/recolor

## Overview
Implements the Edit tab and companion proportional color-share bar for the Recolor Artwork dialog:
- **`edit_tab.rs`**: Renders the Edit tab UI (harmony rules dropdown, Link/Unlink toggle, Save Color Group button, display mode toggles between Smooth/Segmented color wheel and Color Bars, Add/Remove Color wheel tools, brightness/saturation wheel-axes toggle, context menus with 7x7 shade/tint grids, Prominent Colors section, color sliders, and color chips) and implements `ThemePickTool` (`CanvasTool`) and `with_theme_pick` for the Color Theme Picker canvas tool.
- **`prominent.rs`**: Implements the `ProminentBar` custom UI component (`craft::ui::contract::Component`) for displaying proportional color-use spans and dragging adjacent boundary edges to rebalance weights (`ProminentPart`, `ProminentBarStyle`, `weights`).

## Interface
- [edit_tab.rs:color_name] `pub(super) fn color_name(row: usize) -> String`
- [edit_tab.rs:show] `pub(super) fn show(ui: &mut Ui, d: &mut Fields, feed: &Feed, rows: &mut Vec<Value>) -> (bool, Option<(usize, bool)>)`
- [edit_tab.rs:theme_pick] `pub(crate) fn theme_pick(picks: &mut Vec<Value>, pick: Value, add: bool)`
- [edit_tab.rs:ThemePickTool] `pub(crate) struct ThemePickTool` (`impl CanvasTool`)
- [edit_tab.rs:with_theme_pick] `pub(crate) fn with_theme_pick(app: &mut VectorcraftApp, run: impl FnOnce(&mut VectorcraftApp, &mut ThemePickTool)) -> bool`
- [prominent.rs:PART] `pub(super) const PART: PartKey = PartKey::new("part")`
- [prominent.rs:EDGE] `pub(super) const EDGE: PartKey = PartKey::new("edge")`
- [prominent.rs:ProminentPart] `pub(super) struct ProminentPart { pub(super) row: usize, pub(super) color: Srgba }`
- [prominent.rs:weights] `pub(super) fn weights(parts: &[ProminentPart], widths: &[f64], rows: usize) -> Vec<f64>`
- [prominent.rs:ProminentBarStyle] `pub(super) struct ProminentBarStyle`
- [prominent.rs:ProminentBar] `pub(super) struct ProminentBar<'a>` (`ProminentBar::new`, `impl Component`)

## Invariants
- [edit_tab.rs:shown_display] `shown_display` defaults to `SMOOTH` (`"smooth"`) unless `d.str("display")` is `SEGMENTED` (`"segmented"`) or `BARS` (`"bars"`).
- [edit_tab.rs:tool_row] When `display == BARS`, the Add/Remove Color tool toggles and the brightness/saturation wheel-axes toggle are disabled (`enabled(on_wheel)`) and tool toggles bind `false`.
- [edit_tab.rs:apply_edits] Wheel edits snapshot `rows` into `d.fields[DRAG]` on `EditEvent::Begin` and restore or rebase against that snapshot only when `start.len() == rows.len()`.
- [edit_tab.rs:show] When `row_menu` returns `Some(choice)`, wheel click/drag processing is skipped for that pass; `MENU_AT` is removed when the menu is closed or a choice is made. While `WHEEL_TOOL` is `ADD` (`"add"`) or `REMOVE` (`"remove"`), wheel marker press selection is suppressed.
- [edit_tab.rs:marker_items] `Set As Base Color` is enabled only when `can_set_base(rows, i)` holds, and `Remove Color` is disabled when `Some(i) == base`.
- [edit_tab.rs:theme_pick] Clears `picks` when `add` is `false` and caps retained entries at `MAX_PICKS` by draining the oldest items from the front.
- [edit_tab.rs:ThemePickTool] `press` returns `ToolAction::Ignored` when `cx.space()` is `None`; `release` emits a pick (`{"at": [x, y]}` or `{"rect": [from.x, from.y, at.x, at.y]}`) only when both `self.from` and `cx.space()` are present.
- [edit_tab.rs:with_theme_pick] Runs only if `app.dialogs()` is `Some` and `RecolorDialog` has `d.fields.bool(THEME_PICKER) == true`; if `RecolorDialog` closes during `run`, neither tool nor picks are written back.
- [prominent.rs:Drag::to] Keeps the sum `pair = a + b` of adjacent parts (`edge`, `edge + 1`) constant and enforces a minimum share of `MIN_PART.min(pair / 2.0)` (`MIN_PART = 0.01`) on each, returning `base` unchanged unless `pair.is_finite() && width > 0.0`.
- [prominent.rs:ProminentBar::update] A `PressPhase::Release` on an edge without a preceding `DragStart` has `Held::drag == None` and commits no width change.
- [prominent.rs:weights] Allocates a zeroed `Vec<f64>` of length `rows` and writes `(width * 10_000.0).round() / 100.0` only for in-bounds `part.row` indices.

## Side Effects
- [edit_tab.rs:show] Mutates `d.fields` (`"rule"`, `"linked"`, `SAVE_GROUP`, `"display"`, `WHEEL_TOOL`, `WHEEL_AXES`, `DRAG`, `"__sel"`, `COMPS`, `MENU_AT`, `WEIGHTS`, `THEME_PICKS`) and `rows` (`Vec<Value>`), and renders egui/craft widgets, context menus, swatch grids, notices, and painted color bar rectangles.
- [edit_tab.rs:ThemePickTool] Mutates internal gesture state (`from`, `to`, `picked`) on pointer events and draws marching-ants rectangles via `cx.marching_ants`.
- [edit_tab.rs:with_theme_pick] Temporarily takes `RecolorDialog::theme_tool` via `std::mem::take`, runs `run(app, &mut tool)`, appends picked items via `theme_pick`, and restores `d.theme_tool`.
- [prominent.rs:ProminentBar] Mutates `Held::drag` in component memory, triggers `EditResponse` transitions (`cx.begin()`, `cx.propose(..)`, `cx.commit()`), registers pointer parts/tooltips/cursors (`PART.at(n)`, `EDGE.at(k)`), populates `Access` nodes (`Role::GRAPHICS_OBJECT`), and draws filled spans/stroked borders or accent lines onto `PaintUi`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
