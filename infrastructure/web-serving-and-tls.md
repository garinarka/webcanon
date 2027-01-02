# Web Serving, Reverse Proxies, and TLS

- Status: Proposed
- Maturity: `in-progress` (baseline topology and trust-boundary guidance)
- Scope: HTTP edge, reverse proxying, TLS termination, and upstream forwarding
- Example implementation: Nginx
- Last reviewed: 2027-01-02

## 1. Typical request path

A common deployment places a reverse proxy or web server at the public edge, terminates TLS, applies request limits and routing policy, and forwards requests to an application runtime. A PHP deployment may route static assets directly and send PHP requests to PHP-FPM through FastCGI.

This is an example topology, not a required architecture. A load balancer, CDN, managed ingress, Apache, Caddy, or platform router may provide some or all of these functions.

## 2. Reverse proxy trust boundary

A reverse proxy forwards requests to an upstream service. Configure upstream destinations explicitly and restrict direct access to the application runtime where it is not intended to be public.

Forwarded headers such as Host, X-Forwarded-For, X-Forwarded-Proto, and standardized Forwarded metadata are security-sensitive. Trust only headers written by known proxy hops. In Nginx, `$proxy_add_x_forwarded_for` appends `$remote_addr` to any client-supplied `X-Forwarded-For`, so untrusted edge proxies must either overwrite the header with `$remote_addr` or configure downstream trusted-proxy lists to ignore untrusted leftmost entries. Configure the application framework's trusted-proxy policy to match the real network topology; blindly trusting client-supplied forwarding headers can enable IP spoofing, host-header abuse, or incorrect secure-URL decisions.

Set appropriate upstream connection, send, and read timeouts based on workload. A proxy read timeout is commonly an interval between read operations, not necessarily a total request deadline. Apply body-size and rate limits based on application requirements rather than copying arbitrary examples.

## 3. TLS

Use HTTPS for public application traffic. Protect private keys with restrictive permissions and controlled access. Select TLS protocol versions and cipher policy according to current platform support and security policy; do not copy obsolete examples or assume a vendor default is permanently appropriate.

When TLS terminates at a proxy, protect the proxy-to-upstream hop according to the trust boundary. Internal network placement alone does not automatically provide confidentiality or peer authentication.

Renew certificates before expiry, monitor certificate deployment, and test hostname coverage, chain validity, and renewal failure handling.

## 4. Host and edge hardening

- Expose only intended public listeners.
- Keep administrative and runtime ports private.
- Restrict methods, body sizes, and request rates where appropriate.
- Avoid leaking internal server versions, filesystem paths, or upstream details.
- Keep static-file roots constrained to intended public assets.
- Define health checks that do not disclose secrets or sensitive system details.
- Log request IDs and safe operational metadata without logging credentials or sensitive payloads.

## 5. Verification

Inspect the effective running configuration, not only the source template. Test HTTP-to-HTTPS redirects, certificate validity, proxy header trust, upstream isolation, request size limits, timeout behavior, health checks, and graceful reloads. Verify both direct and proxied access paths.

## 6. References

- [SRC-NGINX-PROXY](../sources/registry.md#src-nginx-proxy)
- [SRC-NGINX-HTTPS](../sources/registry.md#src-nginx-https)
- [PHP-FPM runtime](./php-fpm-runtime.md)
- [Global web security](../core/web-security/README.md)
