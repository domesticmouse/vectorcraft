# apps/vectorcraft

## Overview
The `apps/vectorcraft` crate defines the top-level `vectorcraft` desktop binary package (`default-run = "vectorcraft"`, `publish = false`) and wires together the workspace core (`vectorcraft-engine`, `vectorcraft-ui-egui`, `vectorcraft-text`, `craft-window`) with `eframe`/`egui` and OS-specific dependencies. It exposes `wgpu` and `accessibility` features (both enabled by default) and isolates platform integrations across Windows (`windows`, `winreg`, `winsafe`, `clipboard-win`, `craft-update`, `vectorcraft-render`, `pollster`), macOS (`muda`, `objc2*`, `block2`, `raw-window-handle`, `pollster`), and Linux/BSD (`winit`, `x11rb`, `wayland-*`, `rustix`, `zbus`, `futures-lite`, `wl-clipboard-rs`).

Its root `build.rs` handles Windows executable resource embedding (application icon `../../assets/app-icon/vectorcraft.ico` and `VERSIONINFO` metadata) via `winresource` while allowing non-Windows targets and cross-compiles without a Windows resource compiler to succeed unless `VECTORCRAFT_REQUIRE_WINRES` is set. Runtime application entry, lifecycle, IPC, GPU startup/recovery, hang detection, preferences, and host OS integrations live in the `src` subdirectory.

## Interface
- [Cargo.toml:vectorcraft] Package manifest defining the desktop binary crate (default-run = "vectorcraft", publish = false) and workspace lint inheritance.
- [Cargo.toml:default] Default Cargo feature set enabling ["wgpu", "accessibility"].
- [Cargo.toml:wgpu] Feature enabling eframe/wgpu and the optional Windows winsafe dependency (dep:winsafe).
- [Cargo.toml:accessibility] Feature enabling eframe/accesskit screen-reader/accessibility integration.
- [build.rs:main] Build script entry point (fn main() -> Result<(), String>) embedding Windows application icon and VERSIONINFO resources.

### Subdirectories
- [src](./src/README.md) — `apps/vectorcraft/src` implements the `vectorcraft` desktop binary entrypoint, `eframe::App` lifecycle, automation/control and single-instance IPC, GPU startup/crash recovery, hang detection, logging, preference/profile persistence, window/presentation management, and cross-platform/OS-specific host integrations (including Linux XDG portal screen color picking and Windows direct PJL-over-TCP PDF printing).

## Invariants
- [Cargo.toml:muda] Exact version pin (=0.21.2, default-features = false) on macOS.
- [Cargo.toml:zbus] Exact version pin (=5.19.0) for Linux/BSD targets and dev-dependencies.
- [Cargo.toml:winsafe] Optional Windows dependency enabled only when the wgpu feature is active (dep:winsafe).
- [build.rs:main] Returns Ok(()) immediately when CARGO_CFG_TARGET_OS != "windows"; on Windows, returns Err(...) on winresource::WindowsResource::compile failure only if VECTORCRAFT_REQUIRE_WINRES is set, otherwise warns and returns Ok(()).

## Side Effects
- [build.rs:main] Reads CARGO_CFG_TARGET_OS and VECTORCRAFT_REQUIRE_WINRES environment variables and emits cargo:rerun-if-changed / cargo:rerun-if-env-changed directives to stdout.
- [build.rs:main] On Windows targets, reads ../../assets/app-icon/vectorcraft.ico, invokes winresource::WindowsResource::compile to embed icon and VERSIONINFO resources, and emits a cargo:warning directive if compilation fails without VECTORCRAFT_REQUIRE_WINRES.

## Verification
- Run: `cargo test -p vectorcraft`
