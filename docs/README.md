# CC-RS Documentation

This directory contains the **complete dual documentation system** for the **Claude Code Hybrid Refactoring** project.

> **We provide two first-class documentation experiences** so contributors and users can choose the format that best fits their workflow.

---

## Documentation Systems

### 1. MkDocs (Recommended — Professional Experience)

**Best for**: Local development, beautiful rendering, team documentation sites, PDF export.

**Features**:
- Material Design theme with **dark/light mode toggle**
- Excellent search with suggestions and highlighting
- Native **Mermaid diagram** support
- Instant navigation and section collapsing
- Git revision dates on every page
- Mobile-friendly responsive design

**Quick Start**:
```bash
# One-time setup
pip install mkdocs mkdocs-material pymdown-extensions mkdocs-mermaid2-plugin

# Serve locally with hot reload
mkdocs serve

# Build static site for deployment
mkdocs build
```

**Configuration**: [`mkdocs.yml`](../mkdocs.yml) (at repository root)

**Live Preview**: `http://localhost:8000`

---

### 2. Docsify (Lightweight & Instant)

**Best for**: GitHub Pages, zero-install viewing, simple static hosting, quick previews.

**Features**:
- **Zero dependencies** — works directly in the browser
- Loads Markdown files on demand
- Built-in search
- Mermaid diagram support via plugin
- Extremely fast and lightweight
- Perfect for GitHub Pages or any static file server

**Quick Start**:
```bash
# Option A: Open directly in browser (no server needed)
open docs/index.html

# Option B: Use any static file server
npx serve docs

# Option C: Deploy to GitHub Pages (just push the docs/ folder)
```

**Entry Point**: `docs/index.html`

**Additional Docsify Plugins Included**:
- Search plugin
- Mermaid diagram support
- Auto-generated table of contents

---

### 3. GitHub Wiki (Optional)

The content under `docs/wiki/` can be copied into GitHub’s native Wiki feature if desired.

- Sidebar navigation: `docs/wiki/_Sidebar.md`
- Footer: `docs/wiki/_Footer.md`

---

## Comparison

| Feature                    | MkDocs                          | Docsify                          |
|---------------------------|----------------------------------|----------------------------------|
| **Setup**                 | Requires Python + pip           | Zero installation                |
| **Look & Feel**           | Professional (Material theme)   | Clean & simple                   |
| **Dark Mode**             | Built-in toggle                 | Via browser or custom CSS        |
| **Mermaid Diagrams**      | Native support                  | Via plugin                       |
| **Search**                | Excellent (suggestions + highlight) | Good (basic)                  |
| **Best For**              | Documentation sites, teams      | GitHub Pages, quick viewing      |
| **Performance**           | Fast                            | Extremely fast                   |
| **Deployment**            | Static site build               | Direct file hosting              |

---

## Wiki Structure

```
docs/
├── README.md                 ← You are here (this file)
├── index.html                ← Docsify entry point
└── wiki/                     ← All documentation content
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
4. Preview changes using **either** MkDocs or Docsify

---

## Quick Links

- [Home](wiki/Home.md)
- [Architecture Overview](wiki/Architecture/Overview.md)
- [Migration Roadmap](wiki/Migration/Roadmap.md)
- [Security Model](wiki/Security/Overview.md)
- [Contributing Guidelines](../CONTRIBUTING.md)

---

**Maintained by the Arena.ai Research Team** • [GitHub Repository](https://github.com/Abdus2023/CC-RS)