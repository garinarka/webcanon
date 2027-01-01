# Quality Model and Standard Selection

- Status: Proposed
- Maturity: `planned` (policy baseline documented; automated selection pending)
- Scope: Project-tailored quality attribute modeling and reference standard selection
- Last reviewed: 2027-01-02

## 1. Purpose

This document defines how a project selects quality attributes and reference standards without treating any one framework as a universal checklist. Select only the models and criteria that fit the product, stakeholders, risks, jurisdiction, and lifecycle.

## 2. Quality attributes as a project-specific model

ISO/IEC 25010:2023 defines a product quality model with nine characteristics. WebCanon uses these as a vocabulary for discovering and organizing quality concerns, not as a requirement that every project optimize every characteristic equally.

| Characteristic | Example questions for a web product |
|---|---|
| Functional suitability | Does the product provide the functions users and stakeholders need, with correct results? |
| Performance efficiency | Are response time, resource use, and capacity adequate under expected conditions? |
| Compatibility | Does it coexist and exchange information with required systems and environments? |
| Interaction capability | Can intended users understand, learn, and operate the product effectively and accessibly? |
| Reliability | Does it perform consistently and recover appropriately under stated conditions? |
| Security | Does it protect information, functions, and assets against relevant threats? |
| Maintainability | Can teams analyze, modify, test, and evolve it safely? |
| Flexibility | Can it adapt, scale, install, or be replaced across intended contexts? |
| Safety | Can it avoid unacceptable harm to people, property, or the environment where relevant? |

The exact subcharacteristics and normative wording belong to the licensed standard. This table is an original, high-level interpretation; it is not a reproduction or a substitute for the standard. Note also that ISO/IEC 25010:2023 defines the *product quality model* (separate from quality-in-use models in the SQuaRE series), so web teams evaluating real-user outcomes should complement product quality with empirical usability and operational evidence where relevant.

## 3. Select criteria from context

Before selecting a standard or quality target, record:

- Product purpose, users, stakeholders, and operating environment.
- Data types, sensitivity, retention, and processing locations.
- External exposure, trust boundaries, and likely threat actors.
- Business impact of failure, including financial, operational, legal, safety, and reputational impact.
- Applicable jurisdictions, laws, contracts, policies, and sector obligations.
- Supported browsers, devices, assistive technologies, integrations, and deployment environments.
- Project stage, change scope, reversibility, and operational maturity.

Do not infer legal obligations from a standard's existence. Confirm applicability and adoption requirements separately.

## 4. Reference selection matrix

| Concern | Useful reference | Role and limitation |
|---|---|---|
| Product quality attributes | ISO/IEC 25010:2023 | Quality vocabulary and product quality model; not a ready-made project acceptance checklist |
| Requirements engineering | ISO/IEC/IEEE 29148:2018; monitor DIS edition 3 | Requirements processes and information items; Edition 3 DIS is under development and is not a published replacement |
| Architecture description | ISO/IEC/IEEE 42010:2022 | Structure and expression of architecture descriptions; does not prescribe an architecture or design method |
| Software testing | ISO/IEC/IEEE 29119 series | General concepts, processes, documentation, and test design techniques; select relevant parts |
| Web accessibility | WCAG 2.2 | Success criteria for web content; determine applicable conformance level and scope |
| Secure software development | NIST SP 800-218 SSDF 1.1 | Recommended secure development practices; not automatically a legal mandate; SP 800-218 Rev. 1 (SSDF 1.2) draft is under development and not yet a published replacement |
| Web application security verification | OWASP ASVS 5.0.0 | Testable security verification requirements; select level and requirements based on risk |
| Protocol and API contracts | Relevant IETF RFCs and OpenAPI Specification version | Protocol semantics and API description/validation; use the exact applicable version |
| Empirical usability and performance | Reproducible studies, usability testing, field measurements, and platform documentation | Context-bound evidence; disclose method, population, environment, and limitations |

## 5. Selection rules

1. Prefer primary sources for claims within their remit, following the [Source Authority Matrix](../governance/source-authority-matrix.md).
2. Record exact edition, publication status, access date, applicability, and reuse constraints.
3. Distinguish mandatory requirements from recommendations, informative examples, and local targets.
4. Prefer a small, explicit set of criteria with verification methods over a large unprioritized standards catalogue.
5. Map each selected criterion to a requirement or recorded rationale.
6. Do not claim certification, conformance, or legal compliance merely because a standard is referenced.
7. If the project version, jurisdiction, or standard status is uncertain, record the uncertainty and block claims that depend on it.

## 6. Tailoring and proportionality

A brochure website and a payment platform should not have identical assurance plans. A small project may use a lightweight requirements list, manual accessibility checks, smoke tests, and dependency review. A high-impact service may need threat modeling, security verification, resilience testing, independent review, operational readiness, and formal evidence retention.

Tailoring changes the depth and method of assurance, not applicable legal, contractual, or safety obligations.

## 7. Related documents

- [QA Control Plane](./README.md)
- [Requirements traceability](./requirements-traceability.md)
- [Risk-based quality gates](./risk-based-quality-gates.md)
- [Compliance claims policy](./compliance-claims-policy.md)
- [Source authority matrix](../governance/source-authority-matrix.md)
- [ADR 0004](../docs/decisions/0004-risk-based-quality-assurance-control-plane.md)
- [Source registry](../sources/registry.md)
