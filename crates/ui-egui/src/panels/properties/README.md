# crates/ui-egui/src/panels/properties

## Overview
`crates/ui-egui/src/panels/properties` implements the selection- and context-driven sections for the egui Properties panel (and shared Control panel widgets such as vertical alignment) in `vectorcraft-ui-egui`. Across its nine modules, pure query helpers inspect the active document and selection state to compute visibility, shared values, and enablement rules, while rendering functions draw `egui` / `craft::ui` widgets (including memoized `MemoView` document sections) and dispatch engine or menu commands on user interaction without duplicating document mutation logic in the UI layer:
- `appearance_section.rs`: Renders Fill/Stroke/Stroke Width (`fill_stroke_rows`), Opacity, Effects list and single-effect removal, conditional Width Profile, and Global Edit actions/options popover (`global_edit_row`, `global_edit_popover`, `global_edit_count`).
- `artboard_sections.rs`: Renders artboard selection, name, dimensions/preset/orientation selector (`artboard_size_row`, `artboard_size_controls`, `artboard_presets`), fill/color picker, and rearrange/add/delete controls.
- `document_sections.rs`: Renders memoized Document (units, edit artboards, rearrange), Rulers & Grids, Guides, Preferences (keyboard increment, scale strokes/effects), and Quick Actions sections.
- `dynamic_text.rs`: Manages Block/Dynamic Text mode and word/line gaps for non-threaded area type via `type.dynamicText`.
- `graph.rs`: Renders the Graph section with `graph.setType`, `graph.setData`, and conditional `graph.column`/`graph.marker` triggers when a single graph or its series are selected.
- `object_sections.rs`: Renders image link/embed metadata (`image_section`), Image Trace preset/view/expand/release controls (`trace_section`), and Objects on Path pivot/rotate/detach controls (`selected_objects_on_path`, `objects_on_path_section`).
- `transform_section.rs`: Renders object Transform fields, flip buttons, More Options (`scaleCorners`/`scaleStrokes`) popover, Direct Selection corner-radius controls (`corner_rows`), and guide coordinates (`guide_sections`).
- `type_sections.rs`: Renders Character and Paragraph sections for selected text objects (`type_sections`), delegating to character, paragraph, vertical alignment, and dynamic text helpers.
- `vertical_align.rs`: Provides the four vertical alignment icon buttons for single-cell, non-threaded area type via `text.areaOptions`.

## Interface
- [appearance_section.rs:appearance_section] `pub(super) fn appearance_section(app: &mut VectorcraftApp, ui: &mut Ui)`
- [appearance_section.rs:fill_stroke_rows] `pub(super) fn fill_stroke_rows(app: &mut VectorcraftApp, ui: &mut Ui)`
- [appearance_section.rs:global_edit_row] `pub(super) fn global_edit_row(app: &mut VectorcraftApp, ui: &mut Ui)`
- [appearance_section.rs:global_edit_popover] `pub(crate) fn global_edit_popover(app: &mut VectorcraftApp, ui: &mut Ui, opener: &Response, open: &mut bool)`
- [appearance_section.rs:global_edit_options] `pub(crate) fn global_edit_options(app: &mut VectorcraftApp, ui: &mut Ui)`
- [appearance_section.rs:global_edit_results] `pub(crate) fn global_edit_results(n: usize) -> String`
- [appearance_section.rs:GlobalEditKey] `pub(crate) type GlobalEditKey = (u64, u64, globaledit::Options, Option<u64>);`
- [appearance_section.rs:global_edit_count] `pub(crate) fn global_edit_count(app: &mut VectorcraftApp) -> usize`
- [artboard_sections.rs:artboard_sections] `pub(super) fn artboard_sections(app: &mut VectorcraftApp, ui: &mut Ui)`
- [artboard_sections.rs:rearrange_button] `pub(super) fn rearrange_button(ui: &mut Ui, artboards: usize)`
- [artboard_sections.rs:artboard_size_row] `pub(crate) fn artboard_size_row(app: &mut VectorcraftApp, ui: &mut Ui, i: usize, w: f64, h: f64)`
- [artboard_sections.rs:ArtboardSizeChoice] `pub(crate) enum ArtboardSizeChoice { Preset(f64, f64), Orientation(bool) }` with `pub(crate) fn size_for(self, w: f64, h: f64) -> Option<(f64, f64)>`
- [artboard_sections.rs:artboard_presets] `pub(crate) fn artboard_presets(app: &VectorcraftApp) -> Vec<(&'static str, Vec<newdoc::DocSettings>)>`
- [artboard_sections.rs:artboard_size_controls] `pub(crate) fn artboard_size_controls(ui: &mut Ui, presets: &[(&'static str, Vec<newdoc::DocSettings>)], w: f64, h: f64, fits: Option<[bool; 2]>) -> (Option<ArtboardSizeChoice>, Option<bool>)`
- [document_sections.rs:document_sections] `pub(super) fn document_sections(app: &mut VectorcraftApp, ui: &mut Ui)`
- [dynamic_text.rs:Shown] `pub(crate) struct Shown { pub(crate) on: Option<bool>, pub(crate) word_gap: Option<f64>, pub(crate) line_gap: Option<f64>, pub(crate) enabled: bool }`
- [dynamic_text.rs:shown] `pub(crate) fn shown(app: &VectorcraftApp) -> Option<Shown>`
- [dynamic_text.rs:rows] `pub(crate) fn rows(app: &mut VectorcraftApp, ui: &mut Ui) -> bool`
- [graph.rs:Shown] `pub(crate) struct Shown { pub(crate) column: bool, pub(crate) marker: bool }`
- [graph.rs:shown] `pub(crate) fn shown(app: &VectorcraftApp) -> Option<Shown>`
- [graph.rs:section] `pub(crate) fn section(app: &mut VectorcraftApp, ui: &mut Ui)`
- [object_sections.rs:HALVES] `pub(super) const HALVES: [ColumnWidth; 2]`
- [object_sections.rs:image_section] `pub(super) fn image_section(app: &mut VectorcraftApp, ui: &mut Ui)`
- [object_sections.rs:trace_section] `pub(super) fn trace_section(app: &mut VectorcraftApp, ui: &mut Ui, preset: &str, view: vectorcraft_doc::TraceView)`
- [object_sections.rs:ObjectsOnPathSelection] `pub(super) struct ObjectsOnPathSelection { ids: Vec<u64>, pivot: Option<u8>, rotate: Option<f64>, detachable: bool }`
- [object_sections.rs:selected_objects_on_path] `pub(super) fn selected_objects_on_path(app: &VectorcraftApp) -> Option<ObjectsOnPathSelection>`
- [object_sections.rs:objects_on_path_section] `pub(super) fn objects_on_path_section(app: &mut VectorcraftApp, ui: &mut Ui, oop: &ObjectsOnPathSelection)`
- [transform_section.rs:transform_section] `pub fn transform_section(app: &mut VectorcraftApp, ui: &mut Ui)`
- [transform_section.rs:corner_rows] `pub(super) fn corner_rows(app: &mut VectorcraftApp, ui: &mut Ui)`
- [transform_section.rs:guide_sections] `pub(super) fn guide_sections(app: &mut VectorcraftApp, ui: &mut Ui, guides: (Option<f64>, Option<f64>))`
- [type_sections.rs:type_sections] `pub fn type_sections(app: &mut VectorcraftApp, ui: &mut Ui)`
- [vertical_align.rs:Shown] `pub(crate) struct Shown { pub(crate) shared: Option<VerticalAlign>, pub(crate) enabled: bool }`
- [vertical_align.rs:shown] `pub(crate) fn shown(app: &VectorcraftApp) -> Option<Shown>`
- [vertical_align.rs:buttons] `pub(crate) fn buttons(app: &mut VectorcraftApp, ui: &mut Ui) -> bool`

## Invariants
- [appearance_section.rs:opacity_row] [appearance_section.rs:effects_row] [appearance_section.rs:effect_delete] Bounds the Opacity `NumberField` to `0.0..=100.0` (0 decimals), enables adding/editing effects only when `st.selection.symbol_part.is_none()`, collects per-node effects only when `panels::selection_len(app) == 1`, and renders nothing for 0 effects, a single `effect.remove` row for 1 effect, or an Appearance panel link for >1 effects.
- [appearance_section.rs:edited_strokes_profiled] [appearance_section.rs:width_profile_row] Returns `false` when text editing or paint tools are active (`tool_paints(true)`), caches per `(st.uid, st.revision, app.session.appearance_item())`, and hides the Width Profile row unless `tool_id() == "width"`, the profile is non-uniform, or `edited_strokes_profiled(app)` is true.
- [appearance_section.rs:global_edit_row] [appearance_section.rs:global_edit_popover] [appearance_section.rs:global_edit_count] Omits the Global Edit row when `!crate::menus::enabled(app, "select.globalEdit")`, disables Global Edit Options while Global Edit is active, forces `*open = false` when `d.global_edit.is_some()`, and includes `Some(id.0)` in `GlobalEditKey` only when a single object is selected.
- [artboard_sections.rs:artboard_sections] [artboard_sections.rs:rearrange_button] Skips `artboard.setProps` when the trimmed artboard name is empty or unchanged, disables Delete Artboard unless `n > 1 && !artboards::deletable(app, n).is_empty()`, and disables Rearrange All when `artboards <= 1`.
- [artboard_sections.rs:artboard_presets] [artboard_sections.rs:artboard_size_controls] [artboard_sections.rs:ArtboardSizeChoice::size_for] Excludes the `"Recent"` category and empty categories; keeps square or same-orientation presets unswapped while transposing mismatched orientations; matches preset dimensions within `< 0.01` pt on both axes (else `"Custom"`); and returns `None` from `Orientation(landscape)` for square or matching-orientation artboards.
- [document_sections.rs:document_sections] [document_sections.rs:memoized] [document_sections.rs:PreferencesProps] Reads `general_unit()` and `general_lengths(app)` after committing `document.setUnits` so unit changes update in the same frame; runs `MemoView` with `.shown_out_of_view()` (except in `#[cfg(test)]` when `shown_directly()` holds); and bounds Keyboard Increment to `0.001..=1296.0`.
- [dynamic_text.rs:shown] [dynamic_text.rs:rows] Returns `None` if there is no active session, no `TextKind::Area` node in selected subtrees, or any non-area `NodeKind::Text` node is present; exposes `on`, `word_gap`, and `line_gap` only when all collected area frames agree; enables editing only when no frame is in a `text_threads` entry with `len() > 1`; shows Word/Line Gap controls only when `s.on == Some(true)` and clamps to `AreaOptions::WORD_GAP` / `AreaOptions::LINE_GAP`.
- [graph.rs:shown] Returns `None` unless an active session has selected objects resolving via `graph_of` to the exact same `NodeId` with `extras().graph`; caps series count at `MAX_GRAPH_SERIES`; enables `column` only for non-empty `Column`/`StackedColumn`/`Bar`/`StackedBar` series and `marker` only for non-empty `Line`/`Scatter`/`Radar` series.
- [object_sections.rs:image_section] [object_sections.rs:selected_objects_on_path] [object_sections.rs:objects_on_path_section] Returns early from `image_section` when `selected_image_info(app)` is `None` or lacks a `u64` `"id"`; requires every selected object to carry `extras().objects_on_path`, sharing `pivot`/`rotate` only when identical and enabling Detach only for a single group whose `selection.on_path_member` belongs to it with both editable; bounds Rotate to `-360.0..=f64::INFINITY` and skips unchanged updates.
- [transform_section.rs:transform_section] [transform_section.rs:corner_rows] Shows `"No Selection"` when `app.selection_box()` is `None`; shows `corner_rows` only when `tool_id() == "directSelection"`, `picked_corners(app)` is `Some`, and either a single `Rectangle`/`Polygon` is selected (`own_rows`, showing only `corners_link`) or a selected node has non-empty partial corners; clamps submitted corner radii with `r.max(0.0)`.
- [type_sections.rs:type_sections] Shows `"Select a text object"` and returns early if `first_selected(app)` is not `NodeKind::Text(_)`, and skips Character/Paragraph sections when `character::text_style(app)` is `None`.
- [vertical_align.rs:shown] Returns `None` when no active session exists or no `TextKind::Area` node is found in selected subtrees; sets `shared` only when all selected area frames agree on `vertical_align`; sets `enabled` only when every frame has `rows <= 1`, `columns <= 1`, and is not in a `text_threads` entry with `len() > 1`.

## Side Effects
- [appearance_section.rs:panel_button] [appearance_section.rs:opacity_row] [appearance_section.rs:effect_delete] [appearance_section.rs:global_edit_options] [appearance_section.rs:global_edit_count] Dispatch `"window.panel.activate"`, `"object.setProps"`, `"effect.remove"`, and `"select.globalEditOptions"` commands; write caches to `app.ui.properties_panel.edited_profiled`, `app.ui.properties_panel.global_edit_open`, and `app.canvas.global_edit_count`.
- [artboard_sections.rs:artboard_sections] [artboard_sections.rs:artboard_size_row] [artboard_sections.rs:artboard_fill_row] Dispatch `"artboard.setProps"`, `"tool.options"`, `"tool.select"`, `"ui.menuDialog"`, and `"ui.colorPicker"`, and invoke `artboards::{add_new, delete_selected, set_props}`.
- [document_sections.rs:document_sections] Dispatches `"document.setUnits"`, `"view.snapToPoint"`, `"view.snapToGrid"`, `"prefs.set"` (`keyboardIncrement`), `"file.documentSetup"`, `"edit.preferences"`, and view toggle commands, and calls `transform::set_pref(app, "scaleStrokes", on)`.
- [dynamic_text.rs:run] Dispatches `"type.dynamicText"` via `app.run` and reports errors via `app.status`.
- [graph.rs:section] Invokes `"graph.setType"`, `"graph.setData"`, `"graph.column"`, and `"graph.marker"` via `crate::menus::invoke`.
- [object_sections.rs:image_section] [object_sections.rs:trace_section] [object_sections.rs:objects_on_path_section] Trigger `LinkAction::run`, `links::replace`, `window.panel.activate`, `image_trace::open_settings`, `"imageTrace.expand"`, `"imageTrace.release"`, `"object.objectsOnPath.options"`, and `"object.objectsOnPath.detach"`, reporting errors via `app.status`.
- [transform_section.rs:transform_section] [transform_section.rs:more_options] [transform_section.rs:corner_rows] Dispatch `"ui.transform.flipHorizontal"`, `"ui.transform.flipVertical"`, `transform::set_pref` (`"scaleCorners"`, `"scaleStrokes"`), and `panels::set_picked_corners`, and mutate `app.ui.properties_panel.more_options_open`.
- [vertical_align.rs:buttons] Dispatches `"text.areaOptions"` via `app.run` and reports errors via `app.status`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
