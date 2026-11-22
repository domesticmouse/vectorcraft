# crates/pathops/src/addons/pathtools/tangent_circle

## Overview
This directory implements the geometric solver for the Tangent Circle tool's segment-to-segment circle construction in `on_segments.rs`. Using `kurbo::CubicBez` and `super::Circle`, it exposes two entry points: `circles_through` (fixing a point `t` on the first cubic Bézier segment and solving for radii along both normal directions) and `circles_of_radius` (fixing a target radius and solving for parameter `t` along the first segment against each segment in `second`).

Both solvers formulate tangency/touching as a 1D distance-minus-radius root-finding problem evaluated over `SAMPLES + 1` (513) samples, combining zero-threshold hits, bisection on sign changes, and golden-section search (`smallest`) for near-zero extrema without sign changes. Candidate circles are validated with `touching` against the full `second` slice and filtered by `keep` to reject circles that cross `first`, collapse to a single contact point, or duplicate the previous solution.

## Interface
- [on_segments.rs:SegmentCircle] Public struct holding `pub circle: Circle`, `pub first: Point`, and `pub second: Point`, representing a tangent circle and its contact points on the first and second segment sets.
- [on_segments.rs:circles_through] Public function `(first: CubicBez, t: f64, second: &[CubicBez]) -> Vec<SegmentCircle>` finding circles tangent to `first` at parameter `t` that also touch `second`.
- [on_segments.rs:circles_of_radius] Public function `(first: CubicBez, second: &[CubicBez], radius: f64) -> Vec<SegmentCircle>` finding circles of fixed `radius` tangent to `first` that also touch `second`.

## Invariants
- [on_segments.rs:circles_through] Returns an empty `Vec` if `second.is_empty()`, `!t.is_finite()`, `scale` or `normal` returns `None`, or the nearest distance from `first.eval(t)` to `second` is `<= ROUNDING * own`; clamps `t` to `[0.0, 1.0]`.
- [on_segments.rs:circles_of_radius] Returns an empty `Vec` if `second.is_empty()`, `!radius.is_finite()`, `radius <= 0.0`, or `scale` returns `None`.
- [on_segments.rs:scale] Returns `None` if any control point of `first` or `second` has non-finite coordinates or if the control-point bounding-box diagonal is non-finite or `<= 0.0`.
- [on_segments.rs:normal] Returns `None` unless the chosen tangent direction vector has finite length `> ROUNDING * scale` (`ROUNDING = 1e-12`).
- [on_segments.rs:roots] Samples `SAMPLES + 1` (513) points, refines sign changes and local near-zero extrema with up to `BISECTIONS` (64) steps in `bisect` and `smallest`, and returns roots sorted via `f64::total_cmp`.
- [on_segments.rs:touching] Requires the nearest point on `second` to satisfy `(d - r).abs() <= 1e-6 * r + ROUNDING * scale`.
- [on_segments.rs:keep] Filters out circles with non-finite or `<= 0.0` radius, circles crossing `first` (`nearest` distance `< r * (1.0 - 1e-6)` or `None`), degenerate single-point contacts (`(c.first - c.second).hypot() <= SAME * r` with `SAME = 1e-7`), and consecutive duplicate circles (`center` within `SAME * r * 10.0` and `first` within `SAME * own`).

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-pathops`
