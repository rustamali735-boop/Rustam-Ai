RUSTAM AI PWA - STARTER BUILD

WHAT THIS IS
A mobile-first Progressive Web App starter. It can be hosted as a static website and added to an Android home screen from Chrome.

HOW TO OPEN LOCALLY
Do not just tap index.html if you want service-worker installation. Upload this folder to a static HTTPS host (for example GitHub Pages, Cloudflare Pages or Netlify), then open the HTTPS URL in Chrome on Android.
Chrome menu > Add to Home screen / Install app.

CONNECTED IN THIS STARTER
- BTCUSDT and ETHUSDT ticker stream from Binance public spot WebSocket.
- 1h, 15m, 5m candle data from Binance public REST API.
- Public Binance Futures force-order liquidation stream (best effort).
- EMA 9/21/50, RSI 14, ATR 14.
- 15m liquidity-sweep heuristic: recent 20-candle swing high/low breach, close back inside, rejection wick and elevated volume.
- Browser notifications when the page is active and notification permission is granted.

NOT CONNECTED / NOT CLAIMED
- XAUUSD: needs a separate licensed/available market-data provider and API key.
- 24/7 background monitoring: needs a hosted backend and push-notification service.
- Whale wallet transfers, exchange flows, order-book depth/heatmap, funding/OI aggregation.
- Macro/news, ETF flows, DXY, Nasdaq, crude, Fed calendar.
- GPT verification: requires a secure backend and separately billed OpenAI API key. Never put an API key in browser JavaScript.
- Historical backtesting and statistically valid win probability.
- No automatic orders. Alerts only.

IMPORTANT
This is an initial working prototype, not a production-grade trading system. Data providers can rate-limit, change endpoints or be unavailable by region. Binance spot ticker is not a perpetual contract mark price. Liquidation stream is not a complete view of all exchanges. Liquidity sweep logic is a heuristic, not confirmed hidden-orderbook liquidity.
Not financial advice. Test on demo/paper trading before relying on alerts.

DEPLOYMENT
1. Create a free GitHub account if you do not have one.
2. Create a public repository named rustam-ai.
3. Upload all files in this folder to repository root.
4. Repository Settings > Pages > Deploy from branch > main / root.
5. Wait for the Pages URL. Open it in Chrome on Android.
