# vectorcraft-affinity

The reader is [`craft-affinity`](https://github.com/storytold/craft-libs/tree/main/crates/affinity) in craft-libs; this crate re-exports it under its old name for the corpus tests and fuzz targets. The engine maps its document onto VectorCraft art (`crates/engine/src/cmd/fileio/affinity`), as described below.

An independent, bounded Rust reader for native Affinity documents: `.af` from Affinity 3 and
`.afdesign`, `.afphoto` and `.afpub` from Affinity 1 and 2 (container versions 8 to 12). It reads
the archive, the tagged object stream in `doc.dat` and the part of the document model listed below,
and hands the engine a document in pixels with every transform composed. It does not write
Affinity files.

## What is imported

| Affinity | VectorCraft |
|---|---|
| Pages, Publisher spreads (one or two pages) | artboards, spreads side by side |
| Master pages (`MpCh`) shown on pages through master page instances (`MPIN`: master, page offset, master page, count) | a locked "Master A, B…" layer at the bottom holding each master page's objects on the pages that show it |
| Artboards (legacy `ABEn` or Affinity 3 `phrp`/`aprp`), with name, paint and any transform | artboards plus a clip group with the actual vector outline, background and stroke |
| Layers (`Scop`), groups (`Grup`), pass-through or isolated | layers and sublayers, groups |
| Curves (`PCrv`): cubic subpaths, closed flags, live corners (`CnrD`) | paths (multi-subpath curves fill even-odd) |
| Rectangles with corner radii (relative or absolute, locked or per corner) and round or straight corners, ellipses, polygons (smooth too), stars, square stars, pies, triangles, trapezoids | paths |
| Compound shapes (`Comp`, add and subtract) | one even-odd path |
| A shape, curve or text with children clips them | clip group whose clipping path keeps its fill (behind) and stroke (over) |
| Vector masks (`AdCh` curves and shapes) | clip group |
| Pixel masks (`MRst`, attached or as a layer in a group) | opacity mask |
| Solid fills: RGBA, HSLA, CMYK, grey, Lab (D50) | fill appearance (alpha as fill opacity) |
| Linear, elliptical and radial gradients with Affinity's midpoint bias | gradients (the bias as the midpoint where the blend is half way) |
| Strokes: weight, scale with object, dash pattern and phase, alignment, miter limit, behind the fill; a stroke whose style is None (every shape stores one, black and 1 px) is left out | stroke appearance |
| A stroke's pressure curve (`LDeP`: position along the path against width) | the stroke's width profile, the curve sampled at 2 to 8 points per segment (256 segments at most), widths up to the full weight |
| Fill layers (`FRst`) | filled rectangles |
| Artistic and frame text: Unicode scalar-indexed runs, stored fallback font, family/weight/style, boolean OpenType features, all caps, underline, strikethrough, size, tracking, horizontal scale, fixed leading, colour, outlined characters, first baseline; each paragraph's alignment, indents, space before and after, fixed and automatic leading; frame text sized by its text scale (`FTxS`), not its frame's transform | point type and area type, one paragraph style per paragraph; artistic text whose paragraphs align differently keeps them aligned within its longest line (by indents), as Affinity draws it; a frame's first line hangs from its capitals' tops, and a frame whose last lines' descenders hang out of it is made just tall enough to show them; line breaks inside a paragraph become paragraphs without spacing between them; table cells place their text as Affinity does (centred from the capitals' tops to the last baseline, reaching out of a cell too short for it) |
| Tables (`TxtT`): grid, cell text, merged cells, cell insets and vertical alignment, the line on every cell edge | a group of area type per cell and a stroked line per edge (VectorCraft has no tables) |
| Placed images (`ImgN`): the original JPEG/PNG embedded in the file | embedded images |
| Pixel layers (`Rstr`): RGBA 8/16-bit and CMYK 8-bit tiles, cropped to their content; source-backed RGBA8 JPEG/PNG tiles with matching dimensions and zero origin; the document's CMYK colour profile (`CMYP`) | embedded PNG images; CMYK layers through the document's profile (relative colorimetric, black-point compensation, as Affinity converts them), or, without one, CMYK images that keep their inks |
| Embedded Affinity documents (`EmbN` with an `EmDc` entry), four deep at most | their first page's content, editable (their artboards only clip, they don't become artboards; their master pages are left out); other embedded documents and symbols as the picture Affinity cached of them |
| Layer effects: drop shadows, outer glows, inner shadows; outlines; colour and gradient overlays in any blend mode | Stylize › Drop Shadow and Outer Glow, Inner Glow at the edge (approximated); one more stroke on shapes (around their own stroke), the characters' stroke on text; overlays baked into fill, stroke, text colours and pixels (a group's over its children's) |
| Opacity, visibility, lock, names, the blend modes VectorCraft has | the same |

Everything else is reported in the import warnings, one line per kind with a count, never
dropped silently: bevel, blur and other layer effects, adjustment layers and live filters, brush strokes, pressure curves that can't be read or that go past the million points one document may hold,
transparency gradients, fill opacity, bitmap fills, master pages based on other master pages,
special shapes (cloud, heart, cog, callouts, arrows…, imported as their bounding ellipse), corner
types other than round or straight, stars with rounded points, several fills or strokes on one object (the
active one is used), skewed or flipped text, characters of different transparency in one text, text fields such as page numbers, text threading, frames with
columns or a curved outline, table cell fills, unsupported font selectors, grey/Lab/32-bit pixels, CMYK pixels with transparency in a document
without a CMYK profile (converted through VectorCraft's working CMYK profile) and Affinity-only blend modes (Add, Linear Light… as Normal).

When the native document can't be read at all, the engine opens the embedded PNG preview instead,
with a warning that names the reason; that preview can't be placed, used as a template or mined
for swatches and styles. Save never writes back over the Affinity file.

## Provenance and clean-room

Affinity has no published file-format specification, so this reader is built only from a public
description of the format and from public files, never from Affinity itself. This is how the sibling app PhotoCraft already treats formats that
are only partly documented:
its PSD reader fills the gaps in Adobe's specification from the MIT-licensed psd-tools and
ag-psd, and its camera raw decoder recovered Nikon's compression tables by black-box analysis
of CC0 sample files.

* **No Affinity software.** Affinity was never downloaded, installed, run, scripted, screenshotted or
  disassembled for this work, and nothing from an Affinity installation (program code, resources,
  presets, fonts, colour profiles) was read. No file was made with Affinity for it: every sample
  is a document its author published.
* **A public, permissively licensed description.** The container and object-stream layout was
  learned from [VMDevCpp/afread](https://github.com/VMDevCpp/afread) (MIT, at
  `04b672334a43e3e37ded6b5ffc57af231d589774`, written for container versions 7–11) and re-described
  in our own words before this Rust code was written; no code was translated. No GPL/AGPL code (such
  as Inkscape's Affinity extension) was read.
* **Every structure checked against public files.** afread doesn't say how its author learned the
  format, so nothing here rests on it alone: each structure the reader relies on is confirmed by
  the public documents. Every archive entry carries a CRC-32 that must match, and every field in
  the object stream names its own type, so a misread layout fails loudly instead of producing
  plausible wrong data.
* **Meaning fitted to Affinity's own pictures.** What shapes, paints, text and pixel data mean was
  worked out by comparing our render with the thumbnail every Affinity document embeds (Affinity's
  render of itself), on 176 public documents saved by Affinity 1.x, 2.x and 3.0/3.1 on Windows,
  macOS and iPad. The collection has since grown to 189 distinct documents, and the reader opens
  all of them. Most are published under CC0, MIT, BSD, Apache-2.0 or CC BY (-SA); the others
  (no licence stated, or GPL or non-commercial terms) were only opened locally to compare
  pictures, never committed or redistributed. The corpus test keeps the comparison for the pinned
  files, which are CC0, MIT or Apache-2.0 only.
* **Nothing of Affinity's is in this repository**: no program code, assets or documents. The test
  files are fetched at pinned commits and sha256-verified, never committed.
* **Read-only.** Nothing is written in Affinity's format; export waits until someone can check
  written files in Affinity itself.

The reader also has independent copies in PhotoCraft's `photocraft-affinity` and DesignCraft's
`designcraft-affinity`. Tables, paragraph formats, text scale, master pages, layer effects,
overlays, embedded documents, large pixel layers and HEIC photos were added in DesignCraft
([storytold/designcraft#291](https://github.com/storytold/designcraft/pull/291)) and brought back
here, from the same public fixtures and the thumbnails of documents their owners made, used only
locally. Automatic leading (the font size plus the font's line gap, for artistic and frame text)
was fitted on the thumbnails of one such local document with 56 artboards and on the public Patchy
text-frame fixture.

## Validation

* `engine/tests/it/affinity_features.rs` covers pages, several artboards per canvas and per spread,
  master pages, tables, paragraph formats, text scale, layer effects, overlays and embedded
  documents (whose artboards don't become artboards) on synthetic documents, and mutates them.
  `engine/tests/it/affinity_local.rs` compares every artboard of local documents with their thumbnail
  when `AFFINITY_SAMPLES` points at a folder (never in CI; nothing is committed).
* Unit tests on synthetic containers built by the `synth` feature (stored, zlib and zstd entries,
  checksums, budgets, cycles, hostile streams, every truncation) and property tests of random
  mutations.
* `cargo xtask corpus --affinity` fetches 51 public CC0/MIT/Apache-2.0 documents at pinned
  commits, SHA-256 verified against `xtask/affinity-corpus.sha256`, with upstream license notices.
  Of these, 33 are current `.af`: four CC0 vector illustrations and 28 original Affinity 3.2.3
  feature probes plus one separately identified derived regression input from
  [SethRobinson/Patchy](https://github.com/SethRobinson/Patchy). Only document data and provenance
  notices were inspected, never that project's importer or authoring scripts.
* `tests/it/real_files.rs` parses every file and freezes the modeled features of all 33 current
  `.af` files. Native raster tests compare decoded pixels with independent embedded images;
  text tests assert Unicode run boundaries, fallback fonts and feature retention.
* `engine/tests/affinity_corpus.rs` requires editable native import, exact `.vectorcraft`
  save/reload, and SVG/PDF/PSD export of every board in all 33 current files. It checks SVG/PDF
  dimensions and reimport, and independently decodes PSD merged pixels using the published
  specification. These are VectorCraft consistency checks, not independent Affinity PSD oracles.
  Saved-thumbnail comparisons cover the existing 22 documents plus nine new representative
  fixtures, checking every board; unsupported effects and text layout are not claimed visually
  faithful. The Affinity corpus workflow requires the files, so missing fixtures cannot silently
  pass CI. Run locally with `AFFINITY_CORPUS_REQUIRED=1` for the same strict gate.
* Synthetic engine regressions cover nested, rotated and curved artboards, negative origins,
  multiple spreads and resolution conversion, alongside text recovery and native save/export.
* `engine/tests/import_fuzz.rs` mutates a synthetic native document's stream and archive, and
  documents with layer effects, colour overlays (also over tables), line styles, paragraph and
  character formats, tables, master pages, CMYK pixel layers and embedded documents (the embedding
  and the embedded stream), and checks that whatever opens also renders and exports.
  `tests/it/import_limits.rs` builds hostile documents against the limits below: grids of 16 million
  cells, grids and stories shared by many layers, 200 000 paragraphs, a document embedded hundreds
  of times. `fuzz/` has `cargo-fuzz` targets for the whole reader (`container`) and the object
  stream (`stream`):

  ```sh
  cd crates/affinity
  cargo +nightly fuzz run stream -- -max_total_time=600
  ```

The source audit, licensing decisions and remaining complex-document/font cases are recorded in
[affinity-validation.md](../../docs/affinity-validation.md). Reopening VectorCraft's exports in
Affinity remains an independent validation step that hasn't been done.

What has not been verified: files from Affinity builds or platforms outside the public set, files
written by other applications, rotated or skewed images against Affinity's render, mask polarity
against a render with and without the mask, and anything listed as a warning above. The `synth`
builders write only what this reader accepts; Affinity has never opened their output, so they are
test fixtures, not an exporter.

## Safety limits

Every size is checked before it is allocated: 256 MiB per archive entry and 1 GiB per import by
default (`Limits`), a 64 MiB zstd window, 4096 saved revisions, array lengths no longer than the
bytes left, 16 777 216 decoded values per document stream (fields and array elements together, counted before
anything is allocated: a value takes about 40 bytes in memory however few it took in the file; the largest of
those 189 public documents uses 3.3 million), 384 levels of object nesting, 128 levels of layers, 500 000 layers, four million curve
nodes per curve; compound outlines also cap recursion at 128 levels, operand visits at 100 000
and cumulative geometry work at four million, rejecting cycles and partial results on limits.
Pie sweeps normalize finite angles in constant time. Pixel layers are decoded at no more than 64
megapixels each (cropped to their content first; larger ones are read at a half, a quarter… of
their resolution) and 512 megapixels for the whole document; pixel masks are read only over what
they mask (all of it under artistic text, whose glyphs only the layout places). One budget covers
the whole read: layers, pixels, 16 million characters of stories and 262 144 table cells, so
content that many layers link, or a document embedded many times, can't multiply them. Embedded
documents nest four deep at most; both of their readings are charged to that budget and to the
importing document's archive limits, also when they fail part of the way. Tables have at most
4096 rows and columns and 65 536 cells, and 64 layer effects per node are read. Gradients are
limited to 1024 stops. Text collection is bounded to a million characters per node before
allocation, with a cumulative 16 MiB budget for owned font names (256 bytes at most each),
features and gradient stops; paragraph formats are matched to runs by binary search. Exhaustion
warns and uses default attributes for remaining text, preserving its characters. Colour and
gradient overlays share one work budget per import (`overlay::MAX_WORK`: the nodes and pixels
each is baked into); past it they are left out, and said. In VectorCraft, master pages are
copied onto at most as many objects, characters and pixels as a document may hold, a few times
over, and objects beyond `MAX_COORD` of the origin are left out.
Every archive entry's CRC-32 and size must match. Malformed input returns an `Error`; the
crate has no panics outside tests.

## Privacy

Affinity documents can hold the folder they were saved in, user names, original image paths and
XMP metadata. This reader never imports those fields.

## Subdirectories & Boundaries
- [fuzz](./fuzz/README.md) - The `crates/affinity/fuzz` directory defines the `vectorcraft-affinity-fuzz` Cargo fuzzing package, which groups `libfuzzer-sys` targets under `fuzz_targets/` for testing `vectorcraft-affinity` decoding and parsing on arbitrary byte inputs. Its two fuzz targets (`container.rs` and `stream.rs`) exercise container header/preview decoding, stream parsing, synthetic container assembly, and bounded document reading.
- [src](./src/README.md) - `crates/affinity/src` contains a single `lib.rs` file that re-exports `craft_affinity::*` under strict `#![forbid(unsafe_code)]` and clippy panic-prevention lints, preserving the `vectorcraft-affinity` crate boundary for tests, fuzzers, and CI.

## Interface
- [src/lib.rs:craft_affinity::*] Re-exports all public items from the external `craft_affinity` crate (`vectorcraft-affinity` crate boundary in `crates/affinity/Cargo.toml`).
- [fuzz](./fuzz/README.md) ([fuzz_targets](./fuzz/fuzz_targets/README.md)) — `vectorcraft-affinity-fuzz` Cargo fuzzing package (`crates/affinity/fuzz`) grouping `libfuzzer-sys` targets `container` (`container.rs`) and `stream` (`stream.rs`) under `fuzz_targets/`, invoked via `cargo +nightly fuzz run` under `crates/affinity`.
- `craft-affinity` — Upstream Affinity document reader crate in `storytold/craft-libs`.
- `Limits` — Default import size and resource limit configuration (256 MiB per archive entry, 1 GiB per import).
- `Error` — Error type returned on malformed input, checksum mismatch, or limit violations.
- `overlay::MAX_WORK` — Per-import work budget for baking colour and gradient overlays.
- `MAX_COORD` — Maximum coordinate distance from origin for imported VectorCraft objects.
- `synth` — Cargo feature enabling synthetic Affinity container builders for tests and fuzzing.
- `crates/engine/src/cmd/fileio/affinity` — Engine importer mapping decoded Affinity documents into VectorCraft art.
- Supported file formats & container versions: `.af` (Affinity 3), `.afdesign`, `.afphoto`, `.afpub` (Affinity 1 and 2, container versions 8 to 12).
- Archive & stream entries: `doc.dat`, `CMYP`, `EmDc`.
- Affinity document object tags: `MpCh`, `MPIN`, `ABEn`, `phrp`, `aprp`, `Scop`, `Grup`, `PCrv`, `CnrD`, `Comp`, `AdCh`, `MRst`, `LDeP`, `FRst`, `FTxS`, `TxtT`, `ImgN`, `Rstr`, `EmbN`.
- `AFFINITY_SAMPLES` — Environment variable pointing to a local sample folder for `engine/tests/it/affinity_local.rs`.
- `AFFINITY_CORPUS_REQUIRED` — Environment variable enabling strict corpus test gating.
- `cargo xtask corpus --affinity` — Fetches and SHA-256 verifies pinned corpus files against `xtask/affinity-corpus.sha256`.

## Invariants
- [src/lib.rs:#![forbid(unsafe_code)]] Forbids all unsafe code within the crate.
- [src/lib.rs:#![deny(clippy::unwrap_used, clippy::expect_used, clippy::panic, clippy::unimplemented, clippy::todo, clippy::unreachable)]] Enforces panic-free lints at compile time via clippy denies on `unwrap`, `expect`, `panic`, `unimplemented`, `todo`, and `unreachable`.
- Read-only: never writes Affinity files, and Save never writes back over an imported Affinity file.
- Clean-room & repository hygiene: contains no Affinity software, assets, or documents; corpus fixtures are fetched at pinned commits and SHA-256 verified against `xtask/affinity-corpus.sha256`, never committed.
- No panics outside tests: malformed input returns `Error`; every archive entry CRC-32 and size must match, and every object-stream field names its own type so misread layouts fail loudly.
- Pre-allocation checking & transform composition: all sizes are checked before allocation; decoded documents are handed to the engine in pixels with every transform composed.
- Container & stream bounds (`Limits`): 256 MiB max per archive entry, 1 GiB max per import, 64 MiB zstd window, 4096 max saved revisions, array lengths cannot exceed remaining bytes, 16,777,216 max decoded values per document stream, 384 max object nesting levels, 128 max layer nesting levels, and 500,000 max layers.
- Geometry & angle bounds: 4,000,000 max curve nodes per curve; compound outlines (`Comp`) cap recursion at 128 levels, operand visits at 100,000, and cumulative geometry work at 4,000,000, rejecting cycles and partial results on limits; pie sweeps normalize finite angles in constant time.
- Raster & mask bounds: pixel layers (`Rstr`) decode at <= 64 megapixels each (cropped to content first, downsampled by powers of two if larger) and <= 512 megapixels per document; pixel masks (`MRst`) are read only over the masked bounds (or full area under artistic text).
- Shared read budget: one budget per import covers layers, pixels, 16,000,000 story characters, and 262,144 table cells so shared links or repeated embeddings cannot multiply resource usage.
- Embedded documents (`EmbN`/`EmDc`): nest at most 4 levels deep, charge both readings to the shared budget and importing archive limits even on partial failure, use their artboards only for clipping, and omit their master pages.
- Tables, effects, strokes & gradients: tables (`TxtT`) allow at most 4096 rows, 4096 columns, and 65,536 cells; at most 64 layer effects per node; gradients allow at most 1024 stops; pressure curves (`LDeP`) sample 2 to 8 points per segment up to 256 segments with widths up to full stroke weight; strokes with style `None` are omitted.
- Text bounds & layout: text collection is capped at 1,000,000 characters per node before allocation with a cumulative 16 MiB budget for owned font names (<= 256 bytes each), OpenType features, and gradient stops; paragraph formats match runs via binary search; automatic leading equals font size plus font line gap; exhaustion warns and falls back to default attributes while preserving characters.
- Overlay & engine import caps: colour and gradient overlays share one per-import work budget (`overlay::MAX_WORK`), omitting and warning past the limit; master pages copy onto at most a small multiple of document object, character, and pixel limits; objects beyond `MAX_COORD` from the origin are omitted.
- No silent drops: unsupported features (e.g., bevel/blur, adjustments/live filters, brush strokes, special shapes as bounding ellipses, unsupported blend modes as Normal) are always reported in import warnings (one line per kind with count).
- Fallback preview invariant: when native reading fails completely, the engine opens the embedded PNG preview with a warning naming the reason, and prohibits placing it, using it as a template, or mining it for swatches and styles.
- Privacy invariant: save-folder paths, user names, original image paths, and XMP metadata are never imported.

## Side Effects
- Allocates in-memory decoded document, path, text, gradient, and raster pixel buffers bounded by `Limits` and shared per-import budgets during parsing.
- Engine import (`crates/engine/src/cmd/fileio/affinity`) populates VectorCraft document state (artboards, spreads, layers, paths, clip/opacity masks, images, text, styles) and emits import warnings for unsupported features, budget exhaustion, or fallback preview usage.
- When native parsing fails completely, loads the embedded PNG preview in a restricted read-only preview mode with an explanatory warning.
- Bakes colour and gradient overlays directly into fills, strokes, text colours, and pixel data up to `overlay::MAX_WORK`.
- Converts CMYK pixel layers via the document `CMYP` profile (relative colorimetric with black-point compensation) or via VectorCraft's working CMYK profile when transparent without `CMYP`.
- Strips private metadata (save folders, user names, original image paths, XMP metadata) from imported documents.
- `cargo xtask corpus --affinity` downloads 51 pinned public corpus files and verifies their SHA-256 hashes against `xtask/affinity-corpus.sha256`; `engine/tests/it/affinity_local.rs` reads local files from `AFFINITY_SAMPLES` when set.

## Verification
- Run: `cargo test -p vectorcraft-affinity`
