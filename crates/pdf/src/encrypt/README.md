# crates/pdf/src/encrypt

## Overview
This directory chunk contains [lexer.rs](file:///Users/brett/Documents/GitHub/vectorcraft/crates/pdf/src/encrypt/lexer.rs), a lightweight, span-preserving PDF syntax lexer and object parser tailored for PDF encryption handling. It tokenizes raw PDF byte slices from a given byte offset while skipping PDF whitespace and `%` line comments, decoding hex and literal strings, and resolving indirect object headers (`n g obj`) and object references (`n g R`).

Rather than building a full PDF DOM, [lexer.rs:Obj](file:///Users/brett/Documents/GitHub/vectorcraft/crates/pdf/src/encrypt/lexer.rs) retains byte spans (`start`, `end`) specifically on dictionaries, strings, and integers, and collapses reals, booleans, and `null` into `Obj::Other`. Helper methods on `Obj` expose dictionary lookups for names, integers, and strings (including extracting the first string of an array such as a file ID and collecting all string objects in file order) for consumption by the parent encryption module and crate.

## Interface
- [lexer.rs:is_white] Crate-visible predicate matching PDF whitespace bytes (`0`, `9`, `10`, `12`, `13`, `32`).
- [lexer.rs:Tok] Crate-visible token enum (`DictOpen`, `DictClose`, `ArrayOpen`, `ArrayClose`, `Name(&'a [u8])`, `Str(Vec<u8>)`, `Word(&'a [u8])`).
- [lexer.rs:Spanned] Crate-visible type alias `(Tok<'a>, usize, usize)` pairing a token with its byte span.
- [lexer.rs:Obj] Crate-visible parsed PDF object enum (`Dict`, `Array`, `Str`, `Name`, `Int`, `Ref(u32, u16)`, `Other`) retaining byte spans on `Dict`, `Str`, and `Int`.
- [lexer.rs:Obj::get] Crate-visible method looking up a key in `Obj::Dict` by byte slice.
- [lexer.rs:Obj::name] Crate-visible method extracting a `Name` value for a dictionary key.
- [lexer.rs:Obj::int] Crate-visible method extracting an `Int` value for a dictionary key.
- [lexer.rs:Obj::string] Parent-module-visible (`pub(super)`) method extracting `Str` bytes for a dictionary key.
- [lexer.rs:Obj::first_string] Parent-module-visible (`pub(super)`) method returning the first `Str` element from an `Array` entry at a dictionary key.
- [lexer.rs:Obj::strings] Parent-module-visible (`pub(super)`) method appending all `Obj::Str` nodes in traversal order into `out`.
- [lexer.rs:int] Crate-visible helper parsing an ASCII byte slice into `Option<i64>`.
- [lexer.rs:Lexer] Crate-visible `Clone`able byte-slice PDF lexer holding `buf: &'a [u8]` and `pos: usize`.
- [lexer.rs:Lexer::at] Crate-visible constructor initializing a `Lexer` at a byte offset in `buf`.
- [lexer.rs:Lexer::next] Crate-visible method skipping whitespace/comments and returning the next `Option<Spanned<'a>>`.
- [lexer.rs:Lexer::object] Crate-visible recursive parser returning `Option<Obj<'a>>` up to `MAX_DEPTH`.
- [lexer.rs:Lexer::header] Crate-visible parser for an indirect object header (`num generation obj`), returning `Option<(u32, u16)>`.

## Invariants
- [lexer.rs:MAX_DEPTH] Recursive parsing in `[lexer.rs:Lexer::object]` enforces `depth <= 64`, returning `None` when `depth > MAX_DEPTH` to bound nesting of dictionaries and arrays.
- [lexer.rs:Lexer::next] Tokenization and decoding methods (`[lexer.rs:Lexer::next]`, `[lexer.rs:Lexer::hex]`, `[lexer.rs:Lexer::literal]`, `[lexer.rs:Lexer::object]`, `[lexer.rs:Lexer::header]`, `[lexer.rs:int]`) use checked indexing (`slice::get`) and `try_from`, returning `None` on EOF, invalid digits, unexpected delimiters, or integer overflow without panicking.
- [lexer.rs:Lexer::object] Indirect references (`n g R`) are only collapsed into `Obj::Ref(u32, u16)` when `n` fits in `u32` and `g` fits in `u16`; otherwise the lookahead is discarded and `Obj::Int` is returned. Dictionary parsing requires each entry key to be `Tok::Name` and records `start` at `<<` and `end` immediately after `>>`.
- [lexer.rs:Lexer::header] Indirect object headers require three tokens matching integer `u32`, integer `u16`, and keyword `b"obj"`.
- [lexer.rs:Lexer::hex] Hex string decoding ignores PDF whitespace, rejects non-hex characters, and right-pads a trailing odd nibble (`h << 4`) before `>`.
- [lexer.rs:Lexer::literal] Literal string decoding balances nested parentheses (`depth`), normalizes `\r` and `\r\n` to `\n`, elides backslash line continuations (`\` before `\r`, `\r\n`, or `\n`), and masks 1–3 digit octal escapes with `& 0xFF`.
- [lexer.rs:Obj::strings] Collects `Obj::Str` references from nested `Obj::Dict` entries and `Obj::Array` items in traversal order.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-pdf`
