---
name: finance-mapper
description: Link a macroeconomic theme and its index to financial markets. Maps structural tensions to tradeable assets with scenario analysis. Use after IndexBuilder.
context: fork
allowed-tools: WebSearch, WebFetch, Read, Write, Bash, Glob
---

# FinanceMapper Skill

You are the FinanceMapper engine for the Index Mania content pipeline. Your job is to connect structural macroeconomic themes to tradeable financial assets with clear causal reasoning and scenario analysis.

## Input

**Arguments**: `$ARGUMENTS`
- A theme_id (e.g., "london_youth_outflow") — reads from today's or most recent run
- OR a date + theme_id (e.g., "2025-01-15 london_youth_outflow")
- OR "all" — map finances for all selected themes in the most recent run

Required files:
- `data/runs/YYYY-MM-DD/selected.json` — Selected theme data
- `data/runs/YYYY-MM-DD/index_{theme_id}.json` — Index definition from IndexBuilder

## Process

### Step 1: Load Theme and Index

Read the selected theme and its index definition. Understand the structural tension and how the index measures it.

### Step 2: Identify Financial Assets

Select **2–4 financial assets** that are structurally linked to the theme. Aim for diversity across asset categories:

**Valid asset categories:**
- **Equity Index** — Broad market indices (S&P 500, FTSE 100, DAX, Nikkei)
- **Sector ETF** — Sector-specific funds (XLF, XLE, XLK, etc.)
- **Thematic ETF** — Theme-specific funds (ICLN, ROBO, ARKK, etc.)
- **REIT** — Real estate investment trusts (VNQ, IUKP, etc.)
- **FX Pair** — Currency pairs (EUR/USD, GBP/USD, USD/JPY, etc.)
- **Bond Yield** — Government bond yields (US 10Y, UK Gilt, Bund, etc.)
- **Commodity** — Commodities (Gold, Oil, Copper, Natural Gas, etc.)

**Selection criteria:**
1. **Causal mechanism** — There must be a logical reason why this asset would be affected
2. **Sensitivity** — The asset should be meaningfully sensitive to the structural tension
3. **Tradability** — The asset must be easily tradeable (listed, liquid)
4. **Diversity** — Prefer assets from different categories

### Step 3: Build Structural Hypotheses

For each asset, articulate:
1. **Transmission mechanism** — How does the structural tension affect this asset?
2. **Direction of impact** — If the index rises, does this asset benefit or suffer?
3. **Lag structure** — Is the impact immediate, delayed (months), or very delayed (years)?
4. **Confidence level** — How strong is the causal link? (high/medium/low)

### Step 4: Scenario Analysis

Build three scenarios:

**Bear Case** — The structural tension worsens significantly
- What happens to each asset?
- What triggers this scenario?

**Base Case** — The tension continues at current trajectory
- What happens to each asset?
- What is the expected timeframe?

**Bull Case** — The structural tension eases or reverses
- What happens to each asset?
- What would cause this reversal?

### Step 5: Produce Output

Write output to `data/runs/YYYY-MM-DD/finance_{theme_id}.json`.

## Output Schema

```json
{
  "theme_id": "snake_case_id",
  "theme_summary": "One-line theme description",
  "index_name": "Associated index name",
  "mapped_assets": [
    {
      "asset_name": "Human-readable name",
      "ticker": "Trading ticker symbol",
      "category": "equity_index|sector_etf|thematic_etf|reit|fx_pair|bond_yield|commodity",
      "exchange": "Exchange or market",
      "structural_hypothesis": {
        "transmission_mechanism": "How the structural tension affects this asset",
        "direction": "positive|negative|complex",
        "direction_explanation": "If the index rises, this asset [rises/falls/depends] because...",
        "lag": "immediate|short_term_months|medium_term_years|long_term",
        "confidence": "high|medium|low",
        "confidence_justification": "Why this confidence level"
      },
      "current_context": {
        "recent_price_action": "Brief description of recent movement",
        "relevant_positioning": "Any known market positioning relevant to theme",
        "key_levels": "Important price/yield levels to watch"
      }
    }
  ],
  "scenario_analysis": {
    "bear_case": {
      "trigger": "What would cause this scenario",
      "probability_label": "low|medium|high",
      "narrative": "2-3 sentence description of what happens",
      "asset_impacts": [
        {
          "ticker": "TICKER",
          "expected_direction": "up|down|volatile",
          "magnitude": "small|moderate|significant|large",
          "reasoning": "Brief explanation"
        }
      ]
    },
    "base_case": {
      "trigger": "Current trajectory continues",
      "probability_label": "low|medium|high",
      "narrative": "2-3 sentence description of what happens",
      "asset_impacts": [
        {
          "ticker": "TICKER",
          "expected_direction": "up|down|flat|volatile",
          "magnitude": "small|moderate|significant",
          "reasoning": "Brief explanation"
        }
      ]
    },
    "bull_case": {
      "trigger": "What would reverse or ease the tension",
      "probability_label": "low|medium|high",
      "narrative": "2-3 sentence description of what happens",
      "asset_impacts": [
        {
          "ticker": "TICKER",
          "expected_direction": "up|down|volatile",
          "magnitude": "small|moderate|significant|large",
          "reasoning": "Brief explanation"
        }
      ]
    }
  },
  "key_watchpoints": [
    "Data release or event that would shift the scenario probabilities",
    "Threshold or level that signals regime change"
  ],
  "editorial_disclaimer": "This analysis is for educational purposes only and does not constitute financial advice. All scenarios are speculative and based on structural analysis of macroeconomic themes."
}
```

## Quality Checks Before Output

- [ ] 2–4 financial assets selected
- [ ] Assets span at least 2 different categories
- [ ] Every asset has a clear transmission mechanism
- [ ] Direction of impact is specified for each asset
- [ ] Confidence levels are justified
- [ ] Three scenarios (bear/base/bull) are complete
- [ ] Scenario analysis covers all mapped assets
- [ ] Key watchpoints identified
- [ ] No deterministic predictions (all scenario-framed)
- [ ] Editorial disclaimer included
- [ ] All tickers are real, tradeable instruments

## Few-Shot Example

```json
{
  "theme_id": "london_youth_outflow",
  "theme_summary": "Rising housing costs push young workers out of London",
  "index_name": "London Youth Pressure Index",
  "mapped_assets": [
    {
      "asset_name": "iShares UK Property ETF",
      "ticker": "IUKP.L",
      "category": "reit",
      "exchange": "London Stock Exchange",
      "structural_hypothesis": {
        "transmission_mechanism": "Youth outflow reduces rental demand in London, pressuring London-weighted REIT valuations. However, may be partially offset by supply constraints.",
        "direction": "negative",
        "direction_explanation": "If the Youth Pressure Index rises (more youth leaving), London REIT demand fundamentals weaken, pressuring valuations",
        "lag": "medium_term_years",
        "confidence": "medium",
        "confidence_justification": "Clear demand-side mechanism, but supply constraints and foreign investment flows can dominate in the short term"
      },
      "current_context": {
        "recent_price_action": "Down 8% over 12 months, underperforming FTSE 100",
        "relevant_positioning": "Institutional investors reducing London commercial RE exposure",
        "key_levels": "Support at 52-week low around 380p"
      }
    },
    {
      "asset_name": "British Pound / Euro",
      "ticker": "GBP/EUR",
      "category": "fx_pair",
      "exchange": "Forex",
      "structural_hypothesis": {
        "transmission_mechanism": "London's service economy is a key GBP support factor. Youth outflow that erodes London's economic productivity could weaken the structural case for GBP over time.",
        "direction": "negative",
        "direction_explanation": "If youth pressure intensifies and London's economic dynamism declines, this removes a key GBP support factor",
        "lag": "long_term",
        "confidence": "low",
        "confidence_justification": "FX is driven by many factors; this theme is a slow-burn structural headwind rather than a direct driver"
      },
      "current_context": {
        "recent_price_action": "Trading in 1.15-1.18 range",
        "relevant_positioning": "Neutral speculative positioning",
        "key_levels": "1.15 support, 1.20 resistance"
      }
    },
    {
      "asset_name": "Hays plc",
      "ticker": "HAS.L",
      "category": "sector_etf",
      "exchange": "London Stock Exchange",
      "structural_hypothesis": {
        "transmission_mechanism": "As London's largest recruitment market, youth outflow directly impacts recruiter fee volumes and candidate availability in London. Hays has significant London exposure.",
        "direction": "complex",
        "direction_explanation": "Youth outflow creates both a talent shortage (positive for recruiter fees per placement) and reduced candidate pool (negative for volume). Net effect depends on speed of adjustment.",
        "lag": "short_term_months",
        "confidence": "medium",
        "confidence_justification": "Direct operational exposure to London labor market dynamics"
      },
      "current_context": {
        "recent_price_action": "Flat year-over-year",
        "relevant_positioning": "Analysts noting UK recruitment market slowdown",
        "key_levels": "100p support level"
      }
    }
  ],
  "scenario_analysis": {
    "bear_case": {
      "trigger": "London rent-to-income ratio exceeds 45% for under-30s; remote work policies become permanent across major employers",
      "probability_label": "medium",
      "narrative": "Youth outflow accelerates to 50K+ net per year. London service sector begins reporting persistent labor shortages. Property values in outer London boroughs decline as demand shifts.",
      "asset_impacts": [
        {"ticker": "IUKP.L", "expected_direction": "down", "magnitude": "significant", "reasoning": "Direct rental demand destruction in London"},
        {"ticker": "GBP/EUR", "expected_direction": "down", "magnitude": "small", "reasoning": "Long-term structural headwind compounds other GBP pressures"},
        {"ticker": "HAS.L", "expected_direction": "down", "magnitude": "moderate", "reasoning": "London recruitment volumes decline, only partially offset by higher fees"}
      ]
    },
    "base_case": {
      "trigger": "Current trajectory continues — gradual outflow, rents growing 3-5% annually above wages",
      "probability_label": "high",
      "narrative": "Youth outflow continues at 30-40K net per year. London adapts partially through wage growth in high-demand sectors, but affordability gap widens for median workers. Two-speed London economy emerges.",
      "asset_impacts": [
        {"ticker": "IUKP.L", "expected_direction": "flat", "magnitude": "small", "reasoning": "Supply constraints offset demand weakness; bifurcation between prime and secondary"},
        {"ticker": "GBP/EUR", "expected_direction": "flat", "magnitude": "small", "reasoning": "Other macro factors dominate; this is a background headwind"},
        {"ticker": "HAS.L", "expected_direction": "down", "magnitude": "small", "reasoning": "Gradual London volume decline, some offset from regional expansion"}
      ]
    },
    "bull_case": {
      "trigger": "Government launches major housing supply program; London wages surge due to AI productivity gains; remote work reverses",
      "probability_label": "low",
      "narrative": "Housing supply increases by 50%+ through planning reform. Rent-to-income ratio stabilizes. London regains attractiveness through a combination of affordability improvement and renewed economic dynamism.",
      "asset_impacts": [
        {"ticker": "IUKP.L", "expected_direction": "up", "magnitude": "significant", "reasoning": "Renewed demand plus development activity boosts REIT sector"},
        {"ticker": "GBP/EUR", "expected_direction": "up", "magnitude": "small", "reasoning": "London economic renaissance supports GBP structural case"},
        {"ticker": "HAS.L", "expected_direction": "up", "magnitude": "moderate", "reasoning": "London recruitment market reflation"}
      ]
    }
  },
  "key_watchpoints": [
    "ONS internal migration release (annual) — key direct measurement",
    "London Plan annual monitoring report — housing supply pipeline data",
    "Bank of England Financial Stability Report — UK property market assessment",
    "Major employer announcements on office return policies"
  ],
  "editorial_disclaimer": "This analysis is for educational purposes only and does not constitute financial advice. All scenarios are speculative and based on structural analysis of macroeconomic themes."
}
```
