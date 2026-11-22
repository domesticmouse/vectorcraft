# crates/ui-egui/src/addons/color

## Overview
The `crates/ui-egui/src/addons/color` directory implements the egui dialog interfaces for color add-on commands in Vectorcraft. Each module defines a `DialogSpec` constant, initial field values, UI form layout, and confirmation handler that translates dialog state into engine command executions.

`legend.rs` provides the "Create Swatch Legend" dialog (`addon.color.swatchLegend`), allowing users to configure grid columns, chip size, spacing gap, displayed color model labels, and whether to restrict output to swatches currently selected in the Swatches panel, with live canvas preview support. `nearest.rs` provides the "Find Nearest Swatch" dialog (`addon.color.applyNearestSwatch`), querying `addon.color.nearestSwatch` against a chosen swatch library for the active selection's fills and strokes, displaying up to three closest swatch matches with ΔE values, and applying the nearest swatch on confirmation.

## Interface
- [legend.rs:COMMAND] pub const COMMAND: &str = "addon.color.swatchLegend"
- [legend.rs:KIND] pub const KIND: &str = "swatchLegend"
- [legend.rs:VALUES] pub const VALUES: [(&str, &str); 5] mapping command value keys ("hex", "rgb", "cmyk", "lab", "gray") to UI labels
- [legend.rs:fields] pub(crate) fn fields() -> Value returning default dialog fields (columns: 4, size: 72, gap: 12, selectedOnly: false)
- [legend.rs:SPEC] pub(crate) const SPEC: DialogSpec defining the "Create Swatch Legend" dialog (preview: true, min_width: 300.0)
- [legend.rs:params] pub(crate) fn params(d: &Dialog) -> Value building command parameters from dialog state
- [nearest.rs:COMMAND] pub const COMMAND: &str = "addon.color.applyNearestSwatch"
- [nearest.rs:KIND] pub const KIND: &str = "nearestSwatch"
- [nearest.rs:fields] pub(crate) fn fields() -> Value returning default dialog fields (library: DOCUMENT_SWATCHES, fill: true, stroke: true)
- [nearest.rs:SPEC] pub(crate) const SPEC: DialogSpec defining the "Find Nearest Swatch" dialog (ok: Some("Apply"), min_width: 340.0)

## Invariants
- [legend.rs:body] Bounds UI inputs to 1.0..=50.0 (rounded) for columns, 8.0..=1000.0 for size, and 0.0..=1000.0 for gap
- [legend.rs:params] Defaults columns to 4.0 (rounded), size to 72.0, and gap to 12.0; omits "values" when empty and omits "names" unless selectedOnly is true and "names" is a non-empty array
- [legend.rs:body] Resets selectedOnly to false when selected_swatches returns an empty list
- [legend.rs:selected_swatches] Filters Swatches panel selection to swatches with w.paint.color().is_some()
- [legend.rs:confirm] Returns Result<Value, String> via form::commit_preview
- [nearest.rs:SPEC] Enables the Apply button only when app.session.active() has a non-empty selection
- [nearest.rs:body] Queries at most MATCHES (3) matches per colour, skips querying when selection is empty or no document is active, and caps the results ScrollArea at max_height(280.0)
- [nearest.rs:chip_label] Falls back to Color::default() via unwrap_or_default() if Color::from_hex fails
- [nearest.rs:confirm] Returns Result<Value, String> from app.run

## Side Effects
- [legend.rs:selected_swatches] Reads persisted UI panel state ("swatch-selected") from egui context via crate::panels::pstate
- [legend.rs:body] Mutates dialog fields ("columns", "selectedOnly", "names") and triggers live canvas preview execution via form::preview
- [legend.rs:confirm] Commits the preview and executes "addon.color.swatchLegend" on app via form::commit_preview
- [nearest.rs:body] Mutates dialog field "library" on selection and executes the engine query "addon.color.nearestSwatch" via app.session.execute during UI rendering
- [nearest.rs:confirm] Clears app.ui.dialog and executes "addon.color.applyNearestSwatch" via app.run

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
