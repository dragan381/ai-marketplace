# Project instructions — RPI workflow

<!-- Merge this into your project's CLAUDE.md (repo root). Keep it short; Claude reads it every session. -->

## Workflow
This project uses **RPI: Research → Plan → Implement**. Each phase produces a document that the next phase reads.
Start a fresh session (`/clear`) between phases so each one starts with a clean context.

| Phase | Command | Output |
|---|---|---|
| Research | `/rpi-research <idea>` | `docs/rpi/<slug>/research.md`, `requirements.md`, `notes/` |
| Plan | `/rpi-plan docs/rpi/<slug>/requirements.md` | `docs/rpi/<slug>/plan.md` |
| Implement | `/rpi-implement docs/rpi/<slug>/plan.md next` | code + tests, ticked plan, implementation log |
| Validate | `/rpi-validate docs/rpi/<slug>/plan.md` | `docs/rpi/<slug>/validation-report.md` |
| Change a doc | `/rpi-iterate <doc path> <feedback>` | surgical edits, version bump |

## Rules
- Requirements and plans are contracts. Don't change behaviour that contradicts them without asking; log deviations in
  the plan's *Implementation log*.
- Requirement IDs (FR-, NFR-, US-, BR-, INT-) are never renumbered.
- A human verifies each implementation phase before the next one starts.

## Stack defaults (edit for your project)
- Backend: .NET (current LTS), ASP.NET Core Web API, EF Core, PostgreSQL
- Tests: xUnit, WebApplicationFactory, Testcontainers
- Frontend: React + Vite + TypeScript (or Blazor)
- Build: `dotnet build` · Test: `dotnet test` · Format: `dotnet format`

## Conventions (edit for your project)
- Nullable reference types on, warnings as errors.
- Errors returned as ProblemDetails. Times stored in UTC. Money as `decimal`.
- Secrets via user-secrets locally and environment variables in deployed environments, never committed.
