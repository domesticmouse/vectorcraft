# crates/scriptcheck/src/analyze

## Overview
This chunk of `crates/scriptcheck/src/analyze` implements three supporting components of the ECMAScript 3 / ExtendScript static analyzer: token-stream normalization (`sig.rs`), a hoisting and alias pre-pass (`declared.rs`), and platform/syntax feature detection (`features.rs`). `sig.rs` wraps raw lexer tokens into `Sig` values with line-break tracking (`LineBreaks`), expression-continuation predicates (`goes_on_after`, `goes_on_with`, `ends_value`, `for_in`), operator lists (`NEWER`, `COMPOUND`), and bounded string unquoting (`unquote`).

`declared.rs` runs a single pre-pass (`declarations`) over `Lexer` tokens using the same bracket and statement-boundary rules as the main analyzer so that hoisted `var` and `function` declarations inside each function body (by `{` byte offset) and top-level global `function` declarations—along with rebound property names, loop assignment spans, and conservative `unsure` flags—are known before the main pass begins. `features.rs` extends `Analyzer` with `features`, `settle_pending`, `newer`, and `module_check` to classify ExtendScript/ScriptUI platform APIs, file read/write/execute operations, E4X/operator-overloading constructs, post-ES3 syntax, and ES module candidates while respecting variable shadowing, loop-writer safety checks, and reporting limits.

## Interface
- [declared.rs:Declared] `pub(crate) struct Declared<'s>` holding `bodies`, `global`, `rebound`, `looped`, `loop_spans`, `looped_full`, and `unsure`
- [declared.rs:LoopSpans] `pub(super) struct LoopSpans` (`#[cfg(test)]` `Deref`/`DerefMut` wrapper around `Vec<(usize, usize)>` tracking `reads: Cell<usize>`)
- [declared.rs:Declared::loop_span_reads] `#[cfg(test)] pub(crate) fn loop_span_reads(&self) -> usize`
- [declared.rs:declarations] `pub(crate) fn declarations<'s>(src: &'s str, acc: &mut Acc) -> Declared<'s>`
- [features.rs:platform_name] `pub(super) fn platform_name(n: &str) -> bool`
- [features.rs:window_type] `pub(super) fn window_type(value: &str) -> FeatureId`
- [features.rs:Analyzer::features] `pub(super) fn features(&mut self, t: &Sig<'s>)`
- [features.rs:Analyzer::settle_pending] `pub(super) fn settle_pending(&mut self)`
- [features.rs:Analyzer::newer] `pub(super) fn newer(&mut self, t: &Sig<'s>)`
- [features.rs:Analyzer::module_check] `pub(super) fn module_check(&mut self, t: &Sig<'s>)`
- [sig.rs:Sig] `pub(super) struct Sig<'s>` with `pub(super)` fields `kind`, `text`, `line`, `nl`, `file`, `folder`, `stmt`, `expr`, `start` and `pub(super)` methods `of`, `is`, `word`
- [sig.rs:Read] `pub(super) enum Read<'s> { Skip, Directive, Token(Sig<'s>) }`
- [sig.rs:LineBreaks] `pub(super) struct LineBreaks(bool)` with `pub(super) fn read<'s>(&mut self, t: &Token<'s>) -> Read<'s>`
- [sig.rs:is] `pub(super) fn is(s: Option<Sig>, punct: &str) -> bool`
- [sig.rs:word] `pub(super) fn word(s: Option<Sig>, w: &str) -> bool`
- [sig.rs:member_mark] `pub(super) fn member_mark(s: Option<Sig>) -> bool`
- [sig.rs:goes_on_after] `pub(super) fn goes_on_after(s: Option<Sig>) -> bool`
- [sig.rs:goes_on_with] `pub(super) fn goes_on_with(t: &Sig) -> bool`
- [sig.rs:for_in] `pub(super) fn for_in(t: &Sig, h0: Option<Sig>, h1: Option<Sig>) -> bool`
- [sig.rs:ends_value] `pub(super) fn ends_value(t: &Sig) -> bool`
- [sig.rs:NEWER] `pub(super) const NEWER: &[&str]`
- [sig.rs:COMPOUND] `pub(super) const COMPOUND: &[&str]`
- [sig.rs:newer_number] `pub(super) fn newer_number(text: &str) -> bool`
- [sig.rs:unquote] `pub(super) fn unquote(text: &str, max: usize) -> String`

## Invariants
- [declared.rs:Declarations::bracket] Function-body and bracketed-key tracking are bounded by `acc.limits.nesting`; bodies opened at or beyond that limit set `untracked` and discard declarations until bracket depth falls below `untracked`, while deeper member brackets set `Declared::unsure = true`.
- [declared.rs:Declarations::declaration] Declared names per function body and in `Declared::global` are deduplicated via `HashSet` and capped by `self.acc.room(...)`, with body entries stored in opening-offset order.
- [declared.rs:Declarations::loop_start] / [declared.rs:Declarations::looped] Loop nesting is bounded by `acc.limits.nesting`, and `Declared::loop_spans`, `Body::looped`, and `Declared::looped` are bounded by `self.acc.room(...)`; exceeding any bound sets `Declared::looped_full = true`, and `[declared.rs:declarations]` returns sorted, deduplicated `Declared::looped` vectors.
- [declared.rs:PROPERTY_CHARS] / [declared.rs:Declarations::unread_binding] / [declared.rs:Declarations::directive] `Declared::rebound` stores property names of at most 256 characters (`PROPERTY_CHARS`) subject to `acc.room`; longer bracketed string-literal assignments, full `rebound` sets, `UNREAD_BINDINGS` (`with`, `eval`, `Function`, `catalog::DOLLAR_EVAL_FILE`), `CONSTRUCTOR` (`constructor`), computed/non-literal bracketed assignments, `Folder` declarations/assignments (`out.rebound.contains(catalog::FOLDER)`), or directives inside active member brackets set `Declared::unsure = true`.
- [declared.rs:Declarations::token] A `var` statement ends on `;`, for-in (`for_in`), a closing bracket shallower than `var_depth`, a preprocessor directive (`[declared.rs:Declarations::directive]`), or a line break where neither `goes_on_after(h0)` nor `goes_on_with(&t)` holds.
- [features.rs:window_type] Maps leading case-insensitive word (delimited by whitespace or `{`) `"dialog"` to `ScriptuiDialog`, `"palette"` to `ScriptuiPalette`, and all others to `ScriptuiWindow`.
- [features.rs:Analyzer::features] / [features.rs:Analyzer::name] Resolves `Pending::Name` as a platform object only when not followed by `:`, and suppresses platform-object, notify, localize, and dynamic-code features when following a member mark, currently declaring (`self.declaring()`), or shadowed in `self.own_names`.
- [features.rs:Analyzer::writer_bits] / [features.rs:Analyzer::held_file] Suppresses static writer tracking (`0`) when `self.unsure` is true, on member receivers, inside functions for non-body-declared names, when `declared.looped_full` is true, or when a call offset falls within an active loop span assigning that variable; `held_file` disables `Folder`-only suppression whenever `self.unsure` is true.
- [features.rs:Analyzer::newer] Post-ES3 syntax problems (`report::NEWER_SYNTAX`) are deduplicated per `(t.line, construct)` pair using `self.last_newer`.
- [features.rs:Analyzer::module_check] Sets `self.module = true` only when `import` or `export` starts a statement at depth `0` (not after `member_mark`) and the next token is not `(`, `.`, `=`, `:`, `,`, or `)`.
- [features.rs:Analyzer::menu] String literal unquoting is bounded to `self.acc.limits.echo.saturating_add(1)` characters (and fixed limits `64`, `32`, `16`, `4`, and `2` across `features`/`punct`/`writer_use`/`call`/`string`).
- [sig.rs:Sig::of] Initializes `file` and `folder` flags to `false`.
- [sig.rs:unquote] Strips matching quotes and decodes at most `max` characters from a string literal, substituting `'\u{fffd}'` via `unwrap_or('\u{fffd}')` for invalid octal or hex/unicode scalar escapes without panicking.
- [sig.rs:LineBreaks::read] Propagates a line-break state onto the next non-skipped `Sig` token across `T::Newline`, `T::Directive`, and `T::Comment` tokens containing `'\n'`, `'\r'`, `'\u{2028}'`, or `'\u{2029}'`.

## Side Effects
- [declared.rs:declarations] Mutates `acc.steps` via `acc.steps.saturating_add(lexer.steps)`.
- [declared.rs:LoopSpans] Under `#[cfg(test)]`, dereferencing `LoopSpans` increments its `Cell<usize>` `reads` counter.
- [features.rs:Analyzer::features] / [features.rs:Analyzer::settle_pending] / [features.rs:Analyzer::newer] / [features.rs:Analyzer::module_check] Mutate `self.acc` (recording features, outside effects, menu strings/dynamic flags, type names, declarations, and `NEWER_SYNTAX` problems) and internal `Analyzer` state (`pending`, `index_receiver`, `writers`, `suspended`, `last_newer`, `module_candidate`, `module`).
- [sig.rs:LineBreaks::read] Mutates the internal pending line-break flag `self.0`.

## Verification
- Run: `cargo test -p vectorcraft-scriptcheck`
