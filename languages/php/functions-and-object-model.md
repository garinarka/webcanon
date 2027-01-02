# PHP Functions and Object Model

- Status: Proposed
- Maturity: `in-progress` (initial object and callable guidance; deeper patterns pending)
- Scope: Functions, callables, classes, interfaces, traits, enums, and related language features
- Last reviewed: 2027-01-02

## 1. Functions and callables

Functions define reusable behavior with explicit inputs and outputs. Prefer parameter and return declarations when they accurately express the contract. Use parameter names and defaults that make call sites understandable; do not use defaults to conceal invalid or missing domain data.

Closures are objects that can capture variables from their surrounding scope. Be explicit about by-value and by-reference captures because reference capture allows mutation to escape the closure boundary. Arrow functions (`fn(...) => ...`) are single-expression closures that automatically capture variables used in the expression by value.

First-class callables and callable values are useful for composition and callbacks, but a callable's existence does not establish that it is safe, authorized, or appropriate to invoke.

## 2. Classes, interfaces, and inheritance

Use classes when object identity, encapsulated state, or behavior is useful. Use interfaces to express substitutable contracts. Prefer composition when it models the dependency more clearly than inheritance.

Constructor property promotion, visibility, readonly properties, abstract classes, and late static binding have specific runtime semantics and version constraints. Check the target version before using newer syntax.

A `readonly` declaration constrains property reassignment; it does not automatically make every referenced object deeply immutable. Do not equate readonly with deep immutability. Check version-specific `readonly` semantics as well: PHP 8.4 changed `readonly` properties from implicitly `private(set)` to implicitly `protected(set)`, and PHP 8.6 allows default values on `readonly` properties (the default counts as initialization, so the property cannot be reassigned in the constructor).

## 3. Traits

Traits provide horizontal code reuse across classes. They are not a substitute for a coherent object model or a full multiple-inheritance system. Trait composition can introduce method conflicts and hidden coupling; resolve conflicts explicitly and keep trait responsibilities narrow.

## 4. Enumerations

Enums define a closed set of named values. PHP supports pure enums and backed enums; backed enums support only `int` or `string` backing types (not `float` or `bool`) with unique backing values per case. Use enums when the domain is genuinely a finite set, and validate external scalar input before resolving it to an enum case—distinguishing `from()` (throws `ValueError` on invalid input) from `tryFrom()` (returns `null`).

## 5. Attributes and reflection

Attributes provide structured metadata attached to declarations and can be inspected through Reflection. Attribute syntax does not itself execute arbitrary behavior merely by being present; behavior occurs when application or framework code reads and interprets the metadata.

Treat reflection-driven behavior as a runtime contract. Validate attribute arguments and document the code responsible for interpreting them.

## 6. Generators and fibers

Generators provide lazy iteration and can suspend and resume execution around `yield`. They are useful when producing sequences incrementally, but they are not equivalent to arrays and may not be rewindable or repeatable.

Fibers provide cooperative suspension and resumption of execution. They are not operating-system threads and do not make blocking operations non-blocking by themselves. Their scheduling and I/O integration depend on the surrounding runtime or library.

## 7. Version-aware features

Language features evolve across PHP minor versions. Before using a feature, check its introduction version, changes, deprecations, and migration notes in the official manual. Examples include enums, attributes, readonly properties, first-class callables, fibers, and later type-system enhancements.

PHP 8.6-specific additions should be used only when the project's minimum runtime supports them. Do not let examples silently assume PHP 8.6 when a framework module claims PHP 8.3 compatibility.

## 8. Verification

Test public contracts, inheritance and interface compatibility, trait conflict behavior, enum conversion failures, closure capture semantics, generator exhaustion, and fiber integration where used. Use the actual supported runtime matrix rather than relying only on a developer's local interpreter.

## 9. References

- [SRC-PHP-MANUAL](../../sources/registry.md#src-php-manual)
- [SRC-PHP-86-MIGRATION](../../sources/registry.md#src-php-86-migration)
- [Type system](./type-system.md)
- [Runtime and versioning](./runtime-and-versioning.md)
- [Version compatibility](./version-compatibility.md)
- [Verification](./verification.md)
