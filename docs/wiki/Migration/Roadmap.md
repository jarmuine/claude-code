# Migration Roadmap

## Overview

The refactoring follows a **four-phase, incremental** strategy designed to minimize risk and allow coexistence of the old and new systems.

---

## Phase Timeline

| Phase | Name                    | Duration     | Start Date   | Key Deliverables                              | Risk Level |
|-------|-------------------------|--------------|--------------|-----------------------------------------------|------------|
| 0     | Foundation              | 4 weeks      | 2026-08-01   | Rust workspace, JSON-RPC contract, bindings   | Low        |
| 1     | Core Primitives         | 6 weeks      | 2026-08-20   | Bash, File, Grep tools + Sandbox Manager      | Medium     |
| 2     | Execution Engine        | 8 weeks      | 2026-10-01   | Full agent loop, state machine, native MCP    | Medium     |
| 3     | Coexistence & Migration | 10 weeks     | 2026-11-15   | `RustBridge`, gradual tool migration          | Medium     |
| 4     | Kernel Dominance        | 4+ months    | 2027-02-01   | Session persistence, headless mode, WASM      | Low        |

---

## Visual Roadmap

See the [[Gantt Chart|Architecture/Migration-Gantt]] in the Architecture section.

---

## Guiding Principles

1. **No Big Bang** — Old and new systems run side-by-side
2. **Feature Flags** — `RUST_KERNEL_ENABLED` controls rollout
3. **Contract First** — All interfaces are formally defined before implementation
4. **Test Parity** — Every ported component must pass existing test suites
5. **Observability** — Full tracing from day one

---

## Success Criteria by Phase

- **Phase 0**: Rust kernel can be spawned and responds to `tool.list`
- **Phase 1**: `claude -p "run ls"` executes entirely in Rust sandbox
- **Phase 2**: Full interactive REPL works with Rust execution engine
- **Phase 3**: 60%+ of tool calls routed through Rust
- **Phase 4**: TypeScript becomes thin orchestration layer

---

## Risk Mitigation

| Risk                        | Mitigation Strategy                     | Owner      |
|-----------------------------|-----------------------------------------|------------|
| Performance regression      | Shared memory path + A/B testing        | Platform   |
| Plugin breakage             | Dual execution mode for 2 versions      | Extensibility |
| Overly strict sandbox       | Audit mode + gradual policy tightening  | Security   |
| State synchronization bugs  | Event sourcing + single source of truth | Core       |

---

*Next*: Read the detailed [[Phase 0|Migration/Phase-0]] plan.