# Claude Code Hybrid Refactoring Wiki

**Welcome to the official wiki for the CC-RS Rust + TypeScript refactoring project.**

This wiki serves as the living documentation hub for the transformation of Claude Code into a high-performance, secure, and modular hybrid architecture.

> **Wiki link note**: This wiki uses MkDocs, not Docsify. All links use standard Markdown syntax (`[text](path)` or relative paths), not Docsify's `[[target|label]]` syntax.

---

## Quick Navigation

### Core Documentation
- [Architecture Overview](Architecture/Overview.md)
- [System Context & Layers](Architecture/Layers.md)
- [Rust Capability Services (Proposed)](Architecture/Rust-Kernel.md)
- [TypeScript Runtime Subsystems](Architecture/TypeScript-Runtime.md)

### Migration
- [Migration Roadmap](Migration/Roadmap.md)
- [Phase 0: Evidence & Contract](Migration/Phase-0.md)
- [Phase 1: Core Primitives](Migration/Phase-1.md)
- [Phase 2: Execution Engine](Migration/Phase-2.md)
- [Phase 3: Coexistence](Migration/Phase-3.md)
- [Phase 4: Kernel Dominance](Migration/Phase-4.md)

### Security & Sandboxing
- [Security Model Overview](Security/Overview.md)
- [Capability-Based Permissions](Security/Capabilities.md)
- [Sandbox Enforcement Layers](Security/Sandbox.md)
- [Audit & Compliance](Security/Audit.md)

### API Reference
- [JSON-RPC Interface](API-Reference/JSON-RPC.md)
- [Error Handling Contract](API-Reference/Errors.md)
- [Event Stream](API-Reference/Events.md)

> **Note**: [API-Reference/Tool-Trait.md](API-Reference/Tool-Trait.md) is planned for Phase 0 delivery. The tool trait design will be documented after the Phase 0 evidence pass.

### Development
- [Development Environment Setup](Development/Setup.md)
- [Contributing Guidelines](../CONTRIBUTING.md)

> **Note**: [Development/Build-Test.md](Development/Build-Test.md) and [Development/Debugging.md](Development/Debugging.md) will be created during Phase 1 when build infrastructure is established.

---

## Project Status

| Component              | Status          | Target Version | Last Updated |
|------------------------|-----------------|----------------|--------------|
| Architecture Blueprint | v2.1.1 Complete | —              | 2026-07-26   |
| Phase 0                | Pending         | 2026-08-01     | —            |
| Rust Workspace         | Not Started     | Post-Phase 0   | —            |
| JSON-RPC Contract      | Draft (Phase 0) | Phase 0        | —            |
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

1. [Architecture Overview](Architecture/Overview.md)
2. [Migration Roadmap](Migration/Roadmap.md)
3. [Phase 0: Evidence & Contract](Migration/Phase-0.md)

For the authoritative architectural direction, see [REFACTORING_BLUEPRINT.md](../REFACTORING_BLUEPRINT.md).

---

*This wiki is the single source of truth for the refactoring effort.*
