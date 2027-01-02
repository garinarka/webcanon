# Agent Skills Packaging Strategy

- Status: Proposed
- Maturity: `in-progress` (initial repository-aware skills added; runtime and validator checks pending)
- Scope: Agent Skills packaging over WebCanon canonical knowledge
- Last reviewed: 2027-01-02

## 1. Purpose and boundary

WebCanon uses the open Agent Skills format to expose reusable task workflows to compatible agents. A skill is an activation and workflow adapter, not a replacement for the canonical knowledge base, repository working agreements, or a future resolver.

The distinction is:
- canonical knowledge defines governed engineering guidance;
- repository instruction adapters define durable repository working agreements and agent discovery;
- Agent Skills define when and how an agent should perform a focused task using selected canonical knowledge;
- future tooling may validate, package, install, or resolve these assets.

Skills must not become an alternate source of engineering standards.

## 2. Format contract

Each skill is a directory containing a required SKILL.md with YAML frontmatter and Markdown instructions. The required fields are name and description. The directory name must match name. The name is 1–64 lowercase alphanumeric/hyphen characters, cannot start or end with a hyphen, and cannot contain consecutive hyphens. Description is non-empty and at most 1024 characters and should state capability and activation context.

Optional fields include license, compatibility, metadata, and allowed-tools. Compatibility is limited to 500 characters when supplied. Metadata values are strings. The allowed-tools field is experimental and support varies, so WebCanon omits it unless a future interoperability decision justifies its use.

The specification recommends progressive disclosure: concise discovery metadata, focused activated instructions, and optional resources loaded only when needed. Keep SKILL.md below 500 lines and the activated instruction body below the recommended 5,000-token range where practical.

## 3. Initial repository-aware packaging model

The first skills in skills/ are repository-aware workflow adapters. They require the WebCanon checkout in the active workspace and reference canonical documents by repository-root paths.

This choice deliberately avoids copying canonical knowledge into each skill. Its trade-off is explicit: these skills are not standalone knowledge bundles and cannot provide WebCanon guidance when the canonical repository is absent. Agents must report unavailable canonical sources rather than silently falling back to memory or assumptions. Note also that the Agent Skills specification's default file-reference convention uses relative paths from the skill directory root (for example, `references/`), whereas WebCanon's initial repository-aware skills intentionally reference repository-root paths; standalone installs or clients that expose only the skill directory without the WebCanon repository root will not resolve those paths.

If standalone distribution becomes a requirement, propose a separate design for generated, provenance-stamped reference snapshots. That design must define:
- canonical source paths and stable source IDs;
- source version/review date and snapshot generation;
- deterministic generation and content hashes;
- freshness and invalidation rules;
- licensing and redistribution permissions;
- validation and drift detection;
- how consumers identify the canonical source versus a packaged snapshot.

Do not manually copy large canonical documents into skills as an undocumented shortcut.

## 4. Skill taxonomy and overlap

Skills should be task-oriented and selectively activated. The initial taxonomy separates:
- quality review;
- PHP language engineering;
- Laravel framework engineering;
- database and data engineering;
- architecture design.

Descriptions must use specific task keywords so agents can discover relevant skills. Related skills may be used together when a task crosses boundaries (for example, Laravel persistence work may require PHP, Laravel, and database knowledge). No skill should claim exclusive ownership of broad engineering domains.

Avoid one monolithic WebCanon skill. Avoid creating a separate skill for every knowledge file; the activation overhead and overlap would outweigh the benefit.

## 5. Security and execution

Skills are untrusted instructions, not permission grants or enforcement controls. The initial package contains no scripts, binaries, secrets, external network calls, or allowed-tools declarations. If scripts are introduced later, review their source, dependencies, effects, required permissions, and test coverage before execution or distribution.

Follow docs/agent-integration/security-and-trust-boundaries.md for prompt injection, tool-mediated exfiltration, untrusted repository content, and least-privilege controls.

## 6. Validation and maturity

For each skill, validate:
- required frontmatter and YAML parsing;
- name syntax and directory/name equality;
- description presence and length;
- optional field constraints and metadata value types;
- SKILL.md line count and concise activation scope;
- referenced canonical paths and links;
- source provenance and licensing;
- overlap, trigger clarity, and consistency with canonical documents;
- absence of unsafe scripts, secrets, or unsupported permission claims.

The upstream `skills-ref` library explicitly states that it is intended for demonstration purposes only and not for production use. `skills-ref validate` may be run as an optional supplementary format check (recording its exact version and actual output when run), but neither static inspection nor `skills-ref` establishes semantic quality, security, or client runtime compatibility.

The current initial package has not been tested in Codex, Gemini CLI, GitHub Copilot, or other skills-compatible clients. Compatibility is not implied by the Phase 9 repository instruction matrix. No Vercel Skills CLI installation, lockfile, publishing, package resolver, or custom CLI is implemented in this phase.

## 7. References

- [Agent Skills specification](https://agentskills.io/specification) ([SRC-AGENT-SKILLS-SPEC](../../sources/registry.md#src-agent-skills-spec))
- [Agent Skills reference implementation and skills-ref](https://github.com/agentskills/agentskills) ([SRC-AGENT-SKILLS-REF](../../sources/registry.md#src-agent-skills-ref))
- [Vercel Skills CLI](https://github.com/vercel-labs/skills) ([SRC-VERCEL-SKILLS-CLI](../../sources/registry.md#src-vercel-skills-cli)) — distribution/installation reference for a later phase, not implemented here.
- [Agent integration overview](./README.md)
- [Security and trust boundaries](./security-and-trust-boundaries.md)
- [Skills catalog and authoring contract](../../skills/README.md)
