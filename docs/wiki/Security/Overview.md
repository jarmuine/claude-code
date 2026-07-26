# Security Model Overview

## Philosophy

Security is a **first-class architectural concern**, not an afterthought. The hybrid system enforces security at multiple layers:

1. **Compile-time** (Rust type system + capability model)
2. **Runtime** (PermissionKernel + SandboxManager)
3. **User Consent** (TypeScript permission prompts)
4. **Audit** (Structured logging of all security decisions)

---

## Core Principles

| Principle             | Implementation                              |
|-----------------------|---------------------------------------------|
| Least Privilege       | Capability tokens are minimal and scoped    |
| Defense in Depth      | Multiple enforcement layers (Landlock, seccomp, namespaces) |
| Auditability          | Every capability request and sandbox decision is logged |
| Fail Closed           | Unknown or denied operations are blocked    |
| User Agency           | Users are always informed before dangerous actions |

---

## Security Layers

### 1. Capability Model (Rust)
- Tools declare required capabilities at registration time
- `PermissionKernel` issues time- and scope-limited tokens
- Tokens are required to acquire a `SandboxContext`

### 2. Sandbox Enforcement (Rust)
- Landlock for filesystem access
- seccomp-bpf for syscall filtering
- User namespaces for process isolation
- cgroups v2 for resource limits

### 3. User Consent Layer (TypeScript)
- Permission prompts for high-risk operations
- Policy configuration via settings and MDM
- Real-time visibility into sandbox decisions

### 4. Observability & Audit
- OpenTelemetry spans tagged with capability requests
- Structured `sandbox.violation` events
- Tamper-evident audit logs

---

## Threat Model

| Threat                        | Mitigation Layer(s)                     |
|-------------------------------|-----------------------------------------|
| Arbitrary code execution      | Sandbox + capability tokens             |
| Path traversal / data exfil   | Landlock filesystem policies            |
| Supply-chain attacks (plugins)| WASM sandbox (future) + capability model|
| Privilege escalation          | User namespaces + seccomp               |
| Resource exhaustion           | cgroups v2 limits                       |

---

## Compliance & Certifications

The architecture is designed to support future SOC 2, ISO 27001, and FedRAMP requirements through:

- Comprehensive audit trails
- Policy-as-code capabilities
- Immutable execution contexts

---

*Next*: Read the [[Capabilities|Security/Capabilities]] page.