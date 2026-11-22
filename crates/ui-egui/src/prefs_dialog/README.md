# crates/ui-egui/src/prefs_dialog

## Overview
This directory contains `descriptions.rs`, which serves as the static English help-text catalog for the Preferences dialog in `vectorcraft-ui-egui`. It pairs each preference setting key with a single explanatory sentence shown beneath fields when a setting is hovered by the pointer or receives keyboard focus.

The module exposes a crate-internal constant slice (`DESCRIPTIONS`) organized across the Preferences dialog categories (including General, Type, Selection & Anchor Display, Units, Guides & Grid, Smart Guides, Slices, Hyphenation, Plug-ins & Scratch Disks, User Interface, Performance, File Handling, Clipboard Handling, Appearance of Black, and Devices) alongside a crate-internal lookup helper (`description`) that resolves a preference key to its static string slice via linear search.

## Interface
- [descriptions.rs:DESCRIPTIONS] pub(crate) const DESCRIPTIONS: &[(&str, &str)] — static slice of (preference key, English description sentence) pairs ordered by Preferences dialog sections.
- [descriptions.rs:description] pub(crate) fn description(key: &str) -> Option<&'static str> — returns the English description sentence for the matching preference key, or None if not present.

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-ui-egui`
