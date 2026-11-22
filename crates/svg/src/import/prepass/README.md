# crates/svg/src/import/prepass

## Overview
The `crates/svg/src/import/prepass` directory implements an SVG import prepass in `id_styles.rs` that resolves `<style>` CSS rules onto matching elements before downstream parsing. Using `roxmltree` for XML traversal and `simplecss` for stylesheet and declaration parsing, it preserves CSS rules (including attribute selectors and transforms) as inline `style` edits on matched elements and strips the processed `<style>` text nodes.

To keep import preprocessing bounded and safe on hostile or oversized inputs, the pass enforces both a selector-matching work cap (`element_count * sheet.rules.len() <= 1_000_000`, falling back cleanly with a warning) and a cumulative expanded-style byte limit derived from `crate::MAX_SVGZ` (returning `SvgError::TooBig` on overflow). Declaration formatting normalizes CSS `transform` values into SVG syntax, retains `!important` flags, and XML-escapes output while merging matched rules ahead of existing inline and previously queued styles.

## Interface
- [id_styles.rs:preserve_matches] pub(super) fn preserve_matches(svg: &str, xml: &roxmltree::Document, edits: &mut Edits, warnings: &mut Vec<String>) -> Result<(), SvgError> — entry point for inlining matching CSS stylesheet rules onto SVG elements and clearing `<style>` element children.

## Invariants
- [id_styles.rs:preserve_matches] initializes the style-expansion byte budget from `usize::try_from(crate::MAX_SVGZ).unwrap_or(usize::MAX)` and [id_styles.rs:append] enforces it with `remaining.checked_sub(text.len())`, returning `Err(SvgError::TooBig)` if expanded declarations exceed the limit.
- [id_styles.rs:preserve_with_limit] bounds selector-matching work via `element_count.checked_mul(sheet.rules.len())`: if it overflows or exceeds `1_000_000`, it pushes a warning to `warnings` and returns `Ok(())` without modifying `edits`.
- [id_styles.rs:preserve_with_limit] filters `<style>` elements to those with no `type` attribute or `type="text/css"`, and only queues removal of `<style>` children into `edits.list` after all element style expansions succeed.
- [id_styles.rs:preserve_with_limit] skips elements with no matched stylesheet rules and, when rules match, appends declarations in order: matched `<style>` declarations, inline `style` attribute declarations, and any prior entry removed from `edits.styles` for `node.id()`.
- [id_styles.rs:append] normalizes `transform` CSS properties via `css_transform::to_svg` (falling back to the raw value), preserves `!important`, and XML-escapes every declaration via `crate::xml_escape`.
- [id_styles.rs:Element] implements `simplecss::Element` over `XNode`, matching only `simplecss::PseudoClass::FirstChild` (when `prev_sibling_element().is_none()`) in `pseudo_class_matches`.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-svg`
