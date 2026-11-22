# crates/apischema/src

## Overview
`crates/apischema/src` defines a standalone, dependency-minimal (`serde_json` only) parameter schema system for VectorCraft commands (`vectorcraft-apischema`). It models command parameters, types, bounds, defaults, deprecation/API-level metadata, execution cost, and write-scope classification (`Writes`) without depending on any other VectorCraft crate or command definitions.

From a single `ParamSchema` definition, the module provides runtime validation and default-filling (`validate` and `validate_saved`), schema self-checking (`definition_problem`), human-readable signature formatting (`params_text`), JSON Schema 2020-12 export with `x-` extension keywords (`to_json`), and deterministic FNV-1a schema hashing (`hash`). Validation and error reporting are explicitly bounded in recursion depth (`MAX_DEPTH`) and formatted preview length (`SHOWN_CHARS`, `KEY_CHARS`) so oversized or deeply nested inputs are rejected cheaply.

## Interface
- [lib.rs:DIALECT]: pub const &str ("https://json-schema.org/draft/2020-12/schema")
- [lib.rs:MAX_DEPTH]: pub const usize (16)
- [lib.rs:MAX_ID]: pub const u64 ((1 << 53) - 1)
- [lib.rs:Bound]: pub enum Bound { Inclusive(f64), Exclusive(f64) }
- [lib.rs:Type]: pub enum Type { Number, Integer, Boolean, String, Enum, Id, Ids, Color, Point, Object, Array } with pub const NUMBER: Type
- [lib.rs:Omitted]: pub enum Omitted { Nothing, Value(&'static str), Note(&'static str) }
- [lib.rs:Writes]: pub enum Writes { Nothing, Session, Preferences, Document }
- [lib.rs:Param]: pub struct Param with const builders (new, optional, defaults_to, default_note, null_omitted, doc, since, deprecated, lenient)
- [lib.rs:ParamSchema]: pub struct ParamSchema with const builders (new, returns, writes, cost, since, deprecated) and methods (param, names, validate, validate_saved, definition_problem, params_text, to_json)
- [lib.rs:ParamError]: pub struct ParamError { pub path: String, pub problem: Problem } implementing fmt::Display and std::error::Error
- [lib.rs:Problem]: pub enum Problem { NotAnObject { got }, Unknown { keys }, Missing, WrongType { expected, got }, TooDeep }
- [lib.rs:hash]: pub fn hash<'a>(schemas: impl IntoIterator<Item = (&'a str, &'a ParamSchema)>) -> u64
- [lib.rs:shown_key]: pub fn shown_key(key: &str) -> String

## Invariants
- [lib.rs:#![forbid(unsafe_code)]]: Crate forbids unsafe code at the crate root.
- [lib.rs:MAX_DEPTH]: Nesting of objects and arrays is bounded by MAX_DEPTH (16); nests_within stops recursion at MAX_DEPTH without allocating, check_value returns Problem::TooDeep when objects/arrays or array-valued Ids/Color/Point reach depth >= MAX_DEPTH, and object_problem/type_problem reject schemas that exceed MAX_DEPTH or place Array/Ids/Point at depth >= MAX_DEPTH.
- [lib.rs:MAX_ID]: Type::Id accepts only whole numbers convertible to u64 in 0..=MAX_ID (2^53 - 1).
- [lib.rs:whole]: Type::Integer and Type::Id convert whole-number JSON floats (fract() == 0.0) into integer Value representations when normalization changes the value.
- [lib.rs:is_number]: Type::Number, Type::Color array elements, and Type::Point coordinates require finite f64 values (f64::is_finite).
- [lib.rs:ParamSchema::validate]: Returns Result<Option<Value>, ParamError> without panicking; treats root Value::Null as {}; rejects unknown keys at all depths; returns Ok(None) if no defaults or whole-number normalizations were applied, cloning and mutating objects/arrays only when changes occur and all fields pass.
- [lib.rs:ParamSchema::validate_saved]: Permits unknown keys at any depth provided their values satisfy nests_within(v, depth).
- [lib.rs:check_value]: Parameters with lenient = true bypass type/range errors only when nests_within(v, depth) holds.
- [lib.rs:ParamSchema::definition_problem]: Enforces that parameter names are non-empty, unique per object, and free of '.', '[', ']'; required parameters have Omitted::Nothing; Omitted::Value defaults parse as valid JSON passing their parameter's Type; Number bounds are finite and satisfiable; Integer min <= max; and Enum variant lists are non-empty with no duplicates.
- [lib.rs:shown]: Error formatting bounds inspected/printed output without serializing full inputs (SHOWN_CHARS = 40 for values via Shown; KEY_CHARS = 64 for keys via shown_key).
- [lib.rs:hash]: Sorts schemas by id and serializes to_json() via canonical with sorted object keys before computing 64-bit FNV-1a, keeping the digest independent of input iteration or Map key order.

## Side Effects
- [lib.rs:ParamSchema::validate_as]: Lazily initializes a function-local static std::sync::OnceLock<Map<String, Value>> (EMPTY) when validating Value::Null; performs no file I/O, network, environment variable, or process calls.

## Verification
- Run: `cargo test -p vectorcraft-apischema`
