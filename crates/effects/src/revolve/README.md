# crates/effects/src/revolve

## Overview
The `crates/effects/src/revolve` directory (represented by `classic.rs`) provides parameter validation and 3D revolve geometry configuration for the Revolve (Classic) effect (`"threeD.classicRevolve"`). Rather than implementing its own rendering or shading pipeline, it delegates shared surface validation and mapped-art handling to `crate::solids::classic` and `crate::solids::graphics::map_art`, and reuses `super::revolve_options` for base revolve geometry fields.

Its architectural goal is to bridge JSON effect parameters (`serde_json::Value`) into `vectorcraft_three_d::Revolve` options configured without 3D shading (`shade: false`, `smooth_shading: false`, `lights: None`) so classic surface shaders can light the swept faces independently, while enforcing strict numeric ranges, flag names, and mapped-art constraints before execution.

## Interface
- [classic.rs:CLASSIC_REVOLVE] Public `&str` effect identifier constant (`"threeD.classicRevolve"`).
- [classic.rs:options] Crate-visible function `fn options(p: &Value) -> Revolve` building `vectorcraft_three_d::Revolve` options from JSON parameters `p` and `super::revolve_options(p)`.
- [classic.rs:validate] Crate-visible function `fn validate(p: &Value) -> Result<(), String>` validating Revolve (Classic) parameters and mapped art definitions.

## Invariants
- [classic.rs:options] Always constructs `Revolve` unshaded (`shade: false`, `smooth_shading: false`, `lights: None`, `light_color: [1.0; 3]`) and sets `map_surface` to `!map_art::surface_maps(p).is_empty()` while inheriting remaining fields from `super::revolve_options(p)`.
- [classic.rs:RANGES] Enforces numeric bounds for 13 keys: `angle` [0.0, 360.0], `offset` [0.0, 1000.0], `rotationX`/`rotationY`/`rotationZ` [-180.0, 180.0], `perspectiveAngle` [0.0, 160.0], `lightRotation` [-180.0, 180.0], `lightHeight` [0.0, 90.0], `lightIntensity`/`ambient`/`highlightIntensity`/`highlightSize` [0.0, 100.0], and whole-number-only `blendSteps` [1.0, 256.0].
- [classic.rs:FLAGS] Restricts expected boolean flag keys to `cap`, `lightBehind`, `preserveSpotColors`, `map_art::MAP_SHADE`, and `map_art::MAP_INVISIBLE`.
- [classic.rs:validate] Returns `Result<(), String>` by sequentially running `crate::solids::classic::validate_classic(CLASSIC_REVOLVE, p, &RANGES, &FLAGS)` and `map_art::validate(CLASSIC_REVOLVE, p)`.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-effects`
