# crates/text/src/hyphen

## Overview
The `crates/text/src/hyphen` directory provides language-specific hyphenation point computation and grapheme-safety filtering for its parent module in `vectorcraft-text`. Rather than exposing crate-public APIs directly, both modules export `pub(super)` constants and functions keyed by language tag arrays (`TAGS`) and numeric language indices.

`indic.rs` implements a self-contained Liang hyphenation trie for 11 Indic languages using bundled `hyph-utf8` TeX pattern files, along with `retain_boundaries` to ensure break points never split Unicode extended grapheme clusters, joiners/non-joiners, or virama-linked consonants. `proof.rs` bridges 7 European/Cyrillic/Turkic languages to `craft_proof::hyphen`, guarding calls with script validation, availability checks for optionally embedded patterns, and source filtering so words outside a language's script or coverage are not hyphenated via English fallback rules.

## Interface
- [indic.rs:TAGS] pub(super) const TAGS: [&str; 11] — Language tags for bundled Indic Liang patterns ("hi", "mr", "gu", "bn", "pa", "ta", "te", "kn", "ml", "or", "as").
- [indic.rs:points] pub(super) fn points(word: &str, index: usize) -> Vec<usize> — Lazily parses bundled TeX patterns and returns candidate character-index hyphenation points for the Indic language at index.
- [indic.rs:retain_boundaries] pub(super) fn retain_boundaries(word: &str, points: &mut Vec<usize>) — Filters candidate break indices in-place to preserve Unicode extended grapheme clusters and prevent breaks around ZWJ/ZWNJ or after Indic viramas.
- [proof.rs:TAGS] pub(super) const TAGS: [&str; 7] — Language tags delegated to craft-proof ("de", "pl", "pt", "it", "bg", "tr", "ru").
- [proof.rs:available] pub(super) fn available(index: usize) -> bool — Checks whether hyphenation patterns or rules are available in the current build for the language at index.
- [proof.rs:points] pub(super) fn points(word: &str, index: usize) -> Vec<usize> — Returns craft-proof character-index hyphenation candidates for word when index is valid, word matches the language's script, and the break source belongs to that language's rules/patterns.

## Invariants
- [indic.rs:Node::parse] Only processes whitespace-delimited patterns inside `\patterns{` ... `}` blocks and strips `%` comments.
- [indic.rs:Node::points] Pads word with `.` boundary sentinels, overlays maximum digit weights across trie matches, and emits only indices in `1..word.chars().count()` with odd weights (`w % 2 == 1`).
- [indic.rs:points] Out-of-bounds `index` values return an empty `Vec<usize>` without panicking.
- [indic.rs:retain_boundaries] Retains only indices `p` satisfying `0 < p < count` that sit on `word.graphemes(true)` boundaries, do not land on `\u{200c}`/`\u{200d}`, and do not immediately follow `\u{200c}`, `\u{200d}`, or Indic viramas (`\u{094d}`, `\u{09cd}`, `\u{0a4d}`, `\u{0acd}`, `\u{0b4d}`, `\u{0bcd}`, `\u{0c4d}`, `\u{0ccd}`, `\u{0d4d}`).
- [proof.rs:available] Reports `de`, `pl`, `pt`, `it` available only when their `Patterns` slice is non-empty, while rule-based `bg`, `tr`, `ru` are always reported available.
- [proof.rs:fits] Rejects words containing characters outside the target script: Latin/Inherited excluding `\u{200c}`/`\u{200d}` for `de`/`pl`/`pt`/`it` (plus `'`/`’` for `tr`), and NFC-normalized alphabetic characters in `\u{0400}..=\u{052F}` for `bg`/`ru`.
- [proof.rs:points] Discards `word_breaks_in` results whose `Source` is not in the language's allowed `Source` slice (suppressing `craft-proof` English fallback breaks) and returns an empty `Vec<usize>` on invalid index or script mismatch.

## Side Effects
- [indic.rs:SOURCES] Embeds 11 `../../patterns/hyph-*.tex` pattern files into the compiled binary via `include_str!`.
- [indic.rs:points] Lazily initializes and retains parsed pattern tries in a function-local `static PATTERNS: OnceLock<Vec<Node>>` on first invocation.

## Verification
- Run: `cargo test -p vectorcraft-text`
