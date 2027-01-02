# Laravel Authentication and Authorization

- Status: Proposed
- Maturity: `in-progress` (initial identity and access-control guidance)
- Scope: Laravel guards, user providers, gates, policies, and resource authorization
- Documentation track: Laravel 13.x
- Last reviewed: 2027-01-02

## 1. Authentication and authorization are distinct

Authentication establishes or verifies an identity. Authorization decides whether that identity may perform a particular action on a particular resource in the current context.

A successful login, valid session, API token, or authenticated guard does not grant unrestricted access to application records. Every sensitive operation must enforce the relevant authorization rule.

## 2. Guards and providers

Laravel authentication is organized around guards and user providers:
- A **guard** defines how a user is authenticated for a request, such as through a session.
- A **provider** defines how users are retrieved from persistent storage.

Select the guard and provider according to the client, session/token model, and trust boundary. Do not assume that a session guard and token-based API authentication have identical security properties. First-party packages such as Sanctum and Passport have their own versioning and guidance and are outside this framework-core module.

## 3. Gates and policies

Laravel provides Gates and Policies for authorization:
- Gates are useful for closure-based abilities that are not naturally tied to a model.
- Policies organize authorization decisions around a model or resource.

In Laravel 13.x, controller actions can also use the declarative `#[Authorize]` attribute (`Illuminate\Routing\Attributes\Controllers\Authorize`) as a shortcut for `can` middleware alongside Gates and Policies. Use policies for resource-oriented decisions and keep authorization logic centralized enough to audit, and remember that non-HTTP entry points (jobs, console commands, internal services) still require explicit policy checks. Avoid scattering role checks throughout controllers, templates, and query code without a consistent policy model.

Authorization should consider the specific action, target object, tenant/account boundary, and relevant relationship—not merely a role label or the fact that a model was resolved.

## 4. Prevent object-level authorization failures

For every user-controlled resource identifier:
1. Resolve the intended resource.
2. Establish the authenticated principal and relevant tenant/account context.
3. Authorize the requested action against that resource.
4. Scope queries to the permitted data boundary where practical.
5. Test both allowed and denied cases, including cross-user and cross-tenant attempts.

Opaque IDs, route model binding, hidden UI controls, and frontend checks are not authorization controls.

## 5. Session and token boundaries

Session cookies, CSRF protection, token authentication, expiration, revocation, and transport security depend on the selected authentication mechanism and deployment. Follow the relevant Laravel and package documentation; do not assume all mechanisms share the same lifecycle or threat model.

Do not log passwords, bearer tokens, session identifiers, recovery secrets, or other credentials. Keep authentication failures and authorization denials observable without exposing sensitive internals.

## 6. Verification

Test unauthenticated requests, authenticated but unauthorized requests, ownership checks, cross-tenant access, policy edge cases, session invalidation, token expiry/revocation where applicable, and alternate entry points such as jobs or console commands.

## 7. References

- [SRC-LARAVEL-13X-AUTHENTICATION](../../../sources/registry.md#src-laravel-13x-authentication)
- [SRC-LARAVEL-13X-AUTHORIZATION](../../../sources/registry.md#src-laravel-13x-authorization)
- [SRC-LARAVEL-13X-MIDDLEWARE](../../../sources/registry.md#src-laravel-13x-middleware)
- [Global web security](../../../core/web-security/README.md)
- [PHP errors and exceptions](../../../languages/php/errors-and-exceptions.md)
