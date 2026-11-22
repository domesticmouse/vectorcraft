# crates/js/src/parser

## Overview
This directory chunk contains `xml.rs`, which extends `Parser<'_>` with E4X (ECMA-357 sections 11.1 and 12.1) parsing support. It implements `default xml namespace` statements, E4X qualified and attribute member/descendant/filter expressions, and a scanner-driven parser for XML and XMLList literals.

Architecturally, XML and XMLList literals are scanned directly over UTF-16 source units (`self.src`) using an explicit open-tag stack (`open`) and `Scan` accumulator rather than native recursion for tag nesting, bounding nesting against `self.max_depth`. Only embedded `{expression}` blocks re-seek the lexer and invoke `parse_expression`, after which the parser restores lexer state (`self.lex.seek`, `self.prev_end`, `self.tok`) and updates `self.tokens` so normal JS lexing resumes cleanly.

## Interface
- [xml.rs:Parser::at_default_xml_namespace]: pub(super) predicate checking `self.e4x` and whether the peeked token identifier is `"xml"`
- [xml.rs:Parser::parse_default_xml_namespace]: pub(super) method parsing `default xml namespace = expression;` into `Stmt::DefaultXmlNamespace`
- [xml.rs:Parser::at_e4x_member]: pub(super) predicate checking whether the current token after `.` starts an E4X member (`@`, `*`, `(`, or an identifier name followed by `::`)
- [xml.rs:Parser::parse_xml_member]: pub(super) method parsing E4X member filter `object.(predicate)` (`Expr::XmlFilter`) or E4X member name (`Expr::Index`)
- [xml.rs:Parser::parse_xml_descendants]: pub(super) method parsing `object..name` into `Expr::XmlDescendants`
- [xml.rs:Parser::parse_xml_scope_name]: pub(super) method parsing standalone `@name`, `*`, or `@*` into `Expr::XmlScopeName`
- [xml.rs:Parser::parse_xml_qualified_primary]: pub(super) method parsing `qualifier::name` primary expressions into `Expr::XmlScopeName` wrapping `Expr::XmlName`
- [xml.rs:Parser::parse_xml_literal]: pub(super) method parsing XML (`<...>`) and XMLList (`<>...</>`) literals into `Expr::XmlLiteral`

## Invariants
- [xml.rs:Parser::xml_open_tag]: Enforces tag nesting depth budget `open.len() < self.max_depth` via an explicit `open` stack in `[xml.rs:Parser::parse_xml_literal]`, returning `TOO_DEEP` without native recursion for tag nesting
- [xml.rs:Parser::parse_xml_literal]: Rejects top-level non-tag text or `{...}` when `!list && open.is_empty()`, rejects unmatched closing tags (except `</>` for `list`), errors on EOF before completion, and requires static closing tag names to match `open.last()` in `[xml.rs:Parser::xml_close_tag]`
- [xml.rs:Parser::xml_open_tag]: Requires whitespace before attributes or `{...}` attribute expressions (`at == before` returns a `SyntaxError`)
- [xml.rs:Parser::xml_attribute_value]: Requires `=` after attribute names, rejects `<` in quoted attribute values, wraps `{expr}` attribute values in double quotes (`DQUOTE`), and validates `&` references via `[xml.rs:Parser::xml_reference]` (`scan_reference`)
- [xml.rs:Parser::xml_comment]: Rejects `--` inside XML comments unless immediately followed by `>`
- [xml.rs:Parser::xml_instruction]: Requires a valid `is_name_start` after `<?` and termination with `?>`
- [xml.rs:Parser::parse_xml_literal]: Re-synchronizes `self.lex` (`seek`), `self.prev_end`, `self.tok`, and any recorded `self.tokens` slot (`TokenKind::XmlLiteral`) after embedded `{expression}` blocks in `[xml.rs:Parser::xml_embedded]` and at literal end, returning `Result` errors without panicking

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-js`
