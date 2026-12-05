---
name: implement
description: RPI phase 3 (Implement). Executes an approved plan.md one phase at a time - writes code and tests, runs build/tests via the verifier agent, gets a code review, ticks checkboxes, logs deviations, then stops for human verification before the next phase. Use after /rpi:plan.
argument-hint: "<path to plan.md> [phase N | next | all]"
disable-model-invocation: true
effort: high
---

# RPI Phase 3 — Implement

Input: `$ARGUMENTS`

The first argument is the path to `docs/rpi/<slug>/plan.md`. The rest selects what to implement:
- `phase N` — implement that phase only (default if a phase is named).
- `next` or nothing — the first phase that still has unchecked `- [ ]` items.
- `all` — implement phases sequentially, but **still stop** after each phase if it has Manual success criteria.

If the path is missing, list `docs/rpi/*/plan.md` and ask which one.

## Ground rules
- The plan is the contract. Read `plan.md` **fully**, plus the requirement IDs it references in `requirements.md`.
  Read every existing file you will modify, completely, before editing it.
- Follow the ADRs, solution structure and conventions in the plan and in `CLAUDE.md`. Match existing code style.
- Small steps: implement → build → test, repeatedly. Never leave the solution in a non-building state at the end of a phase.
- Tests are part of the phase, not optional. Write tests for every acceptance scenario the phase covers.
- **Do not silently change the plan.** If reality differs (missing API, wrong assumption, better approach), stop and
  tell the user: what the plan says, what you found, what you propose. Continue only after agreement, then record the
  deviation in the plan's *Implementation log*.
- Never commit secrets. Use user-secrets / environment variables / `appsettings.Development.json` (git-ignored) as the
  plan specifies.
- Do not commit or push unless the user asks. Suggest a commit message at the end of each phase.

## Per-phase loop
1. **Resume check** — find checked `- [x]` items in the phase; trust them but verify quickly that the code exists.
   Start from the first unchecked item.
2. **Prepare** — list the files you will touch. If the phase relies on existing code you haven't seen, run the
   **rpi:codebase-analyst** agent on that area first.
3. **Implement** task by task. After each meaningful task, tick its checkbox in `plan.md` (`- [ ]` → `- [x]`).
4. **Verify (automated)** — run the **rpi:verifier** agent with the phase's *Automated success criteria* commands.
   Fix failures and re-run until green. If the same failure persists after 3 attempts, stop and report to the user.
5. **Review** — run the **rpi:code-reviewer** agent with: the plan path, the phase number, and the list of changed files
   (or `git diff` if the repo uses git). Fix all BLOCKER/MAJOR findings, re-run the verifier.
6. **Update the plan** — tick the Automated success criteria, add an entry to *Implementation log*
   (date, phase, summary, deviations, follow-ups), and update the *Traceability* status column.
7. **Stop for manual verification** — reply to the user with:
   - what was implemented (3–6 bullets) and files changed,
   - automated results (build/test summary),
   - the phase's **Manual success criteria** as a checklist with exact steps (URLs, commands, test data),
   - a suggested commit message,
   - next step: confirm manual checks, then `/rpi:implement <plan> next` (in a fresh session after `/clear` if the
     context is getting large).
   Do **not** start the next phase until the user confirms.

## When the whole plan is done
Suggest running `/rpi:validate docs/rpi/<slug>/plan.md` for an end-to-end check against requirements.
