# PHP Type System

- Status: Proposed
- Maturity: `in-progress` (core type and declaration rules documented; exhaustive version matrix pending)
- Scope: PHP values, dynamic typing, type declarations, and coercion
- Last reviewed: 2027-01-02

## 1. Dynamic typing and runtime values

PHP is dynamically typed: a variable can hold values of different types during execution. The core types include `null`, `bool`, `int`, `float`, `string`, `array`, `object`, `callable`, and `resource`.

Dynamic typing does not mean that types are irrelevant. Operators, function calls, property access, comparisons, and internal functions impose type expectations. PHP may perform type juggling in some contexts; the result can depend on the operation and runtime version.

Avoid using implicit coercion as input validation. Validate external data at boundaries and convert it deliberately to the domain type expected by the application.

## 2. Type declarations

PHP supports declarations for function parameters and return values, class properties, and (since PHP 8.3) class constants. Supported declaration forms include built-in and class/interface types, nullable types, union types, intersection types, and disjunctive normal form (DNF) types, subject to version availability.

Important special types include:

- `mixed`: accepts any value and should be used only when that flexibility is intentional.
- `void`: indicates that a function does not return a value.
- `never`: indicates a function does not return normally, for example because it always throws or exits.
- `static`: a late-static-bound return type in supported contexts.
- `iterable`: accepts arrays and Traversable objects.
- `null`, `false`, and `true`: standalone types are version-sensitive and should be checked against the target runtime.

Type declarations are runtime-enforced contracts, not proof that untrusted data has been validated semantically. A string type does not establish that a value is a valid email address, safe HTML, or authorized identifier.

## 3. Strict typing and coercion

Scalar parameter coercion is the default behavior unless strict typing is enabled for the calling file. A file may opt into strict scalar type checking with:

```php
<?php
declare(strict_types=1);

function calculateTotal(int $quantity, float $unitPrice): float
{
    return $quantity * $unitPrice;
}
```

The placement and semantics of `strict_types` matter:

- The declaration must be in the appropriate position at the beginning of the file.
- Strict typing affects calls made from a file that enables it; it is not a global project-wide switch.
- It applies to scalar type declarations, with the documented `int`-to-`float` exception.
- Calls originating in a file without strict typing use that caller's coercive behavior, even if the callee was declared in a strict file.
- Calls from internal functions are not affected in the same way as ordinary userland calls.

Do not describe `strict_types=1` as making PHP statically typed. It changes scalar argument coercion rules; it does not remove dynamic values, runtime checks, or the need for input validation.

## 4. Typed properties and initialization

Typed properties must be initialized before they are read unless they have a valid default or are nullable and explicitly initialized to `null`. An uninitialized typed property is distinct from a property whose value is `null`.

Initialize object state through constructors or deliberate initialization methods. Avoid relying on partially initialized objects or suppressing errors caused by reading uninitialized properties.

## 5. Equality and numeric boundaries

Use strict comparisons by default when comparing values whose types should match. Loose comparisons can perform coercion and have version-sensitive edge cases.

Floating-point values are approximations and should not be used as exact representations of decimal money. Use an appropriate decimal or integer-minor-unit strategy for financial calculations, with explicit rounding rules and tests.

## 6. Version-sensitive feature notes

The following are selected milestones, not a complete compatibility table:

| Feature | Introduced |
|---|---:|
| Nullable types | PHP 7.1 |
| `void` return type | PHP 7.1 |
| `iterable` type | PHP 7.1 |
| `object` type | PHP 7.2 |
| Typed properties | PHP 7.4 |
| Union types | PHP 8.0 |
| `mixed` type | PHP 8.0 |
| `static` return type | PHP 8.0 |
| Intersection types | PHP 8.1 |
| `never` return type | PHP 8.1 |
| DNF types | PHP 8.2 |
| Standalone `null` and `false` types | PHP 8.2 |
| Typed class constants | PHP 8.3 |
| `true` standalone type | PHP 8.2 |

This table is intentionally selective. Confirm exact feature constraints and later changes in the version-matched manual before using a feature in a compatibility-sensitive module.

## 7. Verification

For type-sensitive code:

1. Run the code on the declared minimum PHP version and current target version.
2. Test valid, invalid, null, boundary, and coercion-sensitive inputs.
3. Verify caller-side `strict_types` behavior rather than testing only the function's defining file.
4. Test typed-property initialization paths.
5. Use static analysis where the project adopts it, but do not treat analyzer success as proof of runtime correctness.

## 8. References

- [SRC-PHP-MANUAL](../../sources/registry.md#src-php-manual)
- [Runtime and versioning](./runtime-and-versioning.md)
- [Verification](./verification.md)
