# Sandbox Enforcement Layers

## Overview

The `SandboxManager` is the enforcement point for all external operations. It combines multiple OS-level isolation technologies.

---

## Enforcement Stack

| Layer            | Technology          | Scope                     | Enforcement Point          |
|------------------|---------------------|---------------------------|----------------------------|
| Filesystem       | Landlock            | Path allow/deny           | Every `openat` syscall     |
| Syscalls         | seccomp-bpf         | Allowed syscall set       | Kernel                     |
| Process View     | User + Mount NS     | Isolated PID / mount view | `clone` / `unshare`        |
| Resources        | cgroups v2          | CPU, memory, I/O limits   | Container controller       |

---

## Landlock Policies

Example policy for a typical coding session:

```rust
let policy = LandlockPolicy::new()
    .allow_read("/home/user/project")
    .allow_write("/home/user/project")
    .allow_read("/tmp")
    .deny_write("/etc")
    .deny_write("/home/user/.ssh");
```

---

## seccomp-bpf Profile

The default profile allows only a minimal set of syscalls required for tool execution. Dangerous syscalls (`ptrace`, `mount`, `reboot`, etc.) are blocked.

---

## Namespaces

- **User namespace**: Maps root inside the sandbox to an unprivileged user outside
- **Mount namespace**: Provides a private view of the filesystem
- **PID namespace**: Isolates process IDs

---

## Resource Limits (cgroups v2)

```toml
[cgroup]
cpu.max = "200000 1000000"   # 20% of one CPU
memory.max = "512M"
io.max = "100M"
```

---

## Audit Events

Every sandbox decision produces a structured event:

```json
{
  "event": "sandbox.decision",
  "decision": "allow",
  "capability": "proc.spawn:/usr/bin/git",
  "pid": 12345,
  "timestamp": "..."
}
```

Violations are emitted as `sandbox.violation`.

---

*Next*: [[Audit|Security/Audit]] and compliance.