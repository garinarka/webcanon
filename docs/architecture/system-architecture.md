# WebCanon System Architecture

- Status: Proposed
- Maturity: `planned` (architecture baseline; implementation pending)
- Scope: Repository-wide system architecture

## 1. Purpose

WebCanon is a modular, evidence-based knowledge system intended to help AI coding agents apply relevant web engineering guidance to a software project. It is not a general-purpose autonomous developer and does not itself prove that an application is secure, accessible, performant, or compliant.

The system separates reusable knowledge, governance metadata, project-specific composition, agent-facing packaging, and distribution tooling. This separation allows the knowledge base to evolve without binding it to one agent, installer, framework, or technology stack.

## 2. Architectural goals

1. **Evidence traceability:** substantive guidance can be traced to sources, versions, applicability, and review status.
2. **Version awareness:** technology-specific guidance is selected against detected project versions and verified compatibility.
3. **Modularity:** consumers load only relevant knowledge modules.
4. **Composability:** project profiles combine inherited and optional modules without copying their contents.
5. **Portability:** the canonical knowledge base remains independent from any one AI coding agent.
6. **Verifiability:** quality claims require explicit criteria and evidence.
7. **Maintainability:** changes are reviewable, versioned, and governed.

## 3. Logical architecture

The architecture is organized into these logical layers:

| Layer | Responsibility | Planned location |
|---|---|---|
| Knowledge foundation | Cross-cutting web engineering principles and standards | `core/` |
| Technology knowledge | Language, framework, library, database, and infrastructure guidance | `languages/`, `frameworks/`, `libraries/`, `databases/`, `infrastructure/` |
| Architecture and domain knowledge | Reusable architecture patterns and domain-specific constraints | `architecture-patterns/`, `specialized-domains/` |
| Governance and assurance | Source authority, version rules, conflict resolution, quality gates, evidence | `governance/`, `quality-assurance/`, `secure-engineering/` |
| Composition | Technology and project profiles that select modules | `profiles/` |
| Agent interface | Agent-specific instruction adapters and installable skill packages over canonical knowledge per ADR 0002 | `AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `skills/` |
| Distribution and tooling | Detection, resolution, packaging, validation, and installation tools | `packages/`, `tools/` |
| Documentation and evidence | `docs/` (architecture records, workflows, ADRs), `sources/` (curated source registry and references), and optional `research/` (empirical studies or benchmarks introduced only when warranted) | `docs/`, `sources/`, `research/` |

These locations are architectural boundaries, not a requirement to create every directory or file immediately. A directory should be introduced when it has meaningful content and an owner/responsibility; for example, `research/` remains an optional boundary not yet materialized, consistent with [ADR 0001](../decisions/0001-modular-monorepo.md).

## 4. High-level relationship

```mermaid
flowchart TB
    Sources[Authoritative sources and research] --> Governance[Source and version governance]
    Governance --> Knowledge[Canonical modular knowledge base]
    Governance -.->|Precedence and conflict rules| Resolve[Knowledge selection and conflict resolution]
    Knowledge --> Profiles[Composable project profiles]
    Knowledge --> Resolve
    Project[Target project] --> Detect[Technology and version detection]
    Detect --> Profiles
    Profiles --> Resolve
    Resolve --> Agent[Agent-facing instructions and skills]
    Agent --> Work[Plan, implement, test and review]
    Work --> Evidence[Verification evidence and findings]
    Evidence --> QA[Quality assurance control plane]
    QA -.->|Validated corrections via review| Knowledge
    QA -.->|Source review status and updates| Governance
```

The diagram describes intended information flow. Dashed arrows indicate governance rules applied at resolution time and human-reviewed feedback loops rather than direct automated mutation of canonical knowledge or external sources. It does not imply that the resolver, detector, or QA automation already exists.

## 5. Separation of concerns

### 5.1 Canonical knowledge

The knowledge base contains engineering guidance and its supporting metadata. It must not depend on a specific agent's private prompt format.

### 5.2 Governance

Governance determines which sources are acceptable, how versions are handled, how conflicts are resolved, and when content needs review. Governance rules apply to knowledge contributions and updates.

### 5.3 Profiles and resolution

Profiles declare the modules a project needs. A future resolver will combine inherited modules, optional capabilities, detected versions, and project-specific constraints as described in the [Knowledge Inheritance and Composition Model](./knowledge-inheritance.md). Profiles should reference modules rather than duplicate their content.

### 5.4 Agent integration

Agent-facing files and skills expose selected knowledge through supported conventions. The initial repository instruction adapters and their documented limitations are described in [AI Agent Integration](../agent-integration/README.md). Per [ADR 0002](../decisions/0002-canonical-knowledge-and-agent-adapters.md), they are adapters over the canonical knowledge, not an alternative source of truth.

### 5.5 Tooling

Tooling will automate repeatable operations such as technology detection, dependency resolution, package installation, metadata validation, and integrity checks. Automation must fail safely when detection is ambiguous or evidence is insufficient.

## 6. Data and control flow

1. Receive the task and explicit constraints, and request clarification when missing facts materially affect the outcome.
2. Inspect the target project and identify relevant manifests, lockfiles, configuration, and source structure.
3. Detect technologies and versions with confidence and evidence.
4. Classify the application domain and risk level to determine proportionate assurance depth.
5. Select or compose a project profile, or request clarification when the profile cannot be inferred safely.
6. Resolve inherited and optional knowledge modules.
7. Apply source, version, applicability, and conflict rules.
8. Produce an engineering plan with assumptions and unresolved risks.
9. Implement changes within the approved scope.
10. Run proportionate tests and quality checks.
11. Record findings, deviations, and verification evidence.
12. Capture validated knowledge gaps or corrections as recommendations; updates enter WebCanon's canonical knowledge base through normal human review, never by automatic mutation during target-project runs.

## 7. Architectural constraints

- No technology version may be assumed solely from a framework name.
- A profile must not silently override higher-level governance.
- Conflicting guidance must be surfaced and resolved using documented precedence and evidence.
- Agents must distinguish requirements, recommendations, examples, and optional practices.
- A citation alone does not prove implementation compliance.
- Generated or installed content must retain provenance and version information.
- External scripts must not be executed merely because a knowledge package was installed.
- Unsupported or unverified behavior must be labelled honestly.

## 8. Quality attributes

The architecture is intended to support:

- **Modifiability:** modular boundaries and explicit decisions.
- **Portability:** agent-neutral canonical knowledge.
- **Traceability:** links from guidance to sources and verification evidence.
- **Reliability:** deterministic resolution where inputs and rules are the same.
- **Security:** controlled execution, dependency integrity, and least privilege.
- **Usability:** progressive disclosure and project-relevant context.
- **Interoperability:** documented formats and adapters for supported agents.

These are design objectives, not verified product characteristics.

## 9. Open design questions

The following require implementation research and ADRs before they become binding technical choices:

- Canonical metadata schema and validation format.
- Exact module manifest and dependency declaration format.
- Resolver conflict precedence and deterministic ordering.
- Cross-dimensional (peer-module) conflict precedence alongside vertical inheritance.
- Multi-stack and monorepo target-project scoping (single composite context vs per-workspace sub-contexts).
- Version-range representation and end-of-life policy.
- Versioning strategy across canonical knowledge modules, profiles, skills, and CLI packages (unified vs independent versioning).
- Standalone skill snapshot packaging and deterministic generation strategy (the initial repository-aware workflow adapter model is recorded in ADR 0007).
- Adapter synchronization, provenance encoding, and drift-detection mechanism.
- CLI runtime, package manager support, and compatibility matrix.
- Evidence storage format and automated freshness thresholds.
- Licensing model for canonical knowledge modules, generated skills, and tooling.

## 10. Acceptance criteria for this architecture baseline

- Logical layers and responsibilities are documented.
- Canonical knowledge is distinguished from agent adapters and tooling.
- Intended flows and non-implemented components are explicitly labelled.
- Architectural constraints are testable or can be converted into governance rules.
- Open decisions are not presented as settled implementation facts.

## 11. Related documents

- [Knowledge Inheritance and Composition Model](./knowledge-inheritance.md)
- [AI Agent Execution Lifecycle](../workflows/agent-execution-lifecycle.md)
- [ADR 0001: Adopt a Modular Monorepo](../decisions/0001-modular-monorepo.md)
- [ADR 0002: Keep Canonical Knowledge Independent from Agent Adapters](../decisions/0002-canonical-knowledge-and-agent-adapters.md)
- [WebCanon README](../../README.md)
