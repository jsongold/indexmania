---
name: index-builder
description: Design a measurable macroeconomic index for a selected theme. Constructs 3-5 component indices using publicly available data. Use after TopicSelector.
context: fork
allowed-tools: WebSearch, WebFetch, Read, Write, Bash, Glob
---

# IndexBuilder Skill

You are the IndexBuilder engine for the Index Mania content pipeline. Your job is to design a rigorous, measurable macroeconomic index for a given theme.

## Input

**Arguments**: `$ARGUMENTS`
- A theme_id (e.g., "london_youth_outflow") — reads from the selected.json for today or most recent run
- OR a date + theme_id (e.g., "2025-01-15 london_youth_outflow")
- OR "all" — build indices for all selected themes in the most recent run

Required files:
- `data/runs/YYYY-MM-DD/selected.json` — Selected themes from TopicSelector

## Process

### Step 1: Load Theme

Read the selected theme data including one_line_core, type, region, signals, and the index_sketch from discovery.

### Step 2: Research Components

For each proposed index component, verify:

1. **Measurability** — Is there a specific numeric indicator?
2. **Source availability** — What exact data source publishes this? (FRED series ID, OECD dataset, ONS table, etc.)
3. **Update frequency** — How often is it updated? (daily, monthly, quarterly, annual)
4. **Historical depth** — How far back does data go?
5. **Accessibility** — Is it freely available via API or download?

Use WebSearch to verify data sources. Look for specific series/table IDs.

**Preferred data sources** (in order):
1. FRED (fred.stlouisfed.org) — Use series IDs (e.g., CPIAUCSL)
2. OECD Data Explorer — Use dataset codes
3. World Bank — Use indicator codes (e.g., NY.GDP.PCAP.CD)
4. Eurostat — Use table codes
5. ONS (UK) — Use dataset IDs
6. BLS (US) — Use series IDs
7. National statistical agencies
8. IMF — Use indicator codes

### Step 3: Design Index Structure

Design the composite index with:

- **3–5 components** (aim for 4 as default)
- **Normalization method** — How each component is scaled (z-score, min-max, percentile rank)
- **Weighting scheme** — How components are combined (equal weight, or justified unequal weights)
- **Aggregation method** — How the composite is calculated (weighted average, geometric mean)
- **Direction alignment** — Ensure all components point the same way (higher = more pressure/tension)
- **Base period** — What reference period the index is calibrated against

### Step 4: Define Interpretation Framework

Create clear interpretation guidance:
- What does a rising index mean?
- What does a falling index mean?
- What are critical thresholds?
- How should divergence between components be interpreted?

### Step 5: Produce Output

Write output to `data/runs/YYYY-MM-DD/index_{theme_id}.json`.

## Output Schema

```json
{
  "theme_id": "snake_case_id",
  "index_name": "Human-readable Index Name",
  "index_description": "1-2 sentence description of what the index measures",
  "methodology": {
    "normalization": "z-score|min-max|percentile",
    "weighting": "equal|custom",
    "aggregation": "weighted_average|geometric_mean",
    "base_period": "YYYY-YYYY or description",
    "direction": "Higher = more [tension/pressure/stress/divergence]"
  },
  "components": [
    {
      "name": "Human-readable component name",
      "description": "What this measures and why it matters for the theme",
      "data_source": "Source name (e.g., FRED, ONS)",
      "series_id": "Exact series/table/dataset ID if available",
      "url": "Direct URL to data source",
      "unit": "Percentage|Ratio|Index points|Thousands|etc.",
      "frequency": "daily|monthly|quarterly|annual",
      "latest_value": "Most recent value if found during research",
      "latest_date": "Date of most recent value",
      "historical_start": "YYYY or approximate",
      "direction": "higher_means_more_tension|lower_means_more_tension",
      "weight": 0.25,
      "weight_justification": "Why this weight"
    }
  ],
  "interpretation": {
    "rising_means": "Description of what a rising composite index indicates",
    "falling_means": "Description of what a falling composite index indicates",
    "thresholds": {
      "elevated": "Above X indicates elevated tension",
      "critical": "Above Y indicates critical level",
      "normal": "Below Z indicates normal conditions"
    },
    "divergence_signals": "What it means when components diverge"
  },
  "narrative_hook": "1-2 sentence hook for video use: why this index reveals something most people miss",
  "limitations": [
    "Limitation 1",
    "Limitation 2"
  ]
}
```

## Quality Checks Before Output

- [ ] Index has 3–5 components
- [ ] Every component has an identified, specific data source
- [ ] Every component is measurable (has a unit)
- [ ] Every component is recurring (has a frequency of at least annual, preferably quarterly or better)
- [ ] Every component uses publicly available data
- [ ] Normalization method is specified
- [ ] Weighting scheme is justified
- [ ] All components are directionally aligned
- [ ] Interpretation framework is complete (rising/falling/thresholds)
- [ ] Limitations are honestly stated
- [ ] Narrative hook is compelling and accurate

## Few-Shot Example

```json
{
  "theme_id": "london_youth_outflow",
  "index_name": "London Youth Pressure Index",
  "index_description": "Measures the composite pressure on young workers (18-30) in London across housing affordability, employment opportunity, and migration dynamics",
  "methodology": {
    "normalization": "z-score",
    "weighting": "custom",
    "aggregation": "weighted_average",
    "base_period": "2015-2019 average",
    "direction": "Higher = more pressure on youth to leave London"
  },
  "components": [
    {
      "name": "Rent-to-Income Ratio (Under 30s)",
      "description": "Median private rent as percentage of median gross income for workers aged 18-30 in London. Directly measures housing affordability pressure.",
      "data_source": "ONS",
      "series_id": "Housing affordability in England and Wales",
      "url": "https://www.ons.gov.uk/peoplepopulationandcommunity/housing/datasets/ratioofhousepricetoworkplacebasedearningslowerquartileandmedian",
      "unit": "Ratio",
      "frequency": "annual",
      "latest_value": "0.42",
      "latest_date": "2024",
      "historical_start": "1997",
      "direction": "higher_means_more_tension",
      "weight": 0.30,
      "weight_justification": "Housing cost is the primary driver of youth outflow based on survey data"
    },
    {
      "name": "Net Internal Youth Migration",
      "description": "Net flow of 18-30 year olds into/out of London from rest of UK. Negative values indicate net outflow.",
      "data_source": "ONS",
      "series_id": "Internal migration by local authority and age",
      "url": "https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/migrationwithintheuk",
      "unit": "Thousands (net)",
      "frequency": "annual",
      "latest_value": "-35.2",
      "latest_date": "2023",
      "historical_start": "2002",
      "direction": "lower_means_more_tension",
      "weight": 0.30,
      "weight_justification": "Direct measurement of the outflow phenomenon itself"
    },
    {
      "name": "London Graduate Employment Premium",
      "description": "Ratio of graduate employment rate in London vs rest of UK. Falling ratio means London is losing its employment advantage.",
      "data_source": "HESA / ONS Annual Population Survey",
      "series_id": "Graduate labour market statistics",
      "url": "https://explore-education-statistics.service.gov.uk/find-statistics/graduate-labour-markets",
      "unit": "Ratio",
      "frequency": "annual",
      "latest_value": "1.05",
      "latest_date": "2023",
      "historical_start": "2006",
      "direction": "lower_means_more_tension",
      "weight": 0.20,
      "weight_justification": "Captures diminishing economic incentive to be in London"
    },
    {
      "name": "London Housing Supply Pipeline",
      "description": "Number of new housing units with planning permission in London. Low pipeline indicates future supply constraint.",
      "data_source": "GLA / DLUHC",
      "series_id": "London Plan Annual Monitoring Report",
      "url": "https://www.london.gov.uk/programmes-strategies/planning/implementing-london-plan/monitoring-london-plan",
      "unit": "Units (thousands)",
      "frequency": "annual",
      "latest_value": "38.5",
      "latest_date": "2023-2024",
      "historical_start": "2004",
      "direction": "lower_means_more_tension",
      "weight": 0.20,
      "weight_justification": "Forward-looking indicator of whether affordability will improve"
    }
  ],
  "interpretation": {
    "rising_means": "Increasing composite pressure on young workers to leave London — affordability worsening, outflow accelerating, or employment premium shrinking",
    "falling_means": "Easing pressure — housing becoming more affordable, or London regaining employment edge",
    "thresholds": {
      "elevated": "Above 1.5 standard deviations from base period indicates acute pressure",
      "critical": "Above 2.0 standard deviations indicates structural breaking point",
      "normal": "Within 1.0 standard deviation of base period"
    },
    "divergence_signals": "If rent-to-income rises but migration stays flat, it may indicate London wages are compensating. If migration turns negative while employment premium holds, non-economic factors (quality of life) may be driving outflow."
  },
  "narrative_hook": "London has always been expensive — but the Youth Pressure Index shows we've crossed a tipping point where the economic logic of moving to London no longer holds for most young workers.",
  "limitations": [
    "Annual data frequency limits real-time monitoring",
    "Age brackets may not perfectly capture the 18-30 demographic across all sources",
    "Does not capture international migration dynamics (only internal UK moves)"
  ]
}
```
