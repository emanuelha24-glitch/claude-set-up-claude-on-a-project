# NOTES

## CLAUDE.md
- **Put in:** project summary, run/test/lint commands, architecture (server.js, routes/, db/store.js, tests/), conventions (error format, ESLint, env config).
- **Left out:** secrets (they stay in `.env`), long pasted docs, one-off tasks. Shorter keeps it sharp.

## Permission rules
- **Allow:** `npm test` runs without asking.
- **Ask:** `git push` always confirms.
- **Deny:** reading `.env`, and force-pushing.
- **Without the deny rules:** Claude could read `.env` secrets into the conversation, and a force push would only prompt, so it could be approved by mistake and rewrite shared history.
