# Laravel Request Validation

- Status: Proposed
- Maturity: `in-progress` (initial request and validation guidance)
- Scope: HTTP request access, validation, Form Requests, and validated input
- Documentation track: Laravel 13.x
- Last reviewed: 2027-01-02

## 1. Treat requests as untrusted input

Laravel's request object provides access to input, cookies, uploaded files, headers, and other request metadata. Access to a value does not make it trusted or valid.

Identify the source and expected type of each value. Validate input at the application boundary before it influences persistence, authorization decisions, filesystem paths, external requests, or other sensitive operations.

## 2. Validation

Use validator rules to express syntactic and structural constraints. Prefer Form Request classes when validation or authorization logic is substantial or reused. Keep rules aligned with the domain contract and the actual persistence constraints.

Validation is not authorization:
- A valid identifier does not prove the caller owns or may access the referenced record.
- A valid enum/string value does not establish permission to select that value.
- A valid uploaded file does not establish that its contents are safe to process.
- A successful validation result does not eliminate the need for database constraints or transaction handling.

## 3. Use validated data deliberately

Pass only validated fields—such as `$request->validated()` or `$request->safe()`—into application operations. Avoid passing the entire request payload (for example, `$request->all()`) into model creation or update methods. Explicitly select allowed fields and use Eloquent's mass-assignment protections as an additional safeguard, not as a substitute for validation or authorization.

Be careful with nested arrays, wildcard rules, file uploads, nullable fields, and conditional validation. Test boundary cases rather than relying only on the happy path.

## 4. Form Request authorization

Form Requests can encapsulate both validation rules and an authorization decision. A Form Request's `authorize()` method returns a `bool` or an authorization `Response` (failing with HTTP 403 via `AuthorizationException` when denied before the controller action runs). Use the authorization method only when it can make a clear policy decision; otherwise delegate to a Gate, Policy, or application authorization service.

Do not assume that putting authorization in a Form Request means every code path in the application is protected. Background jobs, console commands, internal services, and alternate entry points may bypass HTTP Form Requests.

## 5. Error handling and disclosure

Return validation errors in the response format appropriate to the client (HTML or JSON). Do not expose internal exception details or raw infrastructure errors as validation messages. Keep user-facing messages actionable without disclosing sensitive implementation details.

## 6. Verification

Test missing, malformed, oversized, unexpected, nested, and boundary inputs. Verify that only validated fields are persisted, invalid input does not cause side effects, authorization is independently enforced, and HTML/API clients receive the expected error shape.

## 7. References

- [SRC-LARAVEL-13X-REQUESTS](../../../sources/registry.md#src-laravel-13x-requests)
- [SRC-LARAVEL-13X-VALIDATION](../../../sources/registry.md#src-laravel-13x-validation)
- [SRC-LARAVEL-13X-ELOQUENT](../../../sources/registry.md#src-laravel-13x-eloquent)
- [SRC-LARAVEL-13X-AUTHORIZATION](../../../sources/registry.md#src-laravel-13x-authorization)
- [PHP type system](../../../languages/php/type-system.md)
