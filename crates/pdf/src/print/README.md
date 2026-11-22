# crates/pdf/src/print

## Overview
The `crates/pdf/src/print` module implements the print pipeline's configuration model, page geometry computation, color separation, and canvas print-tiling projection. `settings.rs` defines the camelCase-serialized `PrintSettings` schema, paper sizes (`Media` including ISO/JIS and Japanese sizes), print enums, ink options (`InkSettings`, `PrintInk`), and range/profile validation (`PrintSettings::check`).

`layout.rs` translates a `Document` and `PrintSettings` into per-page `Layout` transforms and `TileGrid` metadata—selecting artboards or printable art bounds, computing scale, auto-rotation, paper turns/mirroring, copies-per-sheet grids, and overlapping tile windows within page, tile, and copy budgets. `plates.rs` resolves active separation inks (`print_inks`, `document_inks`) and uses `Separator` to clone and convert a `Document` into a single grayscale ink plate (handling overprint knockouts/darkening, PostScript black tolerances, spot-to-process conversion, colorized images, and DCS separated images), while `tiling.rs` maps `PrintPreview` sheets or tile grids back into document-space `TilingPage` rectangles.

## Interface
- [layout.rs:MAX_TILES] pub const MAX_TILES: usize = 1000
- [layout.rs:MAX_COPIES_PER_SHEET] pub const MAX_COPIES_PER_SHEET: usize = 1000
- [layout.rs:Layout] pub(crate) struct Layout
- [layout.rs:TileGrid] pub struct TileGrid
- [layout.rs:regions] pub(crate) fn regions(doc: &Document, set: &PrintSettings) -> Result<Vec<(Option<usize>, Rect)>, PdfError>
- [layout.rs:layout] pub(crate) fn layout(doc: &Document, set: &PrintSettings, warnings: &mut Vec<String>, setting_notes: &mut Vec<String>) -> Result<(Vec<Layout>, Vec<TileGrid>), PdfError>
- [plates.rs:print_inks] pub fn print_inks(doc: &Document, set: &PrintSettings) -> (Vec<PrintInk>, Vec<String>)
- [plates.rs:document_inks] pub fn document_inks(doc: &Document, set: &PrintSettings) -> (Vec<PrintInk>, Vec<String>)
- [plates.rs:Separator] pub(crate) struct Separator<'a> with new, node, and plate
- [settings.rs:PrintArtboards] choice! enum PrintArtboards (All, Range, Ignore)
- [settings.rs:Media] pub enum Media with size, from_name, label, id, Choice, Serialize, and Deserialize
- [settings.rs:Orientation] choice! enum Orientation with landscape and flipped
- [settings.rs:PrintLayers] choice! enum PrintLayers (VisiblePrintable, Visible, All)
- [settings.rs:Origin] choice! enum Origin with factors
- [settings.rs:PrintScaling] choice! enum PrintScaling with tiles
- [settings.rs:OutputMode] choice! enum OutputMode (Composite, Separations)
- [settings.rs:Emulsion] choice! enum Emulsion (Up, Down)
- [settings.rs:PrintImage] choice! enum PrintImage (Positive, Negative)
- [settings.rs:FontDownload] choice! enum FontDownload (None, Subset, Complete)
- [settings.rs:PrintSettings] pub struct PrintSettings with check and paper
- [settings.rs:Placement] pub struct Placement
- [settings.rs:PrintScale] pub struct PrintScale
- [settings.rs:PrintOutput] pub struct PrintOutput
- [settings.rs:InkSettings] pub struct InkSettings
- [settings.rs:PrintInk] pub struct PrintInk with default_angle
- [settings.rs:DEFAULT_FREQUENCY] pub const DEFAULT_FREQUENCY: f64 = 60.0
- [settings.rs:PrintGraphics] pub struct PrintGraphics
- [settings.rs:PrintColor] pub struct PrintColor
- [settings.rs:PrintOverprints] choice! enum PrintOverprints (Preserve, Discard, Simulate)
- [settings.rs:PrintAdvanced] pub struct PrintAdvanced
- [settings.rs:TileOrigin] pub struct TileOrigin
- [settings.rs:MAX_COPIES] pub const MAX_COPIES: u32 = 999
- [tiling.rs:TilingPage] pub struct TilingPage
- [tiling.rs:tiling] pub fn tiling(pv: &PrintPreview, set: &PrintSettings) -> Vec<TilingPage>

## Invariants
- [layout.rs:MAX_TILES] [layout.rs:layout] Each artboard can produce at most MAX_TILES (1000) tiles; exceeding this returns Err(PdfError::BadSetting).
- [layout.rs:MAX_COPIES_PER_SHEET] [layout.rs:layout] Copies per sheet cannot exceed MAX_COPIES_PER_SHEET (1000); if fewer than 1 copy fits in either dimension, layout falls back to 1 copy per sheet with a note in setting_notes.
- [layout.rs:layout] Total pages across artboards and tiles cannot exceed super::MAX_PAGES, and an empty resulting page list returns Err(PdfError::BadSetting("nothing to print")).
- [layout.rs:layout] Imageable width and height must be >= 1.0 pt, fit scaling factor must be finite and > 0.0, and tile overlap o must satisfy o * 2.0 < tile.0.min(tile.1); violations return Err(PdfError::BadSetting).
- [layout.rs:regions] Returns Err(PdfError::NoArtboards) when artboards are selected on a 0-artboard document, Err(PdfError::BadSetting) if ignore-artboards finds no printable art or skip_blank leaves no non-blank artboards, and delegates range parsing errors.
- [layout.rs:printed] Excludes invisible nodes, template layers (template: true), and guide paths (guide: true), expanding bounds by vectorcraft_brush::reach_within(n) when positive.
- [plates.rs:MAX_NAMED] [plates.rs:document_inks] Unknown ink option names and non-spot process inks requesting convert_to_process produce warnings listing at most MAX_NAMED (10) names before summarizing remaining counts.
- [plates.rs:ink_options] Duplicate InkSettings entries with the same name resolve first-entry-wins.
- [plates.rs:Separator::converts] REGISTRATION swatch links are never converted to process inks regardless of spots_to_process or per-ink convert_to_process.
- [plates.rs:Separator::none] On PostScript plates (postscript = true), process-separated colors qualifying as 100% black (is_black_ink(c, 1.0, false)) with coverage <= 0.005 are treated as zero ink.
- [plates.rs:Separator::clear_inkless_overprints] Only BlendMode::Normal overprinting fills/strokes and overprinting text run fills/strokes with zero plate ink are cleared to Paint::None (except white paints when discard_white is enabled).
- [plates.rs:Separator::plate] Outputs a Document with color_mode set to ColorMode::Rgb where colors are grayscale ink coverages and colorized image pixels are preserved under null-delimited keys ({key}\u{0}colorized).
- [settings.rs:PrintSettings::check] Enforces numeric bounds via within(): copies in 1..=999 (MAX_COPIES); custom width/height in 72.0..=14_400.0 pt; placement.x/y and tile_origin.x/y in -14_400.0..=14_400.0 pt; scale.width/height in 1.0..=1000.0%; overlap and gutter in 0.0..=720.0 pt; margin in 0.0..=144.0 pt; graphics.flatness in 0.2..=100.0; ink frequency in 1.0..=1000.0 lpi; and ink angle in -360.0..=360.0 degrees.
- [settings.rs:PrintSettings::check] Requires scale.width == scale.height when scale.linked is true, rejects non-empty color.profile values that do not resolve to an RGB or CMYK profile, and runs marks.check() and bleed.check().
- [settings.rs:Media::from_name] [settings.rs:Media::Deserialize] Matches paper IDs and dialog labels case-insensitively across ASCII alphanumeric characters (keeping b4/b5 as ISO 216 and separate from JIS variants) and rejects empty or unknown names.
- [tiling.rs:tiling] Non-tiled previews deduplicate consecutive separation sheets sharing (artboard, tile) and skip non-invertible sheet transforms (!det.is_finite() || det.abs() < 1e-12).

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-pdf`
