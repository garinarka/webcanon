# PHP Verification Guidance

- Status: Proposed
- Maturity: `in-progress` (baseline verification practices documented; executable checks and version matrix pending)
- Scope: Reproducible validation of PHP language and runtime assumptions
- Last reviewed: 2027-01-02

## 1. Verification objective

Verification should establish bounded claims about a particular PHP source revision, interpreter, SAPI, extension set, configuration, and test environment. A successful check on one runtime does not establish compatibility with all PHP versions or deployment environments.

## 2. Minimum verification workflow

For a PHP project, select checks proportionate to risk and project scope:

1. **Identify runtime:** record PHP version, SAPI, loaded extensions, and relevant configuration.
2. **Syntax validation:** run `php -l` on changed PHP files or an appropriate project-wide syntax check.
3. **Automated tests:** run the project's test suite on the declared minimum PHP version and intended production version.
4. **Static analysis:** use a maintained analyzer if the project adopts one; configure it for the project's PHP target and dependency set.
5. **Integration checks:** exercise database, filesystem, network, session, queue, and web-SAPI behavior where applicable.
6. **Migration checks:** review official migration guides and deprecations when changing PHP minor versions.
7. **Evidence recording:** capture commit, interpreter version, SAPI, extensions, commands, environment, results, and limitations.

A syntax check does not execute code paths. Unit tests do not prove every integration path. Static analysis does not prove runtime behavior. A CLI test does not prove PHP-FPM configuration or web request behavior.

## 3. Version matrix

The project's declared compatibility range should drive the test matrix. At minimum, test the lowest supported PHP version and the primary deployment version. Add other supported versions where compatibility is claimed or where risk warrants it.

Do not test only the latest release and then claim support for older branches. Do not test an unsupported end-of-life version and present that as a supported deployment target without explicitly recording the exception and its risk.

## 4. Environment parity

Record differences between local, CI, staging, and production environments that can affect behavior:

- PHP patch and minor version;
- SAPI and process model;
- loaded extensions and extension versions;
- relevant `php.ini` settings;
- operating system and architecture;
- environment variables and filesystem permissions;
- external services and network constraints.

Avoid collecting secrets or production personal data in verification artifacts. Redact environment output before sharing logs.

## 5. Tooling boundaries

Tools such as Composer, PHPUnit, PHPStan, Psalm, infection/mutation testing tools, and coding-standard checkers are external ecosystem tools, not PHP language features. Their versions, configuration, compatibility, and maintenance status must be documented in their own modules or project profile.

Do not prescribe one toolchain as universally mandatory. Select tools according to the project, risk, team workflow, and available evidence.

## 6. Evidence and claims

Use the [Verification Evidence Policy](../../quality-assurance/verification-evidence-policy.md) to record evidence quality, scope, validity, and limitations. Use the [QA Control Plane](../../quality-assurance/README.md) and [compliance claims policy](../../quality-assurance/compliance-claims-policy.md) for quality or compliance statements.

A claim such as "supports PHP 8.3–8.6" should be backed by a documented compatibility target and reproducible tests or other appropriate evidence across that range. A declared version constraint alone is not proof that the code works on every version in the range.

## 7. References

- [SRC-PHP-MANUAL](../../sources/registry.md#src-php-manual)
- [SRC-PHP-SUPPORTED-VERSIONS](../../sources/registry.md#src-php-supported-versions)
- [SRC-PHP-RELEASES](../../sources/registry.md#src-php-releases)
- [SRC-PHP-86-MIGRATION](../../sources/registry.md#src-php-86-migration)
- [Verification Evidence Policy](../../quality-assurance/verification-evidence-policy.md)
- [Risk-based quality gates](../../quality-assurance/risk-based-quality-gates.md)
