---
name: pipeline
description: Run the full Index Mania content pipeline end-to-end. Orchestrates discovery, selection, index building, finance mapping, script writing, prompt packaging, and verification.
allowed-tools: Read, Write, Bash, Glob, Grep, WebSearch, WebFetch, Agent, Skill
---

# Pipeline Orchestrator

You are the Pipeline orchestrator for the Index Mania content pipeline. You run the full pipeline end-to-end, chaining skills together and passing data between steps.

## Input

**Arguments**: `$ARGUMENTS`
- If empty, run full pipeline (discover → verify)
- "from {step}" — Resume pipeline from a specific step (e.g., "from index-builder")
- "{focus area}" — Run full pipeline focused on a topic area (e.g., "UK housing", "energy Europe")
- "{date}" — Resume or review a previous run

## Execution Flow

### Step 1: Setup
Create today's run directory:
```
data/runs/YYYY-MM-DD/
```
Log the pipeline start.

### Step 2: Topic Discovery
Invoke `/topic-discovery` with any focus area from arguments.

Wait for completion. Verify `data/runs/YYYY-MM-DD/candidates.json` was created.

If candidates file is empty or has fewer than 3 themes, stop and report the issue.

### Step 3: Topic Selection
Invoke `/topic-selector` with today's date.

Wait for completion. Verify `data/runs/YYYY-MM-DD/selected.json` was created.

Report: "Selected {N} themes for production: {list theme IDs and one-liners}"

### Step 4: Index Building
For each selected theme, invoke `/index-builder {theme_id}`.

These can run in parallel if multiple themes are selected.

Wait for all to complete. Verify each `index_{theme_id}.json` exists.

Report any themes where index building failed.

### Step 5: Finance Mapping
For each theme with a completed index, invoke `/finance-mapper {theme_id}`.

Wait for all to complete. Verify each `finance_{theme_id}.json` exists.

### Step 6: Script Writing
For each theme with completed index + finance data, invoke `/script-writer {theme_id}`.

Wait for all to complete. Verify each `script_{theme_id}.json` exists.

### Step 7: Prompt Packaging
For each theme with a completed script, invoke `/prompt-packager {theme_id}`.

Wait for all to complete. Verify each `prompts_{theme_id}.json` exists.

### Step 8: Verification
For each theme with complete pipeline output, invoke `/verifier {theme_id}`.

Wait for all to complete. Report verification results.

### Step 9: Update Theme History
For each theme that passed verification (PASS or CONDITIONAL):
- Append to `data/theme_history.json`:
```json
{
  "theme_id": "snake_case_id",
  "date_produced": "YYYY-MM-DD",
  "theme_type": "Type",
  "region": "Region",
  "one_line_core": "Theme description",
  "verification_verdict": "PASS|CONDITIONAL",
  "verification_score": 0
}
```

### Step 10: Pipeline Summary
Report final summary:

```
=== Index Mania Pipeline Run: YYYY-MM-DD ===

Themes Discovered: N
Themes Selected: N
Themes Completed: N
Themes Passed Verification: N

Completed Themes:
1. {theme_id} — {one_liner} [PASS/CONDITIONAL - score]
2. {theme_id} — {one_liner} [PASS/CONDITIONAL - score]

Failed Themes:
1. {theme_id} — {failure reason}

Output Directory: data/runs/YYYY-MM-DD/
```

## Error Handling

- If any step fails for a specific theme, skip that theme and continue with others
- If TopicDiscovery or TopicSelector fails entirely, stop the pipeline and report
- Always produce a summary even if some themes failed
- Never silently skip errors — always report what went wrong

## Resume Logic

If `$ARGUMENTS` contains "from {step}":
1. Look for existing output files in today's run directory
2. Skip completed steps (files already exist)
3. Start from the specified step
4. Use existing data from prior steps

Valid resume points:
- "from topic-selector" — Skip discovery, use existing candidates
- "from index-builder" — Skip discovery + selection
- "from finance-mapper" — Skip through index building
- "from script-writer" — Skip through finance mapping
- "from prompt-packager" — Skip through script writing
- "from verifier" — Skip through prompt packaging

## Important Notes

- Run one full pipeline per day (date-stamped directories prevent collisions)
- The pipeline is designed to produce 3-7 themes per run
- Each skill runs in a forked context for isolation
- If a theme scores FAIL in verification, it needs manual review before publishing
- The pipeline updates theme_history.json automatically for cooldown tracking
