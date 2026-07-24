---
name: winka-eng-initialize
description: Run infrastructure readiness checks (Linear MCP, branches, git config) and clear the initialization gate.
---

# Initialize — Infrastructure Readiness Check

Run all infrastructure checks, display results grouped by status, and clear the initialization gate if this is the first run.

This skill takes no arguments.

## Step 1: Detect Mode

Read `CLAUDE.md` and check if it contains "INITIALIZATION REQUIRED".

- If it contains "INITIALIZATION REQUIRED" → `mode = first_init`
- Otherwise → `mode = recheck`

Store this for use in Steps 3 and 4.

## Step 2: Prompt for Missing Configuration (first_init mode only)

**Skip this step if mode = recheck.**

If mode = first_init, check if both `LINEAR_SPEC_ANALYSTS_TEAM_ID` and `LINEAR_PRODUCT` are set in the environment or `.env` file.

### 2a. Prompt for LINEAR_SPEC_ANALYSTS_TEAM_ID

If not set, prompt the user:

```
LINEAR_SPEC_ANALYSTS_TEAM_ID is required for the scope discovery protocol.
It specifies which Linear team receives refinement issues during implementation.

What is your spec analysts team ID in Linear?
(This is used when out-of-scope findings are discovered during /winka-eng-implement-spec)

> [await user input]
```

After receiving valid input (UUID/ID format), store the value for Step 4.

### 2b. Prompt for LINEAR_PRODUCT

If not set, prompt the user:

```
LINEAR_PRODUCT is required for the scope discovery protocol.
It specifies the product label applied to refinement issues during implementation.

Examples: api, web, mobile, platform, backend, frontend

What is your product label?
> [await user input]
```

After receiving valid input (alphanumeric label), store the value for Step 4.

## Step 3: Run Infrastructure Checks

Run every check below sequentially. Record each result (PASS or FAIL) and its detail text. Do NOT display anything yet — all output happens in Step 5.

### Check 1: Linear MCP

Delegate to `agent-linear` (via the Agent tool with `subagent_type: "agent-linear"`, `model: "haiku"`): "Verify Linear MCP connectivity. Return `Connected` (with the raw `list_teams` payload so the first team name can be displayed) or `Unavailable`." Linear is **optional** for this skill — the skill records FAIL/PASS rather than halting.

- **Connected**: Record PASS. Detail: `connected (team: <first-team-name>)` — use the first team's name from the raw payload.
- **Unavailable** (tool not found, error, or timeout): Record FAIL. Detail: `not configured`

### Check 2: Branch — develop

Run `git branch -a` and look for `develop` (local or `remotes/origin/develop`).

- **Exists**: Record PASS. Detail: `already exists`
- **Missing**: Run `git branch develop production && git push -u origin develop`
  - If push succeeds: Record PASS. Detail: `created from production`
  - If push fails: Record FAIL. Detail: `failed to create`

### Check 3: Branch — staging

Run `git branch -a` and look for `staging` (local or `remotes/origin/staging`).

- **Exists**: Record PASS. Detail: `already exists`
- **Missing**: Run `git branch staging production && git push -u origin staging`
  - If push succeeds: Record PASS. Detail: `created from production`
  - If push fails: Record FAIL. Detail: `failed to create`

### Check 4: Git user config

Run `git config user.name` and `git config user.email`.

- **Both set**: Record PASS. Detail: `<name> <<email>>`
- **Either missing**: Record FAIL. Detail: `not configured`

### Check 5: LINEAR_SPEC_ANALYSTS_TEAM_ID

Check if the environment variable `LINEAR_SPEC_ANALYSTS_TEAM_ID` is set (from Step 2 prompt, `.env`, or environment).

- **Set**: Record PASS. Detail: `<value>` (show the team ID)
- **Unset**: Record FAIL. Detail: `not configured`

### Check 6: LINEAR_PRODUCT

Check if the environment variable `LINEAR_PRODUCT` is set (from Step 2 prompt, `.env`, or environment).

- **Set**: Record PASS. Detail: `<value>` (show the product label)
- **Unset**: Record FAIL. Detail: `not configured`

## Step 4: Persist Values (first_init mode only)

**Only execute this step if mode = first_init.**

If the user provided values in Step 2, persist them so they survive across sessions. Write to `.env` (the actual, gitignored, per-developer file) as the primary destination; leave `.env.example` as a committed template with placeholders.

### 4a. Write `.env` (primary)

If `.env` does not exist, create it with the two keys below. If `.env` already exists, **update in place** without adding duplicates.

```
LINEAR_SPEC_ANALYSTS_TEAM_ID="<user-provided-team-id>"
LINEAR_PRODUCT="<user-provided-product-label>"
```

**Update-in-place algorithm (deterministic — use this exact sequence, not shell `sed`):**

1. Read the full contents of `.env` with the `Read` tool. If `.env` does not exist, treat the contents as an empty string and continue to step 2 (both keys will be missing → both queued for append).
2. For each key (`LINEAR_SPEC_ANALYSTS_TEAM_ID`, then `LINEAR_PRODUCT`), scan the contents line-by-line looking for **the first line that starts with `KEY=`** (no leading whitespace, exact case match, no leading `#` — comments do NOT count). Comment lines like `# LINEAR_SPEC_ANALYSTS_TEAM_ID` are documentation, not the value line.
3. If such a line exists, replace it with `KEY="<value>"`. If no such line exists, queue it for append.
4. Write the full updated contents back with the `Write` tool. Append any queued keys at the end of the file (one per line), preserving any existing trailing newline.

**Do NOT** use `Bash` with `sed -i` or shell redirection — those vary by OS and can corrupt the file. The Read→Edit/Write path is deterministic across platforms.

**Important:** `.env` is gitignored (see `.gitignore`). Real values must never be committed.

### 4b. Refresh `.env.example` (committed template)

If `.env.example` does not exist, create it from this template. If it does exist, leave its keys as placeholders — never write real values into `.env.example`:

```
# Linear Configuration
# Required for scope discovery protocol and refinement issue creation

# LINEAR_SPEC_ANALYSTS_TEAM_ID
# The Linear team ID that receives refinement issues created during implementation.
# These are out-of-scope findings discovered during /winka-eng-implement-spec and /winka-eng-implement-request.
# Find this in Linear: navigate to your team, copy the team ID from the URL or team settings.
# Example: "65d8f3c1-b2a4-41c2-9e1a-7f6d3c5e8a2b"
LINEAR_SPEC_ANALYSTS_TEAM_ID=

# LINEAR_PRODUCT
# The product label applied to refinement issues created during implementation.
# Use a short label that identifies your product/area (e.g., "api", "web", "mobile", "platform").
# This helps organize refinement tickets by product domain.
# Example: "api"
LINEAR_PRODUCT=
```

The next developer cloning this project copies `.env.example` → `.env` and fills in their own values (or re-runs `/winka-eng-initialize`).

## Step 5: Display Checklist

Display the complete checklist grouped by status. Use the exact format below — substitute only the dynamic values.

### Format Rules

- Use literal `+` and `x` characters as prefixes — do NOT convert these to markdown bullet points, list syntax, or any other symbol. Output them as plain text `+` and `x`.
- Check name followed by detail on the same line, separated by `—`
- No box-drawing characters — use markdown headers and plain text
- No emoji
- Group checks: show all passed items first under "Ready", then all failed items under "Needs attention"
- If a group is empty, omit it entirely
- Result line always starts with `Result:`
- Keep it scannable — one line per check, minimal decoration
- Wrap the entire checklist output in a markdown code block (triple backticks) so that formatting is preserved exactly as written

### If all checks passed — first_init mode

```
## Readiness Check — ready

Ready
  + Linear MCP — <detail>
  + Branch: develop — <detail>
  + Branch: staging — <detail>
  + Git user — <detail>
  + LINEAR_SPEC_ANALYSTS_TEAM_ID — <detail>
  + LINEAR_PRODUCT — <detail>

Result: All checks passed. Initialization complete.

Next steps:
  /winka-eng-implement-spec  — pick up and implement Linear issues
  /winka-eng-create-pr       — create a PR when ready
```

### If all checks passed — recheck mode

```
## Readiness Check — ready

Ready
  + Linear MCP — <detail>
  + Branch: develop — <detail>
  + Branch: staging — <detail>
  + Git user — <detail>
  + LINEAR_SPEC_ANALYSTS_TEAM_ID — <detail>
  + LINEAR_PRODUCT — <detail>

Result: All checks passed. Project is initialized.
```

### If any checks failed

Group passed and failed checks separately. Show fix instructions inline with each failed item. The gate is NOT cleared.

```
## Readiness Check — not ready

Ready
  <list only the checks that passed, e.g.:>
  + Linear MCP — <detail>
  + Git user — <detail>

Needs attention
  <list only the checks that failed, each with a fix instruction:>
  x Linear MCP — add Linear MCP server in Claude Code settings, then restart
  x Branch: develop — run: git branch develop production && git push -u origin develop
  x LINEAR_SPEC_ANALYSTS_TEAM_ID — see action required below
  x LINEAR_PRODUCT — see action required below

Result: <N> check(s) need attention. See details below.
```

### Fix Details Per Check

When a local check fails, include the fix command directly in the "Needs attention" line. For checks that need more context, append a brief note.

| Failed check                 | Line to display                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| Linear MCP                   | `x Linear MCP — add Linear MCP server in Claude Code settings, then restart`                             |
| Branch: develop              | `x Branch: develop — run: git branch develop production && git push -u origin develop`                    |
| Branch: staging              | `x Branch: staging — run: git branch staging production && git push -u origin staging`                    |
| Git user                     | `x Git user — run: git config --global user.name "Your Name" && git config --global user.email "you@..."` |
| LINEAR_SPEC_ANALYSTS_TEAM_ID | `x LINEAR_SPEC_ANALYSTS_TEAM_ID — not configured (re-run /winka-eng-initialize to set)`                  |
| LINEAR_PRODUCT               | `x LINEAR_PRODUCT — not configured (re-run /winka-eng-initialize to set)`                                |

## Step 6: Clear Initialization Gate

**Only execute this step if ALL of the following are true:**

1. `mode = first_init`
2. All 6 checks passed (no FAIL results)

**Skip entirely if mode = recheck or if any check failed.**

### 6a. Update CLAUDE.md

Remove the initialization gate block from `CLAUDE.md`. This is everything from the start of the file through the `---` separator and the blank line after it. The file should start with `# Project:` after this edit.

Specifically, remove:
- The `⚠️ **INITIALIZATION REQUIRED**` line
- The description paragraph
- The blockquote with the example
- The "Do not perform..." line
- The blank line
- The `---` separator
- The blank line after `---`

### 6b. Commit initialization changes

After updating CLAUDE.md, commit the change with:

- Stage only the modified file: `CLAUDE.md`
- Commit message: `chore: clear initialization gate`
- Do NOT push — only commit locally

## Important Notes

- Do NOT display results progressively — run all checks first, then show the complete checklist as one output
- Do NOT modify CLAUDE.md in recheck mode
- In first_init mode, Step 2 prompts for LINEAR_SPEC_ANALYSTS_TEAM_ID and LINEAR_PRODUCT, and Step 4 writes them to `.env` (primary, gitignored) and keeps `.env.example` as a committed template with placeholders
- In recheck mode, Steps 2 and 4 are skipped — proceed directly to infrastructure checks
- Branch creation is automatic — no user confirmation needed
- `LINEAR_SPEC_ANALYSTS_TEAM_ID` and `LINEAR_PRODUCT` are **required** for scope discovery protocol in `/winka-eng-implement-spec` and `/winka-eng-implement-request`
- The skill takes no arguments
