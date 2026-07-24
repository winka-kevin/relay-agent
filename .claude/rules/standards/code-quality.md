# Code Quality Standards

> **Status: Placeholder (tech-agnostic).** Populated per-project via the `W0-define-stack-standards` Foundation Spec issue, implemented through `/winka-eng-implement-spec`. Stack-specific coded rules (`[QUAL-NNN]` with ✅/❌ examples) are written below the `## Coded Rules` heading once the project's platform architecture is locked.
>
> Candidate rules live in `.claude/references/standards-catalog/<stack>.md`. Error code schema: `.claude/rules/error-codes.md`.

This file is loaded by `agent-code-quality-reviewer` during the Preflight Checklist. When only the tech-agnostic principles are present (no coded rules yet), reviews fall back to the principles below.

## Tech-Agnostic Principles

These principles apply regardless of stack. Coded rules below this section refine them with stack-specific code.

### Organization

- One primary type per file when the language convention supports it. Helper types live near the consumer, not in a shared kitchen-sink module.
- File names match the primary type or feature they define.
- Modules expose their public surface through explicit contracts. Internal types are unreachable from outside the module without crossing a deliberate boundary.

### Naming

- Names describe intent at the call site, not implementation. A function named for what it does outranks a function named for how it does it.
- Boolean names read as questions or assertions (`isReady`, `hasAccess`), not commands.
- Magic strings, magic numbers, and untyped sentinels are replaced with named constants or strongly-typed values.
- Error identities are typed values, not string literals.

### Functions & Methods

- Functions do one thing. When a function needs an "and" in its description, it usually wants to be two functions.
- Parameters that exceed a small count (typically four) suggest a parameter object or an indication the function does too much.
- Public methods are deliberate. Internal helpers stay internal.

### Error Handling

- Errors are handled at the layer that has the context to act on them. Bubble silently or swallow silently — never both.
- Logged errors carry actionable context (the input, the operation, the actor) without leaking sensitive data.
- Recoverable failures are distinguished from programmer errors. The two are not handled by the same catch.

### Contracts & Boundaries

- Modules communicate through their published contracts. Reaching into another module's internals is a design smell that surfaces in review.
- Public contracts version explicitly. Breaking changes are deliberate; additive changes are preferred.
- DTOs at module boundaries are distinct from domain types. Mapping is explicit.

### Async & Naming Conventions

- Async functions are named so that their async nature is visible at call sites where the language convention allows.
- Methods returning futures/promises/tasks are not invoked without acknowledging the asynchrony.

### Documentation

- Public contracts carry minimal documentation explaining intent and constraints not visible in the signature.
- Comments explain *why*, not *what*. Code explains *what*.

### Tests Live Alongside Code

- Test code follows the same quality bar as production code. Duplication, magic values, and poor naming in tests count as quality findings.
- See `.claude/rules/tdd.md` for the TDD discipline.

## Coded Rules

<!-- Stack-specific [QUAL-NNN] rules go here, populated per-project. Each rule follows the template:

### QUAL-NNN — <short title>

**Rule:** <one-sentence MUST/NEVER statement>

**Why:** <brief rationale tying to canonical card ID / PA-*>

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
