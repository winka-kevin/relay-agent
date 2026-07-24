# Performance Standards

> **Status: Placeholder (tech-agnostic).** Populated per-project via the `W0-define-stack-standards` Foundation Spec issue, implemented through `/winka-eng-implement-spec`. Stack-specific coded rules (`[PERF-NNN]` with ✅/❌ examples) are written below the `## Coded Rules` heading once the project's platform architecture is locked.
>
> Candidate rules live in `.claude/references/standards-catalog/<stack>.md`. Error code schema: `.claude/rules/error-codes.md`.

This file is loaded by `agent-code-quality-reviewer` during the Preflight Checklist. When only the tech-agnostic principles are present (no coded rules yet), reviews fall back to the principles below.

## Tech-Agnostic Principles

These principles apply regardless of stack. Coded rules below this section refine them with stack-specific code.

### Data Access

- Read paths avoid unnecessary state tracking and change-detection overhead from the ORM.
- N+1 query patterns are detected and replaced with batched or projected queries.
- Hot-path queries are explicit about which columns they fetch — wildcard projection is reserved for ad-hoc work.
- Result sets paginate when growth is unbounded. Default page sizes are documented and capped.
- Indexes exist for every query path that filters, sorts, or joins on a column. Index choice is justified, not speculative.

### Caching

- Cache keys encode every variable that affects the response (tenant, locale, version, permission scope).
- Cache invalidation is explicit on writes — reverse-time-decay or version-stamped keys are preferred over hopeful TTLs.
- Caches do not store sensitive data unless the cache layer itself enforces the same authorization as the source of truth.

### Memory & Allocation

- Large collections are streamed when consumers can process them incrementally.
- Recurring allocations in hot paths are profiled before optimizing. Premature micro-optimization is rejected; measured hot paths get attention.

### Concurrency & Async

- Blocking calls do not run on async-only execution contexts.
- Long-running work executes outside the request thread — queued, scheduled, or backgrounded.
- Shared mutable state across requests requires explicit synchronization. The default is no shared state.

### Network & I/O

- External calls have explicit timeouts. No call inherits a framework-default timeout greater than the request budget.
- Retries use bounded backoff and a maximum attempt count. Idempotency is a precondition for retry.

### Measurement

- Performance claims cite numbers, not adjectives. "Faster" without a baseline is rejected in review.

## Coded Rules

<!-- Stack-specific [PERF-NNN] rules go here, populated per-project. Each rule follows the template:

### PERF-NNN — <short title>

**Rule:** <one-sentence MUST/NEVER statement>

**Why:** <brief rationale tying to canonical card ID / PA-* / measured baseline>

**✅ Correct:**
```<language>
<example>
```

**❌ Wrong:**
```<language>
<example>
```

**Exceptions:** <when the rule does not apply, or "None">

**References:** <canonical card ID (e.g. <AREA>-<CONCERN>-NN)>, PA-<id>

-->
