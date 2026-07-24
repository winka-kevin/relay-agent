# Security Standards

> **Status: Placeholder (tech-agnostic).** Populated per-project via the `W0-define-stack-standards` Foundation Spec issue, implemented through `/winka-eng-implement-spec`. Stack-specific coded rules (`[SEC-NNN]` with ✅/❌ examples) are written below the `## Coded Rules` heading once the project's platform architecture is locked.
>
> Candidate rules live in `.claude/references/standards-catalog/<stack>.md`. Error code schema: `.claude/rules/error-codes.md`.

This file is loaded by `agent-security` and `agent-code-quality-reviewer` during the Preflight Checklist. When only the tech-agnostic principles are present (no coded rules yet), reviews fall back to the principles below.

## Tech-Agnostic Principles

These principles apply regardless of stack. Coded rules below this section refine them with stack-specific code.

### Authentication & Authorization

- Every endpoint, command, or query declares its authorization requirement explicitly. Default-deny — never default-allow.
- Authorization checks run on the server, never solely on the client.
- Multi-tenant data access filters by tenant identity at the data layer, not the controller layer.
- Privilege escalation paths (e.g., role mutation, impersonation) require an additional authorization check beyond the standard endpoint guard.
- Session identifiers and tokens are invalidated on logout, password change, and privilege change.

### Input & Output

- All input crossing a trust boundary is validated against an explicit schema before use.
- Output rendered into HTML, SQL, OS shell, or another interpreter is escaped or parameterized for that interpreter.
- File uploads validate type, size, and target path before writing. Uploaded content is never executed.
- Error responses to clients do not include stack traces, internal paths, or library versions.

### Secrets & Sensitive Data

- Secrets never live in source code, build artifacts, container images, or logs.
- Secret retrieval happens at runtime from a managed secret store or environment-backed configuration provider.
- Personally identifying data and credentials are redacted before being written to any log sink.
- Cryptographic operations use the platform's vetted primitives — no hand-rolled crypto.

### Transport & Headers

- All external traffic uses TLS. Plain HTTP is acceptable only for localhost development.
- Security-relevant headers (HSTS, content-type options, referrer policy, framing policy) are set explicitly, not relied upon as framework defaults.
- CORS allow-lists name specific origins. Wildcards are never paired with credentials.

### Dependencies

- Direct dependencies are pinned to specific versions.
- New direct dependencies require a deliberate addition, not a transitive pickup.
- Known-vulnerable versions surface during build and block release until updated.

## Coded Rules

<!-- Stack-specific [SEC-NNN] rules go here, populated per-project. Each rule follows the template:

### SEC-NNN — <short title>

**Rule:** <one-sentence MUST/NEVER statement>

**Why:** <brief rationale tying to canonical card ID / PA-* / threat model>

**✅ Correct:**
```<language>
<example>
```

**❌ Wrong:**
```<language>
<example>
```

**Exceptions:** <when the rule does not apply, or "None">

**References:** <canonical card ID (e.g. <AREA>-<CONCERN>-NN)>, PA-<id>, OWASP A0X:YYYY (if applicable)

-->
