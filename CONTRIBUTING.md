# Contributing to Modern Dev Environments Kit

Thank you for your interest in contributing. This project aims to be a high-quality reference for modern development environments, and every contribution helps make that goal a reality.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

## How to contribute

### Reporting issues

Use [GitHub Issues](https://github.com/GianellaVezzoni/modern-dev-environments-kit/issues) to report bugs or suggest improvements. Choose the appropriate issue template when available.

### Suggesting changes

1. Check existing [issues](https://github.com/GianellaVezzoni/modern-dev-environments-kit/issues) and [pull requests](https://github.com/GianellaVezzoni/modern-dev-environments-kit/pulls) to avoid duplicate work.
2. For significant changes, open an issue first to discuss the approach.
3. Fork the repository and create a feature branch from `main`.
4. Make your changes following the guidelines below.
5. Open a pull request using the PR template.

### Documentation changes

Documentation lives in `/docs`. When adding or updating docs:

- Write in **English**.
- Prefer clear, concise prose over jargon.
- Explain **why** a decision was made, not just **what** was configured.
- Link to related docs and external references where helpful.
- For structural or architectural decisions, add an ADR in `docs/decisions/`.

### Templates and examples (future)

When templates and examples are introduced:

- **Templates** (`/templates`) are minimal, reusable configuration fragments. They should be self-contained and documented.
- **Examples** (`/examples`) are complete reference projects. Each example must include a README explaining its purpose, prerequisites, and how to use it.

Do not add templates or examples without prior discussion unless an issue explicitly requests them.

## Pull request guidelines

- Keep changes focused — one logical change per PR.
- Update relevant documentation alongside code or config changes.
- Add an entry to [CHANGELOG.md](CHANGELOG.md) under `[Unreleased]` for user-facing changes.
- Write clear commit messages that explain the intent of the change.

## Architecture decisions

Significant decisions should be documented as Architecture Decision Records (ADRs) in `docs/decisions/`. See [docs/decisions/README.md](docs/decisions/README.md) for the format and process.

## Questions

If you are unsure about anything, open an issue with the `question` label or start a discussion in an existing issue thread.
