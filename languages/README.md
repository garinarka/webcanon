# Programming Language Ecosystems

- Status: Proposed
- Maturity: `in-progress` (language ecosystem structure established; language modules are being researched and expanded)
- Scope: Version-aware programming-language knowledge inherited by applicable web projects
- Last reviewed: 2027-01-02

## 1. Purpose

Language modules describe the semantics, runtime behavior, type systems, error models, and verification considerations of programming languages used by web projects. They specialize Global Core without importing framework-specific assumptions.

A language module is not a framework guide, package-manager manual, or deployment recipe. Those concerns belong to their corresponding ecosystem layers.

## 2. Module map

| Language | Module | Current coverage |
|---|---|---|
| PHP | [PHP](./php/README.md) | Initial baseline; PHP 8.3–8.6 version-aware guidance, with PHP 8.6 as the current baseline at review date |
| JavaScript / TypeScript | Planned | Not yet researched |
| Python | Planned | Not yet researched |

PHP is the first language module in this phase. Additional languages should follow the same evidence, versioning, applicability, and verification model rather than being copied from a generic template without research.

## 3. Inheritance and boundaries

Language modules inherit applicable [Global Core](../core/README.md) knowledge. Framework and library modules may specialize language guidance only where the behavior is genuinely specific to that framework or library and is supported by version-matched evidence.

Do not duplicate language semantics inside framework modules. Link to the language module and document only the framework-specific behavior or constraints.

## 4. Required module characteristics

Each language module should identify:

- supported and end-of-life versions at a dated review point;
- the current language baseline separately from each project's compatibility target;
- official documentation and release sources, including their authority and limitations;
- core language semantics and runtime-specific behavior;
- version-sensitive features and migration hazards;
- verification methods and the limits of each method;
- related framework, library, security, and QA boundaries.

## 5. Current limitations

The language ecosystem is incomplete. PHP is the first initial module; JavaScript / TypeScript and Python have not yet been added. No language detector, version resolver, compatibility analyzer, or automated source-freshness monitor exists yet.

## 6. Related documents

- [Global Core Knowledge](../core/README.md)
- [Knowledge inheritance and composition](../docs/architecture/knowledge-inheritance.md)
- [Governance overview](../governance/README.md)
- [QA Control Plane](../quality-assurance/README.md)
- [Curated source registry](../sources/registry.md)
