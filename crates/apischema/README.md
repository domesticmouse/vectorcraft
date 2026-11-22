# crates/apischema

## Overview
Grouped under `crates/apischema/src`, the `vectorcraft-apischema` crate implements `ParamSchema`, `Param`, and `Type` with `const` builders and schema self-validation (`definition_problem`), alongside JSON Schema 2020-12 export (`to_json`), human-readable parameter signature generation (`params_text`), and deterministic FNV-1a schema hashing (`hash`). Its validator (`validate`, `validate_saved`) enforces a nesting limit of `MAX_DEPTH` (16), finite numeric and `MAX_ID` (`(1 << 53) - 1`) constraints, unknown-key rejection at all depths, and copy-on-change default filling and whole-number normalization while forbidding `unsafe` code and performing no file, network, environment, or process I/O (only lazily initializing a local `OnceLock` empty map when validating root `Value::Null`).

## Subdirectories & Boundaries
- [src](./src/README.md) - `crates/apischema/src` provides machine-readable command parameter schemas (`ParamSchema`, `Param`, `Type`), bounded JSON validation with default filling, schema self-validation, human-readable signature text, JSON Schema 2020-12 export, and deterministic FNV-1a schema hashing.
