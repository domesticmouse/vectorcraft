# crates/mcp/src/tools

## Overview
The `crates/mcp/src/tools` package defines the MCP tool surface and executes tool calls against `Backend`:
- `definitions.rs`: Builds the MCP `tools/list` schemas and behavioral annotations (`tool_definitions`, `SAVE_FILE_OPTIONS`, `INSPECT_KEYS`), enforcing closed object schemas (`additionalProperties: false`) and non-read-only/destructive hints on file/capture tools.
- `dispatch.rs`: Exposes `call_tool`, performing argument-key checking (`check_tool_arguments`), panic-guarded dispatch via `vectorcraft_engine::guard::catch_panic`, bounded multi-step `command_batch` execution with `$N.path`/`$last.path` resolution and undo-group cleanup, UI gating, and bounded artboard preview rendering (`render_preview`).
- `handlers.rs`: Implements tool handlers for path/shape drawing (`draw_path`, `draw_shape`), paint styling (`apply_paint`), text creation (`add_text`), transforms (`transform`), selection (`select_ids`), dialog automation (`answer_dialog`), and artboard/window screenshots (`screenshot`, `decode_png`, `image_result`) with pre-execution validation, atomic batching on draw operations, dialog field limits, and PNG decode memory/dimension bounds.

## Interface
- [definitions.rs:SAVE_FILE_OPTIONS] `pub(super) const [&str; 5]` of save option keys forwarded to `document.save`
- [definitions.rs:INSPECT_KEYS] `pub(super) const [&str; 6]` of inspection filter/paging keys forwarded to `document.inspect`
- [definitions.rs:tool_definitions] `pub fn() -> Vec<Value>` returning MCP tool definition schemas and annotations in `tools/list` order
- [dispatch.rs:MENU_FILTER] `pub(super) const &str` describing the menu path filter parameter
- [dispatch.rs:BRIEF] `pub(super) const &str` describing the brief listing flag
- [dispatch.rs:MAX_SIDE_WINDOW] `pub(super) const &str` describing the `max_side` window capture parameter
- [dispatch.rs:TRACE_VIEWS] `pub(super) const &str` describing the `traceViews` artboard render parameter
- [dispatch.rs:trace_views] `pub(super) fn(&Args) -> Result<bool, String>` parsing optional boolean `traceViews` argument
- [dispatch.rs:call_tool] `pub fn(&mut dyn Backend, &str, &Value) -> ToolResult` main MCP tool invocation entry point
- [dispatch.rs:MAX_COMMAND_BATCH_STEPS] `pub(crate) const usize = 256` capping steps per `command_batch`
- [dispatch.rs:MAX_COMMAND_BATCH_BYTES] `pub(crate) const usize = 8 * 1024 * 1024` capping accumulated serialized step results in `command_batch`
- [dispatch.rs:check_tool_arguments] `pub(crate) fn(&str, &Args) -> Result<(), String>` rejecting unknown tool argument keys against `tool_definitions`
- [handlers.rs:Args] `pub(crate) type Args = Map<String, Value>`
- [handlers.rs:req_str] `pub(super) fn req_str<'a>(a: &'a Args, k: &str) -> Result<&'a str, String>`
- [handlers.rs:absolute_path] `pub(super) fn absolute_path(b: &dyn Backend, p: &str) -> Result<String, String>`
- [handlers.rs:exec] `pub(super) fn exec(b: &mut dyn Backend, cmd: &str, params: Value) -> Result<Value, String>`
- [handlers.rs:need_ui] `pub(super) fn need_ui(b: &dyn Backend, tool: &str) -> Result<(), String>`
- [handlers.rs:apply_paint] `pub(super) fn apply_paint(b: &mut dyn Backend, a: &Args, ids: Option<Value>) -> Result<(Value, u64, Vec<&'static str>), String>`
- [handlers.rs:draw_path] `pub(super) fn draw_path(b: &mut dyn Backend, a: &Args) -> Result<Value, String>`
- [handlers.rs:draw_shape] `pub(super) fn draw_shape(b: &mut dyn Backend, a: &Args) -> Result<Value, String>`
- [handlers.rs:select_ids] `pub(super) fn select_ids(b: &mut dyn Backend, a: &Args) -> Result<(), String>`
- [handlers.rs:add_text] `pub(super) fn add_text(b: &mut dyn Backend, a: &Args) -> Result<Value, String>`
- [handlers.rs:transform] `pub(super) fn transform(b: &mut dyn Backend, a: &Args) -> Result<Value, String>`
- [handlers.rs:MAX_DIALOG_FIELDS] `pub(super) const MAX_DIALOG_FIELDS: usize = 256`
- [handlers.rs:answer_dialog] `pub(super) fn answer_dialog(b: &mut dyn Backend, a: &Args) -> Result<Value, String>`
- [handlers.rs:screenshot] `pub(super) fn screenshot(b: &mut dyn Backend, a: &Args) -> Result<ToolResult, String>`
- [handlers.rs:max_side] `pub(super) fn max_side(a: &Args) -> Result<Option<u32>, String>`
- [handlers.rs:decode_png] `pub(super) fn decode_png(png: &[u8], side: u32) -> Result<image::DynamicImage, String>`
- [handlers.rs:image_result] `pub(super) fn image_result(png: &[u8], info: Value) -> ToolResult`

## Invariants
- [definitions.rs:tool] Forces `readOnlyHint` to `false` (and `destructiveHint` to `true`, `idempotentHint` to `false`) for `screenshot`, `save_file`, and `export` regardless of `read_only`, and sets `openWorldHint` to `false` for all tools
- [definitions.rs:obj] / [definitions.rs:mods_schema] Sets `additionalProperties: false` on all tool input schemas and nested object schemas
- [dispatch.rs:call_tool] Rejects non-object/non-null tool arguments as `ToolResult::error` and wraps dispatch in `vectorcraft_engine::guard::catch_panic` so panics and errors return `ToolResult::error` without unwinding
- [dispatch.rs:check_tool_arguments] Rejects any argument key absent from the corresponding tool's `inputSchema.properties`
- [dispatch.rs:command_batch] Enforces step count `<= MAX_COMMAND_BATCH_STEPS` (`256`), allows only `id` and `params` keys per step, rejects `label` unless `atomic` is `true`, wraps each step in `catch_panic`, validates `draw_path`/`draw_shape` step params via `check_tool_arguments`, resolves `$N.path`/`$last.path` via `vectorcraft_engine::steps::resolve`, stops if kept serialized results exceed `MAX_COMMAND_BATCH_BYTES` (`8 MiB`) while still closing any opened `edit.undoGroup.begin` with `edit.undoGroup.end`, and sets `ToolResult.is_error = failed > 0`
- [dispatch.rs:text_wrap_args] Validates `offset` is a finite number within `vectorcraft_engine::TEXT_WRAP_OFFSET_RANGE` and `invert`/`release` are booleans before `text_wrap` alters selection
- [dispatch.rs:dispatch] Pre-validates `transform` numeric params (`dx`, `dy`, `rotate`, `scale`, `scaleX`, `scaleY`, `shear`) and `pointer_gesture` events (non-empty array, valid `pointer_kind`, numeric `x`/`y`, boolean `backquote`, forcing `space: "doc"`) before mutating selection or tool state; requires at least one of `fill`/`stroke`/`strokeWidth` for `set_paint`; gates `ui_inspect`/`inspect_ui`/`type_text`/`answer_dialog`/`open_panel` on `need_ui`; filters `doc_inspect`/`inspect_document` args to `INSPECT_KEYS`; strips `ARTBOARD_PARAMS` from `export` options when `artboard` or `range` is set and forwards `scale` only for raster formats (via `named_export_params`); sets `wait: true` on `save_file` when `b.has_ui()` is `true`
- [dispatch.rs:render_preview] Requires positive finite artboard dimensions, clamps render scale to `0.01..=1.0`, rejects artboards with `width.max(height) * scale > 4096.0`, decodes PNG with max side `8192`, and downsamples via `vectorcraft_doc::resample::fitted(..., Resample::Average)` to at most `max_side` (default `1024`)
- [handlers.rs:req_str] Requires the named argument to exist as a non-empty string, returning `Err` otherwise
- [handlers.rs:absolute_path] Returns `p` unchanged when empty or `!b.has_ui()`; otherwise requires `std::path::absolute(p)` to succeed and yield valid UTF-8
- [handlers.rs:need_ui] Requires `b.has_ui()` to be `true`, returning an `Err` with desktop connection instructions otherwise
- [handlers.rs:paint_params] / [handlers.rs:paint_steps] Restricts paint arguments to `Null`, `"none"`, `String`, `Array`, or `Object` (`color`, `none`, `swatch`, `gradient`) and requires numeric `strokeWidth` (`as_f64`)
- [handlers.rs:check_draw_options] Validates `dash` (`null` or finite numbers), `cap` (`butt`/`round`/`square`/`projecting`), `join` (`miter`/`round`/`bevel`), `opacity` (`0.0..=100.0`), `name` (string), and `effects` (`{effect, params?}` against `effect.list` catalog) before any draw command executes
- [handlers.rs:draw] Runs `check_draw_options` and `paint_steps` before executing a single `command.batch` (setting `item: null` on `paint.setFill`, `paint.setStroke`, `stroke.set`, and `effect.apply` steps, not `object.setProps`) so validation or engine errors leave no half-styled object or undo step
- [handlers.rs:draw_path] Requires either string `d` or a non-empty `points` array of `[x, y]` numeric pairs or `{x, y, ...}` numeric objects
- [handlers.rs:draw_shape] Restricts `shape` to `rectangle`, `rect`, `ellipse`, `circle`, `polygon`, `star`, or `line`
- [handlers.rs:add_text] Validates `pathEffect` via `vectorcraft_doc::PathEffect::parse` and, when `pathEffect` is supplied, requires `path` with `mode` absent, `"onPath"`, or `"path"` (`mode: "area"` is allowed with `path` when `pathEffect` is omitted; numeric `x`/`y` are required when `path` is absent) before issuing text creation commands
- [handlers.rs:transform] Pre-validates `scale`/`scaleX`/`scaleY` (via `vectorcraft_engine::cmd::scale_factors`), `reflect` (`reflect_axis`), `shear` (`shear_tangent`), `copy` (`bool`/null), and `origin` (`[x, y]` numbers/null) before mutating selection or objects; requires at least one transform parameter; passes `copy: true` only to the first executed step and `false` to subsequent steps
- [handlers.rs:MAX_DIALOG_FIELDS] Enforces `set` length `<= MAX_DIALOG_FIELDS` (`256`), restricts each item to `{field, value?}` with string `field`, restricts `action` to `"confirm"` or `"cancel"`, and requires non-empty `set` or `action` in `answer_dialog` before calling `Backend`
- [handlers.rs:max_side] Restricts `max_side` to integers in `1..=4096`, and `screenshot` rejects `max_side` unless `window` is `true`
- [handlers.rs:MAX_CAPTURE_SIDE] Limits PNG decoding in `decode_png` via `craft_image_codecs::DecodeOptions` to `max_width`/`max_height <= side` (`16_384` in `fit_capture`) and `max_alloc <= 256 MiB` (`256 << 20`)

## Side Effects
- [dispatch.rs:dispatch] Mutates document, selection, tool, or UI state and triggers file open/save/export or window/artboard capture via `Backend::call` (`engine.execute`, `app.open`, `app.save`, `ui.tool.select`, `ui.pointer`, `ui.key`, `ui.text`, `ui.set`, `ui.menu.invoke`) and handler helpers (`draw_path`, `draw_shape`, `apply_paint`, `add_text`, `transform`, `screenshot`, `answer_dialog`, `select_ids`)
- [dispatch.rs:command_batch] Executes sequential engine commands, `draw_path`/`draw_shape` calls, and `edit.undoGroup.begin`/`end` calls via `Backend::call`
- [dispatch.rs:render_preview] Invokes `Backend::call("document.inspect")` and `Backend::call("ui.render")`, decodes base64 PNG data, and re-encodes RGBA image buffers via `craft_image_codecs`
- [handlers.rs:exec] Calls `b.call("engine.execute", ...)` on `Backend` to query or mutate engine/document state across `apply_paint`, `draw`, `select_ids`, `add_text`, `transform`, and `check_draw_options`
- [handlers.rs:answer_dialog] Calls `b.call("ui.dialog.set", ...)`, `b.call("ui.dialog.confirm", ...)`, or `b.call("ui.dialog.cancel", ...)` on `Backend`
- [handlers.rs:screenshot] Calls `b.call("ui.screenshot", ...)` or `b.call("ui.render", ...)` on `Backend` and falls back to `std::fs::read(path)` if `pngBase64` is omitted when `path` is provided
- [handlers.rs:old_window_capture] Creates a uniquely named temporary folder under `std::env::temp_dir()`, invokes `b.call("ui.screenshot", ...)` to write `window.png`, reads it with `std::fs::read`, and removes the folder with `std::fs::remove_dir_all`
- [handlers.rs:new_capture_folder] Increments a process-global static `AtomicU64` (`NEXT`) and creates directories on disk via `DirBuilder` (mode `0o700` on unix in `private_folder`)
- [handlers.rs:fit_capture] Decodes PNG captures, downscales via `vectorcraft_doc::resample::fitted`, and re-encodes PNG bytes via `craft_image_codecs::encode` when `max_side` is exceeded

## Verification
- Run: `cargo test -p vectorcraft-mcp`
