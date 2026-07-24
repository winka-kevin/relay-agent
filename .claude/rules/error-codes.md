# Error Code Schema

Stack-specific code-pattern rules in `.claude/rules/standards/` are identified by stable error codes that severity reports, PR comments, and review findings can reference without ambiguity.

## Format

```
[PREFIX-NNN]
```

- `PREFIX` — uppercase, 1–5 letters, semantically tied to the rule family
- `NNN` — zero-padded three-digit sequence (001, 002, … 099, 100). IDs never rewind on deletion — gaps are permanent.

Examples: `[SEC-001]`, `[PERF-014]`, `[QUAL-003]`.

## Reserved Prefixes

| Prefix | Family | File |
|--------|--------|------|
| `SEC` | Security (injection, authn/z, secrets, data protection, headers) | `.claude/rules/standards/security.md` |
| `PERF` | Performance (queries, caching, allocation, hot paths, indexes) | `.claude/rules/standards/performance.md` |
| `QUAL` | Code quality (organization, naming, typing, error handling, contracts) | `.claude/rules/standards/code-quality.md` |

## Optional Prefixes

Reserved for future use. Activate only when the project locks a corresponding architectural decision.

| Prefix | Family | Activate when |
|--------|--------|---------------|
| `CACHE` | Cache invalidation, TTL, key shape | Project locks a distributed cache layer |
| `EVENT` | Event/message contracts, outbox, idempotency keys | Project locks async messaging (PA-MSG-*) |
| `MIGT` | Migration/transformation safety, backfill, dual-writes | Project takes on a non-trivial data migration |
| `L` | Layer boundary rules (e.g., Domain → no Infra) | Project locks a layered architecture (PA-ARCH-*) |
| `N` | Naming conventions when stricter than QUAL covers | Project enforces project-wide naming linting |
| `P` | Pattern rules (e.g., specification, repository, mediator) | Project codifies a named pattern across modules |

## Nested Prefixes

When a rule applies to a sub-axis of its family, prefixes may nest with a hyphen:

```
[L-DOMAIN-001]   # Layer rule, Domain sub-axis
[L-INFRA-001]    # Layer rule, Infrastructure sub-axis
```

The outer prefix (`L`) is the family; the inner segment (`DOMAIN`, `INFRA`) is the sub-axis. Each nested prefix has its own `NNN` sequence — `[L-DOMAIN-001]` and `[L-INFRA-001]` are independent.

## Source of Rules

- Tech-agnostic principles seeded by this template live in `.claude/rules/standards/` placeholder files (no IDs assigned — they describe intent, not enforceable patterns).
- Coded rules (with `[PREFIX-NNN]` IDs and ✅/❌ code examples) are populated per-project by an engineer working through the `W0-define-stack-standards` Foundation Spec issue via `/winka-eng-implement-spec`. The candidate rule catalog lives in `.claude/references/standards-catalog/<stack>.md`.

## Referencing Rules

In review comments, commits, and Linear issue bodies, cite a rule by its bracketed ID:

> Violates `[SEC-007]` — endpoint accepts user input without authorization check.

The bracketed form is greppable and disambiguates across families.
