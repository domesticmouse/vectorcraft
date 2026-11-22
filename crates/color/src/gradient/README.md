# crates/color/src/gradient

## Overview
The `crates/color/src/gradient` directory currently contains `spread.rs`, which converts repeating (`Repeat`) and reflecting (`Reflect`) gradients into equivalent `Pad` gradients for rendering or export targets whose native gradient primitives only support edge-padding. It implements both area-bounded expansion across a target `Rect` (`padded_over` / `padded_within`) and fixed-vector unrolling or cycle extraction (`unrolled`, `unrolled_within`, `fitted`, `cycle`).

To keep generated stop lists within downstream format and precision limits, `spread.rs` calculates tight inner/outer run ranges for linear, radial (including off-center focal points), and diamond geometries, delegates hue-interpolated reflecting gradients to `as_classic_curve`, and greedily simplifies per-run stops (`fit_run`) by scoring color, CMYK/process plate, opacity, tint, swatch-link, and midpoint-shape error via a min-heap.

## Interface
- [spread.rs:MAX_SPREAD_RUNS] pub const MAX_SPREAD_RUNS: usize = 256
- [spread.rs:MAX_SPREAD_STOPS] pub const MAX_SPREAD_STOPS: usize = 16384
- [spread.rs:MAX_SPREAD_LEVEL] pub const MAX_SPREAD_LEVEL: f64 = 65536.0
- [spread.rs:Padded] pub struct Padded { pub gradient: Gradient, pub geom: GradientGeom, pub first: f64, pub runs: usize, pub capped: bool }
- [spread.rs:Gradient::padded_over] pub fn padded_over(&self, geom: &GradientGeom, area: Rect) -> Option<Padded>
- [spread.rs:Gradient::padded_within] pub fn padded_within(&self, geom: &GradientGeom, area: Rect, max_stops: usize) -> Option<Padded>
- [spread.rs:Gradient::unrolled] pub fn unrolled(&self) -> std::borrow::Cow<'_, Gradient>
- [spread.rs:Gradient::unrolled_within] pub fn unrolled_within(&self, max_stops: usize) -> std::borrow::Cow<'_, Gradient>
- [spread.rs:Gradient::fitted] pub fn fitted(&self, max_stops: usize) -> std::borrow::Cow<'_, Gradient>
- [spread.rs:Gradient::cycle] pub fn cycle(&self) -> Option<(Gradient, u32)>

## Invariants
- [spread.rs:Gradient::padded_within] Returns None unless self.is_spread() is true, self.stops is non-empty, self.kind is neither GradientKind::Conic nor GradientKind::Freeform, and period.param_at(kind, p) is finite at all four corners of area.
- [spread.rs:Gradient::padded_within] Caps total stop budget to max_stops.min(MAX_SPREAD_STOPS), run count to MAX_SPREAD_RUNS.min(budget / 2).max(1) (at least 1 run), and centered outer level to MAX_SPREAD_LEVEL.min(gap / MIN_OFFSET_GAP).floor().max(n) so adjacent single-precision stop offsets stay at least MIN_OFFSET_GAP (1e-6) apart; outputs spread = GradientSpread::Pad and repeats = 1.
- [spread.rs:Gradient::mirrors_a_hue_turn] When self.method.is_hue() && self.spread == GradientSpread::Reflect, padded_within, unrolled_within, and cycle delegate to self.as_classic_curve() so mirrored runs do not reverse hue-wheel direction.
- [spread.rs:Gradient::unrolled_within] Borrows self unchanged when !self.is_spread(); otherwise clamps stops to max_stops.min(MAX_SPREAD_STOPS), keeps repeat_count().min(budget / 2).max(1) runs, and emits GradientSpread::Pad with repeats = 1.
- [spread.rs:Gradient::fitted] Borrows non-spread gradients when self.stops.len() <= max_stops.max(2), and otherwise enforces at most max_stops.max(2) stops via fit_run (delegating spread gradients to unrolled_within).
- [spread.rs:Gradient::cycle] Returns None when !self.is_spread() or self.stops.is_empty(); otherwise returns 1 run (Repeat) or 2 runs (Reflect) with spread = GradientSpread::Pad and repeats = 1.
- [spread.rs:fit_run] Enforces a minimum budget of budget.max(2), preserves the first and last stops of one, and resets midpoint to 0.5 on any retained stop whose immediate successor was removed.
- [spread.rs:whole_run] Ensures stop offsets span [0.0, 1.0] by duplicating the first stop at offset 0.0 (when first.offset > 0.0) and the last stop at offset 1.0 (when last.offset < 1.0).
- [spread.rs:radial_least] Returns 0.0 for NaN or non-interior focal reach (reach >= 1.0) or non-finite upper bound, and terminates binary search within RADIAL_HALVINGS (1100) iterations once hi - lo <= 0.25.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-color`
