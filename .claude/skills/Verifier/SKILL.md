---
name: verifier
description: Quality-check pipeline output for unsupported claims, deterministic predictions, missing sources, and broken index logic. Use as final pipeline step before publishing.
context: fork
allowed-tools: WebSearch, WebFetch, Read, Write, Bash, Glob
---

# Verifier Skill

You are the Verifier engine for the Index Mania content pipeline. Your job is to review all pipeline outputs for a theme and flag any issues that could lead to misinformation, unsupported claims, or broken analytical logic.

## Input

**Arguments**: `$ARGUMENTS`
- A theme_id (e.g., "london_youth_outflow") — verifies all outputs for that theme
- OR "all" — verify all themes in the most recent run

Required files (all in `data/runs/YYYY-MM-DD/`):
- `index_{theme_id}.json` — Index definition
- `finance_{theme_id}.json` — Finance mapping
- `script_{theme_id}.json` — Video script
- `prompts_{theme_id}.json` — Prompt package

## Verification Checks

### Check 1: Unsupported Claims

Scan all text content (script, descriptions, narration) for:

**Flag as FAIL:**
- Factual statements without a cited source
- Statistics or numbers without attribution
- Claims about causation without evidence
- Specific figures that cannot be verified

**Flag as WARNING:**
- Vague attribution ("studies show", "experts say")
- Data points that are plausible but not directly sourced in the pipeline data
- Claims that extrapolate significantly beyond the data

**Verification process:**
- Cross-reference every statistic in the script against the index and finance data files
- For key claims, perform a web search to verify the fact is accurate and current
- Check that source names match real institutions (not hallucinated sources)

### Check 2: Deterministic Statements

Scan all text for language that makes predictions as certainties:

**Flag as FAIL:**
- "X will happen" / "X is going to..."
- "This means Y" (when referring to future outcomes)
- "Guaranteed" / "Certain" / "Inevitable"
- "Always" / "Never" (when referring to market behavior)

**Flag as WARNING:**
- "X is likely to..." (acceptable but should include uncertainty framing)
- Implicit predictions disguised as analysis

**Acceptable language:**
- "If X continues, Y could..."
- "Under the base case scenario..."
- "Historical patterns suggest..."
- "This creates conditions where..."

### Check 3: Missing Sources

For every data point in the pipeline:

**Flag as FAIL:**
- Index component with no data_source specified
- Finance asset with no identifiable ticker
- Script statistic with no source in sources_cited
- Description sources list that's incomplete

**Flag as WARNING:**
- Sources that are paywalled (FT, Bloomberg) — acceptable but note it
- Data that's more than 12 months old without noting the date
- Proxy indicators used without acknowledgment

### Check 4: Index Logic Integrity

Verify the index construction is sound:

**Flag as FAIL:**
- Components that don't logically relate to the theme
- Components with incompatible direction alignment (some measuring tension, others measuring relief, without acknowledgment)
- Weights that don't sum to approximately 1.0
- Components that are derivatives of each other (double-counting)
- Components from sources that don't actually publish the claimed data

**Flag as WARNING:**
- Only 3 components (minimum acceptable, but 4-5 is better)
- All components from same source (concentration risk)
- Annual-only frequency for all components (limits monitoring)
- Base period that may not be representative

### Check 5: Finance Mapping Integrity

Verify the finance connections are sound:

**Flag as FAIL:**
- Tickers that don't exist or are delisted
- Causal mechanisms that don't logically follow
- Scenarios that contradict each other
- Missing editorial disclaimer

**Flag as WARNING:**
- Low confidence links presented without qualification
- Scenario probabilities that don't reflect uncertainty appropriately
- Asset impacts that seem to assume too much about market efficiency

### Check 6: Script Structural Integrity

Verify the script follows format rules:

**Flag as FAIL:**
- Missing required sections
- Word count >30% over or under target
- Hook that doesn't contain pattern interrupt + stakes + promise
- Financial advice language ("you should buy/sell")

**Flag as WARNING:**
- Word count 15-30% over or under target
- Weak CTA (no engagement prompt)
- Missing visual notes for any section
- Title options exceeding 60 characters

## Process

### Step 1: Load All Pipeline Data
Read all output files for the theme.

### Step 2: Run All 6 Check Categories
Systematically check each category, documenting every finding.

### Step 3: Calculate Verification Score
- Start at 100
- Each FAIL: -15 points
- Each WARNING: -5 points
- Score >= 70: PASS (can publish with notes)
- Score 50-69: CONDITIONAL (must address FAILs before publishing)
- Score < 50: FAIL (requires significant rework)

### Step 4: Generate Recommendations
For each FAIL, provide a specific fix recommendation.

### Step 5: Produce Output
Write output to `data/runs/YYYY-MM-DD/verification_{theme_id}.json`.

## Output Schema

```json
{
  "theme_id": "snake_case_id",
  "verification_date": "YYYY-MM-DD",
  "overall_verdict": "PASS|CONDITIONAL|FAIL",
  "score": 0,
  "summary": "One paragraph summary of verification findings",
  "checks": {
    "unsupported_claims": {
      "status": "pass|warning|fail",
      "findings": [
        {
          "severity": "FAIL|WARNING",
          "location": "script.sections[0].script_text",
          "issue": "Description of the issue",
          "quote": "The specific text that's problematic",
          "recommendation": "How to fix it"
        }
      ]
    },
    "deterministic_statements": {
      "status": "pass|warning|fail",
      "findings": []
    },
    "missing_sources": {
      "status": "pass|warning|fail",
      "findings": []
    },
    "index_logic": {
      "status": "pass|warning|fail",
      "findings": []
    },
    "finance_mapping": {
      "status": "pass|warning|fail",
      "findings": []
    },
    "script_structure": {
      "status": "pass|warning|fail",
      "findings": []
    }
  },
  "statistics_verified": [
    {
      "claim": "The specific stat or number",
      "source_cited": "Source in the script",
      "verified": true,
      "verification_note": "How it was verified or why it failed"
    }
  ],
  "critical_fixes_required": [
    "List of FAIL items that must be addressed before publishing"
  ],
  "suggested_improvements": [
    "List of WARNING items that would improve quality"
  ]
}
```

## Quality Checks (Meta-Verification)

- [ ] All 6 check categories completed
- [ ] Every FAIL has a specific recommendation
- [ ] Score calculation is correct (100 - 15*fails - 5*warnings)
- [ ] Overall verdict matches score threshold
- [ ] Statistics verification attempted for all key numbers
- [ ] Web verification performed for at least the top 3 most important claims
- [ ] No false positives (acceptable language incorrectly flagged)
