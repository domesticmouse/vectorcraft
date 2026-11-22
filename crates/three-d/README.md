# crates/three-d

## Overview
`crates/three-d` groups the `vectorcraft-three-d` package (`Cargo.toml`, depending on `vectorcraft-geom` and `vectorcraft-pathops`) and its `#![forbid(unsafe_code)]` implementation under `./src`. The `./src` subsystem provides portable 3D effect geometry and projected vector output across `Revolve`, `solid` (`Extrude`, `Bevel`, `Inflate`, and `Plane`/`DepthPlane`), triangle `mesh` generation, directional `lights`, stepped and vector-gradient `shading`, planar cast `shadow`s, bounded back-to-front `visibility` clipping, and packaging blank extraction, 3D folding, and scanline rasterization (`fold`). It enforces input sanitization and complexity caps (including `MAX_OBJECT_FACES`, `MAX_PROFILE_POINTS`, `MAX_PERSPECTIVE`, and `HoleSearch` work limits) and keeps all global state mutations restricted to `#[cfg(test)]` instrumentation with no production file I/O or network side effects.

## Subdirectories & Boundaries
- [src](./src/README.md) - `crates/three-d/src` (`vectorcraft-three-d`) is a `#![forbid(unsafe_code)]` Rust crate implementing portable 3D effect geometry (Revolve, Extrude/Bevel, Inflate, and Plane), triangle mesh generation, directional lighting, stepped and vector-gradient shading, planar cast shadows, bounded back-to-front vector visibility clipping, and packaging blank extraction, 3D folding, and scanline rasterization.
