# crates/doc/src/appearance

## Overview
The `crates/doc/src/appearance` module defines the serializable data model and geometric reach/interpolation helpers for vector object appearance stacks in `vectorcraft-doc`. `layers.rs` provides `FillLayer`, `StrokeLayer`, and `Effect` along with `StrokeGradientMode` and bounds helpers (`reach`, `body`, `stroke_paint_bounds`) used to determine paint/stroke extents and gradient placement without coupling to rendering or effect execution crates (`vectorcraft-effects`, `vectorcraft-brush`).

`stroke_style.rs` and `profile.rs` model stroke styling attributes and along-path parameterizations. `stroke_style.rs` defines caps, joins, alignments, dash patterns (`Dash`), and built-in/custom `Arrowhead` definitions with bounded geometry validation for user-defined outlines (`CustomArrowhead`). `profile.rs` provides variable-width curves (`WidthProfile` using Fritsch–Carlson monotone cubic Hermite interpolation with step discontinuities and built-in `ProfilePreset`s) as well as tablet input curves (`PressureProfile` for pressure/tilt/wheel and `AngleProfile` for unwrapped bearing/rotation) with bounded Douglas–Peucker simplification, reversal, and path-extension operations.

## Interface
- [layers.rs:Effect] Serializable live effect entry (`id`, `params`, `visible`) in an appearance stack with `gives_image_shape`
- [layers.rs:FillLayer] Fill appearance layer struct with `FillLayer::new(paint: Paint) -> Self`
- [layers.rs:StrokeLayer] Stroke appearance layer struct with `LEAST_ARROW_WEIGHT`, `new`, `arrow_weight`, `head_reach`, `arrow_reach`, `profile_max`, `body`, `side_reach`, `reach`, `paint_bounds`, and `path_gradient`
- [layers.rs:StrokeGradientMode] Stroke gradient layout enum (`Within`, `Along`, `Across`) with `ALL`, `name`, and `parse`
- [layers.rs:stroke_paint_bounds] Computes gradient paint bounds for a stroke by inflating `geometric` by `width / 2.0`
- [profile.rs:WidthProfile] Variable-width profile (`points: Vec<(f64, f64, f64)>`) with `PRESETS`, `at`, `at_points`, `widest`, `preset`, `preset_id`, `id_of`, `lens`, `taper_end`, `taper_start`, and `around`
- [profile.rs:ProfilePreset] Built-in width profile descriptor (`id`, `label`, `points`)
- [profile.rs:PressureProfile] Scalar 0..1 tablet profile (`points: Vec<(f64, f64)>`) with `MID`, `MAX_POINTS`, `at`, `from_samples`, `extended`, `reversed`, and `sample`
- [profile.rs:AngleProfile] Pen angle profile in degrees (`points: Vec<(f64, f64)>`) with `at`, `unwrapped_at`, `from_samples`, `extended`, `reversed`, and `sample`
- [profile.rs:SavedProfile] Named saved width profile (`name`, `profile`) for user preferences
- [stroke_style.rs:LineCap] Stroke end-cap enum (`Butt`, `Round`, `Square`)
- [stroke_style.rs:LineJoin] Stroke corner-join enum (`Miter`, `Round`, `Bevel`)
- [stroke_style.rs:StrokeAlign] Stroke alignment enum (`Center`, `Inside`, `Outside`)
- [stroke_style.rs:Dash] Dash pattern struct (`pattern`, `offset`, `align_corners`) with `is_dashed` and `scale`
- [stroke_style.rs:CustomArrowhead] Custom arrowhead outline (`name`, `path`, `stop`) with `MAX_ANCHORS`, `MAX_UNITS`, `new`, `with_stop`, `fits`, `reach`, `half_width`, and `stop`
- [stroke_style.rs:Arrowhead] Built-in (42 variants in `ALL`) and `Custom(Arc<CustomArrowhead>)` arrowhead enum with `reach`, `half_width`, `length`, `name`, and `label`
- [stroke_style.rs:ArrowAlign] Arrowhead end-placement enum (`Extend`, `Tip`)

## Invariants
- [layers.rs:Effect::gives_image_shape] Returns `true` only when `visible` is `true` and `id` is `convertToShape.rectangle`, `convertToShape.roundedRectangle`, `convertToShape.ellipse`, or `path.outlineObject`
- [layers.rs:StrokeLayer::arrow_weight] Arrowhead weight is clamped to at least `StrokeLayer::LEAST_ARROW_WEIGHT` (`0.25` pt)
- [layers.rs:StrokeLayer::body] `StrokeAlign::Inside` and `StrokeAlign::Outside` only shift the stroke to one side when `closed == true`; open paths fall back to centered `(width / 2.0, None)`
- [layers.rs:StrokeLayer::profile_max] Falls back to `1.0` when `profile` is absent or empty and clamps the factor to `>= 0.0`
- [layers.rs:StrokeLayer::path_gradient] Returns `None` for `StrokeGradientMode::Within` and `vectorcraft_color::GradientKind::Freeform` gradients
- [layers.rs:StrokeGradientMode] Serialized by variant name; new variants must be appended and existing variants never renamed
- [profile.rs:WidthProfile::at_points] Uses monotone Fritsch–Carlson cubic Hermite interpolation, treats intervals `<= STEP` (`1e-7`) as discontinuous steps using linear fallback, and falls back to linear interpolation if Hermite output is non-finite
- [profile.rs:WidthProfile::around] Identifies discontinuous steps within `1e-7` of `t` (and `1e-9` between paired step points) to return distinct before/after factors
- [profile.rs:PressureProfile::at] Returns `PressureProfile::MID` (`0.5`) when empty or non-finite, and clamps interpolated values to `0.0..=1.0`
- [profile.rs:PressureProfile::from_samples] Filters non-finite values, clamps `(t, p)` to `0.0..=1.0`, enforces non-decreasing `t` positions, simplifies with `TOLERANCE` (`0.01`), caps samples at `MAX_POINTS` (`512`, pre-thinning at `16 * MAX_POINTS`), and rounds to `1e-4`
- [profile.rs:AngleProfile::from_samples] Filters non-finite samples, unwraps consecutive angles to the shortest signed delta via `vectorcraft_geom::normalize_deg`, clamps `t` to `0.0..=1.0`, and simplifies with `TOLERANCE` (`1.0` deg) and budget `PressureProfile::MAX_POINTS` (`512`)
- [stroke_style.rs:Dash::is_dashed] Pattern only counts as dashed if all entries are finite and `>= 0.0` and at least one entry is `> 0.0`
- [stroke_style.rs:CustomArrowhead::new] Drops `path` to `PathData::default()` unless `CustomArrowhead::fits` passes (`<= 4096` anchors, `<= 4096` subpaths, and all points/handles finite within `[-64.0, 64.0]`); serde deserialization enforces this via `CustomArrowheadData`
- [stroke_style.rs:CustomArrowhead::with_stop] Drops `stop` to `None` unless `path.subpaths` is non-empty and `stop` is finite in `0.0..=MAX_UNITS` (`64.0`)
- [stroke_style.rs:Arrowhead] Serialized by variant name; new shapes must be appended without renaming or reordering existing variants

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-doc`
