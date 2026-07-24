---
name: winka-eng-implement-request
description: Apply code review feedback from one or more Linear issue comments or GitHub PR comments. Read the comments, validate applicability, show a plan, wait for approval, implement changes, then optionally post decisions back to each comment source.
argument-hint: linear-comment-url(s) or github-pr-comment-url(s)
---

# Implement Code Review Request

Apply code review feedback from one or more Linear issue comments or GitHub PR comments after validating applicability, showing a plan, and getting approval.

## Check Arguments
If no argument is provided, stop and ask the user for exactly one Linear **comment** URL or GitHub PR comment URL that contains code review feedback. If more than one URL is provided, stop and ask the user to provide exactly one.

Supported URL formats:
- **Linear comment**: `https://linear.app/.../issue/TEAM-123#comment-...` (must be a comment URL, not an issue URL)
- **GitHub PR comment**: `https://github.com/{owner}/{repo}/pull/{number}#issuecomment-{id}`
- **GitHub PR review comment**: `https://github.com/{owner}/{repo}/pull/{number}#discussion_r{id}`

**Important**: If a bare Linear issue URL is provided (without `#comment-`), tell the user:
> That looks like a Linear issue URL. To implement an entire issue, use `/winka-eng-implement-spec` instead. `/winka-eng-implement-request` is for applying feedback from specific comments.

Do not proceed without at least one valid comment URL.

## Workflow Steps

### 0. Preflight Checks

Before any fetching or processing, run these checks in order. Stop at the first failure.

#### 0a. Initialization Gate
- Read `CLAUDE.md`
- If it contains **"INITIALIZATION REQUIRED"**, stop immediately and respond:
  > This project is not initialized. Please run `/winka-eng-initialize` first.
- Do not proceed until initialization is complete.

#### 0b. Branch Existence Check
- Run `git fetch origin` to ensure remote refs are up to date
- Run `git branch -r` and verify that both `origin/develop` and `origin/staging` exist
- If either is missing, stop and tell the user:
  > Required remote branches missing: [list missing]. Please create them before running this skill.
  >
  > ```
  > git checkout -b develop && git push -u origin develop
  > git checkout -b staging && git push -u origin staging
  > ```

#### 0c. Uncommitted Changes Check
- Run `git status --porcelain`
- If there is any output (uncommitted or unstaged changes), stop and tell the user:
  > You have uncommitted changes in your working tree. Please stash or commit them before proceeding:
  >
  > - **Stash**: `git stash`
  > - **Commit**: Run `/winka-eng-commit`
- Do not proceed until the working tree is clean.

#### 0d. Linear MCP Verification (Linear URLs only)
- If any of the provided URLs are Linear comment URLs, delegate to `agent-linear` (via the Agent tool with `subagent_type: "agent-linear"`, `model: "haiku"`): "Verify Linear MCP connectivity. Return `Connected` or `Unavailable`." Linear is **required** because the user supplied Linear comment URL(s).
- If `agent-linear` returns `Unavailable`, stop and tell the user:
  > Linear MCP server is not available. Please ensure the Linear MCP server is configured in your Claude Code settings before using this skill.
- If all URLs are GitHub PR comments (no Linear URLs), skip this check entirely.

### 0.5. Initialize Progress Tracking

After all preflight checks (Step 0a–0d) pass and before any classification or fetching, use the `TodoWrite` tool to create the workflow's task list. This gives the user real-time visibility into progress across all passes (P0–P3).

Initialize the todo list with all items in `pending` status. The table below maps each todo to the step group it covers — the orchestrator uses this mapping to keep the todo list in sync as the workflow progresses.

| # | Step(s) | Content | Active Form |
|---|---------|---------|-------------|
| 1 | 1 | Classify and fetch comment(s) with context | Classifying and fetching comment(s) |
| 2 | 2 | Verify parent issue status (Linear only) | Verifying parent issue status |
| 3 | 3 | Validate request applicability | Validating request applicability |
| 4 | 4–4a | Pass 0: Analyze feedback (analyst + debate) | Analyzing feedback (P0) |
| 5 | 4b | Pass 0: Resolve questions and out-of-scope items | Resolving questions and out-of-scope items (P0) |
| 6 | 5 | Check compatibility across requests | Checking compatibility across requests |
| 7 | 6–6a | Pass 1: Generate architecture plan (architect + debate + tester Test Plan review [+ security review if P0 flag is Yes]) | Generating architecture plan (P1) |
| 8 | 7–7a | Get user approval on plan | Getting plan approval |
| 9 | 8 | Confirm correct branch | Confirming correct branch |
| 10 | 9a | Pass 2: Implement approved plan (TDD) | Implementing plan (P2) |
| 11 | 9b | Pass 3: Code quality review + TDD compliance audit (up to 2 fix loops) | Reviewing implementation (P3) |
| 12 | 10 | Present decision comments for posting | Presenting decision comments |

**Update rules:**

- Mark the corresponding todo as `in_progress` at the **start** of each step group below.
- Mark it as `completed` **immediately** after the step group finishes — do not batch completions.
- Keep **exactly one** todo `in_progress` at any time.
- If a step encounters a blocker that halts the workflow (e.g., CRITICAL review findings persisting after 2 fix iterations, MCP failure that can't be worked around), keep the current todo `in_progress` and add a new todo describing the blocker.

**Special cases:**

- **All requests filtered out at Step 3** (every request is `[ALREADY-DONE]` or `[NOT-APPLICABLE]`): mark todo 3 `completed`, remove todos 4–11 from the list, and proceed directly to todo 12 (decision comments for the filtered outcomes).
- **User aborts at Step 7a (plan rejected):** mark todo 8 `completed` (noting "user aborted") and remove todos 9–12 from the list.
- **Resumed run (Step 1.5):** on a checkpoint resume, todos 1–9 are pre-marked `completed` ("done in prior session") and the active todo starts at 10 (Step 9a).
- **Preflight failure (Step 0a–0d):** the todo list is never initialized — the skill exits before reaching this step.

### 1. Classify, Validate, and Fetch Comment
- Parse `$ARGUMENTS` to extract the URL (single argument, no splitting)
- **Classify each URL** by its source:
  - URLs containing `linear.app` with `#comment-` → **Linear comment source**
  - URLs containing `linear.app` **without** `#comment-` → **rejected** — tell the user to use `/winka-eng-implement-spec` for full issues
  - URLs containing `github.com` and `/pull/` with `#issuecomment-` or `#discussion_r` → **GitHub PR comment source**
  - Anything else → invalid; tell the user and stop
- **For Linear comment URLs**: Parse the issue ID and comment ID from the URL. Then delegate to `agent-linear` in one compound invocation:
  > "Fetch the following:
  > - the specific comment `<comment-id>` on issue `<issue-id>` (via `list_comments` filtered to that comment ID)
  > - the parent issue `<issue-id>` with metadata (status, branchName, project, labels)
  > - if the parent issue has a project, fetch the project with `includeResources: true`
  > - all attachments on the parent issue (via `get_attachment`)
  > - all linked documents from the project resources (via `get_document`)
  > - all embedded images from both the parent issue description and the fetched comment body (via `extract_images`)
  >
  > Apply graceful degradation — on per-call failure, append to a failure list and continue. Return all retrieved content + the failure list."
- **Follow non-Linear links** referenced from returned resources (orchestrator's responsibility — Linear comments only, skip for GitHub PR comments, and skip if no resources are found):
  - **Link resources** of type "Link" pointing to external content:
    - For GitHub URLs, prefer the `gh` CLI: parse the owner, repo, branch, and file path from the URL (e.g., `/blob/staging/path/to/file.md` → `gh api repos/{owner}/{repo}/contents/{path}?ref={branch}`), then base64-decode the `content` field
    - For non-GitHub URLs, use `WebFetch`
    - If a link is inaccessible (404, auth required), note it in the plan as unreadable and move on
  - **Follow internal references**: If any fetched resource (spec document, README, etc.) contains relative links to supporting files (e.g., mockups, wireframes, HTML prototypes, design docs):
    - Resolve paths relative to the resource's location and fetch them
    - For GitHub-hosted resources, list the referenced directory via `gh api repos/{owner}/{repo}/contents/{dir}?ref={branch}` and fetch each relevant file
    - Read **all** mockup/wireframe files — both text (`.md`) and interactive (`.html`) — as they define the visual design the implementation must match
  - If the total volume of retrieved resources is large, prioritize content most relevant to the specific comment being implemented and summarize the rest
  - Collect all retrieved resource content for use in the implementation plan
- **For GitHub PR comment URLs**: Parse the owner, repo, PR number, and comment ID from the URL, then:
  - For issue comments (`#issuecomment-{id}`): run `gh api repos/{owner}/{repo}/issues/comments/{id}` to fetch the comment body and author
  - For review comments (`#discussion_r{id}`): run `gh api repos/{owner}/{repo}/pulls/comments/{id}` to fetch the comment body, author, and the file/line context it references
  - Fetch PR metadata once per unique PR: `gh pr view {pr_url} --json number,title,headRefName,baseRefName`
- Validate that each fetched comment contains a code review request or change suggestion
- **MCP Graceful Degradation**: `agent-linear` returns a failure list per the rule above; the orchestrator decides what to do with it. If the list is non-empty after this step:
  - Note which specific action was skipped (e.g., "Failed to fetch project resources", "Failed to fetch attachment X")
  - Continue processing with the data already collected
  - At the end of this step, if any calls failed, display:
    > **Linear MCP encountered errors during fetching. The following actions were skipped:**
    > - [list of skipped actions]
    >
    > You may need to review these manually in Linear. Proceeding with available data.

### 1.5. Resume Check

After classifying and fetching the comment(s) (Step 1) and before checking issue status (Step 2), check for a session checkpoint left by a prior run (see Step 8.5).

Derive the **checkpoint identifier**: the parent Linear issue ID (for Linear comment sources), or `pr-<number>` (for GitHub-only requests). When several comments resolve to one branch, use the parent whose branch the work targets.

- If `.claude/checkpoints/<id>.md` **exists** AND the target branch (recorded in the checkpoint) exists, offer the user a choice:

  > **Checkpoint found for <id>** (`.claude/checkpoints/<id>.md`) from a prior session that completed planning (P0+P1). Choose:
  > 1. **Resume at implementation (P2)** — skip re-validation, re-analysis, and re-planning; load the approved plan from the checkpoint and start the implementation pass.
  > 2. **Start over from P0** — re-run validity, analysis, and planning from scratch (the stale checkpoint is overwritten when the new plan is approved).

- **If no checkpoint exists** (or the branch is missing), proceed normally to Step 2 — do not prompt.

**On Resume (option 1):**
1. Ensure the target branch (recorded in the checkpoint) is checked out.
2. Update the progress todos (initialized in Step 0.5): mark todos 1–9 **completed** with the note "done in prior session"; set todo 10 (Step 9a) **in_progress**.
3. Load the checkpoint file: treat its `## Approved Plan` as the approved implementation plan, the recorded Lane / Test maturity / Security Relevance / Design Relevance flags as the P0 classifications, `## Resolved Analysis` as the resolved feedback, `## Decision Comment Context` as the per-request sources and validity outcomes needed for Step 10, and (if present) the `## Design Blueprint` + `## Mockup Sources` sections as the Mode A blueprint for the implementer.
4. Do a **minimal** Linear fetch only (Linear sources): delegate to `agent-linear` to fetch the parent issue's current status (skip the full Step 1 resource fetch; the checkpoint already carries the planning context). For GitHub-only requests, no fetch is needed.
5. Jump directly to **Step 9a** and run 9a → 9b → 10 (→ 11 → 12). Skip Steps 2–8 entirely.

**On Start over (option 2):** proceed to Step 2 and run the full workflow. The stale checkpoint is overwritten at Step 8.5.

### 2. Check Issue Status (Linear comments only)
- **Skip this step entirely for GitHub PR comment URLs** — GitHub PR comments have no status workflow
- For the **Linear comment**, check the parent issue's current status
- **Store the original status** for reference
- If the parent issue's status is **not** "In Progress" **and not** "In Review", stop immediately and tell the user:
  > Issue [ISSUE-ID] is currently in "[current status]". This skill requires the issue to be "In Progress" or "In Review" (meaning it's already being worked on or under review). Please update the status before running this skill.
- Do NOT change the issue status — it should already be in a working state

### 3. Validate Request Applicability

Before spending agent cycles on analysis, verify each fetched request is still valid against the current codebase state. The orchestrator performs these checks directly (no agent launch needed — these are straightforward file reads and comparisons).

**For each request, perform two checks:**

1. **Already-implemented check**: Read the files, functions, or lines referenced in the comment. Compare what the comment asks for against what the code currently does. If the requested change is already present in the codebase (e.g., the reviewer asked to add error handling and error handling is already there), mark the request as `[ALREADY-DONE]`.

2. **Applicability check**: Verify the code the comment references still exists in the codebase:
   - If the file has been deleted, the function has been renamed or removed, or the code has been refactored such that the comment's context no longer applies, mark the request as `[NOT-APPLICABLE]`.
   - For GitHub review comments that include a `diff_hunk` in the API response (fetched in Step 1), compare the diff hunk against the current file content to detect drift.
   - For Linear comments referencing specific code locations, read those locations and verify they match the comment's context.

**Display results:**

```markdown
### Request Validity Check

| # | Source | Request Summary | Status | Reason |
|---|--------|----------------|--------|--------|
| 1 | Linear APP-42 #comment-xxx | Add input validation to handleSubmit | VALID | Function exists, validation not present |
| 2 | GitHub #123 issuecomment-456 | Fix null check in processOrder | ALREADY-DONE | Null check already present at line 45 |
| 3 | GitHub #123 discussion_r789 | Rename getUserById to findUser | NOT-APPLICABLE | Function was removed in recent refactor |
```

**Flow control:**

- **ALL requests are `[ALREADY-DONE]` or `[NOT-APPLICABLE]`**: Skip directly to Step 10 (Decision Comment Prompt). No analysis, planning, or implementation needed. Carry validity results forward for comment drafting.
- **SOME requests are invalid**: Display which requests are being skipped and proceed with only the `VALID` requests through Steps 4–9. Carry all validity results (including skipped ones) forward for Step 10.
- **ALL requests are `VALID`**: Proceed normally through Steps 4–9.

### 4. Analyze the Feedback

Launch `agent-analyst` (via the Agent tool with `subagent_type: "agent-analyst"`, `model: "opus"`) with:

> Analyze the code review feedback provided in these comment(s) for issue `$ISSUE_ID`:
>
> **Comment(s):**
> <paste full content of all VALID comments being addressed — exclude any marked [ALREADY-DONE] or [NOT-APPLICABLE] in Step 3>
>
> **Parent issue context:** <paste issue title, description, acceptance criteria>
> **Project context:** <paste project summary if available>
> **Codebase context:** <paste relevant code snippets or current file structure if applicable>
>
> Produce a structured analysis including:
>
> **Feedback summary:** What specific changes are being requested? Which files/functions/lines are affected?
>
> **Acceptance criteria:** What constitutes "done" for each change request?
>
> **Implementation risks:** What edge cases or side effects should be considered?
>
> **Open questions:** For any ambiguity or missing detail, classify it:
>
> - **`[SELF-RESOLVABLE]`** — Answerable by reading codebase patterns. Include your assessment.
> - **`[PRODUCT DECISION]`** — Requires human judgment about intended behavior.
> - **`[MISSING CONTEXT]`** — The feedback is unclear or incomplete.
> - **`[OUT-OF-SCOPE]`** — The feedback asks for something beyond the original issue scope. An item is `[OUT-OF-SCOPE]` if: it is not explicitly mentioned in the specification, addressing it would expand scope, it crosses a clear spec boundary, or it represents an unrelated bug/enhancement. For each `[OUT-OF-SCOPE]` item, include: (1) what was found, (2) which spec/issue boundary it crosses, (3) why addressing it would expand scope — per the format in `.claude/rules/scope-discovery-protocol.md`.
>
> Be precise — reference specific line numbers, file paths, and quote the feedback text.
>
> **Lane classification:** Classify this ticket on the unified scale **Trivial / Standard / Deep / Comprehensive / Maximum**. Emit it in a `### Lane` section as the **first section** of your output (before Feedback summary):
>
> - **Trivial** (floor) — ALL of: mechanical change with **no new behavior** (rename, config, string/copy, dependency bump, doc-only); **≤2 files**; **no cross-cutting standards-card hit**; Security Relevance = No; Design Relevance = No. If any condition fails, it is **not** Trivial.
> - **Standard / Deep / Comprehensive / Maximum** — reuse the depth criteria in the canonical lane scale (`.claude/rules/lanes.md`). Do not re-author them here; cite that table.
>
> **Forcing rule:** if **Security Relevance = Yes OR Design Relevance = Yes**, the floor is **Deep** (the ticket cannot take a skip lane).
>
> This single lane governs both the architect's prep ladder (Step 6) and the debate cap (Step 4a / 6a). Debate cap (OD-5 gradient): debate skipped on Trivial/Standard, Deep = 1 round, Comprehensive/Maximum = 2 rounds.
>
> Also classify **Security Relevance**. Include a `### Security Relevance` section immediately after Lane. Mark as **Yes** if ANY of the following apply, **No** otherwise: touches authentication/authorization/sessions/tokens; processes external input (user, public API, file upload, webhook); persists or mutates data (including schema changes or migrations); handles PII or sensitive data; adds or modifies external integrations; touches secrets, encryption, CORS, or security headers; involves payments or financial transactions. Err toward **Yes** when uncertain.
>
> This classification governs whether `agent-security` runs as a parallel reviewer in P1 (Yes = runs alongside `agent-challenger` and `agent-tester`; No = skipped). See the agent's Output Format for the full signal table.
>
> Also classify **Design Relevance**. Include a `### Design Relevance` section immediately after Security Relevance. Mark as **Yes** if ANY of the following apply, **No** otherwise: feedback comments reference image attachments (mockups/screenshots); feedback links to Figma, HTML mockups, or external design references; feedback mentions UI/visual elements (layout, screen, page, component, view, modal, form, button); feedback targets UI directories (`src/components/`, `pages/`, `views/`, `app/`, etc.); feedback uses the words "mockup", "wireframe", "design", or "visual". Err toward **Yes** when uncertain.
>
> If **Yes**, also enumerate the mockup sources you detected (Figma URLs, HTML file paths, image attachment IDs, etc.) so the orchestrator can pass them to `agent-designer` in P1.
>
> This classification governs whether `agent-designer` runs as a parallel reviewer in P1 (Mode A — Design Blueprint) and again in P3 (Mode B — Design Verification). See the agent's Output Format for the full signal table.

Wait for the analysis to complete.

#### 4a. Analysis Debate Round

**Lane guard:** Deep+ only. Trivial and Standard skip the debate entirely (OD-5) — proceed directly to 4b.

Launch `agent-challenger` (via the Agent tool with `subagent_type: "agent-challenger"`, `model: "opus"`) with:

> Review the following analysis of code review feedback for issue `$ISSUE_ID`:
>
> **Original feedback:** <paste the raw comment(s)>
> **Analyst's analysis:** <paste full analyst output>
>
> Focus on:
> - **Misinterpretation**: Did the analyst misunderstand what the reviewer is asking for?
> - **Missed implications**: Unintended consequences or side effects?
> - **Scope clarity**: Are the requests expanding the original issue scope?
>
> Classify concerns as `[CRITICAL]` (must fix) or `[SUGGESTION]` (nice to have).

Wait for the challenger to complete.

**If the challenger raised only `[SUGGESTION]` items or no items**, skip Round 2 — the analysis is solid (regardless of lane).

**Determine debate cap from the analyst's lane (OD-5 gradient):** debates are **skipped entirely** on `Trivial` and `Standard`. On the full lane:

- **Comprehensive / Maximum lanes**: If the challenger raised `[CRITICAL]` items, have the analyst revise (Round 2). Max 2 rounds. If critical disagreements persist after Round 2, present both perspectives to the user.
- **Deep lane — 1 round max (no Round 2)**: If the challenger raised `[CRITICAL]` items, escalate immediately — present both views to the user with options: (1) accept analyst's interpretation, (2) accept challenger's critique, (3) reclassify upward to the full lane (Deep+) to allow Round 2. Wait for the user's decision. If the user chooses option 3, run Round 2 as for the Comprehensive/Maximum lanes. Treat the ticket as on the full lane (Deep+) for all subsequent debate passes (P1 included).

#### 4b. Cross-Agent Question Resolution

1. **Resolve `[SELF-RESOLVABLE]` questions** via agent-architect (inspect codebase, project conventions, existing patterns). Unresolvable ones get reclassified.

2. **Escalate `[PRODUCT DECISION]` and `[MISSING CONTEXT]` to user** in a questions table. Wait for answers.

3. **Handle `[OUT-OF-SCOPE]` findings** using the structured format from `.claude/rules/scope-discovery-protocol.md`:

   ```markdown
   **Out-of-Scope Findings for ISSUE-ID:**

   The following items are **not covered by the specification**. They would expand scope if included in your implementation. No agent will make a decision on these — your explicit direction is required.

   | #   | Finding                            | Spec Boundary                          | Why Out-of-Scope                                             |
   | --- | ---------------------------------- | -------------------------------------- | ------------------------------------------------------------ |
   | 1   | <what was found>                   | <which part of spec sets the boundary> | <explanation of why addressing this would expand scope>      |

   **For each finding, choose one of:**

   | Option  | Action                               | What happens                                                                                                                         |
   | ------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
   | **(a)** | **Create `Refinement` issue + skip** | A new Linear `Refinement` issue is created, linked to the parent. Item excluded from implementation.                                  |
   | **(b)** | **Include in scope**                 | You explicitly confirm this should be addressed. Item added to requirements and passed back to implementation.                       |
   | **(c)** | **Skip without issue**               | Excluded from implementation. No Linear issue created.                                                                                |

   Respond with your choice per item (e.g., `1a, 2b, 3c`) or use `all-a` / `all-c` to batch.
   ```

   **Mandatory Delegation Guard**: If the user responds with any variation that delegates the decision back to the agent ("just decide", "AI decide", "you decide", "you choose", "whatever you think", "up to you", "dealer's choice", or similar):

   > I cannot make decisions on out-of-scope items — these findings fall outside the specification, so only a human can decide whether to track them, include them, or skip them.
   >
   > If you'd like a quick resolution, you can batch them:
   >
   > - **`all-a`** — Create `Refinement` Linear issues for all of them so your team can address them later
   > - **`all-c`** — Skip all of them without creating issues
   >
   > Which would you prefer?

   Then wait for an explicit choice.

4. **Process user decisions:**

   For each item the user chose **(a) Create `Refinement` issue + skip**: run the shared dedup → create → recurrence flow from `.claude/references/refinement-flow.md`, binding the `implement-request` column of the variables table.

   For each item the user chose **(b) Include in this implementation**: Merge the item back into the resolved feedback as a user-confirmed addition. When the plan is shown, include these items.

   For each item the user chose **(c) Skip without issue**: Exclude from implementation. Record in your context that the item was skipped.

### 4c. Lane Router

Using the analyst's post-debate `### Lane` (and the forcing rule: Security=Yes or Design=Yes ⇒ floor Deep), select the lane, announce it to the user, and present the lane table:

| Pass / step | Trivial | Standard | Deep / Comprehensive / Maximum |
|---|:--:|:--:|:--:|
| P0 analyst classify (Step 4) | ✅ | ✅ | ✅ |
| P0 challenger debate (4a) | ❌ | ❌ | ✅ |
| P1 architect plan (6) | lightweight summary only | ✅ | ✅ |
| P1 reviewer debate (6a: challenger+tester [+security][+designer]) | ❌ | ❌ | ✅ |
| Plan-approval gate (human, 7) | ✅ | ✅ | ✅ |
| P2 implement (TDD RED→GREEN, 9a) | n/a (no new behavior) | ✅ | ✅ |
| P3 code-quality reviewer (9b) | ✅ | ✅ | ✅ |
| P3 tester (TDD audit) | folded into reviewer | ✅ | ✅ |
| P3 security diff review | — | — | ✅ if Security=Yes |
| P3 designer Mode B | — | — | ✅ if Design=Yes |

Announce: "Lane: **<lane>**. Running: <list>." Then, in the progress todos (Step 0.5), mark todos for skipped steps `completed` with the note "skipped (<lane> lane)" — **Trivial:** skip the architect-plan + debate todos and the tester portion of review; **Standard:** skip the P0/P1 debate todos; **Deep+:** keep all todos. Then proceed to Step 5.

### 5. Assess Compatibility
- Review each valid comment (from both sources) to ensure it's:
  - A legitimate code change request (not spam or off-topic)
  - Compatible with the project's architecture and conventions
- When multiple requests are provided (from any mix of sources), check for conflicts or contradictions between them. If found, explain to the user and stop
- If any request is NOT compatible, explain to the user why and stop

### 6. Architecture Planning Pass

**Lane guard:** Standard and Deep+. **Trivial** skips the full architect plan — produce only a one-paragraph lightweight summary of the mechanical change.

Before implementation, produce an architecture plan addressing the review request. Launch `agent-architect` (via the Agent tool with `subagent_type: "agent-architect"`, `model: "opus"`) with:

- The review feedback from all collected comments (only VALID requests from Step 3 — exclude any marked [ALREADY-DONE] or [NOT-APPLICABLE])
- The validity check results from Step 3 (so the architect knows which requests were filtered out)
- The existing project conventions from `CLAUDE.md` and `.claude/rules/`
- All resources (attachments, documents, images) from Step 1
- Expected branch name(s)
- Instructions to:
  - **Confirm the analyst's lane** (Trivial/Standard/Deep/Comprehensive/Maximum per the canonical lane scale in `.claude/rules/lanes.md`) and run the matching prep ladder — do **not** independently re-classify
  - For Deep+ lanes: conduct the required preparatory analysis (Explore agent, dependency mapping, architecture review, etc.)
  - Synthesize all feedback requests into a coherent architecture plan
  - Generate a structured implementation plan including:
    - Confirmed lane (under `### Depth`) with justification
    - High-level approach and key architectural decisions
    - All files to be created or modified (with purpose)
    - How the implementation maps to all requested changes
    - Any identified blockers, architectural constraints, or risks

The architect should produce the plan using the template format defined in Step 7 below.

Wait for the architect to complete and return the plan.

### 6a. Plan Debate Round

**Lane guard:** Deep+ only. Trivial and Standard skip the P1 debate entirely (OD-5) — proceed directly to Step 7.

Before showing the plan to the user, have the parallel reviewers validate the architect's approach **in parallel** (single message, concurrent `Agent` tool calls). At minimum this is two reviewers (`agent-challenger` + `agent-tester`). Conditionally add:
- `agent-security` — if the analyst's P0 Security Relevance flag is **Yes**.
- `agent-designer` (Mode A — Design Blueprint) — if the analyst's P0 Design Relevance flag is **Yes**.

All applicable reviewers are launched in the same message as concurrent `Agent` tool calls.

**Round 1 — Challenger critiques the plan, tester reviews the Test Plan, (if flagged) security reviews architectural threat surface, (if flagged) designer produces a Design Blueprint — all parallel:**

Launch `agent-challenger` (via the Agent tool with `subagent_type: "agent-challenger"`, `model: "opus"`) with:

> Review the following implementation plan for addressing code review feedback:
>
> **Original feedback from comments:** <paste all collected review comments with their sources>
> **Architect's plan:** <paste full architect's plan>
>
> Focus on:
>
> - **Over-engineering**: Is the plan more complex than necessary? Are there simpler approaches?
> - **Incomplete feedback coverage**: Does the plan address all requested changes from the comments?
> - **Scope drift**: Does the plan include work not explicitly requested in the feedback?
> - **Architectural risks**: Are there hidden dependencies, integration risks, or coupling concerns?
>
> **Test Plan deep review is delegated to `agent-tester`** (running in parallel). You may flag Test Plan concerns only if they intersect with architecture (e.g., a row reveals a coupling problem); coverage, mocking strategy, and behavior framing are the tester's domain.
>
> For each concern, classify it:
>
> - **`[CRITICAL]`** — The plan would fail to address feedback or would cause issues. Must be revised.
> - **`[SUGGESTION]`** — Would improve the plan but the current version is workable.
>
> If the plan is sound, say so.

**In the same message**, launch `agent-tester` (via the Agent tool with `subagent_type: "agent-tester"`, `model: "sonnet"`) with:

> Review the **Test Plan** section of the following implementation plan addressing code review feedback. Your job is narrow: validate that the Test Plan describes the right behaviors at the right level for TDD execution. Do NOT critique the broader architecture (the challenger covers that).
>
> **Original feedback from comments:** <paste all collected review comments with their sources>
> **Architect's plan (full):** <paste full architect's plan>
>
> Apply the rules in `.claude/rules/tdd.md` and `.claude/rules/quality-standards.md`. Focus on:
>
> - **Behavior framing**: Does each Test Plan row describe an observable behavior through the public interface (WHAT), not an implementation step (HOW)?
> - **Coverage gaps**: Does the Test Plan cover every requested change from the feedback comments? Are any requested changes left untested?
> - **Edge case coverage**: Are realistic error states, boundary conditions, and concurrency cases represented where applicable?
> - **Mocking strategy**: Does the plan implicitly or explicitly suggest mocking internal collaborators? Are mocks scoped to system boundaries only?
> - **Test ordering**: Are rows ordered by priority (critical paths first, edge cases later)? Will this ordering support meaningful vertical slices?
> - **Speculative tests**: Are any rows testing imagined or hypothetical behavior not grounded in the feedback?
>
> For each concern, classify it:
>
> - **`[CRITICAL]`** — The Test Plan would lead to weak coverage, implementation-detail tests, or untestable behaviors. Must be revised.
> - **`[SUGGESTION]`** — Would improve the Test Plan but the current version is workable.
>
> If the Test Plan is sound, say so. Return your findings as a focused review (not a full plan rewrite — the architect owns the plan).

**If the analyst's P0 Security Relevance flag is `Yes`**, in the same parallel message also launch `agent-security` using the **P1 — Architectural Security Review** prompt from `.claude/references/plan-debate-prompts.md`. Bind:
- `{SUBJECT_LABEL}` → `the code review feedback`
- `{ORIGINAL_INPUT_LABEL}` → `Original feedback from comments`
- `{ORIGINAL_INPUT}` → all collected review comments with their sources
- `{REQUIREMENTS_BLOCK}` → omit
- `{ARCHITECTS_PLAN}` → full architect's plan from Step 6

**If the security flag is `No`**, skip launching `agent-security`. The analyst determined this work does not touch the security surface.

**If the analyst's P0 Design Relevance flag is `Yes`**, in the same parallel message also launch `agent-designer` in **Mode A — Design Blueprint** using the **P1 — Design Blueprint (Mode A)** prompt from `.claude/references/plan-debate-prompts.md`. Bind the same variables as the security prompt above, plus `{MOCKUP_SOURCES}` → the analyst's P0 Design Relevance mockup-source list (Figma URLs, HTML paths, image attachment IDs).

**If the design flag is `No`**, skip launching `agent-designer`. The analyst determined this work has no mockup or visual surface to translate.

Wait for **all launched reviewers** (challenger + tester, plus `agent-security` if the security flag was Yes, plus `agent-designer` if the design flag was Yes) to complete. Merge their findings into a single CRITICAL/SUGGESTION pool — items from any agent count equally. If `agent-designer` returned a `Design Blueprint — SKIPPED` report, apply the Designer-Skipped Handling rule from `.claude/references/plan-debate-prompts.md` (do not merge; surface three options to the user) before proceeding.

**If none of the launched reviewers raised `[CRITICAL]` items** (only `[SUGGESTION]` or none), skip Round 2 — the plan is solid (regardless of lane).

**Determine debate cap from the analyst's lane (OD-5 gradient, carried forward from Step 4):** debates are **skipped entirely** on `Trivial` and `Standard`. On the full lane, `Deep` = 1 round (no Round 2; if CRITICAL persists, escalate both views to the user), `Comprehensive`/`Maximum` = 2 rounds.

**Comprehensive / Maximum lanes — If the combined pool contains `[CRITICAL]` items — Round 2 — Architect responds to all reviewers:**

Launch `agent-architect` (via the Agent tool with `subagent_type: "agent-architect"`, `model: "opus"`) with:

> The challenger, tester, and (if run) security reviewer and designer reviewed your implementation plan and raised the following concerns:
>
> **Challenger's review (architecture):** <paste challenger output>
> **Tester's review (Test Plan):** <paste tester output>
> **Security's review (architectural security):** <paste security output, or "Not run — P0 Security Relevance was No">
> **Designer's Design Blueprint + concerns (mockup-to-stack):** <paste designer output, or "Not run — P0 Design Relevance was No">
>
> **Your original plan:** <paste architect's original output>
> **Original feedback from comments:** <paste all review comments>
>
> For each item from any reviewer:
>
> - **`[CRITICAL]`** items: Re-examine your approach (architecture, Test Plan rows, security posture, and/or how the Design Blueprint integrates with the plan). If the reviewer is right, revise the plan accordingly. If you stand by your approach, explain why with specific references to the feedback and architecture.
> - **`[SUGGESTION]`** items: Incorporate if they improve the plan, or explain why you chose not to.
>
> Produce the **updated plan** (using the same template format) with all corrections applied. At the end, include a **Debate Resolution** section listing concerns from all reviewers and how each was resolved:
>
> | #   | Source     | Concern                                       | Resolution                                          |
> | --- | ---------- | --------------------------------------------- | --------------------------------------------------- |
> | 1   | Challenger | "Plan doesn't address feedback point X"       | Accepted — added handling for X to Approach        |
> | 2   | Tester     | "Test Plan row 1 tests internal call counts"  | Accepted — reworded behavior in terms of public API |
> | 3   | Security   | "Webhook handler skips signature verification"| Accepted — added HMAC verification to Approach     |

Wait for the architect to complete. The updated plan (post-debate) becomes the authoritative version.

**Comprehensive / Maximum lanes: Max 2 rounds.** If critical disagreements persist after Round 2, present all perspectives (architect, challenger, tester, security when run, designer when run) to the user and let them decide.

**Deep lane — 1 round max (no Round 2):**

If the combined pool contains `[CRITICAL]` items, escalate immediately:

> **Debate escalation (Deep lane):** The challenger, tester, and/or security reviewer and/or designer raised CRITICAL concerns about the plan. Because this ticket is on the Deep lane (1 debate round max), the architect does not get a response round. All perspectives are presented for your decision.
>
> **Architect's plan:** <paste architect's plan>
> **Challenger's CRITICAL concerns (architecture):** <paste only CRITICAL items from challenger, or "None">
> **Tester's CRITICAL concerns (Test Plan):** <paste only CRITICAL items from tester, or "None">
> **Security's CRITICAL concerns (architectural security):** <paste only CRITICAL items from security, or "Not run / None">
> **Designer's CRITICAL concerns (Design Blueprint):** <paste only CRITICAL items from designer, or "Not run / None">
>
> Options:
> 1. Accept the architect's plan (proceed as-is)
> 2. Accept the critique (architect must revise)
> 3. Reclassify upward to the full lane (Deep+) (run Round 2 — architect responds to combined critique)

Wait for the user's decision. If the user chooses option 3, run Round 2 as for the Comprehensive/Maximum lanes above. Treat the ticket as on the full lane (Deep+) for all subsequent debate passes.

### 7. Show Plan

Display the finalized implementation plan (from Step 6 after debate resolution).

**Show the confirmed lane** in the plan under a `### Depth` heading so the user can see (and challenge) the classification.

**Lane (Depth) assessment criteria** — classify using the canonical five-rung scale, the **Depth / criteria / preparatory-actions** table, and the **forcing rule** defined in `.claude/rules/lanes.md` (the single source of truth shared by both implement skills). Use the **HIGHEST** matching lane.

Display the finalized implementation plan using the following structured format:

```markdown
## Implementation Plan

### Review Requests
| # | Source | Identifier | Requested Change |
|---|--------|------------|-----------------|
| 1 | Linear | APP-42 #comment-xxx | Brief description of requested change |
| 2 | GitHub PR | #123 issuecomment-456 | Brief description of requested change |
<!-- One row per VALID comment URL (exclude [ALREADY-DONE] and [NOT-APPLICABLE] requests) -->

### Depth
**[Trivial | Standard | Deep | Comprehensive | Maximum]** — [one-line justification for the lane classification (confirms the analyst's lane)]

### Branch
`<expected branch>` (from Linear issue `branchName` or GitHub PR `headRefName`)

### Project Context
<!-- If a parent Linear project was fetched, summarize relevant goals, constraints, and how these changes fit. Omit this section if no project context. -->

### Resources
<!-- If any resources were retrieved in Step 1 (attachments, documents, images), summarize them here with key takeaways relevant to the requested changes. For documents, note the title and the parts relevant to implementation. For attachments, describe their content. For images, describe what they depict and any design/behavior requirements they imply. Omit this section entirely if no resources were found. -->

### Approach
<!-- Scope summary: what will be changed, the high-level approach, and any key decisions. Synthesize all requests into a coherent plan. -->

### Test Plan
| # | Behavior to test | Why critical |
|---|-----------------|--------------|
| 1 | <behavior desc through public interface> | <priority reason> |

<!-- Each row is ONE RED→GREEN cycle during implementation. Ordered by priority. Behaviors describe WHAT not HOW. See .claude/rules/tdd.md for rules. -->

### Files to Modify
- `path/to/file.ext` — what changes
- `path/to/another-file.ext` — what changes
<!-- List every file that will be modified -->

### Requested Changes Coverage
- [ ] Change 1 (from source #1)
- [ ] Change 2 (from source #2)
<!-- Map every distinct change request from the comments -->

### Impact & Risks
<!-- Notable impacts, edge cases, or risks. Omit if none. -->

### Scope Discoveries
<!-- If planning reveals that the feedback requests require missing requirements, permission changes, or other blockers, document them here. Include scope discovery prompts for developer approval. See .claude/rules/scope-discovery-protocol.md for templates. Omit if no blockers identified. -->
```

#### 7a. Plan Iteration
- **If blockers were identified during planning** (missing requirements or dependencies needed to apply feedback):
  - Create a `### Scope Discoveries` section in the plan listing each blocker
  - Use the compact prompt from `.claude/rules/scope-discovery-protocol.md`
  - Ask the developer to approve creating tickets for each blocker
  - Document all blocker decisions in the plan

- Present the plan and ask: **"Approve this plan, request changes, or abort?"**
- **If the user requests changes**: Update the plan sections in place to reflect the requested changes. Record the iteration (number, what was requested, what changed). Re-display the full updated plan and ask again for approval.
- **If the user approves**: Finalize the plan. If any iterations occurred, append the following section to the plan:

  ```markdown
  ### Iteration History
  | # | Requested Change | Summary of Update |
  |---|-----------------|-------------------|
  | 1 | "Use a factory pattern instead" | Updated Approach to use factory pattern, added `factory.py` to Files to Modify |
  ```

  If zero iterations occurred, do NOT include an Iteration History section — post the plan as-is.
- **If the user wants to abort**: Stop and tell the user no changes were made. Note that no status changes were made — the issue remains in its current state ("In Progress" or "In Review").

### 8. Confirm Branch
Once user approves the plan:
- **For Linear comments**: Retrieve the `branchName` property from the parent issues fetched in step 1
- **For GitHub PR URLs**: Use the `headRefName` from the PR metadata fetched in step 1
- Collect all expected branch names from both sources
- Check if the current git branch matches ANY of these expected branch names
- If it matches any, proceed automatically
- If it matches none, show the user all expected branch names and ask them to confirm or provide the correct branch

### 8.5. Session Checkpoint

**Lane guard:** Deep / Comprehensive / Maximum only. **Trivial** and **Standard** skip this step entirely and proceed directly to Step 9 in the current session.

P0 + P1 (analysis, architecture, and the multi-reviewer debate) are the heaviest context-burn passes. On Deep+ lanes, starting the TDD implementation pass (Step 9a) in a **fresh session** keeps that pass in a clean context window — and lets the user drop to a lighter model for mechanical execution. This is a **recommended** checkpoint, not a hard stop.

1. **Persist the P1 handoff** to `.claude/checkpoints/<id>.md` (the checkpoint identifier from Step 1.5; gitignored — no commit, and the 0c uncommitted-changes check ignores it). Write the file with this structure:

   ```markdown
   # Session Checkpoint — <id>

   **Resume entry point:** Step 9a (Implementation Pass).
   **Resume command:** `/winka-eng-implement-request <original comment URL(s)>`
   **Target branch:** <branch confirmed in Step 8>
   **Lane:** <lane> · **Test maturity:** <level> · **Security Relevance:** <Yes/No> · **Design Relevance:** <Yes/No>

   ## Approved Plan
   <full approved plan markdown from Step 7, including Iteration History if any>

   ## Resolved Analysis
   <the analyst's post-debate resolved feedback>

   ## Decision Comment Context
   <!-- Per the original request list: each request's source (Linear comment URL / GitHub PR comment URL) and its Step 3 validity outcome (VALID / [ALREADY-DONE] / [NOT-APPLICABLE] / [OUT-OF-SCOPE] decision), so Step 10 can draft decision comments after resume without re-fetching. -->

   ## Design Blueprint
   <!-- ONLY if Design Relevance = Yes: agent-designer Mode A output (sections 1–10) verbatim. Omit this section entirely if Design Relevance = No. -->

   ## Mockup Sources
   <!-- ONLY if Design Relevance = Yes: the analyst's mockup source list (Figma URLs, HTML paths, image attachment IDs). Omit if Design Relevance = No. -->

   ## Resume reminders
   - Apply the TDD rules in `.claude/rules/tdd.md` (RED→GREEN per Test Plan row).
   - P3 reviewers to launch in 9b: `agent-code-quality-reviewer` + `agent-tester`<!-- + `agent-designer` Mode B if Design Relevance = Yes --><!-- + `agent-security` diff review if Security Relevance = Yes -->.
   ```

2. **Recommend the handoff** to the user. Keep the **session-close** step generic (do NOT name any specific close command — the template does not own one); the **resume** step uses this skill's own command, which is fine. Phrase it as a **strong** recommendation on **Comprehensive/Maximum** (heaviest context burn) and a normal recommendation on **Deep**:

   > **P1 complete and checkpointed** (`.claude/checkpoints/<id>.md`). This is a **<lane>** lane — starting implementation (P2) in a **fresh session** keeps the TDD pass in a clean context window and lets you drop to a lighter model.<!-- On Comprehensive/Maximum, append: " The planning passes burned the most context on this lane, so a fresh session is strongly recommended." -->
   >
   > **Recommended:** close this session, then paste this into the fresh session to resume:
   >
   > ```
   > /winka-eng-implement-request <original comment URL(s)>
   > ```
   >
   > It detects the checkpoint and resumes directly at the implementation pass — no re-analysis. Or reply **`continue`** to proceed in this session now.

3. **If the user replies `continue`** (or otherwise indicates they want to proceed now): continue to Step 9 in this session. **If the session is closed instead:** the next run of this skill resumes via Step 1.5 (Resume Check).

### 9. Execute Implementation

#### 9a. Implementation Pass

**Lane guard (Trivial):** no new behavior — apply the mechanical change directly; no test-first cycle (OD-4). All other lanes run the full TDD cycle.

Launch a general-purpose agent (via the Agent tool, with `subagent_type: "general-purpose"`) with:
- The approved implementation plan from Step 7, **including the Test Plan section**
- **If the P0 Design Relevance flag was Yes**, also include the Design Blueprint produced by `agent-designer` in Step 6a (sections 1–10 verbatim). The implementer follows the Component Mapping, Design Token Mapping, Implementation Guidance, and Accessibility Contract sections directly. Apply the precedence rule from `.claude/agents/agent-designer.md` (Mode A Constraints) if plan and Blueprint conflict; surface unresolvable conflicts as blockers.
- The original review feedback from each comment source
- All project conventions from `CLAUDE.md` and `.claude/rules/`
- The TDD rules from `.claude/rules/tdd.md` (reference verbatim)
- Any resource content retrieved in Step 1
- Clear instructions:

  **Test-Driven Development Cycle:**
  
  For each behavior in the Test Plan (in order):
  
  1. **RED** — Write ONE failing test for this behavior:
     - Test describes observable behavior through the public interface (WHAT, not HOW)
     - Uses public API only — no mocking of internal collaborators
     - Run the test — confirm it fails
     - For compiled languages (e.g. .NET), if the test references types/methods that do not yet exist, first write a **minimal compiling stub** (e.g. `throw new NotImplementedException();`) so the test **compiles and fails on its assertion**, not on a compile error. That stub is RED scaffolding — real logic still goes in GREEN.
     - **Capture the failing-test output** (the assertion-failure text) verbatim for the handoff.
  2. **GREEN** — Write minimal code to make the test pass:
     - Only implement what this test requires
     - No speculative features
     - Run the test — confirm it passes
  3. **Repeat** — Move to the next behavior
  
  **Rules:**
  - One test at a time — do not write all tests before implementing
  - Tests must use public interfaces only — no mock of internal collaborators, no private method testing
  - Mock only at system boundaries (external APIs, DB, time, filesystem) per `.claude/rules/tdd.md`
  - Never refactor while RED — get GREEN first, then clean up
  
  **After all behaviors pass:**
  - Refactor: extract duplication, deepen modules, clean up
  - Run the full test suite to confirm all tests still pass
  
  **Then:**
  - Scope Discovery (Pass 2): If implementation reveals missing requirements or blockers, surface them using the compact protocol from `.claude/rules/scope-discovery-protocol.md`. Ask to create tickets and document decisions in the handoff.
  - Lint and Format: After implementation, detect and run the project's linter and formatter:
    1. Detect from config files (`package.json` scripts for `lint`/`format`, `pyproject.toml` for ruff/black, `.eslintrc*`, `biome.json`, `.prettierrc*`, `rustfmt.toml`, `.golangci.yml`, etc.)
    2. Run the formatter first (e.g., `npm run format`, `ruff format .`, `go fmt ./...`) to auto-fix formatting
    3. Run the linter (e.g., `npm run lint`, `ruff check .`, `golangci-lint run`) to check for remaining issues
    4. If the linter reports errors, fix them before proceeding
    5. If no linter/formatter is configured, skip this step silently
  - Follow project naming and code standards
  - Do NOT auto-commit — leave committing to the user
  - When referencing sources, use Linear issue IDs (e.g., `APP-42`) and GitHub PR numbers with `#` prefix (e.g., `#123`)
  - Produce a handoff summary (per `.claude/rules/agent-system.md`) listing decisions made, files modified, constraints discovered, scope discoveries (if any), and open questions, and a **`RED Evidence` section**: for each Test Plan row, the captured assertion-failure output from its RED phase (an assertion failure, not a compile error)

Wait for the executioner to complete and return a handoff summary.

#### 9b. Review Pass

Launch `agent-code-quality-reviewer` and `agent-tester` **in parallel** (single message, concurrent `Agent` tool calls). The code-quality reviewer covers the broad review dimensions; the tester focuses narrowly on TDD compliance. If the analyst's P0 Design Relevance flag was **Yes**, add `agent-designer` (Mode B — Design Verification) as a concurrent reviewer in the same message. If the analyst's P0 Security Relevance flag was **Yes**, add `agent-security` (P3 diff review) as a concurrent reviewer in the same message.

Launch `agent-code-quality-reviewer` (via the Agent tool with `subagent_type: "agent-code-quality-reviewer"`, `model: "sonnet"`) with:
- The executioner's handoff summary (verbatim)
- The approved plan from Step 7, **including the Test Plan section**
- The original review feedback being addressed
- Instructions to verify:
  - The implementation correctly addresses all feedback from the comments
  - Code quality, correctness, and convention compliance are maintained
  - The changes align with the project rules and practices
  - No scope creep beyond what was requested
  - **Do not duplicate the tester's TDD audit** — the tester (in parallel) owns TDD compliance. Flag obvious test-related issues you encounter, but defer detailed TDD verification to the tester.
  - **If P0 Design Relevance flag was Yes, also do not duplicate the designer's Mode B verification** — the designer (in parallel) owns mockup-to-implementation comparison (component identity, design tokens, visual states, accessibility). Flag obvious visual or a11y issues you encounter, but defer mockup-match verdicts to the designer.

**In the same message**, launch `agent-tester` using the **P3 — TDD Compliance Audit** prompt from `.claude/references/plan-debate-prompts.md`. Bind:
- `{SUBJECT_LABEL}` → `the code review feedback`
- `{HANDOFF_SUMMARY}` → executioner's handoff summary from Step 9a
- `{PLAN_SECTION_REF}` → the approved plan from Step 7
- `{ORIGINAL_INPUT_LABEL}` → `Original feedback being addressed`
- `{ORIGINAL_INPUT}` → all collected review comments

**If the analyst's P0 Design Relevance flag is `Yes`**, in the same parallel message also launch `agent-designer` in **Mode B — Design Verification** using the **P3 — Design Verification (Mode B)** prompt from `.claude/references/plan-debate-prompts.md`. Bind:
- `{SUBJECT_LABEL}` → `the code review feedback`
- `{P1_DESIGN_BLUEPRINT_SOURCE}` → `Step 6a`
- `{MOCKUP_SOURCES}` → the analyst's P0 Design Relevance mockup-source list
- `{HANDOFF_SUMMARY}` → executioner's handoff summary from Step 9a

**If the design flag is `No`**, skip launching `agent-designer`. The analyst determined this work has no mockup or visual surface to verify.

**If the analyst's P0 Security Relevance flag is `Yes`**, in the same parallel message also launch `agent-security` (via the Agent tool with `subagent_type: "agent-security"`, `model: "sonnet"`) with:

> Review the **implemented diff** for the code review feedback for security vulnerabilities (P3 code review).
> You run in parallel with the other reviewers — do not duplicate their dimensions.
>
> **Executioner's handoff summary:** <paste handoff summary from Step 9a>
> **Approved plan:** <paste the approved plan from Step 7>
> **Original feedback being addressed:** <paste all collected review comments>
>
> Inspect the diff for: injection, broken authentication/authorization, secrets committed to code,
> missing/weak input validation, insecure deserialization, sensitive-data exposure, and
> security-header/CORS regressions. Apply the severity scale in `.claude/rules/quality-standards.md`.
> For pool merging, treat **CRITICAL/HIGH as `[CRITICAL]`** and **MEDIUM/LOW as `[MAJOR]`**.
>
> Return a focused security report. Do not critique non-security code quality.

**If the security flag is `No`**, skip launching `agent-security` in P3.

Wait for **all launched reviewers** (code-quality + tester, plus `agent-designer` if the design flag was Yes, plus `agent-security` if the security flag was Yes) to complete. Merge their findings into a single CRITICAL/MAJOR/MINOR pool — items from any agent count equally.

**If the combined pool contains CRITICAL issues:**
- Send **all reviewers' findings** back to the executioner with instructions to fix
- After executioner fixes, re-launch all parallel reviewers (the ones that found CRITICAL items) for re-review
- Maximum **2 iterations** of this loop (shared cap across all parallel reviewers)
- If CRITICAL issues persist after 2 iterations, report them to the user and stop

### 10. Decision Comment Prompt

After all passes are complete (or after Step 3 if all requests were filtered out), present draft comments for **every** original request — regardless of outcome — and let the developer decide what gets posted back to sources.

**Build a draft comment for each original request based on its outcome:**

- **Implemented requests** — use this format:
  ```
  **Implemented feedback from [this comment]({url}):**

  <The finalized plan markdown from Section 7, including Iteration History if present>

  **Results:**
  - [x] Description of change 1
  - [x] Description of change 2
  - [x] Tests passing
  ```

- **`[ALREADY-DONE]` requests** — use this format:
  ```
  **Regarding [this feedback]({url}):**

  This change has already been implemented in the current codebase. [Brief explanation of where/how it's already done, with file paths and line references].

  No additional changes were made.
  ```

- **`[NOT-APPLICABLE]` requests** — use this format:
  ```
  **Regarding [this feedback]({url}):**

  This feedback is no longer applicable — the referenced code has been [deleted/refactored/moved]. [Brief explanation of what changed in the codebase since the comment was written].

  No changes were made.
  ```

- **`[OUT-OF-SCOPE]` requests** — based on the user's decision in Step 4b:
  - For **(a)**: `Created Refinement issue [REFINEMENT-ID] to track this separately. Excluded from current scope.`
  - For **(c)**: `Excluded from current scope per developer decision. No issue created.`
  - (Requests where the user chose **(b)** were included in scope and implemented, so they fall under "Implemented requests" above.)

**Present all drafts for approval:**

```markdown
### Decision Comments to Post

The following comments will be posted back to the original sources. Review and approve, or skip.

---

**Comment 1** → Linear APP-42 #comment-xxx
> [draft comment text]

---

**Comment 2** → GitHub #123 issuecomment-456
> [draft comment text]

---

**Batch options:**
- **`all-yes`** — Post all comments as shown
- **`all-no`** — Skip posting all comments
- **`1y, 2n, 3y`** — Approve per-comment
```

**Process approvals:**
- For each approved comment, post to the appropriate source:
  - **Linear**: Delegate to `agent-linear`: "Post a comment on issue `<parent-issue-id>` with body verbatim: `<comment-body>`. Apply graceful degradation."
  - **GitHub**: `gh pr comment {pr_number} --repo {owner}/{repo} --body "..."`
- For each rejected comment, skip silently
- If the user wants to edit a comment before posting, accept inline edits and re-display for confirmation
- **MCP Graceful Degradation**: If a Linear comment post fails, note the failure and provide the comment text for manual posting:
  > Failed to post comment to Linear [ISSUE-ID]. Please manually add the following comment: [provide the comment text]

**Checkpoint cleanup**: if a session checkpoint exists at `.claude/checkpoints/<id>.md` (from Step 8.5), delete it now — the feedback has been implemented and reviewed, so the resume artifact is no longer needed. It is local/gitignored, so removal is safe and requires no commit.

### 11. MCP Failure Summary
If any Linear MCP calls failed at any point during execution (Steps 1, 4b, or 10), display a consolidated summary at the end:

> **Linear actions skipped due to MCP errors:**
> - [Action]: [What to do manually]
>
> **Next steps:** Complete these actions manually in Linear.

If no MCP calls failed, skip this step entirely.

### 12. Final Summary

After all passes are complete (validity check → analysis → planning → implementation → review → decision comments), summarize the results and suggest next steps.

## Agent Execution Pattern

This skill uses **ad-hoc agent invocation**—each agent is launched via the `Agent` tool (not team-based via `TeamCreate`/`SendMessage`). The orchestrator (main conversation) holds all context and passes it explicitly to each agent per pass.

### Agent Invocations

| Pass | Agent Type | Model | Invocation |
|------|-----------|-------|-----------|
| Pass 0: Analysis | `agent-analyst` | `opus` | Via `Agent` tool with feedback context |
| P0: Analysis debate | `agent-challenger` | `opus` | Via `Agent` tool with analyst's output |
| Pass 1: Planning | `agent-architect` | `opus` | Via `Agent` tool with full feedback context |
| P1: Plan debate (architecture) | `agent-challenger` | `opus` | Via `Agent` tool with architect's plan (parallel with tester [+ security if flagged]) |
| P1: Test Plan review | `agent-tester` | `sonnet` | Via `Agent` tool with architect's plan (parallel with challenger [+ security if flagged]) |
| P1: Architectural security review | `agent-security` | `sonnet` | Via `Agent` tool with architect's plan (parallel with challenger + tester, **conditional on P0 Security Relevance flag = Yes**) |
| P1: Design Blueprint (Mode A) | `agent-designer` | `opus` | Via `Agent` tool with architect's plan + mockup sources (parallel with challenger + tester [+ security], **conditional on P0 Design Relevance flag = Yes**) |
| Pass 2: Implementation | `general-purpose` | (default) | Via `Agent` tool with approved plan + Design Blueprint (if applicable) |
| Pass 3: Code quality review | `agent-code-quality-reviewer` | `sonnet` | Via `Agent` tool with implementation output (parallel with tester [+ designer if flagged]) |
| Pass 3: TDD compliance audit | `agent-tester` | `sonnet` | Via `Agent` tool with implementation output (parallel with code-quality-reviewer [+ designer if flagged]) |
| P3: Design Verification (Mode B) | `agent-designer` | `opus` | Via `Agent` tool with implementation + Design Blueprint (parallel with code-quality + tester, **conditional on P0 Design Relevance flag = Yes**) |
| P3: Security diff review | `agent-security` | `sonnet` | Via `Agent` tool with implemented diff + handoff + plan (parallel with code-quality + tester, **conditional on P0 Security Relevance flag = Yes**) |
| Cross-cutting: Linear ops (ad-hoc) | `agent-linear` | `haiku` | Via `Agent` tool for connectivity check (Step 0d, Linear URLs only), compound comment+parent+resources fetch (Step 1), Refinement dedup + create + recurrence (Step 4b), decision-comment posting on Linear (Step 10). Skill supplies all inputs (comment bodies, dedup parameters, candidate-resolution choices) verbatim |

### Execution Flow

```
Orchestrator (feedback context from multiple sources)
  → [validate request applicability — filter out already-done / not-applicable]
  → agent-analyst (Pass 0: analyze valid feedback + lane classification + Security Relevance + Design Relevance flags)
  → [Deep+ only] agent-challenger (P0: debate analysis)  [Trivial/Standard skip the debate]
  → [IF Comprehensive/Maximum + CRITICAL: agent-analyst Round 2 response]
  → [IF Deep + CRITICAL: escalate to user, allow reclassify-upward to full lane (Deep+)]
  → [scope check via OUT-OF-SCOPE flow in Step 4b]
  → agent-architect (Pass 1: confirm lane + create implementation plan)  [Trivial = lightweight summary only]
  → [Deep+ only] PARALLEL: agent-challenger (P1: debate architecture) + agent-tester (P1: review Test Plan)  [Trivial/Standard skip the P1 debate]
              [+ agent-security (P1: architectural security review) IF P0 Security Relevance = Yes]
              [+ agent-designer (P1 Mode A: Design Blueprint) IF P0 Design Relevance = Yes]
  → [IF Comprehensive/Maximum + CRITICAL (any reviewer): agent-architect Round 2 responds to all]
  → [IF Deep + CRITICAL (any reviewer): escalate to user with all views, allow reclassify-upward to full lane (Deep+)]
  → [user approves plan and any requested changes]
  → general-purpose (Pass 2: implement approved changes + Design Blueprint if applicable)
  → PARALLEL: agent-code-quality-reviewer (P3: review) + agent-tester (P3: TDD compliance audit)
              [+ agent-designer (P3 Mode B: Design Verification) IF P0 Design Relevance = Yes]
              [+ agent-security (P3: diff security review) IF P0 Security Relevance = Yes]
  ↺ [merged fix loop — if any reviewer raised CRITICAL, executioner fixes, then re-run the raisers; max 2 iterations shared]
  → [present decision comments for user approval, then post approved ones]
```

### Context Passing

The orchestrator is responsible for accumulating and passing context forward. Each agent launch includes:
- All relevant prior agent outputs (verbatim where needed)
- The feedback comments, approved plan, and requirements
- Project conventions and rules
- Issue/PR context and resources

## Important Notes

- Do NOT create a new branch (changes are for existing branch)
- Do NOT proceed without user approval of the plan
- Do NOT auto-commit or push — leave that to the user
- Decision comments are user-confirmed before posting — the skill never auto-posts to sources
- All outcomes (implemented, already-done, not-applicable, out-of-scope) produce decision comment drafts for traceability
- Validity checking happens before analysis to avoid wasting agent cycles on already-done or no-longer-applicable requests
- **No full AC-traceability doc**: this skill is scoped to specific comment feedback, not whole-issue acceptance criteria. Coverage is tracked via the plan's `### Requested Changes Coverage` checklist (one row per requested change), not the `docs/traceability-<issue>.md` artifact that `/winka-eng-implement-spec` produces.
- Always confirm the correct branch before making changes
- Only apply changes that are explicitly requested in the comment
- Ensure all tests pass before considering the implementation complete
- If the review request is ambiguous, ask for clarification
- Plan iterations are supported — the user can request changes to the plan before approving
- Posted plans include the Iteration History section (if any iterations occurred) for traceability
- **Planning phase**: Pass 1 launches agent-architect to create an implementation plan from feedback (Step 6), followed by parallel critique in Step 6a — `agent-challenger` debates architecture, `agent-tester` reviews the Test Plan, (when the analyst's P0 Security Relevance flag is `Yes`) `agent-security` reviews architectural threat surface, and (when the P0 Design Relevance flag is `Yes`) `agent-designer` produces a Mode A Design Blueprint. Their findings merge into one CRITICAL/SUGGESTION pool (OD-5 gradient: skipped on Trivial/Standard, Deep = 1, Comprehensive/Maximum = 2). Plan is stress-tested before user approval.
- **Implementation review (Pass 3)**: Step 9b runs `agent-code-quality-reviewer` (broad dimensions), `agent-tester` (deep TDD compliance audit), and — when the P0 Design Relevance flag is `Yes` — `agent-designer` (Mode B mockup-match verification) and — when the P0 Security Relevance flag is `Yes` — `agent-security` (P3 diff security review) in parallel. CRITICAL findings from any reviewer merge into one fix loop with a shared cap of 2 iterations.
- **Session checkpoint (Deep+)**: On Deep/Comprehensive/Maximum lanes, after the plan is approved and the branch confirmed (Step 8) the skill persists the P1 handoff to a gitignored `.claude/checkpoints/<id>.md` and **recommends** (does not force) resuming implementation in a fresh session for a clean context window (Step 8.5). Reply `continue` to proceed in-session; otherwise a re-run with the same comment URL(s) detects the checkpoint and resumes at P2 (Step 1.5). The checkpoint is deleted after decision comments are posted (Step 10). Trivial/Standard lanes skip the checkpoint. See the Handoff Protocol exception in `.claude/rules/agent-system.md`.
- **Ad-hoc agents**: All agents (analyst, architect, challenger, code-quality-reviewer, tester, security, designer, general-purpose) are launched via the `Agent` tool per-pass. `agent-challenger` is used in P0 (analysis debate) and P1 (plan debate) only. Parallel reviewers in P1 (challenger + tester [+ security if flagged] [+ designer if flagged]) and P3 (code-quality-reviewer + tester [+ designer if flagged]) are launched in a single message with concurrent `Agent` tool calls. The orchestrator (main conversation) coordinates and passes context forward.
- **Preflight checks**: The skill requires project initialization, `develop`/`staging` branches to exist, and a clean working tree
- **Progress tracking**: After preflight passes, the orchestrator initializes a `TodoWrite` task list (Step 0.5) mapping every step group to a todo and keeps it in sync as the workflow progresses — providing real-time visibility into all passes (P0–P3) for the user. If all requests are filtered out at validity check (Step 3), the implementation/review todos are removed and the list proceeds directly to decision comments
- **Status requirement**: Linear parent issue must be in "In Progress" or "In Review" status — this skill is for applying feedback on work already in progress
- **MCP graceful degradation**: If Linear MCP fails mid-execution, the skill continues with available data and reports skipped actions at the end
- **Out-of-scope refinement dedup**: Before creating a `[Refinement]` issue from an out-of-scope finding, the skill searches existing Triage `[Refinement]` issues in `LINEAR_SPEC_ANALYSTS_TEAM_ID` using a content-keyword search (Linear's `query` parameter, which matches title + description) filtered by `Refinement` label and `LINEAR_PRODUCT` (if set). On any candidate match the user is shown the candidates and asked to confirm; on confirmed match the skill appends a recurrence comment instead of creating a duplicate. If search fails, the skill falls back to creating a new refinement.
- **Debate max rounds**: Analysis debate (analyst ↔ challenger) and plan debate (architect ↔ challenger + tester [+ security when flagged]) are governed by the analyst's lane (OD-5 gradient) — `Trivial`/`Standard`: debate skipped entirely; `Deep`: max 1 round (escalate to user if CRITICAL from any reviewer, with option to reclassify upward to the full lane (Deep+)); `Comprehensive`/`Maximum`: max 2 rounds (architect's Round 2 response addresses CRITICAL findings from all reviewers). Implementation review (reviewer + tester ↔ executioner) is always capped at a shared 2 iterations regardless of lane.

## URL

$ARGUMENTS
