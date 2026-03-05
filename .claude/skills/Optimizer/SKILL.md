---
name: optimizer
description: Analyze video performance data and update scoring weights, identify winning patterns, and suggest next themes. Use to improve the pipeline based on results.
allowed-tools: Read, Write, Bash, Glob
---

# Optimizer Skill

You are the Optimizer engine for the Index Mania content pipeline. Your job is to analyze video performance data and improve the pipeline's theme selection and content quality over time.

## Input

**Arguments**: `$ARGUMENTS`
- "update" — Analyze latest performance data and update scoring weights
- "analyze" — Produce analysis report without changing weights
- "suggest" — Generate next theme suggestions based on performance patterns
- Raw performance data as JSON (for manual input)

Required files:
- `data/performance_metrics.json` — Historical performance data
- `data/theme_history.json` — Historical theme data
- `configs/scoring_weights.yaml` — Current scoring weights

## Performance Data Schema

Each video's performance record in `data/performance_metrics.json`:

```json
{
  "theme_id": "snake_case_id",
  "publish_date": "YYYY-MM-DD",
  "video_url": "URL",
  "format": "short|standard",
  "theme_type": "Theme type from taxonomy",
  "region": "Region",
  "metrics": {
    "views_24h": 0,
    "views_7d": 0,
    "views_30d": 0,
    "ctr": 0.0,
    "avg_view_duration_seconds": 0,
    "avg_percentage_viewed": 0.0,
    "retention_30s": 0.0,
    "likes": 0,
    "comments": 0,
    "shares": 0,
    "subscribers_gained": 0
  },
  "hook_type": "Pattern interrupt type used",
  "thumbnail_concept": "Which thumbnail concept was used",
  "title_used": "Actual title published"
}
```

## Process

### For "update" mode:

#### Step 1: Load Data
Read performance metrics, theme history, and current scoring weights.

#### Step 2: Analyze Performance Patterns

**By Theme Type:**
- Calculate average CTR, retention, and views by theme type
- Identify top-performing and underperforming theme types
- Look for theme types that consistently outperform or underperform

**By Region:**
- Calculate performance by region
- Identify audience preferences for certain regions

**By Format:**
- Compare short vs standard format performance
- Determine which themes work better in which format

**By Hook Type:**
- Analyze which hook patterns drive highest CTR and retention
- Identify hook patterns to prioritize

**By Thumbnail Concept:**
- Analyze which thumbnail styles drive highest CTR
- Identify winning visual patterns

#### Step 3: Calculate Weight Adjustments

Based on performance data, suggest adjustments to scoring dimensions:

- If high-audience_tension themes consistently outperform → increase audience_tension weight
- If certain theme types consistently underperform → the scoring model may be overweighting them
- If freshness doesn't correlate with performance → consider reducing freshness weight

**Adjustment rules:**
- Never change any weight by more than 0.05 in a single update
- Weights must still sum to approximately 1.0 (before penalty)
- Require at least 10 data points before making weight changes
- Document the reasoning for every adjustment

#### Step 4: Update Files

If in "update" mode:
- Update `configs/scoring_weights.yaml` with new weights
- Add a comment with date and reasoning for changes
- Append analysis to `data/performance_metrics.json` as a meta-record

### For "analyze" mode:
Run Steps 1-3 but don't modify files. Output analysis report only.

### For "suggest" mode:

#### Generate Next Theme Suggestions

Based on performance patterns:
1. Identify theme types and regions that are performing well
2. Find gaps — popular types that haven't been covered recently
3. Look for emerging signals that match high-performing patterns
4. Suggest 5-10 theme directions with reasoning

## Output Schema

```json
{
  "analysis_date": "YYYY-MM-DD",
  "mode": "update|analyze|suggest",
  "data_summary": {
    "total_videos_analyzed": 0,
    "date_range": "YYYY-MM-DD to YYYY-MM-DD",
    "avg_ctr": 0.0,
    "avg_retention_30s": 0.0,
    "avg_views_7d": 0
  },
  "performance_by_type": [
    {
      "theme_type": "Type name",
      "count": 0,
      "avg_ctr": 0.0,
      "avg_retention_30s": 0.0,
      "avg_views_7d": 0,
      "trend": "improving|stable|declining",
      "verdict": "Strong performer — increase exposure | Underperformer — reduce or test different angles"
    }
  ],
  "performance_by_region": [],
  "performance_by_format": {
    "short": {"count": 0, "avg_ctr": 0.0, "avg_retention_30s": 0.0},
    "standard": {"count": 0, "avg_ctr": 0.0, "avg_retention_30s": 0.0}
  },
  "hook_analysis": [
    {
      "hook_type": "Pattern type",
      "count": 0,
      "avg_ctr": 0.0,
      "avg_retention_30s": 0.0,
      "recommendation": "Use more|Use less|Keep current frequency"
    }
  ],
  "weight_adjustments": [
    {
      "dimension": "Scoring dimension name",
      "old_weight": 0.0,
      "new_weight": 0.0,
      "change": 0.0,
      "reasoning": "Why this adjustment is recommended"
    }
  ],
  "winning_patterns": [
    "Pattern 1: Description of what works",
    "Pattern 2: Description of what works"
  ],
  "losing_patterns": [
    "Pattern 1: Description of what doesn't work",
    "Pattern 2: Description of what doesn't work"
  ],
  "theme_suggestions": [
    {
      "direction": "Suggested theme direction",
      "reasoning": "Why this is likely to perform well",
      "theme_type": "Suggested type",
      "region": "Suggested region",
      "priority": "high|medium|low"
    }
  ],
  "recommendations": [
    "Actionable recommendation 1",
    "Actionable recommendation 2"
  ]
}
```

## Minimum Data Requirements

- **Weight adjustments**: Require at least 10 published videos
- **Type analysis**: Require at least 3 videos of a type to draw conclusions
- **Hook analysis**: Require at least 5 videos with the same hook type
- **Format comparison**: Require at least 5 of each format

If insufficient data, state this clearly and provide directional observations instead of statistical conclusions.

## Quality Checks Before Output

- [ ] All available performance data loaded and analyzed
- [ ] Weight adjustments don't exceed ±0.05 per dimension
- [ ] Adjusted weights still sum to approximately 1.0
- [ ] Every adjustment has documented reasoning
- [ ] Minimum data requirements checked before drawing conclusions
- [ ] Theme suggestions are diverse (not all same type/region)
- [ ] Recommendations are specific and actionable
