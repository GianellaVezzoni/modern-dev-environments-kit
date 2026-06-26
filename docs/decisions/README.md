# Architecture Decision Records

This directory contains Architecture Decision Records (ADRs) — documents that capture significant architectural and structural decisions made in this project.

## What is an ADR?

An ADR is a short document that records a decision, its context, and its consequences. ADRs help future contributors (and your future self) understand why things are the way they are.

## Format

Each ADR follows this structure:

```
docs/decisions/
├── README.md
├── 0001-title.md
├── 0002-title.md
└── ...
```

Each ADR file contains:

1. **Title** — short, descriptive name
2. **Status** — Proposed, Accepted, Deprecated, or Superseded
3. **Context** — what situation prompted this decision
4. **Decision** — what was decided
5. **Consequences** — what becomes easier or harder as a result

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-repository-structure.md) | Repository Structure | Accepted |

## Creating a new ADR

1. Copy the structure from an existing ADR.
2. Use the next sequential number.
3. Set status to `Proposed` and submit a PR for review.
4. Once merged, update status to `Accepted`.

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the full contribution process.
