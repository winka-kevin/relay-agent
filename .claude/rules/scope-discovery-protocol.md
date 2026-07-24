# Out-of-Scope Discovery Protocol

**Used by:** `/winka-eng-implement-spec`, `/winka-eng-implement-request` during analysis (Pass 0) and implementation (Pass 2)

The three out-of-scope touchpoints are **progressive discovery across lifecycle stages**, not three independent re-classifications: the **P0 analyst** classifies out-of-scope items from the spec text; the **P1 challenger debate** adversarially hunts for items the analyst *missed*; the **P2 implementer** surfaces boundaries only visible while writing code. Because the P1 challenger debate is lane-gated (OD-5: skipped on `Trivial`/`Standard`), on those lanes the analyst is the sole classifier — by design, not a gap.

## The Rule

When you encounter something not covered by the spec during implementation:

1. **Detect and classify** findings as `[OUT-OF-SCOPE]` — items not explicitly covered by the specification that would expand scope if addressed
2. **Present in structured format** — show what was found, which spec boundary sets the limit, and why it's out-of-scope
3. **Offer three explicit options** — (a) create a Refinement issue and skip, (b) include in scope, or (c) skip without issue
4. **Enforce mandatory guard** — if the user tries to delegate the decision ("just decide", "AI decide", etc.), refuse and re-offer the explicit options
5. **Continue either way** — move forward regardless of user choice

## Detection Criteria

An item is `[OUT-OF-SCOPE]` if:
- It is **not explicitly mentioned** in the specification
- Addressing it would **expand the scope** of the current work
- It crosses a **clear spec boundary** (e.g., "this spec covers authentication only, not authorization")
- It represents an **unrelated bug** or **enhancement** discovered during implementation

**Distinguish from `[MISSING SPEC]`**: Items that should have been covered by the spec (intentional gaps) are `[MISSING SPEC]` — these are blocking questions for the user. Items completely outside the spec's domain are `[OUT-OF-SCOPE]` — these get the three-option flow.

## Display Format

When presenting out-of-scope findings, use a structured table:

```markdown
**Out-of-Scope Findings for ISSUE-ID:**

The following items are **not covered by the specification**. They would expand scope if included in your implementation. No agent will make a decision on these — your explicit direction is required.

| #   | Finding                            | Spec Boundary                          | Why Out-of-Scope                                             |
| --- | ---------------------------------- | -------------------------------------- | ------------------------------------------------------------ |
| 1   | <what was found>                   | <which part of spec sets the boundary> | <explanation of why addressing this would expand scope>      |
| 2   | <another finding>                  | <spec boundary>                        | <explanation>                                                |

**For each finding, choose one of:**

| Option  | Action                               | What happens                                                                                                                         |
| ------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| **(a)** | **Create `Refinement` issue + skip** | A new Linear `Refinement` issue is created, linked to the parent. Item excluded from implementation.                                  |
| **(b)** | **Include in scope**                 | You explicitly confirm this should be addressed. Item added to requirements and passed back to implementation.                       |
| **(c)** | **Skip without issue**               | Excluded from implementation. No Linear issue created.                                                                                |

Respond with your choice per item (e.g., `1a, 2b, 3c`) or use `all-a` / `all-c` to batch.
```

## Refinement Issue Creation

The Refinement creation flow described below — including duplicate detection, recurrence comments, and graceful MCP-failure handling — is executed by `agent-linear` (the project's Linear utility/service agent). The calling skill delegates with the finding/spec-boundary/context payload, the search keywords, the parent issue ID, and the user's resolution choices; this section remains the canonical specification for the format and behavior. For the shared execution steps (dedup → create → recurrence), see `.claude/references/refinement-flow.md`.

When the user chooses **(a) Create Refinement issue + skip** for any finding:

1. **Create a Linear issue** with:
   - **Type**: `Refinement` (or the closest available type in your Linear workspace)
   - **Title**: `[Refinement] <concise description of the finding>`
   - **Team**: Assign to the team configured in `LINEAR_SPEC_ANALYSTS_TEAM_ID` environment variable (NOT the parent issue's team)
   - **Project**: The parent issue's project (so the refinement is grouped with the parent feature)
   - **Priority**: `4` (Low — refinements are not urgent)
   - **State**: `"Triage"` — if unavailable, fall back to the team's default open state
   - **Labels**: `["Refinement", <LINEAR_PRODUCT value from env>]` — omit the second label if `LINEAR_PRODUCT` is unset
   - **Description**:
     ```markdown
     **Parent feature:** <ISSUE-ID> — <parent title>
     **Found during:** Implementation analysis (`/winka-eng-implement-spec` or `/winka-eng-implement-request`)
     
     **Finding:**
     <detailed description of what was found>
     
     **Spec boundary crossed:**
     <which part of the spec sets the boundary and why addressing this would expand scope>
     
     **Context:**
     <relevant context from implementation that would help the spec author>
     ```

2. **Link to parent**: If the Linear issue creation supports relationships, link the refinement as a "related" or "subtask" to the parent issue.

3. **Report success**: After creation, tell the user:
   > Created Refinement issue [REFINEMENT-ID] linked to [PARENT-ID]. Item excluded from current scope.

4. **MCP Graceful Degradation**: If the issue creation fails, note the failure and provide the issue details so the user can create it manually:
   > Failed to create Refinement issue. Here are the details to create manually:
   > - **Title:** [Refinement] <description>
   > - **Description:** [full markdown]

## Mandatory Delegation Guard

**CRITICAL:** If the user responds with any variation that delegates the decision back to the agent — including:
- "just decide"
- "AI decide"
- "you decide"
- "you choose"
- "whatever you think"
- "up to you"
- "I don't know, just pick one"
- "dealer's choice"
- or any similar phrasing

**Do NOT comply.** Instead, respond:

```
I cannot make decisions on out-of-scope items — these findings fall outside the specification, 
so only a human can decide whether to track them, include them, or skip them.

If you'd like a quick resolution, you can batch them:

- **`all-a`** — Create `Refinement` Linear issues for all of them so your team can address them later
- **`all-c`** — Skip all of them without creating issues

Which would you prefer?
```

Then wait for an explicit choice (`all-a`, `all-c`, or per-item responses).

## Batch Processing

Users can respond with batch shortcuts for efficiency:

- **`all-a`** — Apply **(a) Create Refinement + skip** to all findings
- **`all-c`** — Apply **(c) Skip without issue** to all findings
- **`1a, 2b, 3c`** — Mix per-item responses

## Examples

### Missing Authorization Rules

```
**Out-of-Scope Findings for AUTH-42:**

The following items are **not covered by the specification**. They would expand scope if included. Your explicit direction is required.

| #   | Finding                          | Spec Boundary                      | Why Out-of-Scope                                      |
| --- | -------------------------------- | ---------------------------------- | ----------------------------------------------------- |
| 1   | Role-based access control (RBAC) | Spec covers authentication only    | Authorization rules are not defined in the spec       |

**For each finding, choose one of:**

| Option  | Action                               | What happens                                         |
| ------- | ------------------------------------ | ---------------------------------------------------- |
| **(a)** | **Create `Refinement` issue + skip** | Create LINEAR issue for RBAC design, exclude from now |
| **(b)** | **Include in scope**                 | Add RBAC to requirements and implement now            |
| **(c)** | **Skip without issue**               | Exclude from implementation, don't track             |

Respond with your choice: (a), (b), or (c)?
```

### Unrelated Bug

```
**Out-of-Scope Findings for CHECKOUT-85:**

| #   | Finding                      | Spec Boundary                    | Why Out-of-Scope                                                    |
| --- | ---------------------------- | -------------------------------- | ------------------------------------------------------------------- |
| 1   | Payment gateway error emails | Spec covers checkout UX only     | Email delivery system is out-of-scope for this checkout feature     |

Respond with your choice per item: (a), (b), or (c)?
```

### Enhancement Opportunity

```
**Out-of-Scope Findings for SEARCH-12:**

| #   | Finding                    | Spec Boundary                         | Why Out-of-Scope                                         |
| --- | -------------------------- | ------------------------------------- | -------------------------------------------------------- |
| 1   | Faceted filtering UI       | Spec defines basic search only        | Advanced filtering is a separate feature, not in spec    |

Respond: (a), (b), or (c)?
```

---

## Workflow Rules

1. **No overthinking** — Detect findings clearly and present them with minimal delay
2. **User control** — Every out-of-scope item requires explicit user direction
3. **No implicit decisions** — Agents never choose (a), (b), or (c) on their own; the user must decide
4. **Continue forward** — Regardless of user choice, proceed with the remaining implementation
5. **Atomic per-item decisions** — Each finding has an independent (a/b/c) choice; batch shortcuts are optional convenience
