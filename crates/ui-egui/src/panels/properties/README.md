# crates/ui-egui/src/panels/properties

## Overview
`crates/ui-egui/src/panels/properties` implements three selection-driven sub-sections for the egui Properties panel (and Control panel in the case of vertical alignment) in `vectorcraft-ui-egui`. Each module follows a two-step pattern: a pure query function `shown(&VectorcraftApp) -> Option<Shown>` that inspects the active document selection and computes visibility, shared values, and enablement rules, paired with a rendering function that draws `egui` widgets and dispatches engine/menu commands on user interaction.

Together, these modules expose context-sensitive controls without duplicating document mutation logic in the UI layer: `dynamic_text.rs` manages Block/Dynamic Text mode and word/line gaps for non-threaded area type via `type.dynamicText`; `graph.rs` renders the Graph section with `graph.setType`, `graph.setData`, and conditional `graph.column`/`graph.marker` triggers when a single graph or its series are selected; and `vertical_align.rs` provides the four vertical alignment icon buttons for single-cell, non-threaded area type via `text.areaOptions`.

## Interface
- [dynamic_text.rs:Shown] Crate-visible struct (`on: Option<bool>`, `word_gap: Option<f64>`, `line_gap: Option<f64>`, `enabled: bool`) representing Dynamic Text UI state for selected area type.
- [dynamic_text.rs:shown] `pub(crate) fn shown(app: &VectorcraftApp) -> Option<Shown>` computing Dynamic Text state across selected area-type frames.
- [dynamic_text.rs:rows] `pub(crate) fn rows(app: &mut VectorcraftApp, ui: &mut Ui) -> bool` rendering the Dynamic Text checkbox and conditional Word Gap / Line Gap controls.
- [graph.rs:Shown] Crate-visible struct (`column: bool`, `marker: bool`) indicating whether optional Column… and Marker… graph buttons apply.
- [graph.rs:shown] `pub(crate) fn shown(app: &VectorcraftApp) -> Option<Shown>` resolving whether the selection belongs to a single graph and which series-specific dialogs apply.
- [graph.rs:section] `pub(crate) fn section(app: &mut VectorcraftApp, ui: &mut Ui)` rendering the Properties panel Graph section and trailing divider.
- [vertical_align.rs:Shown] Crate-visible struct (`shared: Option<VerticalAlign>`, `enabled: bool`) representing shared vertical alignment and editability of selected area type.
- [vertical_align.rs:shown] `pub(crate) fn shown(app: &VectorcraftApp) -> Option<Shown>` inspecting selected area-type frames for shared `vertical_align` and thread/grid eligibility.
- [vertical_align.rs:buttons] `pub(crate) fn buttons(app: &mut VectorcraftApp, ui: &mut Ui, size: f32) -> bool` rendering the four vertical alignment icon buttons.

## Invariants
- [dynamic_text.rs:shown] Returns `None` if there is no active session, no `TextKind::Area` node in the selection walk, or any non-area `NodeKind::Text` node is also present (`other`).
- [dynamic_text.rs:shown] Sets `on`, `word_gap`, and `line_gap` to `Some(...)` only when all collected area-type frames share identical values; `enabled` is `true` only if none of the frames belong to a `text_threads` entry with `len() > 1`.
- [dynamic_text.rs:rows] Draws Word Gap and Line Gap spin controls only when `s.on == Some(true)`, and clamps submitted values to `AreaOptions::WORD_GAP` and `AreaOptions::LINE_GAP` bounds.
- [graph.rs:shown] Returns `None` unless an active session has at least one selected object and every selected object resolves via `graph_of` to the exact same `NodeId` with an `extras().graph` spec.
- [graph.rs:shown] Caps series count at `MAX_GRAPH_SERIES` (`spec.rows.iter().map(Vec::len).max().unwrap_or(0).min(MAX_GRAPH_SERIES)`); enables `column` only if the target series list is non-empty and all have `GraphKind::{Column, StackedColumn, Bar, StackedBar}`, and `marker` only if non-empty and all have `GraphKind::{Line, Scatter, Radar}`.
- [graph.rs:series_of] Resolves a series index only from a direct child of `graph` having a non-negative `series_index` (`usize::try_from(i).ok()`), returning `None` for the graph node itself or non-series children.
- [graph.rs:section] Arranges buttons in pairs on one horizontal row only when every button in the pair fits within `w = (full - 6.0) / 2.0` (`widgets::flat_button_fit_width(ui, label, 0.0) <= w`); otherwise renders each button on its own full-width row.
- [vertical_align.rs:shown] Returns `None` when no active session exists or no `TextKind::Area` node is found in selected objects/groups (non-area `NodeKind::Text` nodes are skipped).
- [vertical_align.rs:shown] Sets `shared` to `Some(a)` only when all selected area-type frames share the same `vertical_align`, and `enabled` to `true` only when every frame has `t.area.rows <= 1 && t.area.columns <= 1` and is not in a `text_threads` entry with `len() > 1`.
- [vertical_align.rs:buttons] Marks an alignment button selected only when `s.enabled && s.shared == Some(a)` and enables buttons only when `s.enabled` is `true`.

## Side Effects
- [dynamic_text.rs:run] Mutates `VectorcraftApp` state by dispatching command `"type.dynamicText"` via `app.run(...)` and reporting errors via `app.status(e)`; `[dynamic_text.rs:rows]` mutates `egui::Ui` by drawing checkbox, label, and spin widgets.
- [graph.rs:section] Mutates `VectorcraftApp` state on click by invoking `"graph.setType"`, `"graph.setData"`, `"graph.column"`, and `"graph.marker"` via `crate::menus::invoke(app, id, json!({}))`, and mutates `egui::Ui` by drawing section headers, buttons, and a divider.
- [vertical_align.rs:buttons] Mutates `VectorcraftApp` state on click by dispatching command `"text.areaOptions"` via `app.run(...)` and reporting errors via `app.status(e)`, and mutates `egui::Ui` by drawing four icon buttons. (None of the files perform file I/O, network, environment, global/thread-local, GPU, or process side effects.)

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
