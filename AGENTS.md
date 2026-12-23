# AGENTS.md

Guidance for AI agents and contributors working in this repository.

## Scope and provenance

- CRMbot is a personal prototype by Adiom Timur (`adiom`,
  `<adiom@canfly.org>`), originally committed on 2024-01-10. Preserve that
  authorship and the public history.
- The repository contains no OSF links, DOIs, or protocol relationships. Do
  not invent or imply any.
- `ATMV0` and `AI-research` are independent personal research projects, not
  Canfly projects. They are not part of this repository; do not describe them
  as Canfly work.
- Treat `README.md` and `PLAN.md` as documentation of what exists and what is
  proposed. Keep current functionality separate from unverified or planned
  features.

## Repository facts

- Entry point: `index.js` (single-file Node.js/Telegraf/SQLite bot).
- Runtime dependencies declared in `package.json`: `dotenv`, `sqlite3`,
  `telegraf`. There is no `engines` field or build step.
- Configuration: `TOKEN` is read through `dotenv`; `.env` and `*.db` are
  git-ignored. Never commit tokens or database files.
- Database: `users.db` is opened at startup, but tables are not created by the
  code. The schema is embedded in `users.sqbpro`:
  `users(user_id INTEGER PRIMARY KEY)` and
  `tasks(user_id INTEGER, task_text TEXT, status TEXT DEFAULT 'в процессе')`.
- `users.sqbpro` is a SQLiteStudio project containing a local absolute path;
  it is not a migration or runtime schema loader.
- Tests: none. `npm test` intentionally exits with "no test specified".
- `LICENSE` currently contains JavaScript lines rather than a license, while
  `package.json` points to a missing `CANFLY LICENSE`. The initial commit
  contained an MIT License. Do not silently rewrite `LICENSE`, and do not
  assert a license that the current tracked file does not grant.

## Working rules

- Do not modify source code or `LICENSE` unless the task explicitly requires
  it. Documentation changes must not alter runtime behavior.
- Do not run builds, installs, bots, or network calls against Telegram unless
  explicitly requested and safe. Do not add or request real secrets.
- Keep `README.md` badges factual; do not add badges for unverified tests,
  completed builds, or a resolved license.
- Before changing behavior, verify the Telegraf middleware ordering in
  `index.js`. The second `bot.on('text', ...)` handler appears shadowed by the
  first because the first handler does not call `next()`.
- Any proposed feature belongs in `PLAN.md` as planned work unless it is
  actually implemented and verified. Update both `README.md` and `PLAN.md` when
  behavior changes.
- Use English for documentation. Source comments and bot strings are Russian;
  preserve them unless translation is part of the task.
