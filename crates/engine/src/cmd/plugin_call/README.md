# crates/engine/src/cmd/plugin_call

## Overview
`crates/engine/src/cmd/plugin_call` holds the explicit per-command review lists used to gate which engine commands plug-ins are permitted to invoke. Rather than relying solely on pattern-based denial rules in `super::denied`, this directory records an explicit allow-or-deny classification for every remaining command in the engine.

The single file `reviewed.rs` defines two `pub(super)` constant string slices—`ALLOWED` and `DENIED`—that partition reviewed commands into those available to plug-ins (subject to manifest declaration) and those withheld because they alter preferences, tool options, drag state, app-wide font lists, system font enumeration, plug-in re-execution, or file paths on disk. Unreviewed commands default to refused and are caught by `every_command_is_reviewed`.

## Interface
- [reviewed.rs:ALLOWED] pub(super) const ALLOWED: &[&str] — sorted list of command IDs that a plug-in may call when listed in its manifest.
- [reviewed.rs:DENIED] pub(super) const DENIED: &[&str] — sorted list of command IDs that a plug-in is explicitly forbidden from calling even though no rule in super::denied refuses them.

## Invariants
- [reviewed.rs:ALLOWED] Listed command IDs are kept in lexicographical order and are only callable by a plug-in when its manifest lists them.
- [reviewed.rs:DENIED] Listed command IDs are kept in lexicographical order and are denied to plug-ins despite not matching any rule in super::denied.
- [reviewed.rs:ALLOWED] Commands not refused by super::denied must be placed in either ALLOWED or DENIED; any command in neither list is refused and causes the test every_command_is_reviewed to fail.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-engine`
