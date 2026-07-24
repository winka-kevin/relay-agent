# Test-Maturity Ladder

Right-sizes test rigor to the change in front of you. Not every change deserves the same testing effort: a copy tweak needs none, a CRUD write needs data-integrity guarantees, and an infra change needs to be proven in a real environment. This ladder defines **six cumulative maturity levels** and maps them to the unified **lane** (Trivial / Standard / Deep / Comprehensive / Maximum) plus a set of **risk overrides** that can pull the level above the lane default. The goal is calibrated effort — enough rigor for the risk, no busywork beyond it.

The levels are **cumulative**: each level includes everything below it. Selecting **L4** means L1, L2, L3, and L4 all apply (to the extent each level's "applies when" condition is met).

## The Six Levels

| Level | Name | Applies when | What it verifies |
|-------|------|--------------|------------------|
| **L1** | Functional | Always (any change with new behavior) | Behavioral correctness through the public interface — the TDD RED→GREEN tests (`.claude/rules/tdd.md`). The floor for any change with new behavior. |
| **L2** | Data-integrity | The change creates / mutates / deletes persisted data | Invariants and constraints hold; append-only / ledger rules are respected; operations are idempotent; no partial writes survive a failure. |
| **L3** | Reportable | Stakeholder reporting / audit output depends on the change | The data feeding reports, exports, dashboards, and audit trails is correct and complete. |
| **L4** | Performance | The path has an SLA / latency or throughput budget | The budget is met under representative input — cite numbers, not adjectives (`.claude/rules/standards/performance.md`). |
| **L5** | Stress | The path is mission-critical | Behavior holds under load, concurrency, resource exhaustion, and failure injection. |
| **L6** | Infra-verified | Infra changes (CI, Dockerfiles, deploy config, migrations-as-infra, health checks) | The change is verified in a real / representative environment — CI matrix runs green, `/healthz` smoke passes, the container builds and boots, the migration applies and rolls back. |

## Selecting the Level

The level is selected from two inputs: the **lane** (the default) and the **risk overrides** (which can raise it). Take the lane default, then apply every override that fires, and use the **highest** resulting level.

### Default mapping by lane

| Lane | Default maturity |
|------|------------------|
| **Trivial** | none (no new behavior) |
| **Standard** | L1 |
| **Deep** | L1–L2 |
| **Comprehensive** | L1–L4 |
| **Maximum** | up to L6 |

### Risk overrides

These apply on **any** lane and can pull the level **above** the lane default. They never pull it below — an override raises the floor, it cannot lower it.

- **Data-mutating** (creates / mutates / deletes persisted data) ⇒ at least **L2**.
- **Has an SLA** (latency or throughput budget) ⇒ at least **L4**.
- **Infra change** (CI, Dockerfiles, deploy config, migrations-as-infra, health checks) ⇒ at least **L6 (infra-verified)**.

**Why overrides exist (grounding rationale):** a low-complexity infra issue — say, adding a CI matrix plus a nightly `/healthz` smoke check — carries little behavioral complexity and would default to **L1** by lane alone. But "it builds locally" is not evidence the CI change works. The **infra ⇒ L6** override correctly forces the infra-verified testing the issue actually demands: the matrix must run green and the smoke check must pass in the representative environment. Lane measures cognitive complexity; risk overrides measure consequence. Both must be honored.

## Who Selects / Who Consumes

- **The architect selects** the maturity level in **P1**, after confirming the lane. It records the selected level in the plan under the `### Test Plan` heading, naming the lane default and any risk override that fired.
- **`/winka-eng-implement-spec`** honors the recorded level in **P2** (which test categories to drive) and **P3** (which categories the review expects to see covered).
- **`/winka-eng-write-tests`** honors the recorded level when deciding which categories of tests to write.
- **`/winka-eng-run-tests`** honors the recorded level when deciding which test categories / suites to run and verify.
