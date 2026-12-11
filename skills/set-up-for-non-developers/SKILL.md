---
name: set-up-for-non-developers
description: "Prepare a repository so teammates who are not developers (marketing, design, ops, founders) can use Claude Code in it safely: a /setup and a /start command in plain language, a CLAUDE.md section that tells Claude how to work with them, and permission rules that stop edits to the parts only a developer should touch. Use when the user wants non-developers, designers or a marketing team to change copy, layout or styles themselves, asks for a safe mode or guardrails for non-technical teammates, or wants a one-command local setup for someone who does not code. Triggers: \"non-developer\", \"non-technical\", \"marketing team\", \"designer\", \"teammates use Claude Code\", \"safe to change\", \"/setup\", \"/start\"."
---

# Set a repo up for non-developers

The goal: someone who does not code opens the repo in Claude Code, types
`/setup` once and `/start` after that, sees the app in a browser, changes copy
or styles, and cannot damage anything a developer would have to repair.

Two layers, because instructions and enforcement are different things:

- **Instructions** (`CLAUDE.md` section, the two commands) shape what Claude
  tries to do and how it talks.
- **Enforcement** (`deny`/`ask` rules in the committed `.claude/settings.json`)
  is applied by Claude Code whatever the instructions say. Anything that must
  never change goes here too. Deny and ask rules apply as soon as the file is
  present; they do not wait for the folder to be trusted.

## 1. Learn the repo (read, do not guess)

Find, from the files rather than from memory:

- **Package manager and runtime**: lockfile (`package-lock.json`,
  `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`), `engines`, `.nvmrc`,
  `.tool-versions`, `pyproject.toml`, `Gemfile`.
- **The setup path**: an existing `setup` script, `Makefile` target or README
  section. If setup is several commands, propose one idempotent `setup` script
  to the developer rather than encoding a long sequence in the command.
- **Services**: Docker Compose, a database, an embedded fallback (PGlite,
  SQLite) that avoids Docker. Note which is optional.
- **Environment**: `.env.example` and how `.env` is created. Never put a real
  secret in any file this skill writes.
- **The dev server**: the script, the port, the URL to open, and any local
  sign-in bypass (it must work only in development — check the guard).
- **The check command**: typecheck/lint/build that should be clean after any
  change.
- **Safe to change**: the folders holding copy, page layout, components and
  styles.
- **Never change**: migrations, server code, scripts, dependency manifests,
  test environment files, CI, infrastructure, secrets.

## 2. Confirm the two lists with the developer

Show the "safe to change" and "never change" lists and ask the developer to
correct them. These decide what the permission rules block, so do not write
them from inference alone.

## 3. Write the files

Use the templates in `references/` and fill every `<placeholder>`:

| File | Template | Purpose |
|---|---|---|
| `.claude/skills/setup/SKILL.md` | `references/setup-skill.md` | `/setup`: first time, or to repair |
| `.claude/skills/start/SKILL.md` | `references/start-skill.md` | `/start`: run the app, give the links |
| `CLAUDE.md` (append a section) | `references/claude-md-section.md` | How Claude works with a non-developer |
| `.claude/settings.json` (merge) | `references/settings.json` | Deny edits to the never-change paths; ask before committing and pushing. The paths in the template are examples — replace them with the confirmed list |

Both command skills carry `disable-model-invocation: true`, so they run only
when someone types them.

Permission path rules in the project file: `Edit(/path/**)` anchors at the
project root (one leading slash), `//path` is absolute, and `Edit` rules also
cover Write. A `Read` deny blocks edits as well — do not deny reads of code a
non-developer may ask questions about. Merge into an existing
`.claude/settings.json`; never overwrite one.

## 4. Verify, as the non-developer would

- Validate `.claude/settings.json` as strict JSON (no comments, no trailing
  commas) and check the paths exist.
- Ask the developer to run `/setup` and `/start` once from a fresh clone, or
  run them yourself if allowed, and confirm the links open.
- Try one edit to a never-change path and confirm Claude Code refuses it.
- Note in the CLAUDE.md section what a non-developer should do when something
  fails: describe it in plain words and ask a developer.

## What this does not protect

Deny rules cover Claude's file tools and the shell commands Claude Code can
analyse; a script that opens files itself can still write anywhere. The branch
rule ("never commit to main") is an instruction, so also protect `main` on the
Git host with branch protection and required reviews. That, not the
instruction, is what actually stops a bad change from landing.
