# Pareto Alpha India

### Stop guessing. Start investing like the top 1% — with AI doing the heavy lifting.

---

Most retail investors in India hold 30-50 stocks, chase tips from Telegram groups, and have no idea why they bought half their portfolio. Meanwhile, the data is clear: **fewer than 5% of listed stocks create over 80% of all stock market wealth** (Bessembinder, 2018). The rest are noise.

**Pareto Alpha India** is a free, open-source AI-powered investment research system that helps you find those 5% of Indian stocks — and gives you the discipline to hold them with conviction.

It connects to your Zerodha Kite account, pulls real-time NSE/BSE data, runs 8 institutional-grade analytical frameworks, and gives you a live portfolio dashboard — all through a simple conversation with Claude AI. No Bloomberg terminal. No paid APIs. No subscriptions.

---

## What You Get

### Your own AI equity research analyst — for free

Ask a question like *"Should I buy BHEL at current levels?"* and get back a full institutional-quality analysis: valuation metrics, thesis with bear case, conviction score, sector positioning, macro regime check, and whether it fits your portfolio construction rules. The kind of analysis a ₹2 Cr/year equity analyst would produce — in 30 seconds.

### A 9-tab live portfolio dashboard

One HTML file you open in your browser. No server, no setup. Dark terminal aesthetic. Real-time NAV tracking against Nifty 50, attribution analysis showing which stocks are actually making you money, active buy/sell signals, geopolitical impact mapping, scenario modeling (what happens to your portfolio if Taiwan escalates? If AI spending collapses?), macro regime indicators, and a rebalancing plan. Refresh it weekly.

### Buy and sell signals you can actually trust

Every signal comes with a conviction score (0-10), clear reasoning, the frameworks that generated it, and a 30-day expiry so stale signals don't mislead you. Buy signals combine valuation, quality, timing, and macro alignment. Sell signals flag thesis breakdowns, valuation excess, and institutional exits. No vague "buy for long term" advice — specific, scored, time-bound signals.

### A decision journal that makes you a better investor

Every buy, sell, thesis change, and assumption update gets logged to a GitHub repository with full context — what you bought, why, what conviction level, what the macro regime was, what your bear case was. Six months later, when a position isn't working, you can trace back to exactly which assumption broke. This is how institutional investors learn from mistakes. Now you can too.

### Macro regime awareness — know when to be aggressive and when to sit on cash

The system classifies the Indian market into four regimes — Risk-On, Selective, Defensive, and Crisis — using 10 India-specific signals (RBI stance, India VIX, FII/DII flows, credit growth, crude oil, yield curve, GST collections). Each regime comes with specific portfolio actions. You stop making emotional decisions and start making regime-appropriate ones.

### Bubble detection before it's too late

A 0-15 Minsky-framework bubble score adapted specifically for India — tracking VIX complacency, Nifty PE stretch, IPO frenzy, smallcap premiums, retail participation surges, and F&O gambling levels. When the score crosses 10, you start raising cash. When it hits 13, you go to 40-50% cash. You'll never be the last person holding when the music stops.

### Sector rotation done right

Instead of chasing whatever sector CNBC-TV18 is talking about this week, you get a lifecycle-stage framework for every major Indian investment theme — from Defence Capex Supercycle to Digital India to Energy Transition. Each theme is scored on heat (momentum + volume + breadth + earnings) and maturity (duration + valuation stretch + crowding). You overweight emerging themes and exit exhausting ones — before the crowd figures it out.

### Geopolitical scenario modeling for your specific portfolio

Five pre-built scenarios (NATO rearmament, Taiwan crisis, peace dividend, AI bubble burst, AI unemployment shock) mapped to your actual holdings. You see exactly which stocks win and which lose under each scenario, with estimated portfolio impact. When headlines hit, you already have a playbook.

---

## Who This Is For

**You're a self-directed Indian equity investor** who wants to move beyond stock tips and build a serious, concentrated portfolio of 12-15 high-conviction positions. You're willing to do the research but want AI to accelerate it. You have a Zerodha account (or are willing to open one). You care about process, not just outcomes.

This is **not** for day traders, F&O speculators, or anyone looking for intraday tips. This is a 6-month to 3-year wealth creation framework built on fundamentals, institutional flows, and macro awareness.

---

## How It Works

**5-minute setup. Then just talk to Claude.**

1. **Fork this repo** to your GitHub account
2. **Connect Kite MCP** (Zerodha) to Claude — takes 2 minutes
3. **Tell Claude:** *"Initialize my Pareto Alpha portfolio from my Kite holdings"*
4. **Start asking questions:**
   - *"Screen Indian stocks for my portfolio"*
   - *"What's the macro regime right now?"*
   - *"Should I add Coal India at current levels?"*
   - *"Quarterly rebalance review"*
   - *"Update the dashboard"*
   - *"Morning check"*

Claude reads your portfolio state from GitHub, pulls real-time prices from Kite, runs the relevant frameworks, gives you an answer, and logs everything back to your repo. Every session starts with context from your past decisions — it remembers why you bought each stock, what assumptions you made, and flags when those assumptions change.

---

## The 8 Analytical Frameworks

| # | Framework | What It Does For You |
|---|---|---|
| 1 | **Pareto Stock Screener** | Filters ~1,800 NSE stocks down to 30-50 using 12 quantitative + 6 qualitative criteria — so you only spend time on stocks worth researching |
| 2 | **Sector Thesis Map** | Maps India's biggest wealth creation themes (2025-2030) across 3 tiers with allocation guidance — so your portfolio is positioned for where India is going, not where it's been |
| 3 | **Macro Regime Detection** | Classifies the market using 10 India-specific signals — so you know whether to deploy cash aggressively or sit tight |
| 4 | **Institutional Flow Tracking** | Tracks what mutual funds, FIIs, promoters, and superinvestors (Dolly Khanna, Vijay Kedia, Ashish Kacholia) are buying — so you follow smart money, not Telegram tips |
| 5 | **Bubble Risk Assessment** | Scores market euphoria on a 0-15 scale — so you raise cash before crashes, not after |
| 6 | **Theme Momentum Scoring** | Tracks sector lifecycle stages from Emerging to Exhausting — so you ride themes early and exit before they roll over |
| 7 | **Position-Level Evaluation** | Validates your thesis on every holding quarterly — so you hold winners for the right reasons and cut losers before they become baggage |
| 8 | **Buy/Sell Signal Engine** | Generates conviction-scored signals combining all frameworks — so every trade has a clear rationale and paper trail |

---

## What Makes This Different

**It's free.** No subscription, no premium tier, no "contact sales." Fork the repo, connect Kite, and go. All market data comes from free sources — Screener.in, Trendlyne, NSE, AMFI, and Kite MCP.

**It remembers.** Unlike ChatGPT conversations that vanish, every analysis and decision lives in your GitHub repo with full version history. Ask "Why did I buy BHEL?" six months later and get the exact answer with the assumptions you made at the time.

**It's honest.** Every buy recommendation comes with a bear case. Every sell recommendation comes with a bull case. The system is designed to fight confirmation bias, not feed it.

**It's yours.** Fork it, customize the screening filters, add your own sector themes, change the scenario models. The system adapts to your investment style, not the other way around.

---

## Quick Start

### Prerequisites

- A [Claude](https://claude.ai) account (Pro or Team recommended)
- A [Zerodha Kite](https://kite.zerodha.com) account (paper trading works too)
- A GitHub account

### Step 1: Fork This Repo

Click the **Fork** button at the top of this page, then clone it:

```bash
git clone https://github.com/YOUR_USERNAME/pareto-alpha-india.git
cd pareto-alpha-india
```

### Step 2: Connect Kite MCP to Claude

1. Go to [Claude.ai](https://claude.ai) → Settings → Connected Apps
2. Search for "Kite" / "Zerodha" MCP
3. Authenticate with your Zerodha credentials
4. Verify by asking Claude: *"Can you pull my Kite holdings?"*

> **Don't have Kite MCP?** You can still use this system by manually providing your holdings data. See [Manual Setup](#manual-setup) below.

### Step 3: Set Up Claude Project

1. Go to Claude.ai → Projects → Create New Project
2. Name it: `Pareto Alpha India`
3. Paste the contents of [`SKILL.md`](./SKILL.md) as the Project System Prompt
4. Add the files from [`references/`](./references/) as Project Knowledge

**Or, if using Claude Cowork:**
1. Clone this repo into your Cowork workspace
2. The SKILL.md will be auto-detected as a skill
3. Just start talking to Claude

### Step 4: Initialize Your Portfolio

Tell Claude:
```
Initialize my Pareto Alpha portfolio from my Kite holdings.
```

Claude will pull your current holdings, populate all the JSON files, run an initial macro assessment, and generate your first dashboard. You're ready to go.

---

## Daily, Weekly, and Quarterly Workflows

**Daily (2 minutes):** Say *"Morning check"* — get overnight news affecting your holdings, any signals that triggered, urgency flags.

**Weekly:** Say *"Update the dashboard"* — regenerates the HTML dashboard with latest prices, signals, and macro data.

**When researching:** Ask anything — *"Should I buy BHEL?"*, *"Is the Defence theme exhausting?"*, *"Screen some new stocks"*

**Quarterly:** Say *"Quarterly rebalance review"* — full thesis validation on every holding, fresh macro assessment, rebalancing plan with specific actions.

---

## Manual Setup

If you don't have Kite MCP, you can still use the full system:

1. Fork the repo
2. Manually fill `portfolio/holdings.json` with your current holdings (follow the schema in `references/repo-templates.md`)
3. Set up the Claude Project with SKILL.md as the system prompt
4. Tell Claude: *"I've manually populated my holdings.json. Run the initialization workflow."*

Claude will use web search to pull current prices and fundamentals from Screener.in and Trendlyne.

---

## Customize It

**Change screening filters:** Edit `config/filters.json` or just tell Claude — *"Change the minimum ROE filter to 18%"*

**Add sector themes:** Tell Claude — *"Add India's Space Economy as a new Tier 2 theme"*

**Change scenario models:** Tell Claude — *"Replace AI Unemployment with India-Pakistan Escalation"*

**Adjust position limits:** Tell Claude — *"Increase max position size to 15%"*

The system is designed to be conversational. You rarely need to edit files directly.

---

## Repository Structure

```
pareto-alpha-india/
├── SKILL.md                    # Claude system prompt (the brain)
├── README.md                   # You are here
├── references/
│   ├── frameworks.md           # All 8 frameworks — full specification
│   ├── dashboard-spec.md       # 9-tab dashboard build spec
│   ├── repo-templates.md       # JSON schemas + journal rules
│   └── data-sources.md         # Free Indian market data sources
├── templates/                  # Empty JSON templates (copied during init)
├── scripts/
│   └── init_repo.sh            # Repository initialization script
├── portfolio/                  # Your portfolio data (populated after init)
├── decisions/                  # Your decision history
├── signals/                    # Your active buy/sell signals
├── analytics/                  # Your performance analytics
├── assumptions/                # Your macro/stock assumptions
├── dashboard/                  # Your generated dashboard HTML
│   └── pareto_dashboard.html
└── config/                     # Your screening filters + watchlist
```

---

## Philosophy

**Concentration beats diversification for wealth creation.** Bessembinder's research is unambiguous — the top 1% of stocks generate the majority of total stock market returns. We target 12-15 high-conviction positions, not 50 mediocre ones.

**Decisions without records are guesses.** If you can't explain why you bought a stock six months ago, you're gambling. Every decision here is logged with full context, so you can learn from both your wins and your mistakes.

**Free data is enough.** India's market data ecosystem (Screener.in, Trendlyne, NSE, AMFI) provides everything needed for serious fundamental analysis. Kite MCP adds real-time pricing. You don't need a Bloomberg terminal to invest well.

---

## Limitations

- **Not real-time trading.** This is a 6-month to 3-year wealth creation framework. No intraday, no F&O.
- **Not financial advice.** This is a research and portfolio management tool. All signals are AI-generated and should be validated with your own judgment.
- **Data freshness.** Fundamentals update quarterly. Kite MCP provides real-time prices.
- **Single user.** Each fork is one person's portfolio.

---

## Contributing

Found a way to make this better? PRs welcome.

- **New frameworks:** Add to `references/frameworks.md`, update SKILL.md
- **Dashboard improvements:** Update `references/dashboard-spec.md`
- **New data sources:** Add to `references/data-sources.md`
- **Bug fixes:** Open an issue with the query you used and the unexpected output

---

## License

MIT — Use it, fork it, build on it. Just don't hold anyone liable for your investment decisions.

---

## Acknowledgements

- **Pareto Principle** framework inspired by Bessembinder's research on stock market wealth concentration
- **Druckenmiller's Philosophy** on conviction-based position sizing
- **Minsky/Kindleberger Framework** for bubble risk assessment
- Built for use with [Claude](https://claude.ai) by [Anthropic](https://anthropic.com)
- Market data via [Zerodha Kite](https://kite.zerodha.com), [Screener.in](https://screener.in), [Trendlyne](https://trendlyne.com)

---

*Built by an Indian retail investor who got tired of stock tips and wanted a system. Now it's yours.*
