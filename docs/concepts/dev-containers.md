# Dev Containers

> **Status:** Stub — detailed guidance will be added when Dev Container templates are introduced.

## What are Dev Containers?

Dev Containers (defined by `devcontainer.json`) let you define a complete development environment — tools, runtimes, extensions, and settings — as code. VS Code (and compatible editors) can build and connect to the container automatically.

## Why use them?

| Benefit | Description |
|---|---|
| **Reproducibility** | Every developer gets the same environment, regardless of their local machine |
| **Onboarding speed** | New contributors can start working in minutes, not hours |
| **Isolation** | Project dependencies don't pollute the host system |
| **Portability** | The same config works on macOS, Windows, and Linux |

## Key principles for this project

When Dev Container templates are added to this repository, they will follow these principles:

1. **Use official base images** when possible — prefer `mcr.microsoft.com/devcontainers/*` or well-maintained community images.
2. **Pin versions** — avoid `latest` tags for reproducibility.
3. **Keep images lean** — install only what the project needs; use multi-stage builds when appropriate.
4. **Document every feature** — each `features` entry and `postCreateCommand` should be explained.
5. **Support both CPU architectures** — where feasible, ensure configs work on `amd64` and `arm64`.

## When not to use Dev Containers

- Simple projects with no special tooling requirements
- Projects where the team has strong, consistent local setup conventions
- Situations where Docker is not available or permitted

## Related

- [Docker](docker.md) — underlying container technology
- [VS Code](vscode.md) — editor integration
- [Templates: devcontainer](../../templates/devcontainer/) — reusable Dev Container configs (coming soon)
