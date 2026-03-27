# Dashboard Specification — Pareto Alpha India

## Overview

Single-file, self-contained HTML dashboard (`pareto_dashboard.html`) using Chart.js, vanilla JS, and embedded CSS. No server required — opens directly in any browser.

### Design System
- **Background:** #0a0a0a (dark terminal)
- **Surface:** #1a1a1a (cards), #111111 (secondary)
- **Green (gains):** #00ff88
- **Red (losses):** #ff4444
- **Blue (benchmark):** #4488ff
- **Amber (signals):** #ffaa00
- **Gold (headers):** #ffd700
- **Text primary:** #e0e0e0
- **Text secondary:** #888888
- **Fonts:** IBM Plex Mono (data/tables), Bebas Neue (headers/titles)
- **Charts:** Chart.js loaded via CDN (`https://cdn.jsdelivr.net/npm/chart.js`)

### Data Loading
The dashboard reads data from embedded `const DATA = { ... }` blocks at the top of the HTML file. When regenerating, read all JSON files from the GitHub repo and embed them:
- `holdings.json`
- `performance_history.json`
- `buy_signals.json`, `sell_signals.json`
- `geopolitical_signals.json`
- `scenario_models.json`
- `attribution_history.json`
- `macro_signals.json`
- `bubble_risk_history.json`
- `decision_log.json` (last 50 entries)
- `assumption_changelog.json` (last 20 entries)

---

## Tab 1: Portfolio Overview

**Components:**
1. **NAV Card** — Current portfolio value, total invested, total P&L (₹ and %), cash reserve, today's change
2. **Performance Chart** (Chart.js line) — Portfolio NAV time series vs Nifty 50 benchmark overlay, alpha line. Timeframe toggles: 1M, 3M, 6M, 1Y, YTD, Since Inception
3. **Holdings Table** — Columns: Ticker, Sector, Tier, Weight%, Current Price, Avg Buy Price, P&L%, Status (HOLD/ADD/TRIM/SELL badge). Color gradient green→red by P&L. Sortable by any column.
4. **Asset Allocation Donuts** — Two donut charts side by side: (a) By Sector, (b) By Tier
5. **Key Metrics Bar** — Total alpha bps, estimated Sharpe ratio, max drawdown %, win rate %, cash %

## Tab 2: Attribution Analysis

**Components:**
1. **Alpha Attribution Waterfall** (Chart.js bar) — Each bar = one holding's contribution to total alpha. Green positive, red negative. Sorted by magnitude.
2. **Sector Attribution** — Sector-level rollup: which sectors drove alpha vs dragged
3. **Correlation Matrix Heatmap** — Pairwise correlation of all holdings (30-day rolling). Color scale: blue (negative) → white (0) → red (high positive). Highlight clusters >0.8 as diversification risk.
4. **Risk Metrics Panel:**
   - Portfolio beta vs Nifty 50
   - Annualized volatility
   - Maximum drawdown (peak-to-trough with dates)
   - HHI concentration index
   - Largest sector weight

## Tab 3: Signal Feed

**Components:**
1. **Live Signal Cards** (newest first) — Each card: Ticker, Action badge (BUY green / SELL red / TRIM amber / WATCH blue), Conviction score (X/10), Date generated, Expiry date, 2-line reasoning, Framework badges applied. Filter buttons: Active / All / Buy Only / Sell Only.
2. **Signal History Timeline** — Visual timeline showing all signals generated with outcome overlay (acted upon? what happened?)
3. **Watchlist Panel** — Stocks under research: name, sector, current price, distance from buy trigger price

## Tab 4: Government Contract & Policy Signals

**Components:**
1. **Contract Signal Feed** (newest first) — For each portfolio company: contract/order details, source, date, value (₹), counterparty (MoD, Railways, NTPC, etc.), impact badge (Material >5% of order book / Incremental). Data from: PIB, BSE announcements, company filings, Economic Times.
2. **Policy Tracker Table** — Key policies: Defence Budget, PLI Schemes (Solar, Semiconductor, EV Battery), Banking Reforms, Energy Policy, Infra Pipeline. Columns: Policy, Status (Active/Under Review/At Risk), Portfolio exposure %, affected holdings.
3. **Order Book Tracker** (for capital goods/defence holdings) — Current order book value, QoQ inflow trend, Book-to-bill ratio

## Tab 5: Geopolitical Heat Map

**Components:**
1. **World Map** (SVG) — Regions color-coded by tension: green → yellow → orange → red. Active tension zones with icons. Click zone → shows portfolio impact panel.
2. **Tension-to-Portfolio Mapping Table:**

| Tension Zone | Escalation (1-5) | Beneficiaries (green) | At-Risk (red) | Net Impact |
|---|---|---|---|---|
| Taiwan Strait | X | IT nearshoring plays | EMS with TSMC dep | +/-X% |
| Ukraine/Russia | X | Energy, Defence | — | +/-X% |
| Middle East | X | Oil & Gas, Coal | Paints, Airlines, FMCG | +/-X% |
| NATO spending ↑ | X | Defence exporters, Capital goods | — | +/-X% |
| India-China border | X | Defence, China+1 EMS | — | +/-X% |
| US-China trade | X | Pharma API, IT, EMS | — | +/-X% |

3. **Historical Tension Timeline** — How past geopolitical events correlated with portfolio moves

## Tab 6: Scenario Models

Five scenario models displayed as a comparison matrix + individual detail panels.

**Scenario A: "NATO Rearms"**
- Premise: European defence budgets 2% → 3% GDP
- Winners: Defence (HAL, BEL, BHEL with export contracts), Capital goods
- Losers: Minimal (monitor EUR/INR)
- Portfolio impact estimate: +X% to -Y%
- Recommended action

**Scenario B: "Taiwan Crisis"**
- Premise: Military escalation in Taiwan Strait
- Winners: Defence, Domestic substitution, Coal (energy security)
- Losers: IT services (client disruption), EMS (supply chain)
- Portfolio impact estimate

**Scenario C: "Peace Dividend"**
- Premise: Ukraine ceasefire, global defence budgets cut
- Winners: Consumption, Banks (lower oil → lower rates), Infra
- Losers: Defence, Oil & Gas
- Portfolio impact estimate

**Scenario D: "AI Bubble Bursts"**
- Premise: AI capex peaks, revenue fails to materialize
- Winners: Value stocks, Domestic consumption, Banks
- Losers: IT services, EMS/semiconductor, cloud infra
- Portfolio impact estimate

**Scenario E: "AI Unemployment Shock"**
- Premise: AI-driven unemployment 15%+ globally
- Winners: Staples, Pharma, Govt-dependent (Defence, Railways)
- Losers: Discretionary, Real estate, IT, Banks (NPA risk)
- Portfolio impact estimate

**Components:**
- Scenario comparison matrix (all 5 side-by-side in a table)
- Portfolio P&L heatmap under each scenario (holdings × scenarios grid)
- Probability-weighted expected return
- Portfolio tilts recommended per scenario

## Tab 7: Analyst & Market Signals

**Components per holding:**
1. Analyst consensus: Buy/Hold/Sell count + consensus target price vs current (upside %)
2. Recent rating changes in last 30 days (upgrades/downgrades)
3. Insider activity: promoter/KMP buys/sells with dates and values
4. Delivery volume ratio as short-interest proxy (low delivery = speculative)
5. Aggregated sentiment badge: Bullish / Neutral / Bearish

**Additional:**
- Earnings calendar: next reporting date per holding
- Earnings surprise tracker: last 4 quarters beat/miss/inline

## Tab 8: Macro Dashboard

**Components:**
1. **Regime Badge** — Large indicator: Risk-On (green) / Selective (yellow) / Defensive (orange) / Crisis (red)
2. **Bubble Risk Gauge** — 0-15 dial with color zones matching action mapping
3. **Macro Metrics Panel:**
   - India VIX (value + sparkline)
   - Nifty 50 PE (value vs 10Y avg line)
   - FII net flow 30-day (value + bar)
   - DII net flow 30-day (value + bar)
   - Brent crude (value + sparkline)
   - USD/INR (value + sparkline)
   - 10Y G-Sec yield (value)
   - RBI repo rate + stance badge
4. **Sector Rotation Radar** — Nifty sectoral indices relative performance (1M returns as radar/spider chart)
5. **Theme Lifecycle Grid** — All tracked themes: name, heat score (colored bar), lifecycle stage badge, maturity score

## Tab 9: Rebalance Plan

**Components:**
1. **Current vs Target** — Side-by-side horizontal bar chart (current weight vs target weight per holding)
2. **Action List Table** — Ticker, Current Weight, Target Weight, Delta, Action (ADD/TRIM/SELL/HOLD badge), Estimated Trade Value (₹), Priority (1=most urgent)
3. **Consolidation Panel** (if >15 positions) — Which to exit, concentration score before/after, expected alpha impact
4. **Cash Deployment Plan** — Available cash, top candidates ranked by conviction score, tranche schedule
5. **Decision Preview** — What will be written to `decision_log.json` if actions are executed

---

## Build Instructions

When generating or updating the dashboard:

1. Read all JSON files from the repo
2. Embed data as JS constants at top of file: `const HOLDINGS = {...}; const PERFORMANCE = {...};` etc.
3. Structure: Single HTML file with `<style>` block, embedded data, tab navigation JS, Chart.js charts
4. Load Chart.js from CDN: `<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>`
5. Load fonts from Google Fonts: IBM Plex Mono + Bebas Neue
6. Use CSS Grid for responsive layout
7. Tab switching via vanilla JS (no framework needed)
8. All charts use Chart.js with dark theme config (grid lines #333, text #888)
9. Output to `dashboard/pareto_dashboard.html`
10. Must be viewable by opening the HTML file directly — no server, no build step
