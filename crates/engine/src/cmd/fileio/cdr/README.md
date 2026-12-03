# crates/engine/src/cmd/fileio/cdr

## Overview
The `crates/engine/src/cmd/fileio/cdr` module (containing `shapes.rs`) translates parsed `craft_cdr::model` (`cd`) drawing primitives into `vectorcraft_doc` scene nodes, appearances, guides, and swatches. It exposes the `pub(super)` `Builder` state machine and `with_flags` helper to the parent CDR import module.

Specifically, `Builder` performs a pre-pass (`learn_spots`) and naming pass (`name_spots` / `finish_swatches`) to resolve spot color base values and avoid swatch name collisions, recursively maps paths, live rectangles/ellipses, groups, and clipping groups into `Node` trees (`objects`), constructs angled guide paths (`angled_guide`), and enforces coordinate, depth, stroke-width, and opacity/tint bounds while recording deduplicated `craft_cdr::Warning` notes.

## Interface
- [shapes.rs:Builder] pub(super) struct holding Document construction state, warnings (notes), master copy budget (copies_left), guides/guide paths (guide_list, guide_paths, hidden_guides, hidden_paths), color-model counters (cmyk, rgb), and spot color tables.
- [shapes.rs:Builder::new] pub(super) fn new() -> Self creating a Builder with a 1.0x1.0 Document and copies_left set to super::MAX_MASTER_COPIES.
- [shapes.rs:Builder::learn_spots] pub(super) fn learn_spots(&mut self, d: &cd::Drawing) scanning page and master layers to record spot colors and their highest-tint full-strength colors.
- [shapes.rs:Builder::objects] pub(super) fn objects(&mut self, objects: &[cd::Object], to_doc: Affine) -> Vec<Arc<Node>> converting CDR objects into transformed Document nodes.
- [shapes.rs:Builder::name_spots] pub(super) fn name_spots(&mut self) assigning unique, non-clashing swatch names to collected spot colors.
- [shapes.rs:Builder::finish_swatches] pub(super) fn finish_swatches(&mut self, doc: &mut Document) inserting collected spot colors as global spot swatches into doc.swatches.
- [shapes.rs:Builder::angled_guide] pub(super) fn angled_guide(&mut self, at: Point, angle: f64, rect: Rect, hidden: bool) creating an angled guide path node clipped to rect (or page diagonal fallback) in guide_paths or hidden_paths.
- [shapes.rs:with_flags] pub(super) fn with_flags(mut n: Arc<Node>, flags: cd::Flags) -> Arc<Node> applying hidden and locked flags to a Node via Arc::make_mut.

## Invariants
- [shapes.rs:Builder::objects_at] Recursion depth is bounded by [shapes.rs:MAX_DEPTH] (256); exceeding it records Warning::TooDeep (deduplicated via [shapes.rs:Builder::note]) and returns an empty Vec.
- [shapes.rs:Builder::objects_at] Iterates objects in reverse (objects.iter().rev()) to map front-to-back CDR object order to bottom-to-top VectorCraft node order.
- [shapes.rs:Builder::objects_at] For cd::Object::Clip whose container outline has behind_fill, separates the outline below the clipping group and sets Knockout::Off on the inner group and Knockout::On on the outer wrapper group when container.opacity < 1.0 or container.blend != cd::Blend::Normal.
- [shapes.rs:Builder::shape] Rejects empty paths or paths failing [shapes.rs:in_range] (which requires Some(control_bounds) with all bounds finite and abs() <= crate::MAX_COORD), recording Warning::TooDeep and returning None; [shapes.rs:Builder::angled_guide] enforces the same [shapes.rs:in_range] check.
- [shapes.rs:Builder::shape] Orders appearance items strictly as behind-fill stroke, fill, then over-fill stroke, and clamps finite opacity to [0.0, 1.0] (defaulting non-finite opacity to 1.0).
- [shapes.rs:Builder::stroke] Replaces non-finite or <= 0.0 outline widths with [shapes.rs:HAIRLINE] (0.25) and caps finite positive widths at 1000.0; scales dash lengths by the resulting stroke width.
- [shapes.rs:Builder::paint] Clamps spot color tints to [0.0, 1.0] and increments rgb or cmyk counters per RGB/CMYK color use.
- [shapes.rs:Builder::learn_spot] Retains the full-strength RGB base color from the spot color use with the highest tint that has a look value, defaulting to Color::BLACK when look is None.
- [shapes.rs:Builder::name_spots] Ensures collected spot names avoid colliding with REGISTRATION or existing document swatch names (doc.swatch_name_taken) via doc.free_swatch_names(), and [shapes.rs:Builder::finish_swatches] skips adding duplicate swatch names already in doc.swatches.
- [shapes.rs:live_rect] Returns None if rectangle width or height is non-finite, and clamps non-finite or negative corner radii to 0.0.
- [shapes.rs:chord] Treats direction components with abs() < 1e-12 as parallel to an axis and returns Some((lo, hi)) only when both bounds are finite and hi - lo > 1e-9.

## Side Effects
- [shapes.rs:Builder::finish_swatches] Drains `self.spots`, clears `self.spot_index`, and appends global spot `Swatch` entries into `doc.swatches`.
- [shapes.rs:Builder::objects_at], [shapes.rs:Builder::shape], & [shapes.rs:Builder::angled_guide] Allocate node IDs on `self.doc` (`alloc_id()`), record deduplicated warnings in `self.notes`, and append guide paths to `self.guide_paths` / `self.hidden_paths`.
- [shapes.rs:with_flags] Mutates the passed `Arc<Node>` in place via `Arc::make_mut` when `flags.hidden` or `flags.locked` is set (no disk, network, or global state side effects).

## Verification
- Run: `cargo test -p vectorcraft-engine`
