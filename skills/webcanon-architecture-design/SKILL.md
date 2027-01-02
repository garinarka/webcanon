---
name: webcanon-architecture-design
description: Evaluate and design web application architecture, module boundaries, modular monoliths, hexagonal architecture, and domain models using WebCanon's documented trade-offs. Use when choosing or reviewing architectural structures rather than implementing an isolated feature.
compatibility: Requires the WebCanon repository checkout in the active workspace; canonical guidance is read from repository-root paths.
metadata:
  webcanon.maturity: experimental
  webcanon.canonical-paths: "architecture-patterns/, specialized-domains/, profiles/, docs/architecture/profile-composition.md"
---

# WebCanon Architecture Design

## Workflow

1. Clarify the system's business capabilities, actors, workflows, data ownership, integration needs, deployment constraints, team structure, and quality attributes.
2. Inspect the existing application structure and identify actual dependencies, persistence boundaries, shared state, and deployment topology. Do not infer architecture from folder names alone.
3. Read the relevant canonical documents:
   - architecture-patterns/README.md
   - architecture-patterns/modular-monolith/README.md
   - architecture-patterns/hexagonal-architecture/README.md
   - specialized-domains/README.md
   - Read specialized-domains/transactional-web-application/README.md when the workload is transactional.
   - docs/architecture/profile-composition.md and the relevant profile under profiles/.
4. Compare candidate structures against explicit requirements and quality attributes. Explain benefits, costs, operational complexity, migration cost, and conditions where each option is unsuitable.
5. Define module ownership, public interfaces, dependency direction, data ownership, transaction boundaries, and permitted cross-module interactions.
6. Distinguish architectural style from deployment topology. A modular monolith or hexagonal design does not require microservices, containers, or a particular cloud platform.
7. Record material decisions, rejected alternatives, assumptions, and revisit triggers. Use an ADR when the repository or project requires a durable architectural decision.
8. Validate the proposed boundaries against real use cases and likely change scenarios. Prefer the simplest structure that satisfies demonstrated needs.

## Guardrails

- Do not prescribe microservices, event-driven architecture, CQRS, DDD, or hexagonal architecture by default.
- Do not treat a pattern as a checklist or guarantee of quality.
- Do not infer database, runtime, or deployment topology solely from a framework choice.
- Avoid artificial abstractions and module boundaries that create more coupling than they remove.
- Do not claim that an architecture is implemented or verified from a diagram alone.
