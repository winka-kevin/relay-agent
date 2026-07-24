# Refinement Issue Flow (Shared Execution Steps)

When the user responds **(a) Create Refinement issue + skip** to an out-of-scope finding (per `.claude/rules/scope-discovery-protocol.md`), the calling skill runs the dedup → create → recurrence flow defined below. The flow is identical between `/winka-eng-implement-spec` (Step 5b.2 step 4) and `/winka-eng-implement-request` (Step 4b step 4); only the per-skill values for the placeholders below change.

## Variables

The calling skill resolves these placeholders before each delegation:

| Placeholder | implement-spec | implement-request |
|---|---|---|
| `{FOUND_DURING}` | `Implementation planning analysis (\`/winka-eng-implement-spec\`)` | `Code review feedback analysis (\`/winka-eng-implement-request\`)` |
| `{PARENT_LABEL}` | `Parent feature` | `Parent issue` |
| `{BOUNDARY_HEADING}` | `Spec boundary crossed` | `Scope boundary crossed` |
| `{RECURRENCE_CONTEXT}` | `while processing parent issue` | `while processing code review feedback on parent issue` |
| `{BOUNDARY_NARRATIVE}` | `which part of the spec sets the boundary and why addressing this would expand scope` | `which part of the feedback scope sets the boundary and why addressing this would expand scope` |
| `{HELP_CONTEXT}` | `relevant context from the analysis that would help the team` | `relevant context from the review that would help the team` |

## Step 1 — Dedup Check Before Creation

- Extract 1–3 distinctive keywords from the finding (`what was found` + `spec/scope boundary crossed`). Avoid generic terms. Record keywords for user display.
- Delegate the candidate search to `agent-linear`:

  > Search for issue candidates with the following parameters. Return raw candidates from each keyword search and the deduped union (by issue ID). Apply graceful degradation.
  > - `team`: `<LINEAR_SPEC_ANALYSTS_TEAM_ID value>`
  > - `label`: `Refinement`
  > - `state`: `Triage`
  > - `query`: one search per keyword: `<keyword 1>`, `<keyword 2>`, `<keyword 3>`
  > - `limit`: `10`, `includeArchived`: `false`

- Apply a client-side filter on the returned union: keep only candidates whose `labels` include `LINEAR_PRODUCT` (if set; if unset, note the match is weaker). Cap to 5 most recent.
- **If 0 candidates** → proceed to Step 3 (create new).
- **If 1+ candidates** → proceed to Step 2 (user confirmation).
- **If `agent-linear` reports the search failed** (MCP error): fall back to Step 3 (create new). Add to MCP failure log: `Failed to search for existing refinements. A duplicate may have been created.`

## Step 2 — User Confirmation on Candidate Matches

Present to the user:

> **Possible duplicate refinement(s) found in `Triage`:**
>
> Searched for: `<keyword 1>`, `<keyword 2>`, `<keyword 3>`
>
> | # | Issue | Title | Finding snippet |
> | --- | --- | --- | --- |
> | 1 | [REF-N](url) | `[Refinement] ...` | "..." |
>
> **New finding being filed for `<PARENT-ID>`:**
> <restate the finding>
>
> **Is the new finding a duplicate of one of these?**
> Reply with the issue number (e.g. `1`) to skip creation and append a recurrence comment, or `none` to create a new refinement.

Wait for user input.

- **If user picked an issue number** → proceed to Step 2a (recurrence comment).
- **If user replied `none`** → proceed to Step 3 (create new).

### Step 2a — Recurrence Comment

Delegate to `agent-linear`:

> Post a comment on issue `<REF-ID>` with the following body verbatim:
>
> ```markdown
> **Recurrence detected** — same finding rediscovered {RECURRENCE_CONTEXT} [PARENT-ID](parent-url).
>
> **Found during:** {FOUND_DURING}
> **Search keywords used:** <keyword 1>, <keyword 2>, ...
> **Restated finding (this run):**
> <verbatim restatement of the new finding>
> ```
>
> Apply graceful degradation.

Report to the user: `Skipped creating a Refinement issue — confirmed duplicate of <URL> (<title>). Appended a recurrence comment.` Do **not** proceed to Step 3.

## Step 3 — Create New Refinement Issue

Delegate to `agent-linear`:

> Create issue with the following fields exactly. Apply graceful degradation. Return the created ID and URL.
> - `title`: `[Refinement] <concise description of the finding>`
> - `team`: `<LINEAR_SPEC_ANALYSTS_TEAM_ID value>`
> - `project`: `<parent issue's project ID>` (so the refinement is grouped with the parent)
> - `priority`: `4` (Low — refinements are not urgent)
> - `state`: `Triage`
> - `labels`: `[Refinement]` if `LINEAR_PRODUCT` is unset; `[Refinement, <LINEAR_PRODUCT value from env>]` if set
> - `description` (body, verbatim):
>   ```markdown
>   **{PARENT_LABEL}:** <ISSUE-ID> — <parent title>
>   **Found during:** {FOUND_DURING}
>
>   **Finding:**
>   <detailed description of what was found>
>
>   **{BOUNDARY_HEADING}:**
>   <{BOUNDARY_NARRATIVE}>
>
>   **Context:**
>   <{HELP_CONTEXT}>
>   ```

Report the created issue URL to the user. If `agent-linear` reports creation failed, add to the MCP failure log and continue.
