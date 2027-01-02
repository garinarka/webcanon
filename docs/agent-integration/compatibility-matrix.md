# Agent Instruction Compatibility Matrix

- Status: Proposed
- Maturity: `in-progress` (official documentation reviewed; runtime testing pending)
- Scope: Repository instruction discovery for selected AI coding agents
- Last reviewed: 2027-01-02

## 1. Interpretation

This matrix records documented instruction-file mechanisms, not a promise that every agent surface loads every file. Support can differ by product version, client, IDE, CLI, task type, feature flag, and user configuration.

**Documented** means the behavior is described by the linked official product documentation. **Runtime-tested** requires a reproducible test with a named product version and observed result. No runtime-tested claims are made in this initial matrix.

## 2. Initial coverage

| Agent / surface | Repository instruction mechanism | Documented behavior | WebCanon adapter | Status |
|---|---|---|---|---|
| OpenAI Codex | `AGENTS.md`; optional `AGENTS.override.md` and configured fallback filenames | Global and project instruction discovery; project files are collected from repository root toward the working directory, with more specific files later in the merged context | Root `AGENTS.md` | Documented; runtime test pending |
| Gemini CLI | `GEMINI.md` by default; configurable context filenames | Global, workspace/ancestor, and just-in-time context discovery; supports `@file` imports | Root `GEMINI.md` imports `AGENTS.md` | Documented; runtime test pending |
| GitHub Copilot | `.github/copilot-instructions.md`; path-specific `.github/instructions/*.instructions.md`; supported agent instruction files including `AGENTS.md` | Repository-wide and path-specific instructions; agent instruction support and precedence vary by GitHub feature and client | `.github/copilot-instructions.md` plus root `AGENTS.md` | Documented; runtime test pending |

## 3. Important differences

### OpenAI Codex

Codex documents layered discovery from global and repository context. Project instructions are collected from the repository root down to the current working directory. `AGENTS.override.md` can replace the ordinary file at a directory level; configured fallback filenames are optional. The documented default project-instruction size limit is 32 KiB, but users can configure it.

Do not assume another agent uses Codex's merge or override rules.

### Gemini CLI

Gemini CLI uses `GEMINI.md` by default and supports a hierarchical context model, just-in-time discovery, and `@file` imports. Its `context.fileName` setting can be configured to use other filenames, including `AGENTS.md`.

The WebCanon adapter uses the documented import mechanism so the shared repository rules are not copied into a second full instruction file.

### GitHub Copilot

GitHub documents repository-wide `.github/copilot-instructions.md`, path-specific instruction files, and agent instruction files such as `AGENTS.md`. Support varies by feature and client. Copilot code review can also depend on the user's setting for repository custom instructions.

Do not infer that GitHub.com, VS Code, Visual Studio, JetBrains, Xcode, and every Copilot agent surface behave identically.

## 4. Not assessed in this phase

Claude Code, Cursor, Windsurf, Cline, Antigravity, and other agents are not included in this initial compatibility claim. They may be considered in a later review after their current official discovery behavior and actual test environments are established.

Agent Skills format compatibility is a separate concern and belongs to the packaging phase; support for an instruction file does not prove support for Agent Skills features.

## 5. Verification requirements for future claims

A runtime compatibility record should include:
- agent product and exact version/build;
- client/surface and operating system where relevant;
- repository fixture and exact instruction files;
- working directory and nested-file arrangement;
- expected and observed loaded context;
- test procedure, output, and date;
- configuration, feature flags, and known limitations.

At minimum, test that the root adapter is loaded, that nested instructions follow the product's documented scope, that imports resolve, and that unrelated instructions are not accidentally included.

## 6. References

- [SRC-OPENAI-CODEX-AGENTS](../../sources/registry.md#src-openai-codex-agents)
- [SRC-GOOGLE-GEMINI-CLI-CONTEXT](../../sources/registry.md#src-google-gemini-cli-context)
- [SRC-GITHUB-COPILOT-INSTRUCTIONS](../../sources/registry.md#src-github-copilot-instructions)
- [Agent adapter contract](./adapter-contract.md)
