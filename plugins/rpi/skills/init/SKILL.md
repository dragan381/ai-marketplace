---
name: init
description: Sets up the current project for the RPI workflow - adds an RPI section with stack and conventions to CLAUDE.md, creates docs/rpi/, and optionally adds permission rules so research and build/test commands don't prompt every time. Run once per project before /rpi:research.
argument-hint: "[optional notes about the stack, e.g. 'Blazor, SQL Server']"
disable-model-invocation: true
---

# RPI — Initialise this project

Extra notes from the user: $ARGUMENTS

Make three small, reviewable changes to the current project. Show what you will change before writing,
and never overwrite existing content.

## 1. Detect the stack
Look for `*.sln`, `*.csproj` (TargetFramework, key PackageReferences such as EF Core providers, test frameworks),
`package.json` (React/Vite/Next, test runner), `Directory.Build.props`, Dockerfiles and CI files.
Combine with the user's notes. If the folder is empty (greenfield), use the defaults in the template and say so.

## 2. CLAUDE.md
Read [the template](${CLAUDE_PLUGIN_ROOT}/skills/init/templates/claude-md-section.md).
- Fill the *Stack* and *Conventions* parts with what you detected (keep the template's defaults only where nothing was found).
- If `CLAUDE.md` exists at the project root and already has an `## RPI workflow` section, show a short diff of what
  would change and ask before updating it. Otherwise append the section at the end. If no `CLAUDE.md` exists, create it.

## 3. docs/rpi/
Create `docs/rpi/README.md` (if missing) with one paragraph: this folder holds one sub-folder per initiative,
each containing `research.md`, `requirements.md`, `plan.md`, `notes/` and optionally `validation-report.md`,
produced by the `rpi` plugin.

## 4. Permissions (ask first)
Ask the user whether to add the permission rules from
[settings-permissions.json](${CLAUDE_PLUGIN_ROOT}/skills/init/templates/settings-permissions.json) to
`.claude/settings.json` (shared with the team) or `.claude/settings.local.json` (just them), or skip.
Merge into the existing `permissions.allow` / `permissions.deny` arrays without duplicates and without removing
anything. Drop the npm rules if the project has no `package.json`. Show the final JSON block you wrote.

## 5. Finish
Reply with the files created or changed (one line each) and the next step:
`/rpi:research <describe the system you want to build>`.
