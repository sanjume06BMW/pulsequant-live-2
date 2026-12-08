# PulseQuant Signal Desk

## Publish using your GitHub account
1. Create a public repository named `pulsequant-live`.
2. Extract this ZIP and upload `index.html` and `app.js` to the **root** of the repository.
3. Go to **Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save**.
4. GitHub will provide the public URL in Pages settings. The site is not deployed by this ZIP.

## What works
- BTC Binance public spot trade, kline, depth and ticker feeds (when reachable).
- BTC technical BUY/SELL/WAIT research signal based on EMA20/50, RSI14, 20-bar breakout, ATR14 and minimum 1.2 reward/risk. BTC target movement $300.
- Gold TradingView chart, and Gold $7 research signals when you upload real historical XAUUSD candles.
- Browser historical CSV backtesting for both markets with basic transaction costs and trade log.
- BTC price alerts and new-candle research signal notifications while the tab remains open.
- GDELT news feed where browser access permits.

## CSV format
`timestamp,open,high,low,close`

Use at least 85 chronological, complete OHLC candles. Use real data from a trusted, appropriately licensed source. Compare Gold quotes with PrimeXBT. Never infer live Gold trading prices from a chart embed.

## Limitations
- No verified 95% accuracy or calibrated probabilities.
- Gold data is historical import only; no live Gold signal notifications.
- BTC reference feed is Binance, not PrimeXBT.
- Historical tests are in-sample, not independent walk-forward testing.
- Broker spreads, financing, leverage and liquidation not modeled.
- Notifications do not work when the page is closed.
- No brokerage connection or automatic order placement.

For local use: `python -m http.server 8000`, then open `http://localhost:8000`.
