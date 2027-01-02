# PHP Language Semantics

- Status: Proposed
- Maturity: `in-progress` (initial semantics guidance; edge-case coverage pending)
- Scope: PHP syntax, expressions, control flow, names, and source-file behavior
- Last reviewed: 2027-01-02

## 1. Source files and PHP mode

PHP source files commonly begin with the `<?php` opening tag. In files containing only PHP, omit the closing `?>` tag to avoid accidental trailing whitespace or output. When PHP is embedded in a template, transitions between PHP and non-PHP text affect output and must be intentional.

Use the short echo tag `<?= ... ?>` (always available independently of `short_open_tag` since PHP 5.4) only where template conventions make the behavior clear; avoid the short open tag `<?` because it depends on `short_open_tag` and reduces portability. Do not confuse PHP's source syntax with HTML escaping: emitting a string is not automatically safe HTML output. Output encoding belongs to the output context and application security design.

## 2. Expressions, values, and control flow

PHP is dynamically typed. Variables do not have a fixed declared type, and operators may perform context-dependent type conversion. The result of an expression depends on the operator, operand types, and PHP version. Avoid relying on implicit conversion when the intended domain meaning is not unambiguous.

Use explicit comparisons and validate input before using it in domain decisions. In particular, distinguish strict identity comparison (`===` / `!==`) from loose comparison (`==` / `!=`), and understand the truthiness rules before using values in conditional expressions.

Prefer control flow that makes exceptional and boundary cases visible. `match` is an expression using strict (`===`) comparison with no fall-through that throws `UnhandledMatchError` if no arm matches, whereas `switch` is a statement using loose (`==`) comparison with fall-through; do not substitute one for the other without checking those semantics. Loops and iteration constructs should make termination and mutation behavior clear.

## 3. Arrays and iteration

PHP arrays are ordered maps, not a dedicated list-only data structure. They can use integer and string keys and may represent lists, maps, or mixed structures. Code should not assume that every array is a zero-based contiguous list.

When a function requires a list, validate or normalize the shape explicitly. Be deliberate about key preservation, reindexing, mutation during iteration, and whether an operation returns a new array or modifies an existing value.

Generators provide lazy iteration through `yield`; they can reduce eager materialization but introduce one-pass iteration and execution timing considerations. Do not assume a generator behaves like a reusable array.

## 4. Namespaces and inclusion

Namespaces organize classes, interfaces, traits, enums, functions, and constants. Name resolution rules differ for qualified, fully qualified, and imported names. Use explicit imports where they improve clarity and avoid ambiguous aliases.

`include`, `include_once`, `require`, and `require_once` have different failure and repeated-inclusion behavior. Use them intentionally; do not treat inclusion as a general dependency architecture. Autoloading is a separate mechanism commonly provided by Composer or project-specific code and belongs to the relevant ecosystem guidance.

## 5. Runtime and host behavior

PHP language behavior must be distinguished from runtime configuration, SAPI behavior, and extension-provided APIs. For example, environment variables, request globals, filesystem access, database drivers, and network functions are runtime or extension concerns rather than pure language syntax.

When a claim depends on one of these boundaries, identify the required extension, SAPI, configuration, or operating-system capability.

## 6. Version-sensitive behavior

The PHP Manual contains changelogs on many language-reference pages. Check those notes for the target version before relying on behavior introduced or changed in PHP 8.x. The PHP 8.6 migration guide is not a substitute for reviewing migration guides for intermediate versions when upgrading across multiple branches.

Never infer support for a feature solely from the latest manual page. Confirm its introduction version and test it on the declared minimum supported runtime.

## 7. References

- [SRC-PHP-MANUAL](../../sources/registry.md#src-php-manual)
- [SRC-PHP-SUPPORTED-VERSIONS](../../sources/registry.md#src-php-supported-versions)
- [SRC-PHP-86-MIGRATION](../../sources/registry.md#src-php-86-migration)
- [Type system](./type-system.md)
- [Runtime and versioning](./runtime-and-versioning.md)
