# Ledger — Income & Expense (standalone PWA)

Self-contained finance tracker. React, Recharts, the app, and icons are all bundled into
index.html — works offline, even from file://. Only the web font is online (optional).

## Features
- Multi-screen UI: Home / Stats / center + / Settings (floating bottom nav)
- Editable profile: tap the avatar or name to set your name + subtitle (shows your initial)
- Gold balance card; tap Income or Expenses to see that full list
- Tap any transaction → detail sheet (type, category, amount, currency, date, note, delete)
- Search (top-left) across category, note, amount, date
- Insights bell (top-right): month-over-month spend, top category, largest expense, alerts
- Stats: category donut + per-category % rings; tap a category for its total/avg/list
- Monthly Spending line chart; periods 7D / 1M / 3M / 6M / 1Y / 5Y / Max
- Multi-currency (NPR base), editable rates, per-transaction currency
- Add / delete custom categories (Edit mode); categories in use are protected
- Day/night theme; CSV export (share/download, with copy-to-clipboard fallback)
- Sample data loader + clear-all. All data stored locally (localStorage).

## Files
index.html (the app), manifest.json, sw.js (offline), icon-192.png, icon-512.png

## Run / install
- Open index.html in any browser — works as-is.
- Install: upload all 5 files to a GitHub repo, enable Pages, open the URL on your phone,
  then Add to Home screen (Android Chrome) / Add to Home Screen (iOS Safari).
- APK: host on Pages (HTTPS), paste the URL into https://www.pwabuilder.com, package Android.

## Notes
- First run seeds sample data; Settings → Data → Clear all to wipe, Load to re-add.
- CSV export opens the share/save sheet in the installed app; inside restricted webviews it
  shows a copyable text box instead.
- Exchange rates are editable in Settings; defaults are rough estimates.
