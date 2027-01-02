# PHP-FPM Runtime and Process Management

- Status: Proposed
- Maturity: `in-progress` (initial FastCGI and process-management guidance)
- Scope: PHP-FPM SAPI, pools, process lifecycle, socket exposure, and runtime operations
- Last reviewed: 2027-01-02

## 1. Runtime boundary

PHP-FPM is a FastCGI Process Manager and a PHP SAPI. It is commonly used behind a web server or reverse proxy. The web server handles HTTP and forwards PHP requests to FPM using FastCGI; FPM manages PHP worker processes and executes scripts.

Do not confuse CLI PHP with the PHP-FPM runtime. They may load different binaries, INI files, extensions, environment variables, users, and configuration. Compare `php --ini`, `php -v`, and the deployed FPM configuration; verify the web SAPI independently.

## 2. Network exposure is critical

**Never expose PHP-FPM to an untrusted network.** A client able to connect to the FastCGI listener can influence FastCGI parameters, including `PHP_VALUE` and `PHP_ADMIN_VALUE` in relevant configurations, and may be able to execute arbitrary code.

Prefer a Unix domain socket with restrictive filesystem permissions when the web server and FPM share a host. If TCP is required, bind to a private interface, restrict network access, and configure explicit `listen.allowed_clients` and firewall rules—`listen.allowed_clients` is unset by default and accepts any client address on a TCP listener otherwise. A private subnet is not a substitute for explicit access control. Ensure web-server routing (for example, validating existing `.php` entry points via `try_files` and setting `cgi.fix_pathinfo=0` where applicable) prevents arbitrary uploaded files from being forwarded to FPM as PHP scripts.

## 3. Pools and process manager

FPM pools can isolate users, groups, chroot/environment settings, listeners, and PHP configuration. Use separate pools when applications require different identities or resource boundaries.

The process manager can use static, dynamic, or ondemand worker strategies. Choose based on workload, latency, memory budget, and traffic patterns. Tune `pm.max_children`, spare server limits, process idle timeout, request limits, and request termination only from measured capacity and operational constraints—not copied generic numbers.

A useful capacity estimate begins with memory available to FPM divided by measured peak worker memory, while reserving capacity for the operating system, web server, agents, caches, and other services. Validate with load tests and production telemetry.

## 4. Timeouts, slow requests, and graceful operation

Align request execution limits across the application, FPM, proxy, and upstream clients. A timeout at one layer does not guarantee cancellation at every other layer.

Use FPM slow logs and status information to investigate slow scripts and worker saturation. Protect status endpoints from public access. Graceful reload/restart behavior should be tested with active requests and deployment procedures.

## 5. Configuration and security

- Keep production error display disabled; send diagnostics to protected logs.
- Restrict access to FPM sockets, status pages, and configuration files.
- Do not expose environment variables or secrets through diagnostics. Note that `clear_env` defaults to `yes`, clearing host environment variables in workers before applying explicit pool `env[...]` definitions.
- Use separate Unix identities and pools where isolation is required.
- Review uploaded-file, memory, execution-time, and request-size limits with the web server and application.
- Keep PHP, FPM, extensions, and operating system packages patched.

## 6. Verification

Verify CLI and FPM versions/configuration separately, listener binding and permissions, pool identity, process limits, memory behavior under load, slow logs, timeout alignment, status-page access controls, and graceful deployment behavior.

## 7. References

- [SRC-PHP-FPM-MANUAL](../sources/registry.md#src-php-fpm-manual)
- [SRC-PHP-FPM-CONFIGURATION](../sources/registry.md#src-php-fpm-configuration)
- [Web serving and TLS](./web-serving-and-tls.md)
- [PHP runtime and versioning](../languages/php/runtime-and-versioning.md)
- [Global web security](../core/web-security/README.md)
