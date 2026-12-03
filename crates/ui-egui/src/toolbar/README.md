# crates/ui-egui/src/toolbar

## Overview
The `crates/ui-egui/src/toolbar` directory (containing `card.rs`) implements rich hover tool cards for toolbar buttons in `vectorcraft-ui-egui`. When `show_tool_cards` and `show_tool_tips` are both enabled and a tool provides a description via `vectorcraft_tools::catalog::tool_description`, `Cards` implements `craft::ui::rails::ToolTips<String>` so the tool rail replaces the standard one-line tooltip with a card showing the tool's icon, label/shortcut, translated description, and action hint lines parsed from `crate::chrome::tool_hint`.

Card placement, hover timing, and dismissal are handled by `craft::ui::rails::ToolTips`; `card.rs` determines eligibility from preferences and renders the card contents.

## Interface
- [card.rs:Cards] `pub(crate) struct Cards` with `pub(crate) fn new(app: &VectorcraftApp) -> Self` and `impl ToolTips<String> for Cards` (`has`, `show`)
- [card.rs:lines] `pub(crate) fn lines(tool: &str, animated_zoom: bool) -> Vec<Vec<(String, bool)>>`

## Invariants
- [card.rs:Cards::new] Enables cards (`on`) only when both `prefs.show_tool_cards` and `prefs.show_tool_tips` are `true`, copying preferences and `crate::canvas::animated_zoom(prefs)` once per pass.
- [card.rs:Cards::has] Returns `true` only when `self.on && tool_description(tool).is_some()`.
- [card.rs:Cards::show] Renders the card only when both `vectorcraft_tools::tool_info(tool)` and `tool_description(info.id)` return `Some`.
- [card.rs:card] Emits a `Divider::horizontal()` only when `lines` is non-empty, and renders bold hint segments using `Span::strong()`.
- [card.rs:lines] Splits non-bold `crate::chrome::tool_hint` text segments at `'|'`, trimming leading whitespace at the start of a line and trailing whitespace before `'|'`, while omitting empty non-bold segments.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
