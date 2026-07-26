# CC-RS Documentation

This directory contains the complete documentation system for the **Claude Code Hybrid Refactoring** project.

## Available Documentation Formats

We support **three ways** to consume this documentation:

### 1. MkDocs (Recommended — Best Looking)

Professional documentation site with Material theme, dark mode, search, and Mermaid diagrams.

```bash
# Install dependencies
pip install mkdocs mkdocs-material pymdown-extensions mkdocs-mermaid2-plugin

# Serve locally
mkdocs serve

# Build static site
mkdocs build
```

- Configuration: [`mkdocs.yml`](../mkdocs.yml) (at repo root)
- Live preview: `http://localhost:8000`

### 2. Docsify (Lightweight — GitHub Pages friendly)

Zero-dependency documentation served directly from Markdown files.

```bash
# No installation needed — just open the file
open docs/index.html

# Or serve with any static server
npx serve docs
```

- Entry point: `docs/index.html`
- Automatically loads the wiki from `docs/wiki/`

### 3. GitHub Wiki

If this repository enables GitHub Wiki, the content under `docs/wiki/` can be copied into the wiki.

- Sidebar: `docs/wiki/_Sidebar.md`
- Footer: `docs/wiki/_Footer.md`

---

## Wiki Structure

```
docs/
├── README.md                 ← You are here
├── index.html                ← Docsify entry point
└── wiki/
    ├── Home.md
    ├── _Sidebar.md
    ├── _Footer.md
    ├── Architecture/
    ├── Migration/
    ├── Security/
    ├── Development/
    ├── API-Reference/
    ├── Glossary/
    ├── FAQ/
    └── ADR/                  ← Architecture Decision Records
```

---

## How to Contribute to Documentation

1. Edit Markdown files under `docs/wiki/`
2. Update the sidebar in `docs/wiki/_Sidebar.md` when adding new pages
3. For major decisions, create a new ADR in `docs/wiki/ADR/`
4. Preview changes using either MkDocs or Docsify

---

## Quick Links

- [Home](wiki/Home.md)
- [Architecture Overview](wiki/Architecture/Overview.md)
- [Migration Roadmap](wiki/Migration/Roadmap.md)
- [Security Model](wiki/Security/Overview.md)
- [Contributing Guidelines](../CONTRIBUTING.md)

---

*Maintained by the Arena.ai Research Team*