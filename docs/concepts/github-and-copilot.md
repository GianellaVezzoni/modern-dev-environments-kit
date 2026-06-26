# GitHub and Copilot

> **Status:** Stub — detailed guidance will be added when GitHub templates are introduced.

## What role does GitHub play?

GitHub is the collaboration platform for this project and the target for repository hygiene configurations — issue templates, pull request templates, labels, and basic automation.

## What role does GitHub Copilot play?

GitHub Copilot is an AI coding assistant integrated into VS Code and other editors. This project will document patterns for using Copilot effectively within structured development environments, including guardrails and best practices.

## Why configure GitHub for a project?

| Benefit | Description |
|---|---|
| **Contribution quality** | Templates guide reporters and contributors to provide useful information |
| **Consistency** | Standardized labels, milestones, and workflows across repositories |
| **Automation** | Basic CI checks and stale issue management reduce manual overhead |

## Key principles for this project

When GitHub templates are added, they will follow these principles:

1. **Templates over freeform** — use structured issue and PR templates to reduce back-and-forth.
2. **Minimal automation** — add GitHub Actions only when they provide clear value; avoid workflow sprawl.
3. **Security first** — follow the principle of least privilege for tokens and permissions.
4. **Copilot with guardrails** — document when Copilot is helpful and when human review is essential.
5. **Inclusive defaults** — use language and templates that welcome contributors of all experience levels.

## GitHub configuration layers

```
.github/
├── ISSUE_TEMPLATE/         Structured issue reporting
├── PULL_REQUEST_TEMPLATE.md  PR checklist and guidelines
├── workflows/              CI/CD automation (when needed)
└── dependabot.yml          Dependency updates (when applicable)
```

## Copilot best practices (preview)

These will be expanded in future documentation:

- Use Copilot within Dev Containers so it has full project context
- Review all Copilot-generated configuration changes carefully
- Don't commit Copilot suggestions without understanding them
- Use `.github/copilot-instructions.md` (when supported) to guide Copilot behavior per repository

## Related

- [Templates: github](../../templates/github/) — reusable GitHub configs (coming soon)
- [CONTRIBUTING.md](../../CONTRIBUTING.md) — contribution guidelines for this project
