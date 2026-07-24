---
name: winka-eng-run-tests
description: Run the project tests. Optionally specify a test file, pattern, or test suite to run.
argument-hint: test-file-or-pattern
---

# Run Tests

**Delegation:** This skill MUST be executed by the `agent-tester` subagent. When this skill is invoked, immediately launch the `agent-tester` agent (via the Agent tool with `subagent_type: "agent-tester"`, `model: "sonnet"`) and pass it the full instructions below along with any user-provided arguments. Do not run tests directly in the main conversation.

---

Execute the project's test suite to validate code quality and functionality.

## Check Arguments
If an argument is provided, it should be:
- A specific test file path (e.g., `src/utils/__tests__/helpers.test.ts`)
- A test pattern or glob (e.g., `components/**/*.test.js`)
- A test suite name or filter (e.g., `auth`, `api`)

If no argument is provided, run the entire test suite.

## Detect Test Framework
Before running tests, identify the test runner using the framework detection logic in the `agent-tester` system prompt section titled "Test Framework Detection". Reference that table to match your project's configuration to the correct test command.

## Run Tests
Execute the appropriate command:
```bash
# Most common - npm/yarn/bun test
npm test

# With specific file/pattern
npm test -- <file-or-pattern>

# Or use the configured test script from package.json
```

## Interpret Results
Apply the **Output Discipline** rule from `.claude/rules/quality-standards.md`:
- **Success** → one-line summary (e.g. `✓ 247 tests passed in 3.2s`)
- **Failure** → surface full output verbatim so the failure is debuggable
- Coverage info: include only when explicitly requested or when the run was an audit

Do not paste full passing output into the conversation — passing test logs flood context and push the model out of its smart zone.

## Honor the Test-Maturity Level
When the plan or issue records a test-maturity level (per `.claude/rules/test-maturity-ladder.md`), it informs which test categories / suites to run and verify — e.g. data-integrity (L2), performance/SLA (L4), stress (L5), or infra-verified (L6) suites in addition to the functional (L1) tests. Run and verify the categories the recorded level (lane default + risk overrides) requires.

## Important Notes
- Produce a handoff summary if invoked as part of a multi-agent workflow

## Target
$ARGUMENTS
