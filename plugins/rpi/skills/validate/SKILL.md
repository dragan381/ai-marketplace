---
name: validate
description: Validates an implementation against its plan.md and requirements.md - runs all automated checks, verifies every requirement in the traceability table is implemented and tested, and writes a validation report. Use after /rpi:implement finishes one or all phases.
argument-hint: "<path to plan.md> [phase N]"
disable-model-invocation: true
---

# RPI — Validate implementation

Input: `$ARGUMENTS` (plan path, optional `phase N` to limit scope).

1. Read `plan.md` and `requirements.md` fully.
2. Run the **rpi:verifier** agent with every *Automated success criteria* command from the phases in scope, plus a full
   `dotnet build` / `dotnet test` (and frontend build/test/lint if present).
3. Run the **rpi:code-reviewer** agent in *validation mode*: for each requirement ID in scope, find the implementing code and
   the test(s) that prove it (file:line). Ask it to report requirements with no code, no test, or behaviour that
   contradicts acceptance criteria.
4. Check plan hygiene: unchecked tasks in completed phases, missing *Implementation log* entries, deviations not logged.
5. Write `docs/rpi/<slug>/validation-report.md`:

```
# Validation report — <product> — <date>
**Scope:** phases …   **Verdict:** PASS | PASS WITH ISSUES | FAIL

## Automated checks
| Command | Result | Notes |

## Requirement coverage
| ID | Implemented at | Tested by | Status (✅/⚠️/❌) | Notes |

## Deviations from plan
## Issues found
| # | Severity | Description | Suggested fix |

## Manual checks still required
- [ ] …
```

6. Reply with the verdict, counts of ✅/⚠️/❌, top issues, and the manual checks the user should still perform.
   Do not fix code in this skill unless the user asks — validation should be independent.
