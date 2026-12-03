<p align="center">
  <a href="https://getartcraft.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/artcraft-logo-white.svg">
      <img alt="ArtCraft" src="docs/brand/artcraft-logo.svg" width="200">
    </picture>
  </a>
</p>


<p align="center">
  <img src="assets/app-icon/hicolor/256x256/apps/ai.storyteller.vectorcraft.png" width="128" height="128" alt="VectorCraft icon: an engraved dragon on a red tile">
</p>

<h1 align="center">VectorCraft</h1>

<p align="center">
  <b>Vector illustration; an open-source, modern vector art application, built in pure Rust.</b>
</p>

<p align="center">
  A fast, open-source vector illustration workflow. It runs natively on
  macOS, Windows, Linux and FreeBSD, and in the browser via WebAssembly. Built by the ArtCraft team.
</p>

<p align="center">
  <img alt="Status: in active development" src="https://img.shields.io/badge/status-in%20active%20development-e8573f?style=flat-square">
  <img alt="Written in pure Rust" src="https://img.shields.io/badge/pure-Rust-b83a24?style=flat-square&logo=rust&logoColor=white">
  <img alt="Runs on macOS, Windows, Linux, FreeBSD and the web" src="https://img.shields.io/badge/runs%20on-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20FreeBSD%20%C2%B7%20Web-555555?style=flat-square">
  <img alt="MCP server for agents" src="https://img.shields.io/badge/agents-MCP%20server-555555?style=flat-square">
  <img alt="License: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-555555?style=flat-square">
  <br>
  <a href="https://sonarcloud.io/project/overview?id=storytold_vectorcraft"><img alt="Scanned by SonarCloud" src="https://img.shields.io/badge/Scanned_by-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white"></a>
  <a href="https://coderabbit.ai"><img alt="Reviewed by CodeRabbit" src="https://img.shields.io/coderabbit/prs/github/storytold/vectorcraft?style=flat-square&label=Reviewed%20by%20CodeRabbit&logo=coderabbit"></a>
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Join the ArtCraft community on Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="https://getartcraft.com/apps/vectorcraft"><b>VectorCraft on getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">All Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/shot-1-neon.png" alt="VectorCraft editing the Neon Drive poster: the title is selected, the Appearance panel shows the settings of its live Outer Glow, and the Properties panel shows its character settings" width="100%">
  <br><sub><b>Neon Drive</b>: a Pathfinder-cut sun, live Outer Glow on the type and grid, and clipping masks · <code>examples/neon-drive.vectorcraft</code></sub>
</p>

> [!NOTE]
> **ArtCraft is a community of artists from all walks of life.** Digital, generative, music,
> games &mdash; if you make things, you're one of us. **[Come say hi on Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#a-look-around">A look around</a> ·
  <a href="#made-in-vectorcraft">Made in VectorCraft</a> ·
  <a href="#why-vectorcraft">Why VectorCraft</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#status">Status</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#the-crafting-apps">The Crafting Apps</a> ·
  <a href="#license-and-credits">License</a>
</p>

## A look around

<table>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-2-ribbons.png" alt="Three live blend ribbons clipped to the artboard, one selected with its key paths showing; the Layers panel lists the clip group, the blends and the selected blend's two key paths" width="100%">
  <p align="center"><sub><b>Live Blends and Layers</b>: editable key paths, smooth colour, every object a row</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-4-bezier.png" alt="Direct Selection tool showing anchor points and Bézier handles on a crescent built with Pathfinder, with the contextual task bar below it" width="100%">
  <p align="center"><sub><b>Pen and Direct Selection</b>: real Bézier anchors and handles, plus a contextual task bar</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-6-revolve.png" alt="A still life of a vase, a bowl, a sphere and a bottle made with 3D Revolve; the vase is selected and the Revolve dialog shows its rotation, cap and view settings beside the rotation gizmo" width="100%">
  <p align="center"><sub><b>3D Revolve</b>: smooth vector shading, caps and a rotation gizmo · <code>examples/still-life.vectorcraft</code></sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-7-dimensions.png" alt="A bracket drawing in the light theme with linear, angular, diameter and radius dimensions; the Dimension tool is active and the Properties panel shows the selected dimension's units, precision and style" width="100%">
  <p align="center"><sub><b>Dimension tool</b>: lengths, angles and radii that follow the art they measure · <code>examples/bracket-drawing.vectorcraft</code></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-5-perspective.png" alt="Two lit building facades drawn on the left and right planes of a two-point perspective grid at sunset, with the Perspective Selection tool and the Plane Switching Widget" width="100%">
  <p align="center"><sub><b>Perspective Grid</b>: art attached to its planes stays editable in perspective · <code>examples/perspective-city.vectorcraft</code></sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-3-sheet.png" alt="Four artboards in the light UI theme: Pathfinder, Gradient Mesh, radial Repeat and Envelope Distort" width="100%">
  <p align="center"><sub><b>Multiple artboards, light theme</b>: Pathfinder · Gradient Mesh · live radial Repeat · Envelope Distort · <code>examples/feature-sheet.vectorcraft</code></sub></p>
</td>
</tr>
</table>

## Made in VectorCraft

Every piece below was built entirely through VectorCraft's command API, the same one the MCP server
exposes to agents, and exported by VectorCraft's own renderer. The source files are in
[`examples/`](examples).

<table>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/art-neon-drive.png" alt="Neon Drive synthwave poster: a striped orange sun setting between purple mountains over a glowing pink grid" width="100%">
  <p align="center"><sub><b>Neon Drive</b>: synthwave poster with glowing type and grid</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/dusk-poster.png" alt="Dusk poster: a gradient sky with stars and birds, a glowing sun behind layered purple mountains and pine trees" width="100%">
  <p align="center"><sub><b>Dusk</b>: gradient sky, glowing sun, layered mountains</sub></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
  <img src="docs/images/art-ribbons.png" alt="Live Blends: three wide ribbons blending yellow to pink and teal to purple, crossing over a dark background" width="100%">
  <p align="center"><sub><b>Live Blends</b>: 70 steps, smooth colour, editable spines</sub></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
  <img src="docs/images/art-still-life.png" alt="Still life: a teal vase, a coral bowl, a white sphere and a mustard bottle on a warm table, all made with 3D Revolve" width="100%">
  <p align="center"><sub><b>Still Life</b>: four revolved profiles with smooth vector shading</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/art-repeat.png" alt="Radial Repeat mandala: teal petals around a coral center, ringed by yellow dots" width="100%">
  <p align="center"><sub><b>Radial Repeat</b>: a live mandala</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/art-envelope.png" alt="Envelope Distort: rainbow stripes and the word WARP bent into a waving flag" width="100%">
  <p align="center"><sub><b>Envelope Distort</b>: striped type warped into a flag</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/art-mesh.png" alt="Gradient Mesh: three softly shaded purple, pink and cyan spheres on a dark background" width="100%">
  <p align="center"><sub><b>Gradient Mesh</b>: shaded spheres</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/art-pathfinder.png" alt="Pathfinder: a purple gradient crescent moon and three orange stars on a peach background" width="100%">
  <p align="center"><sub><b>Pathfinder</b>: a crescent and stars from exact booleans</sub></p>
</td>
</tr>
</table>

## Why VectorCraft

- **Familiar.** A familiar layout, tools, menus, panels and shortcuts: the Pen, Direct Selection,
  Pathfinder, Smart Guides, Appearance, Swatches, Layers and more. You already know how to use it.
- **Fast.** Multithreaded SIMD rendering off the UI thread. 20,000 shapes render in about 27 ms at
  full retina resolution while the interface stays at 120 fps.
- **Robust.** Exact curve booleans (no "cannot perform operation"), unlimited undo via structural
  sharing, and property-tested file round trips.
- **Open.** A documented native format (`.vectorcraft`, JSON), first-class SVG, PDF (and
  PDF-compatible `.ai`) import and export, PNG/JPEG/WebP export, Export for Screens, and SVGZ,
  templates, GIF, TIFF and BMP on open.
- **Agent-native.** Every menu item, tool gesture, panel and dialog can be driven over a JSON
  control channel and an **MCP server**, so Claude and other agents can draw, edit and export the
  way a person does.
- **Everywhere.** One codebase for the desktop apps and the same UI in the browser.

## Quick start

For posters and sewing patterns, see [Print a large poster across multiple pages](docs/print-tiling.md).

```sh
git clone https://github.com/storytold/vectorcraft
cd vectorcraft

cargo run --release -p vectorcraft                          # desktop app
cargo run --release -p vectorcraft -- examples/dusk-poster.vectorcraft
cargo run --release -p vectorcraft -- --control 7979        # + JSON control channel
cargo run --release -p vectorcraft-cli -- mcp               # MCP server (stdio)
cargo run --release -p vectorcraft-cli -- run --in examples/ribbons.vectorcraft --export out.pdf   # headless batch
cargo run --release -p vectorcraft-cli -- bench examples/neon-drive.vectorcraft                   # render timing
cargo xtask bundle                                        # dist/VectorCraft.app (macOS)
cd apps/vectorcraft-web && trunk build --release            # web build → dist/web
cargo xtask ci                                            # fmt, clippy, tests, layering, wasm, vendor names
```

For text and custom letter shapes, see [Typography and Custom Lettering](docs/typography-lettering.md).

Japanese fonts come from [storytold/craft-fonts](https://github.com/storytold/craft-fonts), an optional
build input (releases always use it): `CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p vectorcraft` (an absolute path).
Without it, Japanese text uses the installed system fonts. See [`docs/development.md`](docs/development.md#fonts-craft-fonts-optional-build-input).

On machines with two graphics processors, VectorCraft renders on the power-saving (integrated) one by default on
Windows and macOS, and on the one the desktop runs on under Linux. To choose, use **Preferences › Performance ›
Graphics Processor** and restart. If a graphics processor can't show the window, VectorCraft starts again on the
next one. To pick one when starting the app, set `WGPU_POWER_PREF=high` (or `low`), or `WGPU_ADAPTER_NAME` to part of
its name, such as `WGPU_ADAPTER_NAME=nvidia` (see [`docs/development.md`](docs/development.md#desktop-graphics-processor)).

On native Wayland, winit 0.30 does not deliver dropped files. To open an SVG, use File › Open;
to place artwork in the current document, copy and paste the file in a file manager. For file
drag-and-drop, set **Preferences › Performance › Linux Display Server** to **X11 (XWayland)** and restart, or start
the app with `WAYLAND_DISPLAY= vectorcraft`: the window then opens through XWayland, where drops work
(see [`docs/development.md`](docs/development.md#linux-wayland-and-x11)).

On Linux with Wayland, under KDE Plasma 6.3 or later and under GNOME, VectorCraft can't get a drawing tablet's pen
input on native Wayland yet (#491, #2028). When a pen is attached as VectorCraft starts, the window opens through
XWayland, where the pen works as a mouse and the app reads its pressure (#4967; `VECTORCRAFT_NATIVE_WAYLAND=1` keeps
Wayland). For a pen attached later, set the same preference to **X11 (XWayland)** and restart, or start the app with
`WAYLAND_DISPLAY= vectorcraft` (see [`docs/development.md`](docs/development.md#linux-wayland-and-x11)).

### Use it from Claude Code and other agents

Register the MCP server with Claude Code:

```sh
claude mcp add vectorcraft -- /path/to/vectorcraft-cli mcp
```

To keep an agent to one project's files, give it folders to read and write (the same flags as PhotoCraft):

```sh
claude mcp add vectorcraft -- /path/to/vectorcraft-cli mcp --automation-read-root /work/project --automation-write-root /work/project
```

The details are in [`docs/mcp.md`](docs/mcp.md) and [`docs/control-protocol.md`](docs/control-protocol.md).

## Status

VectorCraft is under active development. [**ROADMAP.md**](ROADMAP.md) has the stage, the numbers by dimension
and what's next; [`docs/target-app-parity.md`](docs/target-app-parity.md) the full parity assessment and
[`docs/gaps.md`](docs/gaps.md) the ranked list of what's missing.

**Where we are (2026-11-30): alpha.** About 96% of core menu items, tools, effects and formats exist
(99.9% of menu items do something), feature depth is ~79%, and we estimate ~65% ready for real work for a mainstream illustrator (~67% across all tracked features): everyday
vector illustration is close to usable: drawing and path tools,
Pathfinder and Shape Builder, paint, gradients, appearance and transparency, type with styles, threading and Hebrew/Arabic bidirectional layout, and
files (SVG, PDF and PDF-compatible `.ai` with PDF/X, legacy version 7 `.ai` keeping layers, groups and type, EPS, DXF, EMF/WMF, raster formats, PSD out, PSD/PSB opened with their layers and placed as their merged image, JPEG XL in, Print, Package).
Affinity documents (`.af` from Affinity 3, `.afdesign`, `.afpub` and, by their content, `.afphoto` from Affinity 1 and 2) open
and place natively: layers, groups, artboards and pages, curves and shapes, fills, gradients and strokes, clipping
and masks, text with each paragraph's indents, spacing and leading, tables (as text frames and lines), master
pages, shadows, glows, outlines and overlays, embedded Affinity documents and images, with what didn't come in
(adjustments, blurs, bevels, brushes…) listed in the import warning; a file whose native data can't be read opens as its embedded preview, saying why. VectorCraft
doesn't write Affinity files. Current `.af` validation includes 33 pinned files, native save/reload
and every-board SVG/PDF/PSD export, with fixes for Affinity 3 artboards, source-backed JPEGs and text runs.
[Scope and limits](crates/affinity/README.md); [source audit and remaining gaps](docs/affinity-validation.md).
The interface
speaks English, German, Japanese, Korean, Vietnamese, Traditional and Simplified Chinese, Spanish, French, Hungarian, Italian, Polish, Brazilian Portuguese, Russian, Swedish, Ukrainian, Finnish, Bulgarian, Greek, Czech, Georgian and Catalan;
[localization-parity.md](docs/localization-parity.md) has the details.
The scores are self-assessed from our code against public documentation;
[target-app-parity.md](docs/target-app-parity.md#how-this-was-measured-2026-10-10) explains how far to trust them.

All 57 approximated Photoshop-style raster filters are available. The Effect Gallery includes filter thumbnails and an in-dialog preview.

**What's missing:**
- reliable exchange of .ai files (layer structure in real files; the editing copy a save writes keeps live effects only on paths, compound paths and groups that qualify (at most a fill and a stroke, a non-zero fill rule when filled, no large canvas) and whose appearance and effects the art-style writer supports (see [docs/file-format-parity.md](docs/file-format-parity.md)), leaves out other objects' effects other than geometry effects, and writes live objects as their art);
- an interaction-fidelity pass covering every tool's modifiers and small behaviours;
- the rest of 3D and Materials (base and Adobe Substance materials, shadows from lights after the first, ray-traced rendering, Turntable; see [docs/three-d.md](docs/three-d.md));
- CJK composition for vertical type (vertical type itself has initial support, with a Japanese interface);
- scripting, and the rest of Variables (image and graph kinds, dataset import);
- generative AI features.

**Where we're going:** next is the interaction-fidelity pass, `.ai` files from real users and start-up stability,
alongside the raster-effects package; then type, recent additions and 3D. The ranked list is in
[`docs/gaps.md`](docs/gaps.md).

**Workspace:** `crates/{geom, color, doc, pathops, text, effects, three-d, trace, brush, plugins, render, svg, pdf, eps, cad, metafile, affinity, format, tools, engine, js, scriptcheck, apischema, ui-egui, mcp, testkit}`
and `apps/{vectorcraft, vectorcraft-cli, vectorcraft-plugin-worker, vectorcraft-thumbnail-handler, vectorcraft-web}`. The egui frontend is its own crate, so
the UI can be swapped without touching the engine.

Agent and contributor rules are the shared rules in
[`AGENTS.md`](AGENTS.md), which also lists the checks for the crates you change; [`docs/development.md`](docs/development.md#robustness-vectorcraft-never-crashes)
explains how VectorCraft avoids crashing, and [`docs/releasing.md`](docs/releasing.md) how releases are built,
signed and published. Every bundled asset is listed with its licence in [`ASSETS.md`](ASSETS.md).

## System Overview
VectorCraft's root Cargo workspace (`edition = "2024"`, `version = "0.25.1"`, `MIT OR Apache-2.0`) partitions the codebase into five top-level code directories:

1. **`crates/` (26 `vectorcraft-*` workspace libraries)**: Forms the core pure-Rust, panic-free, `unsafe`-forbidden layered architecture atop `storytold/craft-libs` (`craft` and `craft-*` crates including `craft-cms`, `craft-pdf`, `craft-affinity`, `craft-svg`, `craft-eps`, `craft-dxf`, `craft-metafile`, `craft-image-codecs`, `craft-psd`, `craft-jxl`, `craft-nightly`, etc.). Lower layers cover geometry/math (`geom`, `pathops`, `color`, `three-d`), typography, plug-ins, and styling (`text`, `brush`, `effects`, `trace`, `plugins`), document model and codecs (`doc`, `format`, `svg`, `pdf`, `eps`, `cad`, `metafile`, `affinity`), and orchestration/extensibility (`tools`, `engine`, `js`, `scriptcheck`, `apischema`, `mcp`, `testkit`). `crates/ui-egui` sits at the top UI layer over `craft` UI/platform capabilities, strictly separated from `crates/engine` (verified by `cargo xtask layers` so nothing below L6 depends on `egui`, `eframe`, `winit`, or `rfd`).

2. **`apps/` (5 application crates)**:
   - `apps/vectorcraft`: Native desktop GUI binary (macOS, Windows, Linux, FreeBSD) hosting `ui-egui` over `eframe`/`wgpu`, plus `build.rs` build-channel/Windows resource embedding and OS integration modules for GPU adapter fallback/restart, single-instance IPC, `craft::automation::server` JSON `--control <port>` listener, hang watchdog, display ICC profiles, system/tablet input, rotating logs, clipboard, and direct/spooler printing.
   - `apps/vectorcraft-cli`: Headless automation, batch runner (`run`), command catalog (`commands`), format converter (`convert`), metadata inspector (`info`), PNG `thumbnail` generator, renderer/IO benchmarking (`bench`, `perf`), and stdio MCP server (`mcp`, using TCP only as an outbound `--connect` client to a running desktop `--control` listener) sharing the desktop store/font setup and process-wide file-access confinement.
   - `apps/vectorcraft-plugin-worker`: `wasm32` Web Worker binary built alongside `apps/vectorcraft-web` by Trunk to validate and run plug-in filters off the browser UI thread via `vectorcraft_plugins::worker::Worker`.
   - `apps/vectorcraft-thumbnail-handler`: Windows Explorer COM thumbnail provider `cdylib` (`IInitializeWithStream` + `IThumbnailProvider`) rendering `.vectorcraft`, `.drawcraft`, and `.vctemplate` previews via `vectorcraft-cli.exe thumbnail`.
   - `apps/vectorcraft-web`: `wasm32` browser target running `eframe::WebRunner` (WebGPU/WebGL2) with browser `WebLocks` recovery storage in `localStorage`, SRI-validated startup/background/on-demand font fetching, `window.vectorcraft` JS page API, Apple Pencil/stylus pointer mapping, Web Worker plug-in hosting, and browser print/download/file integrations.

3. **`packaging/` (release environment, manifest checks, nightly helpers, and platform packagers)**: Provides shared `env.sh`, `check-app-specific.sh`, `icons.sh`, `nightly-common.sh`, `nightly_paths.py`, `nightly-archive.py`, and `nightly-icons.py` alongside platform packagers in `freebsd/`, `linux/`, `macos/`, `web/`, and `windows/`.

4. **`scripts/` (CI maintenance automation)**: Houses `ci-clear-rolling-cache.py`, which coordinates GitHub Actions cache eviction for nightly cold builds once `gate / cache warm (...)` enters its `Post Setup` save step.

5. **`xtask/` (workspace automation & verification CLI)**: Implements `cargo xtask` subcommands for sequential and sharded CI verification (`ci`, `ci shard`, `ci warm`, `shards`, `test`, `wasm`), architectural/attribution/grant-site/test-quality lints (`layers`, `pdf-deps`, `assets`, `brands`, `grant-sites`, `cursors`, `test-lint`, `i18n-report`, `ui-commands`), SHA-256-verified corpus runners (`corpus`, `scripts`, `test262`), packaging tooling (`bundle`, `ico`, `web-fonts`), and workspace `version`/`stats` reporting.

## Subdirectories & System Boundaries
- [apps](./apps/README.md) - `apps` groups VectorCraft's five runnable application crates: `vectorcraft` (desktop GUI), `vectorcraft-cli` (headless CLI and MCP server), `vectorcraft-plugin-worker` (`wasm32` plug-in Web Worker), `vectorcraft-thumbnail-handler` (Windows Explorer COM thumbnail provider), and `vectorcraft-web` (`wasm32` browser app).
- [crates](./crates/README.md) - The `crates` directory contains VectorCraft's 26 workspace library crates (`vectorcraft-*`), spanning core geometry, color, typography, rendering, effects, document state, format codecs, engine orchestration, scripting/plug-ins, automation, testing, and the `egui` UI. Together they implement VectorCraft's layered, `#![forbid(unsafe_code)]` and panic-free architecture atop shared `craft` and `craft-*` dependencies.
- [packaging](./packaging/README.md) - `packaging` provides shared environment setup (`env.sh`), Flatpak manifest identity validation (`check-app-specific.sh`), icon asset regeneration (`icons.sh`), `nightly-v1` build/archive/icon helpers, and platform-specific packagers under `freebsd/`, `linux/`, `macos/`, `web/`, and `windows/`.
- [scripts](./scripts/README.md) - `scripts` holds repository-level CI maintenance automation (`ci-clear-rolling-cache.py`) that safely evicts prior `-gate-crates-` GitHub Actions caches during nightly cold builds.
- [xtask](./xtask/README.md) - The `xtask` directory contains the workspace `xtask` package (`serde_json` only), whose `xtask/src` subsystem implements the `cargo xtask` CLI for CI execution, repository lints, SHA-256-verified corpus workflows, packaging, and workspace management.

## Global Invariants
- [Cargo.toml] [AGENTS.md] [crates] [apps/vectorcraft-thumbnail-handler/src/com.rs] Workspace-wide safety and panic-free lints: `[workspace.lints]` denies `unsafe_code`, `unwrap_used`, `expect_used`, `panic`, `todo`, `unimplemented`, `unreachable`, `cognitive_complexity`, `too_many_arguments`, and `wildcard_imports` across library crates (`crates/*`, `#![forbid(unsafe_code)]`) and CLI (`apps/vectorcraft-cli/src/main.rs` `#![deny(unsafe_code)]`). Raw `unsafe` calls are permitted only inside scoped `allow(unsafe_code)` OS/COM integration modules in `apps/vectorcraft/src` and `apps/vectorcraft-thumbnail-handler/src/com.rs`. Every GUI/control/MCP entry point wraps execution in `vectorcraft_engine::guard::catch_panic` (`apps/vectorcraft/src/main.rs`, `crates/ui-egui/src/app.rs`, `crates/mcp/src/tools/dispatch.rs`), poisoned mutexes recover via `PoisonError::into_inner`, and re-entrant thread-local borrows use `try_borrow_mut()`.
- [AGENTS.md] [crates] [xtask/src/layers.rs] Strict workspace layering and GUI-independent command parity: `crates/ui-egui` is isolated from `crates/engine` so the UI can be swapped without modifying the engine, and `cargo xtask layers` enforces that no crate below L6 (`UI_MIN_LAYER = 6`) depends on `egui`, `eframe`, `winit`, or `rfd` (with `xtask/src/ui_commands.rs` verifying `crates/mcp/src/ui_catalog.rs` stays synced with `crates/ui-egui/src/menus/ui_commands.rs`). Every menu item, tool gesture, panel, and dialog operates through the Command API (`crates/engine/src/cmd/*`), enabling headless execution via `vectorcraft-cli`, the desktop JSON control channel (`apps/vectorcraft/src/main.rs`), the browser `PageApi` (`apps/vectorcraft-web/src/api.rs`), and the MCP server (`crates/mcp/src`).
- [AGENTS.md] [apps/vectorcraft/src/main.rs] [apps/vectorcraft-cli/src/main.rs] [xtask/src/grant_sites.rs] Process-wide automation, file-access confinement, and plug-in grant safety: `--automation-read-root` and `--automation-write-root` (and `VECTORCRAFT_AUTOMATION_READ_ROOT` / `_WRITE_ROOT` in `vectorcraft`) are optional (`AutomationRoots::new` returns `Ok(None)` when neither flag nor env var is provided, failing startup if any configured root is invalid). `file_access::confine_process` is called whenever `Some(roots)` is configured (in `vectorcraft-cli mcp` or when `vectorcraft --control <port>` starts listening), while `vectorcraft-cli mcp --connect` rejects root flags because the running desktop `--control` host enforces its own roots. Confined MCP servers skip desktop store attachment and reject `--allow-plugin-grants`; desktop UI/input/preference saves execute inside `file_access::unconfined(...)` while clipboard file pastes enforce `file_access::check_read` (`apps/vectorcraft/src/clipboard.rs`) and reject non-`file:`, non-local, query-bearing, and non-UTF-8 URIs. Shipped plug-in grant/install call sites are verified by `cargo xtask grant-sites`, with grants authenticated via HMAC-SHA-256 keys in `crates/engine/src/store/grant_keys.rs`.
- [apps/vectorcraft/src] [apps/vectorcraft-cli/src] [apps/vectorcraft-web/src] [crates/ui-egui/src] [crates/engine/src] Bounded hostile-input parsing, resource budgets, and network/IPC limits: All external boundaries enforce explicit size, count, and deadline invariants. Examples include CLI `--commands` capped at `64 MiB` and `100_000` steps (`apps/vectorcraft-cli/src/main.rs`), `thumbnail` inputs capped at `256 MiB` and `20s` (`apps/vectorcraft-cli/src/main.rs`, `apps/vectorcraft-thumbnail-handler/src/lib.rs`), desktop control-channel lines and reply deadlines bounded by `Instant` (`apps/vectorcraft/src/control_deadlines.rs`) and drag steps capped at `MAX_DRAG_STEPS` (`256`, `crates/ui-egui/src/control.rs`), single-instance IPC capped at `64 KiB` and `256` files with constant-time token compare (`apps/vectorcraft/src/single_instance.rs`), clipboard bitmaps capped at `32_768` px per side, `64 MiB`, and `1024` URIs (`apps/vectorcraft/src/clipboard.rs`), logs capped at `16 MiB` (`KEEP = 2`) and hang reports at `64 KiB` (`apps/vectorcraft/src`), scripts capped at `MAX_SOURCE_BYTES` (`8 MiB`, `crates/engine/src/script/mod.rs`), web saved files capped at `16` and SRI-enforced font fetches bounded by timeouts (`apps/vectorcraft-web/src`), and Affinity imports bounded by `vectorcraft_affinity::Limits` (`crates/affinity`).
- [Cargo.toml] [apps/vectorcraft-web/src/web.rs] [apps/vectorcraft/src/gpu.rs] [packaging/env.sh] Pure-Rust multi-target architecture and optional-font build contract: VectorCraft uses pure Rust across macOS, Windows, Linux, FreeBSD, and `wasm32` (requiring WebAssembly SIMD in browsers, with no JS/TS app framework, Tauri, Electron, or webview). `CRAFT_FONTS_DIR` is optional for local/library builds (`default-features = false` on `vectorcraft-text` and `vectorcraft-engine` in `Cargo.toml`), while release builds embed `storytold/craft-fonts`. Graphics failures recover deterministically: desktop restarts across ranked `wgpu` adapters while skipping crashed keys (`apps/vectorcraft/src/gpu.rs`), and web restarts are bounded at `MAX_RESTARTS = 3` before falling back to a recovery notice (`apps/vectorcraft-web/src/web.rs`).
- [Cargo.toml] [crates/affinity] [AGENTS.md] [README.md] Format fidelity, legacy migration, and clean-room/licensing boundaries: Workspace code is dual-licensed `MIT OR Apache-2.0` with third-party asset provenance in `ASSETS.md`/`NOTICE`, `craft-fonts` under SIL OFL 1.1, and ArtCraft brand trademarks excluded under `docs/brand/LICENSE-brand.txt`. Legacy `.drawcraft` files and preferences migrate cleanly (isolated/portable profiles excluded, `apps/vectorcraft/src/profile.rs`, `apps/vectorcraft/src/launch_profile.rs`), Affinity documents (`.af`/`.afdesign`/`.afpub`/`.afphoto`) are import/place-only with private metadata stripped and unreadable native payloads falling back to read-only embedded PNG previews (`crates/affinity`, `crates/engine/src/cmd/fileio/affinity`), and PDF-compatible `.ai` editing copies preserve live effects only on qualifying paths, compounds, and groups (`crates/eps`).
- [xtask] [packaging] [scripts] Packaging, manifest, and CI verification invariants: `packaging/check-app-specific.sh` and `packaging/icons.sh` enforce strict bash (`set -euo pipefail`), verify Flatpak manifest identity (`id == "ai.storyteller.vectorcraft"`, `command == "vectorcraft"`, matching runtime/sdk/finish-args), and validate `vectorcraft.svg` viewBox rewrites; `packaging/env.sh` fails on empty version resolution; `scripts/ci-clear-rolling-cache.py` never deletes `-gate-crates-` caches before `Post Setup` starts and deletes only entries strictly older than `run_started_at`; `cargo xtask corpus --affinity` verifies pinned corpus files by SHA-256; and `cargo xtask ci` gates formatting, clippy, tests, crate layering (`layers`), `pdf-deps`, `grant-sites`, `ui-commands`, `test-lint`, `wasm` builds, asset attribution (`assets`), and trademark/vendor-name checks (`brands`).

## Global Side Effects
- [apps/vectorcraft/src] Desktop windowing, GPU lifecycle, and OS input/display integration: Launches native windows (using XWayland on Linux when a pen is attached unless `VECTORCRAFT_NATIVE_WAYLAND=1` is set), ranks and initializes `wgpu` adapters (persisting `graphics-start.json` and exec-restarting with `VECTORCRAFT_GPU_SKIP` on startup failure), spawns a `hang-watch` thread writing/rotating `hang-report-*.txt`, reads display ICC profiles (D-Bus `colord`, X11 RandR, Win32 DisplayConfig/ICM, macOS `CAMetalLayer`), configures Wayland cursor themes (`XCURSOR_*/gsettings`), and installs platform menus, global panic/`openURLs` hooks, and stylus/tablet monitors (AppKit, XInput2, Win32 `WM_POINTER*`/Wintab/Alt-code hooks).
- [apps/vectorcraft-web/src] [apps/vectorcraft-plugin-worker/src] Browser DOM, WebGPU/WebGL2, Web Workers, storage, and network font integration: Mutates DOM elements (`#vectorcraft_canvas`, `#vectorcraft_loading`, hidden download `<a>` links, `#vectorcraft-print-frame` PDF print `<iframe>`), installs global `window.vectorcraft` JS API and capturing pointer/touch/key/paste/drag listeners, spawns `DedicatedWorkerGlobalScope` plug-in Web Workers (`vectorcraft-plugin-worker`), persists base64 recovery data in `window.local_storage()` under `vectorcraft-recovery/` guarded by `navigator.locks`, performs SRI-verified HTTP fetch requests for startup/background/on-demand fonts updating `FontDb::global()`, and delegates browser file picking via `craft::platform::browser_files::BrowserFiles`.
- [apps/vectorcraft/src] [apps/vectorcraft-cli/src] [crates/mcp/src] Automation IPC, MCP server, and single-instance networking: `vectorcraft --control <port>` binds a TCP JSON-lines listener on `127.0.0.1:<port>` via `craft::automation::server`; `vectorcraft-cli mcp` serves MCP JSON-RPC over stdin/stdout (optionally connecting over TCP to a running GUI instance); and desktop single-instance IPC writes `instance.json` (`0o600` on Unix) and listens on `127.0.0.1:0` to forward file-open requests across processes.
- [apps/vectorcraft/src] [apps/vectorcraft-cli/src] [crates/engine/src] [crates/affinity] Document I/O, preferences, stores, and logging: Reads, imports, and exports vector/raster/document formats (`.vectorcraft`/`.drawcraft`, SVG/SVGZ, PDF, `.ai`, EPS, DXF/HP-GL, CDR, EMF/WMF/PICT, raster/JXL/HEIF/JP2, PSD/PSB, Affinity), populating engine document state and generating import warnings; reads, migrates, backs up, and atomically writes `AppSettings` preferences, HMAC grant keys (`crates/engine/src/store/grant_keys.rs`), and desktop store directories (scripts, plugins, ICC profiles, presets, dictionaries, templates); and writes/rotates `vectorcraft.log`.
- [apps/vectorcraft/src] [apps/vectorcraft-cli/src] [apps/vectorcraft-thumbnail-handler/src] OS clipboard, D-Bus portals, shell extensions, external process spawning, and printing: Reads and writes OS clipboards (`NSPasteboard`, Win32 clipboard, Wayland data-device pipes, `arboard`); registers the Windows Explorer COM thumbnail provider (`HKCU\Software\Classes`) and spawns `vectorcraft-cli.exe thumbnail`; launches OS file managers, browsers, editors, PhotoCraft, and printer setup utilities; submits jobs to OS print spoolers; and on Windows reads `HKLM` printer/TCP-port registry keys to stream PJL-framed PDF bytes over TCP port 9100 (`apps/vectorcraft/src/printing/direct_pdf.rs`).
- [packaging] [scripts] [xtask] [apps/vectorcraft/build.rs] [apps/vectorcraft-cli/src] Build, packaging, CI cache, corpus, and system-telemetry side effects: `apps/vectorcraft/build.rs` compiles Windows `.ico`/`VERSIONINFO` resources; `packaging/icons.sh` and `packaging/nightly-icons.py` regenerate PNG/SVG/`.ico`/`.icns` assets; `packaging/env.sh` creates `dist/release` and copies license/font-OFL docs; `cargo xtask bundle` and `trunk build --release` emit `dist/VectorCraft.app` and `dist/web`; `scripts/ci-clear-rolling-cache.py` deletes old `-gate-crates-` GitHub Actions caches via `gh api`; `cargo xtask corpus` downloads SHA-256-verified corpus files; and `vectorcraft-cli perf` queries OS CPU load and RSS memory (`sysctl`, `/proc`, `ps`, Win32 `GetSystemTimes`/`GetProcessMemoryInfo`).

## System Verification
- Run: `cargo test`
- Full CI suite: `cargo xtask ci`

## Downloads

**New to VectorCraft?** Download it from the [VectorCraft page on getartcraft.com](https://getartcraft.com/apps/vectorcraft). That's the easiest way to install it.

**Want a specific build or format?** On GitHub, the [latest release](https://github.com/storytold/vectorcraft/releases/latest) has every build listed below, and [all releases](https://github.com/storytold/vectorcraft/releases) has earlier versions and their notes. `<ver>` in the file names is the version number, and `SHA256SUMS.txt` lists a checksum for every file.

### Windows

| Build | Installer | Portable |
|---|---|---|
| x64 (64-bit Intel/AMD) | `vectorcraft-<ver>-windows-x64.msi` | `vectorcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon and other ARM PCs) | `vectorcraft-<ver>-windows-arm64.msi` | `vectorcraft-<ver>-windows-arm64-portable.zip` |

For 32-bit Windows, [VectorCraft v0.22.0](https://github.com/storytold/vectorcraft/releases/tag/v0.22.0)
was the last release with both an x86 MSI and portable ZIP.

Installers and executables are code-signed.

### macOS

| Build | File | Notes |
|---|---|---|
| App, universal (Apple silicon + Intel) | `vectorcraft-<ver>-macos-universal.dmg` | Signed and notarized |
| Command-line tool, universal | `vectorcraft-cli-<ver>-macos-universal.zip` | Signed and notarized |

### Linux

| Format | x86_64 | aarch64 (ARM64) | Notes |
|---|---|---|---|
| AppImage | `vectorcraft-<ver>-linux-x86_64.AppImage` | `vectorcraft-<ver>-linux-aarch64.AppImage` | Runs anywhere; updates itself with [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (`.zsync` files) |
| Flatpak | `vectorcraft-<ver>-linux-x86_64.flatpak` | `vectorcraft-<ver>-linux-aarch64.flatpak` | Sandboxed; `flatpak install --user <file>` |
| Debian/Ubuntu | `vectorcraft-<ver>-linux-x86_64.deb` | `vectorcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `vectorcraft-<ver>-linux-x86_64.rpm` | `vectorcraft-<ver>-linux-aarch64.rpm` | |
| Arch Linux | `vectorcraft-<ver>-linux-x86_64.pkg.tar.zst` | `vectorcraft-<ver>-linux-aarch64.pkg.tar.zst` | |
| Tarball | `vectorcraft-<ver>-linux-x86_64.tar.gz` | `vectorcraft-<ver>-linux-aarch64.tar.gz` | Unpack anywhere |

RISC-V (riscv64) packages are `vectorcraft-<ver>-linux-riscv64.deb`,
`vectorcraft-<ver>-linux-riscv64.rpm`, and `vectorcraft-<ver>-linux-riscv64.tar.gz`.

### FreeBSD

| Build | File |
|---|---|
| x86_64 | `vectorcraft-<ver>-freebsd-x86_64.tar.gz` |
| aarch64 (ARM64) | `vectorcraft-<ver>-freebsd-aarch64.tar.gz` |

### Web (WebAssembly)

| Build | File | Notes |
|---|---|---|
| Static site | `vectorcraft-web-<ver>.zip` | Runs in a browser with WebAssembly SIMD (Chrome/Edge 91, Firefox 89, Safari 16.4 or newer), see `packaging/web/README.md`; host it on any static server |

## The Crafting Apps

VectorCraft is one of the **Crafting Apps**: free, open-source creative tools from the
[ArtCraft](https://getartcraft.com/) team, each written from scratch in Rust and each able to
stand on its own.

| | App | What it's for | Code | Learn more |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Image editing: layers, masks, type and real PSD files | [GitHub](https://github.com/storytold/photocraft) | [Website](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Vector illustration | [GitHub](https://github.com/storytold/vectorcraft) | [Website](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Video editing, color and sound | [GitHub](https://github.com/storytold/filmcraft) | [Website](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Photo library and raw development | [GitHub](https://github.com/storytold/lightcraft) | [Website](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Reading, organizing and protecting PDFs | [GitHub](https://github.com/storytold/pdfcraft) | [Website](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Motion graphics and visual effects | [GitHub](https://github.com/storytold/effectcraft) | [Website](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Page layout and publishing | [GitHub](https://github.com/storytold/designcraft) | [Website](https://getartcraft.com/apps/designcraft) |
| <img src="https://raw.githubusercontent.com/storytold/figcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | Interface design and prototyping | [GitHub](https://github.com/storytold/figcraft) | [Website](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/wordcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png" alt="" width="32" height="32"> | **WordCraft** | Word processing and documents | [GitHub](https://github.com/storytold/wordcraft) | [Website](https://getartcraft.com/apps/wordcraft) |
| <img src="https://raw.githubusercontent.com/storytold/soundcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.soundcraft.png" alt="" width="32" height="32"> | **SoundCraft** | Audio recording and editing | [GitHub](https://github.com/storytold/soundcraft) | [Website](https://getartcraft.com/apps/soundcraft) |
| <img src="https://raw.githubusercontent.com/storytold/deckcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.deckcraft.png" alt="" width="32" height="32"> | **DeckCraft** | Presentations and slide decks | [GitHub](https://github.com/storytold/deckcraft) | [Website](https://getartcraft.com/apps/deckcraft) |
| <img src="https://raw.githubusercontent.com/storytold/cadcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.cadcraft.png" alt="" width="32" height="32"> | **CADCraft** | Computer-aided design | [GitHub](https://github.com/storytold/cadcraft) | [Website](https://getartcraft.com/apps/cadcraft) |
| <img src="https://raw.githubusercontent.com/storytold/gridcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.gridcraft.png" alt="" width="32" height="32"> | **GridCraft** | Spreadsheets and data | [GitHub](https://github.com/storytold/gridcraft) | [Website](https://getartcraft.com/apps/gridcraft) |
| <img src="https://raw.githubusercontent.com/storytold/texturecraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.texturecraft.png" alt="" width="32" height="32"> | **TextureCraft** | 3D texture painting | [GitHub](https://github.com/storytold/texturecraft) | [Website](https://getartcraft.com/apps/texturecraft) |
| <img src="https://raw.githubusercontent.com/storytold/craft-anything/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.craft-anything.png" alt="" width="32" height="32"> | **Craft Anything** | See how any software works, then build your own | [GitHub](https://github.com/storytold/craft-anything) | [Website](https://getartcraft.com/apps/craft-anything) |
| <img src="https://raw.githubusercontent.com/tangency-labs/solidcraft/main/assets/icons/app/linux/exports/hicolor/64x64/apps/io.tangencylabs.solidcraft.png" alt="" width="32" height="32"> | **SolidCraft** | Parametric 3D CAD by Tangency Labs (community app) | [GitHub](https://github.com/tangency-labs/solidcraft) | |

And [**ArtCraft**](https://getartcraft.com/) itself, our AI image and video studio for artists who want real control.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Join the ArtCraft community on Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Come make things with us</h3>

<p align="center">
  Our Discord is where artists of every kind hang out: people who paint, shoot, draw, cut film,
  set type, and people still figuring out what they like to make. Share what you're working on,
  ask for help, tell us what's broken, or tell us what you wish these tools could do.
  Whatever your medium and however long you've been at it, you're welcome here.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">The Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/vectorcraft">VectorCraft</a>
</p>

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=storytold/vectorcraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Fvectorcraft&type=date&legend=top-left)

## License and credits

VectorCraft is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 ArtCraft Team and the VectorCraft contributors. Required notices are in [NOTICE](NOTICE).

Bundled fonts, icons, images and other assets keep their own open licenses; each one is listed
with its author, source and license in [ASSETS.md](ASSETS.md). Release builds also embed the
fonts of [craft-fonts](https://github.com/storytold/craft-fonts/blob/main/ATTRIBUTION.md) (Japanese,
Simplified Chinese and Arabic faces; SIL Open Font License 1.1).

The app icon (an engraved dragon on VectorCraft red, `#e8573f`) is the owner's original artwork; its
palette and files are in [`assets/app-icon/`](assets/app-icon/README.md).

The ArtCraft name, wordmark and logos in [`docs/brand/`](docs/brand/) are trademarks of the
ArtCraft Team and are not covered by this license. They may be used only unmodified, and only as
part of this repository and VectorCraft, under [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks and modified versions must remove them.

<p align="center">
  <a href="https://getartcraft.com/"><img alt="ArtCraft" src="docs/brand/artcraft-mark.svg" width="28"></a><br>
  <sub>Made by the <a href="https://getartcraft.com/">ArtCraft</a> team and community.</sub>
</p>
