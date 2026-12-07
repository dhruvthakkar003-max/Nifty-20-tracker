# Nifty Top-20 – GitHub Pages PWA

Growth + momentum strategy app for Nifty 50 stocks, with portfolio tracking.

## New features (v4)

1. **Nifty 50 Index** (Ranking tab)
   - Live trend, 1M/3M returns, RSI, technical verdict
   - Mini price chart with MA20 / MA50
   - Suggested **buy-opportunity days** (this month / last 3 months) based on dips, oversold RSI, near MA20

2. **Transaction history** (Records tab)
   - Full date-wise log: BUY / SELL / FUNDS
   - Filter: All · Buy · Sell · By month
   - Realized P&L on each sell; unrealized on open holdings

3. **Excel export**
   - CSV download (opens in Excel) with all transactions + holdings snapshot + cash / realized totals

4. **Backup & restore**
   - Download full portfolio JSON backup
   - Restore from file (replaces current data after confirm)

5. **Buy / Sell dates**
   - Optional date field so you can backfill history accurately

## Fix “only name on home screen” / blank open

1. On your phone: **delete the old home-screen icon**
2. In Chrome: open the site → ⋮ → **Settings** → **Site settings** → **Clear & reset**
   (or Chrome → padlock → Clear data for this site)
3. Re-upload **all files** from this folder to repo **root**
4. Open: `https://USERNAME.github.io/REPO_NAME/`
5. Wait until you see Ranking / Buy-Sell tabs (full app)
6. Then: **Install app** / **Add to Home Screen** again

## Deploy

Upload these to the **root** of a public GitHub repo:

- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png

Settings → Pages → Deploy from branch → `main` → `/ (root)`

App URL must look like:
`https://yourname.github.io/your-repo/`

Not:
`https://github.com/yourname/your-repo`
