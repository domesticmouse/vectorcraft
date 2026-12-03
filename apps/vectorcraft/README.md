# apps/vectorcraft

## Overview
The `apps/vectorcraft` crate defines the top-level `vectorcraft` desktop binary package (`default-run = "vectorcraft"`, `publish = false`) and wires together the workspace core (`vectorcraft-engine`, `vectorcraft-ui-egui`, `vectorcraft-text`, `craft`, `craft-nightly`) with `eframe`/`egui` and OS-specific dependencies. It exposes `wgpu` and `accessibility` features (both enabled by default) and isolates platform integrations across Windows (`windows`, `winreg`, `winsafe`, `clipboard-win`, `vectorcraft-render`, `pollster`), macOS (`objc2*`, `block2`, `raw-window-handle`, `pollster`), and Linux/BSD (`winit`, `x11rb`, `wayland-*`, `rustix`, `zbus`, `wl-clipboard-rs`).

Its root `build.rs` resolves the build channel (`VECTORCRAFT_BUILD_CHANNEL` = `stable` or `nightly-v1`), sets compile-time `VECTORCRAFT_BUILT_VERSION` and `--cfg vectorcraft_nightly_v1`, and embeds Windows executable resources (stable or nightly application icon and `VERSIONINFO` metadata) via `winresource` while allowing non-Windows targets and cross-compiles without a Windows resource compiler to succeed unless `VECTORCRAFT_REQUIRE_WINRES` is set. Runtime application entry, lifecycle, IPC, GPU startup/recovery, hang detection, preferences, and host OS integrations live in the `src` subdirectory.

## Interface
- [Cargo.toml:vectorcraft] Package manifest defining the desktop binary crate (default-run = "vectorcraft", publish = false) and workspace lint inheritance.
- [Cargo.toml:default] Default Cargo feature set enabling ["wgpu", "accessibility"].
- [Cargo.toml:wgpu] Feature enabling eframe/wgpu and the optional Windows winsafe dependency (dep:winsafe).
- [Cargo.toml:accessibility] Feature enabling eframe/accesskit screen-reader/accessibility integration.
- [build.rs:main] Build script entry point (fn main() -> Result<(), String>) resolving build channel/version and embedding Windows application icon and VERSIONINFO resources.

### Subdirectories
- [src](./src/README.md) — `apps/vectorcraft/src` implements the `vectorcraft` desktop binary entrypoint, `eframe::App` lifecycle, automation/control and single-instance IPC, GPU startup/crash recovery, hang detection, logging, preference/profile/nightly-session persistence, presentation/window management, and cross-platform/OS-specific host integrations (including Windows direct PJL-over-TCP PDF printing in `printing/`).

## Invariants
- [Cargo.toml:zbus] Exact version pin (=5.19.0) for Linux/BSD targets.
- [Cargo.toml:winsafe] Optional Windows dependency enabled only when the wgpu feature is active (dep:winsafe).
- [build.rs:main] Rejects unsupported `VECTORCRAFT_BUILD_CHANNEL` values (only `stable`, `""`/unset, or `nightly-v1`) and requires `VECTORCRAFT_VERSION` or `VECTORCRAFT_OVERRIDE_VERSION` to match `build_channel::is_nightly_version` when `nightly-v1` is selected.
- [build.rs:main] Returns Ok(()) immediately when CARGO_CFG_TARGET_OS != "windows"; on Windows, returns Err(...) on winresource::WindowsResource::compile failure only if VECTORCRAFT_REQUIRE_WINRES is set, otherwise warns and returns Ok(()).

## Side Effects
- [build.rs:main] Reads `CARGO_CFG_TARGET_OS`, `CARGO_PKG_VERSION`, `VECTORCRAFT_BUILD_CHANNEL`, `VECTORCRAFT_VERSION`, `VECTORCRAFT_OVERRIDE_VERSION`, and `VECTORCRAFT_REQUIRE_WINRES` environment variables and emits `cargo:rerun-if-*`, `cargo:rustc-check-cfg`, `cargo:rustc-cfg`, and `cargo:rustc-env=VECTORCRAFT_BUILT_VERSION` directives to stdout.
- [build.rs:main] On Windows targets, reads `../../assets/app-icon/vectorcraft.ico` (or `vectorcraft-nightly.ico` for `nightly-v1`), invokes `winresource::WindowsResource::compile` to embed icon and `VERSIONINFO` resources (setting `ProductVersion` to the feed identity on nightly), and emits a `cargo:warning` directive if compilation fails without `VECTORCRAFT_REQUIRE_WINRES`.

## Verification
- Run: `cargo test -p vectorcraft`
