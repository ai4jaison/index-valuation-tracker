# Indian Index Valuation Tracker: PC + web page edition

Your PC downloads official NSE P/E and P/B data every weekday evening. NSE rarely blocks home internet connections. It then publishes the dashboard to a free GitHub Pages web page that you can open on your phone, tablet or any computer.

```
NSE / NSE Indices ──► your PC (7:30 PM weekdays, Python) ──► data/db.csv (permanent database)
BSE & other CSVs ──► imports/ folder ──┘                     │
                                                              ▼
                                       docs/ (dashboard + data) ──► GitHub Pages: https://<you>.github.io/index-valuation-tracker/
```

- **Cost:** free (Python, GitHub and GitHub Pages).
- **Data:** official only. NSE's daily index file and NSE Indices' P/E-P/B history. BSE comes through CSV import. Nothing is ever estimated or filled in.
- **Privacy:** the GitHub page is public. It contains only public market data. Your token stays on your PC and is never uploaded.

---

## One-time setup (about 20 minutes)

### 1. Install Python (5 min)
Download Python from https://www.python.org/downloads/ and run the installer. **Tick "Add python.exe to PATH"** on the first screen, then click Install Now.

### 2. Create a free GitHub account and a token (5 min)
1. Sign up at https://github.com/signup.
2. Go to https://github.com/settings/tokens and click **Generate new token > Generate new token (classic)**.
3. For Note, type `valuation tracker`. For Expiration, choose **No expiration** (or 1 year and renew it later).
4. Under scopes, tick **`public_repo`**. That is the only one needed.
5. Click **Generate token** and copy it (it starts with `ghp_`). You only see it once.

### 3. Put the tracker folder on your PC
Unzip `index-valuation-tracker-pc.zip` to a folder that stays put, for example `C:\IndexTracker`.

### 4. Run the setup
Double-click **`setup_windows.bat`**. It walks you through 5 steps:
1. **Tests the data sources** from your PC.
2. **Asks for your GitHub username, a repository name** (press Enter to accept the default) **and the token** (the token is hidden while you paste it).
3. **Asks how many years of history to load.** Type `5`, `10` or `max`. Ten years takes about 2 to 5 minutes. It can optionally also load daily closing values, which takes about 10 minutes per year.
4. **Publishes the dashboard.** It creates the repository, switches on GitHub Pages and uploads everything.
5. **Creates the daily task:** 7:30 PM on weekdays, plus a 9 AM catch-up. If the PC was off at 7:30, Windows runs it when the PC is next on.

At the end it prints your dashboard link, for example `https://yourname.github.io/index-valuation-tracker/`. Bookmark it on your phone. The very first publish can take about 2 minutes to appear.

> **Mac:** run `python3 scripts/setup.py` in Terminal from the folder. It prints the one line to add with `crontab -e`.

---

## Everyday use

| You want to… | Do this |
|---|---|
| See the dashboard | Open your GitHub Pages link from anywhere |
| Update right now | Double-click **`update_now.bat`** |
| Load more history (e.g. go from 5 to 10 years) | Double-click **`load_history.bat`** and type the years. Existing days are kept and only gaps are filled |
| Add Sensex / BSE 100 / BSE 500 data | Download the CSV from bseindia.com > Indices > Historical Data (P/E, P/B & Div Yield option). Save it into the **`imports`** folder named `Sensex__MANUAL_BSE.csv` (index name, two underscores, source). It's imported at the next update |
| Import a niftyindices CSV | Same steps, named like `Nifty IT__MANUAL_NI.csv` |
| Import an NSE daily file | Drop `ind_close_all_DDMMYYYY.csv` into `imports` as it is |
| View offline on the PC | Double-click **`view_locally.bat`** |
| Check what happened | `data\run.log` (every run), `data\log.csv`, `data\quality.csv` |

Imported files move to `imports\done` once they've been processed. Re-importing the same file is safe.

---

## The dashboard
- **Index picker and quick buttons.** Choose which indices get a button in `config/indices.json` (`"button": true`).
- **Period:** 1Y, 3Y, 5Y, 10Y or Max. **Bands:** ±1 SD, ±1 & ±2 SD, or none. Drag across a chart to zoom, and right-click to reset.
- **Summary cards for P/E and P/B:**
  - Latest value and zone.
  - Percentile, both across all history and since NSE's 2021 P/E method change.
  - Historical, 5-year and 10-year averages, each with the distance from today's value.
  - 52-week range and the earliest date available.
- **Charts:** P/E and P/B over time with the period average, bands, the latest value and the 31-Mar-2021 method-change marker. Hover to see the date and value.
- **Combined view:** P/E and P/B on one scale (each shown as % of its own average).
- **Compare:** tick 2 to 8 indices. Show them raw, as % of their own average, as a z-score, or as a percentile of their own history. A ratio view (for example Midcap 150 ÷ Nifty 50) shows relative valuation.
- **Full statistics table**, the latest 250 rows as a table, and the source of every value.
- **Alerts banner** for rules in `config/alerts.json`. The conditions are the same as in the Sheets version: `BELOW_AVG_5Y`, `PCTL_AT_OR_BELOW` with a `threshold`, `VALUE_ABOVE`, and so on.

## Rules the data engine follows
- One row per date and index in `data/db.csv`. A blank never overwrites a stored value.
- Out-of-range values (P/E outside 0.5 to 300, P/B outside 0.05 to 60) are rejected and listed in `quality.csv`.
- When two sources disagree by more than 1%, both values are logged. The higher-priority source wins: NSE daily file > NSE Indices history > manual official > third-party.
- Every row records its source(s), whether it is official or third-party, and when it was retrieved.
- No file on a weekday means a holiday, or a file not yet published. Each run re-checks the last 10 days, so missed days fill in automatically.
- A zone is only shown once an index has at least 250 days of history. Until then the dashboard says "Not enough history".
- If a website doesn't answer, the run gives up on it within about 25 seconds and logs why, so nothing hangs.

## Adding or removing an index
Edit `config/indices.json` in Notepad. Set `"enabled": false` to hide an index. To add one, copy an entry and change `name`, `daily_names` (the exact name in NSE's daily file) and `api_names` (the name on niftyindices.com, usually in capitals). Then run `load_history.bat`.

## Settings
`config/settings.json`: zone percentile cut-offs, validation ranges, `stats_basis` (`FULL` or `SINCE_METHOD_CHANGE`), look-back days and the request delay.

## If something goes wrong
| Symptom | Fix |
|---|---|
| "Python is not installed" | Reinstall Python and tick **Add python.exe to PATH** |
| Test shows NSE `HTTP 403` | Try again in a few minutes. If it persists, download the CSV in your browser and drop it into `imports` |
| Publish error `HTTP 401` | The token is wrong or expired. Make a new one and paste it into `config\github_token.txt` |
| Page shows "summary.json not found" | Wait 2 minutes after the first publish, then refresh |
| Daily task didn't run | Open Task Scheduler > IndexValuationTracker > Run, then check `data\run.log` |
