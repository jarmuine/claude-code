# Phase 1: Core Primitives

**Duration**: 6 weeks  
**Goal**: Port the highest-value, highest-risk tools and the sandboxing infrastructure into Rust.

---

## Objectives

1. Implement `SafeFs`, `ProcessExecutor`, and `SearchEngine`
2. Build the `SandboxManager` with Landlock + seccomp
3. Port `BashTool`, `File*Tool`, and `GrepTool` to Rust
4. Introduce the capability-based permission model
5. Achieve measurable performance gains on hot paths

---

## Key Deliverables

| Component                  | Rust Crate          | TypeScript Replacement | Performance Target |
|----------------------------|---------------------|------------------------|--------------------|
| `SafeFs`                   | `cc-rs-tools`       | `FileRead/Write/Edit`  | 8–10× faster       |
| `ProcessExecutor`          | `cc-rs-tools`       | `BashTool`             | 5–6× faster        |
| `SearchEngine`             | `cc-rs-tools`       | `GrepTool` / `GlobTool`| 8–12× faster       |
| `SandboxManager`           | `cc-rs-sandbox`     | Thin adapter           | Full OS isolation  |
| Capability Token System    | `cc-rs-core`        | Runtime checks         | Strong guarantees  |

---

## Technical Milestones

### Weeks 1–2: Filesystem & Process
- Implement `SafeFs` with atomic writes and path sandboxing
- Implement `ProcessExecutor` with output streaming and resource limits
- Landlock filesystem policies (Linux)

### Weeks 3–4: Search & Sandbox
- Native ripgrep wrapper (`SearchEngine`)
- seccomp-bpf syscall filtering
- User namespace isolation

### Weeks 5–6: Tool Ports & Integration
- Port `BashTool`, `FileReadTool`, `FileWriteTool`, `FileEditTool`, `GrepTool`
- Wire new tools behind `RUST_KERNEL_ENABLED` flag
- End-to-end performance benchmarks

---

## Success Criteria

- `claude -p "list files and grep for TODO"` runs 5× faster than baseline
- All file and process operations are sandboxed by default
- Zero sandbox violations in audit mode during testing

---

## Risks

| Risk                        | Mitigation                              |
|-----------------------------|-----------------------------------------|
| Landlock compatibility      | Fallback to permissive mode on unsupported kernels |
| Performance regression      | Continuous benchmarking in CI           |

---

*Next*: [[Phase 2|Migration/Phase-2]] — Execution Engine.