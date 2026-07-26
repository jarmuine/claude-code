# Rust Kernel Subsystems

## 1. Execution Engine

**Purpose**: Manages the full agentic loop — LLM streaming, tool calling, turn management, and state transitions.

**Key Types**:
- `ExecutionEngine`
- `TurnState`
- `SessionStateMachine`

**Responsibilities**:
- Finite state machine for session lifecycle
- Streaming response handling
- Tool invocation orchestration
- Retry and backoff logic

---

## 2. Tool System

**Purpose**: Provides a safe, extensible, and strongly-typed tool execution framework.

**Core Trait**:
```rust
pub trait Tool {
    fn name(&self) -> &'static str;
    fn description(&self) -> &'static str;
    fn input_schema(&self) -> ToolInputJSONSchema;
    fn permission_model(&self) -> PermissionModel;
    async fn execute(&self, input: Value, ctx: &ToolContext) -> ToolResult;
}
```

**Built-in Tools** (initial port targets):
- Bash / PowerShell
- File Read / Write / Edit
- Grep / Glob
- WebFetch / WebSearch
- MCP Tool wrapper
- Synthetic Output

---

## 3. Sandbox Manager

**Purpose**: Enforces OS-level isolation for all external operations.

**Technologies**:
- Landlock (filesystem)
- seccomp-bpf (syscalls)
- User + mount namespaces
- cgroups v2 (resource limits)

**Capability Model**:
```rust
pub enum Capability {
    FsRead { paths: Vec<PathBuf> },
    FsWrite { paths: Vec<PathBuf> },
    ProcSpawn { commands: Vec<String> },
    NetOutbound { hosts: Vec<String> },
    // ...
}
```

---

## 4. High-Performance Primitives

| Primitive          | Purpose                              | Key Crate / Feature       |
|--------------------|--------------------------------------|---------------------------|
| `SafeFs`           | Atomic writes, path sandboxing, mmap | `tokio::fs` + `memmap2`   |
| `ProcessExecutor`  | Controlled command execution         | `tokio::process` + pool   |
| `SearchEngine`     | Native ripgrep + semantic index      | `ripgrep` wrapper         |
| `Crypto`           | Hashing, signing, secure random      | `ring` / `rustls`         |

---

## 5. Permission Kernel

**Purpose**: Issues, validates, and revokes capability tokens.

**Flow**:
1. Tool requests capability
2. `PermissionKernel` checks policy + current context
3. Token issued or user prompt delegated to TypeScript
4. Token presented to `SandboxManager` at execution time

---

## 6. Native Protocol Clients

- `McpClient` — Native MCP (stdio + SSE)
- `LspClient` — Language Server Protocol
- `AnthropicClient` — Direct API calls with streaming

---

## 7. Telemetry & Observability

- OpenTelemetry spans for every turn and tool call
- Structured JSON logging with trace correlation
- Sandbox violation events
- Performance metrics (P50/P99)

---

## 8. State Machine

See the [State Machine Diagram](State-Machine.md) for visual representation.

---

*This subsystem documentation describes the **proposed/planned** Rust Capability Services architecture. It is intended to guide Phase 0 scoping and Phase 1 implementation — it is **not** an authoritative implementation reference because no Rust code has been written yet. See [REFACTORING_BLUEPRINT.md](../REFACTORING_BLUEPRINT.md) for the authoritative architectural direction, which explicitly states "No Rust workspace is initialized in Phase 0."