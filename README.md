# Meridian

A 24-hour meeting planner for distributed teams. Add the cities, choose a day, and the hours that work for everyone appear as overlapping columns.

![Meridian — 24-hour overlap planner](preview.png)

Meridian is built with plain HTML, CSS and JavaScript. No framework, no build step, no dependencies, and no account.

## Why it exists

Most scheduling tools hide time zones inside dropdowns. You compare offsets in your head, guess whether a city is on daylight saving, and still end up proposing a call at someone's dinner time.

Meridian shows the whole day at once. Every city gets a row, every hour gets a column, and the colour of each cell is that city's local experience of the hour: in working hours, awake, off, or weekend. Where the coloured bands line up, there is a meeting window.

## Features

- **24-hour overlap grid** — one row per city, one column per real hour of the reference day.
- **True time-zone data** — every cell is calculated with the browser's IANA database through `Intl.DateTimeFormat`, including daylight-saving transitions.
- **Working-hours windows** — set a start and end time; weekends are excluded from suggestions.
- **Meeting durations** — 30, 60 or 90 minutes. Windows are evaluated in 30-minute steps.
- **Three ranked windows** — the planner scores each candidate by how close it sits to 13:00 local time in every city, then lists the best three.
- **City search** — more than 130 cities, searchable by name or country, with live UTC offsets.
- **Shareable plans** — the full plan is encoded in the URL and in `localStorage`, so a copied link opens the same cities, day, hours and duration.
- **Copy plan** — writes a plain-text invitation with each city's local time.
- **Readout on hover** — shows the city, weekday, local time, offset and status for any cell.
- **Reference city** — anchor the day to any city in the plan; the grid rebuilds around it.
- **Keyboard support** — arrow keys and Enter work in the city search; every control is reachable.
- **Responsive** — the grid scrolls horizontally on small screens instead of shrinking unreadably.
- **Reduced motion respected** — transitions are disabled when the system asks for it.

## Run it

Open `index.html` in any modern browser.

Or serve the folder:

```bash
cd meridian
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## How the day is calculated

1. The selected date is turned into local midnight in the reference city. This is not a fixed UTC offset — the function iterates against the zone's actual offset so DST is respected.
2. The next 24 hours become real instants. Column labels are formatted in the reference zone, which is why a clock-change day can show a repeated or skipped hour.
3. For every city and every column, the local weekday, hour and minute are read from `Intl`. The cell is painted as working hours, awake, off, or weekend.
4. Candidate meeting windows are tested every 30 minutes. A window qualifies only when every city is inside the working-hours range, on a weekday, and the meeting does not cross local midnight.
5. Qualifying windows are ranked by the total distance from 13:00 local time across all cities, then de-duplicated so the list does not repeat the same block.

## The model

- The plan is stored under `meridian-plan-v1` in `localStorage`.
- The URL carries `d` (date), `b` (reference city), `c` (cities), `s` and `e` (working hours) and `m` (duration).
- Nothing is sent anywhere. There is no backend, analytics, or third-party script beyond the Google Fonts stylesheet.
- Weekends are treated as off in this version. The working-hours controls let a team widen the day, but there is no per-city weekly schedule yet.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure, controls, grid, city rail and method notes |
| `styles.css` | Layout, grid colour system, responsive rules, motion |
| `script.js` | Time-zone math, overlap calculation, rendering, state and input handling |
| `preview.png` | Screenshot used in this README |
| `SETUP_GITHUB.md` | Publishing walkthrough |
| `setup-git.ps1` | Initialises the repository and first commit |
| `LICENSE` | MIT licence |

## Publishing

This folder is ready for GitHub and GitHub Pages. See `SETUP_GITHUB.md` for the website upload, GitHub CLI and plain Git workflows. Author details are already filled in.

## Licence

MIT © 2026 Ayomide Isiaka
