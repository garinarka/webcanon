# Laravel Verification Guidance

- Status: Proposed
- Maturity: `in-progress` (baseline verification model; executable tooling and test matrix pending)
- Scope: Version-aware verification of Laravel application behavior
- Documentation track: Laravel 13.x
- Last reviewed: 2027-01-02

## 1. Resolve the actual stack

Before applying this guidance, record:
- installed `laravel/framework` version from `composer.lock` or Composer package metadata;
- PHP interpreter version and SAPI for CLI and web execution;
- relevant PHP extensions;
- first-party and third-party Laravel package versions;
- database engine/version and deployment runtime where relevant.

The `13.x` documentation track is not proof that a project runs Laravel 13. A version constraint in `composer.json` is not proof of the exact installed package or production runtime.

## 2. Verification workflow

Choose checks proportionate to the change and risk:

1. Inspect the installed framework and package versions.
2. Review the version-matched Laravel documentation and upgrade notes.
3. Run focused feature/unit tests for changed behavior.
4. Exercise HTTP routes, middleware, validation, and authorization through integration/feature tests.
5. Verify database behavior, query scoping, constraints, and transactions against the actual database engine.
6. Exercise queue, console, scheduled, or long-running contexts when affected.
7. Run static analysis and coding-standard checks if adopted by the project.
8. Record commit, environment, PHP/Laravel/package versions, commands, results, and limitations.

Laravel's testing abstractions can simplify HTTP and application tests, but a passing test suite does not prove every deployment, SAPI, database, or package combination.

## 3. Compatibility claims

A claim such as "supports Laravel 13 and PHP 8.3–8.6" needs evidence for the actual dependency set and supported runtime matrix. The framework's published PHP range is necessary context, not sufficient proof of application compatibility.

Test the lowest claimed PHP version and the intended deployment version. Add other versions and environment combinations according to the project's risk and support promise.

Do not mix Laravel major-version documentation. When upgrading, review the official guide for every crossed major version and test behavior changes that affect the application.

## 4. Security-focused checks

At minimum, where applicable, verify:
- unauthenticated and unauthorized access paths;
- cross-user and cross-tenant object access;
- CSRF behavior for stateful browser routes;
- request validation and mass-assignment boundaries;
- sensitive configuration and debug disclosure;
- query parameterization and database constraints;
- session/token expiry and revocation;
- queue/job authorization assumptions and retry/idempotency behavior.

Use the WebCanon QA Control Plane to scope evidence and quality claims. Do not call an application secure or compliant merely because it uses Laravel's built-in features.

## 5. Evidence recording

Record:
- source revision and test artifact;
- exact Laravel and PHP versions;
- SAPI, extensions, database, and relevant configuration;
- commands and test selection;
- pass/fail results and known gaps;
- whether the evidence is reproducible and still valid after changes.

## 6. References

- [SRC-LARAVEL-13X-RELEASES](../../../sources/registry.md#src-laravel-13x-releases)
- [SRC-LARAVEL-13X-UPGRADE](../../../sources/registry.md#src-laravel-13x-upgrade)
- [SRC-LARAVEL-13X-DEPLOYMENT](../../../sources/registry.md#src-laravel-13x-deployment)
- [Verification Evidence Policy](../../../quality-assurance/verification-evidence-policy.md)
- [Risk-based quality gates](../../../quality-assurance/risk-based-quality-gates.md)
- [PHP verification guidance](../../../languages/php/verification.md)
