# Data Sources — Free Indian Market Data

All sources below are free. No paid APIs required.

## Primary: Kite MCP (Zerodha)

Requires a Zerodha Kite account (paper or live).

| Tool | Use Case |
|---|---|
| `kite:search_instruments` | Find NSE/BSE instrument tokens by name |
| `kite:get_ltp` | Last traded price for holdings/watchlist |
| `kite:get_ohlc` | Open/High/Low/Close for current day |
| `kite:get_quotes` | Full quote data (price, volume, OI, bid/ask) |
| `kite:get_historical_data` | OHLC candles for any timeframe (daily/weekly/monthly) |
| `kite:get_holdings` | Current Demat holdings with P&L |
| `kite:get_positions` | Intraday + delivery positions |
| `kite:get_orders` | Order book (placed, executed, pending) |
| `kite:get_margins` | Available margin and cash balance |

## Secondary: Free Web Sources

### Screener.in
- **URL:** `https://www.screener.in/company/{TICKER}/`
- **Screen builder:** `https://www.screener.in/screens/new/`
- **What to fetch:** Revenue, PAT, EPS, ROE, ROCE, D/E, promoter holding, FCF, peer comparison, 10-year financial history, quarterly results
- **Best for:** Quantitative screening (Framework 1), financial deep dives
- **Notes:** No login required for basic data. Premium adds export and custom ratios.

### Trendlyne
- **URL:** `https://trendlyne.com/equity/{TICKER}/`
- **Shareholding:** `https://trendlyne.com/equity/{TICKER}/shareholding/`
- **What to fetch:** MF holdings, FII holdings, promoter changes, superinvestor portfolios, analyst consensus, Trendlyne scores (momentum, valuation, quality)
- **Best for:** Institutional flow tracking (Framework 4), analyst signals (Tab 7)
- **Notes:** Free tier has most data. Some features locked behind premium.

### NSE India
- **URL:** `https://www.nseindia.com/`
- **Corporate announcements:** `https://www.nseindia.com/companies-listing/corporate-filings-announcements`
- **Shareholding patterns:** Available quarterly per company
- **Bulk/block deals:** `https://www.nseindia.com/market-data/bulk-deal-data`
- **What to fetch:** Shareholding patterns, SAST disclosures, corporate actions, index data, India VIX
- **Best for:** Official shareholding data, insider trades, VIX data
- **Notes:** API has rate limits. Use web_fetch with appropriate headers.

### MoneyControl
- **URL:** `https://www.moneycontrol.com/`
- **What to fetch:** News, analyst ratings, consensus estimates, financial statements, peer comparison
- **Best for:** News sentiment, analyst coverage (Tab 7), earnings calendar
- **Notes:** Best for narrative/news context around holdings.

### Pulse by Zerodha
- **URL:** `https://pulse.zerodha.com/`
- **What to fetch:** Aggregated market news, trending stories
- **Best for:** Morning check workflow — overnight news scan

### Economic Times
- **URL:** `https://economictimes.indiatimes.com/`
- **What to fetch:** Government contract awards, policy announcements, budget news, defence deals
- **Best for:** Government signal tracking (Tab 4)

### Press Information Bureau (PIB)
- **URL:** `https://pib.gov.in/`
- **What to fetch:** Official government announcements — defence contracts, PLI disbursements, policy changes
- **Best for:** Primary source for government contract signals

### BSE India
- **URL:** `https://www.bseindia.com/`
- **What to fetch:** Corporate filings, annual reports, board meeting outcomes
- **Best for:** Corporate actions, official disclosures

### AMFI (Association of Mutual Funds in India)
- **URL:** `https://www.amfiindia.com/`
- **What to fetch:** Monthly MF portfolio disclosures, SIP flow data, AUM trends
- **Best for:** MF accumulation/distribution signals

### NSDL FPI Monitor
- **URL:** `https://www.fpi.nsdl.co.in/`
- **What to fetch:** Daily FII/FPI investment data (equity + debt)
- **Best for:** FII flow tracking for macro regime assessment

### RBI Data
- **URL:** `https://www.rbi.org.in/`
- **What to fetch:** Repo rate, policy stance, credit growth, forex reserves
- **Best for:** Macro regime signals

### SIPRI (Defence Spending)
- **URL:** `https://www.sipri.org/`
- **What to fetch:** Global defence spending data by country
- **Best for:** Geopolitical scenario modeling (NATO rearms scenario)

## Data Fetching Best Practices

1. **Rate limiting:** Space web_fetch calls. Don't hammer any single source with rapid sequential requests.
2. **Screener.in is your workhorse:** Most quantitative filters can be answered from a single Screener page fetch.
3. **Trendlyne for institutional data:** Shareholding patterns are cleanest here.
4. **Always cross-verify:** For critical decisions (buy/sell), verify key data points across 2 sources.
5. **Cache mentally:** If you've already fetched a company's data in the current session, don't re-fetch unless prices need updating.
6. **NSE can be flaky:** If NSE website returns errors, fall back to Screener or Trendlyne for the same data.
