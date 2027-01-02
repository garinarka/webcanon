# PHP Runtime and Versioning

- Status: Proposed
- Maturity: `in-progress` (initial lifecycle and runtime guidance; deployment-specific coverage pending)
- Scope: PHP release lifecycle, runtime identification, and execution environments
- Last reviewed: 2027-01-02

## 1. Resolve the version and runtime

PHP behavior depends on the interpreter version, build, loaded extensions, configuration, and Server API (SAPI). Before applying version-sensitive guidance, identify the actual execution environment.

Useful inspection commands include:

```sh
php -v
php --ini
php -m
php -i
```

- `php -v` reports the PHP CLI interpreter version.
- `php --ini` reports configuration files loaded by that CLI process.
- `php -m` lists extensions loaded by that CLI process.
- `php -i` prints detailed CLI runtime configuration; treat output as environment-sensitive and avoid publishing secrets or sensitive paths.

These commands inspect the CLI runtime. They do not prove that PHP-FPM, Apache's PHP module, CGI, or another web SAPI uses the same binary, configuration, or extension set. Inspect the actual web-serving runtime through a controlled administrative diagnostic method; do not expose a public `phpinfo()` endpoint in production.

## 2. Support lifecycle snapshot

The PHP project describes two years of active support followed by two years of security-only support, then end of life. The exact dates are branch-specific and may change only through official project policy or announcements. This table records the official schedule checked on 2027-01-02.

| Branch | Initial release | Active support until | Security support until | State on 2027-01-02 |
|---|---|---|---|---|
| 8.3 | 23 Nov 2023 | 31 Dec 2025 | 31 Dec 2027 | Security-only |
| 8.4 | 21 Nov 2024 | 31 Dec 2026 | 31 Dec 2028 | Security-only |
| 8.5 | 20 Nov 2025 | 31 Dec 2027 | 31 Dec 2029 | Active |
| 8.6 | 19 Nov 2026 | 31 Dec 2028 | 31 Dec 2030 | Active |

PHP 8.3–8.6 are the supported branches shown by the official schedule at this review date. Earlier branches must not be treated as supported based on the presence of archived downloads or old tutorials.

The latest patch releases observed on 2027-01-02 were:

| Branch | Latest observed patch |
|---|---:|
| 8.3 | 8.3.38 |
| 8.4 | 8.4.29 |
| 8.5 | 8.5.14 |
| 8.6 | 8.6.1 |

These patch numbers are historical observations, not hard-coded update recommendations. Recheck the [supported versions](../../sources/registry.md#src-php-supported-versions) and [release archive](../../sources/registry.md#src-php-releases) before making a current lifecycle or patch claim.

## 3. Current baseline versus project target

PHP 8.6 is the current language baseline for new WebCanon guidance as of this review date. It is not a requirement that every project immediately migrate to PHP 8.6.

For each project, record separately:

- **Observed runtime:** interpreter version actually executing the application, including relevant SAPI.
- **Declared compatibility:** version range the project claims to support.
- **Minimum supported version:** lowest PHP version the code and dependencies are intended to run on.
- **Deployment target:** version installed in each production/staging environment.
- **Verification matrix:** versions actually exercised in CI or other reproducible checks.

A dependency declaration such as `require.php` in `composer.json`, when Composer is used, is a compatibility constraint for dependency resolution; it is not proof of the interpreter version currently serving requests. Composer's `config.platform.php` can emulate a platform version for resolution and must not be mistaken for the real runtime.

## 4. SAPI and configuration boundaries

PHP can run through different SAPIs, including CLI, PHP-FPM/FastCGI, CGI, and web-server modules. These environments can differ in loaded configuration, extensions, environment variables, permissions, working directory, request lifecycle, and process model.

Do not assume:

- CLI and web requests load the same `php.ini`;
- a CLI-installed extension is also enabled for PHP-FPM;
- a local development build matches production;
- configuration changes take effect without the relevant process being restarted or reloaded;
- an extension is available merely because the PHP core version supports it.

Record relevant SAPI, PHP version, extension versions, and configuration assumptions when they affect behavior or verification.

Key CLI versus PHP-FPM runtime differences to verify:

- **Execution timeouts and limits:** CLI defaults to `max_execution_time = 0`, whereas PHP-FPM enforces per-request PHP and pool timeouts (such as `request_terminate_timeout`).
- **OPcache behavior:** OPcache is typically enabled in shared worker memory under PHP-FPM—where `validate_timestamps` or preloading can require an FPM reload after code changes—and disabled by default in CLI (`opcache.enable_cli=0`).
- **Process and state lifecycle:** Traditional PHP-FPM isolates and tears down request state after each HTTP request, whereas long-running CLI workers retain memory, static state, and connections across jobs and require explicit cleanup and reconnection handling.
- **I/O and superglobals:** Web SAPIs populate HTTP superglobals and emit HTTP headers; CLI interacts via `STDIN`/`STDOUT`/`STDERR` and `$argv`/`$argc`.

## 5. Upgrade and compatibility workflow

Before upgrading a project:

1. Identify the actual runtime and target SAPI in each environment.
2. Confirm the branch's support status and select a current patch release.
3. Read the migration guide for every crossed minor version, not only the final target.
4. Review release notes, deprecations, backward-incompatible changes, and extension compatibility.
5. Run syntax checks, automated tests, static analysis, and representative integration tests on the target runtime.
6. Validate CLI and web SAPI behavior separately where both are used.
7. Deploy progressively with rollback and monitoring appropriate to project risk.

Do not assume that a successful upgrade on a developer laptop proves production compatibility.

## 6. References

- [SRC-PHP-SUPPORTED-VERSIONS](../../sources/registry.md#src-php-supported-versions)
- [SRC-PHP-RELEASES](../../sources/registry.md#src-php-releases)
- [SRC-PHP-86-MIGRATION](../../sources/registry.md#src-php-86-migration)
- [Version compatibility](./version-compatibility.md)
- [PHP verification guidance](./verification.md)
