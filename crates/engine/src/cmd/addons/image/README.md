# crates/engine/src/cmd/addons/image

## Overview
This directory implements the non-destructive Color Mask image addon commands (`addon.image.colorMask`, `addon.image.removeColorMask`, and `addon.image.applyColorMask`) and their automatic document-refresh logic in `mask.rs`. Rather than destructively altering an image's original `ImageBlob` immediately, Color Mask delegates pixel clearing to `super::clear` and stores a `ColorMask` record (settings plus the content key of the masked blob) in the node's extras and `doc.images`.

Because the original image pixels remain intact, masks can be inspected without mutation, updated with preview image-decoding caching, removed to restore the original pixels, or permanently baked into an embedded image via `apply_color_mask`. When an image's underlying pixels change due to edits or relinking, `refresh` walks only the modified art-root subtrees (`Document::art_roots` and opacity-mask art) and regenerates stale masks against the new pixels.

## Interface
- [mask.rs:COLOR_MASK] pub const COLOR_MASK: &str = "addon.image.colorMask"
- [mask.rs:REMOVE_COLOR_MASK] pub const REMOVE_COLOR_MASK: &str = "addon.image.removeColorMask"
- [mask.rs:APPLY_COLOR_MASK] pub const APPLY_COLOR_MASK: &str = "addon.image.applyColorMask"
- [mask.rs:specs] pub fn specs() -> Vec<CommandSpec>
- [mask.rs:refresh] pub(crate) fn refresh(before: Option<&Document>, doc: &mut Document)

## Invariants
- [mask.rs:Settings::of] tolerance and softness must be finite and within 0.0..=100.0, and MaskBackground::Colors requires 1..=MAX_COLORS colors; otherwise Settings::of returns None and [mask.rs:fresh] rejects the mask as out of range.
- [mask.rs:color_mask] When none of [mask.rs:SETTINGS] ("background", "colors", "contiguous", "match", "tolerance", "softness") are non-null in params, color_mask delegates to [mask.rs:report] without modifying the document or creating an undo step.
- [mask.rs:color_mask], [mask.rs:remove_color_mask], [mask.rs:apply_color_mask] No undo step (s.edit) is recorded when zero target images actually change.
- [mask.rs:refused_colorize], [mask.rs:mask_changes], [mask.rs:apply_color_mask] A mask whose shown ImageBlob is grayscale with an alpha channel (ImageBlob::gray_source with g.alpha) is refused with PROCESS_ON_TRANSPARENCY if the node is colorized with a process color (colorized_with_process).
- [mask.rs:fresh] Refreshing or applying a stale mask fails if the image blob is missing from doc.images or if the node is a linked image showing its preview proxy (im.link.is_some() && blob.is_proxy()).
- [mask.rs:apply_color_mask], [mask.rs:mask_size] Applying a mask whose key equals im.key removes the mask while preserving the image's pixels and link; otherwise it clears im.link, updates im.key, and scales im.xf by (im.width / w, im.height / h) when the masked blob's pixel dimensions (w, h) are non-zero and differ from (im.width, im.height).
- [mask.rs:stale_mask], [mask.rs:stale_in], [mask.rs:refresh], [mask.rs:Refresh::made] Only nodes with im.pixels.is_none() whose ColorMask is not made_for(im) or whose masked blob key is absent from doc.images (when m.key != im.key) are refreshed; subtrees matching before via Arc::ptr_eq are skipped, and refresh failures or refused_colorize cases fall back to a no-op mask (key = im.key, from = im.key) preserving settings.
- [mask.rs:mask_changes], [mask.rs:Refresh::made] Mask pixel computation is deduplicated per source image key in mask_changes and per (im.key, settings, colorized_with_process) in Refresh::made; during previewing, decoded images are retained in s.decoded_images across preview steps.

## Side Effects
- [mask.rs:color_mask] Takes and restores `s.decoded_images` (retaining newly decoded images only when `s.previewing` is true); when `changes` is non-empty, executes `s.edit("Color Mask", ...)` to insert new `ImageBlob` entries into `d.images` and set `n.extras_mut().color_mask = Some(Box::new(mask))`.
- [mask.rs:remove_color_mask] When `ids` is non-empty, executes `s.edit("Remove Color Mask", ...)` to set `n.extras_mut().color_mask = None` on each target node.
- [mask.rs:apply_color_mask] When `made` is non-empty, executes `s.edit("Apply Color Mask", ...)` to clear `n.extras_mut().color_mask` and, for masks that hide pixels, insert any new `ImageBlob` into `d.images`, scale `im.xf` / update `(im.width, im.height)` if dimensions changed, update `im.key = mask.key`, and clear `im.link = None`.
- [mask.rs:refresh] Mutates `doc` in place outside `Session::edit`, inserting regenerated masked `ImageBlob`s into `doc.images` and replacing modified `Arc<Node>` art roots (including opacity-mask art and child nodes) via `doc.art_roots_mut()`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
