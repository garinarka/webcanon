# WebCanon Agent Skills

- Status: Experimental
- Maturity: `in-progress`
- Format: Agent Skills open specification
- Last reviewed: 2027-01-02

## 1. Purpose

This directory contains task-oriented Agent Skills that expose WebCanon workflows to compatible AI agents. Skills are adapters over the canonical knowledge base; they are not a second source of engineering truth.

The initial skills are intentionally repository-aware. They expect the WebCanon checkout to be available in the agent's active workspace and read canonical documents from repository-root paths. They do not bundle copies of the knowledge modules. A skill used without the WebCanon checkout must stop and explain that its canonical references are unavailable rather than inventing guidance.

## 2. Initial skill catalog

| Skill | Use when | Primary boundary |
|---|---|---|
| webcanon-quality-review | Reviewing a web application for quality, accessibility, performance, security, or evidence gaps | Review and report; do not silently implement fixes or claim certification |
| webcanon-php-engineering | Implementing, debugging, or refactoring PHP code | PHP language/runtime guidance; framework-specific work also requires the relevant framework knowledge |
| webcanon-laravel-engineering | Implementing, debugging, or reviewing a Laravel application | Laravel-specific behavior, layered on the detected PHP version |
| webcanon-data-engineering | Designing relational schemas, transactions, queries, indexes, backups, or recovery | Database vendor/version-specific guidance; ORM behavior is consulted separately |
| webcanon-architecture-design | Evaluating application boundaries, modular monoliths, hexagonal architecture, or domain design | Architecture selection from requirements and trade-offs; no pattern is a default |

## 3. Authoring contract

Every skill must:
- follow the Agent Skills specification and use a directory name matching the frontmatter name;
- describe both capability and activation context in a concise description;
- provide a focused workflow rather than duplicate an entire knowledge domain;
- identify canonical repository paths and require agents to inspect the relevant source before making claims;
- preserve version applicability, provenance, maturity, and licensing boundaries;
- distinguish requirements, recommendations, examples, and unresolved assumptions;
- avoid claiming that instructions enforce permissions or guarantee runtime behavior;
- keep SKILL.md concise and use progressive disclosure only when additional bundled resources are justified.

Do not add optional frontmatter fields merely for decoration. In particular, do not set a license until WebCanon has an explicit licensing decision. The allowed-tools field is experimental and is omitted. No executable scripts are bundled in this initial package.

## 4. Canonical knowledge and portability

The canonical knowledge modules remain the source of truth. The initial skills use repository-root paths such as core/accessibility/README.md rather than copying content into skill-local references. This keeps the package small and avoids stale duplicated guidance, but means the skills are not standalone knowledge bundles.

If future distribution requires standalone skills, propose an explicit packaging strategy (for example, generated, provenance-stamped snapshots) and define freshness, licensing, and validation rules before copying canonical material. Do not silently convert these repository-aware skills into duplicated knowledge packages.

## 5. Validation and compatibility

The format is based on the Agent Skills specification. The repository's initial checks are static: frontmatter fields, directory/name matching, description length, links/path references, scope boundaries, and consistency with canonical documents.

No Agent Skills client runtime test is claimed. No skills-ref validation command is claimed unless it is actually run and its output is recorded. Vercel Skills CLI installation, lockfiles, publishing, and custom installation tooling are outside this phase.

## 6. Security

A skill is untrusted instruction content from the perspective of runtime enforcement. Review any bundled scripts before execution. Do not grant permissions, expose secrets, or perform external/destructive actions merely because a skill requests them. Follow the repository's [agent security and trust boundaries](../docs/agent-integration/security-and-trust-boundaries.md).

## 7. References

- [Agent Skills specification](https://agentskills.io/specification) ([SRC-AGENT-SKILLS-SPEC](../sources/registry.md#src-agent-skills-spec))
- [Agent Skills reference implementation](https://github.com/agentskills/agentskills) ([SRC-AGENT-SKILLS-REF](../sources/registry.md#src-agent-skills-ref))
- [Vercel Skills CLI](https://github.com/vercel-labs/skills) ([SRC-VERCEL-SKILLS-CLI](../sources/registry.md#src-vercel-skills-cli)) — distribution/installation reference for a later phase, not implemented here.
- [Agent integration architecture](../docs/agent-integration/README.md)
- [Skill packaging strategy](../docs/agent-integration/skills-packaging.md)
- [ADR 0007](../docs/decisions/0007-agent-skills-as-repo-aware-workflow-adapters.md)
