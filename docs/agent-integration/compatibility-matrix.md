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
| GitHub Copilot | `.github/copilot-instructions.md`; path-specific `.github/instructions/**/*.instructions.md` (`applyTo`, optional `excludeAgent`); supported agent instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and `REVIEW.md` for GitHub.com code review) | Repository-wide and path-specific instructions; agent instruction support and precedence vary by GitHub feature and client | `.github/copilot-instructions.md` plus root `AGENTS.md` (and `GEMINI.md` present in root; Copilot does not document expanding `@file` imports) | Documented; runtime test pending |

## 3. Important differences

### OpenAI Codex

Codex builds its instruction chain once per run (in the TUI, once per launched session), starting from global scope in `CODEX_HOME` (default `~/.codex`) and walking the project from the repository root (typically the Git root) down to the current working directory. At each level it loads at most one non-empty file in order `AGENTS.override.md`, then `AGENTS.md`, then any configured `project_doc_fallback_filenames`. Discovered files are concatenated from root down separated by blank lines, so files closer to the working directory appear later and override earlier guidance. The default `project_doc_max_bytes` limit is 32 KiB across the combined chain; Codex stops adding files once that limit is reached, which can truncate nested instructions unless the limit is raised or files are split.

Do not assume another agent uses Codex's merge, override, or byte-limit rules.

### Gemini CLI

Gemini CLI uses `GEMINI.md` by default and concatenates context files in order: global (`~/.gemini/GEMINI.md`), workspace and ancestor directories, and just-in-time (JIT) files scanned when a tool accesses a file or directory up to a trusted root. It exposes `/memory show` and `/memory reload` to inspect and refresh loaded context.

Per the Memory Import Processor documentation, `@file` imports support relative and absolute paths, nested imports up to a configurable maximum depth (default 5), circular-import detection, `validateImportPath` allowed-directory checks, and ignoring `@` directives inside Markdown code blocks and inline code spans. Gemini CLI does not document a fixed byte cap analogous to Codex's `project_doc_max_bytes`; context remains bounded by the model's context window.

The WebCanon adapter uses the documented import mechanism so the shared repository rules are not copied into a second full instruction file. If a user configures `context.fileName` to include both `AGENTS.md` and `GEMINI.md`, `AGENTS.md` could be loaded both directly and via `@./AGENTS.md` in `GEMINI.md`.

### GitHub Copilot

GitHub documents repository-wide `.github/copilot-instructions.md`, recursive path-specific `.github/instructions/**/*.instructions.md` files (using YAML frontmatter with `applyTo` globs and optional `excludeAgent` values `"code-review"` or `"cloud-agent"`), and agent instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, plus `REVIEW.md` for GitHub.com code review).

Support varies by client and feature:
- **GitHub.com Chat:** supports personal, repository-wide, and organization instructions, but not path-specific or agent instruction files.
- **Visual Studio Code Chat:** supports repository-wide, path-specific, and `AGENTS.md` (not `CLAUDE.md` or `GEMINI.md`).
- **Visual Studio:** supports repository-wide and path-specific instructions in Chat, and repository-wide instructions in code review.
- **JetBrains IDEs & Xcode:** support repository-wide and path-specific instructions in Chat and code review; cloud agent adds agent instruction files.
- **Eclipse:** supports repository-wide instructions in Chat; code review currently does not support custom instructions; cloud agent adds path-specific and agent instruction files.
- **Copilot cloud agent, GitHub.com code review, and Copilot CLI:** support repository-wide, path-specific, and agent instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, plus `REVIEW.md` for GitHub.com code review; Copilot CLI also supports `~/.copilot/` personal instruction files).

Precedence also differs by surface: most clients (including Visual Studio Code, Visual Studio, and Copilot CLI) combine applicable files without defining a general precedence order. On GitHub.com Chat, precedence from highest to lowest is personal instructions, then repository custom instructions (path-specific, then repository-wide `.github/copilot-instructions.md`, then agent instructions), then organization instructions. For nested `AGENTS.md` files, the nearest file in the directory tree takes precedence.

For Copilot code review on GitHub.com, custom instructions are enabled by default and toggled in **repository settings** (Settings → Copilot → Code review → "Use custom instructions when reviewing pull requests"), not solely as a personal setting. When reviewing a pull request, Copilot reads repository custom instructions, agent instructions, and agent skills from the **pull request head branch**, not the base branch.

On Copilot surfaces that read both `.github/copilot-instructions.md` and root agent files (`AGENTS.md`, `GEMINI.md`), multiple WebCanon root adapters can be loaded together; Copilot does not document expanding Gemini CLI's `@./AGENTS.md` import directive. GitHub does not publish a fixed byte cap like Codex's `project_doc_max_bytes`, but recommends short, self-contained statements and cautions that oversized or external-reference-heavy instructions degrade quality.

Do not infer that GitHub.com, VS Code, Visual Studio, JetBrains, Xcode, Eclipse, Copilot CLI, and every Copilot agent surface behave identically.

## 4. Not assessed in this phase

Claude Code, Cursor, Windsurf, Cline, Antigravity, and other agents are not included in this initial compatibility claim. They may be considered in a later review after their current official discovery behavior and actual test environments are established.

Agent Skills format compatibility is tracked separately in [Agent Skills packaging strategy](./skills-packaging.md) and the [skills catalog](../../skills/README.md); support for a repository instruction file does not prove support for Agent Skills discovery, activation, or resource loading, which remain runtime-untested.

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
- [SRC-GOOGLE-GEMINI-CLI-MEMPORT](../../sources/registry.md#src-google-gemini-cli-memport)
- [SRC-GITHUB-COPILOT-INSTRUCTIONS](../../sources/registry.md#src-github-copilot-instructions)
- [SRC-GITHUB-COPILOT-CUSTOM-INSTRUCTIONS](../../sources/registry.md#src-github-copilot-custom-instructions)
- [SRC-GITHUB-COPILOT-INSTRUCTIONS-SUPPORT](../../sources/registry.md#src-github-copilot-instructions-support)
- [Agent adapter contract](./adapter-contract.md)
