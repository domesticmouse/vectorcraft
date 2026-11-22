# crates/ui-egui/src/toolbar

## Overview
The `crates/ui-egui/src/toolbar` directory (containing `card.rs`) implements rich hover tool cards for toolbar buttons in the egui frontend. When enabled via `CardPrefs::on` and a tool has a description in `vectorcraft_tools::catalog::tool_description`, hovering over a toolbar or flyout button replaces the standard one-line tooltip with a non-interactive card displaying the tool icon, formatted label/shortcut, translated description, and action hint lines parsed from `crate::chrome::tool_hint`.

Architecturally, `card.rs` guards card visibility and placement around egui's multi-pass layout and input state so cards never intercept clicks or obscure active buttons or flyouts. It tracks runtime preferences and per-button suppression in `egui::Context` temporary data, coordinates with sibling toolbar state (`super::flyout_open_pass_id`, `super::BAR`, `super::tip`, and `"flyout-anchor"` / `"tool-flyout"` rects), and falls back cleanly to standard `egui::Response::on_hover_text` tooltips when cards are disabled, undocumented, or lack screen space.

## Interface
- [card.rs:WIDTH] pub(super) const WIDTH: f32 = 260.0
- [card.rs:ICON] pub(super) const ICON: f32 = 32.0
- [card.rs:CardPrefs] pub(crate) struct CardPrefs { pub on: bool, pub animated_zoom: bool }
- [card.rs:set_prefs] pub(crate) fn set_prefs(ctx: &Context, prefs: CardPrefs)
- [card.rs:Side] pub(crate) enum Side { Beside, Below, Row }
- [card.rs:hover] pub(crate) fn hover(resp: Response, tool: &ToolInfo, side: Side, tip: Option<String>) -> Response
- [card.rs:lines] pub(crate) fn lines(tool: &str, animated_zoom: bool) -> Vec<Vec<(String, bool)>>

## Invariants
- [card.rs:hover] Cards require prefs.on, (side == Side::Row || !flyout_drawn(&ctx)), and Some(description) from vectorcraft_tools::catalog::tool_description(tool.id); otherwise hover falls back to tip via resp.on_hover_text(tip) or returns resp unchanged.
- [card.rs:hover] If !pointer_on(&ctx, &resp), forget_quiet is called and when description.is_some() hover returns resp early without measuring placement or showing a card/tooltip.
- [card.rs:placement] Card placement returns None unless available screen margin from ctx.content_rect() is at least ROOM (WIDTH + 20.0 = 280.0) horizontally (with gap = GAP = 4.0, or GAP + super::BAR for Side::Row on the right) or at least height(tool.id, prefs.animated_zoom) vertically with GAP = 4.0.
- [card.rs:placement] Side::Row restricts placement to left if flyout_opens_left(ctx) is true, or right with gap GAP + super::BAR otherwise, preventing overlap with the flyout opener or grab bar.
- [card.rs:flyout_drawn] A flyout is considered drawn when super::flyout_open_pass_id() temp data p satisfies p.saturating_add(1) >= ctx.cumulative_pass_nr().
- [card.rs:quiet] A card stays hidden when !pointer_on, any pointer button is down/pressed/released, any modifier is held, or ctx.input raw.events contains Key { pressed: true, .. }, Text, MouseWheel, ModifiersChanged, Zoom, or Rotate; once triggered, quiet_id() keeps the card suppressed for resp.id until pointer_on becomes false.
- [card.rs:card] Card layout constrains width via ui.set_max_width(WIDTH), allocates the icon with Sense::hover() (no clickable widgets), and splits tool_hint segments into lines at '|' in [card.rs:lines].

## Side Effects
- [card.rs:set_prefs] Writes CardPrefs into egui::Context temporary data under prefs_id().
- [card.rs:quiet] Writes resp.id into egui::Context temporary data under quiet_id() when input activity suppresses an active card.
- [card.rs:forget_quiet] Removes quiet_id() from egui::Context temporary data when the pointer leaves the button.
- [card.rs:hover] Displays an egui::Tooltip popup and paints the card contents via [card.rs:card] and crate::icons::paint (no file, network, process, or OS-level side effects).

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
