# GitHub Repository Templates & Schemas

## Repository Structure

```
pareto-alpha-india/
├── README.md
├── portfolio/
│   ├── holdings.json
│   ├── target_portfolio.json
│   └── cash_position.json
├── decisions/
│   ├── decision_log.json
│   ├── thesis_log.json
│   └── rebalance_log.json
├── signals/
│   ├── buy_signals.json
│   ├── sell_signals.json
│   ├── macro_signals.json
│   └── geopolitical_signals.json
├── analytics/
│   ├── performance_history.json
│   ├── attribution_history.json
│   ├── scenario_models.json
│   └── bubble_risk_history.json
├── assumptions/
│   ├── current_assumptions.json
│   └── assumption_changelog.json
├── dashboard/
│   └── pareto_dashboard.html
└── config/
    ├── watchlist.json
    └── filters.json
```

---

## JSON Schemas

### `portfolio/holdings.json`
```json
{
  "last_updated": "ISO-8601 datetime with timezone",
  "total_invested": 0,
  "current_value": 0,
  "cash_reserve": 0,
  "holdings": [
    {
      "ticker": "BHEL",
      "exchange": "NSE",
      "sector": "Capital Goods",
      "tier": "Tier 1",
      "quantity": 200,
      "avg_buy_price": 245.50,
      "current_price": 278.00,
      "weight_pct": 8.5,
      "target_weight_pct": 9.0,
      "unrealized_pnl": 6500,
      "unrealized_pnl_pct": 13.24,
      "entry_date": "2026-01-15",
      "thesis_version": "v2",
      "last_reviewed": "2026-03-15",
      "status": "HOLD"
    }
  ]
}
```

### `portfolio/target_portfolio.json`
```json
{
  "last_updated": "ISO-8601",
  "model": "Pareto Alpha Growth",
  "target_positions": 13,
  "allocation": {
    "tier_1_pct": 60,
    "tier_2_pct": 25,
    "tier_3_pct": 15,
    "cash_pct": 5
  },
  "sector_limits": {
    "max_single_sector_pct": 30,
    "max_single_position_pct": 12
  },
  "targets": [
    {
      "ticker": "BHEL",
      "target_weight_pct": 9.0,
      "tier": "Tier 1",
      "sector": "Capital Goods"
    }
  ]
}
```

### `portfolio/cash_position.json`
```json
{
  "last_updated": "ISO-8601",
  "total_cash": 150000,
  "earmarked": [
    {
      "purpose": "Tranche 2: COALINDIA",
      "amount": 40000,
      "target_date": "2026-04-01",
      "condition": "Price below 380"
    }
  ],
  "unallocated": 110000
}
```

### `decisions/decision_log.json`
```json
{
  "decisions": [
    {
      "id": "DEC-2026-0042",
      "timestamp": "ISO-8601",
      "action": "BUY|SELL|TRIM|ADD|HOLD",
      "ticker": "COALINDIA",
      "quantity": 100,
      "price": 385.00,
      "total_value": 38500,
      "conviction_score": 8.5,
      "trigger": "Short description of what triggered this decision",
      "thesis_summary": "2-3 sentence investment thesis at time of decision",
      "bear_case": "Primary risk acknowledged",
      "macro_regime_at_decision": "Crisis/Dislocation",
      "bubble_risk_at_decision": 3,
      "frameworks_applied": ["F1-Screener", "F3-Macro", "F5-Bubble", "F8-BuySell"],
      "prior_assumption_version": "v3",
      "outcome": null,
      "outcome_pnl_pct": null,
      "outcome_date": null,
      "review_notes": []
    }
  ]
}
```

### `decisions/thesis_log.json`
```json
{
  "theses": {
    "BHEL": {
      "current_version": "v2",
      "versions": [
        {
          "version": "v1",
          "date": "2025-12-01",
          "thesis": "Core investment thesis text",
          "target_price": 320,
          "timeframe": "18 months",
          "key_assumptions": [
            "Defence budget continues 12%+ CAGR",
            "Execution improves"
          ],
          "invalidation_triggers": [
            "Order book declines >10% QoQ",
            "EBITDA margin falls below 8%"
          ]
        },
        {
          "version": "v2",
          "date": "2026-02-15",
          "thesis": "Updated thesis with new developments",
          "target_price": 350,
          "timeframe": "18 months",
          "change_reason": "What changed and why",
          "key_assumptions": [],
          "invalidation_triggers": []
        }
      ]
    }
  }
}
```

### `decisions/rebalance_log.json`
```json
{
  "rebalances": [
    {
      "id": "REB-2026-Q1",
      "date": "2026-03-31",
      "trigger": "Quarterly review",
      "macro_regime": "Selective Growth",
      "bubble_risk": 5,
      "actions": [
        {"ticker": "TITAN", "action": "TRIM", "from_weight": 10.2, "to_weight": 6.0, "reason": "Overvalued, PEG >2.5"},
        {"ticker": "ICICIBANK", "action": "ADD", "from_weight": 7.0, "to_weight": 10.0, "reason": "Strong Q3, underweight vs target"}
      ],
      "portfolio_before": {"positions": 15, "hhi": 850, "top_sector": "Defence 28%"},
      "portfolio_after": {"positions": 13, "hhi": 920, "top_sector": "Banking 26%"},
      "decisions_generated": ["DEC-2026-0050", "DEC-2026-0051"]
    }
  ]
}
```

### `signals/buy_signals.json`
```json
{
  "active_signals": [
    {
      "ticker": "DATAPATTNS",
      "signal": "BUY",
      "conviction_score": 7,
      "date_generated": "2026-03-20",
      "expiry_date": "2026-04-19",
      "status": "ACTIVE",
      "scoring_breakdown": {
        "valuation": 2,
        "quality": 2,
        "momentum_timing": 1,
        "macro_alignment": 2
      },
      "reasoning": "Defence electronics leader, strong order book, trading near 52W low. PEG <1 at current levels.",
      "target_entry_price": 2100,
      "frameworks_applied": ["F1", "F2", "F3", "F5", "F8"],
      "acted_upon": false,
      "acted_date": null,
      "acted_price": null
    }
  ],
  "expired_signals": []
}
```

### `signals/sell_signals.json`
```json
{
  "active_signals": [
    {
      "ticker": "ASIANPAINT",
      "signal": "TRIM",
      "urgency_score": 5,
      "date_generated": "2026-03-15",
      "status": "ACTIVE",
      "scoring_breakdown": {
        "thesis_breakdown": 1,
        "valuation_excess": 2,
        "institutional_exit": 1,
        "red_flags": 0
      },
      "reasoning": "PE at 65x, >1.5x sector median. Margin pressure from crude >$100. FII reducing.",
      "frameworks_applied": ["F7", "F8"],
      "acted_upon": false
    }
  ]
}
```

### `signals/macro_signals.json`
```json
{
  "snapshots": [
    {
      "date": "2026-03-27",
      "regime": "Selective Growth",
      "signals": {
        "rbi_stance": "Neutral",
        "inr_usd": 85.2,
        "india_vix": 16.5,
        "fii_30d_net_cr": -12500,
        "dii_30d_net_cr": 18000,
        "nifty_ad_ratio": 1.2,
        "credit_growth_pct": 11.5,
        "gst_collections_cr": 185000,
        "yield_curve_spread": 0.45,
        "brent_crude_usd": 82
      },
      "notes": "Mixed signals. FII selling offset by strong DII. VIX normal range."
    }
  ]
}
```

### `signals/geopolitical_signals.json`
```json
{
  "tensions": [
    {
      "zone": "Middle East",
      "escalation_level": 4,
      "last_updated": "2026-03-19",
      "description": "Iran struck ME energy infrastructure. Brent >$110.",
      "beneficiary_tickers": ["COALINDIA", "ONGC"],
      "atrisk_tickers": ["ASIANPAINT", "INDIGO"],
      "net_portfolio_impact_pct": 2.5,
      "recommended_action": "Add energy exposure, trim crude-sensitive holdings"
    }
  ]
}
```

### `analytics/performance_history.json`
```json
{
  "snapshots": [
    {
      "date": "2026-03-24",
      "period": "weekly",
      "portfolio_nav": 1650000,
      "portfolio_return_pct": 1.2,
      "nifty50_return_pct": 0.8,
      "alpha_bps": 40,
      "top_contributor": {"ticker": "BHEL", "contribution_bps": 25},
      "top_detractor": {"ticker": "ASIANPAINT", "contribution_bps": -12},
      "cash_pct": 9.1
    }
  ]
}
```

### `analytics/scenario_models.json`
```json
{
  "last_updated": "2026-03-27",
  "scenarios": [
    {
      "id": "nato_rearms",
      "name": "NATO Rearms",
      "premise": "European defence budgets 2% → 3% GDP",
      "probability_pct": 30,
      "portfolio_impact_pct": {"best": 15, "base": 8, "worst": 3},
      "winners": [{"ticker": "HAL", "impact_pct": 20}, {"ticker": "BEL", "impact_pct": 15}],
      "losers": [],
      "recommended_tilts": "Increase defence weight to 30%"
    }
  ]
}
```

### `analytics/bubble_risk_history.json`
```json
{
  "scores": [
    {
      "date": "2026-03-27",
      "total_score": 5,
      "quantitative_score": 4,
      "qualitative_score": 1,
      "breakdown": {
        "vix_complacency": 1,
        "nifty_pe_deviation": 1,
        "ipo_frenzy": 0,
        "smallcap_premium": 1,
        "retail_surge": 1,
        "margin_debt": 0,
        "narrative_euphoria": 0,
        "retail_behavior": 1,
        "regulatory_warnings": 0
      },
      "action_level": "Caution"
    }
  ]
}
```

### `assumptions/current_assumptions.json`
```json
{
  "version": "v4",
  "last_updated": "2026-03-19",
  "macro": {
    "crude_oil_band": "$95-115 Brent for next 6M",
    "rbi_rate_direction": "Hold, possible cut H2 FY27",
    "inr_usd_range": "84-87",
    "us_fed_stance": "Hawkish hold",
    "india_gdp_growth": "6.5-7.0%"
  },
  "sector": {
    "defence_budget_cagr": "12%+ for next 3 years",
    "it_services_growth": "8-10% in USD terms",
    "banking_credit_growth": "11-13%",
    "pharma_cdmo_tailwind": "Patent cliff + China+1"
  },
  "stock_specific": {
    "BHEL": "Nuclear energy vertical adds 8% to order book by FY28",
    "COALINDIA": "Govt won't reduce coal dependence under energy crisis"
  }
}
```

### `assumptions/assumption_changelog.json`
```json
{
  "changelog": [
    {
      "id": "ASM-2026-0015",
      "timestamp": "ISO-8601",
      "assumption_changed": "Crude oil price band",
      "previous_value": "$70-85 Brent base case",
      "new_value": "$95-115 Brent base case for next 6 months",
      "reason": "Iran struck Middle East energy infrastructure",
      "portfolio_impact": "Positive for COALINDIA, ONGC. Negative for ASIANPAINT.",
      "actions_triggered": ["DEC-2026-0042", "DEC-2026-0043"],
      "linked_decisions": ["BUY COALINDIA", "TRIM ASIANPAINT"]
    }
  ]
}
```

### `config/watchlist.json`
```json
{
  "watchlist": [
    {
      "ticker": "KAYNES",
      "sector": "EMS",
      "tier": "Tier 1",
      "added_date": "2026-03-01",
      "reason": "Strong EMS play, waiting for valuation correction",
      "buy_trigger_price": 4500,
      "current_price": 5200,
      "distance_from_trigger_pct": -13.5,
      "conviction_if_triggered": 7
    }
  ]
}
```

### `config/filters.json`
```json
{
  "pareto_screen": {
    "min_market_cap_cr": 10000,
    "min_revenue_cagr_3y": 12,
    "min_eps_cagr_3y": 15,
    "min_roe": 15,
    "min_roce": 18,
    "max_debt_equity": 0.5,
    "min_interest_coverage": 4,
    "min_fcf_positive_years": 4,
    "min_fcf_yield": 2,
    "min_promoter_holding": 40,
    "max_promoter_pledge": 5,
    "institutional_trend": "increasing_2q"
  },
  "portfolio_rules": {
    "max_positions": 15,
    "min_positions": 10,
    "max_single_stock_pct": 12,
    "max_single_sector_pct": 30,
    "min_cash_reserve_pct": 5,
    "max_cash_reserve_pct": 10
  }
}
```

---

## Journal Discipline Rules

1. **Read before write.** Every session: read `holdings.json`, `current_assumptions.json`, last 10 `decision_log.json` entries, latest `macro_signals.json` BEFORE analysis.
2. **Never overwrite — always append.** `decision_log.json` and `assumption_changelog.json` are append-only. `thesis_log.json` is versioned. Only `holdings.json` gets updated in-place.
3. **Every action gets a record.** No BUY/SELL/TRIM/ADD without writing to `decision_log.json`.
4. **Assumption drift detection.** Before quarterly reviews, diff `current_assumptions.json` vs the version active when each position was entered.
5. **Outcome tracking.** When fully exiting a position, update original decision with `outcome`, `outcome_pnl_pct`, `outcome_date`, `review_notes`.
6. **Weekly performance snapshot.** Append to `performance_history.json` every Monday.

## Git Commit Conventions

```
[DECISION] BUY BHEL 200 @ 245.50 — Defence capex thesis
[REBALANCE] Q1 FY27 quarterly review — trimmed TITAN, added ICICIBANK
[SIGNAL] New buy signal: DATAPATTNS (conviction 8/10)
[ASSUMPTION] Updated crude oil band: $95-115 (was $70-85)
[DASHBOARD] Regenerated with March 2026 data
[MACRO] Regime shift: Selective Growth → Defensive Contraction
[INIT] Repository initialized with Kite holdings
[WEEKLY] Performance snapshot W13 2026
```
