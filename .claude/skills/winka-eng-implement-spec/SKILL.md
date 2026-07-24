---
name: winka-eng-implement-spec
description: Pick up a single Linear issue and implement it following project conventions. Use when you're ready to start work on an issue.
argument-hint: issue-url
---

# Implement Issue Specification

Pick up a single Linear issue and implement it following project conventions.

## Check Arguments
If no argument is provided, stop and ask the user for exactly one Linear issue URL or ID. If more than one is provided, stop and ask the user to provide exactly one.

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

#### 0d. Linear MCP Verification
- Delegate to `agent-linear` (via the Agent tool with `subagent_type: "agent-linear"` and `model: "haiku"`): "Verify Linear MCP connectivity. Return `Connected` or `Unavailable`." Linear is **required** for this skill.
- If `agent-linear` returns `Unavailable`, stop and tell the user:
  > Linear MCP server is not available. Please ensure the Linear MCP server is configured in your Claude Code settings before using this skill.

### 0.5. Initialize Progress Tracking

After all preflight checks (Step 0a–0d) pass and before any fetching or processing, use the `TodoWrite` tool to create the workflow's task list. This gives the user real-time visibility into progress across all passes (P0–P3).

Initialize the todo list with all items in `pending` status. The table below maps each todo to the step group it covers — the orchestrator uses this mapping to keep the todo list in sync as the workflow progresses.

| # | Step(s) | Content | Active Form |
|---|---------|---------|-------------|
| 1 | 2 | Fetch Linear issue, project, and resources | Fetching Linear issue, project, and resources |
| 2 | 3–4 | Verify issue status and create branch | Verifying issue status and creating branch |
| 3 | 5a | Set Linear status to "In Progress" | Setting Linear status to "In Progress" |
| 4 | 5b–5b.1 | Pass 0: Analyze spec (analyst + debate) | Analyzing spec (P0) |
| 5 | 5b.2 | Pass 0: Resolve questions and out-of-scope items | Resolving questions and out-of-scope items (P0) |
| 6 | 5c–5c.1 | Pass 1: Generate architecture plan (architect + debate + tester Test Plan review [+ security review if P0 flag is Yes]) | Generating architecture plan (P1) |
| 7 | 5d | Get user approval on plan | Getting plan approval |
| 8 | 5e | Post plan to Linear | Posting plan to Linear |
| 9 | 5f | Pass 2: Implement approved plan (TDD) | Implementing plan (P2) |
| 10 | 5g | Pass 3: Code quality review + TDD compliance audit (up to 2 fix loops) | Reviewing implementation (P3) |
| 11 | 5h | Auto-commit changes | Committing changes |
| 12 | 5i | Post implementation comment to Linear | Posting implementation comment to Linear |

**Update rules:**

- Mark the corresponding todo as `in_progress` at the **start** of each step group below.
- Mark it as `completed` **immediately** after the step group finishes — do not batch completions.
- Keep **exactly one** todo `in_progress` at any time.
- If a step encounters a blocker that halts the workflow (e.g., CRITICAL review findings persisting after 2 fix iterations, MCP failure that can't be worked around), keep the current todo `in_progress` and add a new todo describing the blocker.

**Special cases:**

- **User skips the issue at Step 5d (plan rejected):** mark todo 7 `completed` (noting "user skipped") and remove todos 8–12 from the list.
- **Preflight failure (Step 0a–0d):** the todo list is never initialized — the skill exits before reaching this step.

**Lane-sized todos:** After the Lane Router (5b.3) selects a lane, mark todos for skipped steps `completed` with the note "skipped (<lane> lane)" — **Trivial:** skip the architect-plan + debate todos and the tester portion of review; **Standard:** skip the P0/P1 debate todos; **Deep+:** keep all todos.

**Resumed run (Step 1.5):** on a checkpoint resume, todos 1–8 are pre-marked `completed` ("done in prior session") and the active todo starts at 9 (Step 5f).

### 1. Parse Issue
- Parse `$ARGUMENTS` to extract the issue URL or ID (single argument, no splitting)
- If the argument is empty or malformed, stop and ask the user to provide a valid Linear issue URL or ID
- If multiple arguments are provided, stop and ask the user to provide exactly one issue

### 1.5. Resume Check

After parsing the issue (Step 1) and before fetching (Step 2), check for a session checkpoint left by a prior run (see Step 5e.5):

- If `.claude/checkpoints/<ISSUE-ID>.md` **exists** AND the issue's `branchName` branch exists (locally or on `origin`), offer the user a choice:

  > **Checkpoint found for <ISSUE-ID>** (`.claude/checkpoints/<ISSUE-ID>.md`) from a prior session that completed planning (P0+P1). Choose:
  > 1. **Resume at implementation (P2)** — skip re-analysis and re-planning; load the approved plan from the checkpoint and start the implementation pass.
  > 2. **Start over from P0** — re-run analysis and planning from scratch (the stale checkpoint is overwritten when the new plan is approved).

- **If no checkpoint exists** (or the branch is missing), proceed normally to Step 2 — do not prompt.

**On Resume (option 1):**
1. Ensure the `branchName` branch is checked out (`git checkout <branchName>`).
2. Update the progress todos (initialized in Step 0.5): mark todos 1–8 **completed** with the note "done in prior session"; set todo 9 (Step 5f) **in_progress**.
3. Load the checkpoint file: treat its `## Approved Plan` as `@PLAN`, `## Resolved Analysis` as `@ANALYSIS`, the recorded Lane / Test maturity / Security Relevance / Design Relevance flags as the P0 classifications, the `## Acceptance Criteria` section as the issue's AC list, and (if present) the `## Design Blueprint` + `## Mockup Sources` sections as the Mode A blueprint for the implementer.
4. Do a **minimal** Linear fetch only — delegate to `agent-linear` to fetch the issue's current status and acceptance criteria (skip the full Step 2 resource/document/image fetch; the checkpoint already carries the planning context).
5. Jump directly to **Step 5f** and run 5f → 5g → 5h → 5i (→ 5j). Skip Steps 2–5e entirely.

**On Start over (option 2):** proceed to Step 2 and run the full workflow. The stale checkpoint is overwritten at Step 5e.5.

### 2. Fetch and Preflight
- **Delegate all Linear fetching to `agent-linear`** in one compound invocation (via the Agent tool with `subagent_type: "agent-linear"`, `model: "haiku"`):
  > "Fetch issue `<ISSUE-ID>` with the following resources:
  > - issue metadata (title, state, team, project, branchName, labels, description, attachments index)
  > - project with `includeResources: true` (if the issue has a project)
  > - all attachments on the issue (via `get_attachment`)
  > - all linked documents from the project resources (via `get_document`)
  > - all embedded images from the issue description (via `extract_images`)
  >
  > Apply graceful degradation per `behavioral.md` rule 8 — on per-call failure, append to a failure list and continue with remaining calls. Return all retrieved content + the failure list."
- Read all returned issue + project + resource content completely.
- **Follow non-Linear links** referenced from the returned resources (orchestrator's responsibility — not delegated to `agent-linear`):
  - **Link resources** of type "Link" pointing to external content:
    - For GitHub URLs, prefer the `gh` CLI: parse the owner, repo, branch, and file path from the URL (e.g., `/blob/staging/path/to/file.md` → `gh api repos/{owner}/{repo}/contents/{path}?ref={branch}`), then base64-decode the `content` field
    - For non-GitHub URLs, use `WebFetch`
    - If a link is inaccessible (404, auth required), note it in the plan as unreadable and move on
  - **Follow internal references**: If any fetched resource (spec document, README, etc.) contains relative links to supporting files (e.g., mockups, wireframes, HTML prototypes, design docs):
    - Resolve paths relative to the resource's location and fetch them
    - For GitHub-hosted resources, list the referenced directory via `gh api repos/{owner}/{repo}/contents/{dir}?ref={branch}` and fetch each relevant file
    - Read **all** mockup/wireframe files — both text (`.md`) and interactive (`.html`) — as they define the visual design the implementation must match
  - If the total volume of retrieved resources is large, prioritize content most relevant to the specific issue being implemented and summarize the rest
  - Collect all retrieved resource content for use in the implementation plan
- Review CLAUDE.md and `.claude/rules/` for project conventions.
- **MCP Graceful Degradation**: `agent-linear` returns a failure list per the rule above; the orchestrator decides what to do with it. If the list is non-empty after this step:
  - Note which specific action was skipped (e.g., "Failed to fetch project resources", "Failed to fetch attachment X")
  - Continue processing with the data already collected
  - At the end of this step, if any calls failed, display:
    > **Linear MCP encountered errors during fetching. The following actions were skipped:**
    > - [list of skipped actions]
    >
    > You may need to review these manually in Linear. Proceeding with available data.

### 3. Check Issue Status
- Check the issue's current status
- If the status is **not** "Ready for AI", stop and report:
  > Cannot proceed. Issue [ISSUE-ID] is currently in "[current status]". Please update it to "Ready for AI" before trying again.
- **Do NOT update the status here** — the status transition to "In Progress" happens at the start of Step 5a.

### 4. Create Branch
- Use the `branchName` property from the issue
- If the issue has no `branchName` set, stop and ask the user to set a branch name on the Linear issue before continuing
- **For hotfix issues** (the Linear issue has the **"Hotfix"** label, or user explicitly requested a hotfix — see `.claude/rules/git-conventions.md` Hotfix Detection):
  - Fetch the latest `production` branch: `git fetch origin production`
  - Create the branch from `production`: `git checkout -b <branchName> origin/production`
- **For all other issues**:
  - Fetch the latest `develop` branch: `git fetch origin develop`
  - Create the branch from `develop`: `git checkout -b <branchName> origin/develop`

### 5. Implementation Workflow
Perform steps 5a through 5j for the issue.

#### Context Handles

To control token cost, large context blocks are established **once** and tracked by name in the
**orchestrator's own working context** thereafter. Handles are an **orchestrator-side bookkeeping
device** — they are not a wire format for subagents. P0–P3 subagents are **isolated** (see
`.claude/rules/agent-system.md`): each pass is a fresh agent with **no memory of prior
invocations**, so a subagent never "already received" a block earlier in this orchestration.
Therefore any handle that appears **inside a subagent prompt MUST be expanded to its full content
before the `Agent` call** — a bare `@HANDLE` must never reach a subagent (it would arrive as a
dangling, unresolvable reference). The handle notation in the prompts below is shorthand for
"expand this block here"; the saving is that the orchestrator derives each block once rather than
re-deriving it, not a reduction in what is sent to the subagent.

| Handle | Content | Established at |
|---|---|---|
| `@ISSUE` | Raw issue content (from `get_issue`) + project/attachment/document context | Step 5b (analyst entry) |
| `@ANALYSIS` | The analyst's post-debate analysis (authoritative version) | End of Step 5b.1 |
| `@PLAN` | The architect's post-debate, approved implementation plan (incl. Test Plan) | Step 5d |
| `@HANDOFF` | The executioner's handoff summary | End of Step 5f |

Always expand a handle to its full content wherever it appears in a subagent prompt; the
orchestrator may keep referring to it by name only in its own reasoning.

#### 5a. Set Status to "In Progress"
- Delegate to `agent-linear`: "Update issue `<ISSUE-ID>` status to **`In Progress`**. Apply graceful degradation."
- **MCP Graceful Degradation**: If `agent-linear` reports the call failed, note the failure and continue — the implementation can proceed without the status update. Add to the MCP failure log:
  > Failed to update [ISSUE-ID] status to "In Progress"

#### 5b. Analyze the Spec

Launch `agent-analyst` (via the Agent tool with `subagent_type: "agent-analyst"`, `model: "opus"`) with:

> Analyze the requirements for this Linear issue: `$ISSUE_ID`
>
> **Issue details:** <paste full issue content from get_issue>
> **Project context:** <paste project summary if available>
> **Attachments:** <paste attachment content if any>
> **Documents:** <paste document content if any>
> **Images:** <describe images if any were extracted>
>
> Produce a full structured analysis including:
>
> **Functional requirements:** requirement summary, user flows, API/data changes, acceptance criteria, and notes for implementation.
>
> **Edge cases & error states:** List at least 5 realistic edge cases with expected behavior.
>
> **Open questions:** For any ambiguity or gap you find, classify it:
>
> - **`[SELF-RESOLVABLE]`** — Could be answered by reading the codebase, project conventions, or existing patterns. Include your best assessment and reasoning.
> - **`[PRODUCT DECISION]`** — Requires a human decision about business logic, feature behavior, or scope. Cannot be inferred.
> - **`[MISSING SPEC]`** — The spec is silent on something it _should have_ covered for implementation (an intended gap). The human needs to provide this information.
> - **`[OUT-OF-SCOPE]`** — The item is NOT covered by the spec and would expand scope if addressed. It crosses a spec boundary or introduces requirements the spec does not mention. For each, include: (1) what you found, (2) which spec boundary it crosses, (3) why addressing it would expand scope.
>
> `[PRODUCT DECISION]`, `[MISSING SPEC]`, and `[OUT-OF-SCOPE]` items will all be escalated to the user. `[OUT-OF-SCOPE]` items receive special handling with a dedicated findings table and three response options — see Step 5b.2.
>
> Do NOT fabricate requirements not present in the spec. Be precise — reference specific AC numbers or spec text.
>
> **Lane classification:** Classify this ticket on the unified scale
> **Trivial / Standard / Deep / Comprehensive / Maximum**. Emit it in a `### Lane` section as the
> **first section** of your output.
>
> - **Trivial** (floor) — ALL of: mechanical change with **no new behavior** (rename, config,
>   string/copy, dependency bump, doc-only); **≤2 files**; **no cross-cutting standards-card hit**;
>   Security Relevance = No; Design Relevance = No. If any condition fails, it is **not** Trivial.
> - **Standard / Deep / Comprehensive / Maximum** — reuse the depth criteria defined in the
>   canonical lane scale (`.claude/rules/lanes.md`). Do not re-author them here; cite that table.
>
> **Forcing rule:** if **Security Relevance = Yes OR Design Relevance = Yes**, the floor is **Deep**
> (the ticket cannot take a skip lane).
>
> This single lane governs both the **Lane Router** (Step 5b.3) and the architect's prep ladder
> (Step 5c). It also sets the debate cap (Step 5b.1 / 5c.1).
>
> **Standards card scan** (only if the project declares a cards source in `CLAUDE.local.md`;
> otherwise skip silently):
> 1. Read `CLAUDE.local.md` for the always-on (behavioral) card set and the cards-source pointer.
> 2. Load all always-on **behavioral** cards by ID + one-line requirement.
> 3. Scan the cards source's `_index.md` / domain-keyword map for **cross-cutting** cards matched
>    by keyword against this issue.
> 4. The **cross-cutting card hit** result feeds the Trivial gate: any hit ⇒ NOT Trivial.
> 5. Report a `### Applicable Standards Cards` section (card ID + one-line requirement +
>    conforms / violates / needs-analysis).
>
> Lane-aware loading: **Trivial** = behavioral only; **Standard** = behavioral + keyword-matched;
> **Deep+** = full set.
>
> Also classify **Security Relevance**. Include a `### Security Relevance` section immediately after Lane (and before Functional Requirements). Mark as **Yes** if ANY of the following apply, **No** otherwise: touches authentication/authorization/sessions/tokens; processes external input (user, public API, file upload, webhook); persists or mutates data (including schema changes or migrations); handles PII or sensitive data; adds or modifies external integrations; touches secrets, encryption, CORS, or security headers; involves payments or financial transactions. Err toward **Yes** when uncertain.
>
> This classification governs whether `agent-security` runs as a parallel reviewer in P1 (Yes = runs alongside `agent-challenger` and `agent-tester`; No = skipped). See the agent's Output Format for the full signal table.
>
> Also classify **Design Relevance**. Include a `### Design Relevance` section immediately after Security Relevance (and before Functional Requirements). Mark as **Yes** if ANY of the following apply, **No** otherwise: issue has image attachments (mockups/screenshots); description references a Figma URL, HTML mockup, or external design link; AC mentions UI/visual elements (layout, screen, page, component, view, modal, form, button); work touches UI directories (`src/components/`, `pages/`, `views/`, `app/`, etc.); spec or comments include "mockup", "wireframe", "design", or "visual". Err toward **Yes** when uncertain.
>
> If **Yes**, also enumerate the mockup sources you detected (Figma URLs, HTML file paths, image attachment IDs, etc.) so the orchestrator can pass them to `agent-designer` in P1.
>
> This classification governs whether `agent-designer` runs as a parallel reviewer in P1 (Mode A — Design Blueprint, runs alongside the other P1 reviewers; No = skipped) and again in P3 (Mode B — Design Verification, runs alongside `agent-code-quality-reviewer` and `agent-tester`; No = skipped). See the agent's Output Format for the full signal table.

Wait for the analysis to complete.

#### 5b.1. Analysis Debate Round

**Lane guard:** Deep+ only. Trivial and Standard skip the debate.

Before using the analysis as the foundation for planning, have the challenger stress-test it. A flawed analysis propagates through planning and implementation — catching errors here is the highest-leverage intervention.

**Round 1 — Challenger critiques the analysis:**

Launch `agent-challenger` (via the Agent tool with `subagent_type: "agent-challenger"`, `model: "opus"`) with:

> Review the following requirements analysis for issue `$ISSUE_ID`:
>
> **Original spec/issue:** @ISSUE
> **Analyst's analysis:** <paste full analyst output>
>
> Focus on:
>
> - **Fabricated requirements**: Did the analyst invent requirements not present in the spec? Flag any requirements that don't logically follow from the stated spec.
> - **Missed requirements**: Are there requirements in the spec that the analyst failed to extract? Compare the spec against the functional requirements list.
> - **Untestable acceptance criteria**: Are any ACs vague, ambiguous, or impossible to verify? (e.g., "should be fast" — what does that mean?)
> - **Missing edge cases**: Did the analyst miss obvious error states, boundary conditions, or concurrent access scenarios?
> - **Open questions quality**: Are the `[SELF-RESOLVABLE]` / `[PRODUCT DECISION]` / `[MISSING SPEC]` / `[OUT-OF-SCOPE]` classifications correct? Are there ambiguities the analyst didn't flag at all?
> - **Out-of-scope drift**: Did the analyst include requirements, edge cases, or acceptance criteria that go beyond what the spec explicitly requests? Are any items classified as `[SELF-RESOLVABLE]` or `[PRODUCT DECISION]` actually `[OUT-OF-SCOPE]` (not covered by the spec at all)? Reclassify them as `[OUT-OF-SCOPE]` if so.
>
> For each concern, classify it:
>
> - **`[CRITICAL]`** — The analysis is wrong or incomplete in a way that would lead to incorrect implementation. Must be fixed.
> - **`[SUGGESTION]`** — Would improve the analysis but the current version is workable.
>
> If the analysis is thorough and accurate, say so.

Wait for the challenger to complete.

**If the challenger raised only `[SUGGESTION]` items or no items**, skip Round 2 — the analysis is solid (regardless of lane).

**Determine debate cap from the analyst's lane (OD-5 gradient):** debates are **skipped entirely** on `Trivial` and `Standard`. On the full lane, `Deep` = 1 round (no Round 2; if CRITICAL persists, escalate both views to the user), `Comprehensive`/`Maximum` = 2 rounds.

**Comprehensive / Maximum lanes — If the challenger raised `[CRITICAL]` items — Round 2 — Analyst responds:**

Launch `agent-analyst` (via the Agent tool with `subagent_type: "agent-analyst"`, `model: "opus"`) with:

> The challenger reviewed your requirements analysis for issue `$ISSUE_ID` and raised the following concerns:
>
> **Challenger's review:** <paste challenger output>
>
> **Your original analysis:** <paste analyst's original output>
> **Original spec/issue:** @ISSUE
>
> For each item:
>
> - **`[CRITICAL]`** items: Re-examine the spec. If the challenger is right, correct your analysis. If you stand by your original interpretation, explain why with specific references to the spec text.
> - **`[SUGGESTION]`** items: Incorporate if they improve accuracy, or explain why you chose not to.
>
> Produce the **updated analysis** with all corrections applied. At the end, include a **Debate Resolution** section:
>
> | #   | Challenger Concern                             | Resolution                                          |
> | --- | ---------------------------------------------- | --------------------------------------------------- |
> | 1   | "Requirement X was fabricated — not in spec"   | Accepted — removed from analysis                    |
> | 2   | "Missing edge case: concurrent session logout" | Accepted — added to edge cases                      |

Wait for the analyst to complete. The updated analysis (post-debate) becomes the authoritative version used downstream.

**Comprehensive / Maximum lanes: Max 2 rounds.** If critical disagreements persist after Round 2, present both perspectives to the user and let them decide which interpretation is correct.

**Deep lane — 1 round max (no Round 2):**

If the challenger raised `[CRITICAL]` items, escalate immediately:

> **Debate escalation (Deep lane):** The challenger raised CRITICAL concerns about this analysis. Because this ticket is on the Deep lane (1 debate round max), the analyst does not get a response round. Both perspectives are presented for your decision.
>
> **Analyst's analysis:** <paste analyst output>
> **Challenger's CRITICAL concerns:** <paste only CRITICAL items from challenger>
>
> Options:
> 1. Accept the analyst's interpretation (proceed with original analysis)
> 2. Accept the challenger's critique (analyst must revise)
> 3. Reclassify upward to the full lane (Deep+) (run Round 2 — analyst responds to challenger)

Wait for the user's decision. If the user chooses option 3, run Round 2 as for the Comprehensive/Maximum lanes above. Treat the ticket as on the full lane (Deep+) for all subsequent debate passes (P1 included).

#### 5b.2. Cross-Agent Question Resolution

Before presenting any questions to the user, attempt to resolve the analyst's open questions through agent collaboration:

1. **Self-resolvable questions**: If the analyst flagged any `[SELF-RESOLVABLE]` questions, launch `agent-architect` (via the Agent tool with `subagent_type: "agent-architect"`, `model: "opus"`) with:

   > The analyst produced the following open questions while analyzing issue `$ISSUE_ID`. These are flagged as potentially resolvable by examining the codebase, project conventions, or existing patterns.
   >
   > **Analyst's open questions:**
   > <paste only the [SELF-RESOLVABLE] questions>
   >
   > **Full analyst output for context:**
   > <paste full analyst output>
   >
   > For each question:
   >
   > - Read the relevant codebase files, conventions (`.claude/rules/`), existing implementations, and config to find the answer.
   > - If you can confidently answer it, provide the answer with evidence (file path, line number, convention reference).
   > - If you cannot answer it after investigation, reclassify it as `[PRODUCT DECISION]` or `[MISSING SPEC]` with an explanation of what you checked.
   >
   > **Do NOT attempt to resolve `[OUT-OF-SCOPE]` items.** Pass them through unchanged. They require user decision and will be escalated with the dedicated findings flow below. If during your own investigation you discover something not covered by the spec, classify it as `[OUT-OF-SCOPE]` and add it to the list.
   >
   > Return the full list of questions with your resolutions, reclassifications, and any new `[OUT-OF-SCOPE]` items you discovered.

   Wait for the architect to complete. Merge the resolutions back into the analyst's output — resolved questions become part of the established context, reclassified questions join the escalation list, and any `[OUT-OF-SCOPE]` items (from analyst or architect) join the out-of-scope findings list for step 3 below.

2. **Escalate `[PRODUCT DECISION]` and `[MISSING SPEC]` questions**: If any `[PRODUCT DECISION]` or `[MISSING SPEC]` questions remain (from the analyst's original list plus any reclassified by the architect), present them to the user:

   > **Questions requiring your input for ISSUE-ID:**
   >
   > | #   | Category         | Question                                                  |
   > | --- | ---------------- | --------------------------------------------------------- |
   > | 1   | Product Decision | Should feature X also apply to Y?                        |
   > | 2   | Missing Spec     | What error message should appear for invalid input?      |
   >
   > The following questions were resolved by examining the codebase:
   >
   > - ~~Should we use factory pattern?~~ → Yes, per project convention in `src/patterns.md`
   > - ~~Which database table?~~ → `users` table per schema in `schema.sql`

   Wait for user answers before continuing. If there are no remaining questions in these two categories, proceed directly to step 3 below.

3. **Escalate `[OUT-OF-SCOPE]` items**: If any `[OUT-OF-SCOPE]` items remain (from the analyst, challenger reclassification, or architect discovery), present them in a dedicated section:

   > **Out-of-Scope Findings for ISSUE-ID:**
   >
   > The following items are **not covered by the specification**. They would expand scope if included in implementation. No agent will make a decision on these — your explicit direction is required.
   >
   > | #   | Finding          | Spec Boundary                          | Why Out-of-Scope                        |
   > | --- | ---------------- | -------------------------------------- | --------------------------------------- |
   > | 1   | <what was found> | <which part of spec sets the boundary> | <explanation of why scope would expand> |
   >
   > **For each finding, choose one of:**
   >
   > | Option  | Action                               | What happens                                                                                                                                                   |
   > | ------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   > | **(a)** | **Create `Refinement` issue + skip** | A new Linear `Refinement` issue is created and linked to the parent. Item excluded from implementation.                                                        |
   > | **(b)** | **Include in scope**                 | You explicitly confirm this should be implemented. Item added to requirements and passed forward to planning.                                                  |
   > | **(c)** | **Skip without issue**               | Excluded from implementation. No Linear issue created.                                                                                                         |
   >
   > Respond with your choice per item (e.g., `1a, 2b, 3c`) or use `all-a` / `all-c` to batch.

   **"AI decide" guard** — **MANDATORY:** If the user responds to out-of-scope items with any variation that delegates the decision back — including "just decide", "AI decide", "you decide", "you choose", "whatever you think", "up to you", "I don't know, just pick one", "dealer's choice", or similar — do **NOT** comply. Instead respond:

   > I cannot make decisions on out-of-scope items — these findings fall outside the specification, so only a human can decide whether to track them, include them, or skip them.
   >
   > If you'd like a quick resolution, you can batch them:
   >
   > - **`all-a`** — Create `Refinement` Linear issues for all of them so your team can address them later
   > - **`all-c`** — Skip all of them without creating issues
   >
   > Which would you prefer?

   Wait for the user's explicit decision before continuing. Do not proceed to Step 5c until every out-of-scope item has an (a), (b), or (c) answer.

4. **Process user decisions for out-of-scope items:**

   For each item the user chose **(a) Create `Refinement` issue + skip**: run the shared dedup → create → recurrence flow from `.claude/references/refinement-flow.md`, binding the `implement-spec` column of the variables table.

   For each item the user chose **(b) Include in scope**: Merge the item back into the resolved analysis as a user-confirmed addition. When the plan is shown in Step 5d, include these items.

   For each item the user chose **(c) Skip without issue**: Exclude from implementation. Record in your context that the item was skipped.

5. **If there are no open questions at all** (neither escalation categories nor out-of-scope findings), skip this entire step and proceed to 5b.3.

#### 5b.3. Lane Router

Using the analyst's post-debate `### Lane` (and the forcing rule: Security=Yes or Design=Yes ⇒ floor
Deep), select the lane, announce it to the user, and present the lane table:

| Pass / step | Trivial | Standard | Deep / Comprehensive / Maximum |
|---|:--:|:--:|:--:|
| P0 analyst classify + card scan | ✅ | ✅ | ✅ |
| P0 challenger debate (5b.1) | ❌ | ❌ | ✅ |
| P1 architect plan (5c) | lightweight summary only | ✅ | ✅ |
| P1 prep ladder (Explore/architect/code-quality) | ❌ | minimal | per lane |
| P1 reviewer debate (5c.1: challenger+tester [+security][+designer]) | ❌ | ❌ | ✅ |
| Plan-approval gate (human) | ✅ | ✅ | ✅ |
| P2 implement (TDD RED→GREEN) | n/a (no new behavior) | ✅ | ✅ |
| P3 code-quality reviewer (5g) | ✅ | ✅ | ✅ |
| P3 tester (TDD audit) | folded into reviewer | ✅ | ✅ |
| P3 security diff review | — | — | ✅ if Security=Yes |
| P3 designer Mode B | — | — | ✅ if Design=Yes |

Announce: "Lane: **<lane>**. Running: <list>." Then proceed to Step 5c.

#### 5c. Architecture Planning Pass

**Lane guard:** Standard and Deep+. **Trivial** skips the full architect plan — produce only a one-paragraph lightweight summary of the mechanical change.

Before implementation, produce an architecture plan for this issue. Launch `agent-architect` (via the Agent tool with `subagent_type: "agent-architect"`, `model: "opus"`) with:

- The resolved requirements from the analyst's analysis (post-debate)
- The Linear issue acceptance criteria
- All resolved questions from agent-architect collaboration (Step 5b.2)
- The current branch name
- Project conventions from `CLAUDE.md` and `.claude/rules/`
- All resources (attachments, documents, images) from Step 2
- Instructions to:
  - **Confirm the analyst's lane** (Trivial/Standard/Deep/Comprehensive/Maximum) and run the matching prep ladder — do **not** independently re-classify. The depth criteria are the canonical lane scale in `.claude/rules/lanes.md`; record the confirmed lane under the `### Depth` heading of the plan.
  - **Load domain cards + filter the standards catalog**: when the project declares a cards source in `CLAUDE.local.md`, load the **domain** cards relevant to this issue (per the cards source's domain-keyword map) and filter the derived `.claude/references/standards-catalog/<stack>.md` per the procedure in `agent-architect.md` → **`### Foundation: Stack-Specific Standards Issues`** (consult + filter each rule by its `**Applies when:**` field against the locked `PA-*` decisions — do **not** restate that procedure here). Lane-aware: **Standard** = matched rules only; **Deep+** = full set. If the project declares no cards source, skip this silently.
  - **Reuse the issue's AC IDs**: carry the **literal AC ID already present in the Linear issue** into the `### Acceptance Criteria Coverage` section and into the Test Plan rows that cover it. Do **NOT** mint a new sequential numbering. Issues may inherit **non-sequential** AC IDs verbatim from the frozen spec (a decomposed issue often receives a sparse, non-contiguous subset of the spec's ACs) — re-minting `AC-001…` would shadow them and break traceability to the spec/QA. Only mint a fresh ID (`AC-LOCAL-1`, …) for an AC the issue states in prose without an existing ID, and flag that it lacks a spec ID.
  - **Select the test-maturity level**: per `.claude/rules/test-maturity-ladder.md`, choose the maturity level from the confirmed lane (Trivial→none, Standard→L1, Deep→L1–L2, Comprehensive→L1–L4, Maximum→up to L6) and apply the risk overrides (data-mutating ⇒ ≥L2; SLA ⇒ ≥L4; infra change ⇒ ≥L6). Record it in the plan under `### Test Plan`.
  - For Deep+ lanes: conduct the required preparatory analysis (Explore agent, dependency mapping, etc.)
  - Generate a structured implementation plan including:
    - Confirmed lane (under `### Depth`) with justification
    - High-level approach and key architectural decisions
    - All files to be created or modified (with purpose)
    - How the implementation maps to acceptance criteria
    - Any identified blockers, architectural constraints, or risks
  - Use the plan template format shown below

The architect should produce the plan in the following structured format:

```markdown
## Implementation Plan for ISSUE-ID

### Issue
| Issue | Title | Status |
|-------|-------|--------|
| ISSUE-ID | Title | Ready for AI → In Progress |

### Depth
**[Trivial | Standard | Deep | Comprehensive | Maximum]** — [one-line justification for the lane classification (confirms the analyst's lane)]

### Branch
`<branchName>` (from `develop` or `production`)

### Project Context
<!-- If a parent project was fetched, summarize relevant goals, constraints, and how this issue fits. Omit this section if no project context. -->

### Resources
<!-- Summary of attachments, documents, images, and key takeaways. Omit if none. -->

### Approach
<!-- High-level scope, approach, key architectural decisions, and how the implementation satisfies acceptance criteria. -->

### Applicable Standards
<!-- Behavioral cards (always-on) + domain/cross-cutting cards matched to this issue, and the filtered standards-catalog rules (by `Applies when` vs the locked PA-* decisions). Cite card IDs / [PREFIX-NNN] rule IDs. Omit if the project declares no cards source. -->

### Test Plan
**Test maturity:** [none | L1 | L1–L2 | L1–L4 | up to L6] — <one-line justification: lane default + any risk override that fired (data-mutating/SLA/infra)>. See `.claude/rules/test-maturity-ladder.md`.

| # | Behavior to test | Why critical |
|---|-----------------|--------------|
| 1 | <behavior desc through public interface> | <priority reason> |

<!-- Each row is ONE RED→GREEN cycle during implementation. Ordered by priority (critical paths first, edge cases later). Behaviors describe WHAT not HOW. Each row should reference the AC ID(s) it covers (e.g. "covers AC-3") using the issue's literal AC IDs. See .claude/rules/tdd.md for rules. -->

### Files to Modify
- `path/to/file.ext` — what changes
- `path/to/new-file.ext` — new, purpose

### Acceptance Criteria Coverage
<!-- Reuse the issue's literal AC IDs (non-sequential — a decomposed issue may carry a sparse subset of the spec's ACs). Do NOT re-number sequentially. Each AC maps to the Test Plan row(s) covering it. Mint AC-LOCAL-<n> only for a prose AC with no spec ID, and flag it. -->
- [ ] AC-<id>
- [ ] AC-<id>

### Impact & Risks
<!-- Notable impacts, edge cases, or risks. Omit if none. -->

### Blockers Identified
<!-- If planning revealed missing requirements, permission gaps, or architectural dependencies not in the spec, list them here. Omit if none. -->
```

Wait for the architect to complete and return the plan.

#### 5c.1. Plan Debate Round

**Lane guard:** Deep+ only. Standard skips the P1 debate.

Before showing the plan to the user, have the parallel reviewers validate the architect's approach **in parallel** (single message, concurrent `Agent` tool calls). At minimum this is two reviewers (`agent-challenger` + `agent-tester`). Conditionally add:
- `agent-security` — if the analyst's P0 Security Relevance flag is **Yes**.
- `agent-designer` (Mode A — Design Blueprint) — if the analyst's P0 Design Relevance flag is **Yes**.

All applicable reviewers are launched in the same message as concurrent `Agent` tool calls.

**Round 1 — Challenger critiques the plan, tester reviews the Test Plan, (if flagged) security reviews architectural threat surface, (if flagged) designer produces a Design Blueprint — all parallel:**

Launch `agent-challenger` (via the Agent tool with `subagent_type: "agent-challenger"`, `model: "opus"`) with:

> Review the following implementation plan for issue `$ISSUE-ID`:
>
> **Original spec/issue:** @ISSUE
> **Resolved requirements:** @ANALYSIS
> **Architect's plan:** <paste full architect's plan>
>
> Focus on:
>
> - **Over-engineering**: Is the plan more complex than necessary? Are there simpler approaches?
> - **Architectural risks**: Are there hidden dependencies, integration risks, or coupling concerns?
> - **Missing edge cases**: Are there acceptance criteria details that the plan doesn't address?
> - **Scope drift**: Does the plan include work not explicitly required by the spec?
> - **Incomplete approach**: Are there steps in the approach that are too vague or depend on details discovered during implementation?
>
> **Test Plan deep review is delegated to `agent-tester`** (running in parallel). You may flag Test Plan concerns only if they intersect with architecture (e.g., a row reveals a coupling problem); coverage, mocking strategy, and behavior framing are the tester's domain.
>
> For each concern, classify it:
>
> - **`[CRITICAL]`** — The plan would lead to incorrect or incomplete implementation. Must be revised.
> - **`[SUGGESTION]`** — Would improve the plan but the current version is workable.
>
> If the plan is sound, say so.

**In the same message**, launch `agent-tester` (via the Agent tool with `subagent_type: "agent-tester"`, `model: "sonnet"`) with:

> Review the **Test Plan** section of the following implementation plan for issue `$ISSUE_ID`. Your job is narrow: validate that the Test Plan describes the right behaviors at the right level for TDD execution. Do NOT critique the broader architecture (the challenger covers that).
>
> **Original spec/issue:** @ISSUE
> **Resolved requirements:** <paste the analyst's post-debate analysis>
> **Architect's plan (full):** <paste full architect's plan>
>
> Apply the rules in `.claude/rules/tdd.md` and `.claude/rules/quality-standards.md`. Focus on:
>
> - **Behavior framing**: Does each Test Plan row describe an observable behavior through the public interface (WHAT), not an implementation step (HOW)?
> - **Coverage gaps**: Are critical acceptance criteria covered by at least one row? Are critical paths (auth, data mutations, payments) covered with priority?
> - **Edge case coverage**: Are realistic error states, boundary conditions, and concurrency cases represented where applicable?
> - **Mocking strategy**: Does the plan implicitly or explicitly suggest mocking internal collaborators? Are mocks scoped to system boundaries only?
> - **Test ordering**: Are rows ordered by priority (critical paths first, edge cases later)? Will this ordering support meaningful vertical slices?
> - **Speculative tests**: Are any rows testing imagined or hypothetical behavior not grounded in the spec?
>
> For each concern, classify it:
>
> - **`[CRITICAL]`** — The Test Plan would lead to weak coverage, implementation-detail tests, or untestable behaviors. Must be revised.
> - **`[SUGGESTION]`** — Would improve the Test Plan but the current version is workable.
>
> If the Test Plan is sound, say so. Return your findings as a focused review (not a full plan rewrite — the architect owns the plan).

**If the analyst's P0 Security Relevance flag is `Yes`**, in the same parallel message also launch `agent-security` using the **P1 — Architectural Security Review** prompt from `.claude/references/plan-debate-prompts.md`. Bind:
- `{SUBJECT_LABEL}` → `issue $ISSUE_ID`
- `{ORIGINAL_INPUT_LABEL}` → `Original spec/issue`
- `{ORIGINAL_INPUT}` → raw issue content from `get_issue`
- `{REQUIREMENTS_BLOCK}` → `**Resolved requirements:** <paste analyst's post-debate analysis>`
- `{ARCHITECTS_PLAN}` → full architect's plan from Step 5c

**If the security flag is `No`**, skip launching `agent-security`. The analyst determined this work does not touch the security surface.

**If the analyst's P0 Design Relevance flag is `Yes`**, in the same parallel message also launch `agent-designer` in **Mode A — Design Blueprint** using the **P1 — Design Blueprint (Mode A)** prompt from `.claude/references/plan-debate-prompts.md`. Bind the same variables as the security prompt above, plus `{MOCKUP_SOURCES}` → the analyst's P0 Design Relevance mockup-source list (Figma URLs, HTML paths, image attachment IDs).

**If the design flag is `No`**, skip launching `agent-designer`. The analyst determined this work has no mockup or visual surface to translate.

Wait for **all launched reviewers** (challenger + tester, plus `agent-security` if the security flag was Yes, plus `agent-designer` if the design flag was Yes) to complete. Merge their findings into a single CRITICAL/SUGGESTION pool — items from any agent count equally. If `agent-designer` returned a `Design Blueprint — SKIPPED` report, apply the Designer-Skipped Handling rule from `.claude/references/plan-debate-prompts.md` (do not merge; surface three options to the user) before proceeding.

**If none of the launched reviewers raised `[CRITICAL]` items** (only `[SUGGESTION]` or none), skip Round 2 — the plan is solid (regardless of lane).

**Determine debate cap from the analyst's lane (OD-5 gradient, carried forward from Step 5b):** debates are **skipped entirely** on `Trivial` and `Standard`. On the full lane, `Deep` = 1 round (no Round 2; if CRITICAL persists, escalate both views to the user), `Comprehensive`/`Maximum` = 2 rounds.

**Comprehensive / Maximum lanes — If the combined pool contains `[CRITICAL]` items — Round 2 — Architect responds:**

Launch `agent-architect` (via the Agent tool with `subagent_type: "agent-architect"`, `model: "opus"`) with:

> The challenger, tester, and (if run) security reviewer and designer reviewed your implementation plan for issue `$ISSUE_ID` and raised the following concerns:
>
> **Challenger's review (architecture):** <paste challenger output>
> **Tester's review (Test Plan):** <paste tester output>
> **Security's review (architectural security):** <paste security output, or "Not run — P0 Security Relevance was No">
> **Designer's Design Blueprint + concerns (mockup-to-stack):** <paste designer output, or "Not run — P0 Design Relevance was No">
>
> **Your original plan:** <paste architect's original output>
> **Original spec/issue:** @ISSUE
>
> For each item from any reviewer:
>
> - **`[CRITICAL]`** items: Re-examine your approach. If the reviewer is right, revise the plan (architecture, Test Plan, security posture, and/or how the Design Blueprint integrates with the plan). If you stand by your approach, explain why with specific references to the spec and architecture.
> - **`[SUGGESTION]`** items: Incorporate if they improve the plan, or explain why you chose not to.
>
> Produce the **updated plan** (using the same template format) with all corrections applied. At the end, include a **Debate Resolution** section:
>
> | #   | Source     | Concern                                       | Resolution                                          |
> | --- | ---------- | --------------------------------------------- | --------------------------------------------------- |
> | 1   | Challenger | "Plan is over-engineered for this scope"      | Accepted — simplified approach to use existing API  |
> | 2   | Tester     | "Test Plan row 2 tests HOW not WHAT"          | Accepted — reworded behavior in terms of public API |
> | 3   | Security   | "Auth flow exposes session token in URL"      | Accepted — switched to httpOnly cookie              |

Wait for the architect to complete. The updated plan (post-debate) becomes the authoritative version.

**Comprehensive / Maximum lanes: Max 2 rounds.** If critical disagreements persist after Round 2, present all perspectives (architect, challenger, tester, security when run, designer when run) to the user and let them decide which approach is correct.

**Deep lane — 1 round max (no Round 2):**

If the combined pool contains `[CRITICAL]` items, escalate immediately:

> **Debate escalation (Deep lane):** The challenger, tester, and/or security reviewer and/or designer raised CRITICAL concerns about the plan. Because this ticket is on the Deep lane (1 debate round max), the architect does not get a response round. All perspectives are presented for your decision.
>
> **Architect's plan:** <paste architect's plan>
> **Challenger's CRITICAL concerns:** <paste only CRITICAL items from challenger, or "None">
> **Tester's CRITICAL concerns (Test Plan):** <paste only CRITICAL items from tester, or "None">
> **Security's CRITICAL concerns (architectural security):** <paste only CRITICAL items from security, or "Not run / None">
> **Designer's CRITICAL concerns (Design Blueprint):** <paste only CRITICAL items from designer, or "Not run / None">
>
> Options:
> 1. Accept the architect's plan (proceed as-is)
> 2. Accept the critique (architect must revise)
> 3. Reclassify upward to the full lane (Deep+) (run Round 2 — architect responds to combined critique)

Wait for the user's decision. If the user chooses option 3, run Round 2 as for the Comprehensive/Maximum lanes above. Treat the ticket as on the full lane (Deep+) for all subsequent debate passes.

#### 5d. Show Plan
Display the finalized implementation plan (from 5c after debate resolution) using the structured format shown above.

- **If blockers were identified during planning** (missing requirements, permission gaps, architectural dependencies not in spec):
  - Create a `### Blockers Identified` section in the plan listing each blocker
  - Use the compact prompt from `.claude/rules/scope-discovery-protocol.md`
  - Ask the developer to approve creating tickets for each blocker
  - Do NOT proceed to implementation until blockers are resolved
  - Document all blocker decisions in the plan
  
- Present the plan (including any Blockers Identified section) and ask: **"Approve this plan, request changes, or skip this issue?"**
- **If the user requests changes**: Update the plan sections in place to reflect the requested changes. Record the iteration (number, what was requested, what changed). Re-display the full updated plan and ask again for approval.
- **If the user approves**: Finalize the plan. (The full plan template is defined once in Step 5c — do **not** re-inline it here.) If any iterations occurred, append the following Iteration History section to the plan:

  ```markdown
  ### Iteration History
  | # | Requested Change | Summary of Update |
  |---|-----------------|-------------------|
  | 1 | "Move validation logic to a separate file" | Extracted validation to `validators.py`, updated Files to Modify |
  | 2 | "Also add error logging" | Added logging calls to Approach, added `logger.py` to Files to Modify |
  ```

  If zero iterations occurred, do NOT include an Iteration History section — post the plan as-is.
- **If the user skips**: Skip this issue. If status was already set to "In Progress" (Step 5a), delegate to `agent-linear`: "Update issue `<ISSUE-ID>` status to **`Ready for AI`** (skip-revert; backward transition is intentional). Apply graceful degradation." If `agent-linear` reports the revert failed, note it in the MCP failure log and inform the user:
  > Failed to revert [ISSUE-ID] status to "Ready for AI". Please update it manually in Linear.

#### 5e. Post Plan to Linear
Once user approves the plan:
- Delegate to `agent-linear`: "Post a comment on issue `<ISSUE-ID>` with the body below verbatim (this is the plan comment, including the Iteration History section if any iterations occurred). Apply graceful degradation.
  > Body:
  > <full plan markdown>"
- This ensures the plan and its evolution are visible to stakeholders directly in Linear
- **MCP Graceful Degradation**: If `agent-linear` reports the call failed, note the failure and continue with implementation. Add to the MCP failure log:
  > Failed to post plan comment to [ISSUE-ID]. Plan text: [provide the plan text so user can post manually]

#### 5e.5. Session Checkpoint

**Lane guard:** Deep / Comprehensive / Maximum only. **Trivial** and **Standard** skip this step entirely and proceed directly to 5f in the current session.

P0 + P1 (analysis, architecture, and the multi-reviewer debate) are the heaviest context-burn passes. On Deep+ lanes, starting the TDD implementation pass (5f) in a **fresh session** keeps that pass in a clean context window — and lets the user drop to a lighter model for mechanical execution. This is a **recommended** checkpoint, not a hard stop.

1. **Persist the P1 handoff** to `.claude/checkpoints/<ISSUE-ID>.md` (gitignored — no commit, and the 0c uncommitted-changes check ignores it). Write the file with this structure:

   ```markdown
   # Session Checkpoint — <ISSUE-ID>

   **Resume entry point:** Step 5f (Implementation Pass).
   **Resume command:** `/winka-eng-implement-spec <ISSUE-ID>`
   **Lane:** <lane> · **Test maturity:** <level> · **Security Relevance:** <Yes/No> · **Design Relevance:** <Yes/No>

   ## Approved Plan
   <full @PLAN markdown — identical to the plan posted to Linear in 5e>

   ## Resolved Analysis
   <the analyst's post-debate @ANALYSIS>

   ## Acceptance Criteria (verbatim)
   <the issue's literal AC IDs and text, so P3 traceability needs no re-fetch>

   ## Design Blueprint
   <!-- ONLY if Design Relevance = Yes: agent-designer Mode A output (sections 1–10) verbatim. Omit this section entirely if Design Relevance = No. -->

   ## Mockup Sources
   <!-- ONLY if Design Relevance = Yes: the analyst's mockup source list (Figma URLs, HTML paths, image attachment IDs). Omit if Design Relevance = No. -->

   ## Resume reminders
   - Apply the TDD rules in `.claude/rules/tdd.md` (RED→GREEN per Test Plan row; the Trivial-lane exemption does not apply on Deep+).
   - P3 reviewers to launch in 5g: `agent-code-quality-reviewer` + `agent-tester`<!-- + `agent-security` if Security Relevance = Yes --><!-- + `agent-designer` Mode B if Design Relevance = Yes -->.
   ```

2. **Recommend the handoff** to the user. Keep the **session-close** step generic (do NOT name any specific close command — the template does not own one); the **resume** step uses this skill's own command, which is fine. Phrase it as a **strong** recommendation on **Comprehensive/Maximum** (heaviest context burn) and a normal recommendation on **Deep**:

   > **P1 complete and checkpointed** (`.claude/checkpoints/<ISSUE-ID>.md`). This is a **<lane>** lane — starting implementation (P2) in a **fresh session** keeps the TDD pass in a clean context window and lets you drop to a lighter model.<!-- On Comprehensive/Maximum, append: " The planning passes burned the most context on this lane, so a fresh session is strongly recommended." -->
   >
   > **Recommended:** close this session, then paste this into the fresh session to resume:
   >
   > ```
   > /winka-eng-implement-spec <ISSUE-ID>
   > ```
   >
   > It detects the checkpoint and resumes directly at the implementation pass — no re-analysis. Or reply **`continue`** to proceed in this session now.

3. **If the user replies `continue`** (or otherwise indicates they want to proceed now): continue to Step 5f in this session. **If the session is closed instead:** the next run of this skill resumes via Step 1.5 (Resume Check).

#### 5f. Implementation Pass

**Lane guard (Trivial):** no new behavior — apply the mechanical change directly; no test-first cycle (OD-4). All other lanes run the full TDD cycle.

Launch a general-purpose agent (via the Agent tool, with `subagent_type: "general-purpose"`) with:
- The approved implementation plan for THIS issue (from Step 5d), **including the Test Plan section**
- **If the P0 Design Relevance flag was Yes**, also include the Design Blueprint produced by `agent-designer` in Step 5c.1 (sections 1–10 verbatim). The implementer follows the Component Mapping, Design Token Mapping, Implementation Guidance, and Accessibility Contract sections directly. Apply the precedence rule from `.claude/agents/agent-designer.md` (Mode A Constraints) if plan and Blueprint conflict; surface unresolvable conflicts as blockers.
- The Linear issue acceptance criteria
- All project conventions from `CLAUDE.md` and `.claude/rules/`
- The TDD rules from `.claude/rules/tdd.md` (reference verbatim)
- Any resource content retrieved in Step 2 (attachments, documents, images)
- Clear instructions:

  **Test-Driven Development Cycle:**
  
  For each behavior in the Test Plan (in order):
  
  1. **RED** — Write ONE failing test for this behavior:
     - Test describes observable behavior through the public interface (WHAT, not HOW)
     - Uses public API only — no mocking of internal collaborators
     - Run the test — confirm it fails
     - For compiled languages (e.g. .NET), if the test references types/methods that do not yet
       exist, first write a **minimal compiling stub** (e.g. `throw new NotImplementedException();`)
       so the test **compiles and fails on its assertion**, not on a compile error. That stub is RED
       scaffolding — real logic still goes in GREEN.
     - **Capture the failing-test output** (the assertion-failure text) verbatim for the handoff.
  2. **GREEN** — Write minimal code to make the test pass:
     - Only implement what this test requires
     - No speculative features
     - Run the test — confirm it passes
  3. **Repeat** — Move to the next behavior
  
  **Rules:**
  - **One RED→GREEN cycle per Test Plan row** — do not write all tests before implementing. The
    only exception is an *inseparable pair* driven by a single indivisible code change (e.g. the
    found / not-found branches of one lookup): write both tests RED-first together, then GREEN.
    Cap at ≤2–3 assertions, same unit, adjacent Test Plan rows. This is "one behavior, two
    assertions," not bulk test-first.
  - Tests must use public interfaces only — no mock of internal collaborators, no private method testing
  - Mock only at system boundaries (external APIs, DB, time, filesystem) per `.claude/rules/tdd.md`
  - Never refactor while RED — get GREEN first, then clean up
  
  **After all behaviors pass:**
  - Refactor: extract duplication, deepen modules, clean up
  - Run the full test suite to confirm all tests still pass
  
  **Then:**
  - Lint and Format: After implementation, detect and run the project's linter and formatter:
    1. Detect from config files (`package.json` scripts for `lint`/`format`, `pyproject.toml` for ruff/black, `.eslintrc*`, `biome.json`, `.prettierrc*`, `rustfmt.toml`, `.golangci.yml`, etc.)
    2. Run the formatter first (e.g., `npm run format`, `ruff format .`, `go fmt ./...`) to auto-fix formatting
    3. Run the linter (e.g., `npm run lint`, `ruff check .`, `golangci-lint run`) to check for remaining issues
    4. If the linter reports errors, fix them before proceeding
    5. If no linter/formatter is configured, skip this step silently
  - **Insert AC traceability markers**: at each location that implements an acceptance criterion, insert a one-line marker comment `// AC-<id>: <short summary>` using the issue's **literal** AC ID (e.g. `// AC-3:` — match the issue exactly, do not zero-pad) in the project's comment syntax. These markers feed the P3 traceability index.
  - Update documentation if behavior changed
  - Follow project naming and code standards
  - Produce a handoff summary (per `.claude/rules/agent-system.md`) listing decisions made, files modified, constraints discovered, and open questions, and a **`RED Evidence` section**: for each Test Plan row, the captured assertion-failure output from its RED phase (an assertion failure, not a compile error).

Wait for the executioner to complete and return a handoff summary.

#### 5g. Review Pass

**Lane guard:** all lanes run code-quality. **Trivial:** code-quality only. **Standard:** code-quality + tester. **Deep+:** code-quality + tester + [security-diff if Security=Yes] + [designer Mode B if Design=Yes].

Launch `agent-code-quality-reviewer` and `agent-tester` **in parallel** (single message, concurrent `Agent` tool calls). The code-quality reviewer covers the broad review dimensions; the tester focuses narrowly on TDD compliance. If the analyst's P0 Design Relevance flag was **Yes**, add `agent-designer` (Mode B — Design Verification) as a concurrent reviewer in the same message. If the analyst's P0 Security Relevance flag was **Yes**, add `agent-security` (P3 diff review) as a concurrent reviewer in the same message.

Launch `agent-code-quality-reviewer` (via the Agent tool with `subagent_type: "agent-code-quality-reviewer"`, `model: "sonnet"`) with:
- The executioner's handoff summary (verbatim)
- The approved plan from Step 5d, **including the Test Plan section**
- The Linear issue acceptance criteria
- Instructions to verify:
  - The implementation correctly fulfills all acceptance criteria
  - Code quality, correctness, and convention compliance are maintained
  - The changes align with the project rules and practices
  - No scope creep beyond what the issue requested
  - **Do not duplicate the tester's TDD audit** — the tester (in parallel) owns TDD compliance. Flag obvious test-related issues you encounter, but defer detailed TDD verification to the tester.
  - **If P0 Design Relevance flag was Yes, also do not duplicate the designer's Mode B verification** — the designer (in parallel) owns mockup-to-implementation comparison (component identity, design tokens, visual states, accessibility). Flag obvious visual or a11y issues you encounter, but defer mockup-match verdicts to the designer.

**In the same message**, launch `agent-tester` using the **P3 — TDD Compliance Audit** prompt from `.claude/references/plan-debate-prompts.md`. Bind:
- `{SUBJECT_LABEL}` → `issue $ISSUE_ID`
- `{HANDOFF_SUMMARY}` → executioner's handoff summary from Step 5f
- `{PLAN_SECTION_REF}` → the approved plan from Step 5d
- `{ORIGINAL_INPUT_LABEL}` → `Acceptance criteria`
- `{ORIGINAL_INPUT}` → the acceptance criteria from the Linear issue

**If the analyst's P0 Design Relevance flag is `Yes`**, in the same parallel message also launch `agent-designer` in **Mode B — Design Verification** using the **P3 — Design Verification (Mode B)** prompt from `.claude/references/plan-debate-prompts.md`. Bind:
- `{SUBJECT_LABEL}` → `issue $ISSUE_ID`
- `{P1_DESIGN_BLUEPRINT_SOURCE}` → `Step 5c.1`
- `{MOCKUP_SOURCES}` → the analyst's P0 Design Relevance mockup-source list
- `{HANDOFF_SUMMARY}` → executioner's handoff summary from Step 5f

**If the design flag is `No`**, skip launching `agent-designer`. The analyst determined this work has no mockup or visual surface to verify.

**If the analyst's P0 Security Relevance flag is `Yes`**, in the same parallel message also launch `agent-security` (via the Agent tool with `subagent_type: "agent-security"`, `model: "sonnet"`) with:

> Review the **implemented diff** for issue `$ISSUE_ID` for security vulnerabilities (P3 code review).
> You run in parallel with the other reviewers — do not duplicate their dimensions.
>
> **Executioner's handoff summary:** @HANDOFF
> **Approved plan:** @PLAN
> **Acceptance criteria:** @ISSUE (AC section)
>
> Inspect the diff for: injection, broken authentication/authorization, secrets committed to code,
> missing/weak input validation, insecure deserialization, sensitive-data exposure, and
> security-header/CORS regressions. Apply the severity scale in `.claude/rules/quality-standards.md`.
> For pool merging, treat **CRITICAL/HIGH as `[CRITICAL]`** and **MEDIUM/LOW as `[MAJOR]`**.
>
> Return a focused security report. Do not critique non-security code quality.

**If the security flag is `No`**, skip launching `agent-security` in P3.

Wait for **all launched reviewers** (code-quality + tester, plus `agent-designer` if Design=Yes, plus `agent-security` if Security=Yes) to complete. Merge their findings into a single CRITICAL/MAJOR/MINOR pool — items from any agent count equally.

**If the combined pool contains CRITICAL issues:**
- Send **all reviewers' findings** back to the executioner with instructions to fix
- After executioner fixes, re-launch all parallel reviewers (the ones that found CRITICAL items) for re-review
- Maximum **2 iterations** of this loop (shared cap across all parallel reviewers)
- If CRITICAL issues persist after 2 iterations, report them to the user and stop

**Traceability (AC → code → test).** Lane-aware: **Deep+** generates the full doc; **Standard** produces the inline coverage table only (no separate doc); **Trivial** skips entirely (no new behavior, no ACs to cover). Runs in two steps — deterministic assembly first, then LLM adjudication (keeps table-building off the LLM):

**Step 1 — Deterministic assembly (no agent).** Build the raw AC→file→test map mechanically and write it to `docs/traceability-<ISSUE-ID>.md` (Deep+) or hold it inline (Standard).

> **Reference implementation (bash 4+) — adapt to your shell.** The snippet below uses `mapfile`, process substitution, and `grep -rnoE`, which are not available on Windows/PowerShell or POSIX `sh`. It illustrates the mechanical assembly; translate it to the project's shell, or use the reviewer-reads-diff fallback noted after the block (co-equal primary for non-bash projects).

```bash
ISSUE_ID="<ISSUE-ID>"
# Files implemented for this issue — read the WORKING TREE: 5g runs BEFORE the 5h commit,
# so the changes are still uncommitted (do NOT use `git show HEAD` — that is the prior commit):
mapfile -t CHANGED < <(git diff --name-only HEAD; git ls-files --others --exclude-standard)
# 1. AC markers across changed files — match any comment leader, capture the AC ID:
grep -rnoE "AC-[A-Za-z0-9._-]+:" "${CHANGED[@]}" 2>/dev/null     # -> file:line:AC-<id>:
# 2. Test files among the changed set (adapt the pattern to the project's test convention):
printf '%s\n' "${CHANGED[@]}" | grep -iE '(\.|_|/)(test|spec)s?(\.|/)|/tests?/|__tests__'
# 3. Assemble: for each AC ID, list implementing file(s) + covering test file(s); emit two gap
#    lists — markers-without-tests and ACs-without-markers (compare the marker set against the
#    issue's full AC-ID list from the plan's Acceptance Criteria Coverage).
```

Write the result as a table (`AC-<id> | implementing file(s) | covering test(s)`) plus the two gap lists into `docs/traceability-<ISSUE-ID>.md` for Deep+; for Standard, keep the same table inline for Step 5i. If wiring the Bash assembly proves impractical for the project's layout, fall back to having the P3 reviewer generate the same table by reading the diff — do not block on the Bash form.

**Step 2 — LLM adjudication (judgment only).** Hand the assembled table to `agent-code-quality-reviewer` (the P3 reviewer already in context) to rule **only on coverage quality**: for each AC, is the mapped test genuinely exercising that AC's behavior through the public interface, or is the marker on an unrelated line / the test a non-covering stub? Any AC with **no marker, no covering test, or a non-covering test** is a **CRITICAL** gap → feed it into the same P3 fix loop (shared 2-iteration cap). Do not re-derive the table — only adjudicate it.

#### 5h. Auto-Commit
After all passes complete and all tests pass, auto-commit the changes for this issue:

1. Run `git add -A` to stage all changes
2. Construct a commit message following the Conventional Commits format defined in `.claude/rules/git-conventions.md`:
   - **Type**: Infer from the issue — `feat` for new features, `fix` for bug fixes, `refactor` for restructuring, etc.
   - **Scope**: Infer from the primary area of changed files (e.g., `auth`, `api`, `ui`)
   - **Subject**: Concise, imperative description derived from the issue title (max 50 chars)
   - **Body**: Brief explanation of what was implemented and why
   - **Footer**: `Refs: <ISSUE-ID>`
3. Display the commit message to the user
4. Execute the commit using a heredoc (no approval needed — this is an auto-commit exemption per `.claude/rules/git-conventions.md` No Auto-Commit):
   ```bash
   git commit -m "$(cat <<'EOF'
   <full commit message>
   EOF
   )"
   ```
5. Run `git log -1 --oneline` to confirm the commit was created
6. Display: **`Committed: <short-hash> <subject line>`**

#### 5i. Post Implementation to Linear

After the commit is confirmed and the short hash is known, delegate to `agent-linear`: "Post a comment on issue `<ISSUE-ID>` with the body below verbatim (this is the implementation comment). Apply graceful degradation."

The body to send (verbatim):

```markdown
## Implementation for ISSUE-ID

### Issue

| Issue    | Title | Status | Commit   |
| -------- | ----- | ------ | -------- |
| ISSUE-ID | Title | Done   | `<hash>` |

### Branch

`<branchName>`

### Files Modified

- `path/to/file.ext` — what was changed
- `path/to/new-file.ext` — new, purpose
<!-- List every file actually touched in the commit -->

### Acceptance Criteria Coverage

| AC | Covered? | Covering test(s) |
|----|----------|------------------|
| AC-<id> | ✅ / ❌ | `path/to/test` |
<!-- Reflect the P3 traceability result (Step 5g). Use the issue's literal AC IDs. Every AC must be ✅ with a covering test before the issue is Done; any ❌ is a CRITICAL gap that should have blocked in 5g. -->

### Reviewer Verdict

[CRITICAL finding/issue if any, or: No critical issues found]

### Iteration History

<!-- Reference the plan comment's Iteration History rather than duplicating it: if iterations occurred during plan approval, write a single line pointing to the plan comment (e.g. "See the Iteration History in the plan comment above (N iterations)."). Do NOT re-paste the table. EXCEPTION — if the plan comment failed to post (MCP degradation in Step 5e), inline the full Iteration History table verbatim here so the record is not lost. If the plan had zero iterations, omit this section entirely. -->

### Deviations from Plan

<!-- Only include if the final implementation differs from the approved plan (e.g., a file was renamed, an AC was handled differently). Otherwise omit. -->

- None.
```

**Behavioral rules:**

- This step (5i) runs **only after** `git commit` succeeds and `git log -1 --oneline` has confirmed the hash — the commit hash is required in the comment.
- The **Iteration History** lives canonically in the plan comment (Step 5e). The implementation comment **references** it (a single pointer line) rather than duplicating the table — except when the plan comment failed to post (MCP degradation in Step 5e), in which case inline the full table here so the record survives. If zero iterations occurred during plan approval, omit the section in both comments.
- **MCP Graceful Degradation**: If `agent-linear` reports the post failed, note the failure and continue to Step 5j — a failed implementation comment must not block subsequent issues. Add to the MCP failure log:
  > Failed to post implementation comment to [ISSUE-ID]. Implementation summary: [provide the markdown so user can post manually]
- **Checkpoint cleanup**: if a session checkpoint exists at `.claude/checkpoints/<ISSUE-ID>.md` (from Step 5e.5), delete it now — the issue is implemented and committed, so the resume artifact is no longer needed. It is local/gitignored, so removal is safe and requires no commit.

#### 5j. Brief Status
- Confirm implementation is complete for the issue (including review pass)
- Summarize the reviewer verdict

### 6. Final Summary & Suggest Next Steps
- Confirm the issue has been implemented and committed
- Tell the user to review the commit and then run `/winka-eng-create-pr` with the Linear issue URL to push and open a PR

### 7. MCP Failure Summary
If any Linear MCP calls failed at any point during execution (Steps 2, 5a, 5b.2, 5d-skip revert, 5e, 5i), display a consolidated summary at the end:

> **Linear actions skipped due to MCP errors:**
> - [Action on ISSUE-ID]: [What to do manually]
>
> **Next steps:** Complete these actions manually in Linear.

If no MCP calls failed, skip this step entirely.

## Agent Execution Pattern

This skill uses **ad-hoc agent invocation**—each agent is launched via the `Agent` tool (not team-based via `TeamCreate`/`SendMessage`). The orchestrator (main conversation) holds all context and passes it explicitly to each agent per pass.

### Agent Invocations (per issue)

| Pass | Agent Type | Model | Invocation |
|------|-----------|-------|-----------|
| Pass 0: Analysis | `agent-analyst` | `opus` | Via `Agent` tool with full issue context |
| P0: Analysis debate | `agent-challenger` | `opus` | Via `Agent` tool with analyst output |
| P0: Question resolution | `agent-architect` | `opus` | Via `Agent` tool with open questions |
| Pass 1: Planning | `agent-architect` | `opus` | Via `Agent` tool with resolved requirements |
| P1: Plan debate (architecture) | `agent-challenger` | `opus` | Via `Agent` tool with architect's plan (parallel with tester [+ security if flagged]) |
| P1: Test Plan review | `agent-tester` | `sonnet` | Via `Agent` tool with architect's plan (parallel with challenger [+ security if flagged]) |
| P1: Architectural security review | `agent-security` | `sonnet` | Via `Agent` tool with architect's plan (parallel with challenger + tester, **conditional on P0 Security Relevance flag = Yes**) |
| P1: Design Blueprint (Mode A) | `agent-designer` | `opus` | Via `Agent` tool with architect's plan + mockup sources (parallel with challenger + tester [+ security], **conditional on P0 Design Relevance flag = Yes**) |
| Pass 2: Implementation | `general-purpose` | (default) | Via `Agent` tool with approved plan + Design Blueprint (if applicable) |
| Pass 3: Code quality review | `agent-code-quality-reviewer` | `sonnet` | Via `Agent` tool with implementation output (parallel with tester [+ designer if flagged]) |
| Pass 3: TDD compliance audit | `agent-tester` | `sonnet` | Via `Agent` tool with implementation output (parallel with code-quality-reviewer [+ designer if flagged]) |
| P3: Design Verification (Mode B) | `agent-designer` | `opus` | Via `Agent` tool with implementation + Design Blueprint (parallel with code-quality + tester, **conditional on P0 Design Relevance flag = Yes**) |
| P3: Security diff review | `agent-security` | `sonnet` | Via `Agent` tool with implemented diff + handoff + plan (parallel with code-quality + tester, **conditional on P0 Security Relevance flag = Yes**) |
| Cross-cutting: Linear ops (ad-hoc) | `agent-linear` | `haiku` | Via `Agent` tool for connectivity check (Step 0d), compound issue+resources fetch (Step 2), status transitions (Steps 5a, 5d skip), Refinement dedup + create + recurrence (Step 5b.2), plan comment (Step 5e), implementation comment (Step 5i). Skill supplies all inputs (status names, comment bodies, dedup parameters, candidate-resolution choices) verbatim |

### Execution Flow (per issue)

```
Orchestrator (issue context)
  → agent-analyst (Pass 0: full issue analysis + lane classification + Security Relevance + Design Relevance flags)
  → [Lane Router (5b.3): select lane, announce, size todos]
  → [Deep+ only] agent-challenger (P0: debate analyst's findings)  [Trivial/Standard skip the debate]
  → [IF Comprehensive/Maximum + CRITICAL: agent-analyst Round 2 response]
  → [IF Deep + CRITICAL: escalate to user, allow reclassify-upward to full lane (Deep+)]
  → agent-architect (P0: resolve self-resolvable questions)
  → [user input for product decisions & out-of-scope items]
  → agent-architect (Pass 1: confirm lane + create implementation plan)  [Trivial = lightweight summary only]
  → [Deep+ only] PARALLEL: agent-challenger (P1: debate architecture) + agent-tester (P1: review Test Plan)  [Trivial/Standard skip the P1 debate]
              [+ agent-security (P1: architectural security review) IF P0 Security Relevance = Yes]
              [+ agent-designer (P1 Mode A: Design Blueprint) IF P0 Design Relevance = Yes]
  → [IF Comprehensive/Maximum + CRITICAL (any reviewer): agent-architect Round 2 responds to all]
  → [IF Deep + CRITICAL (any reviewer): escalate to user with all views, allow reclassify-upward to full lane (Deep+)]
  → [user approves plan and any requested changes]
  → general-purpose (Pass 2: implement approved plan + Design Blueprint if applicable)
  → PARALLEL: agent-code-quality-reviewer (P3: review) + agent-tester (P3: TDD compliance audit)
              [+ agent-designer (P3 Mode B: Design Verification) IF P0 Design Relevance = Yes]
              [+ agent-security (P3: diff security review) IF P0 Security Relevance = Yes]
  ↺ [merged fix loop — if any reviewer raised CRITICAL, executioner fixes, then re-run the raisers; max 2 iterations shared]
  → [auto-commit, post to Linear, move to next issue]
```

### Context Passing

The orchestrator is responsible for accumulating and passing context forward. Each agent launch includes:
- All relevant prior agent outputs (verbatim where needed)
- The issue details, plan, and approved requirements
- Project conventions and rules
- Resources and attachments retrieved earlier

## Important Notes

- Do NOT proceed without user approval of the plan
- Only implement what the Linear issue explicitly requests — no scope creep
- Ensure all tests pass before considering the implementation complete
- If requirements are ambiguous, ask for clarification before showing plan (or during analysis/debate)
- **Lane routing**: The analyst classifies the ticket on the unified five-rung lane scale (Trivial/Standard/Deep/Comprehensive/Maximum) in P0; the Lane Router (Step 5b.3) selects the path and announces what runs. Security Relevance = Yes OR Design Relevance = Yes forces the floor to Deep. The lane governs the debate cap (OD-5: skipped on Trivial/Standard; Deep = 1 round; Comprehensive/Maximum = 2 rounds), the architect's prep ladder, and lane-sized todos.
- **Analysis phase**: Includes spec decomposition (agent-analyst with lane classification), analysis debate (analyst ↔ challenger, OD-5 gradient: skipped on Trivial/Standard, Deep = 1, Comprehensive/Maximum = 2), question resolution (agent-architect), and out-of-scope findings escalation to user (Steps 5b–5b.2)
- **Planning phase**: Agent-architect confirms the analyst's lane and creates an implementation plan (Step 5c), followed (on Deep+ lanes) by parallel critique in Step 5c.1 — `agent-challenger` debates architecture, `agent-tester` reviews the Test Plan, (when the analyst's P0 Security Relevance flag is `Yes`) `agent-security` reviews architectural threat surface, and (when the P0 Design Relevance flag is `Yes`) `agent-designer` produces a Mode A Design Blueprint. Their findings merge into one CRITICAL/SUGGESTION pool (OD-5 gradient: Deep = 1, Comprehensive/Maximum = 2). Plan is stress-tested before user approval (Step 5d)
- **Plan iterations**: User can request changes to the plan before approving (Step 5d). Approved plans are posted to Linear (Step 5e) and include Iteration History section (if iterations occurred) for traceability
- **Implementation phase**: General-purpose agent implements the approved plan (Step 5f). Step 5g runs `agent-code-quality-reviewer` (broad dimensions), `agent-tester` (deep TDD compliance audit), and — when the P0 Design Relevance flag is `Yes` — `agent-designer` (Mode B mockup-match verification) and — when the P0 Security Relevance flag is `Yes` — `agent-security` (P3 diff security review) in parallel; CRITICAL findings from any reviewer merge into one fix loop with a shared cap of 2 iterations.
- **Session checkpoint (Deep+)**: On Deep/Comprehensive/Maximum lanes, after the plan is posted to Linear (5e) the skill persists the P1 handoff to a gitignored `.claude/checkpoints/<ISSUE-ID>.md` and **recommends** (does not force) resuming implementation in a fresh session for a clean context window (Step 5e.5). Reply `continue` to proceed in-session; otherwise a re-run detects the checkpoint and resumes at P2 (Step 1.5). The checkpoint is deleted after the implementation comment posts (Step 5i). Trivial/Standard lanes skip the checkpoint. See the Handoff Protocol exception in `.claude/rules/agent-system.md`.
- **Implementation comments**: An implementation comment is posted to Linear after commit succeeds, with commit hash, AC coverage, reviewer verdict, and a reference to the plan comment's Iteration History (the table is inlined only if the plan comment failed to post)
- **Auto-commit**: The issue is automatically committed after implementation, lint/format, review, and tests pass. This is an exemption to the no-auto-commit rule (see `.claude/rules/git-conventions.md` No Auto-Commit).
- **Preflight checks**: The skill requires project initialization, `develop`/`staging` branches to exist, and a clean working tree (Step 0)
- **Progress tracking**: After preflight passes, the orchestrator initializes a `TodoWrite` task list (Step 0.5) mapping every step group to a todo and keeps it in sync as the workflow progresses — providing real-time visibility into all passes (P0–P3) for the user
- **Ad-hoc agents**: All agents (analyst, architect, code-quality-reviewer, tester, security, designer, challenger, general-purpose) are launched via the `Agent` tool per-pass. `agent-challenger` is used in P0 (analysis debate) and P1 (plan debate) only. Parallel reviewers in P1 (challenger + tester [+ security if flagged] [+ designer if flagged]) and P3 (code-quality-reviewer + tester [+ designer if flagged]) are launched in a single message with concurrent `Agent` tool calls. The orchestrator (main conversation) coordinates and passes context forward.
- **Status transitions**: Status is set to "In Progress" at the start of implementation (Step 5a). If the issue is skipped, status is reverted to "Ready for AI" (Step 5d).
- **MCP graceful degradation**: If Linear MCP fails mid-execution (during analysis or commenting), the skill continues and reports all skipped actions at the end
- **Out-of-scope refinement dedup**: Before creating a `[Refinement]` issue from an out-of-scope finding, the skill searches existing Triage `[Refinement]` issues in `LINEAR_SPEC_ANALYSTS_TEAM_ID` using a content-keyword search (Linear's `query` parameter, which matches title + description) filtered by `Refinement` label and `LINEAR_PRODUCT` (if set). On any candidate match the user is shown the candidates and asked to confirm; on confirmed match the skill appends a recurrence comment instead of creating a duplicate. If search fails, the skill falls back to creating a new refinement.
- **Debate max rounds**: Analysis debate (analyst ↔ challenger) and plan debate (architect ↔ challenger + tester [+ security when flagged]) are governed by the analyst's lane (OD-5 gradient) — `Trivial`/`Standard`: debate skipped entirely; `Deep`: max 1 round (escalate to user if CRITICAL from any reviewer, with option to reclassify upward to the full lane (Deep+)); `Comprehensive`/`Maximum`: max 2 rounds (architect's Round 2 response addresses CRITICAL findings from all reviewers). Implementation review (reviewer + tester ↔ executioner) is always capped at a shared 2 iterations regardless of lane.

## Issue
$ARGUMENTS
