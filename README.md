# time-tracker

Low-friction daily time tracker, pomodoro-like: one active session at a time,
an explicit "what am I doing for the next N minutes", credited-but-capped
breaks, tracked distractions, and daily/weekly records.

Design and accounting rules: https://github.com/bhaskara/time-tracker/issues/1

## Layout

- `src/timetracker/` — the Python package (see its README).
- `tests/` — pytest suite, mirroring the package layout.
- `deploy/` — systemd user service installer.
- `plasma/` — KDE Plasma panel widget.

## Running

```
uv run tt-server
```

To run it automatically at login instead, use `deploy/install-service.sh`
(see `deploy/README.md`).

Serves the web page and API on http://127.0.0.1:8765 (loopback only) and chimes when a
session's time is up (pop-ups for those alerts are off unless `alert_popups = true`). Data lives in
`~/.local/share/timetracker/timetracker.sqlite3`. Optional settings go in
`~/.config/timetracker/config.toml` (`port`, `db_path`, `sound_file`,
`timezone`, `alert_popups`, `auto_end` (initial state of the web page's
auto-end switch, default false), `break_fraction` (break credit per unit
of the work just before it, default 0.2), and `[workspaces.<name>]` tables for separate
trackers such as personal tasks; see `deploy/README.md`). Endpoints are listed in `src/timetracker/api/README.md`.

```
curl -X POST localhost:8765/api/sessions -H 'content-type: application/json' \
     -d '{"type": "work", "label": "write report", "planned_minutes": 30}'
curl localhost:8765/api/status
curl -X POST localhost:8765/api/sessions/end
```

## Command line

After `uv tool install --editable .`:

```
tt start 30 write report    # minutes, then label; omitted values reuse the last ones
tt status
tt break | tt distract | tt end | tt today | tt target 6 | tt signoff
tt note look into layer 12  # append a bullet to today's working memory
tt -w personal start 40 cook dinner   # the same commands in another workspace
```

Details and KDE global shortcut bindings: `src/timetracker/cli/README.md`,
`deploy/README.md`.

## Development

```
uv sync
uv run pytest
```
