# Choosing a Setup

> **Status:** Stub — this guide will be expanded when templates and examples are available.

## Overview

This guide will help you decide which templates and examples from Modern Dev Environments Kit best fit your project. Until templates and examples are published, use this document as a framework for thinking about your needs.

## Decision framework

Answer these questions to determine what you need:

### 1. Do you need a containerized development environment?

| Answer | Recommendation |
|---|---|
| **Yes** — team members use different OSes or you need specific tool versions | Dev Container template |
| **No** — everyone has consistent local setups and tooling is simple | VS Code settings template only |
| **Partial** — you need backing services (DB, cache) but not a full dev container | Docker Compose template (future) |

### 2. What editor does your team use?

| Answer | Recommendation |
|---|---|
| **VS Code** | Full support — settings, extensions, tasks, Dev Containers |
| **Other** | Dev Container configs are editor-agnostic; VS Code-specific templates won't apply |

### 3. Do you need GitHub repository automation?

| Answer | Recommendation |
|---|---|
| **Yes** — open source or team project on GitHub | GitHub templates (issue/PR templates, workflows) |
| **No** — private repo with minimal process | Skip GitHub templates |

### 4. Are you starting from scratch or improving an existing project?

| Answer | Recommendation |
|---|---|
| **From scratch** | Start with an example project (when available) |
| **Existing project** | Adopt individual templates incrementally |

## Adoption path

We recommend adopting configurations incrementally:

```
1. VS Code settings     →  Immediate value, zero infrastructure
2. GitHub templates     →  Better contributions, minimal effort
3. Dev Container        →  Full reproducibility, requires Docker
4. Complete example     →  Reference implementation for your stack
```

Each step is independent. You don't need to adopt everything at once.

## What's available now

| Resource | Status |
|---|---|
| VS Code templates | Planned |
| Dev Container templates | Planned |
| GitHub templates | Planned |
| Example projects | Planned |

Check the [templates directory](../../templates/README.md) and [examples directory](../../examples/README.md) for the latest additions.

## Related

- [Concepts](../concepts/README.md) — understand the principles behind each area
- [Project Overview](../getting-started/project-overview.md) — project goals and scope
