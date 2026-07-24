# Standards Catalog

This directory holds **candidate rule catalogs** consulted when populating `.claude/rules/standards/{security,performance,code-quality}.md` with stack-specific coded rules.

Catalog rules are **derived from canonical standards cards** (the project's canonical standards-cards source, declared per `CLAUDE.local.md` when one exists); every coded rule's `**References:**` field MUST cite the canonical card ID (OD-1).

The catalog is **input, not output**. It is consulted by `agent-architect` during the planning pass of `/winka-eng-implement-spec` against the `W0-define-stack-standards` Foundation Spec issue. The architect proposes which catalog rules to include based on the locked platform architecture decisions referenced in the Linear issue body; the user approves the plan; the implementation pass writes the selected rules into the standards files.

The catalog has no enforcement effect on its own. Only rules that land in `.claude/rules/standards/*` are enforced (by `agent-security` and `agent-code-quality-reviewer`).

## Layout

One file per stack — name matches the runtime/platform locked in `PA-RUNTIME-01`.

```
standards-catalog/
  README.md          (this file)
  dotnet.md          (.NET / C#)
  nodejs.md          (Node.js / TypeScript)
  python.md          (Python)
  go.md              (Go)
  ...
```

A stack file is created the first time a project locks that runtime. Catalog files grow with each new project as engineers contribute back rules they authored during their `W0-define-stack-standards` issue.

## File structure

Each stack file follows this section order:

```markdown
# <Stack> Standards Catalog

> Candidate rules for projects locked to <stack>. Consulted by `/winka-eng-implement-spec` when implementing the `W0-define-stack-standards` Foundation Spec. See `.claude/references/standards-catalog/README.md`.

## Security ([SEC-NNN])

### SEC-001 — <short title>
... (per-rule template below)

## Performance ([PERF-NNN])

### PERF-001 — <short title>
...

## Code Quality ([QUAL-NNN])

### QUAL-001 — <short title>
...
```

## Per-rule template

Each candidate rule in a stack catalog uses this template:

```markdown
### <PREFIX-NNN> — <short title>

**Rule:** <one-sentence MUST/NEVER statement>

**Why:** <brief rationale>

**Applies when:** <PA-* locks or project conditions that activate this rule, or "Always for this stack">

**✅ Correct:**
```<language>
<minimal idiomatic example>
```

**❌ Wrong:**
```<language>
<minimal counter-example>
```

**Exceptions:** <when the rule does not apply, or "None">

**References:** <canonical card ID (e.g. <AREA>-<CONCERN>-NN), PA-IDs, framework docs, OWASP/CWE numbers as applicable>
```

## Gating by platform architecture

A catalog rule's `**Applies when:**` field links it to one or more `PA-*` locks from `specs/platform-architecture.md`. The architect filters the catalog at plan time:

- Rule with `**Applies when:** PA-DATA-01 = EF Core` is proposed only if that decision is locked
- Rule with `**Applies when:** Always for this stack` is always proposed
- Rule with `**Applies when:** PA-ARCH-01 = modular monolith AND PA-ARCH-03 = public contracts` is proposed only when both are locked

When a project's Linear issue body lists the relevant PA-* one-liners (per the Foundation Spec template), the architect can match candidate rules without reading the full `platform-architecture.md`.

## Numbering

- IDs are stable per stack file. `SEC-001` in `dotnet.md` is independent of `SEC-001` in `nodejs.md`.
- A rule's ID does not change when it is selected into a project's `.claude/rules/standards/*` — the catalog and the project file share IDs by design.
- Deleted rules leave a permanent gap. Do not rewind sequences.

## Contributing back

When a project authors a rule that wasn't in its stack's catalog and the rule would benefit other projects, contribute it back by editing the catalog file in the dev template repo via `/winka-eng-sync-template` (downstream → template) or a manual PR.
