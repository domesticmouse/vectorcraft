# crates/text/build

## Overview
`crates/text/build` contains `web_fonts.rs`, a zero-dependency helper module shared via `#[path]` inclusion by `crates/text/build.rs`, `vectorcraft-text` tests, and `xtask/src/web_fonts.rs`. It parses `web-fonts.txt` entries (`when | family | style`), encodes RFC 4648 base64 for Subresource Integrity (`sha256-<base64>`) attributes, and constructs content-addressed site-relative URLs (`fonts/<sha16>/<file>`) for web-served `craft-fonts` faces.

## Interface
- `[web_fonts.rs:Listed]` `pub struct Listed<'a>` — Parsed `web-fonts.txt` line (`startup: bool`, `demand: bool`, `family: &'a str`, `style: &'a str`).
- `[web_fonts.rs:parse_list]` `pub fn parse_list(text: &str) -> Result<Vec<Listed<'_>>, String>` — Parses `web-fonts.txt` lines into `Listed` records.
- `[web_fonts.rs:base64]` `pub fn base64(data: &[u8]) -> String` — Standard RFC 4648 base64 encoder with `=` padding.
- `[web_fonts.rs:sri]` `pub fn sri(hex: &str) -> Option<String>` — Computes a `sha256-<base64>` Subresource Integrity string from a 64-character hex SHA-256 digest.
- `[web_fonts.rs:url]` `pub fn url(sha256: &str, file: &str) -> String` — Builds the site-relative, content-addressed font path `fonts/<first 16 hex chars>/<basename>`.

## Invariants
- `[web_fonts.rs:parse_list]` Skips blank lines and `#` comments, requires exact 3-field `" | "` separation, restricts `when` to `"startup"`, `"background"`, or `"demand"`, and rejects empty `family` or `style` values with 1-based line numbers.
- `[web_fonts.rs:sri]` Returns `None` unless `hex.len() == 64` and every 2-character chunk parses as valid hexadecimal.
- `[web_fonts.rs:url]` Strips directory prefixes using `rsplit(['/', '\\'])` so supplier paths with Windows backslashes cannot introduce subdirectories, and uses `sha256.get(..16).unwrap_or(sha256)`.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-text`
