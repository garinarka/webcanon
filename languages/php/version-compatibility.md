# PHP Version Compatibility Notes

- Status: Proposed
- Maturity: `in-progress` (selected PHP 8.x milestones documented; exhaustive feature inventory pending)
- Scope: Selected language and runtime changes relevant to PHP 8.3–8.6 compatibility
- Last reviewed: 2027-01-02

## 1. How to use this matrix

This is a selective compatibility aid, not a complete changelog or guarantee that every feature is available in every build. PHP minor versions introduce syntax, runtime, and extension changes. Check the exact feature's manual page and the migration guide for the target transition before adopting it.

PHP 8.6 is the current WebCanon baseline as of 2027-01-02. Projects supporting PHP 8.3 or 8.4 must not use newer syntax or APIs unless guarded by a deliberate compatibility strategy and verified against the minimum runtime.

## 2. Selected language and runtime milestones

| Version | Selected additions or changes | Compatibility implication |
|---|---|---|
| PHP 8.3 | Typed class constants; dynamic class constant fetch; `#[\Override]`; `json_validate()` | These are unavailable on PHP 8.2 and earlier. Check exact syntax and applicable target versions. |
| PHP 8.4 | Property hooks; asymmetric property visibility; lazy objects; additional array functions | Property declarations and object behavior may rely on PHP 8.4-specific semantics. |
| PHP 8.5 | Always-enabled URI extension; pipe operator; `clone()` with `$withProperties` (`clone($obj, [...])`); `#[\NoDiscard]`; closures and first-class callables in constant expressions | PHP 8.5 syntax and built-in URI functionality cannot be assumed on PHP 8.4. |
| PHP 8.6 | Partial function application; `\Time\Duration`; `Io\Poll` polling API; `clamp()`; `SortDirection` enum; readonly property defaults (default counts as initialization, preventing constructor reassignment) | These additions require PHP 8.6; avoid them in modules that claim PHP 8.3–8.5 compatibility. |

The table is intentionally selective. The official migration guides ([8.3](../../sources/registry.md#src-php-83-migration), [8.4](../../sources/registry.md#src-php-84-migration), [8.5](../../sources/registry.md#src-php-85-migration), and [8.6](../../sources/registry.md#src-php-86-migration)) and release notes are the authority for complete feature lists, backward-incompatible changes, deprecations, and platform-specific notes.

## 3. Compatibility rules

- Do not infer syntax support from runtime API availability or vice versa; language syntax, core functions, and extensions can have separate version requirements.
- Do not infer extension availability from the PHP version alone. Build options and deployment packages can differ.
- Do not use feature detection as a substitute for a declared minimum version when the code must parse on older runtimes. Unsupported syntax can fail before a runtime conditional executes.
- Where optional functionality is genuinely required, check for the relevant extension or function and fail clearly if unavailable.
- Keep compatibility claims explicit: distinguish "runs on PHP 8.6" from "supports PHP 8.3 through 8.6".

## 4. Upgrade review

When changing the minimum PHP version:

1. Compare the old and new migration guides.
2. Search the codebase for deprecated or removed constructs and newly reserved identifiers.
3. Review dependency and extension constraints independently of language syntax.
4. Run syntax validation and tests on the lowest claimed version.
5. Run integration checks on the production SAPI and extension set.
6. Record intentional compatibility breaks and update the project's declared support range.

## 5. References

- [SRC-PHP-MANUAL](../../sources/registry.md#src-php-manual)
- [SRC-PHP-86-RELEASE-ANNOUNCEMENT](../../sources/registry.md#src-php-86-release-announcement)
- [SRC-PHP-83-MIGRATION](../../sources/registry.md#src-php-83-migration)
- [SRC-PHP-84-MIGRATION](../../sources/registry.md#src-php-84-migration)
- [SRC-PHP-85-MIGRATION](../../sources/registry.md#src-php-85-migration)
- [SRC-PHP-86-MIGRATION](../../sources/registry.md#src-php-86-migration)
- [SRC-PHP-SUPPORTED-VERSIONS](../../sources/registry.md#src-php-supported-versions)
- [Runtime and versioning](./runtime-and-versioning.md)
- [Verification](./verification.md)
