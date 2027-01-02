# Library and Ecosystem Knowledge

- Status: Proposed
- Maturity: `planned` (library-specific modules have not yet been researched)
- Scope: Version-aware guidance for libraries, packages, runtimes, and ecosystem integrations
- Last reviewed: 2027-01-02

## 1. Purpose

Library modules document behavior and constraints belonging to independently versioned libraries or ecosystem components. They must remain distinct from language and framework knowledge.

Examples include ORM extensions, authentication packages, test runners, static analyzers, frontend libraries, and SDKs. A library's presence in a framework ecosystem does not make it part of the framework core.

## 2. Planned module map

| Ecosystem | Candidate modules | Status |
|---|---|---|
| PHP | Composer, PHPUnit, PHPStan, Psalm, Sanctum, Livewire | Planned; not yet researched |
| JavaScript / TypeScript | React libraries, state/data tools, testing tools | Planned; not yet researched |
| Python | Package and testing ecosystems | Planned; not yet researched |

This list is a research queue, not an endorsement or a declaration of current support.

## 3. Governance and inheritance

Library knowledge may inherit applicable Global Core, language, and framework modules. It must identify the exact package, version range, maintainer authority, support policy, compatibility constraints, and security-relevant behavior.

Do not attribute a third-party package's behavior to PHP, Laravel, or another framework. Do not infer package compatibility solely from a framework's compatibility range.

## 4. Current limitations

No library module, dependency resolver, package inventory, or automated compatibility detector is implemented yet.

## 5. Related documents

- [Framework Ecosystems](../frameworks/README.md)
- [Programming Language Ecosystems](../languages/README.md)
- [Source registry](../sources/registry.md)
