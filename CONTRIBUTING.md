# Contributing to CC-RS

Thank you for your interest in contributing to the **Claude Code Hybrid Refactoring** project!

This document explains how to contribute effectively. For detailed documentation, please refer to the **[official wiki](docs/wiki/Home.md)**.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Contribution Workflow](#contribution-workflow)
- [Code Standards](#code-standards)
- [Documentation](#documentation)
- [Wiki](#wiki)
- [Questions & Support](#questions--support)

---

## Getting Started

1. Read the [Architecture Overview](docs/wiki/Architecture/Overview.md)
2. Review the [Migration Roadmap](docs/wiki/Migration/Roadmap.md)
3. Set up your [Development Environment](docs/wiki/Development/Setup.md)

---

## Development Setup

> **Note**: The Rust workspace and JavaScript package manifest have not yet been initialized. This repository currently contains TypeScript source code that requires further setup. See the [Development Setup](docs/wiki/Development/Setup.md) wiki page for current status and requirements.

For the current Phase 0 scope (evidence gathering and planning), no build commands are required — review the [Migration Roadmap](docs/wiki/Migration/Roadmap.md) for the phased plan.

See the full [Setup Guide](docs/wiki/Development/Setup.md) for more details.

---

## Contribution Workflow

1. **Fork** the repository
2. Create a feature branch from `main`
3. Make your changes
4. Ensure all tests and linters pass
5. Open a **Draft Pull Request** early
6. Request review from the relevant team(s)
7. Address feedback and merge

---

## Code Standards

> **Note**: Rust contribution guidelines apply only after the Phase 0 evidence pass is complete and a Rust workspace is initialized. See [REFACTORING_BLUEPRINT.md](REFACTORING_BLUEPRINT.md) §14 for the required pre-Rust checklist.

### TypeScript
- Strict mode enabled
- Prefer moving logic to Rust when possible
- Keep the TypeScript layer focused on UX and orchestration

### Commits
Use conventional commit messages:

```
feat(kernel): implement Landlock filesystem policies
fix(bridge): handle kernel restart gracefully
docs(wiki): add State Machine page
```

---

## Documentation

All significant changes must include updates to the wiki:

- New subsystems → Add page under `Architecture/`
- Migration changes → Update relevant Phase page
- Security changes → Update `Security/` section

> **Wiki link note**: Use standard Markdown links (relative paths or `[text](url)`) rather than Docsify-style `[[target|label]]` syntax, as this wiki is built with MkDocs.

---

## Wiki

The **[official wiki](docs/wiki/Home.md)** is the single source of truth for this project.

- Wiki location: `docs/wiki/`
- Sidebar: `docs/wiki/_Sidebar.md`
- MkDocs config: `mkdocs.yml` (at repo root)

To preview the wiki locally:

```bash
pip install mkdocs mkdocs-material
mkdocs serve
```

---

## Questions & Support

- Open an issue with the `question` label
- Join the `#cc-rs-dev` channel on Slack
- Tag `@arena-research` for architecture questions

---

**We value clear communication, safety, and incremental progress.**

Thank you for helping make Claude Code faster, safer, and more maintainable!