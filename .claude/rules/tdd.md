# Test-Driven Development

Adapted from Matt Pocock's TDD patterns. These rules apply to `/winka-eng-implement-spec` and `/winka-eng-implement-request` during the implementation pass (P2).

## Core Philosophy

Tests verify **behavior through public interfaces**, not implementation details. Code can be restructured entirely; good tests survive refactors because they don't care how the system works internally — only what it does.

## Vertical Slices (Tracer Bullets)

**Mandate:** Write tests incrementally, one behavior at a time. RED → GREEN per cycle. Never write all tests first, then all code.

> **Trivial-lane exemption (OD-5/OD-4):** A `Trivial`-lane change (mechanical, **no new behavior** — rename, config, string/copy, dependency bump, doc-only; ≤2 files; no cross-cutting standards-card hit; Security=No, Design=No) is **exempt from the RED→GREEN mandate**. There is no new behavior to drive with a test, so the implementer applies the mechanical change directly. Every other lane (Standard / Deep / Comprehensive / Maximum) runs the full TDD cycle below. See the Lane Router in `.claude/skills/winka-eng-implement-spec/SKILL.md` (Step 5b.3).

```
WRONG (horizontal slicing):
  RED phase:   write test1, test2, test3, test4
  GREEN phase: write impl1, impl2, impl3, impl4

RIGHT (vertical slices):
  RED→GREEN: test1 fails → impl1 passes → move to test2
  RED→GREEN: test2 fails → impl2 passes → move to test3
  ...
```

**Why:** Tests written in bulk test imagined behavior, not actual behavior. You end up testing data shapes rather than user-facing capabilities. Your tests become insensitive to real behavior changes.

**Inseparable-pair exception:** The only exception to one-test-at-a-time is an *inseparable pair* driven by a single indivisible code change (e.g. the found / not-found branches of one lookup): write both tests RED-first together, then GREEN. Cap at ≤2–3 assertions, same unit, adjacent Test Plan rows. This is "one behavior, two assertions," not bulk test-first.

## Good Tests vs. Bad Tests

> **Note on examples:** Code examples below are shown in TypeScript/Jest for concreteness. The principles are language-agnostic — translate to your stack's idioms (e.g., pytest fixtures in Python, table-driven tests + `gomock` boundaries in Go, RSpec/`double` in Ruby). The rules are about test *behavior*, not syntax.

### Good Tests
- Describe behavior users/callers care about (WHAT, not HOW)
- Test through **public interfaces only** — no mocking of internal modules
- Survive internal refactors where behavior doesn't change
- One logical assertion per test (focused)
- Would not fail if internal structure changed but observable behavior didn't

Example:
```typescript
// GOOD: Tests observable behavior through the public interface
test("checkout succeeds with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, payment);
  expect(result.status).toBe("confirmed");
});
```

### Bad Tests (Implementation-Detail Tests)

- Mock internal collaborators or private methods
- Test HOW the system works, not WHAT it does
- Break when refactoring without behavior change
- Verify through external means instead of using the interface

Example (BAD):
```typescript
// BAD: Tests implementation detail (mocks internal collaborator)
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});

// BAD: Verifies via external query instead of interface
test("createUser saves to database", async () => {
  await createUser({ name: "Alice" });
  const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
  expect(row).toBeDefined();
});

// GOOD: Verifies through interface
test("createUser makes user retrievable", async () => {
  const user = await createUser({ name: "Alice" });
  const retrieved = await getUser(user.id);
  expect(retrieved.name).toBe("Alice");
});
```

**Warning signs:** Test breaks when you refactor but behavior hasn't changed → you're testing implementation, not behavior.

## Mocking Rules

Mock **only at system boundaries**:
- External APIs (payment, email, etc.)
- Databases (prefer test databases when possible)
- Time / randomness
- Filesystem (sometimes)

**Never mock:**
- Your own classes or modules
- Internal collaborators
- Anything you control

Internal mocking couples tests to implementation and breaks during refactors.

## Interface Design for Testability

### 1. Accept dependencies, don't create them
```typescript
// Testable — dependency injected
function processOrder(order, paymentGateway) { }

// Hard to test — creates dependency internally
function processOrder(order) {
  const gateway = new StripeGateway();
}
```

### 2. Return results instead of mutating state
```typescript
// Testable — returns the result
function calculateDiscount(cart): Discount { }

// Hard to test — mutates cart in place
function applyDiscount(cart): void {
  cart.total -= discount;
}
```

### 3. Keep surface area small
- Fewer public methods = fewer tests needed
- Simpler parameters = easier test setup
- Complex logic hidden behind simple interfaces = deep modules

## Implementation Cycle

For each behavior in the Test Plan (in order):

### 1. RED
Write one failing test for this behavior using the public interface:
- Test describes observable behavior
- Uses public API only
- No mocking of internal collaborators
- Run test — confirm it fails
- For compiled languages (e.g. .NET), if the test references types/methods that do not yet exist, first write a **minimal compiling stub** (e.g. `throw new NotImplementedException();`) so the test **compiles and fails on its assertion**, not on a compile error. The stub is RED scaffolding — real logic still goes in GREEN.
- **Capture the failing-test output** (the assertion-failure text) verbatim — it becomes the `RED Evidence` for the P2 handoff so the P3 tester can confirm RED was a real assertion failure.

### 2. GREEN
Write minimal code to make the test pass — nothing more:
- Only implement what the test requires
- No speculative features
- No refactoring yet
- Run test — confirm it passes

### 3. REPEAT
Move to the next behavior in the Test Plan. Do not write all tests before moving to step 2.

### 4. REFACTOR (after all behaviors pass)
Once all behaviors are GREEN:
- Extract duplication
- Deepen modules (hide complexity, simplify interface)
- Apply SOLID principles where natural
- Never refactor while RED — get GREEN first
- Run full test suite after each refactor

### Output handling
Single-test runs during RED→GREEN are small and fine to show in full. Full-suite runs (after REFACTOR or before completion) follow the **Output Discipline** rule in `.claude/rules/quality-standards.md` — green = one-line summary, red = full output. Do not paste hundreds of passing test lines into the conversation.

## Test Plan Structure

The architect (P1) produces a `### Test Plan` section listing behaviors in priority order:

```markdown
### Test Plan
| # | Behavior to test | Why critical |
|---|-----------------|--------------|
| 1 | User can add item to cart | Core path |
| 2 | Cart total recalculates when item removed | Correctness |
| 3 | Discount applies to cart total | Key feature |
```

Rules:
- Each row is ONE RED→GREEN cycle
- Behaviors describe WHAT (through public interface), not HOW
- Ordered by priority: critical paths first, edge cases later
- Only behaviors listed here get tests; no speculative tests

## Code Review Checklist (P3)

When reviewing implementation for TDD compliance:

- [ ] Tests use public interfaces only — no mocking internal collaborators
- [ ] Tests describe behavior (WHAT), not implementation (HOW)
- [ ] Each test would survive a refactor where behavior doesn't change
- [ ] Mocks appear only at system boundaries
- [ ] No speculative tests (all tests correspond to Test Plan rows)
- [ ] RED phase respected — tests written before the code they cover
- [ ] **RED Evidence present** — the P2 handoff carries a `RED Evidence` section with the captured assertion-failure output for each Test Plan row. If it is missing, or shows compile errors instead of assertion failures, RED was not demonstrated.

**Severity:**
- Implementation-detail test (mocks internal, tests call counts, breaks on refactor): **CRITICAL**
- Test missing from Test Plan: **MAJOR**
- Test verifies via external means instead of interface: **CRITICAL**
- RED Evidence missing or showing a compile error instead of an assertion failure: **CRITICAL**

## When This Rule Applies

- `/winka-eng-implement-spec` — P2 implementation pass
- `/winka-eng-implement-request` — P2 implementation pass
- Architecture planning (P1) must produce a Test Plan section
- Challenger (P0, P1) must verify Test Plan quality and coverage
- **`agent-tester` reviews the Test Plan in P1** (parallel with the challenger debate). Tester findings merge into the same CRITICAL/SUGGESTION pool that drives Round 2
- Code reviewer (P3) must validate TDD compliance
- **`agent-tester` validates TDD compliance in P3** (parallel with the code-quality reviewer). CRITICAL tester findings merge into the same fix loop (shared cap of 2 iterations)
