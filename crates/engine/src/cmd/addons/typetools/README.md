# crates/engine/src/cmd/addons/typetools

## Overview
`crates/engine/src/cmd/addons/typetools` contains `numbers.rs`, which implements the `"addon.type.numbers"` ("Make Numbers Sequence") command logic for `vectorcraft-engine`. It parses sequence and replacement options (`Options::parse`), formats bounded fixed-point number sequences (`sequence`), locates numeric or `"{%n}"` placeholder spans (`number_spans`, `placeholder_spans`), computes reverse-offset text edits (`edits`), orders targeted text nodes by stacking order, rows, or columns, and applies text replacements and optional unused-node cleanup inside a single `Session::edit` transaction (`make_numbers`).

## Interface
- [numbers.rs:COMMAND] `pub const COMMAND: &str = "addon.type.numbers"` — command identifier for Make Numbers Sequence.
- [numbers.rs:ORDERS] `pub const ORDERS: [&str; 3] = ["stacking", "rows", "columns"]` — supported target ordering modes.
- [numbers.rs:REPLACES] `pub const REPLACES: [&str; 3] = ["all", "numbers", "placeholder"]` — supported replacement target modes.
- [numbers.rs:PLACEHOLDER] `pub const PLACEHOLDER: &str = "{%n}"` — case-insensitive placeholder token replaced when `replace == "placeholder"`.
- [numbers.rs:MAX_DIGITS] `pub const MAX_DIGITS: u64 = 30` — maximum zero-padding digit count.
- [numbers.rs:MAX_MATCHES] `pub(crate) const MAX_MATCHES: usize = 10_000` — maximum total replaced spans per invocation.
- [numbers.rs:Options] `pub(crate) struct Options { pub start: f64, pub end: Option<f64>, pub step: f64, pub order: &'static str, pub replace: &'static str, pub shuffle: Option<u64>, pub leading_zeros: bool, pub digits: Option<usize>, pub trailing_zeros: bool, pub remove_unused: bool }`
- [numbers.rs:Options::parse] `pub(crate) fn parse(p: &Value) -> Result<Self>` — validates sequence, ordering, replacement, padding, and shuffle parameters.
- [numbers.rs:sequence] `pub(crate) fn sequence(o: &Options, count: usize) -> Vec<String>` — generates formatted fixed-point number strings for up to `count` items.
- [numbers.rs:number_spans] `pub(crate) fn number_spans(text: &str) -> Vec<(usize, usize)>` — locates numeric substrings within text.
- [numbers.rs:placeholder_spans] `pub(crate) fn placeholder_spans(text: &str) -> Vec<(usize, usize)>` — locates case-insensitive `"{%n}"` placeholder spans.
- [numbers.rs:edits] `pub(crate) fn edits(text: &str, spans: Vec<(usize, usize)>, number: &str) -> Vec<(usize, usize, String)>` — builds reverse-offset splice edits, omitting spans already equal to `number`.
- [numbers.rs:make_numbers] `pub(crate) fn make_numbers(s: &mut Session, p: &Value) -> Result<Value>` — executes `"addon.type.numbers"` and returns `{ "count": usize, "ids": Vec<u64>, "removed": Vec<u64> }`.

## Invariants
- [numbers.rs:MAX_VALUE] [numbers.rs:MAX_DIGITS] [numbers.rs:Options::parse] Requires finite `start`, `step`, and optional `end` with `abs() <= MAX_VALUE` (`1e12`), optional `digits` in `1..=MAX_DIGITS` (`1..=30`), `order` in `ORDERS`, `replace` in `REPLACES`, and `end` to be present whenever `removeUnused` is `true`.
- [numbers.rs:MAX_DECIMALS] [numbers.rs:sequence] Caps decimal precision at `MAX_DECIMALS` (`6`), negates `step` toward `end` when `(o.start <= end) == (o.step < 0.0)`, caps sequence length when `step_i != 0` at `(scaled(end) - start_i) / step_i + 1`, pads trailing zeros only when at least one sequence item has a fractional part, and skips zero-padding on negative strings.
- [numbers.rs:number_spans] [numbers.rs:placeholder_spans] [numbers.rs:edits] Matches ASCII digits (with internal `.`/`,` before digits and leading `-` only when not preceded by an alphanumeric character, skipping combining marks), matches `"{%n}"` via ASCII lowercasing, and emits edits in reverse byte-offset order.
- [numbers.rs:by_position] Groups row/column items whose primary-axis centers fall within `median / 2.0` of the group's first node, sorting by `f64::total_cmp`.
- [numbers.rs:MAX_TEXTS] [numbers.rs:MAX_MATCHES] [numbers.rs:make_numbers] Requires all target IDs to exist (`EngineError::NoNode`), restricts processing to `d.editable()` text nodes capped at `MAX_TEXTS` (`100_000`), rejects threaded text frames, caps changed spans at `MAX_MATCHES` (`10_000`), excludes clipping masks (`g.clips()` first child) from `removed`, and skips `s.edit` when both `plans` and `removed` are empty.

## Side Effects
- [numbers.rs:make_numbers] When `plans` or `removed` is non-empty, executes `s.edit("Make Numbers Sequence", |d, sel| ...)` to splice text paragraphs and runs (`splice_paras`, `edit::replace_range`, `ruby_after_replace`, `refresh_bounds`), delete unused non-mask nodes via `d.remove_many(&removed)`, and prune deleted IDs from `sel` via `sel.remove_all`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
