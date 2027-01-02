# Web Security Foundations

- Status: Proposed
- Maturity: `in-progress` (cross-cutting baseline documented; threat modeling and control catalogs pending)
- Scope: Technology-neutral secure design principles for web applications
- Last reviewed: 2027-01-02

## 1. Purpose

Security is a system property shaped by architecture, implementation, configuration, operations, and user behavior. It cannot be established by one scanner, framework, checklist, or coding convention.

Use the OWASP Top 10:2025 as an awareness resource for prominent web application risk areas, not as a complete security standard or proof of security. Use a more detailed verification baseline such as OWASP ASVS 5.0.0 alongside secure software development lifecycle practices such as NIST SP 800-218 (SSDF 1.1) where project risk and assurance needs justify them, together with applicable law, contracts, and threat-specific requirements.

## 2. Baseline principles

- Identify assets, trust boundaries, actors, entry points, and abuse cases before selecting controls.
- Apply least privilege to users, services, credentials, and infrastructure.
- Distinguish **authentication** (verifying identity) from **authorization** (enforcing function-, object-, and tenant-level access checks on the server for every protected request); hiding a control in the UI is not access control.
- Validate untrusted input and encode output for its actual context; validation and encoding solve different problems.
- Use parameterized database operations and safe APIs rather than constructing executable queries or commands from untrusted strings.
- Protect credentials and secrets from source control, logs, client bundles, and unnecessary exposure.
- Use secure session, authentication, and recovery designs appropriate to the threat model. Set cookie attributes deliberately (`Secure`, `HttpOnly`, and appropriate `SameSite`), rotate or invalidate sessions on authentication state or privilege changes, and protect cookie-authenticated state changes against CSRF.
- Configure transport security, browser security policies, and cross-origin behavior deliberately.
- Handle errors and exceptional conditions safely: fail closed rather than failing open, and avoid exposing stack traces or internal state to untrusted callers.
- Minimize collection, retention, and exposure of personal and sensitive data.
- Keep dependencies, build systems, deployment configuration, and update processes within the security review scope, including provenance and integrity practices such as lockfiles, vetted sources, and advisory review.
- Log security-relevant events without leaking secrets or unnecessary personal data.
- Plan for vulnerability handling, patching, backups, incident response, and recovery.

## 3. Threat-aware decisions

Security controls should address identified threats and realistic abuse cases. A generic recommendation may be insufficient or excessive depending on data sensitivity, exposure, tenant boundaries, transaction value, and consequences of failure. Record assumptions and residual risks; escalate unresolved high-impact decisions.

## 4. Verification

Select checks according to the risk model: code review, dependency and secret scanning, static/dynamic testing, authorization tests, configuration review, penetration testing, and independent assessment where warranted. Record tool versions, scope, exclusions, findings, and retest evidence.

A clean scan does not prove absence of vulnerabilities. A Top 10 checklist does not establish conformance to ASVS. Any OWASP ASVS conformance claim must identify the selected version and level/scope and assess every applicable requirement with exceptions disclosed. Do not make broad claims such as "fully secure" or "OWASP certified."

## 5. Boundaries

Detailed secure coding, identity, cryptography, privacy engineering, threat modeling, cloud hardening, and incident response guidance will be developed in dedicated modules. This baseline does not replace specialist security review for high-impact systems.

## 6. References

- [SRC-OWASP-TOP10-2025](../../sources/registry.md#src-owasp-top10-2025)
- [SRC-OWASP-ASVS-5.0.0](../../sources/registry.md#src-owasp-asvs-500)
- [SRC-NIST-SP800-218-1.1](../../sources/registry.md#src-nist-sp800-218-11)
- [QA risk-based quality gates](../../quality-assurance/risk-based-quality-gates.md)
- [QA compliance claims policy](../../quality-assurance/compliance-claims-policy.md)
