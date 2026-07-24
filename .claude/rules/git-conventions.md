# Git Conventions

- Branch naming: Use the `branchName` from the Linear issue (required — all branches must originate from a Linear issue)
- Commit messages: Conventional Commits format
- Always reference the Linear issue ID in commits and PR descriptions
- When a commit spans multiple issues, reference all IDs (e.g., `Refs: APP-42, APP-57`)
- Never push directly to production - always create a PR

## Local Git Configuration

Before executing any skill that creates commits (e.g., `/winka-eng-commit`, `/winka-eng-create-pr`, `/winka-eng-implement-spec`):

1. Read the local repo git config: `git config --local user.name` and `git config --local user.email`
2. Use these values when committing — they are the authoritative source of truth for this repo
3. Never overwrite or replace these values with different ones

This respects each developer's local configuration and prevents commits being made with incorrect email/name due to system-wide or global settings.

## No Auto-Commit or Push

Do not run `git commit` or `git push` unless the user explicitly asks. Exemptions:

- `/winka-eng-commit` — explicit user request to commit (via `agent-git`)
- `/winka-eng-create-pr` — may push when the user approves the PR plan
- `/winka-eng-implement-spec` — auto-commits per-issue (atomic commits using Conventional Commits)
- `/winka-eng-initialize` — auto-commits after clearing the initialization gate

## Commit Message Convention

All commits follow the [Conventional Commits](https://www.conventionalcommits.org/) specification with the following project-specific rules.

### Format

```
<type>(<scope>): <subject>

<body>

<footer(s)>
```

### Type (required)

| Type       | When to use                                      |
|------------|--------------------------------------------------|
| `feat`     | A new feature or capability                      |
| `fix`      | A bug fix                                        |
| `docs`     | Documentation-only changes                       |
| `style`    | Formatting, whitespace, semicolons (no logic)    |
| `refactor` | Code restructuring without behavior change       |
| `perf`     | Performance improvement                          |
| `test`     | Adding or updating tests                         |
| `build`    | Build system or dependency changes               |
| `ci`       | CI/CD configuration changes                      |
| `chore`    | Maintenance tasks, tooling, config               |

### Scope (optional)

- Infer from changed files — typically the module, component, or area affected
- Use lowercase, no spaces (e.g., `auth`, `api`, `skills`)
- Omit if changes span many unrelated areas

### Subject (required)

- Imperative mood ("add", not "added" or "adds")
- Lowercase first letter
- No period at the end
- Maximum 50 characters
- Describe *what* the change does, not *how*

### Body (when needed)

- Separate from subject with a blank line
- Wrap at 72 characters
- Explain *what* changed and *why*, not *how*
- Include for non-trivial changes; skip for obvious one-liners

### Breaking Changes

- Add `!` after the type/scope: `feat!:` or `feat(api)!:`
- Add a `BREAKING CHANGE:` footer explaining what breaks and migration steps

### Footers

- Include `Refs: <issue-id>` when a Linear issue is detectable from branch name or context
- When a commit spans multiple issues: `Refs: ENG-42, ENG-57`
- Include `BREAKING CHANGE:` footer if applicable

## Branch Strategy

The project follows a three-tier branch model with hotfix support:

1. **Feature branches** — Created from `develop` using the Linear issue `branchName`
2. **`develop`** — Integration branch. All PRs target `develop`. Used for day-to-day development
3. **`staging`** — Pre-release branch. Used for testing before production promotion
4. **`production`** — Release branch. `staging` is promoted to `production` after verification
5. **Hotfix branches** — Created from `production` for urgent fixes that cannot wait for the normal flow

### Standard Flow
`feature-branch` → PR to `develop` → merge to `staging` → promote to `production`

### Hotfix Detection

The single source of truth for hotfix classification is the **"Hotfix" label** on the associated Linear issue.

- **Do NOT** rely on branch name prefix (e.g., `hotfix/`)
- **If Linear issues are available**: Check labels for "Hotfix"
- **If no Linear issue is available**: Ask the user explicitly whether this is a hotfix targeting `production`
- **Effect**: Hotfix branches are created from and PR'd to `production` (not `develop`)
- **Post-merge**: Must be merged or cherry-picked into `develop` to keep branches in sync

### Hotfix Flow
`<Linear branchName>` → branch from `production` → PR to `production` → cherry-pick or merge back to `develop`

- Hotfix branches are created directly from `production` (not `develop`) and merged back to `production` via PR
- After a hotfix is merged to `production`, it must also be merged or cherry-picked into `develop` to keep branches in sync
- Hotfixes bypass `staging` — they are for critical production issues only
- The `/winka-eng-implement-spec` skill detects the "Hotfix" label and branches from `production` accordingly
- The `/winka-eng-create-pr` skill detects the "Hotfix" label and targets `production` instead of `develop`

### General Rules
- Never push directly to `staging` or `production` — always merge from the previous tier or via hotfix PR
- Template sync (downstream repos) targets `develop` so updates follow the normal review flow

### Protected Branches

The following branches are protected and must not be committed to directly:
- `production` — release branch
- `staging` — pre-release branch
- `develop` — integration branch
- `main` — alias for production (some repositories)
- `master` — alias for production (legacy)

Protected branches require PRs for all changes. Skills that create commits or PRs (`/winka-eng-commit`, `/winka-eng-create-pr`) auto-create a feature branch when invoked on a protected branch (see `agent-git.md` for auto-branch behavior).
