# crates/plugins/example

## Overview
The `crates/plugins/example` directory defines the standalone `vectorcraft-plugin-desaturate` crate, which packages the example VectorCraft WebAssembly object filter plug-in (`Desaturate`). In `Cargo.toml`, the package is intentionally isolated from the main VectorCraft workspace via an empty `[workspace]` table, declares `serde_json = "1"` as its sole dependency, and compiles as a `cdylib` with a size-focused release profile (`opt-level = "z"`, `lto = true`, single codegen unit, abort on panic, and symbol stripping).

Alongside the manifest, `build.sh` automates compiling the crate for the `wasm32-unknown-unknown` target and updating the shared test fixture consumed by the parent `crates/plugins` test suite (`../tests/fixtures/desaturate.wasm`). As summarized in `./src/README.md`, the child `src/` directory implements the ABI v1 C entry points (`vc_abi_version`, `vc_manifest`, `vc_alloc`, `vc_run`) that perform color desaturation over JSON-serialized objects and parameters.

## Interface
- [Cargo.toml:vectorcraft-plugin-desaturate] Standalone Cargo cdylib package (version "1.0.0", edition "2024", license "MIT OR Apache-2.0") with dependency serde_json = "1".
- [build.sh] Shell build script entrypoint producing the release wasm32-unknown-unknown module and refreshing ../tests/fixtures/desaturate.wasm.

### Subdirectories
- [src](./src/README.md) — Implements the example VectorCraft ABI v1 desaturate filter plug-in in `lib.rs`, exposing C-ABI entry points that accept JSON objects and parameters and move RGB, CMYK, and Lab colors toward grey.

## Invariants
- [Cargo.toml:[workspace]] Declares an empty [workspace] table so the crate stays outside the main VectorCraft workspace.
- [Cargo.toml:[lib]] Configures crate-type = ["cdylib"] and sets publish = false under [package].
- [Cargo.toml:[profile.release]] Enforces release build settings opt-level = "z", lto = true, codegen-units = 1, panic = "abort", and strip = true.
- [build.sh:set -eu] Fails immediately on non-zero command exit or unset variables and changes working directory to $(dirname "$0") before building.

## Side Effects
- [build.sh:cargo build] Spawns `cargo build --release --target wasm32-unknown-unknown`, writing artifacts into `target/wasm32-unknown-unknown/release/vectorcraft_plugin_desaturate.wasm`.
- [build.sh:cp] Copies the built Wasm artifact to `../tests/fixtures/desaturate.wasm` and writes build status with byte size (`wc -c`) to stdout.

## Verification
- Run: `cd crates/plugins/example && ./build.sh`
