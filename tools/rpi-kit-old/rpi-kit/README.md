# RPI Kit for Claude Code

A Claude Code setup for **Research → Plan → Implement**, built for this flow: you describe a system in plain language,
and you get professional documents first, then working code.

```
"I want a booking platform for yoga retreats…"
        │
        ▼  /rpi-research            (5 agents)
docs/rpi/<slug>/research.md  +  requirements.md
        │   you review → /rpi-iterate to correct
        ▼  /rpi-plan                (2 agents)
docs/rpi/<slug>/plan.md   (phases, ADRs, data model, API, tests, success criteria)
        │   you review
        ▼  /rpi-implement … next    (3 agents)   ← repeat per phase, you verify each one
code + tests, ticked plan, implementation log
        │
        ▼  /rpi-validate
docs/rpi/<slug>/validation-report.md
```

## What's inside

### Skills (you run these as slash commands)
| Skill | Phase | What it does |
|---|---|---|
| `/rpi-research <idea>` | Research | Asks you clarifying questions, runs research agents in parallel, writes `research.md` + `requirements.md`, runs a review pass on the requirements |
| `/rpi-plan <requirements.md>` | Plan | Confirms stack and decisions with you, gets architecture options, shows you the phase outline, writes `plan.md`, runs a review pass on the plan |
| `/rpi-implement <plan.md> [phase N\|next\|all]` | Implement | Implements one phase, runs build and tests, gets a code review, ticks checkboxes, then stops so you can verify by hand |
| `/rpi-validate <plan.md>` | Implement | Independent end-to-end check: every requirement mapped to code and tests |
| `/rpi-iterate <doc> <feedback>` | Any | Edits a document in place: IDs stay stable, version is bumped, the change is logged |

All five are set to `disable-model-invocation: true`, so they only run when **you** call them. Claude never starts
a phase on its own.

### Agents (Claude hands work to these; each one has its own context window)
| Agent | Phase | Model | Tools | Role |
|---|---|---|---|---|
| `domain-researcher` | R | sonnet | web + read | User needs, workflows, business rules, regulations (GDPR, payments, WCAG) |
| `market-researcher` | R | sonnet | web + read | Competitors, features, pricing, review complaints, gaps |
| `tech-researcher` | R | sonnet | web + read | Technology options, APIs, licences, costs, feasibility (.NET by default) |
| `codebase-analyst` | R / P / I | sonnet | read + read-only bash | Documents existing code as it is, with file:line references |
| `requirements-reviewer` | R | opus | read | Ambiguity, testability, gaps, traceability (BLOCKER/MAJOR/MINOR) |
| `solution-architect` | P | opus | read + web | 2–3 architecture options, recommendation, ADRs, data model, API outline |
| `plan-reviewer` | P | opus | read | Coverage of requirements, phase quality, success criteria, things often forgotten |
| `verifier` | I | haiku | bash + read | Runs build/test/lint and returns a short pass/fail summary |
| `code-reviewer` | I | sonnet | read + read-only bash | Checks plan adherence, correctness, security, .NET/EF Core pitfalls, test quality |

Agents are kept in subfolders (`agents/research`, `agents/planning`, `agents/implementation`) to keep them organised.
Claude Code scans these folders recursively and identifies each agent by its `name`, not by its path.

### Templates and guides
- `skills/rpi-research/templates/research-template.md`: market, domain and technology research report
- `skills/rpi-research/templates/requirements-template.md`: PRD/SRS with FR (EARS), user stories (Gherkin), NFR with targets, MoSCoW, traceability
- `skills/rpi-research/references/writing-guide.md`: EARS patterns, a weak-word list, INVEST, NFR checklist
- `skills/rpi-plan/templates/plan-template.md`: architecture, ADRs, data model, API contracts, test strategy, phases with Automated/Manual success criteria

## Install (Windows, no CLI needed)

**Option A: per project (recommended, and shareable with your team through git)**
1. Copy the `.claude` folder from this kit into your project's root folder. If the project already has a `.claude`
   folder, copy `agents` and `skills` into it.
2. Copy the contents of `CLAUDE.md` into your project's `CLAUDE.md` (create it if it doesn't exist) and edit the
   stack and conventions sections.
3. Optional: rename `.claude/settings.example.json` to `settings.json` (or merge it into your existing file) so you
   aren't asked for permission on every web fetch and `dotnet test`. Review the allow list first.

**Option B: for all your projects**
Copy `agents` and `skills` into `%USERPROFILE%\.claude\` (for example `C:\Users\Dragan\.claude\agents`).

Then open the project in Claude Code (Desktop app → Code, the VS Code extension, or the terminal) and type `/rpi`.
The five skills should appear in the menu. Agents appear in the `@` mention list.

## How to use it well

1. **Clear context between phases.** Run `/clear` after each phase. The documents carry everything the next phase
   needs; this matters most before implementation.
2. **Review the requirements yourself.** This is the cheapest point to catch a mistake. Fix them with
   `/rpi-iterate docs/rpi/<slug>/requirements.md "Guests must also be able to …"`.
3. **One phase per session when implementing.** Use `/rpi-implement docs/rpi/<slug>/plan.md next`, check the manual
   criteria, commit, `/clear`, then run it again.
4. **Say "just go"** if you don't want the clarifying questions. The skills will then record assumptions instead of asking.
5. **A good first prompt** names the users, the platform, the must-have features, any integrations and your
   constraints. Example:
   `/rpi-research A web platform where yoga teachers in Serbia publish retreats and guests book and pay online (card, EUR/RSD). Teachers manage capacity and waitlists; guests get email reminders. .NET backend, React frontend, hosted cheaply in the EU. MVP in 6 weeks, solo developer.`

## Customising
- **Stack:** edit the default stack lines in `tech-researcher.md`, `solution-architect.md`, `rpi-plan/SKILL.md`, and
  your `CLAUDE.md`.
- **Document format:** edit the templates. The skills fill whatever sections the templates contain.
- **Cost and speed:** change `model:` in an agent (`haiku` is cheapest, `opus` is strongest). Reviewers use opus
  because catching gaps is where a stronger model pays off.
- **Company standards:** add files under a skill's `references/` folder and link them from its `SKILL.md`. Claude
  loads them only when they're needed.

## Where to find more agents and skills
- Official docs: subagents at https://code.claude.com/docs/en/sub-agents, skills at https://code.claude.com/docs/en/skills
- Anthropic's skills repo: https://github.com/anthropics/skills (install with `/plugin marketplace add anthropics/skills`)
- Where RPI comes from: HumanLayer's `.claude/commands` and agents at https://github.com/humanlayer/humanlayer/tree/main/.claude/commands
- RPI packages you can compare against: https://github.com/acampb/claude-rpi-framework, stepwise-dev (`nikeyes`), Catalyst
- Large agent collections: https://github.com/VoltAgent/awesome-claude-code-subagents
- Curated list of everything: https://github.com/hesreallyhim/awesome-claude-code

## Making your own
- **Agent:** add a `.md` file to `.claude/agents/` with frontmatter (`name`, `description`, and optionally `tools`,
  `model`, `color`, `skills`, `memory`) followed by a system prompt. You can also ask Claude Code: *"Create a subagent
  in .claude/agents that …"*.
- **Skill:** add a folder `.claude/skills/<name>/SKILL.md` with frontmatter (`name`, `description`, and optionally
  `argument-hint`, `disable-model-invocation`, `allowed-tools`, `context: fork`, `agent`) and instructions. Use
  `$ARGUMENTS` for user input. Supporting files go next to it. Keep `SKILL.md` under 500 lines.
- Rule of thumb: a **skill** is a procedure *you* trigger, or knowledge Claude loads when it's relevant. An **agent**
  is a specialist with its own context window and tool limits, which a skill (or Claude) hands work to.
