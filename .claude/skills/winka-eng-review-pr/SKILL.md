---
name: winka-eng-review-pr
description: Review a PR and post AI-generated feedback. Requires a valid PR URL.
argument-hint: pr-url
---

# Review PR

**Orchestration:** This skill is a **fan-out/fan-in orchestrator**. The main conversation (not a single delegate) fetches the PR, classifies the tier, and launches a tiered set of review agents **in parallel** (single message, concurrent `Agent` tool calls — same pattern documented in `.claude/rules/agent-system.md` for P1/P3 of `/winka-eng-implement-spec`). The orchestrator then merges the agents' findings into one combined comment and posts it. Reviews are never performed inline by the main conversation.

---

Review the PR and post comprehensive, project-aware feedback.

## Requirements
- **PR URL is required** — must provide a valid GitHub PR URL.
- If no URL is provided, stop and ask the user for it.

## Process

### 1. Validate PR URL
Validate the PR URL format. If invalid or missing, stop and ask.

### 2. Read Project Context
Before launching any agents, read these files to understand conventions (they will also be referenced by name in each agent's brief):
- `CLAUDE.md` — tech stack, code standards, architecture rules
- `.claude/rules/quality-standards.md` — severity levels, review dimensions, PR checklist
- `.claude/rules/git-conventions.md` — branch and commit format
- `.claude/rules/tdd.md` — TDD rules (relevant when Large tier engages `agent-tester`)

### 3. Fetch PR Details
- `gh pr view <pr-url> --json title,body,headRefName,commits,files,labels,additions,deletions,changedFiles`
- `gh pr diff <pr-url>`

Capture `changedFiles`, `additions`, and `deletions` (they drive tier classification in Step 4) and the `files` array (forwarded to each agent's brief as the changed-file list).

### 3.5. Detect Design Relevance

Check whether the PR touches UI code or includes design references. Scan:

1. **UI file paths** — check the `files` array for paths under `src/components/`, `components/`, `pages/`, `views/`, `app/`, `ui/`, `screens/`, `layouts/`, or any `.vue`, `.tsx`, `.jsx` file.
2. **Design references in PR body** — scan `body` for Figma URLs (`figma.com`), HTML mockup paths (`.html`), or the words "mockup", "wireframe", "design", "visual".
3. **Image URLs** — note any image links or attachments in the PR body (screenshots or design specs).

If any signal is present: set `design_relevant = Yes` and collect mockup sources (Figma URLs, HTML file paths, image URLs).
Otherwise: `design_relevant = No`.

### 4. Classify Tier
Use the PR's size to pick the tier. Design relevance (Step 3.5) is independent — `agent-designer` is added to the parallel fan-out at any tier when `design_relevant = Yes`.

| Tier     | Threshold                                          | Agents to launch (in parallel)                                                                                  |
|----------|----------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Trivial  | `changedFiles < 3` **AND** `(additions+deletions) < 50` | `agent-code-quality-reviewer`                                                                                   |
| Standard | Anything between Trivial and Large                  | `agent-code-quality-reviewer` + `agent-security`                                                                |
| Large    | `changedFiles ≥ 20` **OR** `(additions+deletions) ≥ 500` | `agent-code-quality-reviewer` + `agent-security` + `agent-tester` (TDD-compliance lens)                          |

If the user explicitly asks to skip a pass (e.g. "skip security"), honor that and note the skip in the comment.

### 5. Launch Parallel Review Agents
In a **single message**, launch the tier's agent set with concurrent `Agent` tool calls. All agents receive the same input bundle: PR title/body, full diff, list of changed files, project-context file paths from Step 2.

**Primary reviewer — always launched:**

Launch `agent-code-quality-reviewer` (via the Agent tool with `subagent_type: "agent-code-quality-reviewer"`, `model: "sonnet"`). The brief must direct it to:

1. Evaluate the diff across these dimensions:
   - **Correctness** — logic errors, edge cases, error paths, null handling
   - **Code quality** — naming, readability, DRY, single responsibility
   - **Convention compliance** — matches standards in `CLAUDE.md`
   - **Architecture** — respects boundaries defined in `CLAUDE.md`
   - **Testing** — tests present for new code, `should_[expected]_when_[condition]` naming
   - **Performance** — N+1 queries, unbounded loops, missing caching
2. **Verify the PR checklist** from `.claude/rules/quality-standards.md`:
   - All tests pass (or are written for new code)
   - Code follows project conventions
   - Issue number referenced in PR title and body
   - No unrelated changes included
   - Documentation updated if behavior changed
   - No scope creep — only what the issue asked for
   - Acceptance criteria from Linear issue(s) are met
3. Return findings as a Handoff Summary (see `agent-system.md` § Handoff Protocol) plus a `### PR Checklist Verification` section listing each checklist item with pass/fail/notes.

**Security reviewer — Standard and Large tiers:**

Launch `agent-security` (via the Agent tool with `subagent_type: "agent-security"`, `model: "sonnet"`). The brief must direct it to focus exclusively on security: injection risks, input validation, authentication/authorization, secrets exposure, dependency risk, sensitive-data handling. Return findings as a Handoff Summary.

**Test/TDD reviewer — Large tier only:**

Launch `agent-tester` (via the Agent tool with `subagent_type: "agent-tester"`, `model: "sonnet"`). The brief must direct it to audit TDD compliance per `.claude/rules/tdd.md`: tests use public interfaces only, no mocking of internal collaborators, tests describe behavior not implementation, tests would survive a refactor that preserves observable behavior. Return findings as a Handoff Summary.

**Design reviewer — when `design_relevant = Yes` (any tier):**

Launch `agent-designer` (via the Agent tool with `subagent_type: "agent-designer"`, `model: "opus"`). The brief must direct it to:

1. Read any mockup sources detected in Step 3.5 via the appropriate tools (Figma MCP, `Read` for HTML files, image view for attachments).
2. Review the UI-touching diff against those sources:
   - **Mockup match** — does the implementation reproduce the layout, spacing, typography, color, and component usage from the mockup?
   - **Accessibility** — missing `alt` text, absent focus states, poor color contrast, missing ARIA roles
   - **Responsive behavior** — are breakpoints handled, mobile-first patterns followed?
3. If no mockup sources are readable, focus solely on a11y and responsive patterns in the code diff and state that mockup comparison was not possible.
4. Classify findings: `CRITICAL` (user-noticeable deviation, a11y violation) or `SUGGESTION` (cosmetic).
5. Return findings as a Handoff Summary.

If `design_relevant = No`, skip `agent-designer` entirely.

### 6. Merge Findings
The orchestrator combines all returned Handoff Summaries into a single comment:

- **Dedupe by `(file, line)` key.** If two agents flag the same location, merge into one row and credit both reviewers in a `Reviewed by:` note on that row.
- **Preserve severity.** When two agents disagree on severity for the same item, take the higher.
- **Severity-scale mapping for security findings.** `agent-security` emits CRITICAL/HIGH/MEDIUM/LOW. The `### Security Review` section preserves that native scale. When a security finding is also pulled into the merged `### Issues Found` table (via the `(file, line)` dedup path), map it: `CRITICAL → CRITICAL`, `HIGH → MAJOR`, `MEDIUM → MINOR`, `LOW → SUGGESTION`. The same mapping feeds the overall-assessment computation below.
- **Per-section sourcing.** Primary findings go in `### Issues Found`; security findings in `### Security Review`; TDD findings in `### TDD Compliance` (Large tier only); design findings in `### Design Review` (when `design_relevant = Yes` only).
- **Overall assessment.** Compute the `Summary` verdict from the combined severity pool (all agents):
  - Any CRITICAL → `Needs Work`
  - Any MAJOR, no CRITICAL → `Approved with Suggestions`
  - Only MINOR/SUGGESTION or none → `Approved`

### 7. Post the Combined Comment
Use `gh pr comment <pr-url> --body-file <tmp>` (or the heredoc equivalent) to post the merged comment in the format below.

---

## Comment Format

```
## AI-Generated Code Review

### Summary
[Approved | Approved with Suggestions | Needs Work]
Tier: [Trivial | Standard | Large] · Agents: <comma-separated list>

### Issues Found

| Severity | File | Line | Description | Suggested Fix | Reviewed by |
|----------|------|------|-------------|---------------|-------------|
| CRITICAL | ... | ... | ... | ... | ... |
| MAJOR    | ... | ... | ... | ... | ... |
| MINOR    | ... | ... | ... | ... | ... |
| SUGGESTION | ... | ... | ... | ... | ... |

_(If no issues found, state "No issues found.")_

### Security Review
[Findings from agent-security. This section appears on Standard and Large tiers and is omitted on Trivial tier.]

### TDD Compliance
[Findings from agent-tester. This section appears only on Large-tier PRs and is omitted otherwise.]

### Design Review
[Findings from agent-designer. Appears when the PR touches UI files or includes design references (Step 3.5). Omitted otherwise. Covers mockup match, accessibility, and responsive behavior.]

### Strengths
- [Positive observation about the code]

### PR Checklist Verification
[Per-item pass/fail/notes from agent-code-quality-reviewer]

### Questions & Considerations
- [Any open questions or considerations for the author]
```

The comment template does not include an AI-attribution footer.

## Severity Guide
Use the severity levels defined in `.claude/rules/quality-standards.md` § Code Review Severity.

## PR
$ARGUMENTS
