# Development Environment Setup

> **Current Status**: This repository is in **Phase 0** — the evidence-gathering and planning phase. No Rust workspace or JavaScript package manifest has been initialized yet. The Rust Capability Services described in the [Architecture documentation](docs/wiki/Architecture/Rust-Kernel.md) are **planned, not implemented**.

---

## Prerequisites for Phase 0

- Git (for repository access)
- A text editor (VS Code recommended with TypeScript support)
- Access to the existing TypeScript source in `src/`

---

## Repository Structure (Current State)

```
CC-RS/
├── src/                    # TypeScript source (current production code)
│   ├── tools/              # Tool implementations (~42 first-level directories)
│   ├── components/         # UI components (389 TS/TSX files)
│   ├── ink/                # Ink/React components (96 TS/TSX files)
│   └── ...
├── docs/wiki/              # Documentation wiki (MkDocs)
├── REFACTORING_BLUEPRINT.md  # Architecture blueprint (authoritative)
├── CONTRIBUTING.md          # Contribution guidelines
└── mkdocs.yml              # Wiki build configuration
```

---

## Planned Build Requirements (Post-Phase 0)

Once Phase 0 evidence is complete and Phase 1 begins:

| Requirement | Status | Notes |
|-------------|--------|-------|
| Rust (stable) | Planned | Required for capability services |
| Bun / Node.js 20+ | Planned | For TypeScript runtime and build tooling |
| Docker | Planned | For integration tests |
| Linux | Recommended | For Landlock/seccomp sandbox testing |

---

## Recommended IDE Setup

- VS Code with TypeScript extensions
- For future Rust work: `rust-analyzer`, "Even Better TOML", "crates"

---

## Contributing During Phase 0

During Phase 0, contributions focus on:

1. **Evidence gathering**: Benchmarking, measurement, documentation
2. **Architecture decisions**: ADRs for transport, sandbox approach, distribution
3. **Test harness development**: Golden tests capturing current behavior

See [REFACTORING_BLUEPRINT.md](REFACTORING_BLUEPRINT.md) §14 for the Phase 0 checklist.

---

## Running Tests (Current State)

> No test runner is configured for this snapshot. Test infrastructure will be established during Phase 0.

Current TypeScript source can be explored directly in `src/`. The [Blueprint §12](docs/wiki/Home.md) describes the planned testing strategy.
