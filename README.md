# GS22 Crypto Options Scanner

Browser-based, read-only options price comparison dashboard for Bybit and Delta Exchange India.

## MVP features
- Public Bybit V5 option instruments and ticker endpoints.
- Delta Exchange India public options ticker endpoint.
- Matches underlying, expiry, strike and Call/Put when compatible fields are available.
- Compares mid, last, bid or ask prices and displays difference plus indicative INR conversion.
- No API keys, Telegram bot, trading permissions or order placement.

## Free hosting with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **main**, folder **/(root)**, and click **Save**.
4. Wait for GitHub Pages to publish.

Expected URL: https://gs22tradex.github.io/GS22-Crypto-Options-Scanner/

## Data sources
- Bybit V5: /v5/market/instruments-info?category=option and /v5/market/tickers?category=option
- Delta India: https://api.india.delta.exchange/v2/tickers
- USD/INR indicative reference rate: open.er-api.com

## Limitations
This is an initial browser-only MVP. Exchange symbol formats and public API fields may change. Unmatched contracts are excluded rather than paired incorrectly. INR conversion is indicative, not an exchange settlement quote. Verify live contract details on the exchanges before trading. Informational tool only; not trading advice.
