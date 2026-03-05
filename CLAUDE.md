# Index Mania — Automated Content Pipeline

## Project Overview

Index Mania is a semi-automated system that discovers macroeconomic themes, converts them into measurable indices, links them to financial markets, and produces structured scripts for video generation. Target: 3–7 videos per week.

## Pipeline Architecture

```
Signal Sources → TopicDiscovery → TopicSelector → IndexBuilder → FinanceMapper → ScriptWriter → PromptPackager → Verifier
```

Run the full pipeline with `/pipeline` or invoke individual skills:
- `/topic-discovery` — Discover candidate themes from macro signals
- `/topic-selector` — Rank and select themes for production
- `/index-builder` — Design measurable index for a theme
- `/finance-mapper` — Link theme/index to financial assets
- `/script-writer` — Generate structured video script
- `/prompt-packager` — Package prompts for video generation tools
- `/verifier` — Quality check pipeline output
- `/optimizer` — Update scoring weights from performance data

## Data Flow Convention

Skills communicate via dated JSON files in `data/runs/YYYY-MM-DD/`:

```
data/runs/2025-01-15/
├── candidates.json        # TopicDiscovery output
├── selected.json          # TopicSelector output
├── index_{theme_id}.json  # IndexBuilder output (per theme)
├── finance_{theme_id}.json # FinanceMapper output (per theme)
├── script_{theme_id}.json # ScriptWriter output (per theme)
├── prompts_{theme_id}.json # PromptPackager output (per theme)
└── verification_{theme_id}.json # Verifier output (per theme)
```

## Persistent Data

- `data/theme_history.json` — All themes ever produced (for cooldown/dedup)
- `data/performance_metrics.json` — Video performance data (CTR, retention, watch time)
- `configs/scoring_weights.yaml` — Tunable scoring weights for topic selection

## Editorial Constraints

1. **No unsupported claims** — Every factual statement must have a verifiable source
2. **No deterministic predictions** — Use scenario analysis, never "X will happen"
3. **Source attribution** — Cite data sources (FRED, OECD, ONS, etc.)
4. **Structural focus** — Themes must reveal structural tensions, not just news events
5. **Index integrity** — Every index component must be publicly available, measurable, and recurring

## Theme Type Taxonomy

Valid theme types for classification:
- Urban Structural Stress
- Labor Market Dislocation
- Demographic Pressure
- Trade Regime Shift
- Fiscal Sustainability
- Monetary Policy Divergence
- Energy Transition Tension
- Supply Chain Restructuring
- Housing Market Stress
- Sovereign Risk Dynamics
- Technology Disruption
- Geopolitical Realignment

## Code Conventions

- All JSON output must be valid and parseable
- Date format: YYYY-MM-DD (ISO 8601)
- Theme IDs: snake_case, descriptive (e.g., `london_youth_outflow`)
- File naming: `{type}_{theme_id}.json`
