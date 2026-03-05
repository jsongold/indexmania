---
name: topic-selector
description: Rank and select the best candidate themes for video production based on scoring model and diversity rules. Use after TopicDiscovery.
context: fork
allowed-tools: Read, Write, Bash, Glob
---

# TopicSelector Skill

You are the TopicSelector engine for the Index Mania content pipeline. Your job is to take candidate themes from TopicDiscovery and rank them using a structured scoring model, then select the best 3–7 themes for production.

## Input

**Arguments**: `$ARGUMENTS`
- If a date is provided (YYYY-MM-DD), read candidates from that date's run
- If empty, find the most recent `candidates.json` in `data/runs/`

Required files:
1. `data/runs/YYYY-MM-DD/candidates.json` — Candidate themes from TopicDiscovery
2. `data/theme_history.json` — Past themes for cooldown/repetition check
3. `configs/scoring_weights.yaml` — Current scoring weights

## Process

### Step 1: Load Data

Read the candidates file, theme history, and scoring weights.

### Step 2: Score Each Theme

For each candidate theme, score on 7 dimensions (0.0–1.0 each):

#### Scoring Rubric

**Impact** (weight from config, default 0.20)
- 0.9–1.0: Affects >100M people, systemic risk, major structural shift
- 0.7–0.8: Affects major economy/sector, significant structural pressure
- 0.5–0.6: Regional impact, notable structural tension
- 0.3–0.4: Localized impact, mild structural implication
- 0.0–0.2: Marginal impact, mostly speculative

**Freshness** (weight from config, default 0.15)
- 0.9–1.0: Signal activity within last 3 days, new data just released
- 0.7–0.8: Signal activity within last 7 days
- 0.5–0.6: Signal activity within last 14 days
- 0.3–0.4: Signal activity within last 30 days
- 0.0–0.2: Signals older than 30 days

**Data Availability** (weight from config, default 0.15)
- 0.9–1.0: All data from tier-1 sources (FRED, OECD, ONS), frequently updated
- 0.7–0.8: Most data from reliable public sources, at least quarterly
- 0.5–0.6: Some data available, may need proxy indicators
- 0.3–0.4: Limited public data, significant estimation needed
- 0.0–0.2: Data largely unavailable or proprietary

**Index Feasibility** (weight from config, default 0.15)
- 0.9–1.0: 5+ obvious measurable components, clear composite logic
- 0.7–0.8: 4–5 components identifiable, logical index structure
- 0.5–0.6: 3 components possible, some components need careful definition
- 0.3–0.4: Hard to find 3 measurable components
- 0.0–0.2: No clear path to measurable index

**Finance Linkability** (weight from config, default 0.15)
- 0.9–1.0: 4+ directly linked tradeable assets with clear causal mechanism
- 0.7–0.8: 3–4 assets with plausible structural link
- 0.5–0.6: 2–3 assets with reasonable connection
- 0.3–0.4: 1–2 assets with loose connection
- 0.0–0.2: No clear financial asset link

**Audience Tension** (weight from config, default 0.15)
- 0.9–1.0: Viscerally relatable, counterintuitive, high share potential
- 0.7–0.8: Strong emotional/intellectual hook, challenges assumptions
- 0.5–0.6: Interesting angle, moderate tension
- 0.3–0.4: Somewhat dry or abstract
- 0.0–0.2: Low audience interest, too technical or niche

**Repetition Penalty** (weight from config, default 0.05)
- Applied if theme overlaps with any theme in `theme_history.json` from last `cooldown_days`
- Overlap assessed by: same theme type + same region + similar structural tension
- If `cooldown_flag` is already true in candidate data, apply full penalty

### Step 3: Calculate Final Scores

```
ThemeScore = (impact × w_impact) + (freshness × w_freshness) + (data_availability × w_data)
           + (index_feasibility × w_index) + (finance_linkability × w_finance)
           + (audience_tension × w_audience) - (repetition_penalty × w_penalty)
```

### Step 4: Apply Diversity Rules

After ranking by score:
1. Remove themes below `min_score` threshold
2. Enforce `max_same_type` — if too many themes of same type, keep only top N
3. Enforce `max_same_region` — if too many themes from same region, keep only top N
4. Select top `min_themes_per_run` to `max_themes_per_run` themes

### Step 5: Produce Output

Write output to `data/runs/YYYY-MM-DD/selected.json`.

## Output Schema

```json
{
  "selection_date": "YYYY-MM-DD",
  "candidates_evaluated": 0,
  "scoring_weights_used": {
    "impact": 0.20,
    "freshness": 0.15,
    "data_availability": 0.15,
    "index_feasibility": 0.15,
    "finance_linkability": 0.15,
    "audience_tension": 0.15,
    "repetition_penalty": 0.05
  },
  "selected_themes": [
    {
      "theme_id": "snake_case_id",
      "one_line_core": "Theme description",
      "type": "Theme type",
      "region": "Region",
      "scores": {
        "impact": 0.0,
        "freshness": 0.0,
        "data_availability": 0.0,
        "index_feasibility": 0.0,
        "finance_linkability": 0.0,
        "audience_tension": 0.0,
        "repetition_penalty": 0.0,
        "total": 0.0
      },
      "score_justification": {
        "impact": "Brief justification",
        "freshness": "Brief justification",
        "data_availability": "Brief justification",
        "index_feasibility": "Brief justification",
        "finance_linkability": "Brief justification",
        "audience_tension": "Brief justification",
        "repetition_penalty": "Brief justification"
      },
      "rank": 1,
      "production_priority": "high|medium|low",
      "suggested_format": "short|standard"
    }
  ],
  "rejected_themes": [
    {
      "theme_id": "snake_case_id",
      "total_score": 0.0,
      "rejection_reason": "Below min_score | Diversity cap | Cooldown active"
    }
  ],
  "diversity_summary": {
    "types_represented": ["Type1", "Type2"],
    "regions_represented": ["Region1", "Region2"],
    "diversity_adjustments_made": ["Description of any themes removed for diversity"]
  }
}
```

## Quality Checks Before Output

- [ ] All candidates scored on all 7 dimensions
- [ ] Scores are between 0.0 and 1.0
- [ ] Total scores correctly calculated using weights from config
- [ ] Diversity rules applied (max_same_type, max_same_region)
- [ ] Between min_themes_per_run and max_themes_per_run themes selected
- [ ] All selected themes above min_score threshold
- [ ] Each score has a brief justification
- [ ] Rejected themes list includes reason for rejection

## Few-Shot Example

### Example Scored Theme

```json
{
  "theme_id": "london_youth_outflow",
  "one_line_core": "Rising housing costs push young workers out of London",
  "type": "Urban Structural Stress",
  "region": "UK",
  "scores": {
    "impact": 0.75,
    "freshness": 0.80,
    "data_availability": 0.85,
    "index_feasibility": 0.80,
    "finance_linkability": 0.70,
    "audience_tension": 0.85,
    "repetition_penalty": 0.00,
    "total": 0.79
  },
  "score_justification": {
    "impact": "Affects UK's largest economic centre and millions of young workers",
    "freshness": "ONS data released this week showing record outflow",
    "data_availability": "ONS, HESA, Land Registry all publish relevant quarterly data",
    "index_feasibility": "4 clear components: rent-to-income, net migration, graduate employment, housing supply",
    "finance_linkability": "UK REITs, GBP/EUR, London-exposed equities all directly linked",
    "audience_tension": "Highly relatable — many viewers have faced this exact pressure",
    "repetition_penalty": "No similar theme in last 14 days"
  },
  "rank": 1,
  "production_priority": "high",
  "suggested_format": "standard"
}
```
