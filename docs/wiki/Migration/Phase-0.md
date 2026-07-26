# Phase 0: Foundation

**Duration**: 4 weeks  
**Goal**: Establish the Rust workspace, define formal contracts, and create the integration bridge.

---

## Objectives

1. Create the Rust monorepo structure
2. Define the JSON-RPC contract between TypeScript and Rust
3. Generate TypeScript bindings from Rust types
4. Implement a minimal viable `RustBridge`
5. Set up CI, testing, and documentation infrastructure

---

## Deliverables

| Deliverable                        | Description                                      | Owner     |
|------------------------------------|--------------------------------------------------|-----------|
| `rust/` workspace                  | 4 initial crates + workspace Cargo.toml          | Core Team |
| `cc-rs-core`                       | Shared types, schemas, error types               | Core Team |
| `cc-rs-kernel` (stub)              | Basic JSON-RPC server + `tool.list`              | Core Team |
| TypeScript bindings                | Auto-generated types + Zod schemas               | Platform  |
| `RustBridge` service               | Minimal spawn + request/response implementation  | Platform  |
| ADR-001: Communication Protocol    | Decision record for JSON-RPC + future options    | Architecture |
| CI Pipeline                        | Build, test, and lint both languages             | DevOps    |

---

## Technical Tasks

### Week 1
- Initialize Cargo workspace
- Define `ToolDescriptor` and `PermissionModel` in `cc-rs-core`
- Set up `ts-rs` or `specta` for TypeScript code generation

### Week 2
- Implement minimal JSON-RPC server in `cc-rs-kernel`
- Expose `tool.list` and `health.check` methods
- Create first integration test (TypeScript → Rust)

### Week 3
- Build `RustBridge` TypeScript class
- Add feature flag `RUST_KERNEL_ENABLED`
- Document the contract in [[API-Reference/JSON-RPC|JSON-RPC Reference]]

### Week 4
- Full CI pipeline (Rust + TypeScript)
- Architecture Decision Records published
- Wiki pages for Phase 0 completed

---

## Success Criteria

- `claude --rust-kernel health` returns a successful response from the Rust process
- All generated TypeScript types compile without errors
- Contract is versioned and documented

---

## Risks & Mitigations

| Risk                        | Mitigation                              |
|-----------------------------|-----------------------------------------|
| Binding generation complexity | Start with manual types, automate later |
| Process spawn overhead      | Use a persistent daemon mode from day one |

---

*Next Phase*: [[Phase 1|Migration/Phase-1]] — Core Primitives.