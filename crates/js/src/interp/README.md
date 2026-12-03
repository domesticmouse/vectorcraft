# crates/js/src/interp

## Overview
`crates/js/src/interp` implements async function frame suspension and resumption (`async_function.rs`, ECMA-262 2017 §§25.5 and 6.2.3.1) for the `vectorcraft-js` interpreter (`Interp`). When an async function executes `await`, `Interp::suspend_frame` captures the top call frame, its operand slice, and its pending `finally` state into a heap-traceable `Activation`; when its promise settles, `Interp::restore_frame` restores the activation onto the call and operand stacks as a boundary frame.

## Interface
- [async_function.rs:ACTIVATION_BYTES] `pub(crate) const ACTIVATION_BYTES: usize = 128` — base heap byte estimate for a suspended `Activation`.
- [async_function.rs:SLOT_BYTES] `pub(crate) const SLOT_BYTES: usize = 16` — heap byte estimate per saved operand, `finally` mark, or `finally` site.
- [async_function.rs:Activation] `pub(crate) struct Activation` (with `pub(crate) promise: ObjId`) and `pub(crate)` methods `values()`, `ids()`, `codes()`, and `bytes()` — suspended async frame snapshot.
- [async_function.rs:Interp::async_promise] `pub(crate) fn async_promise(&self) -> Option<ObjId>` — returns the promise `ObjId` of the top frame when it runs an async function.
- [async_function.rs:Interp::start_async_call] `pub(crate) fn start_async_call(&mut self) -> JsResult<()>` — allocates a promise via `new_async_promise()` and binds it to the top frame.
- [async_function.rs:Interp::suspend_bytes] `pub(crate) fn suspend_bytes(&self) -> usize` — returns the estimated heap bytes (`ACTIVATION_BYTES + SLOT_BYTES * n`) required to suspend the top frame.
- [async_function.rs:Interp::suspend_frame] `pub(crate) fn suspend_frame(&mut self) -> JsResult<(Activation, bool)>` — pops the top async frame, splits off its operands and `finally` state, and returns `(Activation, frame.boundary)`.
- [async_function.rs:Interp::restore_frame] `pub(crate) fn restore_frame(&mut self, a: Activation) -> JsResult<()>` — pushes a suspended `Activation` back onto `self.frames` as a `boundary: true` frame and rebases its operands and `finally` slots.

## Invariants
- [async_function.rs:Activation::values] / [async_function.rs:Activation::ids] / [async_function.rs:Activation::codes] Yield every GC-managed value, object/environment ID (`callee`, `new_target`, `promise`, `marks`, `env`, `var_env`, `this_env`), and `Code` reference (`code`, `sites`) held by a suspended frame so unreachable activations are collected like ordinary objects.
- [async_function.rs:Interp::suspend_frame] Requires an active top frame with `async_promise: Some(..)` and `self.stack.len() >= frame.base`, returning `Abrupt::Internal` otherwise; converts `finally_marks` and `finally_sites` stack offsets to be relative to `frame.base`.
- [async_function.rs:Interp::restore_frame] Enforces `self.frames.len() < self.limits.frames` (`LimitKind::Frames`) before restoring, pushes operands via `self.push(v)?`, offsets restored `finally_marks`/`finally_sites` by the new `base`, and sets `boundary: true` on the restored `Frame`.
- [async_function.rs:Activation::bytes] / [async_function.rs:Interp::suspend_bytes] Use `saturating_add` and `saturating_mul` when computing byte estimates.

## Side Effects
- [async_function.rs:Interp::start_async_call] Allocates a promise on `self.heap` via `new_async_promise()` and mutates `async_promise` on the top `Frame`.
- [async_function.rs:Interp::suspend_frame] / [async_function.rs:Interp::restore_frame] Mutate `self.frames`, `self.stack`, `self.finally_marks`, and `self.finally_sites`.

## Verification
- Run: `cargo test -p vectorcraft-js`
