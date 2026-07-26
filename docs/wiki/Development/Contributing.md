# Contributing Guidelines

Thank you for contributing to the Claude Code Hybrid Refactoring project!

---

## Code of Conduct

All contributors are expected to follow the project's Code of Conduct (see `CODE_OF_CONDUCT.md`).

---

## Getting Started

1. Read the [Home](../Home.md) and [Architecture Overview](../Architecture/Overview.md)
2. Set up your [development environment](Setup.md)
3. Pick an issue labeled `good first issue` or `help wanted`

---

## Contribution Workflow

### 1. Rust Changes

- All new code must compile with `cargo clippy -- -D warnings`
- Add tests for new functionality (unit + integration)
- Update the relevant wiki page under `Architecture/Rust-Kernel`

### 2. TypeScript Changes

- Use strict TypeScript (`strict: true`)
- Add contract tests when modifying the `RustBridge`
- Keep the TypeScript layer thin — prefer moving logic to Rust when possible

### 3. Documentation

- Every new subsystem must have a wiki page
- Update the [Migration Roadmap](../Migration/Roadmap.md) if your change affects phases

### 4. Pull Request Process

1. Create a feature branch from `main`
2. Open a Draft PR early
3. Request review from the Architecture and Security teams
4. Ensure all CI checks pass
5. Squash and merge after approval

---

## Commit Message Format

```
feat(kernel): add Landlock filesystem policy support

- Implements basic read/write path restrictions
- Adds integration tests with real Landlock
- Updates wiki page Security/Sandbox
```

---

## Areas Where Help Is Needed

- Porting remaining tools (`WebFetchTool`, `SkillTool`, etc.)
- Improving error messages in the JSON-RPC layer
- Writing property-based tests for the state machine
- macOS / Windows sandbox adapters

---

## Questions?

Open an issue with the label `question` or join the `#cc-rs-dev` channel on Slack.

---

*We move fast, but we move safely.*