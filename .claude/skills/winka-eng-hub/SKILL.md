---
name: winka-eng-hub
description: Show all available skills, recent commits, project info, and next step advice.
---

# Hub — Project Dashboard

Display a unified dashboard showing project info, recent activity, available skills, and contextual next-step advice.

## Step 1: Gather Context

Run the following checks in parallel to collect dashboard data:

### 1a. Git State
- `git branch --show-current` — current branch
- `git status --porcelain` — uncommitted changes (count lines)
- `git log --oneline --format="%h %an — %s" -5` — 5 most recent commits with author

### 1b. Initialization State
Read `CLAUDE.md` and check if it contains "INITIALIZATION REQUIRED".
- If present → status is `NOT INITIALIZED`
- If absent → status is `INITIALIZED`

### 1c. Project Created Date
Run `git log --reverse --format="%ai" | head -1` to get the date of the first commit (project creation date). Format as `YYYY-MM-DD`.

### 1d. GitHub Repo Link
Run `git remote get-url origin 2>/dev/null` to get the remote URL. Convert SSH URLs (`git@github.com:org/repo.git`) to HTTPS format (`https://github.com/org/repo`). Strip trailing `.git`.

- **Failure** (no remote configured): Record `no remote`.

### 1e. Open PRs (optional)
Run `gh pr list --author @me --state open --limit 5 2>/dev/null` to check for open PRs.

- **Success**: Record PR titles and numbers.
- **Failure** (gh not installed or not authenticated): Skip this section silently.

### 1f. Branch Divergence (vs develop)
Run `git rev-list --count HEAD ^develop 2>/dev/null` and `git rev-list --count develop ^HEAD 2>/dev/null`.

- If on `develop` or `production` directly: Record as `N/A`.
- Otherwise: Record as `<ahead> ahead, <behind> behind develop` (e.g., `3 ahead, 0 behind develop`).

### 1g. Linear MCP Health
Delegate to `agent-linear` (via the Agent tool with `subagent_type: "agent-linear"`, `model: "haiku"`): "Verify Linear MCP connectivity. Return `Connected` or `Unavailable`." Linear is **optional** for this skill.

- **Connected**: Record as `Connected`.
- **Unavailable**: Record as `Unavailable`.

### 1h. Active Linear Issue (from branch name)
If Step 1g returned `Connected`, delegate to `agent-linear`: "Fetch the active Linear issue from branch name `<current-branch>` — extract the issue ID via regex (e.g., `eng-42-some-feature` → `ENG-42`), and if extracted, fetch the issue and return `<ID> — <title> [<status>]`; otherwise return `not detected`. Apply graceful degradation."

- **Returned `<ID> — <title> [<status>]`**: Record verbatim (e.g., `ENG-42 — Implement workflow dashboard [In Progress]`).
- **Returned `not detected`**: Record as `not detected`.
- **Linear unavailable (Step 1g was `Unavailable`)**: Record as `not detected` without delegating.

### 1i. PR Review State (current branch)
Run `gh pr view --json number,reviewDecision 2>/dev/null` to check the review decision on an open PR on this branch.

- **Success**: Record as `Approved`, `Changes requested`, `Review required`, or `None`.
- **Failure** (no PR or gh unavailable): Record as `None`.
- **If no open PR**: Record as `No open PR`.

## Step 2: Display Dashboard

Display the complete dashboard as a single formatted output. Use the exact format below — substitute only the dynamic values.

### Format Rules
- Separator lines — `━` (U+2501), exactly 55 characters wide
- All content indented 2 spaces
- No emoji
- Sections separated by blank lines

### Dashboard Layout

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  HUB — Project Dashboard
  Branch: <current-branch>  |  Status: <INITIALIZED | NOT INITIALIZED>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Project
  ───
  Repo:           <https://github.com/org/repo>
  Created:        <YYYY-MM-DD>
  Uncommitted:    <N files with changes | clean>
  Branch:         <N ahead, N behind develop | N/A>
  Linear issue:   <ENG-42 — Issue title [In Progress] | not detected>

  Integrations
  ───
  Linear MCP:     <Connected | Unavailable>
  GitHub CLI:     <Authenticated | Unavailable>
  PR review:      <Approved | Changes requested | Review required | No open PR>

  Recent Commits
  ───
  <short-hash> <author> — <subject>
  <short-hash> <author> — <subject>
  <short-hash> <author> — <subject>
  <short-hash> <author> — <subject>
  <short-hash> <author> — <subject>

  Open PRs
  ───
  #<number>  <title>
  #<number>  <title>
  (or: No open PRs)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Skills
  ───
  /winka-eng-implement-spec    Pick up and implement Linear issues
  /winka-eng-implement-request Apply code review feedback
  /winka-eng-write-tests       Write comprehensive tests for code areas
  /winka-eng-run-tests         Run the project test suite
  /winka-eng-commit            Auto-stage and commit changes
  /winka-eng-create-pr         Create a PR from current branch
  /winka-eng-review-pr         Review a PR and post feedback
  /winka-eng-file-issue        File a Bug or Refinement issue (parent optional)
  /winka-eng-sync-template     Pull latest template updates
  /winka-eng-initialize        Re-run infrastructure checks
  /winka-eng-hub               Show this dashboard

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Next Steps
  ───
  <contextual advice — see Step 3>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Conditional Sections

- **If NOT INITIALIZED**: Replace the "Recent Commits", "Open PRs" sections with:
  ```
  This project is not initialized. Run /winka-eng-initialize first.
  ```
  And only show `/winka-eng-initialize` in the Skills section.

- **If no remote configured**: Show `Repo: no remote configured` in the Project section.

- **If no open PRs section data**: Omit the "Open PRs" section entirely.

## Step 3: Generate Next Step Advice

Analyze the gathered context and provide 1-3 actionable next steps. Use the following decision logic:

### Priority Order

1. **NOT INITIALIZED** → "Run `/winka-eng-initialize` to set up the project."

2. **Linear MCP unavailable** → "Linear MCP is not connected. `/winka-eng-implement-spec` and `/winka-eng-implement-request` will fail. Check your MCP server configuration."

3. **Uncommitted changes exist** → "You have uncommitted changes. Run `/winka-eng-commit` to commit them."

4. **Branch is behind develop** → "Your branch is behind `develop`. Consider rebasing before opening a PR to avoid conflicts."

5. **PR has changes requested** → "Your PR has change requests. Run `/winka-eng-implement-request` to apply the feedback."

6. **On a feature branch with commits ahead of develop** → "Your branch has commits ready. Run `/winka-eng-create-pr` to open a PR."

7. **Open PRs awaiting review** → "You have open PRs. Run `/winka-eng-review-pr <url>` to review one."

8. **On develop/production with clean tree** → "Ready for new work. Run `/winka-eng-implement-spec` to pick up a Linear issue."

9. **Default** → "All caught up. Check Linear for new issues."

Display the top 1-3 applicable steps (skip any that don't apply). Format each as:

```
  → <advice text>
```

## Important Notes

- This skill takes no arguments
- Do NOT modify any files — this is a read-only dashboard
- Do NOT ask for user input — display the dashboard and stop
- Aggregate all data before displaying — no progressive output
- If any data source fails, gracefully degrade (show what you can)
- Keep the dashboard compact — this is a quick status check, not a report
