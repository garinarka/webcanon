# WebCanon

An evidence-based, modular Web Engineering Knowledge System for AI coding agents.

WebCanon helps AI coding agents discover, resolve, and apply version-aware engineering knowledge when designing, implementing, testing, securing, and maintaining web applications.

## Project status

**Early development.** The repository structure, knowledge modules, governance controls, agent integrations, and validation tooling are being established incrementally. A capability is not considered verified merely because it is documented or planned.

## Core principles

- Evidence before assertion: engineering guidance must be traceable to authoritative sources or clearly identified empirical research.
- Version awareness: recommendations must match the technologies and versions actually used by a project.
- Modular composition: agents load only the knowledge relevant to the detected project context.
- Explicit governance: sources, conflicts, applicability, licensing, and review status are managed deliberately.
- Verifiable quality: quality and compliance claims require implementation evidence and appropriate checks.
- Risk-based rigor: assurance activities should be proportional to the system's risk and criticality.

## Knowledge model

Knowledge is organized through hierarchical inheritance:

`Global Core → Programming Language → Framework → Library / Ecosystem → Project Profile`

Project profiles compose relevant modules without duplicating inherited guidance.

## Planned capabilities

- Modular engineering knowledge base.
- Source registry, verification policy, and version governance.
- Quality assurance control plane with traceability and evidence tracking.
- Technology and version detection.
- Composable project profiles.
- Further Agent Skills packages using the open Agent Skills format.
- Initial distribution through the Vercel Skills CLI.
- A later custom npm CLI for detection, installation, updates, integrity checks, and audits.
- Automated documentation, metadata, link, and package validation.

## Repository map

The repository will be organized around the following areas as they are implemented:

- `core/` — cross-technology web engineering knowledge.
- `languages/`, `frameworks/`, and `libraries/` — technology-specific knowledge.
- `databases/` and `infrastructure/` — data and operational engineering.
- `architecture-patterns/` and `specialized-domains/` — reusable architectural and domain guidance.
- `governance/`, `quality-assurance/`, and `secure-engineering/` — engineering controls.
- `profiles/` — composable technology and project profiles.
- `AGENTS.md`, `GEMINI.md`, and `.github/copilot-instructions.md` — initial repository instruction adapters for supported agents.
- `docs/agent-integration/` — adapter contract, compatibility notes, and context trust boundaries.
- `skills/` — initial Agent Skills workflow adapters; see the catalog and packaging contract.
- `packages/` and `tools/` — future distribution and validation tooling.
- `docs/` and `sources/` — architecture records, workflows, and source references.

## Trust and maturity labels

Knowledge and capabilities must use explicit maturity states such as:

- `planned` — intended but not implemented.
- `in-progress` — implementation or research is underway.
- `verified` — checked against stated criteria with recorded evidence.
- `needs-review` — existing material requires revalidation.

These labels describe actual project state; they must not be used as promotional claims.

## Contributing

Contribution and source-governance requirements will be documented as the project foundation is established. Until then, changes should preserve traceability, cite relevant sources, and avoid unsupported claims.

## License

No license has been selected yet. Unless and until a license is added, the repository should not be treated as granting permission to reuse, redistribute, or create derivative works from its contents.
