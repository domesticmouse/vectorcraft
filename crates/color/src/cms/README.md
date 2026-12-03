# crates/color/src/cms

## Overview
The `crates/color/src/cms` module in `vectorcraft-color` implements four core color-management components:
- `generic.rs`: Implements VectorCraft's parametric SWOP-like CMYK press model (`GenericCmyk`, `GenericCmykParams`, `BlackGeneration`, `swop_like`) with optional `Lattice` residual correction (`with_correction`), GCR/UCR separation, TAC enforcement, damped Levenberg-Marquardt CMY solving, and gamut boundary mapping.
- `icc.rs`: Wraps `moxcms` (`IccProfile`) for sanitized ICC profile parsing (`repeated_tag`, `localized_text_fits`), built-in RGB/CMYK/Gray profile construction (`builtin_rgb`, `cmyk_profile`, `gray_profile`), deterministic ICC encoding (`encode`), and cached sRGB, direct RGB, and same-model transforms.
- `lab.rs`: Provides D50 reference white (`D50`), `Lab` color space conversions with Bradford-adapted D50 CIE XYZ/L*a*b* and sRGB matrices, 3x3 matrix multiplication (`mat_mul`), and CIE76 (`delta_e76`) / CIEDE2000 (`delta_e2000`) color difference metrics.
- `measured.rs`: Parses embedded CGATS/ICC characterization datasets (`CONDITIONS`: FOGRA51, FOGRA52; `parse`), fits `GenericCmyk` press parameters (`fit`, `model`), and solves a regularized 9-knot 4D `Lattice` (`Lattice::fit`, `Lattice::at`) via conjugate gradients to model residual CMYK-to-Lab deviations.

## Interface
- [generic.rs:BlackGeneration] pub struct BlackGeneration { curve: [(f32, f32); 13], shortfall: f32, black_point_k: f32 }
- [generic.rs:GenericCmykParams] pub struct GenericCmykParams { name: &'static str, paper: Lab, primaries: [Lab; 15], tvi50: [f32; 4], tvi40: [f32; 4], tac: f32, bg: BlackGeneration }
- [generic.rs:swop_like] pub fn swop_like() -> GenericCmykParams
- [generic.rs:GenericCmyk] pub struct GenericCmyk (pub params: GenericCmykParams) with methods paper_xyz, new, with_correction, name, black_point_build, to_xyz, to_xyz_rel, to_lab_rel, to_lab_abs, display_xyz, to_srgb, black_point, separate, max_chroma, gamut_map, from_lab, from_srgb, gamut_error
- [icc.rs:IccProfile] pub struct IccProfile (pub name: String, pub kind: ProfileKind) with methods from_profile, from_bytes, bytes, to_srgb, to_srgb_into, to_srgb_pixels, from_srgb, to_rgb_of, to_same_model_of, usable
- [icc.rs:builtin_rgb] pub fn builtin_rgb(name: &str) -> Option<IccProfile>
- [icc.rs:builtin_rgb_bytes] pub(super) fn builtin_rgb_bytes(name: &str) -> Result<Vec<u8>, CmsError>
- [icc.rs:encode] pub(super) fn encode(p: &ColorProfile) -> Result<Vec<u8>, CmsError>
- [icc.rs:NO_COPYRIGHT] pub(super) const NO_COPYRIGHT: &str
- [icc.rs:cmyk_profile] pub(super) fn cmyk_profile(...) -> ColorProfile
- [icc.rs:gray_profile] pub(super) fn gray_profile(name: &str) -> ColorProfile
- [icc.rs:repeated_tag] pub(crate) fn repeated_tag(bytes: &[u8]) -> Option<u32>
- [icc.rs:localized_text_fits] pub(crate) fn localized_text_fits(bytes: &[u8]) -> bool
- [lab.rs:D50] pub const D50: [f32; 3] — D50 reference white (ICC PCS, Y = 1)
- [lab.rs:Lab] pub struct Lab { pub l: f32, pub a: f32, pub b: f32 } (Clone, Copy, Debug, Default, PartialEq, Serialize, Deserialize)
- [lab.rs:Lab::new] pub const fn new(l: f32, a: f32, b: f32) -> Self
- [lab.rs:Lab::chroma] pub fn chroma(&self) -> f32
- [lab.rs:Lab::hue] pub fn hue(&self) -> f32
- [lab.rs:Lab::from_lch] pub fn from_lch(l: f32, c: f32, h_deg: f32) -> Self
- [lab.rs:xyz_to_lab] pub fn xyz_to_lab(xyz: [f32; 3]) -> Lab
- [lab.rs:lab_to_xyz] pub fn lab_to_xyz(lab: Lab) -> [f32; 3]
- [lab.rs:srgb_to_linear] pub fn srgb_to_linear(v: f32) -> f32
- [lab.rs:linear_to_srgb] pub fn linear_to_srgb(v: f32) -> f32
- [lab.rs:srgb_to_xyz] pub fn srgb_to_xyz(rgb: [f32; 3]) -> [f32; 3]
- [lab.rs:xyz_to_srgb_unclipped] pub fn xyz_to_srgb_unclipped(xyz: [f32; 3]) -> [f32; 3]
- [lab.rs:xyz_to_srgb] pub fn xyz_to_srgb(xyz: [f32; 3]) -> [f32; 3]
- [lab.rs:srgb_to_lab] pub fn srgb_to_lab(rgb: [f32; 3]) -> Lab
- [lab.rs:lab_to_srgb] pub fn lab_to_srgb(lab: Lab) -> [f32; 3]
- [lab.rs:srgb_linear] pub fn srgb_linear(rgb: [f32; 3]) -> [f32; 3]
- [lab.rs:mat_mul] pub(crate) fn mat_mul(m: &[[f32; 3]; 3], v: [f32; 3]) -> [f32; 3]
- [lab.rs:delta_e76] pub fn delta_e76(x: Lab, y: Lab) -> f32
- [lab.rs:delta_e2000] pub fn delta_e2000(x: Lab, y: Lab) -> f32
- [measured.rs:Condition] pub struct Condition { pub name: &'static str, pub reference: &'static str, pub data: &'static [u8], pub tac: f32 }
- [measured.rs:REGISTRY] pub const REGISTRY: &str = "http://www.color.org"
- [measured.rs:CONDITIONS] pub const CONDITIONS: [Condition; 2] (FOGRA51 and FOGRA52 with tac: 3.0 and embedded characterization data)
- [measured.rs:condition] pub fn condition(name: &str) -> Option<&'static Condition>
- [measured.rs:Patch] pub struct Patch { pub cmyk: [f32; 4], pub lab: Lab }
- [measured.rs:parse] pub fn parse(data: &[u8]) -> Option<Vec<Patch>>
- [measured.rs:model] pub fn model(condition: &Condition) -> Option<GenericCmyk>
- [measured.rs:fit] pub(crate) fn fit(condition: &Condition, patches: &[Patch], smoothing: f64) -> Option<GenericCmyk>
- [measured.rs:SMOOTHING] pub(crate) const SMOOTHING: f64 = 0.02
- [measured.rs:Lattice] pub struct Lattice with methods at, fit

## Invariants
- [generic.rs:GenericCmyk::new] Clamps each primary XYZ component to >= 1e-6; [generic.rs:GenericCmyk::to_lab_rel] clamps output Lab.l >= 0.0 when a Lattice correction is present; [generic.rs:GenericCmyk::gain] treats non-finite dot areas as 0.0 and clamps effective dot areas to [0.0, 1.0].
- [generic.rs:GenericCmyk::solve_cmy] Bounded damped Levenberg-Marquardt solver (max 40 iterations, 8 damping steps) keeps CMY values within [0.0, 1.0].
- [generic.rs:GenericCmyk::separate] Enforces params.tac via up to 6 UCR steps raising K up to 1.0, falls back to scaling CMY if sum > tac, zeroes channels < 1e-4, and caps at 1.0; near-white (l >= 99.99, |a| < 0.01, |b| < 0.01) returns [0.0; 4].
- [generic.rs:GenericCmyk::gbd] Samples only builds with c + m + y + k <= params.tac + 1e-3 into the 51 x 72 (GBD_L x GBD_H) gamut boundary table.
- [generic.rs:GenericCmyk::display_xyz] In media-relative mode with bpc, subtracts black_rel and clamps each XYZ channel at >= 0.0.
- [icc.rs:IccProfile::from_profile] Restricts parsed profiles to RGB, CMYK, or Gray (returning CmsError::Unsupported otherwise).
- [icc.rs:IccProfile::from_bytes] Enforces localized_text_fits(bytes) (total mluc record lengths + 12-byte headers <= MAX_LOCALIZED_TEXT = 1 << 20 using checked/saturating arithmetic) and repeated_tag(bytes).is_none() before calling moxcms::ColorProfile::new_from_slice.
- [icc.rs:IccProfile::to_srgb_into] / [icc.rs:IccProfile::to_srgb_pixels] / [icc.rs:IccProfile::to_same_model_of] Check exact/multiple channel counts and matching ProfileKind (for same-model) and clamp all output channels to [0.0, 1.0].
- [icc.rs:IccProfile::to_rgb_of] / [icc.rs:IccProfile::to_same_model_of] Disable black-point compensation when intent == Intent::AbsoluteColorimetric, clamp computed black luminance to [0.0, 0.5], clear linear.cicp = None on linearized profiles, and recover from poisoned Mutexes via unwrap_or_else(|e| e.into_inner()).
- [icc.rs:IccProfile::direct_xf] Requires dest.kind == ProfileKind::Rgb and evicts cached transforms whose profiles_generation() no longer matches the current generation.
- [icc.rs:encode] / [icc.rs:aligned] Pin header creation timestamp (bytes 24..36) to 2026-01-01 00:00:00; pad tag offsets and file length to 4-byte boundaries (when tag count <= 1000 and offsets/sizes are in bounds), update header length, and zero profile ID bytes 84..100 when realigned.
- [icc.rs:cmyk_profile] Builds 9^4 A2B, 17^3 B2A, and 9^3 gamut LUTs (gamut = 0 where delta_e2000 <= 3.0, else u16::MAX) for perceptual, saturation, and colorimetric intents with D50 white and paper media_white_point.
- [lab.rs:D50] Reference white for XYZ <-> Lab conversions is fixed to D50 ([0.964_22, 1.0, 0.825_21]) with Bradford-adapted D50 sRGB matrices (SRGB_TO_XYZ, XYZ_TO_SRGB).
- [lab.rs:Lab::hue] Hue angle is normalized to [0.0, 360.0) degrees via rem_euclid(360.0).
- [lab.rs:xyz_to_srgb] Linear RGB channels are clamped to 0.0..=1.0 before encoding, and encoded outputs > 0.99999 snap to 1.0 while < 1e-6 snap to 0.0.
- [lab.rs:delta_e2000] Computed in f64 with parametric factors kL = kC = kH = 1, handling zero-chroma cases without NaN and clamping the final radicand via v.max(0.0).sqrt().
- [measured.rs:parse] Rejects files reaching MAX_PATCHES (20_000) data rows, requires valid UTF-8 with BEGIN_DATA_FORMAT..END_DATA_FORMAT (CMYK_C, CMYK_M, CMYK_Y, CMYK_K, LAB_L, LAB_A, LAB_B) and BEGIN_DATA..END_DATA, validates finite CMYK inputs in 0.0..=100.0 (scaled to 0.0..=1.0), and verifies NUMBER_OF_SETS matches row count when present.
- [measured.rs:fit] Requires a paper patch ([0.0; 4]) with finite positive XYZ, all 15 solid/overprint primary combinations, and valid single-ink tone_increase curves for all 4 inks (clamping tvi50/tvi40 to 0.0..=0.45).
- [measured.rs:Lattice::fit] / [measured.rs:Lattice::at] Pin the zero-ink paper node to 0.0 with 1e-9 diagonal regularization, solve the 9^4 (6561-node) lattice per Lab channel via conjugate gradients (up to 4000 iterations), and map non-finite CMYK inputs to 0.0 while clamping finite inputs and cell fractions to 0.0..=1.0.

## Side Effects
- [generic.rs:GenericCmyk::gbd] Lazily computes and stores the gamut boundary descriptor in a per-instance OnceLock<Gbd>.
- [icc.rs:IccProfile::from_profile] Atomically increments global static NEXT_ID: AtomicU64 (Ordering::Relaxed) to assign each instance a unique id.
- [icc.rs:IccProfile::to_xf] / [icc.rs:IccProfile::inverse_xf] Lazily initialize per-instance [OnceLock<Xf>; 4] caches for sRGB transforms.
- [icc.rs:IccProfile::direct_xf] / [icc.rs:IccProfile::to_same_model_of] Lock per-instance Mutex caches (direct, same_model), prune entries from prior profiles_generation() values, and insert newly built moxcms TransformF32Executor entries.

## Verification
- Run: `cargo test -p vectorcraft-color`
