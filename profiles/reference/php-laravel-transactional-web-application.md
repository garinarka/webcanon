# Reference Profile: PHP + Laravel Transactional Web Application

- Profile ID: `reference.php-laravel-transactional-web-application`
- Status: Proposed
- Maturity: `in-progress` (composition example; not validated by an automated resolver)
- Scope: Server-rendered or API-backed PHP/Laravel applications that persist consequential business workflows
- Last reviewed: 2027-01-02

## 1. Intent

Demonstrate how WebCanon modules can be composed for a PHP application built with Laravel and transactional business workflows. The profile combines technology, architecture, domain, data, infrastructure, and assurance guidance without copying their content.

This is a reference composition, not a claim that every Laravel application is transactional or should use the same architecture and infrastructure.

## 2. Non-goals

This profile does not:
- select a PHP or Laravel version without inspecting the project;
- require PostgreSQL or MySQL;
- require Docker, Nginx, or PHP-FPM in every deployment;
- mandate modular monolith, hexagonal architecture, CQRS, event sourcing, or microservices;
- define business rules, payment flows, privacy obligations, or regulatory requirements not supplied by stakeholders;
- certify production readiness or security.

## 3. Applicability

Use as a starting point when project evidence confirms:
- PHP is a primary application language;
- Laravel is the application framework;
- the application creates or changes persistent business state;
- workflows have meaningful validation, authorization, concurrency, or retry behavior.

Do not apply unchanged to static sites, read-only content sites, CLI-only tools, or applications whose domain and runtime differ materially.

## 4. Required modules

| Dimension | Canonical module | Why it applies | Selection evidence |
|---|---|---|---|
| Global foundation | [Global Core](../../core/README.md) modules relevant to the task | Cross-cutting web platform, accessibility, UX, performance, SEO, and security concerns | Actual user-facing and web capabilities |
| Language | [PHP language knowledge](../../languages/php/README.md) | PHP semantics, runtime and language-version constraints | `composer.json`, `composer.lock`, deployed PHP runtime |
| Framework | [Laravel framework knowledge](../../frameworks/php/laravel/README.md) | Laravel conventions, lifecycle, security and framework APIs | `composer.lock`, Laravel application files and runtime |
| Domain | [Transactional web application](../../specialized-domains/transactional-web-application/README.md) | State transitions, invariants, idempotency, concurrency and external effects | Confirmed business workflows |
| QA | [QA Control Plane](../../quality-assurance/README.md) | Trace requirements to risk-proportionate verification evidence | Requirements, criticality and release scope |
| Governance | [Source verification policy](../../governance/source-verification-policy.md) and [conflict resolution policy](../../governance/conflict-resolution-policy.md) | Source freshness, version applicability and conflict handling | Any guidance selected for the task |

Global Core is not a single file dependency: select the relevant core modules based on the actual web surface and task.

## 5. Conditional, optional, and excluded modules

| Module | Selection class | Activation condition | Notes |
|---|---|---|---|
| [Modular monolith](../../architecture-patterns/modular-monolith/README.md) | Optional / conditional | Multiple business capabilities or teams create meaningful internal boundaries | Avoid artificial modules for a small CRUD application |
| [Hexagonal architecture](../../architecture-patterns/hexagonal-architecture/README.md) | Optional / conditional | Business logic needs independence from delivery/persistence adapters or multiple external integrations exist | Introduce ports only at meaningful boundaries |
| [Relational database foundations](../../databases/relational/README.md) | Conditional | A relational database is selected | Engine-neutral concepts |
| [PostgreSQL](../../databases/postgresql/README.md) | Conditional | Deployment evidence confirms PostgreSQL | Match actual major/minor and support status |
| [MySQL](../../databases/mysql/README.md) | Conditional | Deployment evidence confirms MySQL; verify storage engine per table | MySQL 8.4 is a documentation baseline, not an automatic deployment target |
| [Web serving and TLS](../../infrastructure/web-serving-and-tls.md) | Conditional | A reverse proxy or Nginx is part of the actual request path | Adapt to the real edge topology |
| [PHP-FPM runtime](../../infrastructure/php-fpm-runtime.md) | Conditional | Application is deployed through PHP-FPM | Verify FPM binary/configuration separately from CLI PHP |
| [Containerized deployment](../../infrastructure/containerized-deployment.md) | Conditional | Docker/container deployment is actually used or planned | Containers are not mandatory and do not prove production security |
| Secure engineering modules (planned) | Conditional | Sensitive data, authentication, external integrations, or elevated risk apply | Apply [Global web security](../../core/web-security/README.md) until dedicated modules exist |

Do not select both database engine modules as if both are active production dependencies. They may be consulted for migration or portability work, but the active target engine must be identified.

**Excluded by default (unless separately evidenced):**
- Microservices, CQRS, and event sourcing (not implied by transactional workflows or modularity).
- Simultaneous production reliance on both PostgreSQL and MySQL as primary stores (unless multi-database architecture is actually evidenced).

## 6. Architecture starting point

Begin with the simplest structure that meets the project's requirements. A conventional Laravel application may be sufficient. Consider modular-monolith boundaries when business capabilities and team ownership justify them. Consider ports and adapters when business rules need isolation from framework and infrastructure dependencies.

The selected pattern must be validated against the real dependency graph, data ownership, testability, deployment model, and operational cost. This profile does not impose a pattern.

## 7. Risk and verification focus

Prioritize:
- authorization at every state-changing boundary;
- validation and durable database invariants;
- concurrent updates, duplicate submissions, and idempotency;
- safe transaction retries and external side-effect handling;
- session/CSRF/API authentication appropriate to the delivery model;
- secrets, runtime configuration, and trusted proxy settings;
- backup/restore evidence when persistent data is critical;
- accessibility, performance, and usability for relevant user-facing flows;
- test evidence matched to the deployed PHP, Laravel, database, and runtime versions.

Use the QA Control Plane to classify risk, choose verification depth, record evidence, and bound claims. A successful test suite or a Docker image build alone is not proof of production readiness.

## 8. Assumptions to resolve before use

- PHP and Laravel versions and support status.
- Application type (server-rendered, API, SPA backend, or mixed).
- Active database engine, version, storage engine, and managed-service constraints.
- Runtime and deployment topology, including proxy, FPM, containers, and TLS termination.
- Domain workflows, state invariants, actor roles, and external providers.
- Data classification, jurisdiction, retention, and contractual requirements.
- Availability, recovery, performance, and security objectives.

If an assumption materially affects architecture or security, do not silently choose a value.

## 9. Conflict and precedence notes

Follow the [conflict resolution policy](../../governance/conflict-resolution-policy.md). Mandatory legal, security, licensing, and WebCanon governance boundaries cannot be weakened by a profile choice. Laravel framework conventions do not override confirmed domain invariants or actual database-engine behavior, and architecture patterns do not silently override framework lifecycle constraints. Unresolved peer-dimension conflicts must remain explicitly recorded and escalated when they materially affect correctness or security.

## 10. References

- [Profile composition rules](../README.md)
- [Profile composition model](../../docs/architecture/profile-composition.md)
- [ADR 0005: Adopt multidimensional project profile composition](../../docs/decisions/0005-multidimensional-profile-composition.md)
- [System architecture](../../docs/architecture/system-architecture.md)
- [Knowledge inheritance and composition](../../docs/architecture/knowledge-inheritance.md)
