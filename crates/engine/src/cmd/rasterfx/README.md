# crates/engine/src/cmd/rasterfx

## Overview
The `crates/engine/src/cmd/rasterfx` directory contains `report.rs`, which implements per-object warning reporting for raster effects flattening (used for PDF export warnings as documented in the module header). When a document's raster effects are flattened into rasterized `NodeKind::Image` nodes, `FlattenReport` captures cases where the 64 million pixel cap forces the rendered image resolution below the document's requested raster effects PPI.

Because flattening can introduce intermediate synthetic nodes (such as split appearance items or shadow groups) after the report is initialized, `FlattenReport` snapshots `doc.peek_next_id()` at construction and provides `checkpoint` and `attribute_since` so traversal callers can attribute reductions on synthetic nodes back to the innermost original document `Node`. Finally, `warnings` collapses multiple reductions on the same `NodeId` to its lowest achieved PPI and formats human-readable warning messages containing the object ID, optional object name, requested PPI, and achieved PPI.

## Interface
- [report.rs:FlattenReport] pub(super) struct tracking raster effect resolution reductions per document object during flattening
- [report.rs:FlattenReport::which] pub field of type super::Which specifying which raster effects are being flattened
- [report.rs:FlattenReport::new] pub fn new(which: Which, doc: &Document) -> Self initializing requested_ppi and first_new_id from doc
- [report.rs:FlattenReport::record] pub fn record(&mut self, original: &Node, image: &Node) recording an achieved PPI below requested_ppi for an Image node
- [report.rs:FlattenReport::checkpoint] pub fn checkpoint(&self) -> usize returning the current number of recorded reductions
- [report.rs:FlattenReport::attribute_since] pub fn attribute_since(&mut self, checkpoint: usize, original: &Node) reassigning newly generated node reductions since checkpoint to original
- [report.rs:FlattenReport::warnings] pub fn warnings(self) -> Vec<String> deduplicating reductions per NodeId and formatting user-facing warning strings

## Invariants
- [report.rs:FlattenReport::new] Sets requested_ppi to super::effects_scale(doc) * 72.0 and snapshots doc.peek_next_id() into first_new_id so node IDs >= first_new_id are treated as synthetic flattening nodes
- [report.rs:FlattenReport::record] Computes achieved_ppi as 72.0 / pixel_size from the first coefficient of image.xf.as_coeffs() on NodeKind::Image nodes and records a Reduction only when achieved_ppi + 1e-6 < self.requested_ppi
- [report.rs:FlattenReport::attribute_since] Ignores original nodes with original.id.0 >= first_new_id and only reattributes reductions at index >= checkpoint whose recorded id.0 >= first_new_id
- [report.rs:FlattenReport::warnings] Aggregates multiple Reduction entries for the same NodeId by taking the minimum achieved_ppi and emits one formatted warning string per affected object

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-engine`
