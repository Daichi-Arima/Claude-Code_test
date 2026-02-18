# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Repository Overview

**Repository:** `Daichi-Arima/Claude-Code_test`
**Purpose:** A test and experimentation repository for Claude Code workflows, integrations, and development patterns.

This repository is used to explore and validate Claude Code capabilities including automated code generation, commit workflows, branch management, and AI-assisted development practices.

## Repository State

This is a fresh repository. As files and structure are added, update this document to reflect:
- Directory layout and module responsibilities
- Build and test tooling
- Language/framework conventions in use

## Branch Conventions

All Claude Code sessions must develop on dedicated branches with the following naming pattern:

```
claude/<task-slug>-<session-id>
```

Examples:
- `claude/claude-md-mlrfmokb9nyf6rm6-wPa9z`
- `claude/fix-auth-bug-abc123`
- `claude/add-feature-xyz789`

**Rules:**
- Never push directly to `main` or `master`
- Branch names must start with `claude/` for automated workflows
- Open a pull request against `main` when work is complete

## Git Workflow

### Commit Messages

Write clear, imperative commit messages:

```
Add user authentication module

- Implement JWT token validation
- Add login/logout endpoints
- Include unit tests for auth middleware
```

- First line: short summary (50 chars or less), imperative mood
- Blank line after summary if body is needed
- Body explains *what* and *why*, not *how*

### Push Protocol

Always push with upstream tracking:

```bash
git push -u origin <branch-name>
```

On network failure, retry with exponential backoff: 2s → 4s → 8s → 16s (max 4 retries).

### Pull Request Process

1. Ensure all changes are committed and pushed to the feature branch
2. Create a PR against `main` with a clear title (under 70 characters)
3. PR body should include a summary and test plan
4. Never force-push to `main`/`master`

## Development Principles

### Code Quality

- Prefer editing existing files over creating new ones
- Delete unused code completely; do not leave commented-out blocks
- Avoid over-engineering: implement only what is directly required
- Do not add features, refactors, or "improvements" beyond what was asked
- Keep solutions simple and focused

### Security

- Never commit secrets, credentials, or `.env` files
- Validate all external inputs (user input, API responses)
- Trust internal framework guarantees; avoid redundant internal validation
- Follow OWASP Top 10 guidelines when writing web-facing code

### File and Directory Hygiene

- Keep the root directory clean; organize code into logical subdirectories as the project grows
- Update `.gitignore` as needed to exclude build artifacts, dependencies, and secrets

## AI Assistant Guidelines

When working in this repository as an AI assistant:

1. **Read before modifying** - Always read a file before editing it
2. **Stay on scope** - Only make changes directly requested or clearly necessary
3. **Use the designated branch** - Develop on the `claude/` branch specified in the task
4. **Commit and push** - Always commit with a clear message and push when work is complete
5. **Track tasks** - Use TodoWrite to plan and track multi-step tasks
6. **No time estimates** - Do not predict or state how long tasks will take

## Updating This File

Keep this document current as the repository evolves. Update it when:
- New languages, frameworks, or tools are introduced
- Directory structure is established or changes significantly
- Build, test, or lint commands are added
- New conventions or workflows are adopted

Last updated: 2026-02-18
