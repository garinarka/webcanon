# Containerized Application Deployment

- Status: Proposed
- Maturity: `in-progress` (container lifecycle and security baseline; orchestration guidance pending)
- Scope: Container images, runtime isolation, storage, networking, secrets, and deployment lifecycle
- Example implementation: Docker
- Last reviewed: 2027-01-02

## 1. Containers are not virtual machines

Containers package processes and dependencies while sharing the host kernel. Namespaces, cgroups, capabilities, filesystem controls, and runtime configuration contribute to isolation. A container is not an independent kernel or an automatic security boundary against a privileged host or misconfigured daemon.

Use containers to make runtime dependencies and deployment artifacts reproducible. Do not assume that containerization alone makes an application secure, portable, or scalable.

Docker **rootless mode** runs both the daemon and containers inside an unprivileged user namespace, reducing the impact of daemon or container compromises against the host. It carries documented limitations: storage driver requirements (`overlay2` on Linux kernel 5.11+ or `fuse-overlayfs`), restricted AppArmor/checkpoint-restore/overlay-network/SCTP support, unprivileged port `< 1024` binding rules, and `--cap-add` scoping limited to the user namespace—and containers still share the host kernel.

## 2. Image construction

- Prefer small, maintained base images from trusted publishers.
- Pin image versions or immutable digests where reproducibility requires it; define a deliberate update process for security fixes.
- Use multi-stage builds to keep build tools and development dependencies out of runtime images.
- Exclude secrets, local environment files, VCS metadata, caches, and unrelated files from the build context using `.dockerignore`.
- Run as a non-root user where practical, drop unneeded Linux capabilities (for example, `--cap-drop=ALL`), and add back only required capabilities.
- Scan and rebuild images when base layers or application dependencies receive security fixes.
- Keep build-time and runtime configuration separate.

Avoid treating `latest` as a reproducible version constraint. Image provenance and registry trust are part of the supply chain.

## 3. Process and health lifecycle

A container should have a clearly defined primary responsibility and process lifecycle. The main process must receive termination signals and shut down gracefully. Define health checks that test the service's meaningful readiness without exposing secrets or causing excessive load.

Do not equate a running container with a ready application. Distinguish process liveness, dependency readiness, and end-to-end availability. Coordinate startup and shutdown dependencies explicitly.

## 4. Storage and data persistence

The container writable layer is tied to the container lifecycle. Persist database and application state using an explicitly managed storage mechanism such as Docker volumes or an external storage service.

Do not store durable database data only in an ephemeral container layer. Define backup, restore, retention, encryption, and access-control procedures independently of volume persistence. A volume is not itself a backup.

## 5. Networking

Use dedicated networks and expose only required ports. Prefer service-to-service communication over publishing internal database, cache, or FPM ports to the public host interface.

Container network membership is not application authorization. Apply authentication, least privilege, and encryption based on the threat model. Verify actual listening addresses and published port mappings.

## 6. Secrets and configuration

Inject secrets through an appropriate secret-management mechanism at runtime. Avoid baking secrets into Dockerfiles, image layers, build arguments, source control, or logs. Restrict who can inspect runtime configuration and container metadata.

Use environment variables for configuration where appropriate, but remember that environment variables may be visible to privileged users and diagnostic tooling. Choose secret delivery and rotation based on the deployment platform.

## 7. Verification and release

Verify image provenance, base image freshness, user identity, capabilities, exposed ports, mounts, health checks, signal handling, resource limits, secret exposure, and restore procedures. Test the exact image digest that will be deployed.

A successful image build is not evidence that the resulting service is secure, available, or operationally recoverable.

## 8. References

- [SRC-DOCKER-BUILD-BEST-PRACTICES](../sources/registry.md#src-docker-build-best-practices)
- [SRC-DOCKER-VOLUMES](../sources/registry.md#src-docker-volumes)
- [SRC-DOCKER-NETWORKING](../sources/registry.md#src-docker-networking)
- [SRC-DOCKER-SECURITY](../sources/registry.md#src-docker-security)
- [SRC-DOCKER-ROOTLESS](../sources/registry.md#src-docker-rootless)
- [Database engineering](../databases/README.md)
