---
name: plan
description: RPI phase 2 (Plan). Reads requirements.md and research.md from docs/rpi/<slug>/ and produces a phased, testable implementation plan (plan.md) with architecture, ADRs, data model, API contracts, tasks per phase and success criteria traced to requirement IDs. Use after /rpi:research, before /rpi:implement.
argument-hint: "<path to requirements.md> [extra instructions]"
disable-model-invocation: true
effort: high
---

# RPI Phase 2 — Implementation Plan

You are running the **Plan** phase of RPI. Input: `$ARGUMENTS`.

The first argument should be a path to `docs/rpi/<slug>/requirements.md`. If it is missing, list the folders in
`docs/rpi/` and ask which one to plan. Anything after the path is extra instruction from the user — follow it.

The plan you write must let a **fresh session with no memory of this conversation** implement the product phase by
phase. It is a contract: requirements say *what*, the plan says *how, in which order, and how we know it works*.

## Ground rules
- Read input files **completely** (no partial reads): `requirements.md`, `research.md`, everything in `notes/`.
- Do not re-do market/domain research. If a requirement is unclear, ask the user or record an assumption.
- No code beyond short illustrative snippets (signatures, DTO shapes, config keys). Real code belongs to `/rpi:implement`.
- Every phase must be **independently verifiable** and leave the system in a working, buildable state.
- Every Must requirement must map to at least one phase. Show it in the traceability table.
- Default stack if the requirements do not constrain it: .NET (current LTS), ASP.NET Core Web API, EF Core,
  PostgreSQL, xUnit + FluentAssertions-style assertions + Testcontainers for integration tests, React (Vite + TypeScript)
  or Blazor for UI. Confirm the stack with the user in Step 2 before committing to it.

## Step 1 — Absorb context
1. Read all input documents fully.
2. If code exists in the repo (or requirements mention an existing system), run the **rpi:codebase-analyst** agent on the
   areas the requirements touch. Save output to `docs/rpi/<slug>/notes/codebase-analyst-plan.md`.
3. Make a short list of: Must requirements, NFRs that drive architecture (performance, security, availability,
   multi-tenancy, offline), integrations, and open questions marked "blocking for plan".

## Step 2 — Align with the user (interactive, short)
Present in one message:
- Your understanding in 4–6 bullets.
- Blocking open questions (max 5) with your recommended answer for each.
- Proposed stack and hosting in 3–4 lines.
Ask the user to confirm or correct (AskUserQuestion tool when available). If they don't respond or say "go",
proceed with your recommendations and record them as decisions.

## Step 3 — Architecture options
Run the **rpi:solution-architect** agent with: paths to the docs, confirmed decisions, and the architecture-driving NFRs.
It returns 2–3 options with trade-offs and a recommendation. Pick one (or the user's choice) and record each significant
choice as an ADR in the plan (context → decision → consequences → alternatives).

## Step 4 — Phase outline first
Before writing the full plan, show the user the **phase outline** only: phase names, goal of each, requirement IDs
covered, rough size (S/M/L). Guidelines:
- Phase 0: solution skeleton, CI, conventions, health check, test harness (walking skeleton).
- Then vertical slices that each deliver user-visible value (prefer slice-by-feature over layer-by-layer).
- Cross-cutting concerns (auth, logging, error handling) land early, in the first phase that needs them.
- Hardening/NFR verification and deployment get their own phase near the end.
- Aim for phases of ~0.5–2 days of work; split anything bigger.
Get a quick confirmation, then continue. (If the user said "don't ask", continue directly.)

## Step 5 — Write `plan.md`
Write `docs/rpi/<slug>/plan.md` using [templates/plan-template.md](${CLAUDE_PLUGIN_ROOT}/skills/plan/templates/plan-template.md). For each phase include:
- goal, requirement IDs covered, dependencies on earlier phases;
- concrete changes grouped by project/folder with file paths (new vs modified);
- data model / migration changes; API contracts (method, route, request/response shape, status codes, auth);
- tests to write (unit / integration / e2e) mapped to acceptance criteria (US-xxx scenarios);
- **Success criteria split into Automated (commands that must pass) and Manual (what a human checks)**;
- risks and rollback notes for that phase.
All task lines are markdown checkboxes `- [ ]` so `/rpi:implement` can tick them off.

## Step 6 — Quality gate
Run the **rpi:plan-reviewer** agent with the plan path and requirements path. Fix all BLOCKER/MAJOR findings in the plan.
Add unresolved items to the plan's *Open Questions* section.

## Step 7 — Hand-off
Reply briefly with: plan path, the phase list (one line each), key ADRs, open questions, and the next step:
`/clear` then `/rpi:implement docs/rpi/<slug>/plan.md phase 0`.
Remind the user to review the plan — especially phase boundaries and success criteria — before implementing.
