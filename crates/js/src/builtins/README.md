# crates/js/src/builtins

## Overview
`crates/js/src/builtins` provides the built-in standard library and host script extensions for the `vectorcraft-js` ECMAScript 5.1 interpreter (`Interp`). Across `array.rs`, `global.rs`, `json.rs`, `math.rs`, and `object.rs`, it installs the `Array` constructor and prototype methods, global numeric/URI/Annex B functions, non-recursive `JSON.parse` and `JSON.stringify`, `Math` constants and methods, and the 13 static `Object.*` methods along with property descriptor conversion (`to_desc`). Across `extensions.rs`, it also provides host script extensions for locale-aware string lookup (`Localization`, `localize`), bounded plain-data `toSource` serialization, and script error/line/stack getters. All built-ins consistently enforce interpreter execution limits—charging fuel, reserving heap bytes before allocations, bounding data/stack depth iteratively, and restoring temporary GC roots on both normal and error paths.

## Interface
- [array.rs:install] Installs the `Array` constructor (`array_ctor`), `Array.isArray` (`is_array`), and 21 `Array.prototype` methods (`toString`, `toLocaleString`, `concat`, `join`, `pop`, `push`, `reverse`, `shift`, `slice`, `sort`, `splice`, `unshift`, `indexOf`, `lastIndexOf`, `every`, `some`, `forEach`, `map`, `filter`, `reduce`, `reduceRight`) onto the interpreter.
- [extensions.rs:Localization] Public struct storing locale, optional platform suffix, and enabled flag with `Default` and methods `locale`, `set_locale`, `platform`, `set_platform`, `enabled`, `set_enabled`, and `keys`.
- [extensions.rs:install] Crate-internal installer adding global `localize`, global `toSource`, and `Object.prototype.toSource`.
- [extensions.rs:localized_text] Crate-internal helper returning the localized string value of an ordinary object's own data property for the current `Localization::keys`.
- [extensions.rs:getter] Crate-internal function mapping `ScriptItem` variants to host getter pairs: `LastError` -> `"error"`, `Line` -> `"line"`, `Stack` -> `"stack"`, `Global` -> `None`.
- [global.rs:install] `pub(super) fn install(interp: &mut Interp) -> JsResult<()>` — registers global functions `parseInt`, `parseFloat`, `isNaN`, `isFinite`, `decodeURI`, `decodeURIComponent`, `encodeURI`, `encodeURIComponent`, `escape`, and `unescape` on `interp.global`.
- [global.rs:units_of] `pub(super) fn units_of(interp: &mut Interp, args: &[Value]) -> JsResult<std::rc::Rc<[u16]>>` — converts first argument to UTF-16 code units with fuel and rope-flattening heap accounting.
- [json.rs:install] `pub(super) fn install(interp: &mut Interp) -> JsResult<()>` — creates `Class::Json` object with `parse` and `stringify` methods and defines hidden global `JSON` property.
- [math.rs:install] `pub(super) fn install(interp: &mut Interp) -> JsResult<()>` — creates `Class::Math` object with constants (`E`, `LN10`, `LN2`, `LOG2E`, `LOG10E`, `PI`, `SQRT1_2`, `SQRT2`) and 18 math methods and defines hidden global `Math` property.
- [object.rs:install] `pub(super) fn install(interp: &mut Interp, object: ObjId) -> JsResult<()>` — registers 13 static methods on the `Object` constructor (`getPrototypeOf`, `getOwnPropertyDescriptor`, `getOwnPropertyNames`, `create`, `defineProperty`, `defineProperties`, `seal`, `freeze`, `preventExtensions`, `isSealed`, `isFrozen`, `isExtensible`, `keys`).
- [object.rs:to_desc] `pub(super) fn to_desc(interp: &mut Interp, v: &Value) -> JsResult<Desc>` — converts a JS property descriptor object into a `Desc` (ECMA-262 5.1 `ToPropertyDescriptor`).

## Invariants
- [array.rs:DENSE_SPAN] / [array.rs:Indices::new]: Ranges longer than `DENSE_SPAN` (4096) and longer than `8 * present` (total own/prototype properties and `Class::String` length) are traversed via a sorted, deduplicated `Sparse` index list instead of dense index-by-index iteration.
- [array.rs:Indices::next]: Re-gathers the sparse index list whenever `interp.heap.index_epoch` changes during iteration.
- [array.rs:numeric_index]: Accepts only 1..=15 ASCII digit keys without leading zeros (for length > 1) as canonical numeric indices.
- [array.rs:Indices::gather] / [array.rs:Indices::next] / [array.rs:merge_sort] / [array.rs:sort_elements]: Charges interpreter fuel (`interp.use_fuel()?`) per property/index/comparison/element and reserves heap bytes (`interp.reserve_heap`) before allocating sparse lists or sort buffers.
- [array.rs:join_with]: Rejects joins whose minimum separator size `sep.len() * (len - 1)` exceeds `interp.limits.heap_bytes / 4` with `Abrupt::Limit(crate::LimitKind::Heap)` before reading elements; breaks cycles using `interp.join_stack` (returning `""`) and pops `o` before returning.
- [array.rs:array_ctor]: Single numeric argument `n` must satisfy `f64::from(to_uint32(n)) == n` or throws `ErrorType::Range` ("invalid array length").
- [array.rs:sort] / [array.rs:fold]: Restores `interp.temp_roots` (`truncate`) on both normal and error return paths; `fold` throws `TypeError` on empty arrays with no initial value.
- [extensions.rs:Localization::default] / [extensions.rs:Localization::keys]: Defaults to locale `"en"`, platform `None`, `enabled = false`; `keys()` returns deduplicated non-empty keys in order `<locale>_<platform>`, `<locale>`, `<language>_<platform>`, `<language>`, `"en"`.
- [extensions.rs:localized_text]: Inspects only `Class::Ordinary` objects and own `Prop::Data` string values without running getters, charging fuel per key checked.
- [extensions.rs:Source::object] / [extensions.rs:Source::array] / [extensions.rs:Source::plain] / [extensions.rs:fixed_state]: `toSource` never invokes getters or script methods and throws `TypeError` on cycles (`ancestors`), non-plain/non-array classes, non-`array_proto` arrays or arrays with non-element properties, non-`object_proto` objects, non-enumerable properties, accessors, non-extensible objects, read-only array `length`, or data properties lacking `WRITABLE | CONFIGURABLE`.
- [extensions.rs:Source::fit] / [extensions.rs:Source::count] / [extensions.rs:Source::object]: Enforces `interp.data_limits.bytes`, `interp.data_limits.entries`, and `interp.data_limits.depth` before exceeding them (throwing `ErrorType::Range`) and charges fuel per value/element/property.
- [extensions.rs:write_source] / [extensions.rs:localize]: Restores `interp.temp_roots.truncate(mark)` after execution even on error.
- [extensions.rs:stack] / [extensions.rs:function_name] / [extensions.rs:STACK_FRAMES] / [extensions.rs:STACK_NAME_UNITS]: Caps `$.stack` output to the last 64 frames (prepending `"…\n"` when truncated) and function names to 64 UTF-16 code units.
- [global.rs:units_of]: Consumes one unit of interpreter fuel per code unit, roots the string in `interp.temp_roots`, and calls `interp.reserve_heap(string_bytes(s.len()))` before flattening a rope string and adding bytes to `interp.heap.bytes`.
- [global.rs:parse_decimal]: Calls `interp.reserve_heap(text.len())` before allocating the temporary ASCII `String` for `f64` parsing.
- [global.rs:parse_int]: Returns `NaN` for any non-zero radix outside `2..=36`.
- [global.rs:encode]: Throws `ErrorType::Uri` on lone trailing surrogates (`0xDC00..=0xDFFF`) or unpaired leading surrogates (`0xD800..=0xDBFF`).
- [global.rs:decode]: Throws `ErrorType::Uri` on malformed `%XX` escapes, invalid UTF-8 lead/continuation byte sequences (`n == 1`, `n > 4`, or missing `0x80..=0xBF` continuations), and leaves decoded ASCII bytes in `reserved` still %-escaped.
- [json.rs:parse_text]: Uses an explicit `Vec<Open>` stack instead of recursion, reserves `OBJECT_BYTES`/`ELEMENT_BYTES` while rooting values, releases member-name `held_bytes` before define, and throws `ErrorType::Syntax` on malformed syntax or trailing text.
- [json.rs:member_name]: Reserves `string_bytes(units.len())` and tracks it in `interp.held_bytes`/`interp.heap.bytes` while awaiting the member value.
- [json.rs:revive]: Walks parsed values iteratively with an explicit `Vec<Walk>` stack, rooting values in `interp.temp_roots` and charging fuel per element/step.
- [json.rs:stringify_rooted]: Uses an explicit `Vec<Writing>` stack and `Builder` output buffer without recursion, truncating `interp.temp_roots` to its entry mark on return.
- [json.rs:open]: Rejects cyclic structures tracked in `Writer::open` with `TypeError` and enforces `u64::from(len).saturating_mul(5) <= (interp.limits.heap_bytes / 4) as u64` before allocating array key lists.
- [json.rs:settings]: Clamps numeric space indentation to `0..=10` spaces and string space indentation to at most 10 UTF-16 code units.
- [json.rs:reaches_prototype]: Charges one unit of fuel per prototype-chain hop when checking for overridden `toString`/`valueOf` properties.
- [math.rs:round_number]: Preserves `NaN`/infinities/`±0.0`, maps `(-0.5..0.0)` to `-0.0`, and checks `x - x.floor() >= 0.5` for half-up rounding.
- [math.rs:pow_number]: Returns `NaN` when the exponent is `NaN` or when `|base| == 1.0` and the exponent is infinite.
- [math.rs:extreme]: Charges one unit of fuel and evaluates `to_number` on every argument even after encountering `NaN`, propagates `NaN`, and treats `+0.0` as greater than `-0.0`.
- [math.rs:random]: Updates `interp.random` with a xorshift64* step and uses the top 53 bits divided by `2^53`.
- [object.rs:to_desc] / [object.rs:read_desc]: Requires a `Value::Object` descriptor, rejects non-callable/non-undefined `get`/`set` fields and mixed data+accessor descriptors with `TypeError`, and restores `interp.temp_roots` to its entry length via `truncate(mark)`.
- [object.rs:require_object]: `Object.defineProperty` and `Object.defineProperties` require a `Value::Object` target and return `TypeError` for primitives, whereas read-only inspection methods (`getPrototypeOf`, `getOwnPropertyDescriptor`, `getOwnPropertyNames`, `keys`) coerce via `interp.to_object`.
- [object.rs:create]: Requires prototype argument to be `Value::Object` or `Value::Null` (otherwise `TypeError`) and calls `interp.reserve_heap(OBJECT_BYTES)` before allocating the new object.
- [object.rs:from_prop]: Calls `interp.reserve_heap(OBJECT_BYTES + 4 * ELEMENT_BYTES)` before allocating and populating a descriptor object.
- [object.rs:define_all]: Collects and validates all own enumerable descriptors from `props` into `descs` before calling `define_own_property` on target `o`, rooting intermediate values in `interp.temp_roots` and restoring `temp_roots` to `mark` afterward.
- [object.rs:names_array] / [object.rs:define_all] / [object.rs:lock] / [object.rs:locked] / [object.rs:keys]: Enforce execution budget by calling `interp.use_fuel()?` on every property loop iteration.
- [object.rs:lock] / [object.rs:prevent_extensions] / [object.rs:locked] / [object.rs:is_extensible]: Handle non-object arguments per ES2015 semantics (mutating operations return primitives unchanged; `isSealed`/`isFrozen` return `true`; `isExtensible` returns `false`).

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-js`
