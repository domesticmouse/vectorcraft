# crates/engine/src/cmd/colormgmt

## Overview
`crates/engine/src/cmd/colormgmt` implements persistence and discovery for custom color-proofing setups (`.vcproof` files) used by VectorCraft's Proof Setup commands (`view.proofSetup.save`, `view.proofSetup.read`, `view.proofSetup.load`, and `view.proofSetup.list`). It defines a versioned JSON schema carrying the simulated target device, rendering intent, and paper/ink/numbers simulation flags, alongside validation helpers that constrain setup file sizes, file naming, and loaded ICC profile availability.

Architecturally, `proof_file.rs` bridges `Session` state and `vectorcraft_render::proof` with the host filesystem through `super::super::fileio` and `crate::file_access`. It supports both arbitrary user-specified file paths (for Save…/Load… dialogs) and named setups stored inside the preferences-adjacent `Proof Setups` directory, while exposing a session-free `listed` function for background menu population on desktop targets and disabling folder-backed setups on `wasm32`.

## Interface
- [proof_file.rs:EXT] pub const EXT: &str = "vcproof" — File extension for VectorCraft custom proof setup files.
- [proof_file.rs:FORMAT] pub const FORMAT: &str = "vectorcraft-proof-setup" — Format identifier string stored in proof setup JSON files.
- [proof_file.rs:MAX_FILE] pub const MAX_FILE: usize = 64 << 10 — Maximum allowed proof setup file size in bytes (65,536).
- [proof_file.rs:MAX_LISTED] pub const MAX_LISTED: usize = 100 — Maximum number of proof setups returned by listing.
- [proof_file.rs:Session::attach_proof_setups] pub fn attach_proof_setups(&mut self, dir: std::path::PathBuf) — Configures the Proof Setups directory on Session.
- [proof_file.rs:Session::proof_setup_dir] pub fn proof_setup_dir(&self) -> Option<&std::path::Path> — Returns the Proof Setups folder path, or None on wasm32.
- [proof_file.rs:Session::proof_setup_saves] pub fn proof_setup_saves(&self) -> u64 — Returns the count of proof setup files saved in the current session.
- [proof_file.rs:parse] pub fn parse(bytes: &[u8]) -> std::result::Result<ProofSetup, String> — Parses JSON bytes into a ProofSetup.
- [proof_file.rs:encode] pub fn encode(setup: &ProofSetup) -> Vec<u8> — Serializes a ProofSetup into pretty-printed JSON bytes with a trailing newline.
- [proof_file.rs:save] pub(super) fn save(s: &mut Session, p: &Value) -> Result<Value> — Engine command handler for `view.proofSetup.save`.
- [proof_file.rs:draft_bytes] pub fn draft_bytes(p: &Value) -> Result<Vec<u8>> — Serializes the Customize dialog's draft proof setup options without committing them to view state or writing to disk.
- [proof_file.rs:draft_fields] pub fn draft_fields(bytes: &[u8], name: &str) -> Result<Value> — Parses and validates a picked proof setup file's bytes into UI fields without applying them to view state.
- [proof_file.rs:read] pub(super) fn read(s: &mut Session, p: &Value) -> Result<Value> — Engine command handler for `view.proofSetup.read` (reads without applying).
- [proof_file.rs:load] pub(super) fn load(s: &mut Session, p: &Value) -> Result<Value> — Engine command handler for `view.proofSetup.load` (reads and applies to view state).
- [proof_file.rs:list] pub(super) fn list(s: &mut Session, _: &Value) -> Result<Value> — Engine command handler for `view.proofSetup.list`.
- [proof_file.rs:listed] pub fn listed(dir: &std::path::Path) -> Result<Option<Value>> — Lists saved `.vcproof` files in `dir` (returns Ok(None) on wasm32 or when read access is denied).

## Invariants
- [proof_file.rs:parse] Input JSON must contain `format` equal to `FORMAT` ("vectorcraft-proof-setup") and `version` equal to `VERSION` (1); missing/newer versions, missing or unparseable `target` (`ProofTarget::parse`) or `intent` (`Intent::parse`), or non-boolean non-null boolean flags (`simulatePaper`, `preserveNumbers`, `simulateBlack`) return `Err`.
- [proof_file.rs:read_setup] Proof setup files larger than `MAX_FILE` (65,536 bytes) are rejected by reading at most `MAX_FILE + 1` bytes via `fileio::read_file_head`; `[proof_file.rs:save]` likewise rejects encoded payloads exceeding `MAX_FILE` before writing.
- [proof_file.rs:file_path] Commands accept either `path` (non-empty when trimmed) or `name`, never both and never neither; `name` requires an attached `proof_setup_dir` and valid Unicode paths.
- [proof_file.rs:setup_name] Saved setup names must be non-empty after trimming, at most `MAX_NAME` (100) characters, must not start with `.`, and must not contain control characters or `/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, or `|`.
- [proof_file.rs:check_device] Proof targets are restricted to `ProofTarget::WorkingCmyk`, or `ProofTarget::Cmyk(name)` / `ProofTarget::Rgb(name)` whose corresponding profile kind is currently loaded in `cms::profile`.
- [proof_file.rs:load] Applying a loaded proof setup preserves existing `separations` plates from `proof::view().setup.separations` and sets `proof_colors` to `true`.
- [proof_file.rs:listed] On non-wasm32 targets, directory listing requires `crate::file_access::check_read` permission and valid Unicode `dir`, scans at most `MAX_SCANNED` (100,000) directory entries, includes only regular files (`is_file()`) named `<name>.vcproof` where `setup_name(name, ...)` equals `name` unchanged, sorts names lexicographically, and truncates results to at most `MAX_LISTED` (100) entries with `truncated` set when capped or on entry/name/file-type read failures.
- [proof_file.rs:Session::proof_setup_dir] On `target_arch = "wasm32"`, `proof_setup_dir` always returns `None` and `[proof_file.rs:listed]` always returns `Ok(None)`.

## Side Effects
- [proof_file.rs:save] Checks write permission via `crate::file_access::check_write`, creates missing parent directories with `std::fs::create_dir_all`, writes the `.vcproof` file via `fileio::write_file`, and increments `s.proof_setup_saves`.
- [proof_file.rs:read_setup] Reads up to `MAX_FILE + 1` bytes from disk via `fileio::read_file_head` (invoked by `read` and `load`).
- [proof_file.rs:load] Reads the global proof view via `proof::view()` and updates session/proof view state via `store_view(s, v.clone())`.
- [proof_file.rs:listed] On non-wasm32 targets, checks folder read permission via `crate::file_access::check_read` and reads directory entries and file types from the filesystem via `std::fs::read_dir`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
