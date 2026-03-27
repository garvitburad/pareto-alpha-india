# Analytical Frameworks — Full Specification

## Table of Contents
1. [Framework 1: Pareto Stock Screener](#f1)
2. [Framework 2: Sector Thesis Map](#f2)
3. [Framework 3: Macro Regime Detection](#f3)
4. [Framework 4: Institutional Flow Tracking](#f4)
5. [Framework 5: Bubble Risk Assessment](#f5)
6. [Framework 6: Theme Momentum Scoring](#f6)
7. [Framework 7: Position-Level Evaluation](#f7)
8. [Framework 8: Buy/Sell Signal Engine](#f8)

---

<a id="f1"></a>
## Framework 1: Pareto Stock Screener (Primary Filter)

Screen the universe of ~1,800 actively traded NSE stocks down to 30-50 candidates.

### Quantitative Filters (ALL must pass)
| Filter | Threshold | Notes |
|---|---|---|
| Market Cap | >₹10,000 Cr | Large + Upper Mid Cap |
| Revenue CAGR (3Y) | >12% | |
| EPS CAGR (3Y) | >15% | |
| ROE (TTM) | >15% | |
| ROCE (TTM) | >18% | |
| Debt/Equity | <0.5 | Exclude Banks/NBFCs from this filter |
| Interest Coverage | >4x | |
| Free Cash Flow | Positive 4 of last 5 years | |
| FCF Yield | >2% | |
| Promoter Holding | >40% | For non-MNC companies |
| Promoter Pledge | <5% of holdings | |
| FII + MF Holding | Increasing QoQ last 2 quarters | |

### Qualitative Filters (at least 4 of 6 must pass)
1. #1 or #2 market share in primary business segment
2. Pricing power demonstrated (gross margin stable or expanding over 3 years)
3. Management quality score (clean governance, no SEBI actions, consistent guidance delivery)
4. Sector tailwind alignment (see Framework 2 Sector Thesis)
5. Sustainable competitive moat (brand, network effects, cost advantage, switching cost, regulatory)
6. Capital allocation discipline (high incremental ROIC, sensible M&A, no empire building)

### Data Sources for Screening
- Primary: Screener.in (`https://www.screener.in/screens/new/`) — custom screen builder supports most quant filters
- Shareholding: Trendlyne (`https://trendlyne.com/equity/{TICKER}/shareholding/`)
- Qualitative: MoneyControl + company annual reports + web search

---

<a id="f2"></a>
## Framework 2: Sector Thesis — India's Wealth Creation Vectors (2025-2030)

### Tier Mapping

| Tier | Theme | Indian Sectors | Example Companies | Allocation |
|---|---|---|---|---|
| **Tier 1** | India's Capex & Defence Supercycle | Defence, Capital Goods, Railways, Power T&D | HAL, BEL, BHEL, L&T, ABB India, Siemens | 60% combined |
| **Tier 1** | Financialization of India | Private Banks, Wealth Mgmt, Insurance, AMCs | ICICI Bank, HDFC Bank, Bajaj Finance, SBI Life | |
| **Tier 1** | Digital India / Industry 4.0 | IT Services, SaaS, EMS, Semiconductor Design | TCS, Infosys, Dixon, Kaynes, KPIT Tech | |
| **Tier 2** | Healthcare & Pharma CDMO | CDMO, Hospitals, Diagnostics, API | Laurus Labs, Divi's Labs, Max Healthcare | 25% combined |
| **Tier 2** | Energy Transition | Renewables, Green Hydrogen, EV ecosystem | NTPC, Tata Power, Adani Green | |
| **Tier 2** | Consumption Premiumization | QSR, Branded FMCG, Retail, Auto OEMs | Titan, DMart, M&M, Trent | |
| **Tier 3** | Commodities / Resources | Metals, Mining, Oil & Gas | Coal India, Hindalco, ONGC | 15% combined |

### Why These Themes (India-Specific Rationale)

**Capex & Defence:** India's defence budget growing 12%+ CAGR, govt pushing indigenization (Make in India), ₹5.94L Cr defence budget FY26, order books at multi-year highs across PSU defence names.

**Financialization:** India's credit-to-GDP at ~55% vs 150%+ in developed economies. SIP flows creating structural equity demand floor. UPI/digital payments driving financial inclusion.

**Digital India:** IT services remain India's largest export earner. EMS sector growing 30%+ as China+1 accelerates. Semiconductor design capabilities emerging.

**Healthcare CDMO:** India becoming global CDMO hub. Patent cliff creating API/CDMO demand. Hospital chains scaling with insurance penetration.

**Energy Transition:** India committed to 500 GW non-fossil by 2030. PLI schemes for solar, batteries, green hydrogen.

**Consumption:** Rising per-capita income, premiumization trend, urbanization driving branded consumption.

**Commodities:** Tactical — play via energy security (coal) and metals cycle. Not structural long-term.

---

<a id="f3"></a>
## Framework 3: Macro Regime Detection (India-Adapted)

### Signals to Monitor

| Signal | Source | Bullish | Neutral | Bearish |
|---|---|---|---|---|
| RBI Policy Stance | RBI website | Easing | Neutral | Tightening |
| INR/USD Trend | Kite MCP / web | <2% depreciation | 2-4% | >4% depreciation |
| India VIX | NSE / Kite | <14 | 14-20 | >20 (>25 = Crisis) |
| FII Flow (30-day) | NSDL / Trendlyne | Net buyer | Mixed | Net seller |
| DII Flow (30-day) | NSDL / Trendlyne | Net buyer | Mixed | Net seller |
| Nifty A/D Ratio | NSE | Broad (>1.5) | Normal (1.0-1.5) | Narrow (<1.0) |
| Credit Growth | RBI data | >12% | 10-12% | <10% |
| GST Collections | PIB | Rising trend | Flat | Declining |
| Yield Curve (10Y-1Y) | RBI / web | Normal (>0.5%) | Flat (0-0.5%) | Inverted |
| Brent Crude | Web search | <$75 | $75-90 | >$90 |

### Regime Classification

| Regime | Conditions | Portfolio Action |
|---|---|---|
| **Risk-On Broadening** | Low VIX + FII buying + rate easing + broad A/D | Full allocation, add mid-caps |
| **Selective Growth** | Mixed signals | Stick to Tier 1, reduce Tier 3 |
| **Defensive Contraction** | High VIX + FII selling + tight policy | Raise cash, add defensives (Pharma, FMCG, IT) |
| **Crisis/Dislocation** | VIX >30 + sharp drawdown | Staged buying in highest-conviction names only |

---

<a id="f4"></a>
## Framework 4: Institutional Flow Tracking (Indian 13F Equivalent)

Since India doesn't have SEC 13F filings, use these proxies (all free):

### Data Points
| Signal | Source | Frequency |
|---|---|---|
| MF Holdings | AMFI monthly disclosure / Trendlyne | Monthly |
| FII/FPI Holdings | NSE shareholding pattern | Quarterly |
| DII Holdings | Insurance + MF combined | Quarterly |
| Promoter Buying/Selling | NSE SAST disclosures | As filed |
| Bulk/Block Deals | NSE website | Daily |
| Superinvestor Portfolios | Trendlyne | Quarterly |

### Superinvestors to Track (India)
- Rakesh Jhunjhunwala estate (Rare Enterprises)
- Dolly Khanna
- Vijay Kedia
- Ashish Kacholia
- Sunil Singhania (Abakkus Fund)
- Madhusudan Kela
- Anil Kumar Goel
- Mukul Agrawal

### Signal Strength Matrix
| MF Trend | FII Trend | Promoter Action | Signal |
|---|---|---|---|
| Accumulating | Accumulating | Buying | **Strong Buy** |
| Accumulating | Selling | Holding | **Hold / Selective Add** (typical in corrections) |
| Accumulating | Selling | Buying | **Buy** (smart money divergence) |
| Reducing | Selling | Selling | **Strong Sell / Red Flag** |
| Reducing | Reducing | Holding | **Caution** — investigate thesis |

---

<a id="f5"></a>
## Framework 5: Bubble Risk Assessment (India-Adapted Minsky Framework)

### Quantitative Scoring (0-12 points)

| Metric | 0 pts | 1 pt | 2 pts |
|---|---|---|---|
| India VIX | >18 | 12-18 | <12 (complacency) |
| Nifty PE vs 10Y avg | Within 1σ | >1σ above | >1.5σ above |
| IPO/SME IPO activity | Normal | Elevated | >50/quarter + crazy listing gains |
| Smallcap/Midcap premium | <25% | 25-50% | >50% vs Largecap PE |
| Retail participation | Normal | Growing | Demat additions >4M/month |
| Margin debt / F&O volumes | Normal | Elevated | Record highs |

### Qualitative Adjustment (0-3 points, strict evidence required)
| Factor | 0 pts | 1 pt |
|---|---|---|
| Narrative euphoria | Balanced views | "India is different this time" dominates |
| Retail behavior | Normal | Finfluencer bubble, F&O gambling visible |
| Regulatory warnings | None | SEBI/RBI actively cautioning retail |

### Action Mapping
| Score | Risk Level | Action |
|---|---|---|
| 0-4 | Normal | Full deployment, add on dips |
| 5-7 | Caution | Deploy slowly, tighten stop-losses |
| 8-9 | Elevated | No new positions, trail stops, partial profits |
| 10-12 | Euphoria | Raise 20-30% cash, exit Tier 3 entirely |
| 13-15 | Critical | Raise 40-50% cash, keep only highest-conviction Tier 1 |

---

<a id="f6"></a>
## Framework 6: Theme Momentum Scoring

### Theme Heat Score (0-100)
| Component | Weight | Methodology |
|---|---|---|
| Momentum | 25 pts | Nifty sectoral index returns vs Nifty 50 (1M, 3M, 6M weighted) |
| Volume confirmation | 25 pts | Above-avg delivery volumes in top 5 sector stocks |
| Uptrend breadth | 25 pts | % of sector constituents trading above 200 DMA |
| Earnings momentum | 25 pts | % of sector companies with earnings upgrades in last quarter |

### Lifecycle Maturity Score (0-100)
| Component | Weight | Methodology |
|---|---|---|
| Duration | 25 pts | Months of continuous outperformance (>18 months = high score) |
| Valuation stretch | 25 pts | Current sector PE vs own 5Y average (>1.5x = max score) |
| Crowding | 25 pts | NFO launches in sector, media mentions, finfluencer coverage |
| Policy dependency | 25 pts | Single govt policy continuation risk (high = more mature) |

### Lifecycle Stages
```
Emerging → Accelerating → Trending → Mature → Exhausting
```

| Stage | Heat | Maturity | Action |
|---|---|---|---|
| Emerging | 20-40 | 0-20 | **Overweight aggressively** |
| Accelerating | 40-70 | 20-40 | **Overweight** |
| Trending | 60-80 | 40-60 | **Market-weight** |
| Mature | 50-70 | 60-80 | **Underweight** |
| Exhausting | Declining | 80-100 | **Exit** |

---

<a id="f7"></a>
## Framework 7: Position-Level Evaluation (Quarterly Review)

### Thesis Validation Checklist (5 points)
For each holding, answer Y/N:
1. Original investment thesis still intact?
2. Earnings trajectory on track vs expectations?
3. Competitive position maintained or improved?
4. Management executing on stated plans?
5. Sector tailwind still active?

### Valuation Check
- Current PE vs entry PE vs sector median
- PEG ratio (PE / forward EPS growth rate)
- Price vs intrinsic value estimate (DCF or earnings-based)
- Margin of safety remaining (% below intrinsic value)

### Recommendation Matrix
| Thesis Score | Valuation | Recommendation |
|---|---|---|
| 5/5 | Undervalued (>20% MoS) | **STRONG ADD** |
| 4-5/5 | Fair value | **HOLD** |
| 3/5 | Any | **TRIM** (reduce to half weight) |
| <3/5 | Any | **SELL** (exit fully) |
| Any | Any + governance red flag | **IMMEDIATE SELL** |

---

<a id="f8"></a>
## Framework 8: Buy/Sell Signal Engine (Value Investing, 6M-3Y Horizon)

### Buy Signal Scoring (0-10 Conviction Scale)

**Valuation (0-3 points):**
- Trailing PE < sector median AND < own 5Y average median → 1pt
- PEG ratio < 1.0 → 1pt
- Price < intrinsic value by >20% (margin of safety) → 1pt

**Quality (0-3 points):**
- Passes Framework 1 Pareto Screen (all quant + 4/6 qual) → 1pt
- Rising institutional ownership (MF + FII increasing 2 consecutive quarters) → 1pt
- Promoter buying in last 6 months OR zero pledge → 1pt

**Momentum & Timing (0-2 points):**
- Price within 15% of 52-week low OR bouncing off key support → 1pt
- Sector in Emerging or Accelerating lifecycle (Framework 6) → 1pt

**Macro Alignment (0-2 points):**
- Macro regime is Risk-On or Selective Growth (Framework 3) → 1pt
- Bubble risk score < 7 (Framework 5) → 1pt

### Buy Signal Classification
| Score | Signal | Action |
|---|---|---|
| 8-10 | **STRONG BUY** | Deploy immediately, full target weight |
| 6-7 | **BUY** | Deploy in 2 tranches over 2-4 weeks |
| 4-5 | **WATCHLIST BUY** | Add to watchlist, wait for better entry/catalyst |
| <4 | **NO SIGNAL** | Does not qualify |

### Sell Signal Scoring (0-10 Urgency Scale)

**Thesis Breakdown (0-4 points):**
- Investment thesis invalidated (any invalidation trigger hit) → 2pts
- 2+ consecutive quarters earnings miss → 1pt
- Competitive position deteriorating → 1pt

**Valuation Excess (0-3 points):**
- Trailing PE > 1.5x sector median → 1pt
- PEG ratio > 2.5 → 1pt
- Price > intrinsic value by >30% → 1pt

**Institutional Exit (0-2 points):**
- FII reducing + MF reducing 2+ consecutive quarters → 1pt
- Promoter selling (non-planned, non-tax) → 1pt

**Red Flags (0-1 point — override trigger):**
- Governance issue, SEBI action, auditor qualification, related party concern → 1pt
- **If this triggers → IMMEDIATE SELL regardless of total score**

### Sell Signal Classification
| Score | Signal | Action |
|---|---|---|
| 8-10 | **IMMEDIATE SELL** | Exit entire position next trading day |
| 6-7 | **SELL** | Exit over 1-2 weeks |
| 4-5 | **TRIM** | Reduce to half weight, trailing stop on rest |
| <4 | **HOLD** | No sell signal active |

### Signal Freshness Rules
- Buy signals valid for **30 days** from generation. Re-score after expiry.
- Sell signals valid **until acted upon** or explicitly dismissed with recorded reasoning.
- All active signals stored in `signals/buy_signals.json` and `signals/sell_signals.json`.
