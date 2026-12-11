---
name: setup
description: Set up the app on this computer (first time, or to repair a broken setup)
disable-model-invocation: true
---

Set up this project so the person can run it. They may not be a developer:
explain each step in one plain sentence, no jargon.

1. Check <runtime>: run `<runtime version command>`. If it is missing or older
   than <minimum version>, stop and tell them to install it from <install URL>,
   then run `/setup` again.
2. Run `<setup command>`. It is safe to run more than once. It <what it does,
   in one sentence: creates .env, installs packages, starts or falls back from
   the database, applies migrations, loads demo data>.
3. If it fails, read the error and fix the cause when it is local and safe
   (for example: <common local causes, e.g. the dev server is still running;
   Docker is installed but not started>). Do not edit code, migrations, tests or
   environment files to make setup pass. If you cannot fix it, explain the
   problem in plain words and suggest asking a developer.
4. When it succeeds, tell them to type `/start` to open the app. <How sign-in
   works locally, e.g. "Locally there is no sign-in.">
