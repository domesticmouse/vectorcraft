# crates/ui-egui/src/addons/typetools

## Overview
`crates/ui-egui/src/addons/typetools` provides the egui dialog interface for VectorCraft's type add-on commands (`addon.type.*`). Currently it contains `numbers.rs`, which builds the "Make Numbers Sequence" parameter dialog (`addon.type.numbers`), maps dialog fields into command parameters, and enables live canvas previewing.

## Interface
- [numbers.rs:COMMAND] pub const COMMAND: &str = "addon.type.numbers"
- [numbers.rs:SPEC] pub(crate) static SPEC: Spec
- [numbers.rs:params] pub(crate) fn params(fields: &DialogFields) -> Value
- [numbers.rs:open] pub(crate) fn open(app: &mut VectorcraftApp) -> Result<Value, String>

## Invariants
- [numbers.rs:params] `end` and `removeUnused` are only emitted in the output JSON when `!to_last` (`toLast` defaults to `true`).
- [numbers.rs:params] `digits` is only emitted in the output JSON when both `leadingZeros` (default `true`) and `fixedDigits` (default `false`) are `true`.
- [numbers.rs:open] `start`, `step`, and `end` numeric fields are bounded to `-MAX_VALUE..=MAX_VALUE` (`-1e12..=1e12`).
- [numbers.rs:open] `seed` integer field is bounded to `0..=SEEDS - 1` (`0..=999_999`), initialized from `st.revision % SEEDS` (or `0` when no active session / conversion fails).
- [numbers.rs:open] `digits` integer field is bounded to `1..=30` (default `3`).
- [numbers.rs:open] UI enablement conditions: `end` and `removeUnused` require `toLast == false`; `seed` requires `shuffle == true`; `fixedDigits` requires `leadingZeros == true`; `digits` requires `fixedDigits == true`; `order` requires `shuffle == false`.

## Side Effects
- [numbers.rs:open] Mutates `app: &mut VectorcraftApp` by calling `dialogs::open(app, &SPEC, fields, ...)` to open the "Make Numbers Sequence" `ParamDialog` with `.previews(true)` (previewing on canvas and executing `SPEC.command` = `"addon.type.numbers"` via dialog lifecycle).

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
