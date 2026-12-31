# WebCanon System Architecture

- Status: Proposed
- Maturity: Architecture baseline; implementation pending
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
| Agent interface | Agent instructions and installable skill packages | `AGENTS.md`, `skills/` |
| Distribution and tooling | Detection, resolution, packaging, validation, and installation tools | `packages/`, `tools/` |
| Documentation and evidence | Architecture decisions, workflows, source registry, research notes | `docs/`, `sources/`, `research/` |

These locations are architectural boundaries, not a requirement to create every directory immediately. A directory should be introduced when it has meaningful content and an owner/responsibility.

## 4. High-level relationship

```mermaid
flowchart TB
    Sources[Authoritative sources and research] --> Governance[Source and version governance]
    Governance --> Knowledge[Canonical modular knowledge base]
    Knowledge --> Profiles[Composable project profiles]
    Project[Target project] --> Detect[Technology and version detection]
    Detect --> Profiles
    Profiles --> Resolve[Knowledge selection and conflict resolution]
    Resolve --> Agent[Agent-facing instructions and skills]
    Agent --> Work[Plan, implement, test and review]
    Work --> Evidence[Verification evidence and findings]
    Evidence --> QA[Quality assurance control plane]
    QA --> Knowledge
    QA --> Sources
```

The diagram describes intended information flow. It does not imply that the resolver, detector, or QA automation already exists.

## 5. Separation of concerns

### 5.1 Canonical knowledge

The knowledge base contains engineering guidance and its supporting metadata. It must not depend on a specific agent's private prompt format.

### 5.2 Governance

Governance determines which sources are acceptable, how versions are handled, how conflicts are resolved, and when content needs review. Governance rules apply to knowledge contributions and updates.

### 5.3 Profiles and resolution

Profiles declare the modules a project needs. A future resolver will combine inherited modules, optional capabilities, detected versions, and project-specific constraints. Profiles should reference modules rather than duplicate their content.

### 5.4 Agent integration

Agent-facing files and skills expose selected knowledge through supported conventions. They are adapters over the canonical knowledge, not an alternative source of truth.

### 5.5 Tooling

Tooling will automate repeatable operations such as technology detection, dependency resolution, package installation, metadata validation, and integrity checks. Automation must fail safely when detection is ambiguous or evidence is insufficient.

## 6. Data and control flow

1. Inspect the target project and identify relevant manifests, lockfiles, configuration, and source structure.
2. Detect technologies and versions with confidence and evidence.
3. Select a project profile or request clarification when the profile cannot be inferred safely.
4. Resolve inherited and optional knowledge modules.
5. Apply source, version, applicability, and conflict rules.
6. Produce an engineering plan with assumptions and unresolved risks.
7. Implement changes within the approved scope.
8. Run proportionate tests and quality checks.
9. Record findings, deviations, and verification evidence.
10. Feed validated corrections back into the knowledge base through normal review.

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
- Version-range representation and end-of-life policy.
- Skill packaging layout and generation strategy.
- CLI runtime, package manager support, and compatibility matrix.
- Evidence storage format and automated freshness thresholds.

## 10. Acceptance criteria for this architecture baseline

- Logical layers and responsibilities are documented.
- Canonical knowledge is distinguished from agent adapters and tooling.
- Intended flows and non-implemented components are explicitly labelled.
- Architectural constraints are testable or can be converted into governance rules.
- Open decisions are not presented as settled implementation facts.
