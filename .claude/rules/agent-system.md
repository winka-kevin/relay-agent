# Agent System

Defines the skill/agent boundary, delegation mapping, model assignments, team composition, multi-pass pattern, handoff protocol, and feedback loops.

## Definitions

- **Skill** = A user-facing slash command that orchestrates a workflow end-to-end. Coordinates one or more agents.
- **Agent** = A domain-expert subprocess invoked *within* skills for specialized reasoning. Not directly invoked by users.

## When to Create a Skill vs an Agent

| Create a **Skill** when... | Create an **Agent** when... |
|---|---|
| The user needs a repeatable workflow (slash command) | The domain requires deep specialized reasoning |
| The task has defined steps and a clear end state | The expertise is reusable across multiple skills |
| The output is a concrete deliverable (commit, PR, test file) | The work benefits from focused, isolated context |
| Multiple agents may need to collaborate | A single domain lens is applied (security, testing, design) |

## Delegation Rule

Skills MUST delegate to their natural agent rather than performing work inline. This ensures agent specialization is used and consistent quality standards are applied.

## Skill-to-Agent Mapping

| Skill | Primary Agent | Secondary Agent(s) |
|---|---|---|
| `/winka-eng-commit` | `agent-git` | `agent-code-quality-reviewer` (challenger) |
| `/winka-eng-create-pr` | `agent-git` | `agent-code-quality-reviewer` (challenger), `agent-linear` (Linear ops) |
| `/winka-eng-review-pr` | `agent-code-quality-reviewer` | `agent-security` (Standard/Large tier, parallel peer), `agent-tester` (Large tier only, parallel peer for TDD compliance), `agent-designer` (conditional on PR touching UI files or including design references, any tier) |
| `/winka-eng-write-tests` | `agent-tester` | `agent-code-quality-reviewer` (reviewer) |
| `/winka-eng-run-tests` | `agent-tester` | — |
| `/winka-eng-implement-spec` | `agent-analyst`, `agent-architect`, `general-purpose` | `agent-challenger` (debate), `agent-tester` (P1 Test Plan review + P3 TDD compliance), `agent-security` (P1 architectural security review + P3 diff security review, conditional on P0 flag), `agent-designer` (P1 Design Blueprint + P3 Design Verification, conditional on P0 flag), `agent-linear` (Linear ops) |
| `/winka-eng-implement-request` | `agent-analyst`, `agent-architect`, `general-purpose` | `agent-challenger` (debate), `agent-tester` (P1 Test Plan review + P3 TDD compliance), `agent-security` (P1 architectural security review + P3 diff security review, conditional on P0 flag), `agent-designer` (P1 Design Blueprint + P3 Design Verification, conditional on P0 flag), `agent-linear` (Linear ops) |
| `/winka-eng-file-issue` | `agent-linear` (orchestrator delegates all Linear ops) | — |
| `/winka-eng-initialize` | — (orchestrator) | `agent-linear` (connectivity check) |
| `/winka-eng-sync-template` | — (orchestrator) | — |
| `/winka-eng-hub` | — (orchestrator) | `agent-linear` (connectivity + active issue) |

## Model Assignment

When delegating to an agent, you MUST pass the `model` parameter matching this table. The Agent tool does NOT automatically read agent definition frontmatter.

| Agent | Model | Rationale |
|---|---|---|
| `agent-analyst` | `opus` | Requirements decomposition and question classification |
| `agent-git` | `haiku` | Lightweight git operations |
| `agent-linear` | `haiku` | Lightweight Linear MCP execution; callers supply all decisions |
| `agent-code-quality-reviewer` | `sonnet` | Diff-scale code review; Sonnet handles convention compliance and design critique at materially lower cost than Opus |
| `agent-architect` | `opus` | Architectural design and documentation |
| `agent-designer` | `opus` | Mockup-to-stack translation (P1 Design Blueprint, Mode A) + implementation-to-mockup verification (P3 Design Verification, Mode B); conditional on P0 Design Relevance flag |
| `agent-security` | `sonnet` | OWASP / injection / input-validation pattern recognition on diffs and architectural reviews |
| `agent-tester` | `sonnet` | Test Plan review, TDD-compliance audits, and writing/executing tests — pattern-driven work suited to Sonnet |
| `agent-challenger` | `opus` | Adversarial analysis requires deep reasoning |

> **Note on `general-purpose`:** The `general-purpose` subagent referenced in the P2 implementation step is a **Claude Code harness built-in**, not a project-defined agent — it has no file under `.claude/agents/`. Invoke it with `subagent_type: "general-purpose"`; the harness provides its system prompt. No `model` parameter is required (it inherits from the parent or defaults).

## Agent Invocation Pattern

For `/winka-eng-implement-spec` and `/winka-eng-implement-request`, agents are invoked **ad-hoc** (one per pass, isolated context):

| Skill | Pass 0 | Pass 1 | Pass 2 | Pass 3 |
|---|---|---|---|---|
| `/winka-eng-implement-spec` | `agent-analyst` (+ Security Relevance + Design Relevance flags) | `agent-architect` (+ `agent-tester` Test Plan review, + `agent-security` if security flag is Yes, + `agent-designer` Mode A if design flag is Yes) | `general-purpose` (+ Design Blueprint if design flag is Yes) | `agent-code-quality-reviewer` (+ `agent-tester` TDD compliance, + `agent-designer` Mode B if design flag is Yes, + `agent-security` diff review if security flag is Yes) |
| `/winka-eng-implement-request` | `agent-analyst` (+ Security Relevance + Design Relevance flags) | `agent-architect` (+ `agent-tester` Test Plan review, + `agent-security` if security flag is Yes, + `agent-designer` Mode A if design flag is Yes) | `general-purpose` (+ Design Blueprint if design flag is Yes) | `agent-code-quality-reviewer` (+ `agent-tester` TDD compliance, + `agent-designer` Mode B if design flag is Yes, + `agent-security` diff review if security flag is Yes) |

**Within each skill:**
- Pass 0 (Analyze) uses `agent-analyst` with internal debate via `agent-challenger`. The analyst classifies the ticket on the unified **lane** scale (Trivial / Standard / Deep / Comprehensive / Maximum) and emits a **Security Relevance** flag (Yes/No) governing whether `agent-security` runs in P1, and a **Design Relevance** flag (Yes/No) governing whether `agent-designer` runs in both P1 (Mode A — Design Blueprint) and P3 (Mode B — Design Verification). The **Lane Router** (Step 5b.3) selects the execution path from the lane. Debate rounds governed by the lane (OD-5 gradient): debate skipped on Trivial/Standard, Deep = 1 round, Comprehensive/Maximum = 2 rounds
- Pass 1 (Architect) uses `agent-architect` (which **confirms** the analyst's lane and runs the matching prep ladder — it does not re-classify) with internal debate via `agent-challenger` (debate rounds governed by the lane: skipped on Trivial/Standard, Deep = 1 round, Comprehensive/Maximum = 2 rounds). In parallel with the challenger debate: `agent-tester` reviews the Test Plan section; when the P0 Security Relevance flag is Yes, `agent-security` reviews the architectural threat surface; when the P0 Design Relevance flag is Yes, `agent-designer` runs in Mode A to produce the Design Blueprint. Findings from all parallel reviewers merge into the same CRITICAL/SUGGESTION pool that drives Round 2
- Pass 2 (Implement) uses `general-purpose` agent. When P0 Design Relevance is Yes, the implementer is given the Design Blueprint from P1 in addition to the architect's plan and Test Plan
- Pass 3 (Review) uses `agent-code-quality-reviewer` with feedback loop to Pass 2 (max 2 iterations on CRITICAL findings); `agent-tester` reviews TDD compliance in parallel; when the P0 Design Relevance flag is Yes, `agent-designer` runs in Mode B to verify the implementation matches the mockup; when the P0 Security Relevance flag is Yes, `agent-security` reviews the implemented diff for vulnerabilities (CRITICAL/HIGH → `[CRITICAL]`, MEDIUM/LOW → `[MAJOR]`). All P3 reviewer findings merge into the same shared fix loop (2-iteration cap shared across all parallel reviewers)

**Ad-Hoc Pattern:**
- Each pass invokes a fresh agent with a focused handoff summary from the prior pass
- Agents do not persist across issues — a new orchestration begins for each issue
- Debate rounds are internal to a pass (analyst + challenger critique; architect + challenger debate paired with agent-tester Test Plan review and — when applicable — agent-security architectural review and agent-designer Design Blueprint) before escalating to the user. Debates are lane-gated (OD-5): skipped on Trivial/Standard
- Parallel reviewers in P1 (challenger + tester [+ security if flagged] [+ designer if flagged]) and P3 (code-quality-reviewer + tester [+ designer if flagged] [+ security if flagged]) are launched in a single message with concurrent `Agent` tool calls

## Multi-Pass Pattern

Skills execute work through up to four passes. Not every skill needs all passes.

| Pass | Name | Agent(s) | Output | On failure |
|---|---|---|---|---|
| 0 | Analyze (spec/request only) | `agent-analyst` with `agent-challenger` debate | **Lane classification** (Trivial/Standard/Deep/Comprehensive/Maximum), functional requirements, edge cases, open questions with classifications, **Security Relevance flag**, **Design Relevance flag** | [CRITICAL] → debate round (cap per lane, OD-5; skipped on Trivial/Standard), resolve via architect/user, proceed to P1 |
| 1 | Architect (optional) | `agent-architect` (confirms lane) with `agent-challenger` debate; `agent-tester` Test Plan review (parallel); `agent-security` architectural review (parallel, conditional on P0 Security Relevance = Yes); `agent-designer` Mode A Design Blueprint (parallel, conditional on P0 Design Relevance = Yes) | Architecture plan, constraints, guidance, validated Test Plan, validated threat surface (when applicable), Design Blueprint (when applicable) | [CRITICAL] → debate round (cap per lane, OD-5; skipped on Trivial/Standard), resolve via user |
| 2 | Implement (required) | Primary agent or orchestrator (Design Blueprint passed to implementer when applicable) | Primary deliverable (code, commit, PR) | — |
| 3 | Review (recommended) | `agent-code-quality-reviewer` + `agent-tester` TDD compliance review (parallel) + `agent-designer` Mode B Design Verification (parallel, conditional on P0 Design Relevance = Yes) + `agent-security` diff review (parallel, conditional on P0 Security Relevance = Yes) | Quality/correctness/convention critique + TDD compliance critique + mockup-match verification (when applicable) + diff security review (when applicable) | CRITICAL (from any reviewer) → shared fix loop to P2 (max 2 iterations) |

After max iterations, report remaining issues and let the user decide.

**Skip conditions:** Changes are trivial (< 3 files, < 50 lines), pass is marked "Optional" in matrix, or user explicitly requests to skip.

**Lane classification:** The analyst assigns the ticket a **lane** in Pass 0 on the unified five-rung scale **Trivial / Standard / Deep / Comprehensive / Maximum**. **Trivial** (floor) requires ALL of: mechanical change with no new behavior, ≤2 files, no cross-cutting standards-card hit, Security Relevance = No, Design Relevance = No — any failure disqualifies it. **Standard / Deep / Comprehensive / Maximum** reuse the depth criteria in the canonical lane scale (`.claude/rules/lanes.md`). **Forcing rule:** if Security Relevance = Yes OR Design Relevance = Yes, the floor is **Deep**. The **Lane Router** (Step 5b.3 of the implement skills) turns the lane into the selected execution path. The lane governs debate round caps for both Pass 0 and Pass 1 debates (OD-5 gradient): Trivial/Standard = debate skipped, Deep = max 1 round, Comprehensive/Maximum = max 2 rounds. The architect **confirms** the analyst's lane in P1; it does not independently re-classify.

## Skill Pass Matrix

| Skill | P0 | P1 | P2 | P3 |
|---|:-:|:-:|:-:|:-:|
| `/winka-eng-implement-spec` | Yes (analyst + lane classification + Lane Router + debate [Deep+ only], + Security Relevance + Design Relevance flags) | Yes (architect confirms lane + debate [Deep+ only], + agent-tester Test Plan review, + agent-security architectural review when security-flagged, + agent-designer Mode A Design Blueprint when design-flagged) | general-purpose (+ Design Blueprint when design-flagged) | agent-code-quality-reviewer + agent-tester (TDD compliance) + agent-designer Mode B Design Verification when design-flagged + agent-security diff review when security-flagged |
| `/winka-eng-implement-request` | Yes (analyst + lane classification + Lane Router + debate [Deep+ only], + Security Relevance + Design Relevance flags) | Yes (architect confirms lane + debate [Deep+ only], + agent-tester Test Plan review, + agent-security architectural review when security-flagged, + agent-designer Mode A Design Blueprint when design-flagged) | general-purpose (+ Design Blueprint when design-flagged) | agent-code-quality-reviewer + agent-tester (TDD compliance) + agent-designer Mode B Design Verification when design-flagged + agent-security diff review when security-flagged |
| `/winka-eng-write-tests` | No | No | agent-tester | agent-code-quality-reviewer |
| `/winka-eng-run-tests` | No | No | agent-tester | N/A |
| `/winka-eng-review-pr` | No | No | tier-based parallel fan-out: `agent-code-quality-reviewer` (always) + `agent-security` (Standard/Large) + `agent-tester` (Large only) + `agent-designer` (conditional on UI files or design references in PR) | N/A |
| `/winka-eng-file-issue` | No | No | agent-linear | N/A |
| `/winka-eng-commit` | No | No | agent-git | Optional |
| `/winka-eng-create-pr` | No | No | agent-git | Optional |
| `/winka-eng-hub` | No | No | orchestrator | N/A |

## Handoff Protocol

Agents in multi-agent flows MUST produce and consume structured handoff summaries. Summaries are **session-scoped** — they exist only for the current orchestration and are not persisted.

> **Exception — Deep+ session checkpoint.** On Deep/Comprehensive/Maximum lanes, the implement skills may persist the P1→P2 handoff to a **gitignored local** artifact (`.claude/checkpoints/<ISSUE-ID>.md`) at the 5e.5 Session Checkpoint (`/winka-eng-implement-spec`) / 8.5 Session Checkpoint (`/winka-eng-implement-request`), so implementation can resume in a fresh session with a clean context window. This is the only sanctioned persisted handoff; all other inter-agent summaries remain session-scoped.

### Handoff Summary Format

```markdown
## Agent Handoff: <agent-name>

### Decisions Made
- <key decision and rationale>

### Files Modified
- `path/to/file.ext` — what was changed

### Constraints Discovered
- <constraints, limitations, or gotchas>

### Open Questions
- <anything the next agent should address>

### Key Context
- <critical information for downstream agents>
```

### Producing Rules
- Include ONLY downstream-relevant info — not a full work log
- Be specific about file paths and line numbers
- Flag anything uncertain or requiring validation
- If no items for a section, write "None" — do not omit sections

### Consuming Rules
1. Read the handoff first — before starting your own work
2. Respect prior decisions — do not contradict without flagging
3. Address open questions in your domain
4. Build on key context to inform your analysis
5. Reference the handoff when your work relates to prior decisions

### Orchestrator Rules
- Pass handoff summaries verbatim between agents — do not modify
- Combine findings from multiple agents into coherent final output

## Feedback Loops

| Producer | Reviewer | Type | Context | Pass |
|---|---|---|---|---|
| `agent-analyst` | `agent-challenger` | Debate | Requirements analysis validation before escalation | P0 |
| `agent-architect` | `agent-challenger` | Debate | Architecture plan validation before user approval | P1 |
| `agent-architect` | `agent-tester` | Review | Test Plan quality and coverage validation (parallel with challenger debate; tester findings merge into the same CRITICAL/SUGGESTION pool) | P1 |
| `general-purpose` | `agent-code-quality-reviewer` | Review | Implementation quality and correctness validation | P2 → P3 |
| `general-purpose` | `agent-tester` | Review | TDD compliance validation — public-interface tests, no internal mocking, behavior-not-implementation, RED phase respected (parallel with code-quality-reviewer) | P2 → P3 |
| `agent-code-quality-reviewer` | `general-purpose` | Loop | CRITICAL findings, max 2 iterations | P3 |
| `agent-tester` | `general-purpose` | Loop | CRITICAL TDD-compliance findings merge into the same P3 fix loop (shared cap of 2 iterations) | P3 |
| `agent-architect` | `agent-security` | Review | Architectural security implications — runs in parallel with `agent-challenger` debate and `agent-tester` Test Plan review when the P0 Security Relevance flag is Yes; CRITICAL/HIGH findings merge into the same pool that drives Round 2 (CRITICAL/HIGH → `[CRITICAL]`, MEDIUM/LOW → `[SUGGESTION]`) | P1 |
| `agent-architect` | `agent-designer` (Mode A) | Review | Mockup-to-stack Design Blueprint — runs in parallel with the other P1 reviewers when the P0 Design Relevance flag is Yes. Produces the Design Blueprint that the P2 implementer follows. Blueprint findings merge into the same pool that drives Round 2 (CRITICAL → `[CRITICAL]`, SUGGESTION → `[SUGGESTION]`) | P1 |
| `general-purpose` | `agent-designer` (Mode B) | Review | Implementation-to-mockup verification — runs in parallel with code-quality reviewer and tester in P3 when the P0 Design Relevance flag is Yes. CRITICAL findings merge into the shared P3 fix loop (cap of 2 iterations across all parallel reviewers) | P3 |
| `general-purpose` | `agent-security` | Loop | P3 diff security review when the P0 Security Relevance flag is Yes — inspects the implemented diff for injection, authn/authz, secrets, input validation, sensitive-data exposure, header/CORS regressions. CRITICAL/HIGH findings (CRITICAL/HIGH → `[CRITICAL]`, MEDIUM/LOW → `[MAJOR]`) merge into the shared P3 fix loop (cap of 2 iterations across all parallel reviewers) | P3 |
| `general-purpose` | `agent-code-quality-reviewer` | Loop | AC→code→test traceability — deterministic marker/test assembly + reviewer coverage-quality verdict; any AC with no marker/no covering test/non-covering test = CRITICAL (shared P3 fix loop) | P3 |

**Loop types:**
- **Debate** (A proposes → B critiques → A responds with changes if CRITICAL): Internal rounds within a pass before escalating to user. Round cap governed by the analyst's lane (OD-5 gradient): Trivial/Standard = debate skipped entirely, Deep = 1 round (no Round 2; if CRITICAL, escalate both views to user with option to reclassify upward to the full lane), Comprehensive/Maximum = 2 rounds.
- **Review** (A produces → B reviews → findings reported): Sequential validation pass
- **Loop** (A produces → B reviews → A fixes if CRITICAL, max 2 iterations): Bidirectional with feedback

**Exit criteria:**
- Debate loops: Round cap governed by the analyst's lane (OD-5 gradient) — Trivial/Standard: debate skipped entirely (analyst is sole classifier). Deep: max 1 round (challenger critiques only; if CRITICAL, escalate both views to user immediately with option to reclassify upward to the full lane (Deep+)). Comprehensive/Maximum: max 2 rounds (if CRITICAL persists after Round 2, present both views to user). Lane classified by analyst in Pass 0.
- Review loops: Single pass, findings reported to orchestrator/user.
- Implementation loops: Max 2 iterations. CRITICAL issues persist → report to user.

## Ad-Hoc Agent Invocation Flow

For `/winka-eng-implement-spec` and `/winka-eng-implement-request`:

```
Orchestrator
  |-- Per issue:
  |   |-- P0: Agent(agent-analyst) + lane classification + Security Relevance flag + Design Relevance flag + debate with agent-challenger [Deep+ only]
  |   |   |-- Lane Router (5b.3) selects the execution path from the lane (forcing rule: Security=Yes or Design=Yes ⇒ floor Deep)
  |   |   |-- Debate rounds governed by lane (OD-5): skipped on Trivial/Standard, Deep = 1 round, Comprehensive/Maximum = 2 rounds
  |   |-- P1: Agent(agent-architect) confirms lane + debate with agent-challenger [Deep+ only; Trivial = lightweight summary]
  |   |   |-- In parallel: Agent(agent-tester) reviews Test Plan section
  |   |   |-- In parallel (only if P0 Security Relevance = Yes): Agent(agent-security) reviews architectural threat surface
  |   |   |-- In parallel (only if P0 Design Relevance = Yes): Agent(agent-designer) Mode A produces Design Blueprint
  |   |   |-- All parallel reviewer findings merge into challenger's CRITICAL/SUGGESTION pool
  |   |   |-- Debate rounds governed by lane (OD-5): skipped on Trivial/Standard, Deep = 1 round, Comprehensive/Maximum = 2 rounds
  |   |-- P2: Agent(general-purpose) for implementation (+ Design Blueprint if Design Relevance = Yes)
  |   |-- P3: Agent(agent-code-quality-reviewer) for review
  |   |   |-- In parallel: Agent(agent-tester) reviews TDD compliance
  |   |   |-- In parallel (only if P0 Design Relevance = Yes): Agent(agent-designer) Mode B verifies implementation against mockup
  |   |   |-- In parallel (only if P0 Security Relevance = Yes): Agent(agent-security) reviews the implemented diff for vulnerabilities
  |   |   |-- All reviewer findings merge into shared CRITICAL/MAJOR pool
  |   |   |-- If CRITICAL (from any reviewer): Agent(general-purpose) fix loop, max 2 iterations (shared cap)
  |   +-- Auto-commit and post results to Linear  [implement-spec only — implement-request does NOT auto-commit]
  |
  +-- Repeat for next issue
```

Each agent invocation includes a handoff summary from the prior pass. Agents operate in isolation — no persistent team context across passes.

## Ad-Hoc Service Agents

`agent-git` and `agent-linear` are **service agents** — utility agents invoked ad-hoc from any skill that needs work in their domain. They are not part of the P0–P3 multi-pass orchestration used by `/winka-eng-implement-spec` and `/winka-eng-implement-request` (they do not appear in those skills' Agent Invocation Pattern, Multi-Pass Pattern, or Feedback Loops rows, and they do not produce multi-section pass handoffs). When a skill's primary deliverable IS in the service agent's domain (e.g., `/winka-eng-commit` → a commit, `/winka-eng-create-pr` → a PR, `/winka-eng-file-issue` → a Linear issue), the service agent can be the Primary in Skill-to-Agent Mapping and the named agent at P2 in the Skill Pass Matrix. They run on the lightweight `haiku` model and are designed for short, repeated, convention-bound operations.

| Service Agent | Domain | Invokable From |
|---|---|---|
| `agent-git` | Git operations, branch naming, commits, conflicts, hotfix detection (see `.claude/rules/git-conventions.md`) | `/winka-eng-commit`, `/winka-eng-create-pr`, `/winka-eng-implement-spec` (auto-commit), `/winka-eng-initialize` (post-init commit), any skill needing git work |
| `agent-linear` | All `mcp__claude_ai_Linear__*` calls — pure execution layer; callers supply every input (status names, comment bodies, label arrays, dedup parameters, candidate-resolution choices) (see `.claude/agents/agent-linear.md`) | Every skill that touches Linear: `/winka-eng-implement-spec`, `/winka-eng-implement-request`, `/winka-eng-create-pr`, `/winka-eng-file-issue`, `/winka-eng-initialize`, `/winka-eng-hub` |

**Pattern**: Skills tell service agents WHAT to do and supply every input value; service agents handle HOW (which MCP tool, which parameters, multi-call composition, graceful per-call failure handling). Service agents do not make decisions, do not participate in debate loops, do not produce multi-section handoff summaries beyond their immediate operation, and do not halt on partial failure (they return failure notes and let the caller decide).
