# Refactoring Blueprint: Claude Code → Rust + TypeScript Modular Stack

**Title**: Deep Refactoring of Claude Code (CC-RS) into a Rust-Based Modular and Composable Architecture
**Date**: 2026-07-26
**Status**: Strategic Architecture Document — **Revised Edition (Evidence Pass)**
**Version**: 2.1.1 (v2.1 corrected current-state data, narrowed scope, deepened interface/security/risk sections; v2.1.1 applies the post-review accuracy pass — see §0.1)

> **Review verdict carried into this revision**: *Approve the architectural direction (hybrid Rust core for correctness/perf/safety, TypeScript for UX/extensibility). Reject v2.0 as an implementation-ready plan.* v2.1 exists to close the gaps identified in that review before any Rust production code is written. See §0 for a full changelog against v2.0.

---

## 0. Changelog: v2.0 → v2.1 (What Changed and Why)

v2.0 was reviewed against the actual repository snapshot. The review's findings are incorporated here verbatim in spirit; each is addressed below.

| # | v2.0 Problem | v2.1 Fix |
|---|---|---|
| 1 | Current-state inventory conflated file **size in KB** with **lines of code** (`QueryEngine.ts` claimed ~46k LOC, `Tool.ts` claimed ~29k LOC) | §2.1 now reports verified line counts from the actual repo (`QueryEngine.ts` = 1,295 lines / 46.6 KB; `Tool.ts` = 792 lines / 29.5 KB; `commands.ts` = 754 lines / 25.2 KB), with the KB-vs-LOC mistake called out explicitly |
| 2 | Sandbox described as a "thin adapter + env vars" | §2.3 replaces this with an accurate description of `src/utils/sandbox/sandbox-adapter.ts` (985 lines) and its actual responsibilities |
| 3 | Rust `Tool` trait treated as a 1:1 port of `Tool.ts` | §5.3 splits the tool abstraction into seven narrower interfaces before any Rust porting begins |
| 4 | Roadmap escalated straight to a "Rust Kernel" owning execution, session state, streaming, MCP, LSP, sandboxing, tools, telemetry, and plugins | §3 and §5 replace "Rust Kernel" with **Rust Capability Services** — a narrower, incrementally-provable scope. Kernel-level ownership is deferred to a possible future phase, gated on evidence |
| 5 | JSON-RPC surface listed 8 methods with no versioning, cancellation, streaming, or failure-mode semantics | §8 expands the protocol contract to cover versioning, cancellation, backpressure, partial output, idempotency, and degraded-mode behavior |
| 6 | Performance targets (e.g., "Bash spawn + capture: 3ms", "File read 100MB: 8ms") presented as targets with no baseline | §7 reframes these as **hypotheses**, gated behind a required Phase 0 benchmarking effort; the numbers are removed as commitments |
| 7 | Security model was Linux-only (Landlock/seccomp) and omitted TOCTOU, symlinks, fd inheritance, cross-platform behavior, credential isolation | §6 is substantially expanded, including an explicit macOS/Linux/WSL parity requirement and a "uniform Linux-style OS-level enforcement does not exist across macOS/WSL; parity must be designed and verified per platform, not assumed" caveat (§6.2 details the per-platform primitives that *do* exist — e.g. Seatbelt/`sandbox-exec` on macOS, Linux primitives inherited inside the WSL VM) |
| 8 | Risk matrix omitted distribution/signing, protocol drift, plugin ecosystem breakage detail, rollback strategy | §10 adds 10 additional risks identified in review |
| 9 | Component inventory said "See original table" | §9 is now a real, filled-in inventory |
| 10 | Immediate next steps recommended approving v2.0 for execution within 7 days | §14 replaces this with a Phase 0 evidence-gathering plan; **this document explicitly does not request approval to begin Rust production coding** |

**Approval status of this revision**: *Draft — for review.* Phase 0 (§14) must be completed and its outputs attached to this document before any phase that produces Rust code intended for production use.

### 0.1 Changelog: v2.1 → v2.1.1 (Post-Review Accuracy Pass)

v2.1 was reviewed and assessed as "approve as a revised strategic draft, with small factual/wording fixes before it can be treated as authoritative." Those fixes are applied here; none of them change the architectural direction.

| # | v2.1 Issue | v2.1.1 Fix |
|---|---|---|
| 1 | Tool count stated as "43 tool implementations" / "43 subdirectories confirmed" | §2.1 now reports the measured figure: `src/tools/` has **42** first-level subdirectories, of which **~40** are tool implementations (`shared/` and `testing/` are not tools) |
| 2 | Terminal UI row retained the stale, unverified "~140 files" | §2.1 now reports measured counts: `components/` = **389** TS/TSX files, `ink/` = **96**, **485** combined; categorization of which are genuinely UI-owned is flagged as Phase 0 work |
| 3 | Changelog item 7 said "no OS-level enforcement exists on macOS/WSL today", contradicting §6.2 | Softened to "uniform Linux-style OS-level enforcement does not exist across macOS/WSL; parity must be designed and verified per platform," consistent with §6.2's Seatbelt/`sandbox-exec` and WSL discussion |
| 4 | §8.2 pre-selected Rust `serde` + `ts-rs` as schema source of truth, ahead of the Phase 0 transport/IDL ADR | §8.2 (and §12.3) now require *a* single source of truth — language-neutral IDL/JSON Schema **or** Rust-derived — with the choice deferred to the Phase 0 ADR |
| 5 | §11 sandbox divergence target of "0%" was not operational, and conflicted with "near-zero divergence" elsewhere | §11, §5.5, and §9 now use a single formulation: **0 unexplained high/critical divergences**, with intentional divergences documented, reviewed, and test-covered |
| 6 | §9 titled "Component Inventory & Ownership" but deliberately listed no owners | Retitled **"Component Inventory & Migration Responsibilities"**, with an explicit note that owners are TBD by engineering management during Phase 0 staffing |

---

## 1. Executive Summary

This document provides an architectural blueprint for evolving the existing TypeScript/Bun-based Claude Code CLI toward a hybrid Rust + TypeScript stack, where measurable evidence — not architectural aspiration — gates each migration step.

**Core Principle** (unchanged from v2.0, and the part of the original proposal we consider sound):
> **"Rust for correctness, performance, and safety-critical execution surfaces. TypeScript for flexibility, developer experience, and dynamic extensibility."**

### 1.1 What is different about v2.1's ambition level

v2.0 aimed for a "Rust Kernel" that would eventually own execution, session state, LLM streaming, MCP/LSP clients, sandboxing, tools, telemetry, and plugin execution. That is too much surface area to commit to before a single migrated component has proven itself in production.

v2.1 instead proposes:

- **Rust Capability Services**: a small number of narrowly-scoped, independently deployable Rust components (process execution, filesystem primitives, search, sandbox policy evaluation) that TypeScript continues to orchestrate.
- A **decision point**, not a roadmap commitment, for whether execution-engine/session-state ownership ever moves to Rust. That decision is deferred until Phase 1–2 produce evidence (§5, §14).

### 1.2 Deliverables of this document (v2.1)

- A corrected current-state inventory (§2)
- A narrower, capability-service-oriented target architecture (§3)
- A tool-abstraction decomposition that precedes any tool porting (§5.3)
- A materially deeper interface contract (§8)
- A cross-platform-aware security model (§6)
- An expanded risk matrix (§10)
- A real component inventory (§9)
- A Phase 0 evidence plan that must run before Rust production code is written (§14)

---

## 2. Current State Analysis (Corrected)

### 2.1 Technology Stack Breakdown — Verified

The table below reports **measured** line counts and file sizes from the repository at the reviewed commit, not estimates. Where v2.0 quoted "LOC" figures, those numbers were actually file sizes in KB; this table separates the two and flags the discrepancy.

| Layer | Technology | Verified LOC | File Size | Critical Files | Risk Level |
|---|---|---|---|---|---|
| Runtime | Bun + TypeScript (strict) | — | — | `main.tsx`, `QueryEngine.ts` | Medium |
| CLI Framework | Commander.js + custom parsing | `commands.ts`: 754 | 25.2 KB | `commands.ts`, `main.tsx` | Low |
| Terminal UI | React 18 + Ink | `components/`: **389** TS/TSX files; `ink/`: **96** TS/TSX files (**485** combined) | — | `components/`, `ink/` | Low |
| Core LLM Engine | `QueryEngine` + streaming | **1,295** (not ~46,000) | 46.6 KB | `QueryEngine.ts` | **High** (coupling, not raw size) |
| Tool System | `Tool.ts` + **~40** tool implementation directories | **792** (not ~29,000) | 29.5 KB | `Tool.ts`, `tools/` (**42** first-level subdirectories measured, including the non-tool `shared/` and `testing/` directories) | **High** |
| Permission System | Runtime checks + hooks | not yet measured | — | `hooks/toolPermission/` | **High** |
| Sandbox | Config-driven adapter over `@anthropic-ai/sandbox-runtime` | `sandbox-adapter.ts`: 985 | — | `utils/sandbox/sandbox-adapter.ts`, `sandbox-ui-utils.ts` | **Critical** |
| Bridge / Remote | WebSocket + JWT | not yet measured | — | `bridge/` | Medium |
| MCP / LSP | SDK clients | not yet measured | — | `services/mcp/`, `services/lsp/` | Medium |
| Plugin / Skill System | Dynamic loader | not yet measured | — | `plugins/`, `skills/`, `utils/plugins/` | Medium |
| **Total `src/` (TS/TSX)** | | **~512,000 lines** | | | |

**Correction note**: v2.0's per-file "Estimated LOC" column (`~46k` for `QueryEngine.ts`, `~29k` for `Tool.ts`, `~25k` for `commands.ts`) matches those files' sizes **in kilobytes**, not their line counts. The actual line counts are two orders of magnitude smaller. This does not change the fact that the aggregate `src/` tree is large (~512k lines total across 485 UI-adjacent `components/` + `ink/` files and ~40 tool implementation directories), but it does change the prioritization logic: `QueryEngine.ts` and `Tool.ts` are important because of **coupling and responsibility sprawl**, not because they are individually enormous files. Any future revision of this document must state explicitly whether a number is a line count, a byte/KB size, or a file count, and should be regenerated with `wc -l` / `du -k` against the actual tree rather than estimated.

**Outstanding**: the "not yet measured" rows above should be filled in with real counts as part of Phase 0 (§14) rather than re-estimated. The UI file counts are raw file counts only: how many of the 485 `components/` + `ink/` files are genuinely UI-owned (versus shared utilities, hooks, or test scaffolding co-located under those trees) still requires a Phase 0 ownership/categorization audit.

### 2.2 Detailed Pain Points

| Pain Point | Current Impact | Root Cause | Severity | Evidence Status |
|---|---|---|---|---|
| Memory Safety | Occasional crashes, hard-to-debug | JavaScript runtime + complex async | High | **Anecdotal — needs incident data from telemetry/issue tracker before being cited as a KPI baseline** |
| Concurrency Bugs | Race conditions in tool loops | Event-loop + shared mutable state | High | Anecdotal — needs a concrete bug inventory |
| Sandbox Enforcement Gaps | Enforcement depends on an external TS/runtime adapter rather than OS primitives on all platforms | Sandbox policy lives in TypeScript; only Linux gets kernel-level enforcement via the underlying sandbox runtime | **Critical** | See §2.3 — this is real, but the "no sandbox" framing in v2.0 was inaccurate |
| Performance Hot Paths | File I/O, grep, process spawn *may* be slow | JS overhead + child_process spawning | Unconfirmed — no baseline benchmark exists yet | Needs Phase 0 benchmarking (§7, §14) |
| Coupled Core Modules | `QueryEngine.ts` mixes SDK message shaping, transcript persistence, session IDs, slash-command preprocessing, plugin/skill loading, prompt assembly, app-state updates, file history, permissions, budget handling, structured-output retry, and feature flags | Lack of modular boundaries (not raw file size — see §2.1 correction) | Medium–High | Confirmed by reading `QueryEngine.ts` header/imports; a full dependency map is still needed |
| Tool Abstraction Overload | `Tool.ts`'s `Tool<...>` type mixes execution, input schema, permission checks, UI rendering, progress rendering, transcript search extraction, MCP/LSP metadata, auto-classifier input, concurrency behavior, and destructive/read-only classification | No separation between execution concerns and UX concerns | High | Confirmed by reading `Tool.ts` |
| Plugin Safety | Arbitrary code execution risk | Dynamic `require()` / `import()` | High | Needs a concrete threat-model writeup, not just a bullet point |
| State Inconsistency | Session state drift between components | Multiple sources of truth | Medium | Needs a concrete bug inventory |

### 2.3 What the Sandbox Actually Is Today (Corrected)

v2.0 described the sandbox as a "thin adapter + env vars." That is not accurate. `src/utils/sandbox/sandbox-adapter.ts` (985 lines) wraps `@anthropic-ai/sandbox-runtime` and is responsible for, at minimum:

- Filesystem allow/deny path configuration and resolution (`resolvePathPatternForSandbox`, `resolveSandboxFilesystemPath`)
- Network allow/deny configuration, including "managed domains only" enforcement (`shouldAllowManagedSandboxDomainsOnly`)
- Translating settings-layer configuration into a runtime sandbox config (`convertToSandboxRuntimeConfig`), with precedence across `SETTING_SOURCES` and managed settings drop-in directories
- Platform detection/branching (`getPlatform`) — sandbox behavior is not uniform across OSes today
- Ripgrep-specific sandbox configuration (via `ripgrepCommand`)
- Command exclusion lists (`addToExcludedCommands`)
- Integration points with `BashTool`, `FileEditTool`, `FileReadTool`, and `WebFetchTool` by name
- A `SandboxManager` interface and a `SandboxViolationStore` for tracking violations
- Cleanup after command execution and dependency/availability checks (warns when the underlying sandbox runtime is unavailable)

**Corrected framing**: *The current sandbox is complex and policy-rich, but enforcement is delegated to an external TypeScript/runtime adapter layer whose underlying enforcement strength varies by platform (kernel-level primitives on Linux via the sandbox runtime; weaker guarantees elsewhere). A Rust refactor should (a) preserve existing policy semantics — allow/deny lists, settings precedence, managed-settings overrides, excluded commands — and (b) improve enforcement consistency, auditability, and process supervision, rather than starting from the premise that "no sandbox" exists today.*

This means the Rust sandbox work is a **policy-preserving reimplementation with strengthened enforcement**, not a greenfield design. A parity test suite against current `sandbox-adapter.ts` behavior is required before any Rust sandbox component can replace it (see §14).

---

## 3. Target Architecture (Revised: Capability Services, Not a Kernel)

### 3.1 Why "Rust Kernel" Is Replaced With "Rust Capability Services"

A single "Rust Kernel" that eventually owns execution engine, session state, streaming, MCP, LSP, sandboxing, tools, telemetry, and plugin execution is too large a commitment to make before any part of it has shipped. It also creates an all-or-nothing dependency: if the kernel boundary design is wrong, the blast radius includes everything.

Instead, v2.1 proposes a set of **independently shippable Rust Capability Services**, each with:

- A narrow, single-purpose responsibility
- Its own crate
- Its own contract tests and fallback behavior
- The ability to be disabled/rolled back without affecting the others

TypeScript remains the **orchestrator** for the foreseeable future. Whether a Rust "execution kernel" ever becomes the orchestrator is an open question to be revisited only after Phase 1–2 evidence exists (§5.5), not a foregone conclusion baked into the architecture today.

### 3.2 Layered Architecture (Revised)

```
┌────────────────────────────────────────────────────────────────────┐
│                 TypeScript Runtime Layer (Orchestrator)            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ CLI Orchestr.│  │  Ink UI      │  │ Plugin/Skill │              │
│  │ (Commander)  │  │ (React)      │  │   Runtime    │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                 │                 │                       │
│         └─────────────────┴─────────────────┘                       │
│                           │ CapabilityBridge (versioned JSON-RPC)   │
└───────────────────────────┼─────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────────┐
│           Rust Capability Services (independently deployable)      │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐    │
│  │ ProcessExecutor   │ │ SafeFs            │ │ SearchEngine     │    │
│  │ (Bash/PS wrapper) │ │ (read/write/edit) │ │ (grep/glob)      │    │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘    │
│  ┌──────────────────────────────┐                                  │
│  │ SandboxPolicyEvaluator        │  (mirrors, then supervises,     │
│  │ (audit mode → enforce mode)   │   existing TS adapter policy)   │
│  └──────────────────────────────┘                                  │
└────────────────────────────────────────────────────────────────────┘

  ⤷ NOT IN SCOPE for this document's approved phases: execution engine,
    session state, LLM streaming, native MCP/LSP clients, plugin execution.
    These remain TypeScript-owned. Migrating them is a distinct, later
    decision gated on evidence from the capability services above.
```

### 3.3 Communication Patterns

| Pattern | Use Case | Technology | Notes |
|---|---|---|---|
| JSON-RPC over stdio | Tool execution, state sync | `serde_json` + tokio | Latency **targets removed pending Phase 0 benchmarks** — see §7 |
| Unix Domain Socket | Bridge / remote sessions (future) | `tokio::net::unix` | Not in initial scope |
| In-process FFI / N-API | Alternative to sidecar process, avoids IPC serialization cost | `napi-rs` or similar | Must be evaluated against sidecar approach in an ADR (§14) before committing |
| Shared Memory | High-frequency streaming (future) | `memmap2` + `crossbeam` | Deferred — no current component needs this; premature to design for it |
| WASM plugin host | Safer third-party plugin execution (future) | `wasmtime` | Deferred — plugin ecosystem impact needs its own design doc |

**Note on transport choice**: v2.0 assumed a stdio JSON-RPC sidecar without comparing it against N-API/native-addon integration (which Bun/Node support directly) or WASM. Since Bun already supports native FFI, an ADR comparing sidecar-process vs. in-process-native-module approaches is required in Phase 0 (§14) — the choice affects latency, packaging/distribution, and crash isolation in different ways and should not be assumed.

---

## 4. Architecture Diagrams

The diagrams in v2.0 (C4 context/container, sequence diagrams for tool execution, plugin architecture, observability, deployment) remain broadly useful as *illustrations of the target shape* and are retained conceptually. They should be **regenerated** once:

1. The capability-service scope (§3) replaces "Rust Kernel" language throughout, and
2. The transport-layer ADR (§3.3, §14) determines whether the diagrams should show a sidecar process, an in-process native module, or both.

Rather than repeat diagrams that mix corrected and uncorrected assumptions, this revision defers the diagram refresh to immediately follow the Phase 0 ADRs, so the diagrams reflect decisions rather than options.

---

## 5. Formal Refactoring Instructions (Revised, Narrower)

### 5.1 Phase 0 — Evidence and Contract Foundation (Required Before Any Production Rust Code)

This phase did not exist with sufficient weight in v2.0 and is now a hard gate. See §14 for the full checklist. Summary of deliverables:

- Corrected, re-verified component/LOC inventory (extends §2.1's partial pass)
- Documented current sandbox semantics (extends §2.3) including a policy-parity test suite
- Benchmark baselines for Bash/File/Grep/Glob paths, warm and cold, sandbox-on and sandbox-off, across macOS/Linux/WSL
- A versioned JSON-RPC (or ADR-selected alternative transport) protocol schema (§8)
- Golden/contract tests capturing current tool behavior (inputs → outputs → side effects) to serve as a regression oracle for any Rust reimplementation
- Rollback/fallback design: what happens when a Rust capability service is unavailable, crashes, or disagrees with the TS reference implementation
- ADRs: sidecar-process vs. N-API vs. WASM vs. direct Bun-native integration; sandbox enforcement approach per platform

**No Rust workspace is initialized in Phase 0.** Phase 0 output is documentation, benchmarks, and test harnesses only.

### 5.2 Phase 1 — Rust Capability Services for Leaf Primitives

Once Phase 0 artifacts exist and are reviewed:

- Initialize a minimal Rust workspace with the crates actually needed for this phase (likely `cc-rs-search`, `cc-rs-fs`, `cc-rs-proc-audit`) — not a full four-crate kernel skeleton speculatively sized for the eventual system.
- Implement in **audit/shadow mode first**: the Rust service runs alongside the existing TypeScript implementation, its output is compared against the TS result, and discrepancies are logged — but the TS result is what's actually used. This directly addresses the "prove the boundary works before depending on it" concern from the review.
- Candidates, in order of increasing risk:
  1. `SearchEngine` (grep/glob) — read-only, no side effects, easiest to validate byte-for-byte against current output
  2. `SafeFs` read/metadata helpers — read-only
  3. `ProcessExecutor` in **audit mode only** (records what it *would* do; does not replace `BashTool` execution yet)
  4. `SandboxPolicyEvaluator` mirror — evaluates policy decisions in parallel with the existing adapter and reports divergence, without enforcing anything yet

- Exit criteria for Phase 1: divergence rate between Rust and TS implementations is below an agreed threshold across the golden test suite and a period of real-world shadow traffic, for at least the read-only components.

### 5.3 Phase 2 — Split the TypeScript `Tool` Abstraction (Prerequisite for Any Tool Porting)

`src/Tool.ts`'s `Tool<...>` type is not a clean executor interface — it mixes execution, input schema, permission checks, UI/JSX rendering (`SetToolJSXFn`), progress rendering, transcript search extraction, MCP/LSP metadata, auto-classifier input, concurrency behavior, and destructive/read-only classification, and pulls in UI-layer types (`AppState`, `Theme`, React-adjacent types) directly into the same type definition as execution logic.

Porting this type to a Rust `trait Tool` as-is would either bloat the trait with UI concepts that have no business being in Rust, or silently drop responsibilities. Before any tool executor is ported, split the abstraction into:

| New interface | Owns | Lives in |
|---|---|---|
| `ToolDescriptor` | name, metadata, capability declarations | Either side (shared schema) |
| `ToolInputSchema` | Zod/JSON-schema input validation | TypeScript (schema), generated into Rust types |
| `ToolPolicy` | permission requirements, destructive/read-only classification, concurrency rules | Rust (once ported), TS today |
| `ToolExecutor` | the actual execution logic | **Migration target** — Rust for leaf tools |
| `ToolResultCodec` | serialization of results across the boundary | Shared, versioned (§8) |
| `ToolRenderer` | JSX/UI rendering of tool output | **Stays in TypeScript, always** |
| `ToolProgressEvent` | streaming progress updates | Shared schema; TS renders, Rust (if applicable) emits |

Only `ToolExecutor` (and eventually `ToolPolicy` enforcement) are migration targets. `ToolRenderer` and UI-adjacent concerns are explicitly out of scope for Rust, permanently — not just "for now."

### 5.4 Phase 3 — Migrate Selected Tool Executors (Post-Split)

Only after §5.3's split is implemented and validated against the golden test suite:

- `BashTool` executor → `ProcessExecutor` (moves from audit mode to enforcing mode)
- `GrepTool` / `GlobTool` executor → `SearchEngine` (moves from shadow mode to primary)
- File read/write/edit primitives → `SafeFs`
- Possibly notebook/file-parsing helpers, if profiling from Phase 0/1 shows them as hot paths

Each migration requires: feature flag, parity test suite passing, rollback path tested, and a defined "degraded mode" (what happens if the Rust service is missing, e.g., in an unsupported platform or a broken install).

### 5.5 Phase 4 — Sandbox/Process Supervisor (Enforcement Mode)

Move sandbox **enforcement** (not just evaluation) into Rust only after:

- `SandboxPolicyEvaluator` (§5.2) has run in shadow mode long enough to reach **0 unexplained high/critical divergences** from the existing adapter's decisions, with every intentional divergence documented, reviewed, and test-covered (§11)
- Cross-platform parity is designed for explicitly: Linux gets Landlock/seccomp; macOS and WSL need their own enforcement strategy (Seatbelt/sandbox-exec on macOS; WSL inherits Linux primitives but with virtualization caveats that must be tested, not assumed) — see §6.4
- Fallback behavior (sandbox unavailable → warn-and-continue vs. warn-and-block) matches or improves on current behavior, and is a deliberate, documented policy choice, not an accident of implementation

### 5.6 Phase 5 (Deferred, Not Committed) — Execution Engine / Session State

v2.0's Phase 2–4 proposed moving `QueryEngine`, session state, LLM streaming, and MCP/LSP clients into Rust. This document does **not** commit to that. It is listed here only as a possible future phase, to be actively re-evaluated — not assumed — after Phases 1–4 produce evidence that:

- Tool execution via Rust capability services is stable in production
- The protocol contract (§8) has proven durable across at least one breaking-change cycle
- Benchmarks (§7, once real numbers exist) show a benefit large enough to justify the coupling risk described in §2.2 (`QueryEngine.ts`'s dependencies on transcript persistence, session IDs, slash-command preprocessing, plugin/skill loading, prompt assembly, app-state updates, file history, permissions, budget handling, structured-output retry, and feature flags)
- Rollback from a Rust-owned session state back to TS-owned state has been tested at least once in a non-production environment

If this evidence does not materialize, the architecture should stop at "Rust capability services + TypeScript orchestrator" as a stable end state, not treat that as a failure to reach "kernel dominance."

---

## 6. Security & Sandboxing Model (Expanded)

### 6.1 Capability-Based Security (Retained from v2.0, with caveats)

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

This is a reasonable starting shape, but it must be extended to express the policy dimensions already present in `sandbox-adapter.ts` (settings-source precedence, managed-settings overrides, excluded-command lists, "managed domains only" mode) — otherwise a Rust reimplementation will regress functionality that exists today.

### 6.2 Sandbox Enforcement Layers — Corrected for Cross-Platform Reality

v2.0 presented Landlock + seccomp-bpf + namespaces + cgroups as *the* enforcement model. These are **Linux-only**. The current product runs on macOS and WSL as well, where none of these primitives exist in the same form. This must be designed for explicitly:

| Layer | Linux | macOS | WSL | Enforcement Point |
|---|---|---|---|---|
| Filesystem | Landlock | Sandbox profiles (Seatbelt / `sandbox-exec`, subject to deprecation risk — must be verified against current macOS versions) | Inherits Linux primitives inside the WSL VM, but interacts with the Windows filesystem via 9P/DrvFs in ways that need explicit testing | Path open/access |
| Syscalls | seccomp-bpf | No direct equivalent; rely on entitlements/sandbox profile instead | Same as Linux inside the VM | Kernel level (Linux/WSL only) |
| Namespaces | user + mount | Not available | Available inside the WSL VM | Process creation |
| Resource limits | cgroups v2 | `setrlimit`/Activity-Monitor-level controls, weaker guarantees | cgroups inside the VM | Process/container level |
| **Fallback when no OS enforcement is available** | N/A (full enforcement) | **Must be explicitly designed**: policy-only enforcement in the adapter layer, clearly labeled as weaker | **Must be explicitly designed** | Documented, not silent |

**This is the single most important correction to the security section**: v2.0 implied uniform strong sandboxing was achievable everywhere. It is not, without significant additional design work per platform. The revised plan requires either (a) accepting and clearly documenting weaker enforcement on macOS, or (b) scoping in per-platform sandboxing mechanisms as first-class design work, not a footnote.

### 6.3 Additional Threats Not Covered in v2.0

The following must be addressed in the Phase 0 threat model (§14), not deferred to implementation time:

- Path canonicalization before policy checks (relative paths, `..`, case-insensitive filesystems on macOS)
- Symlink and hardlink attacks (check-then-open TOCTOU via `openat`/`O_NOFOLLOW` semantics)
- TOCTOU between permission check and execution more generally (a capability granted for path A must not be usable for path B via a race)
- Environment variable control passed to spawned processes (secrets leakage, `PATH` manipulation)
- Inherited file descriptors across process spawn boundaries
- Working-directory handling, especially inside git worktrees and bare repositories (the existing adapter already has "worktree/bare-git protections" per code inspection — these must be preserved, not silently dropped)
- Process trees and child-process escape (a sandboxed child spawning further children that aren't covered by the same policy)
- Network egress control granularity: DNS resolution, HTTP(S) proxying, and Unix domain sockets, not just host allow-lists
- Credential and token isolation (API keys, git credentials) from sandboxed tool execution
- Git config / hooks / bare-repository hazards (arbitrary hook execution via a maliciously crafted repo)
- Policy precedence rules and managed/enterprise settings — must match current `SETTING_SOURCES` precedence exactly
- Sandbox-unavailable fallback behavior (warn vs. block) as a first-class, documented, tested policy, not an implicit default
- Audit-log integrity (can a sandboxed process tamper with its own violation log?)
- Capability expiration/revocation semantics (currently implicit; must become explicit if capabilities are to be a real security boundary)

### 6.4 Audit & Compliance

- Every sandbox decision is logged as a structured event, correlated to a trace ID (see §8, §12)
- Capability issuance is traceable to user intent or policy
- "Audit mode" (log-only, no enforcement) is not a nice-to-have — it is the **required first deployment mode** for every new Rust security-relevant component per §5.2

---

## 7. Concurrency & Performance Model (Hypotheses, Not Targets)

### 7.1 Tokio Runtime Configuration (unchanged from v2.0, still reasonable as a starting design)

- Multi-threaded scheduler with work-stealing
- Bounded thread pools for tool execution
- Separate runtime for streaming vs. blocking I/O

### 7.2 Zero-Copy & Async Patterns (unchanged, still reasonable as a starting design)

- `tokio::fs` + `mmap` for large file operations
- `async-stream` + `futures::stream` for result streaming
- `crossbeam` channels for inter-task communication

### 7.3 Performance: Baseline-First, Not Target-First

v2.0 published a performance budget table with specific millisecond figures (e.g., "Bash spawn + capture: 3ms P50", "File read 100MB: 8ms P50", "Tool invocation overhead <5ms") with no accompanying baseline measurement of the *current* system, and no stated methodology for what's included (does "3ms" include sandbox wrapping? permission checks? shell startup?). These numbers are not falsifiable as written and are removed as commitments.

**Required before any numeric target is restated in this document**:

1. Baseline the **current** TypeScript implementation for each candidate hot path (Bash spawn+capture, file read at several sizes, grep/glob on a large repo, tool invocation overhead end-to-end including permission/UI/sandbox work — not excluding it) using:
   - `hyperfine` for cold-start and command-level paths
   - Bun's built-in benchmarking for in-process TS paths
   - p50/p95/p99, separately for warm and cold cache, separately for sandbox-on and sandbox-off
   - A macOS / Linux / WSL matrix, since performance characteristics (especially process spawn and filesystem) differ meaningfully across these
2. Only after baselines exist, define Rust targets as **relative improvements with a stated confidence level** (e.g., "we expect 3–8× improvement in grep on cold cache based on ripgrep's published benchmarks vs. our current child-process-spawn approach, to be confirmed by Criterion benchmarks once ported"), and clearly separate:
   - Micro-benchmark numbers (Criterion, in isolation)
   - End-to-end numbers (including IPC/serialization cost, permission checks, sandbox wrapping, UI update cost)

This is Phase 0 work (§14) and must be completed before §5's phases proceed past the audit-mode stage.

---

## 8. Interface Contracts & API Surface (Substantially Expanded)

v2.0's JSON-RPC method table (8 methods, no versioning or failure semantics) is not sufficient to serve as the load-bearing boundary between two languages long-term. This section defines the contract dimensions that must be specified — with actual schemas — before Phase 1 ships anything beyond audit-mode shadow services.

### 8.1 Method Surface (Illustrative — Not Final; Needs Formal Schema)

| Method | Direction | Description |
|---|---|---|
| `tool.execute` | TS → Rust | Execute a tool with input + context |
| `tool.list` | TS → Rust | Discover available tools/capabilities |
| `tool.cancel` | TS → Rust | Cancel an in-flight tool execution |
| `permission.request` | Rust → TS | Ask user for permission (round trip, see §8.4) |
| `sandbox.evaluate` | TS → Rust | Ask the policy evaluator for a decision without executing (used in shadow mode, §5.2) |
| `sandbox.violation` | Rust → TS | Sandbox policy violation notification |
| `capability.negotiate` | TS ↔ Rust | Feature/version negotiation at session start (§8.2) |
| `health.check` | TS → Rust | Liveness/degraded-mode probe (§8.6) |
| `telemetry.event` | Rust → TS | Structured observability events, trace-correlated |

This list is intentionally still incomplete — it is a starting point for the Phase 0 schema-design work, not a final contract.

### 8.2 Protocol Versioning & Schema Evolution

- Every message carries an explicit protocol version (`major.minor`).
- Additive (minor) changes: new optional fields, new methods. Must not break older peers.
- Breaking (major) changes: require a negotiated capability handshake at session start (`capability.negotiate`) before either side sends versioned methods.
- A compatibility matrix (which TS runtime versions can talk to which Rust service versions) must be documented and tested in CI, not left implicit.
- Schemas must have a **single source of truth** — either a language-neutral IDL / JSON Schema from which both Rust and TypeScript types are generated, or Rust `serde`-derived schemas emitting TypeScript via `ts-rs` **if the Phase 0 transport/IDL ADR (§14) selects that approach**. What must not happen is hand-maintained types in two languages. This document does not pre-select Rust as the protocol authority; that is an ADR output, not an assumption.

### 8.3 Cancellation, Abort, and Timeout Semantics

- Every long-running request must be cancelable (`tool.cancel`), with a defined grace period before hard-kill.
- Timeout behavior must be explicit per method (not a single global timeout) — a `Bash` command and a `grep` call have very different reasonable timeout profiles.
- Cancellation must propagate to child processes (ties into §6.3's process-tree concern) — a canceled `tool.execute` must not leave orphaned sandboxed children running.

### 8.4 Streaming, Backpressure, and Partial Output

- Streaming order guarantees: chunks for a given request must arrive in order; the contract must state what happens on reordering/loss (should not happen over stdio/UDS, but must be stated).
- Backpressure: what happens when TypeScript can't consume stream chunks fast enough (e.g., UI thread busy) — buffer limits and overflow behavior must be defined.
- Partial output behavior: if a tool execution is canceled or crashes mid-stream, what has already been rendered/persisted, and how is that reconciled.
- Binary/blob transfer: JSON-RPC over stdio is not a good fit for large binary payloads (e.g., large file reads, notebook outputs) — needs either base64 with size limits, a side-channel, or a documented size ceiling with graceful degradation.

### 8.5 Reliability Semantics

- Request IDs and idempotency: retried requests (e.g., after a transient IPC failure) must be safe to resend for read-only operations, and must be explicitly marked non-idempotent for side-effecting ones (file writes, bash execution).
- Retry policy: which failures are safely retryable by the TS orchestrator vs. which must surface to the user.
- Permission-prompt round trips: `permission.request` is Rust → TS → (user interaction, potentially minutes long) → TS → Rust. The contract must define how long the Rust side waits, what happens on TS-side crash mid-prompt, and how this interacts with cancellation (§8.3).

### 8.6 Degraded / Fallback Mode

- `health.check` must let the TS orchestrator detect a missing, crashed, or version-incompatible Rust service **before** relying on it.
- Every Rust capability service must have a defined, tested TypeScript fallback path (this is largely "the current TS implementation," which is exactly why the TS implementations should not be deleted until a service has been in unconditional-primary mode for a defined burn-in period).
- Sandbox violation classes and stdout/stderr chunk semantics must be part of the schema (not just prose), so both sides can be generated from the same source of truth.

### 8.7 Error Handling Contract (Retained, Extended)

```json
{
  "code": -32000,
  "message": "Sandbox violation: write to /etc/passwd denied",
  "data": {
    "violation_type": "landlock_fs",
    "path": "/etc/passwd",
    "capability_required": "fs.write:/etc",
    "platform": "linux",
    "enforcement_mode": "enforce",
    "protocol_version": "1.2"
  }
}
```

Additions vs. v2.0: `platform` (since enforcement differs by OS, §6.2), `enforcement_mode` (audit vs. enforce, §5.2/§6.4), and `protocol_version` (§8.2).

---

## 9. Component Inventory & Migration Responsibilities (Filled In)

This replaces v2.0's placeholder ("See original table"). This is a **starting inventory**, to be corrected and extended as Phase 0 measurement work proceeds — cells marked "TBD" require Phase 0 investigation, not invention.

> **On ownership**: this table deliberately assigns *migration responsibilities* (phase, risk, parity requirement, fallback) but **no named owners**. Per-component ownership is an organizational decision — **Owner: TBD by engineering management during Phase 0 staffing (§14)** — and is intentionally out of scope for an architecture document.

| Component | Current TS Location | Proposed Rust Crate/Module | Migration Phase | Risk Level | Test Coverage Today | Parity Requirement | Fallback Behavior |
|---|---|---|---|---|---|---|---|
| Search (grep/glob) | `src/tools/GrepTool/`, `src/tools/GlobTool/` | `cc-rs-search` | Phase 1 (shadow) → Phase 3 (primary) | Medium | TBD (Phase 0 audit) | Byte-identical output ordering and match semantics vs. current ripgrep wrapper | Fall back to existing TS/ripgrep wrapper on divergence or crash |
| File read/metadata | `src/tools/FileReadTool/` | `cc-rs-fs` (read-only surface first) | Phase 1 (shadow) → Phase 3 | Medium | TBD | Identical content, encoding, and truncation behavior | Fall back to TS implementation |
| File write/edit | `src/tools/FileEditTool/`, `src/tools/FileWriteTool/` | `cc-rs-fs` (write surface, later) | Phase 3, after read surface is stable | High (side-effecting) | TBD | Identical diff/patch semantics, permission checks, and sandbox interaction | Fall back to TS; write path stays TS-primary longer than read path |
| Process execution (Bash) | `src/tools/BashTool/` | `cc-rs-proc` | Phase 1 (audit only) → Phase 3 (enforce) | **High** | TBD | Identical stdout/stderr interleaving, exit codes, timeout behavior, sandbox interaction | Audit mode never blocks; TS remains authoritative until parity proven |
| Process execution (PowerShell) | `src/tools/PowerShellTool/` | Likely deferred — Windows-only concerns, low current usage assumed (TBD, verify) | Deferred | Medium | TBD | TBD | TS-only until scoped |
| Sandbox policy evaluation | `src/utils/sandbox/sandbox-adapter.ts` | `cc-rs-sandbox-eval` | Phase 1 (shadow) → Phase 4 (enforce) | **Critical** | TBD | Must match `convertToSandboxRuntimeConfig` decisions exactly across all `SETTING_SOURCES` precedence cases | Never enforces until shadow mode shows 0 unexplained high/critical divergences over a defined burn-in window (§11) |
| Sandbox enforcement (OS-level) | External (`@anthropic-ai/sandbox-runtime`) | Possibly wraps or replaces this dependency; TBD via ADR | Phase 4 | **Critical** | TBD | Platform parity (§6.2) — explicit design needed for macOS/WSL, not assumed | Falls back to current adapter/runtime dependency |
| Tool abstraction (`Tool<...>`) | `src/Tool.ts` | N/A directly — split first (§5.3) into `ToolDescriptor`/`ToolPolicy`/`ToolExecutor`/etc. | Phase 2 (prerequisite) | High (coupling risk) | TBD | Must preserve all current tool behaviors through the split, verified via golden tests | N/A — this is a TS-side refactor before Rust involvement |
| `QueryEngine` / session state | `src/QueryEngine.ts` | Not proposed for migration in this document (§5.6) | Deferred, evidence-gated | Very High | TBD | N/A until evidence phase | N/A |
| MCP client | `src/services/mcp/` | Not proposed for migration in this document | Deferred | Medium | TBD | N/A | N/A |
| LSP client | `src/services/lsp/` | Not proposed for migration in this document | Deferred | Medium | TBD | N/A | N/A |
| Plugin/skill loader | `src/plugins/`, `src/skills/`, `src/utils/plugins/` | Not proposed for migration in this document; WASM host remains a future idea, not a committed phase | Deferred | High (ecosystem-breakage risk) | TBD | N/A | N/A |
| Bridge (WebSocket/JWT) | `src/bridge/` | Not proposed for migration in this document | Deferred | Medium | TBD | N/A | N/A |

**Owner column intentionally omitted**: assigning named owners is an organizational decision outside the scope of this architecture document and should be filled in by engineering management when Phase 0 is staffed.

---

## 10. Risks, Mitigations & Risk Matrix (Expanded)

### 10.1 Original Risks (Retained)

| Risk ID | Risk Description | Probability | Impact | Score | Mitigation Strategy |
|---|---|---|---|---|---|
| R01 | IPC/transport latency regression | Medium | High | 12 | Baseline first (§7); ADR comparing sidecar vs. in-process native module before committing to a transport |
| R02 | Plugin compatibility breakage | High | High | 16 | Plugin system is explicitly out of scope for migration (§5.6); dual execution mode not needed if plugins aren't touched |
| R03 | Overly strict sandbox policies | Medium | Medium | 9 | Audit mode is mandatory first stage (§5.2, §6.4) for every security-relevant component |
| R04 | Rust learning curve slows velocity | High | Medium | 12 | Narrow initial scope (capability services, not a kernel) reduces the surface team needs to learn at once |
| R05 | State synchronization bugs | High | High | 16 | Session/state migration is explicitly deferred (§5.6) until tool-level migration proves the boundary works |
| R06 | Performance regression during coexistence | Medium | High | 12 | Feature flags per component + shadow-mode comparison before any enforcement/primary switch |

### 10.2 Additional Risks Identified in Review (New)

| Risk ID | Risk Description | Probability | Impact | Score | Mitigation Strategy |
|---|---|---|---|---|---|
| R07 | Binary distribution & code signing complexity (Rust binaries per-platform, notarization on macOS) | High | High | 16 | Scope a distribution/signing design in Phase 0 ADRs; consider whether N-API avoids a separate binary entirely |
| R08 | Native dependency installation failures (users on unsupported platforms/architectures, missing build toolchains) | Medium | High | 12 | Every capability service must degrade gracefully to the existing TS fallback (§8.6) rather than hard-fail install |
| R09 | Platform parity gaps (macOS/WSL sandbox enforcement weaker than Linux, §6.2) | High | Critical | 20 | Explicit per-platform design work in Phase 0/4; document (not hide) any enforcement gap |
| R10 | Rust/TS protocol drift over time | Medium | High | 12 | Schema-as-source-of-truth with generated types (§8.2); contract tests in CI on every PR touching either side |
| R11 | Loss of existing sandbox policy semantics during reimplementation | Medium | Critical | 16 | Shadow-mode divergence testing against `sandbox-adapter.ts` (§5.2, §9) before any cutover |
| R12 | Auth/API behavior regressions when MCP/LSP/Anthropic API clients are eventually touched | Low (currently out of scope) | High | — | Not applicable while these remain TS-owned (§5.6); re-assess if that changes |
| R13 | Telemetry privacy/compliance changes from adding OpenTelemetry tracing across a new language boundary | Medium | Medium | 9 | Telemetry schema review by whoever owns privacy/compliance before Phase 1 ships trace data |
| R14 | Build reproducibility (Rust toolchain pinning, cross-compilation matrix, Bun+Cargo build orchestration) | Medium | Medium | 9 | Pin toolchains via `rust-toolchain.toml`; add CI matrix covering the platform set from §6.2 |
| R15 | Supply-chain / license / IP concerns introducing new Rust crate dependencies | Low | Medium | 6 | Dependency review process (license scan) as part of Phase 0/1 CI setup |
| R16 | No tested rollback strategy once a component reaches "enforce"/"primary" mode | Medium | High | 12 | Explicit rollback test required as an exit criterion for every phase transition (§5.2–§5.5) |
| R17 | Degraded-mode ambiguity: unclear behavior when a Rust sidecar/service fails mid-session | Medium | High | 12 | `health.check` + defined fallback behavior is a required schema element (§8.6), not optional |

---

## 11. Success Metrics & KPIs (Revised — Baselines Required Before Targets)

v2.0 published target numbers (e.g., cold start <600ms, tool overhead <5ms, 85%+ of tool executions via Rust) alongside baselines that were not clearly sourced. This revision keeps the metric *categories* but removes unsourced numeric targets until Phase 0 baselining (§7, §14) produces real numbers.

| Metric | Baseline (TS) | Target (Hybrid) | Measurement | Status |
|---|---|---|---|---|
| Cold start time (`claude -p`) | **To be measured in Phase 0** | TBD, set relative to measured baseline | `hyperfine` | Not yet measured |
| Tool execution overhead (end-to-end, including permission/UI/sandbox) | **To be measured in Phase 0** | TBD | Custom benchmark, matches §7.3 methodology | Not yet measured |
| Sandbox policy divergence (Rust shadow vs. TS adapter) | N/A (new metric) | **0 unexplained high/critical divergences** before any enforcement cutover (§5.2, §9). Any *intentional* divergence from current TS behavior (e.g. fixing an existing permissive bug) must be documented, reviewed, and covered by a regression test before it counts as explained | Shadow-mode comparison logging, plus a reviewed divergence register | New |
| Sandbox violations (false positives after Rust cutover) | N/A | To be set after baseline false-positive rate under current adapter is known | Telemetry | Not yet measured |
| Memory-safety incidents | **Needs sourcing from incident tracker/issue history**, not asserted as "occasional" | 0 for migrated components | Production monitoring | Needs sourcing |
| % of tool executions via Rust (post cutover) | 0% | Set per-component after Phase 3 exit criteria (§5.4), not a single global 85% figure | Feature flag analytics | Revised — single aggregate target removed as premature |
| Plugin ecosystem breakage rate | N/A | N/A — plugins out of scope (§5.6) | — | Removed as a KPI while plugins aren't being touched |

---

## 12. Testing, Observability & Developer Experience Strategy

### 12.1 Testing Strategy

- **Rust**: property-based testing (`proptest`), fuzzing (`cargo-fuzz`) for parser/protocol-boundary code, integration tests against real sandbox primitives per platform (§6.2)
- **TypeScript**: maintain existing test suite; add contract tests against the Rust JSON-RPC (or ADR-chosen transport) schema (§8)
- **Cross-language golden tests**: for every capability service, a golden test suite captures current TS-tool input/output/side-effect behavior and is run against both implementations during shadow mode (§5.2) — this is the primary de-risking mechanism for this whole migration and should be built before any Rust service code, not after
- **End-to-end**: matrix of permission modes × sandbox policies × platforms (macOS/Linux/WSL)

### 12.2 Observability

- OpenTelemetry tracing across both runtimes, with trace IDs propagated through the JSON-RPC contract (§8.7)
- Structured JSON logs with trace correlation
- A shadow-mode divergence dashboard specifically for Phase 1 (distinct from a general violation dashboard) — this is the operational signal that gates every phase transition in §5

### 12.3 Developer Experience

- `cargo xtask` (or equivalent) for common development tasks, once a Rust workspace exists
- Generated TypeScript types from whichever schema source the Phase 0 ADR selects (language-neutral IDL/JSON Schema, or Rust `serde` + `ts-rs`) — a single schema source of truth (§8.2), not hand-synced types
- Documentation of the shadow-mode/audit-mode workflow so contributors understand why a "finished" Rust component isn't yet load-bearing

---

## 13. Future Roadmap & Extensibility (Explicitly Speculative)

These ideas from v2.0 are retained as **long-horizon possibilities**, explicitly not committed roadmap items, and explicitly not a justification for widening current-phase scope:

- WASM plugin host, if and when plugin-ecosystem safety becomes a proven, prioritized problem
- Distributed agent coordination, if a concrete use case emerges
- Formal verification (`Kani`/`Creusot`) of critical state-machine paths, if/when a Rust-owned state machine exists at all (see §5.6 — not yet decided)
- Execution-engine/session-state migration (§5.6) — deferred, evidence-gated, not assumed

---

## 14. Conclusion & Immediate Next Steps

### 14.1 Verdict

**Approve the architectural direction** (hybrid Rust capability services + TypeScript orchestrator, gradual coexistence, capability-based security framing). **Do not approve a "Rust Kernel" commitment**, and **do not begin Rust production coding** based on this document alone.

**Status: Needs the Phase 0 evidence pass below before any phase in §5 beyond planning may start.**

### 14.2 Phase 0 Checklist (Required, in Rough Priority Order)

1. Re-run and complete the current-state inventory (§2.1) for all "not yet measured" rows, and re-verify the corrected figures already given here.
2. Document current sandbox semantics exhaustively (§2.3, §6.3) and build the policy-parity golden test suite against `sandbox-adapter.ts`.
3. Establish benchmark baselines (§7.3) for Bash/File/Grep/Glob paths — cold/warm, sandbox on/off, macOS/Linux/WSL.
4. Write a threat model covering §6.3's list in full, with explicit per-platform sandbox-enforcement design decisions (§6.2).
5. Define the versioned protocol contract (§8) with real schemas (not a method-name table), including cancellation, streaming, backpressure, and degraded-mode semantics.
6. Write ADRs: (a) sidecar-process vs. N-API vs. WASM vs. direct Bun-native integration; (b) per-platform sandbox enforcement approach; (c) binary distribution & signing strategy (R07).
7. Build the cross-language golden test harness (§12.1) before writing any Rust service code intended to replace existing behavior.
8. Identify and scope exactly one narrow pilot migration — recommendation: **read-only search (grep/glob) in shadow mode** — as the first thing actually built, per §5.2.
9. Only after the above: initialize a minimal Rust workspace scoped to that single pilot, not a four-crate skeleton for the eventual full system.

### 14.3 What Changed From v2.0's "Immediate Recommended Actions"

v2.0 asked for approval of the full document and initialization of the Rust workspace within 7 days. v2.1 replaces that with the checklist above and does not propose a timeline for Rust workspace initialization until item 8 (pilot scoping) is complete — timeline estimates before that point would be speculative in the same way the original performance targets were.

---

*This document supersedes version 2.0. Diagrams from v2.0 are retained conceptually (§4) pending regeneration once the Phase 0 ADRs (§14.2, item 6) are resolved. All numeric current-state and performance claims in this revision are either sourced from direct repository inspection (line counts, file sizes, sandbox adapter responsibilities) or explicitly marked as unmeasured/TBD — no invented or estimated figures are presented as facts.*

**Document Location**: `/home/user/CC-RS/REFACTORING_BLUEPRINT.md` (v2.1)
