# Phase 0: Evidence & Contract Foundation

**Duration**: 4 weeks  
**Goal**: Establish evidence baselines, formal contracts, and test harnesses — **no Rust workspace is initialized in this phase**.

> **Per [REFACTORING_BLUEPRINT.md](../REFACTORING_BLUEPRINT.md) §14**: Phase 0 output is documentation, benchmarks, and test harnesses only. No Rust code intended for production use is written in this phase.

---

## Objectives

1. Complete the current-state inventory (component sizes, LOC, ownership)
2. Document current sandbox semantics and build the policy-parity test suite
3. Establish benchmark baselines for Bash/File/Grep/Glob paths
4. Define the versioned JSON-RPC (or ADR-selected alternative) protocol contract
5. Build the cross-language golden test harness
6. Write required ADRs (transport, sandbox, distribution)
7. Scope exactly one narrow pilot migration (recommended: read-only grep/glob in shadow mode)

---

## Deliverables

| Deliverable | Description | Owner |
|-------------|-------------|-------|
| Corrected component inventory | All "not yet measured" rows filled in | Core Team |
| Sandbox semantics documentation | Exhaustively document `sandbox-adapter.ts` behavior | Core Team |
| Policy-parity test suite | Golden tests against current adapter | Core Team |
| Benchmark baselines | Bash/File/Grep cold/warm, sandbox on/off, macOS/Linux/WSL | Platform |
| Protocol contract schema | Versioned JSON-RPC with cancellation, streaming, backpressure, degraded-mode semantics | Architecture |
| Transport ADR | sidecar-process vs. N-API vs. WASM vs. direct Bun-native | Architecture |
| Sandbox ADR | Per-platform enforcement approach | Architecture |
| Distribution ADR | Binary distribution & signing strategy | DevOps |
| Golden test harness | Cross-language tests capturing current tool behavior | Platform |
| Phase 1 pilot scope | Read-only search (grep/glob) shadow mode scoping document | Architecture |

---

## Technical Tasks

### Week 1
- Re-run component inventory for all "not yet measured" rows
- Document `sandbox-adapter.ts` responsibilities exhaustively (§2.3, §6.3 of blueprint)
- Begin policy-parity test suite against adapter

### Week 2
- Establish benchmark baselines for hot paths:
  - Bash spawn + capture (cold/warm, sandbox on/off)
  - File read at multiple sizes
  - Grep/glob on a large repository
  - Across macOS/Linux/WSL matrix
- Document settings-source precedence and managed-settings overrides

### Week 3
- Define versioned protocol contract with real schemas (§8 of blueprint)
- Write transport ADR comparing sidecar-process vs. N-API vs. WASM vs. direct Bun-native
- Begin golden test harness development

### Week 4
- Write sandbox ADR for per-platform enforcement approach
- Write distribution ADR for binary distribution & signing
- Complete golden test harness
- Scope Phase 1 pilot (read-only search shadow mode)

---

## Success Criteria

- All "not yet measured" inventory rows filled with measured values
- Benchmark methodology documented and reproducible
- Protocol contract schema complete (not a method-name table — real schemas)
- At least one ADR approved
- Golden test harness can compare TS and Rust outputs for the pilot scope
- **No Rust workspace initialized** — this phase produces documentation, evidence, and test infrastructure only

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Binding generation complexity | Start with manual types, automate later |
| Incomplete benchmark coverage | Document methodology for external validation |
| ADR decisions blocking progress | Staged ADRs — some can be provisional |

---

## Next Steps

After Phase 0 completes and its artifacts are reviewed:

- Initialize a **minimal** Rust workspace scoped to the Phase 1 pilot only
- Implement in **audit/shadow mode first** — Rust runs alongside TS, output is compared, discrepancies are logged, but TS remains authoritative

*See [Phase 1: Core Primitives](Migration/Phase-1.md) for the post-Phase-0 plan.*
