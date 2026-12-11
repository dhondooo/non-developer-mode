---
name: start
description: Start the app and get its links
disable-model-invocation: true
---

Start the local app for the person. They may not be a developer: keep it short
and plain.

1. If <what setup creates, e.g. `.env` or `node_modules`> is missing, run
   `/setup` first.
2. Check if the app already runs:
   `curl -s -o /dev/null -w "%{http_code}" http://localhost:<port>/`.
   Any HTTP code means it runs: skip to step 4.
3. Start it in the background with `<dev command>` (starting the dev server is
   allowed here without asking). Wait until `http://localhost:<port>/` answers
   (check every few seconds, up to a minute). If it fails, show the one error
   line that matters and explain it in plain words.
4. Reply with:
   - <Each page they will want, with its URL, e.g. "The site:
     http://localhost:<port>/", "Admin: http://localhost:<port>/admin">.
   - <How sign-in works locally.>
   - How to stop it: ask Claude to stop the dev server, or close the terminal.
