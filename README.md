# non-developer-mode

Let marketing, design or ops teammates use Claude Code in your repo — change
copy, layout and styles, see it in the browser — without being able to break
anything a developer would have to repair.

Ask Claude to "set this repo up for non-developers". The
`set-up-for-non-developers` skill reads the repo, confirms with you what is
safe to change and what is not, then writes:

| File | What it does |
|---|---|
| `.claude/skills/setup/SKILL.md` | `/setup` — one-time local setup, explained step by step in plain words; fixes only safe local causes, never edits code to make setup pass |
| `.claude/skills/start/SKILL.md` | `/start` — starts the app (or finds it already running) and replies with the links |
| A `CLAUDE.md` section | Plain words, branch before any change, never `main`, a safe-to-change list, a never-change list, run the check and ask them to look |
| `.claude/settings.json` rules | `deny` edits to the never-change paths and `ask` before commits and pushes — enforced by Claude Code, not just requested |

The split is deliberate: the instructions shape what Claude tries, the
permission rules decide what it can do. Protect `main` on your Git host as
well; that is what actually stops a bad change from landing.

Generalised from the setup marketing teammates use on a production web app.

## Install

```
/plugin marketplace add dhondooo/non-developer-mode
/plugin install non-developer-mode@dhondooo-non-developer-mode
```

Then, in the repo you want to prepare: *"set this repo up for non-developers"*.

Also listed in the [dhondooo/skills](https://github.com/dhondooo/skills) catalogue, which installs any of my plugins from one place.

## Support

Free to use. If it helped and you feel like saying thanks, there's a
[Patreon](https://patreon.com/dhondooo). Entirely optional.

## Licence

MIT
