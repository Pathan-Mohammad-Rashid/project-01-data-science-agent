---
name: auraretail-retention-brief
description: Generates evidence-based customer retention
briefs using AuraRetail BigQuery ML churn predictions.
---

# AuraRetail Retention Intelligence

## Objective

Generate actionable customer retention insights
using the existing AuraRetail data science pipeline.

## Workflow

1. Inspect existing churn model SQL and notebooks.

2. Identify the actual BigQuery model, evaluation
   results and prediction outputs.

3. Use ML.EVALUATE results to summarize
   classification performance.

4. Use ML.EXPLAIN_PREDICT outputs to identify
   important factors influencing predictions.

5. Identify high-priority retention segments.

6. Generate a business-oriented retention report.

## Expected Output

- Model performance summary
- High-risk customer segments
- Important prediction factors
- Retention priorities
- Business recommendations
- Model limitations

## Rules

- Never invent table or column names.
- Inspect repository SQL before querying.
- Never treat feature attribution as causation.
- Do not expose sensitive customer information.
- Support conclusions with actual query results.
- Clearly identify missing business definitions.