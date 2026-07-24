---
name: winka-eng-file-issue
description: Manually create a Linear issue — Bug or Refinement. Bugs capture repro/severity/logs. Refinements capture spec boundary gaps for analyst review. Parent feature link is optional.
argument-hint: "\"<description>\" [<PARENT-ISSUE-ID>]"
model: haiku
---

# File Issue

Create a Linear issue — either a **Bug** (something broken) or a **Refinement** (a scope gap or spec boundary to track). Severity assignment and duplicate detection are included for both types. Parent feature linkage is optional — when provided, a traceability comment is posted on the parent.

## Workflow Steps

### 1. Parse Arguments

Parse `$ARGUMENTS` to extract:
- **Description** (required) — text in quotes (e.g., `"Login button unresponsive on mobile"`)
- **Parent issue ID** (optional) — token matching `[A-Z]+-[0-9]+` (e.g., `ENG-42`)

If description is missing, ask the user before proceeding. Parent ID may be omitted — in that case the issue is created standalone.

### 2. Linear MCP Preflight

Delegate to `agent-linear` (via the Agent tool with `subagent_type: "agent-linear"`, `model: "haiku"`): "Verify Linear MCP connectivity. Return `Connected` or `Unavailable`." Linear is **required** for this skill.

If `agent-linear` returns `Unavailable`, stop and inform the user:
> Linear MCP server is not available. Please configure the Linear integration in settings before filing issues.

### 3. Issue Type Picker

Ask the user to select the issue type:

```
What type of issue are you filing?

1 — Bug (something broken that needs fixing)
2 — Refinement (a scope gap or spec boundary to track)
```

If the user skips or provides invalid input, default to `1` (Bug).

Store the selection as `issue_type`: `bug` or `refinement`. All subsequent steps branch on this value.

### 4. Resolve Team

The issue is created at the team level only. The skill never links the new issue to a project — triage decides project membership later.

#### Bug Path

**If parent issue ID was provided:**

Delegate to `agent-linear`: "Fetch issue `<parent-id>`. Return title, team ID, URL. Apply graceful degradation."

If `agent-linear` reports the issue does not exist, stop and ask the user to verify the issue ID. The bug will inherit the parent's team.

**If no parent issue ID was provided:**

Delegate to `agent-linear`: "List teams." Then present a team picker:

```
No parent issue provided — filing standalone bug. Pick a team:

1 — <Team A> (<KEY-A>)
2 — <Team B> (<KEY-B>)
...
```

If only one team exists, auto-select it.

#### Refinement Path

**If parent issue ID was provided:** Delegate to `agent-linear`: "Fetch issue `<parent-id>` — return title and URL only (do NOT use the parent's team for the refinement)."

**Team resolution order:**

1. Check if `LINEAR_SPEC_ANALYSTS_TEAM_ID` environment variable is set. If set, delegate to `agent-linear`: "Resolve team `<env value>` via `get_team`. Return team name on success or not-found otherwise." If `agent-linear` returns the team, use it.
2. If the env var is unset or `agent-linear` returns not-found, delegate to `agent-linear`: "List teams." Show the team picker (same as the bug path fallback) with a note:

```
LINEAR_SPEC_ANALYSTS_TEAM_ID not set — using manual team selection.
Run /winka-eng-initialize to configure.

Pick a team for this refinement:

1 — <Team A> (<KEY-A>)
2 — <Team B> (<KEY-B>)
...
```

If only one team exists, auto-select it.

### 5. Severity Picker

#### Bug Path

Ask the user to select severity level:

```
What's the severity of this bug?

1 — Urgent (P1)
2 — High (P2)
3 — Medium (P3) [default]
4 — Low (P4)
```

If the user skips or provides invalid input, default to `3` (Medium).

Store the mapping:
- Urgent → priority `1`
- High → priority `2`
- Medium → priority `3`
- Low → priority `4`

#### Refinement Path

Skip this step entirely. Auto-set `priority: 4` (Low). Refinements are not urgent — triage adjusts priority if needed.

### 6. Gather Context

#### Bug Path — Steps 6a, 6b, 6c

##### 6a. Environment & Browser

Ask for the following context:

**Environment** — ask if not obvious:
- Is this a specific environment (dev, staging, prod)?
- Any build/version number, commit hash, or deployment info?

**Browser** (conditional) — only if the project's tech stack includes a browser-based frontend:
- Browser name and version (e.g., Chrome 125.0, Safari 17.1)
- Viewport/device (e.g., Desktop 1920x1080, iPhone 14)
- If unclear or not applicable, skip this field entirely.

##### 6b. Reproduction Details

Ask three sequential prompts. Each accepts free text (multi-line OK — user pastes a block) or the literal word `skip`.

1. **Steps to reproduce**:
   > Walk me through the steps to reproduce this bug. Type the steps now, or `skip` to leave blank.

2. **Expected behavior**:
   > What should happen? Type the expected behavior, or `skip`.

3. **Actual behavior**:
   > What actually happens? Type the actual behavior, or `skip`.

**Severity-aware encouragement:** If the severity selected in Step 5 is `Urgent` (P1) or `High` (P2) AND the user types `skip` for any of the three repro fields, warn before accepting:

```
⚠ Severity is <URGENT|HIGH>. Reproduction details are strongly recommended for this severity tier. Skip anyway? (y/n) [default: n]
```

If the user confirms `y`, leave the field empty. If `n` or anything else, re-prompt the field once. If the user skips again on the re-prompt, accept the skip silently.

For `Medium` (P3) or `Low` (P4), accept `skip` without warning.

##### 6c. Additional Context (all optional)

Ask three sequential prompts. All skippable.

1. **Frequency** — picker:

   ```
   How often does this bug occur?

   1 — Always
   2 — Sometimes
   3 — Once / one-time
   4 — Skip
   ```

   Map to display values: `Always`, `Sometimes`, `Once`. Skip = empty.

2. **Logs / console output** (multi-line OK):
   > Paste relevant logs, stack traces, or console output, or `skip`.

3. **Attachment URL** (single line):
   > Paste a screenshot or asset URL (e.g., from Linear, S3, GitHub), or `skip`.

#### Refinement Path — Steps 6d, 6e

##### 6d. Finding Details

Ask two sequential prompts. Both are required — re-prompt once if the user types `skip`.

1. **Finding description** (required):
   > Describe the finding. What did you discover that falls outside the current spec? Type now, or `skip`.

   If the user types `skip`, re-prompt once:
   > Finding description is required for actionable refinement tickets. Please describe the finding, or `skip` again to leave blank.

   If the user skips the re-prompt, accept and leave empty.

2. **Spec boundary crossed** (required):
   > Which spec boundary does this cross? Reference the specific spec section or assumption that makes this out-of-scope. Type now, or `skip`.

   Same re-prompt behavior as above:
   > Spec boundary is required for actionable refinement tickets. Please describe the boundary, or `skip` again to leave blank.

##### 6e. Context for Spec Author (optional)

Single prompt, skippable:

> Any additional context that would help the spec author understand this refinement? Type context now, or `skip`.

### 7. Duplicate Detection

Delegate to `agent-linear` with filters based on `issue_type` (orchestrator constructs the search params; agent returns raw candidates):

#### Bug Path

Delegate to `agent-linear`: "Search for issue candidates. Return raw candidates. Apply graceful degradation.
- `team`: `<team-id>`
- `label`: `bug` (case-insensitive)
- `state`: `Triage` (or open states only)"

For each bug returned, compare its title against the provided description using fuzzy matching (e.g., check if key words overlap).

If any potential duplicates are found, display them:

```
Possible duplicates found:
- [BUG-12] Login button unresponsive on mobile (Triage)
- [BUG-8] Mobile button not clickable (In Review)

Continue filing this bug? (y/n) [default: n]
```

#### Refinement Path

Delegate to `agent-linear`: "Search for issue candidates. Return raw candidates. Apply graceful degradation.
- `team`: `<team-id>` (the spec analysts team)
- `label`: `Refinement`
- `state`: `Triage` (or open states only)"

If any potential duplicates are found, display them:

```
Possible duplicates found:
- [SA-15] [Refinement] Missing RBAC spec boundary (Triage)
- [SA-9] [Refinement] Email notification scope gap (Triage)

Continue filing this refinement? (y/n) [default: n]
```

#### Both Paths

If the user responds `n` or skips, stop without creating an issue.

If `y`, proceed to Step 8.

### 8. Ensure Label Exists

#### Bug Path

Delegate to `agent-linear`: "Ensure label `Bug` exists on team `<team-id>` with description `Something broken that needs fixing` and color `#EF5350`. Match case-insensitively (`Bug`, `bug`, `BUG` all acceptable). Return the resolved label name."

Capture the resolved label name for use in Step 9.

#### Refinement Path

Delegate to `agent-linear`: "Ensure label `Refinement` exists on team `<team-id>` with description `Scope gap or spec boundary that needs spec analyst review` and color `#7E57C2`. Match case-insensitively. Return the resolved label name."

Capture the resolved label name.

Additionally, if `LINEAR_PRODUCT` environment variable is set:
- Delegate to `agent-linear`: "Ensure label `<LINEAR_PRODUCT value>` exists on team `<team-id>` with color `#42A5F5`. Return the resolved label name."
- Append the resolved name to the labels array alongside `Refinement`.

If `LINEAR_PRODUCT` is unset, proceed with only the `Refinement` label.

### 8b. Product Label Picker (optional)

Delegate to `agent-linear`: "List product labels." Apply graceful degradation.

If labels are returned, present a picker:

```
Assign a product label to this issue? (optional)

1 — <Label A>
2 — <Label B>
...
s — Skip (no product label)
```

If only one product label exists, still show the picker — do not auto-select.

If the user picks a label, capture it for use in Step 9 (appended to the labels array).

If the user types `s`, `skip`, or provides no input, proceed without a product label.

If `agent-linear` returns no product labels or reports a failure, skip silently and proceed.

### 8c. Polish Free-Text Inputs (grammar / clarity pass)

Before rendering the body, run a light grammar and clarity polish on user-typed free-text fields. Goal: ticket reads professionally and unambiguously without changing meaning.

#### Bug Path — Apply polish to:
- `description` (from Step 1 arguments)
- `steps` (Step 6b)
- `expected` (Step 6b)
- `actual` (Step 6b)

#### Refinement Path — Apply polish to:
- `description` (from Step 1 arguments)
- `finding` (Step 6d)
- `spec_boundary` (Step 6d)
- `context` (Step 6e)

#### Both Paths — Do NOT polish:
- `logs` — preserve raw output verbatim (grammar fixes corrupt log lines)
- `attachment` URL — preserve verbatim
- Any field captured via picker (severity, frequency)

**Polish rules:**
- Fix capitalization (sentence-initial caps, proper nouns).
- Fix punctuation (terminal periods, comma usage).
- Fix obvious typos and subject/verb agreement.
- Expand telegraphic fragments into clear sentences when meaning is unambiguous (e.g., `go to /login, unable to login` → `Navigate to /login. Unable to log in.`).
- Preserve technical terms, paths, identifiers, URLs, file names, and code-like tokens verbatim (e.g., `/login`, `setNavContext`, `match_id`, `useMemo`).
- Preserve user-supplied bullet/numbered list structure.
- Do NOT add information the user did not provide.
- Do NOT change meaning, scope, or severity claims.
- If a field is a single short phrase (e.g., `mobile freezes`), expand to a full sentence only if the meaning is unambiguous; otherwise leave as-is.

**If polish changes a field substantively:** show a one-line preview before Step 9:

```
Polished:
  Steps:    "Navigate to /login. Unable to log in."
  Expected: "User should be able to log in successfully."
  Actual:   "Login attempt fails silently."
```

Proceed automatically — no confirmation prompt unless the user explicitly asks for review.

### 9. Create Issue

Delegate to `agent-linear`: "Create issue with the following fields exactly. Apply graceful degradation. Return the created ID and URL." Fields are based on `issue_type`:

#### Bug Path

```
title: "[Bug] <description>"
team: <resolved-team-id>
priority: <from severity picker>
state: "Triage"
labels: ["<resolved-bug-label>"]  # append product label from Step 8b if selected
description: <rendered bug body — see Bug Body below>
```

#### Refinement Path

```
title: "[Refinement] <description>"
team: <resolved-team-id>
priority: 4
state: "Triage"
labels: ["<resolved-refinement-label>"]  # append LINEAR_PRODUCT label if set; append product label from Step 8b if selected
description: <rendered refinement body — see Refinement Body below>
```

The skill never passes a `project` field — issues land at the team level only.

#### Bug Body Rendering Rules

Render only fields that have values. **Skipped fields are omitted entirely** — do NOT emit any `(to be filled in by assignee)` placeholder text.

Header lines (single-line `**Field:**` form): omit the entire line if value is empty.
Section blocks (multi-line content): omit the entire block including its heading if value is empty.

Field-by-field rendering:

| Field | Source | Render rule |
|---|---|---|
| `**Environment:**` | Step 6a | omit line if empty |
| `**Browser:**` | Step 6a | omit line if empty |
| `**Severity:**` | Step 5 | always render (Urgent/High/Medium/Low) |
| `**Frequency:**` | Step 6c | omit line if skipped |
| `**Parent feature:**` | Step 4 | omit line if standalone — format: `<ISSUE-ID> — <parent title>` |
| `**Description:**` | Step 1 args | always render |
| `**Steps to reproduce:**` | Step 6b | omit entire block (heading + content) if skipped |
| `**Expected:**` | Step 6b | omit entire block if skipped |
| `**Actual:**` | Step 6b | omit entire block if skipped |
| `**Logs / console output:**` | Step 6c | omit entire block if skipped; render content inside a fenced code block to preserve formatting |
| `**Attachment:**` | Step 6c | omit line if skipped |

Bug body template (outer fence uses `~~~` because inner Logs block needs literal triple backticks — actual Linear body uses standard triple backticks for Logs fence):

~~~
**Environment:** <env>
**Browser:** <browser>
**Severity:** <Urgent|High|Medium|Low>
**Frequency:** <Always|Sometimes|Once>
**Parent feature:** <ISSUE-ID> — <parent title>

**Description:**
<description>

**Steps to reproduce:**
<steps>

**Expected:**
<expected>

**Actual:**
<actual>

**Logs / console output:**
```
<logs>
```

**Attachment:** <url>
~~~

#### Refinement Body Rendering Rules

Same conditional rendering principle — omit fields entirely if empty/skipped.

| Field | Source | Render rule |
|---|---|---|
| `**Parent feature:**` | Step 4 | omit line if standalone — format: `<ISSUE-ID> — <parent title>` |
| `**Finding:**` | Step 6d | always render (required field) |
| `**Spec boundary crossed:**` | Step 6d | always render (required field) |
| `**Context:**` | Step 6e | omit entire block if skipped |

Refinement body template:

```
**Parent feature:** <ISSUE-ID> — <parent title>

**Finding:**
<finding description>

**Spec boundary crossed:**
<spec boundary>

**Context:**
<context for spec author>
```

#### On Success

Capture:
- Newly created issue ID (e.g., `BUG-42` or `SA-15`)
- Linear URL of the new issue
- For bugs only: count of repro fields filled (Steps + Expected + Actual, where filled = non-skip), 0–3

### 10. Post Comment on Parent Issue (only if parent provided)

**Skip this step entirely if no parent issue ID was provided.**

#### Bug Path

Delegate to `agent-linear`: "Post a comment on issue `<parent-id>` with the body below verbatim. Apply graceful degradation."

Body:
```
**[<SEVERITY>] bug filed:** [<BUG-ID>](<bug-url>) — <description>

Environment: <env>
```

Where `<SEVERITY>` is displayed as:
- `URGENT` for priority 1
- `HIGH` for priority 2
- `MEDIUM` for priority 3
- `LOW` for priority 4

#### Refinement Path

Delegate to `agent-linear`: "Post a comment on issue `<parent-id>` with the body below verbatim. Apply graceful degradation."

Body:
```
**[REFINEMENT] scope gap filed:** [<ISSUE-ID>](<issue-url>) — <description>

Spec boundary: <spec_boundary>
```

Both comment formats provide full context on the parent issue without requiring the reader to open the child.

### 11. Report

Display the created issue to the user. Render only lines whose underlying value is present.

#### Bug Path

```
✓ Bug filed: [<BUG-ID>](<linear-url>)
  Severity: <URGENT|HIGH|MEDIUM|LOW>
  Frequency: <ALWAYS|SOMETIMES|ONCE>          # omit line if skipped
  Parent: <PARENT-ID>                          # omit line if standalone
  Comment posted to parent issue.              # omit line if standalone
  Repro fields filled: <N>/3                   # always render (informational)
```

#### Refinement Path

```
✓ Refinement filed: [<ISSUE-ID>](<linear-url>)
  Priority: LOW (fixed)
  Team: <team-name>
  Parent: <PARENT-ID>                          # omit line if standalone
  Comment posted to parent issue.              # omit line if standalone
```

## Arguments

$ARGUMENTS
