# VS Code

> **Status:** Stub — detailed guidance will be added when VS Code templates are introduced.

## What role does VS Code play?

VS Code is the primary editor target for this project. Configurations include workspace settings, recommended extensions, tasks, launch configurations, and Dev Container integration.

## Why configure VS Code for a project?

| Benefit | Description |
|---|---|
| **Consistency** | All team members use the same formatter, linter, and editor behavior |
| **Discoverability** | Recommended extensions prompt developers to install what the project needs |
| **Automation** | Tasks and launch configs reduce manual steps for common workflows |

## Key principles for this project

When VS Code templates are added, they will follow these principles:

1. **Workspace settings over user settings** — project configs should not override personal preferences unnecessarily.
2. **Recommend, don't require** — use `extensions.json` recommendations, not hard dependencies (except in Dev Containers).
3. **Minimal settings** — only override defaults when the project genuinely needs different behavior.
4. **Document every override** — explain why a non-default setting is used.
5. **Cross-platform** — settings should work on macOS, Windows, and Linux (especially path separators and terminal configs).

## Configuration layers

```
.vscode/
├── settings.json       Workspace settings (formatting, linting, etc.)
├── extensions.json     Recommended extensions
├── tasks.json          Automated tasks (build, test, lint)
└── launch.json         Debug configurations
```

Each file serves a distinct purpose. Templates will be provided for each layer independently so you can adopt them incrementally.

## Related

- [Dev Containers](dev-containers.md) — VS Code connects to Dev Containers automatically
- [Templates: vscode](../../templates/vscode/) — reusable VS Code configs (coming soon)
