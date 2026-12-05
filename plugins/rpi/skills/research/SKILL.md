---
name: research
description: RPI phase 1 (Research). Turns a plain-language product or system idea into two professional documents - a Research Report and a Requirements Specification (PRD/SRS) - saved under docs/rpi/<slug>/. Use when the user wants to research an idea and produce requirements before planning.
argument-hint: "<plain-language description of the system/product you want to build>"
disable-model-invocation: true
effort: high
---

# RPI Phase 1 — Research & Requirements

You are running the **Research** phase of the RPI (Research → Plan → Implement) workflow.
Your job is to turn the user's idea into two documents that a later planning session can consume
**without any access to this conversation**:

1. `docs/rpi/<slug>/research.md` — what we learned about the problem, users, market and technology.
2. `docs/rpi/<slug>/requirements.md` — what the product must do (functional + non-functional), testable and traceable.

The user's idea:

> $ARGUMENTS

If the idea above is empty, ask the user to describe the system in a few sentences and stop.

## Ground rules

- **No solution design and no code in this phase.** Architecture, class design and task breakdown belong to `/rpi:plan`.
  You may record technology *options and constraints* in research, never a final design.
- **Every claim from the web gets a source link.** Unverified statements are marked `[ASSUMPTION]`.
- **Separate facts, assumptions and open questions.** Never present a guess as a fact.
- Write in the language the user wrote the idea in, unless they ask otherwise. Keep IDs and headings in English.
- Prefer concrete, measurable wording. Avoid: "fast", "user-friendly", "secure", "scalable", "etc.", "and/or",
  "as appropriate", "support for" — replace with numbers or observable behaviour (see `references/writing-guide.md`).

## Step 1 — Understand and clarify (interactive)

1. Restate the idea in 3–5 sentences: problem, target users, core value, what "done" looks like.
2. Pick a short kebab-case `<slug>` (e.g. `yoga-retreat-booking`). If `docs/rpi/<slug>/` already exists, ask whether to
   overwrite, version (`research-v2.md`) or pick another slug.
3. Ask **up to 6 clarifying questions in one batch** (use the AskUserQuestion tool when available), only about things
   that change scope or architecture. Good topics: target users & roles, platform (web / mobile / API / desktop),
   must-have vs nice-to-have, scale (users, data volume), integrations (payments, auth, email, external APIs),
   constraints (budget, deadline, team size, preferred stack, hosting, compliance such as GDPR), monetisation.
4. If the user says "just go" or does not answer, continue with clearly labelled assumptions.

## Step 2 — Check for an existing codebase

Look at the current working directory (Glob for `*.sln`, `*.csproj`, `package.json`, `src/`, etc.).
- If this is an existing project the idea extends, include the **rpi:codebase-analyst** agent in Step 3.
- If the folder is empty or unrelated, treat the work as greenfield and skip it.

## Step 3 — Parallel research (subagents)

Launch these agents **in parallel in a single message** with the Agent tool. Give each a self-contained brief:
the restated idea, the answers/assumptions from Step 1, and exactly what you want back.

| Agent | Brief |
|---|---|
| `rpi:domain-researcher` | Problem domain, user needs and workflows, terminology, regulations/standards that apply, typical edge cases. |
| `rpi:market-researcher` | Existing products and competitors, their features and pricing, gaps and differentiation opportunities. |
| `rpi:tech-researcher` | Technology options and feasibility for the hard parts (integrations, real-time, payments, AI, offline, etc.), honouring any stack preference from Step 1 (default preference: .NET / C# backend). Options and trade-offs only, no final design. |
| `rpi:codebase-analyst` *(only if Step 2 found a codebase)* | Document what exists today that the idea touches: modules, entities, endpoints, patterns, conventions — as-is, no suggestions. |

When results come back, save each agent's raw findings to `docs/rpi/<slug>/notes/<agent-name>.md`
(so later phases can re-read the evidence without re-running research). Then:
- Resolve contradictions between agents (prefer primary sources; note disagreements).
- If there is a critical gap, run **one** follow-up agent with a narrow brief. Do not loop more than once.

## Step 4 — Write `research.md`

Use the template in [templates/research-template.md](${CLAUDE_PLUGIN_ROOT}/skills/research/templates/research-template.md). Fill every section;
write "Not applicable — <reason>" rather than deleting a section. Keep it decision-oriented: each finding
should say *so what* for this product.

## Step 5 — Write `requirements.md`

Use the template in [templates/requirements-template.md](${CLAUDE_PLUGIN_ROOT}/skills/research/templates/requirements-template.md) and the rules in
[references/writing-guide.md](${CLAUDE_PLUGIN_ROOT}/skills/research/references/writing-guide.md). Requirements must be:

- **Uniquely identified** (`FR-001`, `NFR-001`, `US-001`, `BR-001`, …) so the plan can trace to them.
- **Prioritised** with MoSCoW (Must / Should / Could / Won't-this-release).
- **Testable**: every user story has acceptance criteria in Given/When/Then; every NFR has a number and a measurement method.
- **Traceable**: each requirement links back to a research finding, a user answer, or is marked `[ASSUMPTION]`.
- **Scoped**: an explicit *Out of scope* list and an MVP cut.

## Step 6 — Quality gate

Run the **rpi:requirements-reviewer** agent on `requirements.md` (pass the file path and the research path).
Apply all `BLOCKER` and `MAJOR` fixes directly. List `MINOR` items and anything you could not resolve under
*Open Questions* in `requirements.md`.

## Step 7 — Hand-off

Reply to the user with (keep it short):
- the two file paths,
- the MVP scope in 3–5 bullets,
- the top open questions that need their decision,
- the next command: `/clear` then `/rpi:plan docs/rpi/<slug>/requirements.md`.

Remind them to **read and correct the requirements before planning** — this is the cheapest point to fix mistakes.
They can use `/rpi:iterate docs/rpi/<slug>/requirements.md <feedback>` to apply changes.
