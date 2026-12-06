# 🌤 Weather Tracker

A single-file, self-contained daily weather tracker built for the **Kent State University Geography Department Weather Project** (GEOG 2106). Track weather for any locations worldwide — data auto-fills daily via the Open-Meteo API.

**[▶ Live demo]([https://YOUR-USERNAME.github.io/weather-tracker/](https://accidentalspaceman.github.io/weather-tracker/))** ← update this after setup

---

## Features

- **Auto-fills daily** using [Open-Meteo](https://open-meteo.com/) (free, no API key needed)
- **Historical backfill** — fetches actual past data for any days you missed
- **CSV export** — download any week's data ready to open in Excel
- **Tab navigation** — move between cells like a real spreadsheet
- **Add any location** — geocodes city names automatically worldwide
- **Dark mode** support
- **Works offline** after first load (cached data stays available)
- Auto-retry on network failure (3 attempts)

---

## Quick Start

### Option A — Download and open locally
1. Download `index.html`
2. Open it in any browser
3. Done — no setup needed

### Option B — GitHub Pages (share a live link)
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set Source to `main` branch, root folder
4. Your live URL will be `https://YOUR-USERNAME.github.io/weather-tracker/`

---

## Usage

| Action | How |
|---|---|
| **View today's weather** | Open the page — it auto-fetches on load |
| **Fix a value** | Click any cell and type |
| **Navigate cells** | Tab / Shift+Tab |
| **Fill missing past days** | Click the amber "⬇ Fill X missing" button on a station |
| **Force refresh today** | Click ↺ Refresh in the header or week nav |
| **Export to Excel** | Click ⬇ Export CSV, then open the downloaded file in Excel |
| **Save your edits** | Click Save entries |
| **Add a new location** | Click + Add location, type any city name |
| **Navigate weeks** | ← Prev / Next → buttons |

---

## Important Note for GEOG 2106 Students

Auto-filled values come from **Open-Meteo forecast/archive data** — not from observed station readings. Your assignment asks for actual values from [Weather Underground](https://www.wunderground.com/)'s Almanac section. Always **verify and correct** the highlighted cells before saving and submitting.

> Amber cells = historical archive data · Blue cells = forecast data · Both should be verified against Weather Underground

---

## Data & Privacy

- All your entries are stored in **your own browser's localStorage** only
- No data is sent anywhere except Open-Meteo for weather lookups
- Each person who opens the page gets their own independent tracker

---

## Repo Structure

```
weather-tracker/
├── index.html   ← the entire app (HTML + CSS + JS in one file)
└── README.md
```

---

## Tech Stack

- Vanilla HTML, CSS, JavaScript — zero dependencies
- [Open-Meteo API](https://open-meteo.com/) — forecast & historical weather
- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) — location lookup
- Google Fonts (IBM Plex Sans + Mono) — loaded remotely, falls back gracefully offline

---

## Changelog

### v2.0
- Historical backfill via Open-Meteo archive API
- CSV export for direct use in Excel
- Tab/Shift+Tab keyboard navigation between cells
- Auto-retry (3×) on network failure
- Weather Underground verification reminder banner
- Amber color coding for historical vs. forecast data
- Version badge in header

### v1.0
- Initial release
- Auto-daily fetch via Open-Meteo forecast API
- Add/remove locations with geocoding
- Week navigation
- localStorage persistence
- Dark mode

---

## Credits

Built with [Claude](https://claude.ai) · Weather data by [Open-Meteo](https://open-meteo.com/) (CC BY 4.0)
