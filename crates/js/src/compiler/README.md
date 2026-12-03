# crates/js/src/compiler

## Overview
`crates/js/src/compiler` holds the compiler's ECMAScript 2015 destructuring and `for (… of …)` lowering helpers in `pattern.rs`. It extends `FnCompiler<'_>` with bytecode generation for array and object destructuring patterns, assignment/binding write modes (`Mode`), default-value evaluation, iterator lifecycle management, and per-iteration lexical `BlockScope` handling for `for-of` loops.

## Interface
- [pattern.rs:Mode] `pub(super) enum Mode { Assign, Var, Lexical }` — selects how destructured targets are written (assignment stores, `var` references/writes, or lexical `InitVar` bindings).
- [pattern.rs:FnCompiler::is_pattern] `pub(super) fn is_pattern(&self, id: ExprId) -> bool` — checks whether an unparenthesized `ExprId` is `Expr::Array` or `Expr::Object`.
- [pattern.rs:FnCompiler::bound_keys] `pub(super) fn bound_keys(&self, binding: &Binding) -> Vec<Key>` — returns `Key` values for all names bound by a `Binding`.
- [pattern.rs:FnCompiler::destructure] `pub(super) fn destructure(&mut self, pattern: ExprId, mode: Mode) -> CResult<()>` — compiles array or object destructuring of the value on top of the stack under `mode`.
- [pattern.rs:FnCompiler::bind_to] `pub(super) fn bind_to(&mut self, binding: &Binding, mode: Mode) -> CResult<()>` — compiles binding initialization or assignment for a `Binding` (name or pattern).
- [pattern.rs:FnCompiler::for_of] `pub(super) fn for_of(&mut self, target: &ForInTarget, iterable: ExprId, body: StmtId, labels: Vec<String>) -> CResult<()>` — compiles `for (target of iterable) body` loops with optional lexical iteration scopes and early-exit iterator closing.
- [pattern.rs:FnCompiler::hidden_param] `pub(super) fn hidden_param(&self, i: usize) -> Key` — generates synthetic `\u{0}p<index>` `Key`s for destructured parameters.

## Invariants
- [pattern.rs:FnCompiler::destructure] Enforces compiler nesting depth via `enter()`/`leave()`, unparenthesizes `pattern`, and returns an internal `CompileFail` error if the node is not `Expr::Array` or `Expr::Object`.
- [pattern.rs:FnCompiler::array_pattern] Drives array destructuring via `Op::GetIterator`, `Op::IterSkip`, `Op::IterValue`, `Op::IterRest`, and `Op::IterClose`, and installs an exception handler (`Op::IterCloseThrow`) across element steps so abrupt errors close the iterator.
- [pattern.rs:FnCompiler::object_pattern] Emits `Op::RequireObjectCoercible` before reading object properties and rejects non-`PropertyValue::Init` entries (methods, getters, setters) with an internal `CompileFail` error.
- [pattern.rs:FnCompiler::target_refs] Resolves `Mode::Var` identifier references (`Op::RefVar`) and `Mode::Assign` non-pattern target references before reading the element or property value (ECMA-262 2015 §§13.3.3.6–13.3.3.7).
- [pattern.rs:FnCompiler::default_value] Evaluates a default expression only when the destructured value is strictly `undefined` (`Op::Binary(BinaryOp::StrictEq)`), assigning inferred function names via `named_expr` when the target is a plain identifier.
- [pattern.rs:FnCompiler::for_of] Evaluates `iterable` in a temporary TDZ `BlockScope` (`Op::PushBlock`/`Op::PopEnv`) when the loop head is `let`/`const`, clears non-function completion value to `undefined` (`Op::SetCompletion`), allocates a fresh `BlockScope` per iteration for lexical targets, and closes the iterator via `Op::IterClose` on `break`, `return`, and outer-jump exits outside the loop body's `IterCloseThrow` handler range.
- [pattern.rs:FnCompiler::hidden_param] Uses a leading `\u{0}p` prefix so generated destructured parameter keys cannot collide with script-visible identifiers.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-js`
