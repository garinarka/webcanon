# PHP Errors and Exceptions

- Status: Proposed
- Maturity: `in-progress` (initial error model and handling guidance; runtime-specific diagnostics pending)
- Scope: PHP throwable hierarchy, error reporting, exception handling, and failure boundaries
- Last reviewed: 2027-01-02

## 1. Throwable hierarchy

PHP's throwable model is rooted in the `Throwable` interface. The two principal branches are:

- `Error`, for engine-level and certain runtime errors, including `TypeError` and `ParseError`;
- `Exception`, for exceptions that application and library code commonly throw and catch.

Both implement `Throwable`. A type declaration failure can therefore be an `Error`, not an `Exception`. Catching only `Exception` does not catch every throwable condition.

Do not assume every process failure is safely recoverable. Parse errors, memory exhaustion, process termination, and failures during shutdown have different constraints.

## 2. Exception handling

Use exceptions for exceptional conditions that should interrupt the current operation and be handled at a meaningful boundary. Catch a specific exception type when the code can make a useful recovery decision.

Avoid broad `catch (Throwable $e)` blocks that silently continue or disguise programming errors. Catching `Throwable` may be appropriate at a process, request, job, or integration boundary for logging, cleanup, and controlled failure responses, provided the original failure is not swallowed and sensitive details are not exposed.

Use `finally` for cleanup that must occur regardless of whether the protected operation succeeds or throws. Ensure cleanup code does not unintentionally mask the original failure.

## 3. Errors, warnings, notices, and deprecations

PHP reports several classes of diagnostics. Their exact severity, handling, and default display behavior depend on the runtime version and configuration.

Distinguish:
- a language or engine `Error` object implementing `Throwable`;
- diagnostic error levels such as warnings, notices, and deprecations;
- application exceptions representing expected domain or integration failures;
- process-level failures that cannot be reliably recovered in userland.

Do not equate all displayed PHP diagnostics with thrown exceptions. Error reporting configuration, display settings, logging, and custom error handlers are separate concerns.

## 4. Error handlers and suppression

A custom error handler registered with `set_error_handler()` can convert selected reported errors into exceptions (commonly `ErrorException`), and previous handlers can be restored with `restore_error_handler()`. It cannot intercept `E_ERROR`, `E_PARSE`, `E_CORE_ERROR`, `E_CORE_WARNING`, `E_COMPILE_ERROR`, `E_COMPILE_WARNING`, or pre-execution errors (such as errors before script execution begins). Respect the current error-reporting configuration and restore scoped handlers reliably.

Avoid the error-control operator `@` as a routine substitute for handling expected failures. Suppression can hide useful diagnostics and make production defects harder to observe. Note a critical PHP 8.0+ behavior change: `@` no longer silences fatal errors, and inside a custom error handler `error_reporting()` no longer returns `0` for `@`-suppressed diagnostics (check `!(error_reporting() & $errno)` rather than `error_reporting() === 0`). Where an operation can fail normally, inspect its return value or use an API with an explicit failure contract.

## 5. External boundaries

At HTTP, queue, CLI, filesystem, database, and third-party service boundaries, translate low-level failures into stable application-level outcomes. Preserve the cause for diagnostics while avoiding disclosure of stack traces, filesystem paths, SQL details, secrets, or internal configuration to untrusted users.

Logging should be structured and useful, but must not include credentials, session identifiers, tokens, or unnecessary personal data.

## 6. Verification

Test:
- expected exceptions and their exact types;
- invalid type declarations and other `Error` cases where relevant;
- cleanup behavior when an operation throws;
- custom error-handler scope and restoration;
- logging and user-facing responses at failure boundaries;
- behavior under the actual production error-reporting configuration.

A test that only asserts an exception message may be brittle across versions. Prefer stable exception types and documented behavior unless message text is itself part of the contract.

## 7. References

- [SRC-PHP-MANUAL](../../sources/registry.md#src-php-manual)
- [SRC-PHP-SUPPORTED-VERSIONS](../../sources/registry.md#src-php-supported-versions)
- [Global web security guidance](../../core/web-security/README.md)
- [Verification](./verification.md)
