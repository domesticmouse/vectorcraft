# crates/effects/src/svg_filter

## Overview
This module defines VectorCraft's built-in catalog of 14 default SVG 1.1 filters (`DEFAULT_FILTERS`) used to populate the Effect › SVG Filters and Apply SVG Filter lists across documents. Each default specifies an `id` matching its display name and sets `color-interpolation-filters="sRGB"` so filtered artwork preserves sRGB colors.

Rather than embedding all defaults into every document upfront, `listed` merges the static `DEFAULT_FILTERS` catalog with a document's currently held `SvgFilter` entries (`vectorcraft_doc::SvgFilter`). Document-held filters with the same name override the corresponding default slot (`default: false`), uncustomized defaults remain marked `default: true` until applied or edited, and custom document filters are appended after the default section.

## Interface
- [defaults.rs:DefaultFilter] pub struct DefaultFilter with pub name: &'static str and pub xml: &'static str
- [defaults.rs:DEFAULT_FILTERS] pub const DEFAULT_FILTERS: [DefaultFilter; 14]
- [defaults.rs:default_filter] pub fn default_filter(name: &str) -> Option<DefaultFilter>
- [defaults.rs:DefaultFilter::to_filter] pub fn to_filter(self) -> SvgFilter
- [defaults.rs:Listed] pub struct Listed with pub filter: SvgFilter and pub default: bool
- [defaults.rs:listed] pub fn listed(held: &[SvgFilter]) -> (Vec<Listed>, usize)

## Invariants
- [defaults.rs:DEFAULT_FILTERS] Defines 14 SVG 1.1 filter definitions in display order, each declaring color-interpolation-filters="sRGB" and a <filter id="..."> matching its name field.
- [defaults.rs:listed] Returns (out, defaults) where defaults equals DEFAULT_FILTERS.len() (14); the first defaults entries preserve DEFAULT_FILTERS order (substituting the first matching held filter with default: false, or using d.to_filter() with default: true), and the remaining entries preserve held's order for filters where default_filter(&f.name).is_none() with default: false.
- [defaults.rs:default_filter] Pure lookup returning None when no entry in DEFAULT_FILTERS matches name, with no indexing or panicking operations.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-effects`
