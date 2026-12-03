# apps/vectorcraft-plugin-worker/src

## Overview
`apps/vectorcraft-plugin-worker/src` contains the single-file binary entrypoint (`main.rs`) for VectorCraft's browser Web Worker that validates installed plug-in modules and executes plug-in filters off the main UI thread. On `wasm32`, it binds `DedicatedWorkerGlobalScope` to `vectorcraft_plugins::worker::Worker`, exchanging length-less binary messages as transferable `Uint8Array` payloads over `postMessage` and `onmessage`; on non-`wasm32` targets, it prints a browser-only notice to stderr.

## Interface
- [main.rs:main] Binary entry point (`fn main()`); on `#[cfg(target_arch = "wasm32")]` constructs `vectorcraft_plugins::worker::Worker`, installs a `DedicatedWorkerGlobalScope` `onmessage` handler, and signals readiness; on `#[cfg(not(target_arch = "wasm32"))]` writes a browser-only message to stderr

## Invariants
- [main.rs:main] On `wasm32`, transfers each outbound `Uint8Array` buffer (`post_message_with_transfer`) and leaks the `onmessage` `Closure` via `on_message.forget()` so the handler stays alive for the worker's lifetime; ignores `post_message_with_transfer` errors (leaving the page's time budget to terminate stalled runs)
- [main.rs:main] Uses `Rc<RefCell<Worker>>` on single-threaded `wasm32` worker execution and calls `worker.borrow().ready()` only after `scope.set_onmessage` is registered

## Side Effects
- [main.rs:main] On `wasm32`, obtains the global `DedicatedWorkerGlobalScope`, mutates `scope.set_onmessage`, leaks a JS `Closure`, and posts `Uint8Array` messages (with `ArrayBuffer` transfer) to the parent page via `post_message_with_transfer`
- [main.rs:main] On non-`wasm32`, writes a diagnostic line to `stderr` via `eprintln!`

## Verification
- Run: `cargo test -p vectorcraft-plugin-worker`
