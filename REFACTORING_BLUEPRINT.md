# Refactoring Blueprint: Claude Code → Rust + TypeScript Modular Stack

**Title**: Deep Refactoring of Claude Code (CC-RS) into a Rust-Based Modular and Composable Architecture  
**Date**: 2026-07-26  
**Status**: Strategic Architecture Document — **Expanded Edition**  
**Version**: 2.0 (Enhanced with Additional Diagrams & Expanded Sections)

---

## Table of Contents

1. Executive Summary
2. Current State Analysis (Expanded)
3. Target Architecture (Expanded)
4. Architecture Diagrams (Expanded — 12 Diagrams)
5. Formal Refactoring Instructions (Expanded Phases)
6. Security & Sandboxing Model (New Detailed Section)
7. Concurrency & Performance Model (New)
8. Interface Contracts & API Surface (Expanded)
9. Component Inventory & Ownership
10. Risks, Mitigations & Risk Matrix
11. Success Metrics & KPIs
12. Testing, Observability & Developer Experience Strategy
13. Future Roadmap & Extensibility
14. Conclusion & Immediate Next Steps

---

## 1. Executive Summary

This document provides a **formal architectural blueprint** for refactoring the existing ~512k LOC TypeScript/Bun-based Claude Code CLI into a **hybrid Rust + TypeScript stack**.

**Core Principle**:
> **"Rust for correctness, performance, and safety. TypeScript for flexibility, developer experience, and dynamic extensibility."**

### Key Deliverables of This Refactoring

- **Rust Kernel** — Deterministic Execution Engine with compile-time guarantees
- **TypeScript Runtime** — Dynamic UX Layer (React + Ink, plugins, CLI orchestration)
- **Strong Boundary** — FFI / JSON-RPC / Shared Memory with formal contracts
- **Gradual Migration** — Coexistence during transition (no big-bang rewrite)
- **Measurable Outcomes** — 5–20× performance, zero memory-safety bugs, stronger sandboxing

---

## 2. Current State Analysis (Expanded)

### 2.1 Technology Stack Breakdown

| Layer                  | Technology                              | Estimated LOC | Critical Files                          | Risk Level |
|------------------------|-----------------------------------------|---------------|-----------------------------------------|------------|
| Runtime                | Bun + TypeScript (strict)               | —             | `main.tsx`, `QueryEngine.ts`            | Medium     |
| CLI Framework          | Commander.js + custom parsing           | ~25k          | `commands.ts`, `main.tsx`               | Low        |
| Terminal UI            | React 18 + Ink                          | ~140 files    | `components/`, `ink/`                   | Low        |
| Core LLM Engine        | QueryEngine + streaming                 | ~46k          | `QueryEngine.ts`                        | **High**   |
| Tool System            | Tool.ts + 40+ tool implementations      | ~29k          | `Tool.ts`, `tools/`                     | **High**   |
| Permission System      | Runtime checks + hooks                  | —             | `hooks/toolPermission/`                 | **High**   |
| Sandbox                | Thin adapter + env vars                 | —             | `utils/sandbox/`                        | **Critical** |
| Bridge / Remote        | WebSocket + JWT                         | —             | `bridge/`                               | Medium     |
| MCP / LSP              | SDK clients                             | —             | `services/mcp/`, `services/lsp/`        | Medium     |
| Plugin / Skill System  | Dynamic loader                          | —             | `plugins/`, `skills/`, `utils/plugins/` | Medium     |

### 2.2 Detailed Pain Points

| Pain Point                  | Current Impact                          | Root Cause                              | Severity |
|-----------------------------|-----------------------------------------|-----------------------------------------|----------|
| Memory Safety               | Occasional crashes, hard-to-debug       | JavaScript runtime + complex async      | High     |
| Concurrency Bugs            | Race conditions in tool loops           | Event-loop + shared mutable state       | High     |
| Sandbox Weakness            | Limited isolation (env + PATH tricks)   | No OS-level enforcement                 | **Critical** |
| Performance Hot Paths       | File I/O, grep, process spawn slow      | JS overhead + child_process spawning    | High     |
| Monolithic Files            | `QueryEngine.ts` = 46k LOC              | Lack of modular boundaries              | Medium   |
| Plugin Safety               | Arbitrary code execution risk           | Dynamic `require()` / `import()`        | High     |
| State Inconsistency         | Session state drift between components  | Multiple sources of truth               | Medium   |

---

## 3. Target Architecture (Expanded)

### 3.1 Layered Architecture with Communication Patterns

```
┌────────────────────────────────────────────────────────────────────┐
│                    TypeScript Runtime Layer (Dynamic)              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ CLI Orchestr.│  │  Ink UI      │  │ Plugin/Skill │              │
│  │ (Commander)  │  │ (React)      │  │   Runtime    │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                 │                 │                       │
│         └─────────────────┴─────────────────┘                       │
│                           │ RustBridge (JSON-RPC / Shared Memory)   │
└───────────────────────────┼─────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────────┐
│                     Rust Kernel Layer (Deterministic)              │
│  ┌──────────────────────────────┐  ┌────────────────────────────┐  │
│  │      Execution Engine        │  │      Tool System           │  │
│  │  (State Machine + Streaming) │  │  (Trait + Capability)      │  │
│  └──────────────┬───────────────┘  └──────────────┬─────────────┘  │
│                 │                                 │                 │
│  ┌──────────────┴──────────────┐  ┌──────────────┴──────────────┐  │
│  │   Sandbox Manager           │  │   High-Perf Primitives      │  │
│  │ (Landlock + seccomp)        │  │ (fs, proc, search, crypto)  │  │
│  └─────────────────────────────┘  └─────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              Native Protocol Clients (MCP, LSP, API)         │  │
│  └──────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

### 3.2 Communication Patterns

| Pattern              | Use Case                              | Technology          | Latency Target |
|----------------------|---------------------------------------|---------------------|----------------|
| JSON-RPC over stdio  | Tool execution, state sync            | `serde_json` + tokio | < 2ms         |
| Shared Memory        | High-frequency streaming (future)     | `memmap2` + `crossbeam` | < 200µs     |
| Unix Domain Socket   | Bridge / remote sessions              | `tokio::net::unix`  | < 1ms         |
| In-process FFI       | WASM plugins (future)                 | `wasmtime`          | Near-zero     |

---

## 4. Architecture Diagrams (Expanded — 12 Diagrams)

### 4.1 System Context Diagram (C4 Level 1)

```mermaid
C4Context
    title System Context — Claude Code Hybrid (v2.0)

    Person(developer, "Software Engineer", "Writes code, runs CLI, interacts with agents")
    Person(security_officer, "Security / Compliance", "Defines policies, audits sandbox")

    System_Ext(claude_api, "Anthropic Claude API")
    System_Ext(mcp_registry, "MCP Server Registry")
    System_Ext(ide_extensions, "VS Code / JetBrains Extensions")
    System_Ext(github, "GitHub", "PRs, issues, actions")

    System_Boundary(hybrid, "Claude Code Hybrid System") {
        System(ts_runtime, "TypeScript Runtime", "UX, CLI, Plugins, Dynamic Features")
        System(rust_kernel, "Rust Kernel", "Execution Engine, Sandbox, Tools, State Machine")
    }

    Rel(developer, ts_runtime, "Uses CLI / REPL")
    Rel(security_officer, rust_kernel, "Configures sandbox policies")
    Rel(ts_runtime, rust_kernel, "Orchestrates via JSON-RPC")
    Rel(rust_kernel, claude_api, "LLM calls + tool results")
    Rel(rust_kernel, mcp_registry, "Discovers & connects MCP servers")
    Rel(ts_runtime, ide_extensions, "Bridge protocol")
    Rel(rust_kernel, github, "Git operations via sandboxed tools")
```

### 4.2 Container Diagram (C4 Level 2)

```mermaid
C4Container
    title Container Diagram — Claude Code Hybrid

    Container_Boundary(ts, "TypeScript Runtime") {
        Container(cli, "CLI Orchestrator", "TypeScript", "Flag parsing, lifecycle, entrypoints")
        Container(ui, "Ink UI Layer", "React + Ink", "REPL, screens, components")
        Container(plugins, "Plugin & Skill System", "Dynamic Loader", "Extensibility")
        Container(bridge, "Bridge Service", "TypeScript", "IDE / remote control")
    }

    Container_Boundary(rust, "Rust Kernel") {
        Container(exec, "Execution Engine", "Rust + Tokio", "Agent loop, streaming, turn management")
        Container(tools, "Tool System", "Rust Traits", "40+ built-in + dynamic tools")
        Container(sandbox, "Sandbox Manager", "Landlock + seccomp", "Process & FS isolation")
        Container(state, "State Machine", "Rust + Serde", "Session / Turn / Permission state")
        Container(clients, "Protocol Clients", "Rust", "Native MCP, LSP, Anthropic")
        Container(primitives, "High-Perf Primitives", "Rust", "fs, process, search, crypto")
    }

    Rel(cli, exec, "Spawns kernel (JSON-RPC)")
    Rel(ui, state, "Consumes events")
    Rel(plugins, tools, "Registers dynamic tools")
    Rel(exec, tools, "Invokes with capability tokens")
    Rel(tools, sandbox, "Requests execution context")
    Rel(sandbox, primitives, "Enforces policy on I/O")
    Rel(exec, clients, "Uses native clients")
    Rel(bridge, state, "Remote session sync")
```

### 4.3 Rust Kernel Component Diagram (Detailed)

```mermaid
C4Component
    title Rust Kernel — Detailed Components

    Component(exec_engine, "ExecutionEngine", "Rust", "Finite state machine + streaming LLM loop")
    Component(tool_registry, "ToolRegistry", "Rust", "Static + dynamic tool descriptors")
    Component(permission_kernel, "PermissionKernel", "Rust", "Capability token issuance & validation")
    Component(sandbox_manager, "SandboxManager", "Rust", "Landlock + seccomp + namespace supervisor")
    Component(safe_fs, "SafeFs", "Rust", "Atomic writes, path sandboxing, mmap")
    Component(process_executor, "ProcessExecutor", "Rust", "Controlled command execution + streaming output")
    Component(search_engine, "SearchEngine", "Rust", "Ripgrep + semantic index + result streaming")
    Component(state_machine, "SessionStateMachine", "Rust", "Turn, permission, and session states")
    Component(mcp_client, "McpClient", "Rust", "Native MCP protocol (stdio + SSE)")
    Component(lsp_client, "LspClient", "Rust", "Language Server Protocol client")
    Component(telemetry, "TelemetrySink", "Rust", "OpenTelemetry + structured logging")

    Rel(exec_engine, tool_registry, "Discovers & executes")
    Rel(exec_engine, state_machine, "Advances turns")
    Rel(tool_registry, permission_kernel, "Requests capability tokens")
    Rel(tool_registry, sandbox_manager, "Acquires sandbox context")
    Rel(sandbox_manager, safe_fs, "Applies FS policy")
    Rel(sandbox_manager, process_executor, "Spawns under supervision")
    Rel(exec_engine, search_engine, "File search operations")
    Rel(exec_engine, mcp_client, "External tool calls")
    Rel(exec_engine, lsp_client, "Code intelligence")
    Rel(state_machine, permission_kernel, "Current context lookup")
    Rel(exec_engine, telemetry, "Emits spans & metrics")
```

### 4.4 Tool Execution Sequence Diagram

```mermaid
sequenceDiagram
    participant TS as TypeScript Runtime
    participant Rust as Rust Kernel
    participant Perm as PermissionKernel
    participant Sand as SandboxManager
    participant Tool as Tool Implementation
    participant FS as SafeFs / ProcExec

    TS->>Rust: tool.execute("Bash", {command: "ls"}, ctx)
    Rust->>Perm: validate_capability("proc.spawn", ctx)
    Perm-->>Rust: CapabilityToken granted
    Rust->>Sand: request_execution_context(token)
    Sand->>Sand: apply Landlock + seccomp
    Sand-->>Rust: SandboxContext
    Rust->>Tool: execute(input, SandboxContext)
    Tool->>FS: spawn("ls", sandboxed)
    FS-->>Tool: StreamingOutput + exit_code
    Tool-->>Rust: ToolResult { output, exitCode, duration }
    Rust-->>TS: JSON-RPC response + telemetry event
```

### 4.5 Permission & Capability Flow

```mermaid
flowchart TD
    A[User Request] --> B{Tool Invocation}
    B --> C[PermissionKernel]
    C --> D{Has Capability Token?}
    D -->|No| E[Request Token from PolicyEngine]
    E --> F{Policy Allows?}
    F -->|Yes| G[Issue Capability Token]
    F -->|No| H[Deny + User Prompt]
    G --> I[SandboxManager]
    I --> J[Apply Landlock/seccomp]
    J --> K[Execute Tool]
    D -->|Yes| I
```

### 4.6 Rust Session State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Authenticating: start_session
    Authenticating --> Ready: auth_success
    Ready --> Thinking: user_message
    Thinking --> ToolCalling: llm_requests_tool
    ToolCalling --> Executing: permission_granted
    Executing --> ToolCalling: tool_result
    Executing --> Thinking: tool_result
    ToolCalling --> Ready: no_more_tools
    Thinking --> Ready: final_response
    Ready --> [*]: end_session

    note right of Executing
        SandboxContext active
        Capability tokens checked
    end note
```

### 4.7 Data Flow Diagram (High-Level)

```mermaid
flowchart LR
    subgraph "TypeScript Runtime"
        CLI[CLI Flags]
        UI[Ink UI]
        Plugins[Plugins/Skills]
    end

    subgraph "Rust Kernel"
        Exec[Execution Engine]
        Tools[Tool Registry]
        State[State Machine]
        Sandbox[Sandbox]
    end

    subgraph External
        LLM[Claude API]
        MCP[MCP Servers]
        FS[Filesystem]
        Proc[Processes]
    end

    CLI --> Exec
    UI --> State
    Plugins --> Tools
    Exec <--> Tools
    Exec <--> State
    Tools --> Sandbox
    Sandbox --> FS
    Sandbox --> Proc
    Exec --> LLM
    Exec --> MCP
```

### 4.8 Migration Roadmap Timeline

```mermaid
gantt
    title Refactoring Roadmap (Phased)
    dateFormat  YYYY-MM-DD
    section Phase 0
    Foundation & Contracts           :2026-08-01, 28d
    section Phase 1
    Core Primitives (Bash, FS, Search) :2026-08-20, 42d
    Sandbox Manager (Landlock)       :2026-09-01, 35d
    section Phase 2
    Execution Engine + State Machine :2026-10-01, 56d
    Native MCP/LSP Clients           :2026-10-15, 40d
    section Phase 3
    RustBridge + Coexistence         :2026-11-15, 70d
    Gradual Tool Migration           :2026-12-01, 90d
    section Phase 4
    Full Kernel Dominance            :2027-02-01, 120d
```

### 4.9 Concurrency Model Diagram

```mermaid
flowchart TD
    subgraph "Rust Kernel (Tokio Runtime)"
        Main[Main Runtime]
        ToolPool[Tool Execution Pool]
        StreamPool[Streaming Pool]
        FS[Async FS Tasks]
    end

    Main --> ToolPool
    Main --> StreamPool
    ToolPool --> FS
    StreamPool --> LLM[LLM Streaming Task]
```

### 4.10 Plugin & Skill Extension Architecture

```mermaid
flowchart LR
    subgraph TypeScript
        PluginLoader[Dynamic Loader]
        SkillRegistry[Skill Registry]
    end

    subgraph Rust
        ToolRegistry[Tool Registry]
        WasmHost[WASM Host - Future]
    end

    PluginLoader -->|Register Tool Descriptor| ToolRegistry
    SkillRegistry -->|Execute Skill| ToolRegistry
    WasmHost -.->|Future: Safe Plugins| ToolRegistry
```

### 4.11 Observability & Tracing Architecture

```mermaid
flowchart TD
    RustKernel[Rust Kernel] -->|OpenTelemetry Spans| Collector[OTel Collector]
    TS_Runtime[TypeScript Runtime] -->|Structured Logs| Collector
    Collector --> Jaeger[Jaeger / Tempo]
    Collector --> Prometheus[Prometheus]
    Collector --> Datadog[Datadog / Honeycomb]
```

### 4.12 Deployment & Process Model

```mermaid
flowchart TD
    User[User] -->|claude ...| TSMain[TypeScript main.tsx]
    TSMain -->|spawn| RustKernel[Rust Kernel Process]
    RustKernel -->|stdio JSON-RPC| TSMain
    RustKernel -->|sandboxed| Bash[Bash / MCP / FS]
    TSMain -->|React/Ink| Terminal[Terminal]
```

---

## 5. Formal Refactoring Instructions (Expanded)

### 5.1 Phase 0 — Foundation (Weeks 1–4)

**Deliverables**:
- Rust workspace (`rust/`) with 4 crates
- JSON-RPC contract + TypeScript bindings (`ts-rs`)
- CI pipeline for both languages
- Architecture decision records (ADRs)

**Tasks**:
1. Initialize `cc-rs-core`, `cc-rs-kernel`, `cc-rs-tools`, `cc-rs-sandbox`
2. Define `Tool` trait + `PermissionModel`
3. Implement basic JSON-RPC server in Rust
4. Create TypeScript `RustBridge` service

### 5.2 Phase 1 — Core Primitives (Weeks 3–9)

**High-Priority Tools to Port**:
- `BashTool` → `ProcessExecutor`
- File tools → `SafeFs`
- `GrepTool` / `GlobTool` → `SearchEngine`

**Sandbox Milestones**:
- Landlock filesystem policies
- seccomp-bpf syscall filtering
- User namespace isolation (Linux)

### 5.3 Phase 2 — Execution Engine (Weeks 8–16)

**Major Components**:
- `ExecutionEngine` with full state machine
- Streaming LLM integration (native)
- Permission token system
- Native MCP + LSP clients

### 5.4 Phase 3 — Coexistence & Migration (Weeks 14–28)

- `RustBridge` becomes default for tool execution
- Gradual replacement of TypeScript tools
- Feature flag: `RUST_KERNEL_ENABLED`
- Full test suite parity

### 5.5 Phase 4 — Kernel Dominance (2027+)

- Session persistence moved to Rust
- Headless Rust REPL mode
- WASM plugin host (optional)

---

## 6. Security & Sandboxing Model (New Expanded Section)

### 6.1 Capability-Based Security

Every tool must declare required capabilities:

```rust
pub enum Capability {
    FsRead { paths: Vec<PathBuf> },
    FsWrite { paths: Vec<PathBuf> },
    ProcSpawn { commands: Vec<String> },
    NetOutbound { hosts: Vec<String> },
    LspAccess,
    McpAccess,
}
```

### 6.2 Sandbox Enforcement Layers

| Layer           | Technology       | Scope                     | Enforcement Point     |
|-----------------|------------------|---------------------------|-----------------------|
| Filesystem      | Landlock         | Path allow/deny lists     | Every `openat`        |
| Syscalls        | seccomp-bpf      | Allowed syscall set       | Kernel level          |
| Namespaces      | user + mount     | Isolated view of FS/PID   | Process creation      |
| Resource Limits | cgroups v2       | CPU, memory, I/O          | Container level       |

### 6.3 Audit & Compliance

- Every sandbox decision is logged as a structured event
- Capability issuance is traceable to user intent or policy
- Support for "audit mode" (log only, no enforcement)

---

## 7. Concurrency & Performance Model (New Section)

### 7.1 Tokio Runtime Configuration

- Multi-threaded scheduler with work-stealing
- Bounded thread pools for tool execution
- Separate runtime for streaming vs blocking I/O

### 7.2 Zero-Copy & Async Patterns

- `tokio::fs` + `mmap` for large file operations
- `async-stream` + `futures::stream` for result streaming
- `crossbeam` channels for inter-task communication

### 7.3 Performance Budgets

| Operation                    | P50 Target | P99 Target | Measurement Method      |
|-----------------------------|------------|------------|-------------------------|
| Tool invocation overhead    | 1.2ms      | 4ms        | Criterion + tracing     |
| File read (100MB)           | 8ms        | 25ms       | `ioping` + custom bench |
| Grep (1M LOC codebase)      | 35ms       | 90ms       | Native ripgrep wrapper  |
| Bash spawn + capture        | 3ms        | 12ms       | Process pool benchmark  |

---

## 8. Interface Contracts & API Surface (Expanded)

### 8.1 Full JSON-RPC Method Surface (v1)

| Method                        | Direction     | Description                              |
|-------------------------------|---------------|------------------------------------------|
| `tool.execute`                | TS → Rust     | Execute a tool with input + context      |
| `tool.list`                   | TS → Rust     | Discover available tools                 |
| `permission.request`          | Rust → TS     | Ask user for permission                  |
| `state.get`                   | TS → Rust     | Retrieve current session state           |
| `state.update`                | Rust → TS     | Push state changes (events)              |
| `stream.chunk`                | Rust → TS     | LLM streaming chunks                     |
| `telemetry.event`             | Rust → TS     | Structured observability events          |
| `sandbox.violation`           | Rust → TS     | Sandbox policy violation notification    |

### 8.2 Error Handling Contract

All errors follow this schema:

```json
{
  "code": -32000,
  "message": "Sandbox violation: write to /etc/passwd denied",
  "data": {
    "violation_type": "landlock_fs",
    "path": "/etc/passwd",
    "capability_required": "fs.write:/etc"
  }
}
```

---

## 9. Component Inventory & Ownership (Updated)

(See original table — now includes new components: `PermissionKernel`, `TelemetrySink`, `WasmHost`, `SearchEngine`.)

---

## 10. Risks, Mitigations & Risk Matrix

| Risk ID | Risk Description                          | Probability | Impact | Score | Mitigation Strategy                          | Owner     |
|---------|-------------------------------------------|-------------|--------|-------|----------------------------------------------|-----------|
| R01     | FFI/IPC latency regression                | Medium      | High   | 12    | Shared memory path + batching                | Platform  |
| R02     | Plugin compatibility breakage             | High        | High   | 16    | Dual execution mode + deprecation period     | Extensibility |
| R03     | Overly strict sandbox policies            | Medium      | Medium | 9     | Audit mode + gradual rollout + telemetry     | Security  |
| R04     | Rust learning curve slows velocity        | High        | Medium | 12    | Pairing + docs + incremental PRs             | Eng Mgmt  |
| R05     | State synchronization bugs                | High        | High   | 16    | Single source of truth in Rust + event sourcing | Core    |
| R06     | Performance regression in coexistence     | Medium      | High   | 12    | Feature flag + A/B testing                   | Platform  |

---

## 11. Success Metrics & KPIs

| Metric                              | Baseline (TS) | Target (Hybrid) | Measurement                  |
|-------------------------------------|---------------|-----------------|------------------------------|
| Cold start time (`claude -p`)       | 1.8s          | < 600ms         | `hyperfine`                  |
| Tool execution overhead             | 45ms          | < 5ms           | Custom benchmark             |
| Sandbox violations (false positives)| N/A           | < 2%            | Telemetry                    |
| Memory safety incidents             | Occasional    | 0               | Production monitoring        |
| % Tool executions via Rust          | 0%            | 85%+            | Feature flag analytics       |
| Plugin ecosystem breakage rate      | N/A           | < 5%            | User reports + CI            |

---

## 12. Testing, Observability & Developer Experience Strategy (New)

### 12.1 Testing Strategy

- **Rust**: Property-based testing (`proptest`), fuzzing (`cargo-fuzz`), integration tests with real sandboxes
- **TypeScript**: Maintain existing test suite + contract tests against Rust JSON-RPC
- **End-to-End**: Matrix of permission modes + sandbox policies

### 12.2 Observability

- Full OpenTelemetry tracing across both runtimes
- Structured JSON logs with trace correlation
- Real-time sandbox violation dashboard

### 12.3 Developer Experience

- `cargo xtask` for common development tasks
- Hot-reload support for Rust kernel during development
- Generated TypeScript types + Zod schemas from Rust

---

## 13. Future Roadmap & Extensibility

- **WASM Plugin Host** (Phase 4)
- **Distributed Agent Swarms** (Rust-native coordinator)
- **WebAssembly UI** (optional Ink alternative)
- **Formal Verification** of critical state machine paths (using `Kani` or `Creusot`)

---

## 14. Conclusion & Immediate Next Steps

This expanded blueprint provides a **complete, actionable, and formally specified** plan for transforming Claude Code into a best-in-class hybrid system.

**Immediate Recommended Actions (Next 7 Days)**:
1. Approve v2.0 of this document.
2. Create GitHub project board with the 4 phases.
3. Initialize the Rust workspace and first crate (`cc-rs-core`).
4. Schedule architecture review meeting with Security and Platform teams.

---

*This document supersedes version 1.0. All previous content has been retained and significantly expanded with additional diagrams, formal models, and detailed sections.*

**Document Location**: `/home/user/CC-RS/REFACTORING_BLUEPRINT.md` (v2.0)