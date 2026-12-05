# rpi — Research → Plan → Implement for Claude Code

Turns a plain-language description of a system you want to build into professional documents first, then verified code.

```
/rpi:init                                  once per project
/rpi:research "<your idea>"                → docs/rpi/<slug>/research.md + requirements.md
   (review, fix with /rpi:iterate)   /clear
/rpi:plan docs/rpi/<slug>/requirements.md  → docs/rpi/<slug>/plan.md
   (review)                          /clear
/rpi:implement docs/rpi/<slug>/plan.md next   → one phase: code + tests, then you verify
   (repeat per phase)                /clear
/rpi:validate docs/rpi/<slug>/plan.md      → validation-report.md
```

## Skills
| Command | What it does |
|---|---|
| `/rpi:init [stack notes]` | Adds an RPI section (stack, conventions) to `CLAUDE.md`, creates `docs/rpi/`, optionally adds permission rules |
| `/rpi:research <idea>` | Clarifying questions → parallel domain, market and tech research → `research.md` + `requirements.md` (EARS requirements, Gherkin acceptance criteria, NFR targets, MoSCoW, traceability) → requirements review |
| `/rpi:plan <requirements.md>` | Confirms stack and decisions → architecture options and ADRs → phase outline for your approval → `plan.md` with checkbox tasks and Automated/Manual success criteria → plan review |
| `/rpi:implement <plan.md> [phase N\|next\|all]` | Implements one phase, runs build and tests, gets a code review, ticks the plan, logs deviations, stops for your manual check |
| `/rpi:validate <plan.md>` | Independent check that every requirement has code and tests |
| `/rpi:iterate <doc> <feedback>` | Edits a document in place, keeps IDs stable, bumps the version |

All skills run only when you call them.

## Agents
| Agent | Used in | Model | Role |
|---|---|---|---|
| `rpi:domain-researcher` | research | sonnet | Users, workflows, business rules, regulations |
| `rpi:market-researcher` | research | sonnet | Competitors, pricing, gaps |
| `rpi:tech-researcher` | research | sonnet | Technology options, APIs, licences, costs (.NET by default) |
| `rpi:codebase-analyst` | research, plan, implement | sonnet | Documents existing code with file:line references |
| `rpi:requirements-reviewer` | research, iterate | opus | Ambiguity, testability, gaps |
| `rpi:solution-architect` | plan | opus | Architecture options, ADRs, data model, API outline |
| `rpi:plan-reviewer` | plan, iterate | opus | Requirement coverage, phase quality, often-forgotten work |
| `rpi:verifier` | implement, validate | haiku | Runs build/test/lint and returns a short summary |
| `rpi:code-reviewer` | implement, validate | sonnet | Plan adherence, correctness, security, .NET/EF Core pitfalls |

## Customising
Change default stack lines in `agents/tech-researcher.md`, `agents/solution-architect.md` and `skills/plan/SKILL.md`;
document formats in `skills/*/templates/`; model per agent in each agent's `model:` line.
Per-project stack and conventions belong in the project's `CLAUDE.md` (written by `/rpi:init`).

The RPI method comes from HumanLayer's research/plan/implement workflow for Claude Code.
