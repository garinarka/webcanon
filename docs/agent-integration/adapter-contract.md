# Agent Adapter Contract

- Status: Proposed
- Maturity: `in-progress` (documented contract; automated drift checks pending)
- Scope: Responsibilities, content boundaries, discovery, and maintenance of agent-facing instruction adapters
- Last reviewed: 2027-01-02

## 1. Adapter responsibilities

An adapter translates repository or task context into a form an agent can discover. It may:
- identify the repository and its purpose;
- direct the agent to durable working agreements;
- point to relevant canonical architecture, governance, and knowledge documents;
- explain how to discover more specific instructions;
- state agent-specific limitations that are supported by current documentation.

It must not silently become the authoritative location for engineering standards, version-specific behavior, or domain requirements.

## 2. Content ownership

| Content | Canonical owner |
|---|---|
| Repository-wide working agreements | Root `AGENTS.md` |
| Agent-specific discovery/import behavior | Thin agent adapter and this integration documentation |
| Web engineering guidance | Relevant `core/`, `languages/`, `frameworks/`, `databases/`, `infrastructure/`, architecture, and domain modules |
| Source authority, licensing, and conflict handling | `governance/` and `sources/` |
| Quality and evidence requirements | `quality-assurance/` |
| Project-specific module selection | `profiles/` |

Do not duplicate canonical engineering guidance in multiple adapters. If an agent cannot follow a link or import another file, add only the minimum necessary summary and identify its canonical source.

## 3. Discovery and precedence

Agent products differ in:
- recognized filenames;
- global, repository, directory, and path-specific scopes;
- import or include syntax;
- instruction merge order;
- context limits;
- feature-specific support (chat, coding agent, code review, IDE, or CLI).

Use the [Agent Compatibility Matrix](./compatibility-matrix.md) as a dated snapshot, not a permanent guarantee. The agent's current official documentation and actual installed version control runtime behavior.

WebCanon defines no universal precedence algorithm across agents. If an agent loads multiple files, follow its documented behavior. Because multiple root adapters coexist (`AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`), agents recognizing more than one filename may load multiple adapters simultaneously, so adapters must remain concise and non-contradictory. If the resulting instructions conflict materially, surface the conflict rather than assuming that the last file or the most specific file always wins.

## 4. Instruction authoring principles

- Keep root instructions concise and durable; put detailed standards in canonical modules.
- State observable constraints and safe actions, not vague aspirations.
- Separate mandatory rules, recommendations, examples, and optional practices.
- Avoid embedding long command catalogs, generated inventories, or copied documentation.
- Do not invent build/test commands. Include commands only after checking the repository and, where appropriate, running them.
- Avoid nested instruction files unless a subdirectory has distinct ownership or constraints.
- Use relative links/imports only where the target agent documents support; validate their paths.
- Keep agent-specific adapters minimal and avoid incompatible copies of the same rule.

## 5. Update and drift workflow

When canonical guidance changes:
1. Identify which adapters reference or summarize the affected content.
2. Update canonical knowledge first.
3. Update only the adapters whose discovery or concise summaries are affected.
4. Check links, import paths, instruction size, and contradictory wording.
5. Record which agent surfaces were actually tested and which were only statically reviewed.
6. Do not claim an adapter is synchronized merely because its file exists.

A future generator or drift checker may automate deterministic checks, but neither is implemented by this contract.

## 6. Non-goals

This contract covers repository instruction adapters and does not define Agent Skills packaging (see [Agent Skills packaging strategy](./skills-packaging.md) and [ADR 0007](../decisions/0007-agent-skills-as-repo-aware-workflow-adapters.md)), executable scripts, package installation, MCP tool permissions, or a machine-readable adapter manifest. Those require separate designs and validation.
