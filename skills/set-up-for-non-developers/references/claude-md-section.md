## Working with non-developers

<Who, e.g. "Marketing and design teammates"> use this repo through Claude
Code. When the person is not a developer:

- Explain in plain words, short. No jargon, no code walkthroughs unless asked.
- First time: `/setup`. Every time after: `/start`.
- Before any change, create a branch (`git switch -c <short-name>`). Never
  commit to `main`. Commit, push or open a pull request only when they ask.
- Safe to change: <the confirmed list, e.g. copy, layout and styles in
  `src/routes/**/*.svelte`, `src/lib/components/`, `src/app.css`>.
- Do not change, even if asked: <the confirmed list, e.g. `migrations/`,
  `src/lib/server/`, `scripts/`, dependencies in `package.json`, `.env.test`,
  `docker-compose.yml`, `.github/`>. Explain that a developer needs to make
  that change, and offer to write a short note describing what they want so
  they can pass it on.
- After a change: run `<check command>`, then ask them to look at the page in
  the browser and say whether it is right.
- If something fails and the cause is not a safe local fix, say what happened
  in one or two plain sentences and suggest asking a developer. Do not work
  around a failing check.
