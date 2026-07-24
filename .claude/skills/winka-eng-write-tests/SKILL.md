---
name: winka-eng-write-tests
description: Add comprehensive tests for code areas. Write unit tests, integration tests, and edge case tests following project conventions.
argument-hint: file-or-component
---

# Write Tests

**Delegation:** This skill MUST be executed by the `agent-tester` subagent. When this skill is invoked, immediately launch the `agent-tester` agent (via the Agent tool with `subagent_type: "agent-tester"`, `model: "sonnet"`) and pass it the full instructions below along with any user-provided arguments. Do not write tests directly in the main conversation.

---

Add or update tests for the specified code area.

## Check Arguments
If no argument is provided, stop and ask the user what file or component to test. Do not proceed without a target.

## Detect Test Framework
Before writing tests, identify the test runner and assertion library in use. Reference the "Test Framework Detection" table in the `agent-tester` system prompt for the canonical framework and configuration detection process. If no framework is detected and no existing tests exist, ask the user which test framework to use before proceeding.

## Find Existing Tests
Before writing any tests, search the codebase for existing test files related to the target:
- Look for files matching patterns like `*.test.*`, `*.spec.*`, `*_test.*`, `test_*.*`, `__tests__/**`
- Search by the target name or component to find related test files

## Handle Existing Tests
If an existing test file is found:
- **Stop and ask the user** whether they want to:
  a. Update the existing test file
  b. Add a new test file alongside it
- Do NOT proceed until the user confirms their choice

If no existing test file is found, proceed directly to writing new tests.

## Guidelines
- Follow existing test patterns in the codebase
- Test naming: should_[expected]_when_[condition]
- Include happy path and edge cases
- Mock external dependencies
- Aim for meaningful coverage, not 100%
- After writing tests, run `/winka-eng-run-tests` to confirm all tests pass

## Test Types to Consider
- Unit tests for individual functions
- Integration tests for component interactions
- Edge case tests for boundary conditions
- Error handling tests

## Honor the Test-Maturity Level
When the plan or issue records a test-maturity level (per `.claude/rules/test-maturity-ladder.md`), honor it when deciding which categories of tests to write — L1 functional always; add L2 data-integrity, L3 reportable, L4 performance, L5 stress, or L6 infra-verified tests when the recorded level (lane default + risk overrides) calls for them. If no level is recorded, default to L1 functional plus the categories above.

## Review Pass
After writing tests, the orchestrator should launch `agent-code-quality-reviewer` (model: `sonnet`) as a reviewer with:
- The handoff summary from the test writing phase
- The test files that were created/modified
- Instructions to evaluate test quality, naming conventions, meaningful assertions, and coverage

If the reviewer finds CRITICAL issues with the tests (e.g., tests that don't actually assert anything, incorrect test logic), fix them before reporting completion. Maximum 2 review iterations.

## Important Notes
- Produce a handoff summary if invoked as part of a multi-agent workflow

## Target
$ARGUMENTS
