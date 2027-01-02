# Infrastructure Engineering Knowledge

- Status: Proposed
- Maturity: `in-progress` (web runtime and container foundations established; cloud/platform modules pending)
- Scope: Runtime, network, web serving, deployment, containers, configuration, observability, and operational reliability
- Last reviewed: 2027-01-02

## 1. Purpose

Infrastructure modules describe the environment in which applications execute and are operated. They complement language, framework, library, and database knowledge without taking ownership of their semantics.

Guidance must identify the relevant operating system, server/runtime version, topology, deployment model, and managed-service assumptions. Infrastructure defaults are not universal.

## 2. Initial module map

| Area | Module | Coverage |
|---|---|---|
| Web serving | [Web serving and TLS](./web-serving-and-tls.md) | Reverse proxy, HTTP boundary, TLS, forwarding headers |
| PHP runtime | [PHP-FPM runtime](./php-fpm-runtime.md) | FastCGI boundary, pools, process management, runtime isolation |
| Containers | [Containerized deployment](./containerized-deployment.md) | Images, containers, networks, volumes, secrets, deployment lifecycle |

## 3. Inheritance and boundaries

Infrastructure modules may be composed with application and database profiles. They must:
- distinguish application behavior from runtime and host behavior;
- document trust boundaries and network exposure;
- avoid embedding secrets in source, images, logs, or public artifacts;
- define health, readiness, shutdown, backup, restore, and rollback expectations where applicable;
- treat containers as isolation and packaging mechanisms, not complete security boundaries;
- verify actual deployed configuration rather than relying on repository declarations alone.

A framework's deployment page is an input, not a complete infrastructure architecture. A Dockerfile does not prove that a deployment is secure, available, or observable.

## 4. Current limitations

No infrastructure detector, deployment planner, configuration auditor, secret scanner, runtime profiler, or automated production readiness evaluator exists. Cloud providers, orchestration systems, and CI/CD platforms remain planned.

## 5. Related documents

- [Database Engineering](../databases/README.md)
- [Framework Ecosystems](../frameworks/README.md)
- [PHP language ecosystem](../languages/php/README.md)
- [Global web security](../core/web-security/README.md)
- [QA Control Plane](../quality-assurance/README.md)
- [Source registry](../sources/registry.md)
