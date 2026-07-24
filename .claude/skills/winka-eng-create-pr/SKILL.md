---
name: winka-eng-create-pr
description: Create a PR to develop (or production for hotfix branches) based on current changes, following project conventions and the PR template.
argument-hint: "optional: Linear issue URL(s) or ID(s)"
---

# Create Pull Request

**Delegation:** This skill MUST be executed by the `agent-git` subagent. When this skill is invoked, immediately launch the `agent-git` agent (via the Agent tool with `subagent_type: "agent-git"`, `model: "haiku"`) and pass it the full instructions below along with any user-provided arguments. Do not execute Git commands directly in the main conversation.

---

Create a PR from the current branch to `develop`, following the project's PR template and git conventions.

## Workflow Steps

### 0. Protected Branch Safety

Before gathering context, check if the current branch is protected.

1. Run `git branch --show-current` to get the current branch name.
2. If the branch is `develop`, `staging`, `production`, `master`, or `main`:
   a. Check if there are any commits or changes to work with:
      - Run `git log --oneline -5` and `git status --short`
      - If there are no uncommitted changes AND no commits ahead of any base branch, stop:
        > No changes found on `<branch>`. Nothing to create a PR for.
   b. Run `git config user.name` to get the user's git name.
   c. Generate a summary slug from recent commits or changes:
      - Lowercase, hyphen-separated, max 50 chars
      - Derive from commit messages or diff summary
      - Examples: `fix-login-validation`, `add-user-search`, `update-ci-config`
   d. Create a new branch: `git checkout -b <user.name>/<summary-slug>`
   e. Inform the user:
      > You were on `<protected-branch>`. Created branch `<user.name>/<summary-slug>` and switched to it.
   f. Continue with Step 1.
3. If the branch is NOT protected, proceed to Step 1 directly. No change to existing behavior.

### 1. Gather Context

Run the following in parallel:
- `git status` — confirm there are staged or committed changes
- `git log develop..HEAD --oneline` — list commits that will be included in the PR
- `git diff develop...HEAD --stat` — summarize files changed
- Check current branch name with `git branch --show-current`


### 2. Fetch Linear Issues

Collect Linear issues from all available sources, then deduplicate by issue ID.

**Linear connectivity** — before any Linear work, delegate to `agent-linear` (via the Agent tool with `subagent_type: "agent-linear"`, `model: "haiku"`): "Verify Linear MCP connectivity. Return `Connected` or `Unavailable`." Linear is **optional** for this skill — if `agent-linear` returns `Unavailable`, skip Linear integration silently and proceed without it (no further delegations in this skill).

**From arguments** — if `$ARGUMENTS` contains one or more Linear issue URLs or IDs (space or comma separated):
- Parse all issue URLs/IDs from `$ARGUMENTS`
- Delegate to `agent-linear`: "Fetch each of the following issues. Return id, title, state, labels, URL for each. Apply graceful degradation. IDs: `<list>`."

**From branch name** — if no arguments are provided (or in addition to arguments):
- Delegate to `agent-linear`: "Extract Linear issue ID from branch name `<branch>` (regex-extract `<KEY>-<N>` pattern). If found, fetch the issue and return id, title, state, labels, URL."

**From commit messages** — orchestrator scans `git log <base>..HEAD` for Linear issue ID patterns (e.g., `ENG-\d+`, `APP-\d+`). For each additional ID found that wasn't already collected:
- Delegate to `agent-linear`: "Fetch issue `<ID>`. Return id, title, state, labels, URL."
- This ensures all issues referenced in commits are included in the PR

After collecting from all sources, deduplicate by issue ID and sort numerically. If no issues can be found from any source, proceed without Linear context.

#### Determine Target Branch

Using the Linear issues fetched above, determine if this is a hotfix:
- If any fetched issue has the **"Hotfix"** label, this is a hotfix branch. Set target to `production`.
- If no Linear issues are available, or none have the "Hotfix" label, set target to `develop`.
- Do NOT rely on branch name prefix (e.g., `hotfix/`) for hotfix detection — the Linear "Hotfix" label is the single source of truth (see `.claude/rules/git-conventions.md` Hotfix Detection).

If this is a hotfix branch, re-run the comparisons from Step 1 against `production`:
- `git log production..HEAD --oneline`
- `git diff production...HEAD --stat`

If there are no commits ahead of the target branch, stop and tell the user:
> No commits found ahead of `<target>`. Nothing to open a PR for.

### 3. Show PR Plan

Display a summary for user approval:

**When one or no issues:**
```
Branch:  <current-branch> → <target> (develop, or production for hotfix branches)
Title:   <proposed PR title>
Commits: <N commits>
Files:   <N files changed>

Linear:  <issue ID + title, or "none">
```

**When multiple issues:**
```
Branch:  <current-branch> → <target> (develop, or production for hotfix branches)
Title:   <proposed PR title>
Commits: <N commits>
Files:   <N files changed>

Linear:
  - ENG-55: Role listing and detail API
  - ENG-56: Custom role CRUD
  - ENG-57: User role assignment API
  ...
```

Wait for explicit user approval before opening the PR.

### 4. Push Branch

Push the current branch to remote if not already up to date:
```bash
git push -u origin <current-branch>
```

### 5. Open PR

Create the PR using `gh pr create`, targeting `production` for hotfix branches or `develop` for all other branches:

```
gh pr create \
  --base <target> \
  --title "<title>" \
  --body "<body>"
```

**Title format:**
- Single Linear issue: `[ISSUE-ID] <concise description of changes>`
- Multiple Linear issues: `[ISSUE-1, ISSUE-2, ...] <concise summary of all changes>`
- No Linear issue: Use Conventional Commits style: `feat: <description>`, `fix: <description>`, etc.

**Body format** (follows `.github/PULL_REQUEST_TEMPLATE.md`):

**Single issue:**
```markdown
## Summary
<!-- What does this PR do? Link to the Linear issue. -->

Linear: [ISSUE-ID](https://linear.app/...)

## Changes
- <key change 1>
- <key change 2>
- <key change 3>

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Screenshots
<!-- If UI changes, include before/after screenshots -->

## Checklist
<!-- Use the checklist from .github/PULL_REQUEST_TEMPLATE.md (canonical source: .claude/rules/quality-standards.md PR Checklist) -->
```

**Multiple issues:**
```markdown
## Summary
<!-- What does this PR do? -->

<1-2 sentence summary of overall changes>

Linear:
- [ISSUE-1](https://linear.app/...) — Issue 1 title
- [ISSUE-2](https://linear.app/...) — Issue 2 title
- [ISSUE-3](https://linear.app/...) — Issue 3 title

## Changes

### ISSUE-1: Issue 1 title
- <key change 1>
- <key change 2>

### ISSUE-2: Issue 2 title
- <key change 1>
- <key change 2>

### ISSUE-3: Issue 3 title
- <key change 1>
- <key change 2>

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Screenshots
<!-- If UI changes, include before/after screenshots -->

## Checklist
<!-- Use the checklist from .github/PULL_REQUEST_TEMPLATE.md (canonical source: .claude/rules/quality-standards.md PR Checklist) -->
```

Populate the **Summary** and **Changes** sections from the commit log and diff stat gathered in Steps 1 and 2. Group changes by issue when multiple issues are present — use commit messages and diff context to determine which changes belong to which issue. If no Linear issue is available, replace the `Linear:` line with `<!-- No Linear issue linked -->`.

For the **Checklist** section, read `.github/PULL_REQUEST_TEMPLATE.md` and copy the checklist items from it. The canonical definition of these items lives in `.claude/rules/quality-standards.md` (PR Checklist section). Do not hardcode the checklist — always read it from the template file to stay in sync.

### 6. Confirm and Report

After the PR is created:
- Output the PR URL
- If Linear issues were found (same guard that already gates the status update — no-op when no issues):
  1. Delegate to `agent-linear`: "Batch: transition each of the following issues to **`In Review`**. Apply graceful degradation per issue (return per-call results + failure list). Pairs: `[(<id-1>, In Review), (<id-2>, In Review), ...]`."
  2. Delegate to `agent-linear`: "Batch: post a comment on each of the following issues with its specified body verbatim. Apply graceful degradation per issue. Pairs (issue-ID, body): `[(<id-1>, <body-1>), (<id-2>, <body-2>), ...]`."

     **Per-issue comment body (orchestrator composes these before delegating):**
     ```markdown
     ## PR Opened

     **Branch:** `<current-branch>` → `<target>`
     **PR:** [<PR title>](<PR URL>)

     ## What was implemented
     - <key change 1>
     - <key change 2>
     - <key change 3>
     ```

     When multiple issues are present, tailor the "What was implemented" bullet list to each issue's specific changes (using the grouped changes from the PR body). If changes cannot be attributed per-issue, use the full list on every comment.

     **Graceful degradation:** If `agent-linear` reports any per-issue failure, log it and continue — output the failed comment's text so the user can post it manually.

- Add a reminder to merge the PR before proceeding to another ticket:
  > **Before proceeding to the next ticket:** This PR must be **merged** first. Please complete the review and merge process before starting work on another issue.

- If this was a **hotfix PR** (targeting `production`), add a reminder:
  > **Important:** After this PR is merged to `production`, cherry-pick or merge the changes back into `develop` to keep branches in sync.

### 7. Produce Handoff Summary

If this skill was invoked as part of a multi-agent workflow, produce a handoff summary (see `.claude/rules/agent-system.md`).

## Important Notes

- Never push directly to `production` or `develop` — always via PR
- Target `develop` for feature/fix branches, `production` for hotfix branches
- After a hotfix PR is merged to `production`, remind the user to merge or cherry-pick the changes back into `develop`
- Do NOT open the PR without user approval of the plan (Step 3)
- If tests are defined in the project, remind the user to verify they pass before merging
- Follow Conventional Commits format for the PR title when no Linear issue is present
- When multiple Linear issues are on the branch, include all issue IDs in the PR title and list each in the body with grouped changes

## Arguments

$ARGUMENTS
