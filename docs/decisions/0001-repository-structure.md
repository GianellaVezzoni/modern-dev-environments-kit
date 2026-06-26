# ADR 0001: Repository Structure

- **Status:** Accepted
- **Date:** 2026-06-25

## Context

Modern Dev Environments Kit is a new open source project that aims to be more than a collection of Dev Container configs. It needs a repository structure that:

- Separates documentation, reusable templates, and complete examples
- Scales as new stacks, tools, and patterns are added
- Follows open source best practices from day one
- Keeps the root directory clean and navigable

The repository starts empty and will grow incrementally. The structure must accommodate future content without requiring reorganization.

## Decision

Organize the repository into four top-level content areas plus standard open source governance files:

```
modern-dev-environments-kit/
├── .github/        GitHub community templates (issues, PRs)
├── docs/           Documentation (getting-started, concepts, guides, decisions)
├── templates/      Reusable configuration fragments
├── examples/       Complete reference projects
├── assets/         Images and diagrams
└── [governance]    README, CONTRIBUTING, LICENSE, etc.
```

### Key distinctions

| Directory | Contains | Granularity |
|---|---|---|
| `docs/` | Explanatory content | N/A |
| `templates/` | Config fragments (devcontainer.json, settings.json, etc.) | Minimal, copy-paste |
| `examples/` | Full projects demonstrating templates in context | Complete, runnable |
| `assets/` | Static media for documentation | N/A |

### Documentation organization

Documentation is organized by intent, not by technology:

- `getting-started/` — onboarding
- `concepts/` — principles and the *why*
- `guides/` — practical step-by-step workflows
- `decisions/` — Architecture Decision Records

### Template organization

Templates are grouped by technology area:

- `templates/devcontainer/`
- `templates/vscode/`
- `templates/github/`

New areas get new subdirectories rather than nesting under existing ones.

## Consequences

### Positive

- Clear separation makes it easy for contributors to know where to add content.
- Templates and examples can grow independently without cross-contamination.
- ADRs provide a durable record of structural decisions.
- Standard OSS files (CONTRIBUTING, CODE_OF_CONDUCT, SECURITY) signal project maturity.

### Negative

- More directories than a minimal repo, which may feel heavy for early contributors.
- The distinction between templates and examples requires documentation to avoid confusion.

### Neutral

- No CI/CD, package management, or build tooling at this stage — these will be added when there is content to validate.
- The repository does not configure itself (no `.devcontainer/` or `.vscode/` at root) — this is intentional and may become the first template or example.

## Alternatives considered

1. **Flat structure** — all configs in root. Rejected because it doesn't scale and mixes concerns.
2. **Monorepo with packages** — publishable npm/other packages. Rejected as premature; no packages exist yet.
3. **Examples only, no templates** — every config embedded in an example. Rejected because it prevents incremental adoption of individual configs.
