# crates/scriptcheck/src/analyze

## Overview
This chunk of `crates/scriptcheck/src/analyze` implements three supporting components of the ECMAScript 3 / ExtendScript static analyzer: token-stream normalization (`sig.rs`), a hoisting pre-pass (`declared.rs`), and platform/syntax feature detection (`features.rs`). `sig.rs` wraps raw lexer tokens into `Sig` values with line-break tracking (`LineBreaks`), expression-continuation predicates (`goes_on_after`, `goes_on_with`, `ends_value`, `for_in`), operator lists (`NEWER`, `COMPOUND`), and bounded string unquoting (`unquote`).

`declared.rs` runs a single pre-pass (`declarations`) over `Lexer` tokens using the same bracket and statement-boundary rules as the main analyzer so that hoisted `var` and `function` declarations inside each function body (by `{` byte offset) and top-level global `function` declarations are known before the main pass begins. `features.rs` extends `Analyzer` with `features`, `settle_pending`, `newer`, and `module_check` to classify ExtendScript/ScriptUI platform APIs, file read/write/execute operations, E4X/operator-overloading constructs, post-ES3 syntax, and ES module candidates while respecting variable shadowing and reporting limits.

## Interface
- [declared.rs:Declared] pub(crate) struct Declared<'s> holding pub(super) bodies: Vec<(usize, Vec<&'s str>)> and pub(super) global: HashSet<&'s str>
- [declared.rs:declarations] pub(crate) fn declarations<'s>(src: &'s str, acc: &mut Acc) -> Declared<'s>
- [features.rs:platform_name] pub(super) fn platform_name(n: &str) -> bool
- [features.rs:window_type] pub(super) fn window_type(value: &str) -> FeatureId
- [features.rs:Analyzer::features] pub(super) fn features(&mut self, t: &Sig<'s>)
- [features.rs:Analyzer::settle_pending] pub(super) fn settle_pending(&mut self)
- [features.rs:Analyzer::newer] pub(super) fn newer(&mut self, t: &Sig<'s>)
- [features.rs:Analyzer::module_check] pub(super) fn module_check(&mut self, t: &Sig<'s>)
- [sig.rs:Sig] pub(super) struct Sig<'s> with pub(super) fields kind, text, line, nl, file, stmt, expr, start and pub(super) methods of, is, word
- [sig.rs:Read] pub(super) enum Read<'s> { Skip, Directive, Token(Sig<'s>) }
- [sig.rs:LineBreaks] pub(super) struct LineBreaks(bool) with pub(super) fn read<'s>(&mut self, t: &Token<'s>) -> Read<'s>
- [sig.rs:is] pub(super) fn is(s: Option<Sig>, punct: &str) -> bool
- [sig.rs:word] pub(super) fn word(s: Option<Sig>, w: &str) -> bool
- [sig.rs:member_mark] pub(super) fn member_mark(s: Option<Sig>) -> bool
- [sig.rs:goes_on_after] pub(super) fn goes_on_after(s: Option<Sig>) -> bool
- [sig.rs:goes_on_with] pub(super) fn goes_on_with(t: &Sig) -> bool
- [sig.rs:for_in] pub(super) fn for_in(t: &Sig, h0: Option<Sig>, h1: Option<Sig>) -> bool
- [sig.rs:ends_value] pub(super) fn ends_value(t: &Sig) -> bool
- [sig.rs:NEWER] pub(super) const NEWER: &[&str]
- [sig.rs:COMPOUND] pub(super) const COMPOUND: &[&str]
- [sig.rs:newer_number] pub(super) fn newer_number(text: &str) -> bool
- [sig.rs:unquote] pub(super) fn unquote(text: &str, max: usize) -> String

## Invariants
- [declared.rs:Declarations::bracket] Function-body tracking is bounded by acc.limits.nesting; bodies opened at or beyond that limit set untracked and discard declarations until bracket depth falls below untracked.
- [declared.rs:Declarations::declaration] Declared names per function body and in Declared::global are deduplicated via HashSet and capped by self.acc.room(...), with body entries stored in opening-offset order.
- [declared.rs:declarations] Lexer step counts are accumulated into acc.steps via saturating addition (acc.steps.saturating_add(lexer.steps)).
- [declared.rs:Declarations::token] A var statement ends on ';', for-in ('for_in'), a closing bracket shallower than var_depth, a preprocessor directive ([declared.rs:Declarations::directive]), or a line break where neither goes_on_after(h0) nor goes_on_with(&t) holds.
- [features.rs:Analyzer::newer] Post-ES3 syntax problems (report::NEWER_SYNTAX) are deduplicated per (t.line, construct) pair using self.last_newer.
- [features.rs:Analyzer::name] Platform object, notify, localize, and dynamic-code features are suppressed when an identifier follows a member mark, is currently being declared (self.declaring()), or is shadowed in self.own_names.
- [features.rs:Analyzer::menu] String literal unquoting is bounded to self.acc.limits.echo.saturating_add(1) characters (and fixed limits 64, 2, 16, and 4 in features/punct).
- [sig.rs:unquote] Decodes at most max characters from a string literal and substitutes '\u{fffd}' via unwrap_or('\u{fffd}') for invalid octal or hex/unicode scalar escapes without panicking.
- [sig.rs:LineBreaks::read] Propagates a line-break state onto the next non-skipped Sig token across T::Newline, T::Directive, and T::Comment tokens containing '\n', '\r', '\u{2028}', or '\u{2029}'.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-scriptcheck`
