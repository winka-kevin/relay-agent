# Plan Debate Prompts (Shared)

Reviewer-prompt templates shared between `/winka-eng-implement-spec` and `/winka-eng-implement-request`. Only prompts whose body is **identical across both skills** live here (P1 security, P1 designer Mode A, P3 tester, P3 designer Mode B). The P1 challenger and P1 tester prompts stay inline in each skill because their focus bullets differ.

## Variables

Skills resolve these placeholders before invoking each agent. The values differ between the two skills:

| Placeholder | implement-spec | implement-request |
|---|---|---|
| `{SUBJECT_LABEL}` | `issue $ISSUE_ID` | `the code review feedback` |
| `{ORIGINAL_INPUT_LABEL}` | `Original spec/issue` | `Original feedback from comments` |
| `{ORIGINAL_INPUT}` | raw issue content from `get_issue` | raw bodies of all collected review comments with their sources |
| `{REQUIREMENTS_BLOCK}` | a `**Resolved requirements:** <paste analyst's post-debate analysis>` line | omit |
| `{ARCHITECTS_PLAN}` | architect's full plan from Step 5c | architect's full plan from Step 6 |
| `{MOCKUP_SOURCES}` | analyst's P0 Design Relevance mockup-source list | analyst's P0 Design Relevance mockup-source list |
| `{P1_DESIGN_BLUEPRINT_SOURCE}` | `Step 5c.1` | `Step 6a` |
| `{PLAN_SECTION_REF}` | `the approved plan from Step 5d` | `the approved plan from Step 7` |
| `{HANDOFF_SUMMARY}` | executioner's handoff summary from Step 5f | executioner's handoff summary from Step 9a |

When `{REQUIREMENTS_BLOCK}` is included, place it as a standalone line between `{ORIGINAL_INPUT}` and `{ARCHITECTS_PLAN}`.

---

## P1 — Architectural Security Review

Launch via `Agent` with `subagent_type: "agent-security"`, `model: "sonnet"`. Skip entirely if P0 Security Relevance flag is **No**.

```
Review the implementation plan for {SUBJECT_LABEL} for **architectural security implications only** — not code (that's P3) and not test coverage (the tester covers Test Plan).

**{ORIGINAL_INPUT_LABEL}:** <paste {ORIGINAL_INPUT}>
{REQUIREMENTS_BLOCK}
**Architect's plan (full):** <paste {ARCHITECTS_PLAN}>

Focus on: threat surface introduced or changed by the design, trust boundaries, auth/authz model, input-validation strategy, sensitive-data handling, secrets management, and external-integration risks. Flag architectural decisions that are cheap to change now and expensive to retrofit later.

Apply the security severity scale from `.claude/rules/quality-standards.md`. For pool merging with the challenger/tester, treat **CRITICAL and HIGH findings as `[CRITICAL]`** and **MEDIUM/LOW as `[SUGGESTION]`**.

If the design is sound from a security perspective, say so. Return a focused review — do not rewrite the plan (the architect owns it).
```

---

## P1 — Design Blueprint (Mode A)

Launch via `Agent` with `subagent_type: "agent-designer"`, `model: "opus"`. Skip entirely if P0 Design Relevance flag is **No**.

```
Produce a **Design Blueprint** for {SUBJECT_LABEL} in Mode A (P1 Translator). You will run in parallel with `agent-challenger` and `agent-tester` (and `agent-security` if security-flagged). Do not critique the architecture or tests — those are owned by the other reviewers.

**{ORIGINAL_INPUT_LABEL}:** <paste {ORIGINAL_INPUT}>
{REQUIREMENTS_BLOCK}
**Architect's plan (full):** <paste {ARCHITECTS_PLAN}>
**Mockup sources detected by analyst (P0 Design Relevance section):** <paste {MOCKUP_SOURCES}>

Read the mockup(s) via the appropriate tools:
- **Figma**: use `mcp__claude_ai_Figma__*` tools to read frames/components/styles
- **HTML**: use the `Read` tool on the file path
- **Image attachments**: view them directly (you are multimodal)

Apply the rules in `.claude/agents/agent-designer.md` (Mode A section). Produce the full Design Blueprint output format (sections 1–10). Be specific: file paths, component imports, prop shapes, token names. The P2 implementer follows your blueprint verbatim.

Apply the designer severity scale from `.claude/rules/quality-standards.md`. For pool merging with the challenger/tester/security, treat **CRITICAL findings as `[CRITICAL]`** and **SUGGESTION as `[SUGGESTION]`**.

If the mockup cannot be faithfully implemented with the project's current stack (e.g., requires a missing primitive or token, or violates a project convention), flag it as `[CRITICAL]` in section 10 and explain — the orchestrator routes that conflict back to the user.

Return the Design Blueprint as a focused deliverable. Do not rewrite the architect's plan (the architect owns it; your blueprint augments it for the implementer).
```

### Designer-Skipped Handling

If `agent-designer` returns a `Design Blueprint — SKIPPED` report instead of a Blueprint (mockup sources unreadable), do **not** merge it into the pool. Pause and surface the situation to the user with the three options the designer listed:

1. Provide a readable mockup and re-run P1 designer
2. Treat Design Relevance as No for the rest of this orchestration (skip P3 Mode B too)
3. Abort the implementation

Wait for the user's decision before proceeding to Round 2 or the next pass.

---

## P3 — TDD Compliance Audit

Launch via `Agent` with `subagent_type: "agent-tester"`, `model: "sonnet"`. Runs in parallel with `agent-code-quality-reviewer` and (if design-flagged) `agent-designer` Mode B.

```
Audit TDD compliance for the implementation of {SUBJECT_LABEL}. Your scope is narrow: validate that the tests follow the rules in `.claude/rules/tdd.md`. The code-quality reviewer (running in parallel) covers everything else.

**Executioner's handoff summary:** <paste {HANDOFF_SUMMARY}>
**Approved plan (with Test Plan section):** <paste {PLAN_SECTION_REF} verbatim>
**{ORIGINAL_INPUT_LABEL}:** <paste {ORIGINAL_INPUT}>
**TDD rules:** <paste `.claude/rules/tdd.md` verbatim>

Verify each item against the actual test files written:

- [ ] Tests use **public interfaces only** — no mocking of internal collaborators, no private method testing
- [ ] Tests describe **behavior (WHAT)**, not implementation (HOW) — read each test and check that the assertions describe observable outcomes, not internal calls
- [ ] Each test would survive a refactor that doesn't change observable behavior — if you renamed an internal helper or restructured the module without changing the public API, would the test still pass?
- [ ] **Mocks appear only at system boundaries** (external APIs, DB, time, randomness, filesystem) — flag any mocked internal module/class
- [ ] **No speculative tests** — every test corresponds to a row in the approved Test Plan
- [ ] **RED phase respected** — tests were written before the code they cover (check commit history or handoff notes if available; if you cannot verify, mark as `[UNVERIFIED]` and explain)
- [ ] **Test naming** follows `should_[expected]_when_[condition]` (or the project's documented convention)

**Severity for TDD violations:**
- Implementation-detail test (mocks internal, tests call counts, verifies via external means, breaks on refactor): **CRITICAL**
- Test missing from Test Plan or untested behavior in Test Plan: **MAJOR**
- Naming convention or minor test-quality issue: **MINOR**

Return a focused TDD compliance report with severity-tagged findings. Do not critique code outside the test files.
```

---

## P3 — Design Verification (Mode B)

Launch via `Agent` with `subagent_type: "agent-designer"`, `model: "opus"`. Skip entirely if P0 Design Relevance flag is **No**. Runs in parallel with `agent-code-quality-reviewer` and `agent-tester`.

```
Verify the implementation of {SUBJECT_LABEL} against the mockup. You are in Mode B (P3 Comparator). You run in parallel with `agent-code-quality-reviewer` and `agent-tester`. Do not critique code quality or test coverage — those are owned by the other reviewers.

**Original Design Blueprint (from P1, {P1_DESIGN_BLUEPRINT_SOURCE}):** <paste the Design Blueprint verbatim>
**Mockup sources:** <paste {MOCKUP_SOURCES}>
**Executioner's handoff summary:** <paste {HANDOFF_SUMMARY}>
**List of files implemented or modified:** <derive from executioner's handoff>

Re-read the mockup(s) via the appropriate tools (Figma MCP, `Read` for HTML, image view for attachments).

Apply the rules in `.claude/agents/agent-designer.md` (Mode B section). Produce the Design Verification output format. For each finding:

- Cite the Blueprint row (e.g., "row 3.2 — ProductCard") AND the implementation file:line
- State what was specified vs. what was implemented
- Classify severity: `CRITICAL` (user-noticeable deviation, a11y violation, broken responsive behavior) or `SUGGESTION` (minor cosmetic deviation)

Apply the designer severity scale from `.claude/rules/quality-standards.md`. For pool merging with the code-quality reviewer and tester, treat **CRITICAL findings as `[CRITICAL]`** and **SUGGESTION as `[SUGGESTION]`**.

Return a focused Design Verification report. Do not propose alternative designs — your only authority is "does the implementation match the mockup."
```
