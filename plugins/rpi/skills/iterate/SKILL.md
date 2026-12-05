---
name: iterate
description: Applies the user's feedback to an existing RPI document (research.md, requirements.md or plan.md) with surgical edits, keeps IDs and traceability consistent, bumps the version and logs the change. Use when the user wants to correct or extend an RPI document instead of regenerating it.
argument-hint: "<path to research.md | requirements.md | plan.md> <your feedback>"
disable-model-invocation: true
---

# RPI — Iterate on a document

Input: `$ARGUMENTS` — first a document path, then free-text feedback.

1. Read the target document fully, plus its siblings in the same `docs/rpi/<slug>/` folder that it depends on
   (requirements → research; plan → requirements + research).
2. Restate the requested changes as a short numbered list. If any item is ambiguous or conflicts with another document,
   ask before editing.
3. Only if the feedback needs new facts (e.g. "check if Stripe works in Serbia"), run **one** focused research agent
   (`rpi:domain-researcher`, `rpi:market-researcher` or `rpi:tech-researcher`). Do not redo the whole research.
4. Apply **surgical edits** (Edit tool), not a rewrite:
   - Never renumber existing IDs. New items get the next free ID; removed items become `~~FR-012~~ (removed <date>: reason)`.
   - Keep the traceability matrix, MVP cut and open questions consistent with the change.
   - If requirements change and a `plan.md` already exists, list the plan phases that are now affected (don't edit the
     plan unless asked).
5. Bump `version` in the frontmatter (0.1 → 0.2), set `status: draft`, and add a row to the review/implementation log.
6. If the document is `requirements.md`, run **rpi:requirements-reviewer**; if `plan.md`, run **rpi:plan-reviewer** — only on the
   changed sections — and fix BLOCKER/MAJOR findings.
7. Reply with a short change summary (what changed, by ID) and any downstream impact.
