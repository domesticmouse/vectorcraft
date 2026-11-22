# crates/ui-egui/src/cursors

## Overview
This directory module (`native_request.rs`) provides platform-neutral preparation, caching, and handoff of custom canvas cursor requests between the egui UI layer and a desktop host. Rather than mutating OS or native window cursor state directly, it rasterizes tool cursors at 1x and 2x logical scales, aligns their hotspots and padded dimensions into paired `CustomCursorImage` bitmaps, and stages a `Request` in `egui::Context` temporary storage tagged with the requesting `ViewportId` and `cumulative_pass_nr`.

A desktop host can consume the staged request once per pass via `take` (or expire stale requests via `clear`) and validate the viewport and pass number before applying native cursor bitmaps. Meanwhile, `request` always returns a non-`None` `CursorIcon` fallback so UI rendering remains functional even when custom cursors are disabled, input is unfocused, rasterization fails, or no native host consumes the request.

## Interface
- [native_request.rs:Key] pub struct Key(Cursor, u32) - Opaque cursor identity combining a resolved Cursor and f32 scale bits
- [native_request.rs:Bitmap] pub struct Bitmap { pub representations: [CustomCursorImage; 2] } - Aligned 1x and 2x straight-alpha RGBA cursor bitmaps
- [native_request.rs:Request] pub struct Request { pub key: Key, pub bitmap: Arc<Bitmap>, pub fallback: CursorIcon, pub viewport: ViewportId, pub pass: u64 } - Per-viewport, per-pass native cursor request payload
- [native_request.rs:clear] pub fn clear(ctx: &Context) - Clears the current viewport's pending Request from egui temporary data
- [native_request.rs:take] pub fn take(ctx: &Context) -> Option<Request> - Retrieves and removes the current viewport's pending Request from egui temporary data
- [native_request.rs:request] pub fn request(ctx: &Context, cursor: Cursor, fallback: CursorIcon, custom: bool, scale: f32) -> CursorIcon - Clears any prior request, caches/publishes an eligible custom Request, and returns a visible CursorIcon fallback

## Invariants
- [native_request.rs:Cache::get] Rejects non-finite scale values or values outside 0.125..=4.0 before calling prepare/rasterize
- [native_request.rs:Cache::get] Bounds the bitmap cache size to CAPACITY (128) by clearing the Vec when self.0.len() >= CAPACITY
- [native_request.rs:valid] Requires CustomCursorImage dimensions in 1..=256, hotspot strictly inside bounds (hotspot[0] < w && hotspot[1] < h), and rgba.len() == w * h * 4
- [native_request.rs:align] Aligns 1x and 2x cursor images without resampling so representation[1] size and hotspot are 2x representation[0], rejecting padded dimensions where 2 * size[axis] > MAX_PADDED_SIDE (258) or arithmetic overflows u16
- [native_request.rs:pad] Uses checked_mul, checked_sub, and get_mut slice indexing to return Option<CustomCursorImage> without panicking
- [native_request.rs:request] Substitutes CursorIcon::Default when fallback == CursorIcon::None so the returned cursor is always visible, and only inserts a Request when custom is true and ctx.input reports i.focused && i.pointer.hover_pos().is_some()
- [native_request.rs:pending_id] Scopes pending Request storage per viewport via Id::unique(("native-canvas-cursor", ctx.viewport_id()))

## Side Effects
- [native_request.rs:clear] Mutates egui::Context temporary storage (ctx.data_mut) to remove the current viewport's Request
- [native_request.rs:take] Mutates egui::Context temporary storage (ctx.data_mut) by reading and removing the current viewport's Request
- [native_request.rs:request] Invokes clear and mutates egui::Context temporary storage (ctx.data_mut) to populate or clear the Cache under Id::unique("native-cursor-bitmaps") and insert a Request under pending_id(ctx)

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
