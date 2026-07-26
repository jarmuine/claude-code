# ADR-002: Primary Sandboxing Technology

**Status**: Accepted  
**Date**: 2026-07-26

---

## Context

We need strong, OS-level isolation for all external tool execution (Bash, file operations, MCP servers, etc.).

---

## Decision

We will use a **multi-layer sandbox** with the following primary technologies on Linux:

- **Landlock** for filesystem access control
- **seccomp-bpf** for syscall filtering
- **User + Mount namespaces** for process isolation
- **cgroups v2** for resource limits

macOS and Windows will use best-effort equivalents (Seatbelt / Job Objects) with a permissive fallback.

---

## Rationale

Landlock + seccomp provides defense-in-depth with relatively low overhead and no requirement for root privileges.

---

## Consequences

- Sandbox policies must be declared via the capability model
- We need good test coverage on multiple kernels
- Audit mode is required during rollout

---

## Alternatives Considered

| Technology       | Rejected Because                     |
|------------------|--------------------------------------|
| Docker / Podman  | Heavy, slow startup, not suitable for every tool call |
| Firejail         | Less fine-grained than Landlock      |
| Pure seccomp     | Too coarse without Landlock          |

---

*This decision enables the strong security guarantees of the new architecture.*