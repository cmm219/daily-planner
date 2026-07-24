# Daily Planner

A local-first desktop planner for daily work, custom routines, reflections, and month-in-review recaps. Your planning data stays in a single JSON file on your machine — no account, no server, no sync, no telemetry.

[![Tests](https://github.com/cmm219/daily-planner/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/cmm219/daily-planner/actions/workflows/tests.yml)
[![Release](https://img.shields.io/github/v/release/cmm219/daily-planner)](https://github.com/cmm219/daily-planner/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue)](https://www.python.org/downloads/)

![Daily Planner main screen](docs/screenshots/main.png)

## Features

- Multi-day planner tabs with one page per day.
- Editable blue section headers: rename, hide, or add your own sections for the way you plan.
- Add, remove, archive, and restore task rows with completion history.
- Themeable terminal-style settings for colors, headers, fonts, and section labels.
- Month-in-Review recap with stats, completed-task summaries, gratitude, lessons, and playback mode.
- Copy or export the active planner tab as Markdown or plain text, with an optional save-location prompt.
- Local JSON persistence with no account, sync service, or cloud dependency.
- Optional `scripts/planner_edit.py` CLI for safe local automation against a chosen planner data file.

## Screenshots

| Settings | Editable Sections |
| --- | --- |
| ![Settings dialog](docs/screenshots/settings.png) | ![Editable section headers](docs/screenshots/sections.png) |

| Month in Review | Playback |
| --- | --- |
| ![Month in Review](docs/screenshots/month-review.png) | ![Playback mode](docs/screenshots/playback.png) |

![Month in Review playback](docs/screenshots/playback.gif)

## Install

Daily Planner runs from source on Windows, macOS, and Linux. There is no packaged installer or prebuilt binary; releases are tagged source snapshots.

Requires **Python 3.12 or newer**.

### From a tagged release (recommended)

Download the source archive for the [latest release](https://github.com/cmm219/daily-planner/releases/latest), unpack it, then from the unpacked folder:

```bash
python -m pip install -r requirements.txt
python daily_planner.py
```

### From the main branch

```bash
git clone https://github.com/cmm219/daily-planner.git
cd daily-planner
python -m pip install -r requirements.txt
python daily_planner.py
```

The app opens as a Flet desktop window. See [CHANGELOG.md](CHANGELOG.md) for what shipped in each release.

## Data Location

Your planner stays on your machine. Daily Planner stores everything in a local JSON file and does not sync, upload, or send your data anywhere.

- No account required.
- No cloud sync.
- No analytics.
- No server.
- No data collection.

By default, Daily Planner stores one JSON file outside the repo:

- Windows: `%APPDATA%\DailyPlanner\daily_planner.json`
- macOS/Linux: `~/.daily_planner/daily_planner.json`

To choose a specific file, set `DAILY_PLANNER_DATA_FILE` before launching:

```bash
set DAILY_PLANNER_DATA_FILE=C:\path\to\daily_planner.json
python daily_planner.py
```

PowerShell:

```powershell
$env:DAILY_PLANNER_DATA_FILE = "C:\path\to\daily_planner.json"
python .\daily_planner.py
```

## Hotkeys

| Key | Action |
| --- | --- |
| `Ctrl+Enter` | Add a new row to the current section |
| `Ctrl+Backspace` | Archive the current row |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+M` | Month in Review |
| `Ctrl+E` | Copy or export the active planner tab |
| `Enter` | New line within the current field |

## Stack

Python 3.12 and [Flet](https://flet.dev/) for the desktop UI, with plain JSON for persistence and pytest for the test suite. No database, no web service, no third-party accounts.

## Development

```bash
python -m pip install -r requirements.txt
python -m pytest -q
```

The suite is **115 tests** and runs on every push and pull request to `main` via GitHub Actions.

Visual QA with fake data:

```bash
python scripts/qa_visual.py
```

Then open `http://127.0.0.1:8771/`.

More details are in [docs/usage.md](docs/usage.md).

## Limitations

- Single-user and single-device by design. There is no sync, sharing, or multi-device merge, and adding one is out of scope.
- No packaged installer or signed binary; you run it from source with your own Python.
- One planner data file at a time. Switching data sets means pointing `DAILY_PLANNER_DATA_FILE` somewhere else.
- No reminders, notifications, or calendar integration.
- Primary development and manual QA happen on Windows. The automated suite runs on Linux in CI, but macOS is not routinely exercised.

## Case study

Design decisions and the wider desktop-tools story: [chris-portfolio-97r.pages.dev/case-studies/desktop-tools](https://chris-portfolio-97r.pages.dev/case-studies/desktop-tools/)

## License

MIT — see [LICENSE](LICENSE).
