---
name: change-verifier
description: Verify a proposed code change against its stated requirements, focused tests, and regression risks before reporting completion.
---

# Change verifier

Use this skill after implementing a change or before reviewing a pull request. Work in the current repository; do not modify files unless the user requests fixes.

## Procedure

1. Identify the requested behavior and write observable acceptance criteria. If a requirement is ambiguous, flag it instead of assuming it is satisfied.
2. Inspect the diff and surrounding code. Note changed interfaces, dependencies, configuration, permissions, and potential regressions.
3. Locate the repository's documented test and lint commands. Run the smallest relevant tests first, then broader checks when practical. Do not install dependencies, expose secrets, or run destructive commands without authorization.
4. Add or recommend a regression case for each material behavior change. Cover the main path, boundary conditions, and failure behavior where applicable.
5. Record actual command results and distinguish observed evidence from static analysis. Never invent passing tests. If a check cannot run, explain why and what remains unknown.
6. Review the acceptance criteria one by one. Report remaining failures before marking the work complete.

## Report format

| Criterion | Status | Evidence |
| --- | --- | --- |
| Observable requirement | PASS / FAIL / NOT RUN | Test name, command result, or file reference |

Then provide:
- **Regressions:** material risks and the cases checked.
- **Limitations:** blocked or untested areas.
- **Verdict:** ready for review, changes required, or verification incomplete.

## Example

For a change that rejects negative quantities, verify a valid positive value, zero according to the specification, a negative value, and an invalid input type. If the test runner is unavailable, report NOT RUN rather than PASS.
