# Stock portfolio tracker

A single-page app for tracking a personal stock portfolio of US stocks and Bursa Malaysia stocks. It is for record-keeping only and never places trades.

## Features

- **Purchases:** add, edit and delete purchases (date, quantity, price per share, fees). Buying the same stock again adds to the same holding.
- **Sales:** record sales with an optional cost (modal). Realised profit uses the average-cost method. Fully sold stocks move to "Sold positions".
- **Automatic figures:** shares held, average buy price (fees included), total investment, market value, and unrealised and realised profit/loss.
- **Currencies:**
  - US stocks in USD
  - US stocks recorded in MYR (RM)
  - Bursa Malaysia stocks in MYR
  - An optional USD → MYR rate shows the whole portfolio in either currency.
- **Status per stock:** HOLD, BUY MORE, PLAN TO SELL or WATCH.
- **Import from Excel:** paste rows from a "Buy Stock" or "Sell Stock" sheet. Header and total rows are skipped, and duplicates are detected.
- **Layout:** responsive, so it works on desktop and mobile.

## Running it

Open `index.html` in a browser. Nothing needs to be built or installed.

## Where data is saved

- **On claude.ai** (as an artifact): records are saved privately to the signed-in user's account.
- **Anywhere else** (opened as a file, or hosted on GitHub Pages): records are saved in that browser's local storage only. They don't sync between devices and are lost if the browser data is cleared.

Latest prices are entered by hand. The app does not fetch live prices.
