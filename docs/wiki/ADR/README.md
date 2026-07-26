# Architecture Decision Records (ADRs)

This folder contains Architecture Decision Records for the CC-RS project.

## Purpose

ADRs document important architectural choices, their context, and consequences. They help future contributors understand *why* certain decisions were made.

## Format

Each ADR follows this structure:

1. **Title** — Short description of the decision
2. **Status** — Proposed / Accepted / Deprecated / Superseded
3. **Context** — The problem or situation that led to the decision
4. **Decision** — What we decided to do
5. **Rationale** — Why we made this choice
6. **Consequences** — Positive, negative, and neutral outcomes
7. **Alternatives Considered** — Other options and why they were rejected

## Naming Convention

Files are named using the pattern:

```
NNNN-Short-Title.md
```

Example: `0001-Communication-Protocol.md`

## Process

1. When a significant architectural decision is needed, create a new ADR (start with status **Proposed**).
2. Discuss the ADR with the relevant team(s).
3. Once consensus is reached, update the status to **Accepted**.
4. Link the ADR from relevant wiki pages.

## Current ADRs

- [ADR-001: Communication Protocol](0001-Communication-Protocol.md)
- [ADR-002: Sandbox Technology](0002-Sandbox-Technology.md)

---

*ADRs are living documents. They may be superseded by newer decisions.*