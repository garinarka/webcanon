# Laravel HTTP Routing and Middleware

- Status: Proposed
- Maturity: `in-progress` (initial routing and middleware guidance)
- Scope: HTTP route definition, middleware pipeline, route model binding, and request boundaries
- Documentation track: Laravel 13.x
- Last reviewed: 2027-01-02

## 1. Routes as HTTP boundary declarations

Routes map HTTP methods and URI patterns to application actions. Keep route definitions declarative and delegate substantial application behavior to controllers or dedicated application services. A default Laravel 13.x skeleton registers `routes/web.php`, `routes/console.php`, and the `/up` health route in `bootstrap/app.php`; `routes/api.php` is not present by default and is added via `php artisan install:api` (which also installs Laravel Sanctum) or custom `withRouting()` configuration. Inspect the actual project before assuming optional route files exist.

Laravel's conventional `web` route group includes stateful web middleware such as session handling and CSRF protection. API routes are intended for stateless request handling and use a distinct middleware group. Do not treat the two groups as interchangeable; choose based on the application's interaction and authentication model.

## 2. Middleware

Middleware can inspect, reject, transform, or pass an incoming request to the next layer. It can also inspect or modify the outgoing response as control returns through the pipeline.

Use middleware for cross-cutting HTTP concerns such as authentication gates, request logging, locale selection, and request policy enforcement. Keep business rules that depend on a specific resource or domain operation in the appropriate application/service or authorization layer.

Middleware order matters. Verify the effective order after global middleware, route middleware aliases, groups, and priority configuration have been combined.

Do not rely on a middleware check as the only authorization control for sensitive data access. Enforce resource and tenant authorization at the operation boundary as well.

## 3. Route model binding

Implicit route model binding can resolve a route parameter into an Eloquent model based on conventions. A missing model normally produces a not-found response. For nested resources, implicit binding automatically scopes a child model to its parent only when a custom key is provided (for example, `/users/{user}/posts/{post:slug}`); without a custom key (for example, `/users/{user}/posts/{post}`), Laravel does not scope the child query unless `->scopeBindings()` (or `Route::scopeBindings()->group(...)`) is invoked explicitly, and `->withoutScopedBindings()` opts out.

Binding is data resolution, not authorization. Successfully resolving a model by its identifier does not prove that the current user may view or modify it. Use scoped binding where appropriate and still apply authorization policies or equivalent checks.

## 4. HTTP method and input boundaries

Use HTTP methods according to their semantics and the intended operation. Treat path parameters, query parameters, request bodies, headers, cookies, and uploaded files as separate input sources with distinct trust and validation requirements.

Do not assume that route matching, middleware execution, or request object access validates the business meaning of submitted data. Apply explicit validation and authorization before performing sensitive operations.

## 5. Security considerations

- Keep CSRF protection enabled for browser-based stateful requests unless a documented architecture-specific reason requires otherwise. In Laravel 13.x, the middleware is `PreventRequestForgery` (replacing `VerifyCsrfToken` and `ValidateCsrfToken`, which remain deprecated aliases): it checks the `Sec-Fetch-Site` header first and falls back to CSRF token validation by default (configurable via `$middleware->preventRequestForgery(...)` in `bootstrap/app.php`, including optional `originOnly: true`). Reference `PreventRequestForgery::class` when excluding middleware in routes or tests on Laravel 13.
- Do not exempt routes from CSRF protection merely to make a request succeed; investigate the client, session, token, and middleware configuration.
- Do not expose internal exception messages, stack traces, filesystem paths, or configuration values in HTTP responses.
- Apply rate limits to abuse-prone endpoints where justified by threat and availability analysis.
- Treat route model binding and opaque identifiers as convenience mechanisms, not access-control guarantees.

## 6. Verification

Test route matching, HTTP method restrictions, middleware order, authentication failures, CSRF behavior for stateful routes, missing model responses, nested binding scope, and authorization failures. Include tests for both permitted and forbidden resource access.

## 7. References

- [SRC-LARAVEL-13X-ROUTING](../../../sources/registry.md#src-laravel-13x-routing)
- [SRC-LARAVEL-13X-MIDDLEWARE](../../../sources/registry.md#src-laravel-13x-middleware)
- [SRC-LARAVEL-13X-CSRF](../../../sources/registry.md#src-laravel-13x-csrf)
- [SRC-LARAVEL-13X-UPGRADE](../../../sources/registry.md#src-laravel-13x-upgrade)
- [SRC-LARAVEL-13X-REQUESTS](../../../sources/registry.md#src-laravel-13x-requests)
- [SRC-LARAVEL-13X-AUTHORIZATION](../../../sources/registry.md#src-laravel-13x-authorization)
- [Global web security](../../../core/web-security/README.md)
