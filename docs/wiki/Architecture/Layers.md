# System Layers

## 1. TypeScript Runtime Layer

### Responsibilities
- User interface (React + Ink)
- CLI argument parsing and lifecycle management
- Dynamic plugin and skill loading
- Feature flag evaluation (GrowthBook)
- Bridge coordination with IDEs and remote sessions
- Presentation of permission prompts and setup screens

### Key Components
- `main.tsx` + Commander.js
- `components/` (140+ Ink components)
- `plugins/`, `skills/`
- `bridge/`
- `services/analytics/`

### Communication
Exposes a thin `RustBridge` service that communicates with the Rust kernel via JSON-RPC.

---

## 2. Rust Kernel Layer

### Responsibilities
- Deterministic agentic execution loop
- Tool execution with strong sandboxing
- Permission capability enforcement
- High-performance file, process, and search operations
- Native protocol clients (MCP, LSP)
- Session state machine
- Structured telemetry

### Key Subsystems
- Execution Engine
- Tool Registry + Capability Model
- Sandbox Manager
- SafeFs + ProcessExecutor + SearchEngine
- PermissionKernel
- Native MCP / LSP clients
- TelemetrySink

### Communication
Implements a JSON-RPC 2.0 server over stdio (and optionally Unix sockets or shared memory).

---

## 3. Boundary & Contracts

The boundary between layers is **formal and versioned**:

- All tool execution goes through the Rust kernel
- Permission decisions are made in Rust (with user prompts delegated to TypeScript)
- State changes are pushed from Rust to TypeScript via events
- TypeScript remains the source of dynamic configuration and UX

---

## 4. Future Layers (Planned)

- **WASM Plugin Host** (inside Rust kernel)
- **Distributed Coordinator** (for agent swarms)
- **WebAssembly UI** (optional alternative to Ink)

---

*This page complements the high-level [Architecture Overview](Overview.md).*