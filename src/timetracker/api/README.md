# timetracker.api

FastAPI application exposing the `Tracker` service. All clients (web page,
CLI, panel widget) use these endpoints. Durations are in seconds, times are
ISO 8601.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/status` | active session, time remaining, start defaults, today's totals |
| POST | `/api/sessions` | start a session (`type`, optional `label`, `planned_minutes`, `start` to backdate); with `start` and `end`, record a finished one |
| PATCH | `/api/sessions/{id}` | change a session, including the running one (`type`, `label`, `start`, `end`, `planned_minutes`, `reopen`) |
| POST | `/api/sessions/{id}/break` | record the break that followed a finished work session (its full credit, or less if something else starts sooner) |
| DELETE | `/api/sessions/{id}` | delete a session |
| POST | `/api/sessions/end` | end the active session (now, or at a past time given as `at`) |
| GET | `/api/days/{day}` | sessions and totals for a day (`today` or `YYYY-MM-DD`) |
| GET | `/api/months/{month}` | per-day, per-week and overall totals for a month (`current` or `YYYY-MM`) |
| PUT | `/api/days/{day}` | set the day's target (`target_hours`) |
| POST | `/api/days/{day}/signoff` | sign the day off |
| GET | `/api/days/{day}/notes` | the day's working memory (`body`, `seed_next`, `format`, `updated_at`) |
| PUT | `/api/days/{day}/notes` | save `body` and/or `seed_next` (the next day's starting text) |
| POST | `/api/days/today/notes/append` | append `text` as a bullet to today's working memory |

## Workspaces

The paths above address the default workspace (`work`). Every workspace,
the default included, has the same endpoints under `/w/<name>/api/...` and
the same web pages under `/w/<name>/`; a name that is not configured is a 404.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/workspaces` | every workspace: `name`, `default`, `path` (its URL prefix, e.g. `/w/personal/`) and `active` (its running session or null) |
| GET | `/api/client-settings` | defaults for the web page's own switches: `auto_end` (from the config file) |

Starting or reopening a session in one workspace ends the session running in
any other.

## Edits

When a session is added or edited, it wins conflicts: sessions it partly
overlaps are trimmed, one it falls inside is split around it, and the request
is refused (409) if it would completely cover another session.
