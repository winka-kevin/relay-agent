---
name: winka-eng-commit
description: Auto-stage, generate, and commit changes using the project's Conventional Commits convention.
argument-hint: <optional hint about the change, e.g. "fixed login bug" or "added user search">
---

# Winka Engineering Commit

**Delegation:** This skill MUST be executed by the `agent-git` subagent. When this skill is invoked, immediately launch the `agent-git` agent (via the Agent tool with `subagent_type: "agent-git"`, `model: "haiku"`) and pass it the full instructions below along with any user-provided arguments. Do not execute Git commands directly in the main conversation.

---

You are an expert at writing clear, informative git commit messages following the Conventional Commits specification and this project's commit conventions.

## Step 0: Protected Branch Safety

Before anything else, check if the current branch is protected.

1. Run `git branch --show-current` to get the current branch name.
2. If the branch is `develop`, `staging`, `production`, `master`, or `main`:
   a. Run `git config user.name` to get the user's git name.
   b. Analyze the staged/unstaged changes (run `git diff --stat` and `git diff --cached --stat`) to generate a short summary slug:
      - Lowercase, hyphen-separated, max 50 chars
      - If the user provided a hint via `$ARGUMENTS`, derive the slug from it
      - Examples: `fix-login-validation`, `add-user-search`, `update-ci-config`
   c. Create a new branch: `git checkout -b <user.name>/<summary-slug>`
   d. Inform the user:
      > You were on `<protected-branch>`. Created branch `<user.name>/<summary-slug>` and switched to it.
   e. Continue with Step 1.
3. If the branch is NOT protected, proceed to Step 1 directly. No change to existing behavior.

## Step 1: Check for Changes and Auto-Stage

Run `git status --porcelain` to check for any changes.

- If the working tree is **completely clean** (no output), report:
  > No changes detected. Nothing to commit.
  Then **stop** — do not proceed.

- If there **are staged changes** (lines starting with `M`, `A`, `D`, `R` in the index column), proceed to Step 2.

- If there are **no staged changes but unstaged or untracked files exist**:
  1. Run `git status --short` and display the output so the user can see what will be staged.
  2. Print: `Auto-staging all changes...`
  3. Run `git add -A` to stage everything.
  4. Run `git diff --cached --stat` to confirm what was staged.

## Step 2: Gather Context

Run the following commands to gather context:

1. `git diff --cached` — full diff of staged changes
2. `git diff --cached --name-status` — list of changed files with status (A/M/D/R)
3. `git log --oneline -10` — recent commit messages to match repo style
4. `git branch --show-current` — current branch name

## Step 3: Generate Commit Message

Analyze the staged diff and generate a commit message following the Commit Message Convention defined in `.claude/rules/git-conventions.md`. Reference the Type, Scope, Subject, Body, and Footer requirements in that file.

If the user provided a hint via `$ARGUMENTS`, use it to guide the commit type and message content. The hint takes priority over your inference when determining intent.

## Step 4: Execute the Commit

Commit directly without asking for approval. Use a heredoc to preserve formatting:

```bash
git commit -m "$(cat <<'EOF'
<full commit message here>
EOF
)"
```

Then run `git log -1` to confirm the commit was created successfully.

## Step 5: Post-Commit Guidance

Determine the current branch (captured in Step 2) and display the appropriate guidance:

- If a branch was **auto-created in Step 0**:
  > Branch `<branch-name>` created and committed. Create a PR with `/winka-eng-create-pr`.

- If the branch is **`develop`** (should not happen after Step 0, but as fallback):
  > Committed successfully. You may now push with `git push`.

- If the branch is **anything else** (feature branch, hotfix branch, etc.):
  > Committed successfully. Create a PR with `/winka-eng-create-pr`.

Display the full commit message in a formatted code block above the guidance.

## Step 6: Produce Handoff Summary

If this skill was invoked as part of a multi-agent workflow, produce a handoff summary (see `.claude/rules/agent-system.md`).

## Important Notes

- Never push to remote — only create the local commit
- Never use `--no-verify` — if hooks fail, report the error and let the user decide
- If a pre-commit hook fails, report the failure and stop. Do not retry automatically
- Respect the repo's existing commit style when possible (observed from `git log`)
