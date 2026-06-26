# Templates

Reusable configuration fragments for modern development environments. Templates are minimal, self-contained files you can copy into your own project.

## What templates are

Templates are **not** complete projects. They are individual configuration files or small file sets that solve one specific problem — a Dev Container definition, a VS Code settings file, or a GitHub issue template.

## What templates are not

- **Not examples** — for complete reference projects, see [examples/](../examples/README.md).
- **Not documentation** — for the reasoning behind configs, see [docs/concepts/](../docs/concepts/README.md).

## Available templates

| Area | Directory | Status |
|---|---|---|
| Dev Containers | [devcontainer/](devcontainer/) | Planned |
| VS Code | [vscode/](vscode/) | Planned |
| GitHub | [github/](github/) | Planned |

## How to use a template

When templates become available:

1. Read the relevant [concept document](../docs/concepts/README.md) to understand the principles.
2. Copy the template files into your project.
3. Adapt values (paths, versions, project name) to your needs.
4. Refer to the template's README for any required adjustments.

## Contributing templates

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines. Each template should:

- Include a README explaining what it configures and when to use it
- Be minimal — only include what is necessary
- Reference the relevant concept document
- Work on macOS, Windows, and Linux where applicable
