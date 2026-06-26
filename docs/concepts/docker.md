# Docker

> **Status:** Stub — detailed guidance will be added when Docker-related templates are introduced.

## What role does Docker play?

In this project, Docker is a **development tool**, not a deployment platform. It provides the container runtime that powers Dev Containers and enables consistent, isolated development workflows.

## Why use Docker for development?

| Benefit | Description |
|---|---|
| **Consistency** | Eliminates "works on my machine" problems |
| **Composability** | Services (databases, caches, message brokers) run alongside your app without local installs |
| **Version control** | Environment definitions live in the repository, reviewed like any other code |

## Key principles for this project

When Docker configurations are added, they will follow these principles:

1. **Development-first** — optimize for developer experience, not production deployment.
2. **Explicit over implicit** — use named volumes, explicit ports, and documented environment variables.
3. **No secrets in images** — use `.env` files (gitignored) or Dev Container features for secrets.
4. **Layer caching** — structure Dockerfiles to maximize build cache hits during iteration.
5. **Health checks** — define health checks for services that other services depend on.

## Docker vs. Dev Containers

| Aspect | Docker Compose | Dev Containers |
|---|---|---|
| **Scope** | Multi-service orchestration | Single development environment |
| **Editor integration** | Manual | Automatic (VS Code connects to container) |
| **Best for** | Running backing services | Full dev environment with tools and extensions |

These are complementary, not competing. Many setups will use both.

## Related

- [Dev Containers](dev-containers.md) — editor-integrated environments
- [Templates: devcontainer](../../templates/devcontainer/) — configs that use Docker (coming soon)
