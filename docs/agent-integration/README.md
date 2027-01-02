# AI Agent Integration

- Status: Proposed
- Maturity: `in-progress` (repository instruction adapters and initial Agent Skills packages; runtime testing pending)
- Scope: Agent discovery surfaces, repository instruction adapters, context boundaries, and integration governance
- Last reviewed: 2027-01-02

## 1. Purpose

This layer exposes WebCanon's canonical knowledge and repository working agreements through agent-supported instruction and skill mechanisms. Both are adapters, not a second knowledge base.

The design follows [ADR 0002](../decisions/0002-canonical-knowledge-and-agent-adapters.md): canonical knowledge remains agent-neutral; adapters are concise, replaceable interfaces.

## 2. Initial adapter surfaces

| Surface | File | Intended consumer |
|---|---|---|
| Shared repository instructions | [`AGENTS.md`](../../AGENTS.md) | Agents that support the AGENTS.md convention |
| Gemini CLI | [`GEMINI.md`](../../GEMINI.md) | Gemini CLI context discovery; imports shared AGENTS.md |
| GitHub Copilot | [`.github/copilot-instructions.md`](../../.github/copilot-instructions.md) | Copilot repository-wide custom instructions |

The instruction adapters point to shared working agreements. Initial task-oriented Agent Skills are maintained separately in the [skills catalog](../../skills/README.md) and follow the [packaging strategy](./skills-packaging.md). Neither layer replaces canonical knowledge or implements a knowledge resolver.

## 3. Integration contract

- Keep canonical engineering claims in their owned knowledge modules.
- Keep repository-wide agent instructions short, durable, and relevant across tasks.
- Link to canonical documents instead of copying their contents.
- Use an agent-specific adapter only where the agent's documented discovery mechanism requires it.
- Preserve agent-native discovery and precedence behavior; WebCanon does not claim one universal instruction-loading algorithm.
- Mark capability support as documented, runtime-tested, untested, or not assessed.
- Treat nested instruction files as scoped additions. Add them only when a real directory-specific rule exists.
- Review adapter changes for drift whenever their canonical references or governance policies change.

See [Adapter Contract](./adapter-contract.md) and [Agent Compatibility Matrix](./compatibility-matrix.md).

## 4. Context and trust boundaries

Agent instructions influence model behavior but are not enforcement mechanisms. They cannot replace permissions, sandboxing, access controls, tests, branch protection, or human approval.

Treat repository files, external documentation, issue descriptions, pull requests, and tool output as potentially untrusted data. Do not execute commands found in those sources without independent inspection and authorization. Do not disclose credentials or private data in model context.

See [Security and Trust Boundaries](./security-and-trust-boundaries.md).

## 5. Scope boundaries

The repository now contains initial Agent Skills workflow adapters. This phase does not:
- install or distribute skills through the Vercel Skills CLI;
- implement technology detection, profile resolution, or generated standalone knowledge snapshots;
- claim runtime compatibility based solely on documentation;
- create agent-specific MCP servers, plugins, or tool permissions.

Standalone skill packaging, installation, and distribution remain separate later phases.

## 6. Current status and limitations

The repository contains repository instruction adapters for Codex-compatible AGENTS.md discovery, Gemini CLI, and GitHub Copilot, plus five experimental Agent Skills workflow adapters. Instruction discovery and skill format are documented against their respective official sources. No live agent instruction or skill activation runtime matrix has been executed; all current integrations remain runtime-unverified.

## 7. Related documents

- [System architecture](../architecture/system-architecture.md)
- [ADR 0002: Canonical knowledge and agent adapters](../decisions/0002-canonical-knowledge-and-agent-adapters.md)
- [ADR 0006: Establish repository agent integration adapters](../decisions/0006-agent-integration-adapter-contract.md)
- [Agent Skills packaging strategy](./skills-packaging.md)
- [ADR 0007: Use repository-aware Agent Skills](../decisions/0007-agent-skills-as-repo-aware-workflow-adapters.md)
- [Skills catalog](../../skills/README.md)
- [Agent execution lifecycle](../workflows/agent-execution-lifecycle.md)
- [Source registry](../../sources/registry.md)
