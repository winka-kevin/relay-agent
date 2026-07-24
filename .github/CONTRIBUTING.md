# Contributing

Thank you for contributing! This guide explains how to work on this project.

## Quick Start

1. **Fork and clone** the repository
2. **Create a branch** using the branch name from the Linear issue (visible on the issue sidebar)
3. **Make your changes** following project conventions (see [CLAUDE.md](../CLAUDE.md))
4. **Write tests** for new code
5. **Open a PR** by running `/winka-eng-create-pr` (optionally with Linear issue URL(s) or ID(s))

## Branch Naming

All branches must originate from a Linear issue. Use the branch name provided by Linear (visible on the issue sidebar). This ensures consistency across the team.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/) format:

```
feat(auth): add login endpoint

Refs: APP-42

fix(api): resolve rate limit bug

Refs: APP-57

docs(readme): update installation steps

Refs: APP-30
```

## Before You Start

**Read the Linear issue completely.** If requirements are unclear, ask in the issue before writing code.

If there's a spec or architecture document referenced, review that first.

## Pull Request Process

1. Keep PRs focused — one feature or fix per PR
2. Run `/winka-eng-create-pr` (optionally with Linear issue URL(s) or ID(s)) to open a PR targeting `develop` (or `production` for hotfix branches)
3. The skill will populate the PR title, description, and checklist from the PR template automatically
4. Ensure all tests pass locally before merging
5. Do not include unrelated changes
6. Update documentation if behavior changed
7. For hotfix PRs merged to `production`, merge or cherry-pick changes back into `develop`

See [PULL_REQUEST_TEMPLATE.md](./PULL_REQUEST_TEMPLATE.md) for the PR template format.

## Code Standards

For detailed code standards, naming conventions, and architectural rules, see [CLAUDE.md](../CLAUDE.md) and [.claude/rules/](../.claude/rules/).

## Testing

All new code must have tests. Run tests with:

```bash
# See README.md for language-specific test commands
```

## Questions?

- For process questions, see [CLAUDE.md](../CLAUDE.md)