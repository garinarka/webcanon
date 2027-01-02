# PHP Language Ecosystem

- Status: Proposed
- Maturity: `in-progress` (initial language guidance documented; detailed feature coverage, compatibility testing, and ecosystem modules pending)
- Scope: PHP language semantics and runtime behavior for web engineering
- Last reviewed: 2027-01-02
- Current baseline: PHP 8.6
- Compatibility scope: PHP 8.3–8.6, subject to each project's declared target and runtime support

## 1. Purpose and authority

This module provides version-aware guidance for PHP as a programming language and runtime. The official [PHP Manual](../../sources/registry.md#src-php-manual) is the primary explanatory and behavioral reference used here. PHP's release and support pages establish version lifecycle and release status.

The PHP Manual is authoritative project documentation, but this module does not describe it as a separately ratified formal language specification. Where behavior is version-sensitive, verify it against the relevant manual changelog, migration guide, release notes, and (where useful) accepted PHP RFC. Do not infer that a proposed or discussed RFC is implemented.

## 2. Module map

| Module | Responsibility |
|---|---|
| [Runtime and versioning](./runtime-and-versioning.md) | Supported branches, runtime/SAPI distinctions, version detection, compatibility |
| [Version compatibility](./version-compatibility.md) | Selected PHP 8.3–8.6 feature milestones, syntax/API boundaries, and upgrade review |
| [Language semantics](./language-semantics.md) | Syntax, expressions, control flow, values, namespaces, inclusion |
| [Type system](./type-system.md) | Dynamic typing, coercion, declarations, strict typing, composite types |
| [Functions and object model](./functions-and-object-model.md) | Functions, closures, classes, interfaces, traits, enums, attributes, generators, fibers |
| [Errors and exceptions](./errors-and-exceptions.md) | Throwable hierarchy, diagnostics, exception handling, error conversion |
| [Verification](./verification.md) | Version-matched checks, tests, static analysis, evidence limitations |

## 3. Core operating principles

1. **Resolve the actual runtime first.** Do not assume the PHP version from a tutorial, hosting plan, editor setting, or dependency constraint.
2. **Separate current baseline from compatibility target.** PHP 8.6 is the current baseline at this review date; projects may intentionally target an earlier supported branch.
3. **Treat version differences as engineering constraints.** Check feature availability, deprecations, backward-incompatible changes, and extension behavior against the target version.
4. **Understand coercion explicitly.** PHP is dynamically typed; type declarations and `strict_types` have specific rules and do not turn the language into a globally statically typed language.
5. **Use language constructs intentionally.** Select exceptions, errors, generators, fibers, and object-oriented features according to their semantics, not because a pattern is fashionable.
6. **Verify claims on the target runtime.** A successful syntax check or unit test on one PHP version does not establish compatibility with another version or SAPI.
7. **Keep ecosystem layers separate.** Composer, PHPUnit, PHPStan, Psalm, Laravel, Symfony, extensions, and deployment platforms have their own versioning and documentation. They are not language features.

## 4. Applicability and inheritance

PHP guidance applies only when PHP is part of the project's runtime or tooling. A JavaScript-only frontend does not inherit PHP runtime guidance merely because it belongs to a web application.

Framework and library modules inherit relevant PHP knowledge and may narrow it by supported PHP version. They must not silently redefine PHP language behavior. If framework documentation appears to conflict with the PHP Manual, first determine whether the difference is framework behavior, extension behavior, runtime configuration, or a genuine language-version difference.

Global Core guidance remains applicable where relevant, including semantic web platform behavior, accessibility, performance, and secure design.

## 5. Version policy

As of 2027-01-02, PHP 8.3, 8.4, 8.5, and 8.6 are listed as supported branches. PHP 8.3 and 8.4 are in security-only support; PHP 8.5 and 8.6 are in active support. Use the [official support schedule](../../sources/registry.md#src-php-supported-versions) for lifecycle dates and recheck it before making current support claims.

The latest point releases observed at review time are PHP 8.3.38, 8.4.29, 8.5.14, and 8.6.1. These values are a dated snapshot, not permanent constants. Consult [official releases](../../sources/registry.md#src-php-releases) before selecting a patch version.

Do not treat a branch as safe merely because it remains listed as supported. Apply security updates promptly and assess the project's exposure, extensions, and hosting environment.

## 6. Guidance and evidence format

Substantive PHP guidance should identify:

- the PHP version or version range;
- whether a statement concerns language semantics, core runtime, SAPI, extension, or external tooling;
- the official source ID and relevant manual section or migration note;
- behavior that differs across versions;
- a practical verification method and its limitations.

Do not turn a version-specific feature into a universal recommendation. Do not claim compatibility unless it has been checked against the declared target versions.

## 7. Out of scope

This module does not define Laravel or Symfony conventions, Composer dependency policy, package architecture, database access patterns, HTTP framework behavior, web-server hardening, or a complete PHP security checklist. Those belong in framework, library, database, infrastructure, and secure-engineering modules.

## 8. Related documents

- [Programming Language Ecosystems](../README.md)
- [Global Core Knowledge](../../core/README.md)
- [Knowledge inheritance and composition](../../docs/architecture/knowledge-inheritance.md)
- [Source registry](../../sources/registry.md)
- [Source verification policy](../../governance/source-verification-policy.md)
- [Verification evidence policy](../../quality-assurance/verification-evidence-policy.md)
