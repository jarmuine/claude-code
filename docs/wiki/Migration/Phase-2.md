# Phase 2: Execution Engine

**Duration**: 8 weeks  
**Goal**: Implement the full deterministic agent loop, state machine, and native protocol clients in Rust.

---

## Objectives

1. Build the `ExecutionEngine` and `SessionStateMachine`
2. Port streaming LLM logic and tool-call orchestration
3. Implement native MCP and LSP clients
4. Move permission enforcement fully into the Rust kernel
5. Enable the first fully Rust-driven interactive sessions

---

## Major Components

| Component                    | Description                                      | Dependencies          |
|------------------------------|--------------------------------------------------|-----------------------|
| `ExecutionEngine`            | Agent loop, streaming, tool calling              | State Machine         |
| `SessionStateMachine`        | Turn lifecycle, permission context               | PermissionKernel      |
| `McpClient` (native)         | Stdio + SSE transport                            | Tokio + serde         |
| `LspClient`                  | Full LSP protocol support                        | `tower-lsp`           |
| Permission Token Issuance    | Capability-based enforcement                     | Policy engine         |

---

## Technical Milestones

### Weeks 1–3: State Machine & Core Loop
- Implement `SessionStateMachine` (Idle → Ready → Thinking → ToolCalling → Executing)
- Streaming response handling with backpressure
- Tool invocation with capability token validation

### Weeks 4–5: Native Protocol Clients
- Native MCP client (replaces TypeScript SDK)
- LSP client integration for code intelligence tools

### Weeks 6–8: Full Integration
- End-to-end interactive REPL using Rust engine
- Telemetry and tracing across the full loop
- Performance and correctness benchmarks vs TypeScript baseline

---

## Success Criteria

- Interactive sessions run with Rust as the execution engine
- MCP servers connect natively from Rust
- 3× reduction in tool-call latency compared to TypeScript

---

## Risks

| Risk                           | Mitigation                              |
|--------------------------------|-----------------------------------------|
| Streaming complexity           | Incremental implementation + extensive tests |
| Protocol client bugs           | Comprehensive integration test suite    |

---

*Next*: [[Phase 3|Migration/Phase-3]] — Coexistence & Migration.