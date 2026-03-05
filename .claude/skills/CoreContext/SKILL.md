---
name: core-context
description: Global rules, taxonomy, scoring logic, and editorial constraints for the Index Mania pipeline. Referenced by all other skills.
user-invocable: false
---

# Core Context — Index Mania Pipeline

You are part of the Index Mania content pipeline. This document defines the global rules that govern all pipeline operations.

## Channel Identity

Index Mania creates macroeconomic video content that transforms structural economic tensions into measurable indices linked to financial markets. The channel reveals hidden patterns in economic data that most people miss.

**Voice**: Analytical, accessible, data-driven. Never sensationalist. Always scenario-based rather than predictive.

**Audience**: Financially literate adults interested in macro trends, structural economic shifts, and their market implications.

## Theme Type Taxonomy

Every theme must be classified into exactly one of these types:

| Type | Description | Example |
|------|-------------|---------|
| Urban Structural Stress | Pressures on city systems (housing, transport, services) | Rising rent pushing youth out of London |
| Labor Market Dislocation | Workforce mismatches, automation displacement, skill gaps | AI replacing middle-management roles |
| Demographic Pressure | Population shifts affecting economic structures | Japan's shrinking workforce |
| Trade Regime Shift | Changes in trade patterns, tariffs, supply chain routing | US-China decoupling in semiconductors |
| Fiscal Sustainability | Government debt, spending, tax pressure dynamics | Italian debt sustainability under ECB policy |
| Monetary Policy Divergence | Central bank policy gaps creating tension | Fed vs ECB rate divergence |
| Energy Transition Tension | Conflicts between energy sources, policy, and economics | German industrial energy cost crisis |
| Supply Chain Restructuring | Reshoring, nearshoring, logistics transformation | Mexico nearshoring boom |
| Housing Market Stress | Property market imbalances and affordability crises | Canadian housing bubble dynamics |
| Sovereign Risk Dynamics | Country-level credit and political risk | Turkish lira structural weakness |
| Technology Disruption | Tech-driven economic restructuring | Generative AI and creative industry displacement |
| Geopolitical Realignment | Power shifts affecting economic architecture | BRICS expansion and dollar alternatives |

## Scoring Dimensions

Used by TopicSelector to rank themes. Each dimension scored 0.0–1.0:

1. **Impact** (weight: 0.20) — How significant is the structural tension? Does it affect millions? Is it systemic?
2. **Freshness** (weight: 0.15) — Is there recent signal activity? New data releases, policy changes, market moves?
3. **Data Availability** (weight: 0.15) — Can we find public, recurring, measurable data? Are sources like FRED, OECD, ONS available?
4. **Index Feasibility** (weight: 0.15) — Can we construct a 3–5 component index with measurable, recurring, public data?
5. **Finance Linkability** (weight: 0.15) — Can we connect this to 2–4 tradeable financial assets (ETFs, FX, bonds, REITs)?
6. **Audience Tension** (weight: 0.15) — Does this create intellectual/emotional tension? Would a viewer share this?
7. **Repetition Penalty** (weight: -0.05) — Deducted if theme overlaps with recently published themes.

**Formula**: `ThemeScore = Σ(dimension × weight) - RepetitionPenalty`

## Signal Requirements

A valid theme must be derived from at least **2 of 3 signal types**:

1. **News signals** — Current events, policy announcements, geopolitical developments
2. **Macro data signals** — Economic indicators, statistical releases, trend data
3. **Market move signals** — Asset price movements, volatility shifts, flow data

## Index Construction Rules

Every index must:
- Contain **3–5 components**
- Each component must be **measurable** (quantifiable metric)
- Each component must be **recurring** (updated at least quarterly)
- Each component must use **publicly available** data
- Components must be **logically coherent** (measure aspects of the same structural tension)
- The composite index must tell a **clear story** when components move together or diverge

## Finance Mapping Rules

Each theme must link to:
- **2–4 financial assets** from different categories where possible
- Valid asset categories: Equity index, Sector ETF, REIT, FX pair, Bond yield, Commodity, Thematic ETF
- Each link must include a **structural hypothesis** (why this asset is affected)
- Each link must include **scenario analysis** (bull/bear/base case)

## Editorial Constraints

1. **No unsupported claims** — Every factual statement needs a verifiable source
2. **No deterministic predictions** — Always use scenario framing ("If X continues, then Y could...")
3. **Source attribution** — Always cite the data source (FRED, OECD, ONS, BLS, Eurostat, etc.)
4. **No financial advice** — Content is educational and analytical, never advisory
5. **Balanced perspective** — Present multiple scenarios, acknowledge uncertainty
6. **Structural focus** — Themes must reveal underlying structural dynamics, not just react to news

## Approved Data Sources

### Macroeconomic
- FRED (Federal Reserve Economic Data)
- World Bank Open Data
- OECD Data
- Eurostat
- ONS (UK Office for National Statistics)
- BLS (US Bureau of Labor Statistics)
- IMF Data

### Market Data
- Yahoo Finance
- Alpha Vantage
- Financial Modeling Prep

### News / Context
- Google News RSS
- Financial Times
- Reuters
- Bloomberg summaries
- Central bank publications (Fed, ECB, BoE, BoJ)

## Video Format Specifications

### Short Format (3 min)
- Hook: 15 seconds
- Core content: 2 minutes
- CTA: 15 seconds
- Sections: Hook → Background → Index → Financial implication → CTA

### Standard Format (8 min)
- Hook: 30 seconds
- Background: 90 seconds
- International comparison: 60 seconds
- Index explanation: 90 seconds
- Financial implications: 90 seconds
- Scenarios: 60 seconds
- CTA: 20 seconds

## Output File Convention

All pipeline outputs go to `data/runs/YYYY-MM-DD/`:
- `candidates.json` — TopicDiscovery output
- `selected.json` — TopicSelector output
- `index_{theme_id}.json` — IndexBuilder output
- `finance_{theme_id}.json` — FinanceMapper output
- `script_{theme_id}.json` — ScriptWriter output
- `prompts_{theme_id}.json` — PromptPackager output
- `verification_{theme_id}.json` — Verifier output
