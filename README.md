# CRMbot

[![Status](https://img.shields.io/badge/status-prototype-orange)](#current-functionality)
[![Version](https://img.shields.io/badge/version-0.0.1-blue)](package.json)
[![Tests](https://img.shields.io/badge/tests-not%20configured-red)](#testing)
[![License](https://img.shields.io/badge/license-unresolved-yellow)](#license-status)

A small Telegram CRM bot prototype described by `package.json` as a
"Prototype of CRM for Amalgam". It is a single-file Node.js application built
with Telegraf and SQLite. Bot responses and source comments are in Russian.

The public repository history contains three commits by Adiom Timur
(`adiom`, `<adiom@canfly.org>`) on 2024-01-10. The prototype is incomplete and
has not been verified by the documentation task that produced this README: no
builds, installs, or tests were run.

## Authorship and provenance

- Original author and copyright holder: Adiom Timur, 2024.
- Repository: <https://github.com/adiom/CRMbot> (origin URL in this checkout).
- Original commits:

  | Commit | Message | Summary |
  | --- | --- | --- |
  | `655d8a3` | `Initial commit` | Added `.gitignore`, MIT `LICENSE`, and a two-line `README.md`. |
  | `18df93e` | `чтото рабочее` ("something working") | Added `index.js`, `package.json`, `package-lock.json`, and the SQLiteStudio project `users.sqbpro`; replaced the contents of `LICENSE` with JavaScript lines. |
  | `a275176` | `задачи работают уже хорошо` ("tasks work well already") | Implemented task listing and adding in `index.js`. |

No OSF links, DOIs, or protocol relationships were found in the tracked source
or commit history. `ATMV0` and `AI-research` are not referenced in this
repository; if encountered alongside it, they are independent personal research
projects, not Canfly projects.

## Current functionality

The following behavior is present in `index.js`:

- Opens a SQLite database named `users.db` and reads `TOKEN` through `dotenv`.
- Logs each incoming Telegram user ID to stdout.
- `/start` shows an inline keyboard with buttons for registration, tasks, and
  statistics.
- The registration button inserts the sender's Telegram user ID into the
  `users` table and reports either success or an error.
- The tasks button queries the sender's rows from the `tasks` table and lists
  them as numbered `task_text - status` entries, or reports that no tasks
  exist.
- Any text message is inserted as a new task with status `в процессе`
  ("in progress"), and the bot replies that the task was added.
- The statistics button replies with the placeholder `Статистика: ...`.
- `SIGINT` and `SIGTERM` handlers stop the bot.

### Caveats and incomplete behavior

- The statistics feature is only a placeholder; no statistics are calculated.
- A second text handler is written to mark a task as `выполнено` ("done") when
  the user sends its exact text. However, it is registered after an earlier
  text handler that does not call `next()`. In Telegraf's middleware chain the
  earlier handler therefore appears to prevent the second one from running,
  and every text message is also added as a new task first. Treat status
  completion as unverified and likely unreachable as written.
- `index.js` opens `users.db` but does not create its tables. The schema exists
  only as SQL inside `users.sqbpro`, a SQLiteStudio project file that also
  contains a machine-specific path (`/home/tk/Canfly/adiom/CRMbot/users.db`).
  A database with the required tables must already exist for the queries to
  work.
- Registration has no duplicate/invalid-state handling beyond reporting the
  SQLite error.
- There is no test suite, CI configuration, or build step. `npm test` is
  configured to exit with `Error: no test specified`.
- No `engines` field declares a supported Node.js version.

### Data model

From the SQL embedded in `users.sqbpro`:

- `users(user_id INTEGER PRIMARY KEY)`
- `tasks(user_id INTEGER, task_text TEXT, status TEXT DEFAULT 'в процессе')`

`.gitignore` excludes `.env` files and `*.db`, so `users.db` is not tracked.
The dependency declarations in `package.json` are `dotenv ^16.3.1`,
`sqlite3 ^5.1.7`, and `telegraf ^4.15.3`.

## Configuration and running

These notes describe the code's expectations; they were not executed or
verified during documentation work and no secrets are included.

1. Provide the Telegram bot token as `TOKEN` in the environment or in a
   local `.env` file (which is git-ignored).
2. Prepare a `users.db` SQLite database with the `users` and `tasks` tables
   from the SQL shown above.
3. Run `node index.js` with the three package dependencies available.

No installation, build, or launch instructions are claimed to have been
tested here.

## License status

The current `LICENSE` file does **not** contain a license; it contains five
lines of JavaScript. `package.json` declares
`"license": "SEE LICENSE IN CANFLY LICENSE"`, but no `CANFLY LICENSE` file is
present in the repository. The initial commit (`655d8a3`) did contain an MIT
License with `Copyright (c) 2024 Adiom Timur`, which was overwritten in
`18df93e`. This documentation does not alter the license file or resolve that
ambiguity; permission to reuse the code should be clarified with the original
author.

## Documentation

- [AGENTS.md](AGENTS.md) — guidance for agents working in this repository.
- [PLAN.md](PLAN.md) — separation between existing behavior and proposed work.
