# Phase 4: Kernel Dominance

**Duration**: 4+ months  
**Goal**: Make the Rust kernel the primary execution environment and reduce TypeScript to a thin orchestration and presentation layer.

---

## Objectives

1. Move session persistence, memory, and context into Rust
2. Launch a headless Rust-native REPL mode
3. Introduce WASM plugin host for safe third-party extensions
4. Deprecate the TypeScript execution path
5. Achieve 95%+ tool execution in Rust

---

## Major Initiatives

| Initiative                    | Description                                      | Timeline    |
|-------------------------------|--------------------------------------------------|-------------|
| Persistent State in Rust      | Session files, memory, context managed by kernel | Month 1–2   |
| Headless REPL                 | `claude --headless` using only Rust              | Month 2     |
| WASM Plugin Host              | Safe, sandboxed plugin execution                 | Month 3     |
| TypeScript Deprecation        | Gradual removal of execution logic               | Month 3–4   |
| Formal Verification           | Critical state machine paths (Kani / Creusot)    | Month 4+    |

---

## Success Criteria

- TypeScript layer becomes < 30% of runtime code
- Headless mode used by SDKs and CI systems
- WASM plugins accepted into the public registry

---

## Long-Term Vision

By the end of Phase 4, Claude Code will be a **Rust-first system** with TypeScript providing the delightful terminal experience and dynamic extensibility layer.

---

*This concludes the phased migration plan.*