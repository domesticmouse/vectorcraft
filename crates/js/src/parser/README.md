# crates/js/src/parser

## Overview
`crates/js/src/parser` extends `Parser<'_>` with modular parsing support for ECMAScript 2015+ modules (`module.rs`), destructuring/arrow/object-literal/`for-of` patterns (`pattern.rs`), and E4X (ECMA-357 §§11.1 and 12.1) statements, expressions, and XML/XMLList literals (`xml.rs`).

Architecturally, `module.rs` parses strict-mode ES modules (`import`/`export` declarations, default exports, and module request deduplication) and validates export bindings against top-level module scopes; `pattern.rs` handles cover-grammar disambiguation (`cover_inits`, `proto_twice`, `rest_commas`), destructuring binding/assignment targets, arrow parameters, computed/shorthand/method/accessor object properties, and `for (… of …)` loops; and `xml.rs` scans XML/XMLList literals directly over UTF-16 source units (`self.src`) using an explicit open-tag stack bounded by `self.max_depth`, re-syncing `self.lex` and `self.tokens` across embedded `{expression}` blocks.

## Interface
- [module.rs:Parser::parse_module] `pub(crate) fn parse_module(mut self) -> Result<(Program, ModuleInfo, Vec<Token>)>` — parses an ES module body in strict mode and resolves `ModuleInfo` (`requests`, `imports`, `exports`).
- [pattern.rs:Parser::at_of] `pub(super) fn at_of(&self) -> bool` — checks for the contextual `of` keyword when `self.es2015` is enabled.
- [pattern.rs:Parser::check_cover] `pub(super) fn check_cover(&self, mark: usize) -> Result<()>` — rejects unresolved cover-grammar shorthand initializers or duplicate `__proto__` keys from `mark`.
- [pattern.rs:Parser::parse_declaration_target] / [pattern.rs:Parser::parse_param_target] `pub(super) fn` — parses `var`/`let`/`const` or function parameter binding targets (identifier or destructuring pattern).
- [pattern.rs:Parser::parse_binding_pattern] / [pattern.rs:Parser::binding_target_expr] `pub(super) fn` — parses array/object binding patterns and pattern elements/properties.
- [pattern.rs:Parser::parse_property_es2015] `pub(super) fn parse_property_es2015(&mut self) -> Result<Property>` — parses shorthand, computed, method, generator, async, getter/setter, and cover-initializer object literal properties.
- [pattern.rs:Parser::loop_target] / [pattern.rs:Parser::check_assignment_pattern] / [pattern.rs:Parser::arrow_param] `pub(super) fn` — validates `for-in`/`for-of` targets, destructuring assignment targets, and arrow parameter conversions.
- [pattern.rs:Parser::parse_for_of_var] / [pattern.rs:Parser::parse_for_of] `pub(super) fn` — parses `for (var ... of ...)` and `for (<target> of ...)` statements.
- [xml.rs:Parser::at_default_xml_namespace] `pub(super) fn at_default_xml_namespace(&self) -> bool` — predicate checking `self.e4x` and whether the peeked token identifier is `"xml"`.
- [xml.rs:Parser::parse_default_xml_namespace] `pub(super) fn parse_default_xml_namespace(&mut self, start: Span) -> Result<StmtId>` — parses `default xml namespace = expression;` into `Stmt::DefaultXmlNamespace`.
- [xml.rs:Parser::at_e4x_member] `pub(super) fn at_e4x_member(&self) -> bool` — predicate checking whether the token after `.` starts an E4X member (`@`, `*`, `(`, or an identifier followed by `::`).
- [xml.rs:Parser::parse_xml_member] `pub(super) fn parse_xml_member(&mut self, object: ExprId) -> Result<ExprId>` — parses E4X member filter `object.(predicate)` (`Expr::XmlFilter`) or E4X member name (`Expr::Index`).
- [xml.rs:Parser::parse_xml_descendants] `pub(super) fn parse_xml_descendants(&mut self, object: ExprId) -> Result<ExprId>` — parses `object..name` into `Expr::XmlDescendants`.
- [xml.rs:Parser::parse_xml_scope_name] `pub(super) fn parse_xml_scope_name(&mut self) -> Result<ExprId>` — parses standalone `@name`, `*`, or `@*` into `Expr::XmlScopeName`.
- [xml.rs:Parser::parse_xml_qualified_primary] `pub(super) fn parse_xml_qualified_primary(&mut self, qualifier: ExprId) -> Result<ExprId>` — parses `qualifier::name` primary expressions into `Expr::XmlScopeName` wrapping `Expr::XmlName`.
- [xml.rs:Parser::parse_xml_literal] `pub(super) fn parse_xml_literal(&mut self) -> Result<ExprId>` — parses XML (`<...>`) and XMLList (`<>...</>`) literals into `Expr::XmlLiteral`.

## Invariants
- [module.rs:parse_module] / [module.rs:at_contextual] / [module.rs:module_specifier] Forces `self.module = true` and `strict = true`, requires `!escaped` on contextual `as`/`from`, rejects legacy octal escapes in module specifiers, and deduplicates UTF-16 `ModuleRequest`s in `info.requests`.
- [module.rs:import_declaration] / [module.rs:export_declaration] / [module.rs:export_default] / [module.rs:finish_exports] Rejects dynamic `import()` and `export default class`, declares imported local names as lexical bindings (`declare_lexical`), requires non-`from` export identifiers not to be `strict_reserved`, binds anonymous default exports to `DEFAULT_BINDING`, verifies every `ClauseExport` local exists in the module's top-level lexical or `var` scope, maps imported re-exports to `ExportEntry::Indirect` (keeping namespace imports as `ExportEntry::Local`), and rejects duplicate `export_name`s.
- [pattern.rs:at_of] / [pattern.rs:check_cover] / [pattern.rs:parse_binding_pattern] / [pattern.rs:binding_array] / [pattern.rs:pattern_targets] Recognizes `of` only when `self.es2015 && !self.tok.escaped`, fails `check_cover` on unresolved cover initializers or duplicate `__proto__`, bounds nested patterns by `max_depth` (`enter()`/`leave()`), requires rest (`...`) elements to be last without trailing commas (`rest_commas`), and rejects method/accessor properties in destructuring patterns.
- [pattern.rs:parse_property_es2015] / [pattern.rs:check_simple_target] / [pattern.rs:take_covers] / [pattern.rs:parse_for_of_var] Requires no preceding newline for `async` methods and unescaped `get`/`set` before a key/`[` for accessors, rejects strict `eval`/`arguments` and non-lvalue assignment targets, assumes `self.cover_inits` is sorted ascending, and rejects initializers or `catch`-colliding names on `for-of` `var` declarations.
- [xml.rs:xml_open_tag] / [xml.rs:parse_xml_literal] / [xml.rs:xml_close_tag] Enforces tag nesting depth `open.len() < self.max_depth` (`TOO_DEEP`) via an explicit `open` stack without native recursion, rejects top-level non-tag text or `{...}` when `!list && open.is_empty()`, errors on EOF before completion, requires static closing tag names to match `open.last()` (allowing `</>` only for `list`), and requires whitespace before attributes or `{...}` expressions.
- [xml.rs:xml_attribute_value] / [xml.rs:xml_comment] / [xml.rs:xml_instruction] / [xml.rs:parse_xml_name] Requires `=` after attribute names, rejects `<` in quoted attribute values, wraps `{expr}` attribute values in `DQUOTE`, validates `&` references via `xml_reference`, rejects `--` in comments unless followed by `>`, requires `is_name_start` and `?>` on processing instructions, and requires `*` or `Ident` before `::`.
- [xml.rs:parse_xml_literal] Re-synchronizes `self.lex` (`seek`), `self.prev_end`, `self.tok`, and any recorded `self.tokens` slot (`TokenKind::XmlLiteral`) after embedded `{expression}` blocks (`[xml.rs:xml_embedded]`) and at literal end.

## Side Effects
- [module.rs:parse_module] / [module.rs:import_declaration] / [module.rs:export_declaration] / [module.rs:finish_exports] Mutate `self.ast`, `self.tokens`, `self.scopes`, `self.depth`, and `ModuleInfo`; under `#[cfg(test)]`, `parse_module`, `RequestUnits::eq`, `ImportLocal::eq`, and `finish_exports` read/reset thread-local `REQUEST_SEARCH_STEPS` and `EXPORT_SEARCH_STEPS`.
- [pattern.rs:parse_property_es2015] / [pattern.rs:cover_property_value] / [pattern.rs:take_covers] / [pattern.rs:parse_binding_pattern] Mutate `self.ast`, `self.tokens`, `self.depth`, `self.awaits`, `self.cover_ok`, and `self.cover_inits`.
- [xml.rs:parse_xml_literal] / [xml.rs:xml_embedded] / [xml.rs:parse_default_xml_namespace] Mutate `self.ast`, `self.tokens`, `self.lex` position, `self.prev_end`, and `self.tok`.

## Verification
- Run: `cargo test -p vectorcraft-js`
