# Architecture Overview

## High-Level Vision

The Claude Code Hybrid system separates concerns into two primary layers:

- **Rust Kernel** — The deterministic, high-performance, security-hardened execution engine.
- **TypeScript Runtime** — The dynamic, extensible, user-facing orchestration and presentation layer.

This separation enables:
- Compile-time safety guarantees where they matter most
- Zero-cost abstractions for I/O, search, and process execution
- Strong sandboxing using OS primitives (Landlock, seccomp, namespaces)
- Rich, dynamic extensibility through plugins and skills
- Gradual migration without breaking existing functionality

---

## Layered Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                 TypeScript Runtime Layer                     │
│  • CLI Orchestration (Commander.js)                          │
│  • React + Ink Terminal UI                                   │
│  • Plugin & Skill System                                     │
│  • Bridge to IDEs / Remote Control                           │
│  • Dynamic Feature Flags & Analytics                         │
└───────────────────────────────┬──────────────────────────────┘
                                │ JSON-RPC 2.0 / Shared Memory
                                ▼
┌──────────────────────────────────────────────────────────────┐
│                   Rust Kernel Layer                          │
│  • Execution Engine (State Machine + Streaming)              │
│  • Tool System (Trait-based + Capability Model)              │
│  • Sandbox Manager (Landlock + seccomp + cgroups)            │
│  • High-Performance Primitives (fs, proc, search)            │
│  • Native Protocol Clients (MCP, LSP, Anthropic)             │
│  • Permission Kernel & Telemetry                             │
└──────────────────────────────────────────────────────────────┘
```

---

## Communication Between Layers

| Mechanism            | When to Use                          | Latency Target | Implementation          |
|----------------------|--------------------------------------|----------------|-------------------------|
| JSON-RPC over stdio  | Tool execution, state sync           | < 2ms          | `serde_json` + tokio    |
| Shared Memory        | High-frequency streaming (future)    | < 200µs        | `memmap2` + `crossbeam` |
| Unix Domain Socket   | Bridge / remote sessions             | < 1ms          | `tokio::net::unix`      |

All communication is **strongly typed** and **versioned**.

---

## Core Subsystems

### Rust Kernel
- [Rust Kernel Subsystems](Rust-Kernel.md)

### TypeScript Runtime
- [TypeScript Runtime Subsystems](TypeScript-Runtime.md)

---

## Design Goals

| Goal                    | Rust Contribution                     | TypeScript Contribution               |
|-------------------------|---------------------------------------|---------------------------------------|
| Safety                  | Memory safety, capability model       | Runtime permission prompts            |
| Performance             | Zero-copy I/O, native tools           | Fast startup, dynamic loading         |
| Extensibility           | Formal Tool trait + WASM host (future)| Plugin/Skill loader                   |
| Sandboxing              | Landlock + seccomp enforcement        | Policy configuration & user consent   |
| Observability           | Structured tracing + metrics          | Analytics events & GrowthBook flags   |

---

## Next Steps

- Read the [detailed layer breakdown](Layers.md)
- Explore the [Rust Kernel documentation](Rust-Kernel.md)
- Review the [Migration Roadmap](../Migration/Roadmap.md)