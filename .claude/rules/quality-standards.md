# Quality Standards

## Severity Levels

### Code Review Severity (agent-code-quality-reviewer, primary reviews)

| Level | Criteria |
|-------|----------|
| **CRITICAL** | Bugs that break functionality, security vulnerabilities (RCE, auth bypass, data breach), missing required tests, data loss risk, issues blocking release, or TDD violations (tests mocking internal collaborators, tests verifying via external means instead of interfaces, tests that break on refactor without behavior change). Must be fixed before merge. |
| **MAJOR** | Quality issues, performance problems, convention violations, missing edge cases, architectural concerns, or tests missing from the Test Plan. Should be fixed before merge; may be deferred with explicit acceptance. |
| **MINOR** | Code style, naming inconsistencies, minor documentation gaps, or minor test improvements. Can be fixed in a follow-up PR. |
| **SUGGESTION** | Optional improvements, advanced patterns, or "nice-to-have" enhancements. Informational only. |

### Domain-Specific Severity Scales

Some specialized agents use domain-specific severity scales suited to their expertise:

- **agent-security** uses CRITICAL (exploitable), HIGH (significant weakness), MEDIUM (should be tracked), LOW (minor improvement) for security vulnerabilities
- **agent-challenger** uses CRITICAL (must be addressed), HIGH (should be addressed or consciously accepted), MEDIUM (worth considering but not a blocker), LOW (minor concern) for risk assessment
- Both domain scales share the **CRITICAL** threshold with code review severity: findings marked CRITICAL must be addressed before proceeding

#### Cross-Scale Mapping

P1 uses two-tier pool tags to drive the debate Round 2 trigger; P3 keeps native severities and only CRITICAL blocks.

**P1 Pool** (Round 2 trigger):

| Reviewer | CRITICAL / HIGH | MEDIUM / SUGGESTION / LOW |
|---|---|---|
| `agent-challenger`, `agent-security` (4-tier) | `[CRITICAL]` (HIGH escalates — must be addressed or consciously accepted) | `[SUGGESTION]` |
| `agent-tester`, `agent-designer` (2-tier) | `[CRITICAL]` | `[SUGGESTION]` |

Any `[CRITICAL]` in the pool → on the Comprehensive/Maximum lanes the architect runs Round 2; on the Deep lane it escalates to the user (no Round 2). Trivial/Standard lanes skip the P1 debate entirely (OD-5 gradient — see `.claude/rules/lanes.md`).

**P3 Pool** (fix-loop trigger): only **CRITICAL** (from any of `agent-code-quality-reviewer`, `agent-tester`, `agent-designer`) triggers the fix loop; MAJOR / MINOR / SUGGESTION are reported but do not block. Cap: 2 iterations shared across all P3 reviewers.

Single-agent reviews not part of P1/P3 pools (e.g., `/winka-eng-review-pr` tier fan-out) use native scales directly.

## Code Review Dimensions

Reviews examine code across these dimensions to ensure completeness:

1. **Correctness** — Does the code do what it's supposed to do? Are there bugs, off-by-one errors, null pointer issues, type mismatches?
2. **Code Quality** — Is the code readable, maintainable, DRY? Are functions too long, too complex, poorly named?
3. **Convention Compliance** — Does the code follow project conventions (naming, structure, patterns, git conventions)?
4. **Architecture** — Does the code respect component boundaries? Are dependencies appropriate? Is the design sound?
5. **Testing** — Are tests present? Is coverage meaningful? Do tests validate actual behavior, not just happy paths?
6. **Security** — Are there injection vulnerabilities, missing input validation, hardcoded secrets, or other security issues?
7. **Performance** — Are there algorithmic inefficiencies, memory leaks, or unnecessary computations that impact user experience?

## Testing Requirements

- All new code must have tests
- **Minimum coverage targets** (recommended; projects customize as needed):
  - **Unit tests**: 80% line coverage
  - **Integration tests**: 60% coverage
  - **Critical paths** (auth, data mutations, payments): 90%+ coverage
  - Adjust targets per project based on domain, risk tolerance, and team capacity
- Test naming: `should_[expected]_when_[condition]`
- **TDD Rules** (per `.claude/rules/tdd.md`):
  - Tests must use public interfaces only — no mocking of internal collaborators
  - Tests must describe behavior (WHAT), not implementation (HOW)
  - Tests must survive refactors where observable behavior doesn't change
  - Mocks appear only at system boundaries (external APIs, DB, time, filesystem)
  - Implementation-detail tests (mocking internal code, testing call counts, verifying via external means) = **CRITICAL severity**
- **Test-maturity level** is selected per lane + risk per `.claude/rules/test-maturity-ladder.md` (L1 functional always; L2 data-integrity, L4 SLA, L6 infra-verified via risk overrides). Honor the level recorded in the plan's Test Plan.
- Always run the full test suite before considering any implementation complete
- Never write all tests first then all implementation — use vertical slices (RED→GREEN per behavior)

## Output Discipline (Tool Command Hygiene)

When running commands whose only purpose is to confirm correctness — full test suites, lint, format, type-check, build — apply the **success-is-silent** pattern:

- **Success** → one-line summary (e.g. `✓ 247 tests passed in 3.2s`, `✓ lint clean`)
- **Failure** → preserve full output verbatim so the agent can debug

**Capture, don't stream:**

```bash
out=$(<command> 2>&1); status=$?
if [ $status -eq 0 ]; then echo "$out" | tail -3; else echo "$out"; fi
```

**Anti-patterns (do not use):**

- `| head -n N` — agents re-run the command, doubling cost and time
- `2>/dev/null` paired with conditional success messages — often costs more tokens than just showing the output

**Exempt from this pattern:**

- Single-test runs during RED→GREEN cycles (already small, see `.claude/rules/tdd.md`)
- Audit work where per-test detail is the deliverable (e.g. coverage gap analysis, "ensure the entire project is well tested")
- User-facing runs where the user explicitly asked for verbose output

**Rationale:** Verbose passing output (often hundreds of lines from a real test suite) crowds out reasoning context and pushes the model out of its smart zone. Deterministic upstream output control is more reliable than asking the model to summarize after the fact.

## PR Checklist

- [ ] All tests pass
- [ ] Code follows project conventions
- [ ] Issue number referenced in PR title and body
- [ ] No unrelated changes included
- [ ] Documentation updated if behavior changed
- [ ] No scope creep — only what the issue asked for
- [ ] Acceptance criteria from Linear issue(s) are met
- [ ] Every acceptance criterion is traced to implementing code and a covering test (see `docs/traceability-<issue>.md`)
