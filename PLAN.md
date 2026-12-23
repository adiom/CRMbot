# PLAN.md

This plan separates **current, implemented behavior** from **proposed work**.
Nothing under "Planned work" is implemented or verified unless explicitly noted.
The prototype is intentionally small; keep changes aligned with that scope and
preserve original authorship.

## Current state (implemented, not run/verified here)

- Telegraf bot with `/start` inline menu and Russian reply text.
- Registration button inserts the Telegram user ID into SQLite `users`.
- Tasks button lists the user's stored tasks and statuses.
- Incoming text messages are stored as tasks with status `в процессе`.
- Basic stdout logging of user IDs and shutdown on `SIGINT`/`SIGTERM`.
- Statistics button exists but returns a placeholder string.
- `users.db` schema is documented only in `users.sqbpro`; the app does not
  create tables.
- No tests, CI, or build configuration.

## Planned work (not implemented)

Items are proposals for the maintainer, in rough priority order. Decisions that
affect licensing belong to the author.

### 1. Make task completion reachable

- The second text handler is intended to mark an existing task as `выполнено`
  by exact text match, but the earlier text handler in `index.js` does not call
  `next()`, so the second handler appears never to run.
- Choose an explicit command (for example `/done <text>`) or a button/flow
  instead of reusing free text, which currently always creates a new task.
- Handle duplicate task texts deterministically and report when no matching
  task exists.

### 2. Initialize the database schema

- Create `users` and `tasks` tables with `CREATE TABLE IF NOT EXISTS` on
  startup, or add a checked-in migration/setup script.
- Decide whether to enforce a foreign key from `tasks.user_id` to `users`.
- Avoid relying on the SQLiteStudio project path in `users.sqbpro` at runtime.

### 3. Complete or remove placeholder features

- Implement the statistics button (for example, registered user count or task
  counts per status) or remove the button until it works.
- Make duplicate registration idempotent and report a clear status to the user.
- Consider validating empty or oversized task text.

### 4. Strengthen error handling and operations

- Handle `bot.launch()` failures and database errors without crashing silently.
- Close the SQLite connection during graceful shutdown.
- Ensure `TOKEN` is validated as present without printing it.
- Keep `.env` and `users.db` untracked; never commit secrets or user data.

### 5. Add verification

- Add tests for registration, task creation, task listing, and completion using
  a temporary SQLite database and mocked Telegram updates; tests must not need
  a real bot token.
- Replace the failing placeholder `npm test` script once tests exist.
- Document a verified Node.js version and only then add a Node badge or
  `engines` field.

### 6. License metadata decision

- The current `LICENSE` file contains JavaScript lines, while the initial
  commit contained MIT text and `package.json` points to a missing
  `CANFLY LICENSE` file. Clarify the intended license with the author before
  changing `LICENSE`, `package.json`, or public license claims.

## Boundaries

- Do not add OSF, protocol, `ATMV0`, or `AI-research` claims to this repository;
  none are present in its source or history. `ATMV0` and `AI-research` are
  independent personal research projects, not Canfly projects.
- Do not fabricate research relationships or institutional ownership.
- Do not treat documentation badges or this plan as evidence that features or
  tests exist.
