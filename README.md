# FinDeck — Personal Finance Command Center

A single-file, self-contained web app for learning finance and tracking markets. No build step, no backend, no account — open `index.html` and go.

**Live:** https://shoiabgoku.github.io/finance-hub/

## What's inside

| Tab | What it does |
|---|---|
| 📊 Markets | Live Indian & world indices, crypto (USD + INR), forex, NSE/NYSE open-closed status |
| 🎓 Learn | 10 progressive modules — stock market, mutual funds, FDs/bonds, crypto, F&O, insurance, tax, global markets — with saved progress |
| 📖 Glossary | 118 searchable financial terms; one surfaces as **Term of the Day** daily |
| 🧮 Calculators | SIP, FD (quarterly compounding), lumpsum/CAGR, EMI, inflation, goal planner |
| ❓ Daily Quiz | 5 questions rotating daily from a 30-question bank, with explanations |
| 📝 My Desk | Watchlist (crypto ids / Yahoo symbols), auto-saved notes, backup export/import |

## Data sources & resilience

- Crypto: CoinGecko (direct, with proxy fallback)
- Forex: frankfurter.app → open.er-api.com fallback
- Indices/stocks: Yahoo Finance chart API via three rotating CORS proxies
- Every price is cached in `localStorage`; if all feeds fail, last-known values are shown marked **cached** with a timestamp
- Auto-refreshes every 5 minutes; manual refresh button included

All personal data (notes, progress, watchlist) stays in your browser's localStorage — nothing is sent anywhere. Use **Export backup** on the My Desk tab to move it between devices.

## Disclaimer

Educational tool, not investment advice. Market data comes from free public APIs and can be delayed or unavailable.
