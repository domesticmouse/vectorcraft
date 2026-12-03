# crates/ui-egui/src/doc_windows

## Overview
The `crates/ui-egui/src/doc_windows` directory contains `views.rs`, which implements multi-view window management ("Window > New Window") for open documents in `VectorcraftApp`. Rather than duplicating document data, each document keeps its currently shown `View` (zoom, center, rotation, artboard, outline/preview state) in `VectorcraftApp::views`, while additional views of the same document are stored in `Views` keyed by the document's `uid` and a sequential `u32` view number.

The module provides lookup, ordering, activation, creation, and closing primitives used by tabs, floating windows, chrome, and automation/command handlers (`new_window`, `close_window`, `close_current`, `window_param`). It keeps window keys (`(uid, view_number)`) stable across document index shifts, synchronizes view lifetimes and artboard bounds with `app.session.documents()` via `retain`, and collapses view numbering back to `1` when only a single view of a document remains.

## Interface
- [views.rs:Win] `pub(crate) type Win = (usize, u32)` representing `(document_index, view_number)`
- [views.rs:Views] `pub struct Views` holding extra non-shown document views (`others`) and active shown view numbers by document uid (`shown`)
- [views.rs:shown] `pub(crate) fn shown(app: &VectorcraftApp, i: usize) -> u32`
- [views.rs:numbers] `pub(crate) fn numbers(app: &VectorcraftApp, i: usize) -> Vec<u32>`
- [views.rs:windows] `pub(crate) fn windows(app: &VectorcraftApp) -> Vec<Win>`
- [views.rs:current] `pub(crate) fn current(app: &VectorcraftApp) -> Option<Win>`
- [views.rs:key] `pub(crate) fn key(app: &VectorcraftApp, (i, n): Win) -> Option<(u64, u32)>`
- [views.rs:find] `pub(crate) fn find(app: &VectorcraftApp, (u, n): (u64, u32)) -> Option<Win>`
- [views.rs:view] `pub(crate) fn view(app: &VectorcraftApp, (i, n): Win) -> Option<&View>`
- [views.rs:view_mut] `pub(crate) fn view_mut(app: &mut VectorcraftApp, (i, n): Win) -> Option<&mut View>`
- [views.rs:view_by_id_mut] `pub(crate) fn view_by_id_mut(app: &mut VectorcraftApp, (uid, id): (u64, u64)) -> Option<&mut View>`
- [views.rs:unfit_all] `pub(crate) fn unfit_all(app: &mut VectorcraftApp)`
- [views.rs:label] `pub(crate) fn label(app: &VectorcraftApp, (i, n): Win) -> Option<u32>`
- [views.rs:show_window] `pub(crate) fn show_window(app: &mut VectorcraftApp, w: Win)`
- [views.rs:retain] `pub(crate) fn retain(app: &mut VectorcraftApp)`
- [views.rs:new_window] `pub(crate) fn new_window(app: &mut VectorcraftApp) -> Result<Value, String>`
- [views.rs:close_window] `pub(crate) fn close_window(app: &mut VectorcraftApp, (i, n): Win) -> Result<Value, String>`
- [views.rs:close_current] `pub(crate) fn close_current(app: &mut VectorcraftApp) -> Result<Value, String>`
- [views.rs:window_param] `pub(crate) fn window_param(app: &VectorcraftApp, p: &Value) -> Result<Option<Win>, String>`

## Invariants
- [views.rs:shown] When a document `uid` has no entry in `Views::shown`, its active view number defaults to `1`.
- [views.rs:numbers] View numbers for an open document are returned sorted in ascending order via `sort_unstable()`, or empty if the document index is out of bounds.
- [views.rs:view_by_id_mut] Requires `uid` to exist in `app.session.documents()` before matching `runtime_id` across `app.view_uids`/`app.views` or `Views::others`.
- [views.rs:retain] Views for closed documents are pruned against `app.session.documents()` by `uid`, and each retained `OtherView::view.artboard` is clamped to `d.doc.artboards.len().saturating_sub(1)`.
- [views.rs:bring] Swapping a view into `app.views` resets the active tool via `app.session.reset_tool()` when `i` is `active_index`, and re-selects the active artboard if `tool_id() == "artboard"`.
- [views.rs:new_window] Assigns the next view number as `max_existing + 1`, copies the current `View` via `copy_for_window()`, floats the new window if the source window floats, and returns `Err("no document open")` if no document is active.
- [views.rs:close_window] Delegates to `crate::unsaved::close` when `nums.len() <= 1`; otherwise checks `crate::unsaved::refuse_while_picking`, returns `Err("no such document")` for invalid document/view, promotes the next view if the shown view closes, and renumbers a sole remaining view back to `1` across `Views::shown`, `app.ui.floating`, and `app.ui.tab_document`.
- [views.rs:window_param] Returns `Ok(None)` when `params.index` is missing or null; otherwise validates `index < app.session.documents().len()` and optional `view` in `numbers(app, i)`, returning `Err("no such document")` on invalid values.

## Side Effects
- [views.rs:unfit_all] Sets `fitted = false` across all views in `app.views` and `app.canvas.windows.views.others`.
- [views.rs:bring] Mutates `app.views`, `app.canvas.windows.views`, calls `app.session.reset_tool()`, and updates artboard selection via `crate::panels::artboards::select`.
- [views.rs:show_window] Calls `bring` and switches the active document tab via `crate::chrome::show_document`.
- [views.rs:retain] Prunes `app.canvas.windows.views.shown` and `others` and clamps artboard indices.
- [views.rs:new_window] Calls `app.sync_views()`, pushes to `app.canvas.windows.views.others`, activates the new window via `show_window`, and floats it via `super::place` if the source window floats.
- [views.rs:close_window] Mutates `app.canvas.windows.views`, `app.ui.floating`, and `app.ui.tab_document`, and calls `crate::unsaved::close` or `crate::chrome::show_document`.

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
