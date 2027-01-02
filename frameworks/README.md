# Framework Ecosystems

- Status: Proposed
- Maturity: `in-progress` (framework layer established; framework modules are being researched)
- Scope: Version-aware framework behavior layered on applicable language and Global Core knowledge
- Last reviewed: 2027-01-02

## 1. Purpose

Framework modules document framework-specific architecture, runtime behavior, APIs, conventions, security boundaries, compatibility, and verification. They specialize applicable language knowledge; they do not redefine language semantics or replace Global Core.

Framework guidance must be pinned to a framework major/minor documentation track and reconciled with the project's actual installed version.

## 2. Initial module map

| Ecosystem | Module | Coverage |
|---|---|---|
| PHP | [PHP Framework Ecosystems](./php/README.md) | Ecosystem index ([Laravel 13.x](./php/laravel/README.md) baseline) |
| PHP | [Laravel](./php/laravel/README.md) | Initial Laravel 13.x baseline |
| PHP | Symfony | Planned; not yet researched |
| JavaScript / TypeScript | React, Next.js, Vue | Planned; not yet researched |
| Python | Django, FastAPI | Planned; not yet researched |

Laravel is the first framework module. This is a sequencing decision, not a claim that Laravel is universally preferable.

## 3. Inheritance and boundaries

Framework modules inherit applicable knowledge in this order:

`Global Core → Programming Language → Framework → Library / Ecosystem → Project Profile`

A framework module must:
- link to inherited language and core guidance instead of duplicating it;
- document only framework-specific behavior and constraints;
- state supported language versions and framework lifecycle at a dated review point;
- distinguish framework APIs from first-party packages, third-party libraries, runtime extensions, and infrastructure;
- attach version-matched evidence and verification limitations to substantive claims.

## 4. Current limitations

No framework detector, framework-version resolver, compatibility analyzer, or automated source-freshness monitor exists. Laravel is an initial knowledge baseline, not a complete framework playbook. Other framework ecosystems remain planned.

## 5. Related documents

- [PHP Framework Ecosystems](./php/README.md)
- [Library and Ecosystem Knowledge](../libraries/README.md)
- [Programming Language Ecosystems](../languages/README.md)
- [PHP Language Ecosystem](../languages/php/README.md)
- [Knowledge inheritance and composition](../docs/architecture/knowledge-inheritance.md)
- [Source registry](../sources/registry.md)
- [QA Control Plane](../quality-assurance/README.md)
