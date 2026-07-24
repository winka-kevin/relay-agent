⚠️ **INITIALIZATION REQUIRED**

This dev template repository must be initialized before any work can begin. If this block is present, the project is **not initialized**. Stop immediately and respond:

> This project is not initialized. Please run `/winka-eng-initialize` first.

---

# Project:

## Rules

All behavioral rules, protocols, and agent architecture are defined in `.claude/rules/` and auto-load into every conversation:

- `behavioral.md` — Role, decision-making, thoroughness, initialization gate, Linear MCP, pre-task checklist, preflight context
- `git-conventions.md` — Conventional Commits, branch strategy, branch naming, hotfix detection + flow, no auto-commit rules
- `quality-standards.md` — Testing requirements, PR checklist, severity levels, review dimensions, recommended coverage targets (80% unit, 60% integration)
- `lanes.md` — Canonical lane scale (Trivial/Standard/Deep/Comprehensive/Maximum), Depth table, forcing rule, debate-cap gradient, test-maturity floor, and the `OD-N` decision-shorthand legend
- `tdd.md` — Test-driven development rules (vertical slices, public interfaces only, no implementation mocking, RED→GREEN cycles)
- `test-maturity-ladder.md` — Six cumulative test-maturity levels (L1 functional → L6 infra-verified) mapped to lane + risk overrides; architect selects, testing skills honor
- `error-codes.md` — `[PREFIX-NNN]` error-code schema for stack-specific coded rules in `standards/`
- `agent-system.md` — Skill/agent boundary, delegation, model assignments, multi-pass pattern, handoff protocol, feedback loops
- `scope-discovery-protocol.md` — Out-of-scope item discovery during implementation (create Refinement issues vs. include vs. skip)
- `file-paths.md` — Quick reference for key file locations

**Consulted when needed (not auto-loaded):**
- `plan-debate-prompts.md` — Shared P1/P3 reviewer prompt templates used by `/winka-eng-implement-spec` and `/winka-eng-implement-request` (agent-security, agent-designer Mode A/B, P3 agent-tester)
- `refinement-flow.md` — Shared dedup → create → recurrence execution steps when an out-of-scope finding is filed as a Refinement issue (used by `/winka-eng-implement-spec` and `/winka-eng-implement-request`)

### Stack-specific standards (`.claude/rules/standards/`)

Populated per-project by running `/winka-eng-implement-spec` against the `W0-define-stack-standards` Foundation Spec issue. Until populated, these files carry tech-agnostic principles only.

- `standards/security.md` — `[SEC-NNN]` rules; enforced by `agent-security`
- `standards/performance.md` — `[PERF-NNN]` rules; enforced by `agent-code-quality-reviewer`
- `standards/code-quality.md` — `[QUAL-NNN]` rules; enforced by `agent-code-quality-reviewer`

Candidate rule catalogs (input, not output) live in `.claude/references/standards-catalog/<stack>.md` — see that directory's README for format.

## Tech Stack
- [Language/framework/versions - to be defined per project]
- [Database, message broker, cache]
- [Deployment target - to be defined per project]

## Code Standards
- [Naming conventions for this project]
- [Error handling patterns]
- [Logging standards]

## Project Layout
[To be defined during initialization — specifies where source code and tests live]

## Common Commands
| Task | Command |
|------|---------|
| Install dependencies | `[install command]` |
| Run dev server | `[dev server command]` |
| Run tests | `[test command]` |
| Run linter | `[lint command]` |
| Build | `[build command]` |
| Database migrations | `[migration command]` |

## Architecture Rules
- [Boundaries that must not be crossed]
- [Patterns to follow/avoid]
- [Performance constraints]

## Domain Owners
- [Area 1]: [Person A]
- [Area 2]: [Person B]
- [Shared library path]: requires [approver] approval

## Agents

Specialized agents in `.claude/agents/` — see `agent-system.md` for delegation rules and model assignments:

| Agent | Model | Domain |
|-------|-------|--------|
| agent-analyst | opus | Requirements analysis, spec decomposition, question classification |
| agent-architect | opus | Architecture, system boundaries, API documentation |
| agent-challenger | opus | Adversarial validation, assumption analysis |
| agent-code-quality-reviewer | sonnet | Code review, convention compliance |
| agent-designer | opus | Mockup-to-stack translator (Figma / HTML / image → impl guidance). P1 Design Blueprint + P3 verification; conditional on P0 Design Relevance flag |
| agent-git | haiku | Git operations, branch strategy, commits |
| agent-linear | haiku | Linear MCP execution layer — every `mcp__claude_ai_Linear__*` call; pure execution (callers supply all decisions) |
| agent-security | sonnet | Security review, OWASP checks, architectural security review (P1, conditional on P0 Security Relevance flag) |
| agent-tester | sonnet | Test writing, test execution, coverage analysis, Test Plan review (P1), TDD compliance audit (P3) |

## Linear Integration
- Required: `/winka-eng-implement-spec`, `/winka-eng-implement-request`
- Optional: `/winka-eng-create-pr` (status update)
- Issue status flow: Ready for AI -> In Progress -> In Review -> Done

## Skills
- `/winka-eng-initialize` — Infrastructure readiness checks and initialization
- `/winka-eng-implement-spec` — Implement Linear issues using agent team
- `/winka-eng-implement-request` — Apply code review feedback from Linear/GitHub (validates applicability first, decision comments are user-confirmed)
- `/winka-eng-write-tests` — Write comprehensive tests for code areas
- `/winka-eng-run-tests` — Execute test suite
- `/winka-eng-create-pr` — Create PR to `develop` (or `production` for hotfix)
- `/winka-eng-review-pr` — Review PR and post AI feedback
- `/winka-eng-file-issue` — File a Bug or Refinement issue (type chosen interactively). Bugs capture repro/severity/logs; Refinements capture spec boundary gaps for analyst review. Parent optional
- `/winka-eng-commit` — Auto-stage and commit with Conventional Commits
- `/winka-eng-sync-template` — Pull template updates from upstream
- `/winka-eng-hub` — Dashboard with skills, commits, and next steps

## Template Maintenance Convention

`/winka-eng-sync-template` excludes per-project files listed in `.template-sync-exclude` (default: `CLAUDE.md`, `README.md`) — they are seeded once at clone and owned per-project thereafter. For that exclusion to remain lossless, template maintainers must honor this convention:

> **Template `CLAUDE.md`/`README.md` stay scaffold/TOC only. All syncable substance lives in `.claude/rules/` and is indexed in `file-paths.md`.**

Behavioral guidance placed _only_ in `CLAUDE.md` or `README.md` would not reach downstreams (those files are sync-excluded). Keep behavioral content in `.claude/rules/`, which keeps syncing.

## Refinement Issues

When out-of-scope findings are detected during implementation, `/winka-eng-implement-spec` and `/winka-eng-implement-request` can create `[Refinement]` issues to track them for future work. To prevent duplicates:

- **Duplicate detection:** Before creating a `[Refinement]` issue, the skills search existing Triage `[Refinement]` issues in `LINEAR_SPEC_ANALYSTS_TEAM_ID` using a content-keyword search (Linear's `query` parameter, which matches title + description) filtered by `Refinement` label and `LINEAR_PRODUCT` (if set). On any candidate match the user is shown the candidates and asked to confirm; on confirmed match the skill appends a recurrence comment instead of creating a duplicate.
- **Recurrence comments** preserve a record of when the same gap was found again, helping the team understand the scope and priority of unmet requirements.
- **Team scope** — Refinements are filed in `LINEAR_SPEC_ANALYSTS_TEAM_ID` and placed in `Triage` status for centralized triage review. The parent issue's project is used for context.
