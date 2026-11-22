# crates/eps/src/import/ate

## Overview
This directory (`crates/eps/src/import/ate`) contains `names.rs`, which normalizes Adobe Text Engine (ATE) document dictionaries parsed into `super::Val` during EPS import. Older format versions (such as version 11) and newly added fields serialize dictionary keys and typed node tags by string name (e.g., `DocumentResources`, `FontSet`, `FrameStrike`), whereas later versions serialize keys by context-dependent numeric strings and short strike tags.

Starting from the document root (`Kind::Root`), `names.rs` walks `Val::Dict` and `Val::List` values contextually according to each dictionary's `Kind` schema. Known key names for resources, objects, fonts, Kinsoku sets, character/paragraph style sheets and features, frames, runs, tab stops, paints, colors, and strikes are translated to their numeric keys, while unrecognized keys and `Kind::Other` subtrees are preserved unchanged so the downstream ATE reader can consume a uniform numbered structure.

## Interface
- [names.rs:numbered] pub(super) fn numbered(doc: Val) -> Val - Recursively normalizes named ATE text-document dictionary keys and strike StreamTag names in `doc` (starting at `Kind::Root`) into their numbered representation using `super::Val`.

## Invariants
- [names.rs:dict] If a dictionary contains both a named key and its corresponding numbered key, the numbered key's value is preserved (`out.entry(k).or_insert(v)` after inserting numbered keys).
- [names.rs:value] Dictionaries of `Kind::Other` (and lists within them) are returned unchanged without recursing into their keys.
- [names.rs:dict] Keys not matching any entry in `Kind::keys` for the current dictionary kind are preserved verbatim with their original key and value.
- [names.rs:Kind::keys] For `Kind::Strike`, key `"99"` / `"StreamTag"` selects `GLYPH_STRIKE` when its `Val::Name` is `"GlyphStrike"` or `"G"`, and `STRIKE` otherwise; `[names.rs:dict]` shortens known long strike names in `STRIKE_KINDS` to their short tags (`"PC"`, `"F"`, `"R"`, `"L"`, `"S"`, `"G"`).
- [names.rs:based_on] A `Val::Num(n)` under a named key targeting `Kind::ParaSheet` or `Kind::CharSheet` is wrapped into a dictionary containing only the parent key (`"6"` for `ParaSheet`, `"5"` for `CharSheet`).

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-eps`
