# Claude Code Hybrid Refactoring Wiki

**Welcome to the official wiki for the CC-RS Rust + TypeScript refactoring project.**

This wiki serves as the living documentation hub for the transformation of Claude Code into a high-performance, secure, and modular hybrid architecture.

---

## Quick Navigation

### Core Documentation
- [[Architecture Overview|Architecture/Overview]]
- [[System Context & Layers|Architecture/Layers]]
- [[Rust Kernel Subsystems|Architecture/Rust-Kernel]]
- [[TypeScript Runtime Subsystems|Architecture/TypeScript-Runtime]]

### Migration
- [[Migration Roadmap|Migration/Roadmap]]
- [[Phase 0: Foundation|Migration/Phase-0]]
- [[Phase 1: Core Primitives|Migration/Phase-1]]
- [[Phase 2: Execution Engine|Migration/Phase-2]]
- [[Phase 3: Coexistence|Migration/Phase-3]]
- [[Phase 4: Kernel Dominance|Migration/Phase-4]]

### Security & Sandboxing
- [[Security Model Overview|Security/Overview]]
- [[Capability-Based Permissions|Security/Capabilities]]
- [[Sandbox Enforcement Layers|Security/Sandbox]]
- [[Audit & Compliance|Security/Audit]]

### API Reference
- [[JSON-RPC Interface|API-Reference/JSON-RPC]]
- [[Tool Trait Definition|API-Reference/Tool-Trait]]
- [[Error Handling Contract|API-Reference/Errors]]
- [[Event Stream|API-Reference/Events]]

### Development
- [[Development Environment Setup|Development/Setup]]
- [[Building & Testing|Development/Build-Test]]
- [[Debugging the Hybrid System|Development/Debugging]]
- [[Contributing Guidelines|Development/Contributing]]

---

## Project Status

| Component              | Status          | Target Version | Last Updated |
|------------------------|-----------------|----------------|--------------|
| Architecture Blueprint | v2.0 Complete   | —              | 2026-07-26   |
| Rust Workspace         | Not Started     | Phase 0        | —            |
| JSON-RPC Contract      | Draft           | Phase 0        | —            |
| Core Primitives        | Not Started     | Phase 1        | —            |
| Execution Engine       | Not Started     | Phase 2        | —            |

---

## Key Principles

1. **Rust for Correctness** — Memory safety, concurrency, sandboxing
2. **TypeScript for Flexibility** — Dynamic UX, plugins, rapid iteration
3. **Strong Boundaries** — Formal contracts between layers
4. **Gradual Migration** — No big-bang rewrite
5. **Measurable Outcomes** — Performance, safety, and adoption KPIs

---

## Getting Started

New contributors should start with:
1. [[Architecture/Overview|Architecture Overview]]
2. [[Migration/Roadmap|Migration Roadmap]]
3. [[Development/Setup|Development Environment Setup]]

---

*This wiki is the single source of truth for the refactoring effort.*