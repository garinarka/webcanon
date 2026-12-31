# AI Agent Execution Lifecycle

- Status: Proposed
- Maturity: Workflow specification; automation pending

## 1. Purpose

This workflow describes how an AI coding agent should use WebCanon when working on an existing or new web application. It is designed to reduce unsupported assumptions and make implementation decisions reviewable.

## 2. Lifecycle

```mermaid
flowchart TD
    A[Receive task and constraints] --> B[Inspect repository]
    B --> C[Detect technologies and versions]
    C --> D[Identify application domain and risk]
    D --> E[Resolve applicable knowledge]
    E --> F[Verify sources and applicability]
    F --> G[Create implementation plan]
    G --> H[Implement scoped changes]
    H --> I[Run tests and quality checks]
    I --> J{Acceptance criteria met?}
    J -- No --> K[Fix, document limitation, or request decision]
    K --> H
    J -- Yes --> L[Summarize changes and evidence]
    L --> M[Record deviations and follow-up risks]
```

## 3. Required stages

### Stage 1 — Task and constraint discovery

Extract the requested outcome, explicit constraints, non-goals, acceptance criteria, and any security, privacy, legal, or operational implications. Ask a focused question when a missing fact materially changes the solution.

### Stage 2 — Repository inspection

Inspect relevant source files, manifests, lockfiles, configuration, tests, and existing conventions before proposing changes. Do not overwrite existing architecture based on assumptions.

### Stage 3 — Technology detection

Identify languages, frameworks, libraries, databases, runtimes, package managers, and deployment targets. Record evidence and confidence. Treat conflicting or missing evidence as unknown.

### Stage 4 — Domain and risk classification

Identify the application domain and the impact of failure. Use risk to determine the depth of security, testing, privacy, reliability, and review activities. Do not apply heavyweight controls without a reason, and do not omit critical controls for high-impact systems.

### Stage 5 — Knowledge resolution

Load Global Core and applicable technology, ecosystem, infrastructure, architecture, and domain modules. Apply version and source governance. Keep a record of selected modules and important exclusions.

### Stage 6 — Evidence verification

Prefer official, version-matched documentation for normative behavior and vendor-specific APIs. Use standards bodies for standards, and clearly label secondary explanations or empirical research. Check that sources are relevant to the installed version.

### Stage 7 — Planning

Produce a scoped plan containing:
- intended changes and affected areas;
- assumptions and unresolved questions;
- relevant requirements and risks;
- implementation approach;
- tests and verification steps;
- expected deliverables.

### Stage 8 — Implementation

Follow existing project conventions unless there is a justified reason to change them. Make small, reviewable changes. Protect secrets, validate untrusted input, and avoid unrelated refactors.

### Stage 9 — Verification

Run checks appropriate to the project and change. Examples include unit/integration/E2E tests, type checks, linters, accessibility checks, dependency audits, security tests, and performance measurements. Record commands, outcomes, and limitations where possible.

### Stage 10 — Reporting

Summarize what changed, what was verified, what was not verified, known risks, and any deviations from guidance. Never report a check as passed if it was not run or its result was not observed.

## 4. Execution rules

- Read before editing.
- Do not infer installed versions from current online documentation.
- Do not treat a generated plan as implementation evidence.
- Do not claim standards compliance based on a checklist alone.
- Preserve user scope and ask before destructive or high-impact changes.
- Prefer minimal, reversible changes.
- Separate confirmed facts from assumptions.
- If a required tool or environment is unavailable, state the limitation and provide an appropriate next step.

## 5. Evidence record (conceptual)

A verification record should capture:
- requirement or quality concern;
- applicable source/standard and version;
- project component or change under review;
- verification method and tool/version;
- observed result and timestamp;
- reviewer or execution context;
- limitations and follow-up action.

The concrete evidence schema is deferred to the Quality Assurance and Governance phases.

## 6. Acceptance criteria

- Each stage has a clear purpose and expected output.
- Technology and version detection is evidence-based.
- Knowledge selection is explainable.
- Implementation and verification are separate activities.
- Reporting distinguishes passed, failed, skipped, and unavailable checks.
