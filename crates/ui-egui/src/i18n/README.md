# crates/ui-egui/src/i18n

## Overview
`crates/ui-egui/src/i18n` provides the translation catalog parser and runtime lookup engine for `vectorcraft-ui-egui`. Implemented in `catalog.rs`, it reads tab-separated catalog text (`context<TAB>source<TAB>translation`) with `\n`, `\t`, and `\\` unescaping and organizes translations into dedicated lookup tables for context-free strings, contextual strings, command IDs, pluralized forms, exact status/error messages, and parameterized message templates.

For status and error messages (`@msg` and `@msgplural`), the module compiles `{name}` placeholder templates (with `{{` and `}}` treated as literal braces) and performs bounded backtracking match-and-capture so callers receive both the translated template forms and the extracted placeholder substrings. Templates are deterministically ranked by specificity (leading literal text before leading placeholders, longer prefixes, and greater literal byte length) and guarded against pathological inputs via length bounds and structural validation.

## Interface
- [catalog.rs:Catalog] pub struct Catalog — parsed translation catalog holding plain, contextual, id, plural, exact message, and template lookup tables
- [catalog.rs:Captures] pub type Captures<'p, 'a> = Vec<(&'p str, &'a str)> — placeholder name/value pairs captured from a matched template
- [catalog.rs:Entry] pub type Entry = (String, String, String) — parsed catalog tuple (context, source, translation)
- [catalog.rs:parse_entries] pub fn parse_entries(text: &str) -> (Vec<Entry>, Vec<String>) — parses TSV lines into unescaped Entry values and malformed-line error strings
- [catalog.rs:Catalog::parse] pub fn parse(text: &str) -> Catalog — parses catalog TSV text and populates lookup tables and sorted message templates
- [catalog.rs:Catalog::plain] pub fn plain(&self, s: &str) -> Option<&str> — looks up a context-free translation
- [catalog.rs:Catalog::contextual] pub fn contextual(&self, ctx: &str, s: &str) -> Option<&str> — looks up a translation for a context and source pair
- [catalog.rs:Catalog::id] pub fn id(&self, id: &str) -> Option<&str> — looks up a command-id keyed translation
- [catalog.rs:Catalog::message_forms] pub fn message_forms<'a>(&self, s: &'a str) -> Option<(&[String], Captures<'_, 'a>)> — matches an exact @msg or @msg/@msgplural template and returns translation forms plus captures
- [catalog.rs:Catalog::indexed_message_forms] pub fn indexed_message_forms<'a>(&self, s: &'a str) -> Option<(&[String], Captures<'_, 'a>)> — matches an exact @msg or a template starting with '[' and an ASCII-digit index placeholder
- [catalog.rs:Catalog::exact_message] pub fn exact_message(&self, s: &str) -> Option<&str> — looks up only exact @msg entries without template matching
- [catalog.rs:Catalog::plural] pub fn plural(&self, one: &str, other: &str, index: usize) -> Option<&str> — looks up the plural translation form at index for 'one|other'
- [catalog.rs:matchable] #[cfg(test)] pub fn matchable(source: &str) -> bool — returns whether source forms a valid matchable Template
- [catalog.rs:unmatchable_rows] #[cfg(test)] pub fn unmatchable_rows(text: &str) -> Vec<String> — lists @msg and @msgplural sources skipped by Catalog::parse as unmatchable
- [catalog.rs:Catalog::message] #[cfg(test)] pub fn message<'a>(&self, s: &'a str) -> Option<(&str, Captures<'_, 'a>)> — returns the first form from Catalog::message_forms
- [catalog.rs:placeholders] #[cfg(test)] pub fn placeholders(s: &str) -> Vec<&str> — extracts {name} placeholder names from a template string in order of appearance

## Invariants
- [catalog.rs:MAX_MESSAGE_LEN] Template matching in Catalog::message_forms and Catalog::indexed_message_forms is skipped (returning None unless an exact messages entry matches) when s.len() > MAX_MESSAGE_LEN (2000 bytes)
- [catalog.rs:Template::parse] Message templates require at least one byte of literal text (literal > 0) and forbid adjacent Piece::Hole placeholders without intervening literal text; invalid templates return None
- [catalog.rs:Catalog::parse] Templates are sorted with leading Piece::Text templates before leading Piece::Hole templates, then by descending leading literal text length, then by descending total literal byte count
- [catalog.rs:match_pieces] Captured placeholders must be non-empty unless enclosed by matching `'`, `"`, or `` ` `` quotes; repeated placeholders with the same name must capture equal substrings; counted (@msgplural) {n} placeholders must parse as u64
- [catalog.rs:Catalog::indexed_message_forms] Template matching is restricted to templates starting with Piece::Text("[") followed by Piece::Hole(index) where the captured index consists solely of ASCII digits
- [catalog.rs:Catalog::plural] Plural form selection clamps index to forms.len().saturating_sub(1) when a plural entry exists
- [catalog.rs:parse_entries] Blank or '#'-prefixed lines are ignored, and lines without exactly 3 tab-separated columns or with empty source or translation are skipped and reported in errors rather than panicking
- [catalog.rs:Catalog::contextual] Contextual entries are keyed by "{ctx}\u{1}{src}" using \u{1} as the delimiter

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
