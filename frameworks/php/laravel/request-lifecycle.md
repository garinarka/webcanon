# Laravel Application and Request Lifecycle

- Status: Proposed
- Maturity: `in-progress` (high-level lifecycle baseline)
- Scope: Laravel application bootstrap, service container, service providers, and HTTP request flow
- Documentation track: Laravel 13.x
- Last reviewed: 2027-01-02

## 1. Application entry and bootstrap

For a conventional HTTP deployment, requests are directed by the web server to the application's `public/index.php` entry point. That entry point loads the Composer autoloader and obtains the configured Laravel application before handing the request into the framework.

Do not move the public entry point to the repository root or expose the project root as the document root. The public directory is the intended web-accessible boundary; source files, environment files, dependency metadata, and internal storage must not be exposed as public content.

The exact application skeleton and bootstrap configuration can evolve between Laravel major versions. In Laravel 13.x, routing, middleware, and exception handling are configured through `bootstrap/app.php` (`Application::configure()`, `->withRouting()`, `->withMiddleware()`, and `->withExceptions()`), rather than Laravel 10's legacy `app/Http/Kernel.php` and `app/Console/Kernel.php` files. Follow the versioned documentation and actual project structure rather than copying a bootstrap example from another major release.

## 2. Request lifecycle

At a high level, a request passes through these responsibilities:

1. The web server forwards the request to the application entry point.
2. Laravel bootstraps the application and its configured services.
3. The HTTP kernel/application pipeline handles global middleware.
4. The router matches the request to a route and applies route middleware.
5. The route action or controller executes, with dependencies resolved through the container.
6. A response is returned and passes back through the applicable middleware pipeline.
7. Laravel sends the response to the web server/client.

This is a conceptual model, not a promise that every request uses the same middleware, session, or route path. Console commands, queue workers, scheduled tasks, and long-running application servers have different execution contexts.

## 3. Service container

Laravel's service container manages dependency resolution and dependency injection. Constructor injection is generally preferable for required collaborators because it makes dependencies visible and supports isolated testing.

Bind an interface to an implementation when the application needs an explicit abstraction boundary, alternative implementation, or lifecycle policy. Avoid creating bindings for every class without a design reason; Laravel can automatically resolve many concrete classes.

Understand binding lifetimes and contextual bindings before introducing shared mutable state. `singleton()` persists an instance for the container/worker lifetime (Laravel 13 also supports the `#[Singleton]` attribute), whereas `scoped()` flushes the instance at the start of each new request or job lifecycle (for example, under Laravel Octane or queue workers). Do not assume request-scoped state is safe to retain globally.

## 4. Service providers

Service providers are Laravel's central application bootstrapping mechanism. Their `register()` phase should only establish container bindings—do not register routes, event listeners, or other functionality there, and do not depend on services registered by other providers that may not have loaded yet. Their `boot()` phase runs after all providers have been registered, making it the appropriate place to configure services that depend on registered bindings. Deferred providers (implementing `DeferrableProvider`) are strictly for providers that only register container bindings.

Keep provider responsibilities cohesive. Avoid performing request-specific work, slow network calls, or irreversible side effects during application bootstrap. A provider may be loaded in console, HTTP, testing, or worker contexts, not only a browser request.

Laravel 13.x registers user-defined providers through `bootstrap/providers.php`; verify this against the installed major version before modifying application bootstrap files.

## 5. Facades and testability

Facades provide a static-looking interface to services resolved by Laravel's container. They are not ordinary static methods in the PHP language sense. Use them where they improve framework-consistent ergonomics, but avoid hiding important dependencies in complex domain logic.

Dependency injection and facade mocking are both supported testing approaches. Prefer clear boundaries over mechanically avoiding or mechanically adopting facades.

## 6. Verification

For lifecycle-sensitive changes, verify:
- the actual entry point and web-server document root;
- provider registration and boot ordering;
- dependency resolution and binding lifetime;
- behavior in HTTP, CLI, queue, and long-running worker contexts as applicable;
- middleware ordering and response behavior;
- tests under the installed Laravel major version.

## 7. References

- [SRC-LARAVEL-13X-LIFECYCLE](../../../sources/registry.md#src-laravel-13x-lifecycle)
- [SRC-LARAVEL-13X-CONTAINER](../../../sources/registry.md#src-laravel-13x-container)
- [SRC-LARAVEL-13X-PROVIDERS](../../../sources/registry.md#src-laravel-13x-providers)
- [SRC-LARAVEL-13X-DEPLOYMENT](../../../sources/registry.md#src-laravel-13x-deployment)
- [PHP runtime and versioning](../../../languages/php/runtime-and-versioning.md)
