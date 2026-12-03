# apps

## Overview
Under `apps`, VectorCraft separates its runnable entrypoints and host-integration binaries by target environment while building on the workspace's shared `vectorcraft-*` and `craft-*` crates:
- `apps/vectorcraft` defines the desktop binary package (`publish = false`, `default-run = "vectorcraft"`) with `wgpu` and `accessibility` (`eframe/accesskit`) features, `build.rs` channel/version resolution and conditional Windows icon/`VERSIONINFO` resource embedding, and its `src/` runtime for lifecycle, IPC, GPU startup/recovery, hang watching, preferences/nightly sessions, and OS integrations.
- `apps/vectorcraft-cli` provides the command-line binary (`src/main.rs` and `src/perf.rs`) for the stdio MCP server, headless batch execution, format conversion, document inspection, PNG thumbnail generation, and synthetic performance benchmarks.
- `apps/vectorcraft-plugin-worker` provides the `wasm32` Web Worker binary (`src/main.rs`) built alongside `apps/vectorcraft-web` by Trunk to validate installed plug-in modules and run plug-in filters off the UI thread.
- `apps/vectorcraft-thumbnail-handler` provides the Windows Explorer COM thumbnail provider `cdylib` (`src/lib.rs` and Windows-only `src/com.rs`) implementing `IInitializeWithStream` and `IThumbnailProvider` via `vectorcraft-cli.exe thumbnail`.
- `apps/vectorcraft-web` targets `wasm32` browsers via `eframe::WebRunner` (WebGPU with WebGL2 fallback), housing the WASM host shell, the `window.vectorcraft` JavaScript control/file-transfer bridge, integrity-checked web-font loading, Web Worker plug-in hosting, and browser input, storage, and print integrations in `src/`.

## Subdirectories & Boundaries
- [vectorcraft](./vectorcraft/README.md) - Desktop binary package (`Cargo.toml`, `build.rs`) and runtime implementation in `src/` (including Windows direct PJL-over-TCP PDF printing in `src/printing/`).
- [vectorcraft-cli](./vectorcraft-cli/README.md) - Command-line binary crate (`mcp`, `run`, `commands`, `convert`, `info`, `thumbnail`, `bench`, `perf`) implemented in `src/main.rs` and `src/perf.rs`.
- [vectorcraft-plugin-worker](./vectorcraft-plugin-worker/README.md) - Web Worker binary crate (`src/main.rs`) running `vectorcraft_plugins::worker::Worker` over `DedicatedWorkerGlobalScope` `Uint8Array` messages for the browser build.
- [vectorcraft-thumbnail-handler](./vectorcraft-thumbnail-handler/README.md) - Windows Explorer COM thumbnail handler `cdylib` crate (`src/lib.rs` portable core, `src/com.rs` COM/DIB/HKCU server) for `.vectorcraft`, `.drawcraft`, and `.vctemplate` files.
- [vectorcraft-web](./vectorcraft-web/README.md) - Browser binary crate (`wasm32`) running VectorCraft via `eframe::WebRunner` (WebGPU/WebGL2), `window.vectorcraft` JS API, web-font fetching, Web Worker plug-ins, and browser host services in `src/`.
