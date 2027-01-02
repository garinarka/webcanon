# Laravel Framework Ecosystem

- Status: Proposed
- Maturity: `in-progress` (initial architecture and application-boundary guidance; deeper coverage pending)
- Scope: Laravel framework behavior for PHP web applications
- Documentation track: Laravel 13.x
- Last reviewed: 2027-01-02
- PHP compatibility snapshot: PHP 8.3–8.6, as listed in Laravel 13.x release notes at review time

## 1. Purpose and authority

This module documents Laravel-specific architecture and behavior. The versioned [Laravel 13.x documentation](../../../sources/registry.md#src-laravel-13x-docs) is the primary project reference; the [13.x release notes](../../../sources/registry.md#src-laravel-13x-releases) establish release policy, support dates, and the PHP compatibility range.

Laravel 13.x requires PHP 8.3 or later. Its release notes list PHP 8.3–8.6 as supported versions. This is a dated framework compatibility statement, not a guarantee that every Laravel 13 application dependency supports the same range. Recheck the versioned release notes and the project's dependency constraints before asserting compatibility.

At the review date, Laravel 13 was released on 17 March 2026. The published support policy lists bug fixes through Q3 2027 and security fixes through 17 March 2028. These dates are snapshots and must be rechecked before making current support claims.

## 2. Module map

| Module | Responsibility |
|---|---|
| [Request lifecycle and application architecture](./request-lifecycle.md) | Entry point, bootstrap, container, providers, request/response lifecycle |
| [HTTP routing and middleware](./http-routing-and-middleware.md) | Route definitions, middleware, route binding, HTTP boundaries |
| [Request validation](./request-validation.md) | Input access, validation, Form Requests, validated data |
| [Authentication and authorization](./authentication-and-authorization.md) | Guards, providers, gates, policies, resource-level authorization |
| [Eloquent and data access](./eloquent-and-data-access.md) | Models, relationships, mass assignment, query behavior |
| [Verification](./verification.md) | Version resolution, tests, compatibility and evidence |

## 3. Inheritance and applicability

Apply this module only when the project actually uses Laravel. Resolve the installed framework version from project evidence such as `composer.lock` and package metadata; do not infer it from a tutorial, global Laravel installer, or the current documentation landing page.

The module inherits applicable guidance from:
- [Global Core](../../../core/README.md)
- [PHP language knowledge](../../../languages/php/README.md)
- [Web security](../../../core/web-security/README.md)
- [QA Control Plane](../../../quality-assurance/README.md)

Framework-specific recommendations must be narrowed to the project's installed Laravel major version and relevant package versions. If the project uses Laravel 10, 11, or 12, do not silently apply Laravel 13-specific bootstrap structure or APIs.

## 4. Core operating principles

1. **Resolve exact versions first.** Distinguish documentation track, installed framework package version, PHP runtime, and dependency versions.
2. **Follow the request lifecycle.** Understand how bootstrap, middleware, routing, controller execution, and response handling interact before changing behavior.
3. **Use framework abstractions intentionally.** Dependency injection, validation, authorization, routing, and ORM facilities have explicit contracts and boundaries.
4. **Separate authentication from authorization.** A logged-in user is not automatically permitted to access every resource or tenant.
5. **Treat request data as untrusted.** Validate and authorize independently; validation does not establish permission.
6. **Make data access explicit.** Consider mass assignment, query scoping, eager loading, transaction boundaries, and tenant isolation.
7. **Verify on the target application.** A passing test on one PHP or Laravel version does not establish compatibility across every declared target.

## 5. Version and source policy

Laravel follows Semantic Versioning. Major releases may contain breaking changes; minor and patch releases are intended to remain backward compatible under Laravel's published policy. Named arguments are explicitly not covered by Laravel's backward-compatibility promise, so avoid depending on framework method parameter names unless the application deliberately accepts that risk.

Use the release notes and upgrade guide for the relevant major version. The `13.x` documentation branch is a moving documentation track, not an immutable patch-level snapshot. Record the access date and exact installed package version when an engineering decision depends on a specific release.

## 6. Out of scope

This module does not define:
- PHP language semantics or PHP runtime/SAPI configuration;
- Composer dependency-resolution policy;
- database engine internals or SQL dialect behavior;
- deployment recipes for Nginx, Apache, PHP-FPM, containers, or hosting platforms;
- detailed package-specific behavior for Sanctum, Passport, Livewire, Horizon, Octane, or other separately versioned components.

Those concerns belong in language, library, database, infrastructure, or project-profile modules.

## 7. References

- [Laravel 13.x documentation](../../../sources/registry.md#src-laravel-13x-docs)
- [Laravel 13.x release notes](../../../sources/registry.md#src-laravel-13x-releases)
- [Laravel 13.x deployment guidance](../../../sources/registry.md#src-laravel-13x-deployment)
- [PHP language ecosystem](../../../languages/php/README.md)
- [Source verification policy](../../../governance/source-verification-policy.md)
- [Verification evidence policy](../../../quality-assurance/verification-evidence-policy.md)
