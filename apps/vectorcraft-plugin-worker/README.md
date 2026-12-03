# apps/vectorcraft-plugin-worker

## Overview
`apps/vectorcraft-plugin-worker` defines the unpublished `vectorcraft-plugin-worker` binary crate (`publish = false`) built alongside `apps/vectorcraft-web` by Trunk (`data-type="worker"` in `apps/vectorcraft-web/index.html`). On `wasm32`, it depends on `vectorcraft-plugins`, `wasm-bindgen`, `js-sys`, and `web-sys` (`DedicatedWorkerGlobalScope`, `MessageEvent`), delegating its worker runtime implementation to `src/main.rs`.

## Subdirectories & Boundaries
- [src](./src/README.md) - Implements the `vectorcraft-plugin-worker` Web Worker binary entrypoint (`main.rs`) wiring `DedicatedWorkerGlobalScope` `onmessage`/`post_message_with_transfer` to `vectorcraft_plugins::worker::Worker`.
