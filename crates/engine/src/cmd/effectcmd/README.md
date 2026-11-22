# crates/engine/src/cmd/effectcmd

## Overview
This directory implements the engine commands for managing 3D material graphics and surface art mappings in `vectorcraft-engine`. Exposed to the parent command module via `specs()`, `graphics.rs` bridges JSON command parameters, session selection/target resolution, and `vectorcraft_render::effects` validation and parameter builders.

Architecturally, the handlers validate all target nodes and effect preconditions up front before opening a `Session::edit` transaction, ensuring multi-target commands apply atomically as a single undo step (or record no undo step when `threeD.mapArt` produces no net change) while leaving symbol storage and 3D effect rendering math in `brushsym`, `doc`, and `vectorcraft_render::effects`.

## Interface
- [graphics.rs:specs] pub(super) fn specs() -> Vec<CommandSpec> returning command definitions for `"threeD.addGraphic"`, `"threeD.mapGraphic"`, and `"threeD.mapArt"`

## Invariants
- [graphics.rs:add_graphic] Rejects unknown keys outside `["name", "ids", "id"]`, rejects an empty/non-string `name`, requires a non-empty selection (`selection_art`), and generates a unique symbol name defaulting to `"Graphic"` via `unique_symbol_name`.
- [graphics.rs:map_graphic] Rejects unknown keys outside `KEYS`, requires `index` when `item` is provided, requires `symbol` to exist in `d.symbols`, requires non-empty targets, and validates all targets before editing: each target effect must satisfy `effects::is_three_d` and `effects::takes_graphics`, hollow `EXTRUDE` (`depth > 0.0 && !cap`) rejects non-`Side` faces, zero-depth `EXTRUDE` (`depth <= 0.0`) rejects non-`Front` faces, `INFLATE` with `PlanarFace::Back` requires `both_sides && cap`, and `effects::validate_three_d_at_in` must succeed.
- [graphics.rs:map_art] Rejects unknown keys outside `KEYS`, requires `index` when `item` is provided, bounds `surface` to `1..=effects::MAX_MAP_SURFACE` and `1..=surfaces.len()` (except when `symbol: null` removes an existing map past the surface count), rejects `fit` or placing keys without `surface`, requires at least one of `surface`, `clearAll`, `shade`, or `invisible`, and rejects `x`/`y`/`scaleX`/`scaleY`/`rotation`/`fit` when `symbol: null`.
- [graphics.rs:map_art] Requires non-empty targets whose effect satisfies `effects::takes_map_art`, requires `symbol` when adding a map to an unmapped surface, requires named or new-map symbols to exist in `d.symbols`, validates parameters with `effects::validate_three_d_at_in`, and skips `Session::edit` (no undo step) when no target's `(surface_maps, MAP_SHADE, MAP_INVISIBLE)` state changed.
- [graphics.rs:first_three_d] Resolves a node's default 3D effect from `appearance.effects` (`(None, i)`) before checking `appearance.items` (`(Some(k), i)`).
- [graphics.rs:first_mapped] Resolves a node's default Map Art-capable 3D effect (`effects::takes_map_art`) from `appearance.effects` (`(None, i)`) before checking `appearance.items` (`(Some(k), i)`).

## Side Effects
- [graphics.rs:add_graphic] Mutates document symbols in a single undoable `Session::edit` (`"Add as Single Graphic"`) via `store_symbol` while keeping the selection intact.
- [graphics.rs:map_graphic] Mutates target nodes' 3D effect `params` in a single undoable `Session::edit` (`"Map Graphic"`) via `effects::upgrade_params` and `effects::with_graphic`.
- [graphics.rs:map_art] Mutates target nodes' classic 3D effect `params` (`MAP_ART`, `MAP_SHADE`, `MAP_INVISIBLE`) in a single undoable `Session::edit` (`"Map Art"`) only when at least one target changes.

## Verification
- Run: `cargo test -p vectorcraft-engine`
