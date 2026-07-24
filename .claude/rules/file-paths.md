# Project File Paths

Quick reference for where key configuration, agents, skills, and project files live.

## Configuration

- `CLAUDE.md` — Project-level instructions, tech stack, architecture rules, domain owners
- `.claude/settings.json` — Claude Code settings

## Rules

- `.claude/rules/behavioral.md` — Behavioral mandates, role definition, initialization gate, Linear MCP, pre-task checklist, preflight context
- `.claude/rules/git-conventions.md` — Conventional Commits, branch strategy, branch naming, hotfix detection + flow, no auto-commit rules
- `.claude/rules/quality-standards.md` — Testing requirements, PR checklist, severity levels, review dimensions, recommended coverage targets
- `.claude/rules/lanes.md` — Canonical five-rung lane scale (Trivial/Standard/Deep/Comprehensive/Maximum), Depth/criteria/prep-actions table, forcing rule, debate-cap gradient, test-maturity floor, and the `OD-N` decision-shorthand legend
- `.claude/rules/tdd.md` — Test-driven development rules (vertical slices, public interfaces only, RED→GREEN cycles, no implementation mocking)
- `.claude/rules/test-maturity-ladder.md` — Six cumulative test-maturity levels (L1 functional → L6 infra-verified) mapped to lane + risk overrides; architect selects, testing skills honor
- `.claude/rules/error-codes.md` — `[PREFIX-NNN]` error-code schema for stack-specific coded rules in `standards/`
- `.claude/rules/agent-system.md` — Skill/agent boundary, delegation mapping, model assignments, team composition, multi-pass pattern, handoff protocol, feedback loops
- `.claude/rules/scope-discovery-protocol.md` — Out-of-scope discovery during implementation (create Refinement issues, include, or skip)
- `.claude/rules/file-paths.md` — This file

## Stack-Specific Standards

Populated per-project via `/winka-eng-implement-spec` against the `W0-define-stack-standards` Foundation Spec issue. Until populated, these files carry tech-agnostic principles only.

- `.claude/rules/standards/security.md` — `[SEC-NNN]` rules; loaded by `agent-security`
- `.claude/rules/standards/performance.md` — `[PERF-NNN]` rules; loaded by `agent-code-quality-reviewer`
- `.claude/rules/standards/code-quality.md` — `[QUAL-NNN]` rules; loaded by `agent-code-quality-reviewer`

## Consulted When Needed (Not Auto-Loaded)

These files live in `.claude/references/` and are consulted by skills/agents during execution, not auto-loaded into every session.

- `.claude/references/plan-debate-prompts.md` — Shared P1/P3 reviewer prompt templates for implement-spec / implement-request
- `.claude/references/refinement-flow.md` — Shared dedup → create → recurrence execution steps for Refinement issues

## Standards Catalog

Candidate rule catalogs consulted at planning time (input, not output) — see `.claude/references/standards-catalog/README.md` for format.

- `.claude/references/standards-catalog/README.md` — Catalog format, layout, per-rule template, gating by platform architecture
- `.claude/references/standards-catalog/<stack>.md` — One file per stack (e.g., `dotnet.md`, `nodejs.md`) created as projects lock new runtimes

## Agents

- `.claude/agents/agent-analyst.md` — Requirements analysis, spec decomposition, question classification
- `.claude/agents/agent-architect.md` — Architecture design, system boundaries, API documentation
- `.claude/agents/agent-challenger.md` — Adversarial validation, assumption analysis
- `.claude/agents/agent-code-quality-reviewer.md` — Code review, convention compliance, pre-PR quality checks
- `.claude/agents/agent-designer.md` — Mockup-to-stack translator (Figma / HTML / image → impl guidance); P1 Design Blueprint (Mode A) + P3 Design Verification (Mode B), conditional on P0 Design Relevance flag
- `.claude/agents/agent-git.md` — Git operations, branch management, commit conventions
- `.claude/agents/agent-linear.md` — Linear MCP execution layer: every `mcp__claude_ai_Linear__*` call; callers supply all inputs (status names, comment bodies, label arrays, dedup parameters)
- `.claude/agents/agent-security.md` — Security review, OWASP checks, vulnerability assessment
- `.claude/agents/agent-tester.md` — Test writing, test execution, coverage analysis

## Skills

- `.claude/skills/winka-eng-initialize/SKILL.md` — Project initialization from template
- `.claude/skills/winka-eng-implement-spec/SKILL.md` — Linear issue implementation
- `.claude/skills/winka-eng-implement-request/SKILL.md` — Code review feedback implementation
- `.claude/skills/winka-eng-write-tests/SKILL.md` — Test writing for code areas
- `.claude/skills/winka-eng-run-tests/SKILL.md` — Test suite execution
- `.claude/skills/winka-eng-create-pr/SKILL.md` — PR creation
- `.claude/skills/winka-eng-review-pr/SKILL.md` — PR review and AI-generated feedback
- `.claude/skills/winka-eng-file-issue/SKILL.md` — Bug or Refinement filing with severity and duplicate detection
- `.claude/skills/winka-eng-commit/SKILL.md` — Conventional commit generation
- `.claude/skills/winka-eng-hub/SKILL.md` — Dashboard and next step advice
- `.claude/skills/winka-eng-sync-template/SKILL.md` — Template sync with three-way merge (old template → new template → local), preserving local customizations
- `.template-sync-state` — Sync state file storing last-synced template commit hash and file list (enables three-way merge)
- `.template-sync-exclude` — Per-project sync-exclusion list (gitignore-style: one path per line, `#` comments). Files seeded once from the template then owned per-project — never re-synced. Default: `CLAUDE.md`, `README.md`. Self-excluded and auto-created if missing

## GitHub

- `.github/PULL_REQUEST_TEMPLATE.md` — PR body template
- `.github/CONTRIBUTING.md` — Contributing guidelines
- `.github/workflows/` — CI/CD workflow definitions

## Source & Tests

- `src/` — Application source code (structure defined during initialization)
- `tests/` — Test suites (single-end) or `src/*/tests/` (full-stack)
- `docs/` — Technical documentation
