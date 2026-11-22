# crates/ui-egui/src/palette

## Overview
This directory implements the search index, query ranking, menu-home mapping, and synonym table for the egui command palette in `vectorcraft-ui-egui`. [search.rs] builds a compact, inverted term index over entry labels, menu paths, command IDs, and parameter-derived descriptions, along with label initials and a merged English/localized synonym map.

At query time, [search.rs:rank] combines exact phrase tiers, prefix and initials matching, English stem forms, bounded Damerau-like edit-distance typo correction, synonym substitution, usage frequency, and recency while always preserving legacy substring matching as a fallback. [words.rs] defines the static English synonym groups and provides catalog-row key formatting and test-time validation for localized synonym translations.

## Interface
- [search.rs:Index] Inverted word and initials index for command palette entries, with [search.rs:Index::build] and #[cfg(test)] [search.rs:Index::bytes]
- [search.rs:is_one_word] Returns true if the input splits into exactly one word under the index tokenizer
- [search.rs:description] Extracts and truncates a command description from its params text
- [search.rs:normalize] Trims, lowercases, and collapses whitespace runs in a query string
- [search.rs:kind] Maps an entry id prefix and optional menu home to its tie-break kind order (u8)
- [search.rs:rank] Ranks matching entry indices for a query given the index, recent picks, and usage counts
- [search.rs:menu_homes] Walks crate::menus::menu_tree to build a map from command/panel/effect/plugin keys to menu bar paths and English item labels
- [words.rs:GROUPS] Static table of English synonym groups for command palette search
- [words.rs:MAX_CHARS] Maximum character length (20) allowed for a catalog synonym word
- [words.rs:CONTEXT] Translation catalog context string ("search") for synonym rows
- [words.rs:row_key] Formats a synonym group slice as its comma-separated catalog source key
- [words.rs:row_words] Splits a comma-separated catalog translation into normalized words paired with a single-word validity flag
- [words.rs:row_problems] #[cfg(test)] Validates a single translated synonym row against GROUPS
- [words.rs:catalog_problems] #[cfg(test)] Validates all translated synonym rows in a catalog for invalid sources, invalid words, or cross-group duplicates

## Invariants
- [search.rs:Index::build] Returns an empty Index::default() if entries.len() exceeds u16::MAX or if term_text/postings offsets overflow u32; entry indices and initials lengths are bounded to u16
- [search.rs:Index::build] Sorts and deduplicates collected term postings and stores terms in lexicographic order so [search.rs:Index::find] and [search.rs:Index::grades] binary searches remain valid
- [search.rs:INDEX_CHARS] Caps indexed query length at 200 characters; longer queries or catalogs where [search.rs:Index::holds] is false fall back to whole-query substring and phrase matching in [search.rs:rank]
- [search.rs:DESCRIPTION_CHARS] Caps extracted descriptions at 300 characters cut at a word boundary in [search.rs:description], and [search.rs:description_words] excludes words <= 2 chars, words without alphabetic characters, and [search.rs:STOP_WORDS]
- [search.rs:stems] Returns at most two English stem forms only for lowercase ASCII/apostrophe words (excluding "series" and "species")
- [search.rs:typo_bound] Restricts typo matching to words >= 4 chars containing no [search.rs:spaceless] characters (max 1 edit for 4..=7 chars, 2 edits for >= 8 chars), and [search.rs:edits_within] aborts early when length diff or every row cell exceeds the bound
- [search.rs:TYPO_TERMS] Caps [search.rs:Index::typos] at 32 nearest [search.rs:LABEL] or [search.rs:PATH] terms (never ID or DESCRIPTION)
- [search.rs:MAX_READINGS] Caps [search.rs:best_reading] at 16 synonym-substituted query evaluations per entry and stops early on [search.rs:EXACT_ID]
- [search.rs:rank] Enforces deterministic total ordering via [search.rs:RankKey] (description-only after non-description, typo-only after non-typo, phrase tier, worst/sum word grade, synonym phrase tier, usage count, recency, kind, label length, catalog order), with [search.rs:DESCRIPTION_WORD] (11) always below [search.rs:SUBSTRING] (10)
- [search.rs:Index::synonyms_of] Sorts returned term indices so HashMap iteration order does not affect match ordering
- [search.rs:synonym_groups] Preserves built-in [words.rs:GROUPS] assignments via or_insert before adding single-word translated catalog terms and stems
- [words.rs:row_words] Marks a catalog word valid only when non-empty, <= [words.rs:MAX_CHARS] (20) chars, and [search.rs:is_one_word]; #[cfg(test)] bounds [words.rs:MAX_GROUPS] (60) and [words.rs:MAX_WORDS] (6) document table limits

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
