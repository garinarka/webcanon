# Hexagonal Architecture (Ports and Adapters)

- Status: Proposed
- Maturity: `in-progress` (conceptual pattern baseline; stack-specific implementation pending)
- Scope: Dependency inversion between application/domain logic and external systems
- Last reviewed: 2027-01-02

## 1. Intent

Hexagonal architecture, also called ports and adapters, places application-specific behavior behind technology-agnostic interfaces (ports). External actors and infrastructure connect through adapters that implement or invoke those interfaces.

The objective is to keep business decisions from depending directly on delivery mechanisms, databases, external APIs, or framework-specific details. It is a way to organize dependencies, not a requirement to create a large number of interfaces or folders.

## 2. Core concepts

- **Application/domain core:** business rules and use-case behavior.
- **Inbound port (primary / driving port):** an interface through which an actor requests application behavior.
- **Inbound adapter (primary / driving adapter):** translates an external interaction (for example HTTP, CLI, or a message) into a port invocation.
- **Outbound port (secondary / driven port):** an interface describing a capability the application needs from the outside world.
- **Outbound adapter (secondary / driven adapter):** implements that capability using a concrete database, filesystem, API, or messaging technology.

The application core owns the abstractions it needs. Infrastructure adapters depend on those abstractions; the core should not import concrete infrastructure implementations.

## 3. When it may fit

Consider the pattern when:
- important business rules need to be tested independently from infrastructure;
- several delivery mechanisms use the same application behavior;
- external integrations or persistence technologies are likely to change;
- integration complexity makes direct framework/database coupling difficult to maintain.

A simpler layered or conventional framework structure may be more economical for straightforward CRUD applications with limited domain behavior and few external integrations.

## 4. Design guidance

- Create ports around meaningful use cases or required capabilities, not every method call.
- Keep transport DTOs, ORM entities, and vendor SDK types at adapter boundaries where practical.
- Avoid leaking HTTP request/response objects into domain rules.
- Keep adapters responsible for translating external formats and handling technology-specific concerns.
- Define transaction ownership deliberately; a port boundary does not itself provide atomicity.
- Keep error semantics explicit across ports and adapters.
- Prefer tests of core behavior using simple fakes, then add adapter integration tests against real dependencies.

Do not add interfaces that have only one implementation and no meaningful boundary merely to satisfy a diagram. Abstraction has maintenance and indirection costs.

## 5. Framework relationship

A framework can provide inbound routing, dependency injection, persistence, and other adapters. Using a framework does not automatically make an application hexagonal. The dependency direction and boundary behavior must be demonstrated by the actual implementation.

Framework-specific binding and conventions belong in the relevant framework module. Database-specific adapter behavior belongs in the database module.

## 6. Trade-offs and failure modes

Potential benefits include isolated business logic, replaceable adapters, and focused tests. Costs include more abstractions, mapping code, indirection, and coordination of transaction boundaries.

Common failure modes:
- anemic ports that mirror every ORM method;
- domain objects importing framework or vendor SDK types;
- business rules remaining in controllers or persistence callbacks;
- adapters bypassing the intended ports;
- excessive mapping layers without a demonstrated boundary benefit.

## 7. Verification checklist

- Can the core compile/test without concrete infrastructure dependencies?
- Are ports expressed in application-owned language?
- Do adapters implement translation and infrastructure concerns?
- Are dependency directions checked?
- Are real adapter behaviors tested separately?
- Are transaction, retry, and external side-effect semantics explicit?

## 8. References

- [SRC-AWS-HEXAGONAL](../../sources/registry.md#src-aws-hexagonal)
- [SRC-AWS-HEXAGONAL-BEST-PRACTICES](../../sources/registry.md#src-aws-hexagonal-best-practices)
- [SRC-MICROSOFT-ARCH-STYLES](../../sources/registry.md#src-microsoft-arch-styles)
