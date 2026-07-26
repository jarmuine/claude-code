# Development Environment Setup

## Prerequisites

- Rust (latest stable via rustup)
- Node.js 20+ / Bun
- Linux (recommended for Landlock/seccomp testing)
- Docker (for integration tests)

---

## Quick Start

```bash
# Clone and enter the repo
git clone <repo>
cd CC-RS

# Install Rust workspace dependencies
cd rust && cargo build

# Install TypeScript dependencies
bun install

# Run the hybrid system in development mode
bun run dev --rust-kernel
```

---

## Recommended IDE Setup

- VS Code + rust-analyzer + TypeScript extensions
- Recommended extensions: "Even Better TOML", "crates", "Ink Snippets"

---

## Running Tests

```bash
# Rust
cargo test --workspace

# TypeScript
bun test

# End-to-end hybrid tests
bun run test:e2e
```

---

*See [[Build-Test|Development/Build-Test]] for advanced commands.*