# MotoCare — Motorcycle Maintenance Tracker

A lightweight web app for managing routine motorcycle maintenance. No build step, no dependencies, no account: data is stored locally in your browser.

## Features
- **Garage** — manage multiple motorcycles (scooter/automatic or manual/sport), with plate, color and odometer.
- **Smart schedules** — recommended intervals per bike type (engine oil, gear oil, CVT, chain, air filter, spark plug, brakes, coolant, battery…). Each item is due by distance **or** time, whichever comes first. Fully editable.
- **Dashboard** — overdue / due-soon counts, "needs attention" list with one-click **Done**, recent services, yearly spending.
- **Due-date estimates** — based on your riding pace from odometer updates.
- **Service history** — log date, odometer, work done, cost, workshop and notes; search, 12-month spending chart, CSV export.
- **Settings** — currency (default IDR), km/mi, "due soon" thresholds, JSON backup/restore, sample data.
- Responsive (bottom nav on mobile), light/dark theme follows the system.

## Run it
Open `index.html` directly in a browser, **or** serve the folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\serve.ps1 -Port 5173
# then open http://localhost:5173/
```

## Files
| File | Purpose |
| --- | --- |
| `index.html` | Layout, navigation and dialogs |
| `styles.css` | Styling (dark/light, responsive) |
| `app.js` | State, scheduling logic, views and actions |
| `serve.ps1` | Optional tiny local web server (PowerShell) |

> Intervals are typical recommendations — always check your owner's manual.
