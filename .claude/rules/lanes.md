# Lanes (Unified Depth Scale)

The **lane** is the single classification that sizes every implementation. The analyst assigns it in
Pass 0; the architect **confirms** it in Pass 1 (it does not independently re-classify). The lane
drives the Lane Router, the architect's prep ladder, the debate-round cap, the test-maturity floor,
and the size of the todo list.

This file is the **canonical source of truth** for the lane scale. Both implement skills
(`/winka-eng-implement-spec` and `/winka-eng-implement-request`) and the orchestration agents
(`agent-analyst`, `agent-architect`, `agent-challenger`) cite this table — they do not re-author the
criteria.

## The Five Rungs

Classify using the **HIGHEST** matching lane.

| Lane | Criteria | Preparatory Actions |
|------|----------|-------------------|
| **Trivial** (floor) | ALL of: mechanical change with **no new behavior** (rename, config, string/copy, dependency bump, doc-only); **≤2 files**; **no cross-cutting standards-card hit**; Security Relevance = No; Design Relevance = No. If any condition fails, it is **not** Trivial. | Apply the mechanical change directly — no test-first cycle (the [Trivial-lane exemption](#decision-shorthand-od-n)), no architect plan beyond a one-paragraph lightweight summary, no debate. |
| **Standard** | 1-3 files, clear change request, no cross-module impact | Read the target files directly. Proceed to plan. |
| **Deep** | 4-8 files, cross-cutting concerns, integration points, or changes to shared utilities | 1. Spawn an **Explore agent** to map all files that import/depend on the affected code<br>2. Read all identified files<br>3. Use the dependency map to inform the plan |
| **Comprehensive** | 9+ files, multiple modules or layers, data flow changes, or API contract changes | 1. Spawn an **Explore agent** to trace the full data flow and map all integration points<br>2. Spawn the **agent-architect** to review the proposed changes against project architecture<br>3. Incorporate both agents' findings into the plan |
| **Maximum** | Architectural changes, new patterns, ambiguous requests, security-sensitive changes, or changes affecting external consumers | 1. Spawn an **Explore agent** for exhaustive codebase analysis (all dependents, consumers, test coverage)<br>2. Spawn the **agent-architect** to evaluate architecture impact, breaking changes, and migration paths<br>3. Spawn the **agent-code-quality-reviewer** to flag risk areas in the affected code<br>4. Synthesize all agent findings into the plan |

**Forcing rule:** if **Security Relevance = Yes OR Design Relevance = Yes**, the floor is **Deep** — the
ticket cannot take a skip lane (Trivial or Standard).

## Debate-Round Cap by Lane (the lane-gated debate gradient)

The lane governs the debate-round cap for **both** the Pass 0 analysis debate and the Pass 1
architecture debate:

| Lane | Debate cap |
|------|-----------|
| **Trivial** / **Standard** | Debate **skipped entirely** — the analyst is the sole classifier. |
| **Deep** | **Max 1 round** (challenger critiques only; no Round 2 response). If a CRITICAL persists, escalate both views to the user with the option to reclassify upward to the full lane. |
| **Comprehensive** / **Maximum** | **Max 2 rounds** — the author gets a Round 2 response. If a CRITICAL persists after Round 2, present both views to the user. |

See `.claude/rules/agent-system.md` (Feedback Loops) for how parallel-reviewer findings merge into the
debate pool, and `.claude/rules/quality-standards.md` for the CRITICAL severity threshold.

## Test-Maturity Floor by Lane

Each lane sets a default test-maturity floor (raised by risk overrides). The architect selects the
level in P1 and records it under the plan's `### Test Plan` heading. See
`.claude/rules/test-maturity-ladder.md` for the full ladder and the data-mutating / SLA / infra
overrides.

| Lane | Default maturity |
|------|------------------|
| **Trivial** | none (no new behavior) |
| **Standard** | L1 |
| **Deep** | L1–L2 |
| **Comprehensive** | L1–L4 |
| **Maximum** | up to L6 |

## Decision Shorthand (`OD-N`)

`OD-N` tokens that appear throughout the rules, agents, and skills are shorthand citations for the
**Open Decisions** taken during the lane-system redesign. They are decoded here so a reader does not
need the (non-shipping) design decision log:

| Token | Name | Meaning |
|-------|------|---------|
| **OD-1** | Canonical-card-reference rule | Every coded standards rule in `.claude/rules/standards/*` cites, in its `**References:**` field, the canonical standards-card ID it derives from. Preserve that card-ID reference when proposing or adjusting a rule. See `.claude/references/standards-catalog/README.md`. |
| **OD-4** | Trivial-lane test-first exemption | A **Trivial**-lane change has no new behavior, so it is exempt from the RED→GREEN test-first cycle — the implementer applies the mechanical change directly. Every other lane runs the full TDD cycle. See `.claude/rules/tdd.md`. |
| **OD-5** | Lane-gated debate gradient | The debate-round cap scales with the lane (see [Debate-Round Cap by Lane](#debate-round-cap-by-lane-the-lane-gated-debate-gradient) above): Trivial/Standard skip debate, Deep = max 1 round, Comprehensive/Maximum = max 2 rounds. |
