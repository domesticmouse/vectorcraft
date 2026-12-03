# crates/eps/src/print

## Overview
`crates/eps/src/print` manages font emission and resource tracking for PostScript print jobs (`PrintFonts`, `FontJob`) in `fonts.rs`. Depending on the selected `PrintFonts` mode (`Outlines`, `Resident`, `Subset`, or `Complete`), `FontJob` resolves faces through `vectorcraft_text::FontDb::global()`, checks embedding licenses and glyph names, partitions glyphs into 256-entry Type 3 fonts (`VCft<face>.<chunk>`) or re-encoded printer-resident font dictionaries, and stages font definitions under a per-page/job-setup byte budget (`MAX_FONTS`).

## Interface
- [fonts.rs:PrintFonts] `pub enum PrintFonts { Outlines, Resident, Subset, Complete }` (default `Outlines`) — selects whether print text is emitted as outlines, printer-resident font names, per-page Type 3 subsets, or complete job-setup Type 3 fonts.
- [fonts.rs:MAX_FONTS] `pub(crate) const MAX_FONTS: usize = 64 << 20` — default 64 MiB byte cap for one page's or job setup's font definitions.
- [fonts.rs:UsedGlyphs] `pub(crate) type UsedGlyphs = BTreeMap<usize, BTreeSet<u32>>` — maps job face index to used glyph IDs.
- [fonts.rs:font_name] `pub(crate) fn font_name(face: usize, chunk: u32) -> String` — formats the 256-glyph PostScript font name `VCft{face}.{chunk}`.
- [fonts.rs:FontJob] `pub(crate) struct FontJob` with `pub mode: PrintFonts`, `pub max: usize`, `pub warnings: Vec<String>`, `pub notes: Vec<String>`, `new(mode)`, `glyph(&mut self, id, gid, elements) -> Option<(usize, f64)>`, `every_glyph(&self, used) -> UsedGlyphs`, `resources(&self, used) -> Vec<String>`, and `define(&mut self, used, s) -> Result<(), String>`.

## Invariants
- [fonts.rs:FontJob::glyph] and [fonts.rs:font_name] Map each glyph `gid` to code `gid & 0xff` (`gid % 256`) of font chunk `gid >> 8` (`gid / 256`), and return `None` (outline fallback) if the layout's glyph outline element count differs from `FontDb::global().outline(&face, gid).elements().len()` or if `PrintFonts::Resident` encounters a glyph without a valid glyph name (recording a deduplicated warning).
- [fonts.rs:FontJob::face] Falls back to outlines (`shown = false`) with a deduplicated warning when `face.embedding()` is `Embedding::Forbidden` or (`PrintFonts::Subset` with `Embedding::Whole`), and requires `face.units_per_em() > 0.0` for Type 3 emission.
- [fonts.rs:plain_name] and [fonts.rs:FontJob::glyph_name] Accept PostScript glyph names only when non-empty, `<= 127` bytes, composed of ASCII graphic characters excluding `[](){}<>/%`, and not equal to `".notdef"`.
- [fonts.rs:FontJob::define], [fonts.rs:FontJob::define_into], and [fonts.rs:type3] Build font definitions in a temporary string buffer before appending to `s`, returning `Err` without mutating `s` if output exceeds `self.max` (`MAX_FONTS`).

## Side Effects
- [fonts.rs:FontJob::glyph], [fonts.rs:FontJob::face], and [fonts.rs:type3] Query the process-global font database singleton via `vectorcraft_text::FontDb::global()` for face metadata and glyph outlines.

## Verification
- Run: `cargo test -p vectorcraft-eps`
