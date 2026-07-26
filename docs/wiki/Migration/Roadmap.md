# Migration Roadmap

## Overview

The refactoring follows a **four-phase, incremental** strategy designed to minimize risk and allow coexistence of the old and new systems.

---

## Phase Timeline

| Phase | Name                    | Duration     | Start Date   | End Date     | Key Deliverables                              | Risk Level |
|-------|-------------------------|--------------|--------------|--------------|-----------------------------------------------|------------|
| 0     | Evidence & Contract     | 4 weeks      | 2026-08-01   | 2026-08-29   | Benchmarks, ADRs, golden test harness          | Low        |
| 1     | Capability Services     | 6 weeks      | 2026-09-02   | 2026-10-14   | Grep/glob shadow mode, SafeFs audit, CI setup  | Medium     |
| 2     | Execution Engine        | 8 weeks      | 2026-10-15   | 2026-12-09   | Full agent loop, state machine, native MCP     | Medium     |
| 3     | Coexistence & Migration | 10 weeks     | 2026-12-10   | 2027-02-17   | `RustBridge`, gradual tool migration           | Medium     |
| 4     | Kernel Dominance        | 4+ months    | 2027-02-18   | 2027-06+     | Session persistence, headless mode, WASM      | Low        |

> **Note on overlaps**: Phases are sequential. Phase 1 begins only after Phase 0 deliverables are reviewed and approved per [REFACTORING_BLUEPRINT.md](../REFACTORING_BLUEPRINT.md) §14.

---

## Visual Roadmap

> The Gantt chart is planned for Phase 0 delivery. It will be added as `docs/wiki/Architecture/Migration-Gantt.md` once the Phase 0 evidence pass is complete and dates are confirmed.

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

*Next*: Read the detailed [Phase 0 plan](Phase-0.md).