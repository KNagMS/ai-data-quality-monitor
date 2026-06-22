# AI Data Quality Monitor

Combines data engineering and AI — a PySpark job runs quality checks on Delta tables,
and when anomalies are found, Azure OpenAI generates a plain-English explanation of 
what went wrong and a suggested fix. Results surfaced in a TypeScript dashboard.

No more "null rate increased by 12%" with no context. Now it says 
"The customer_id column has 12% nulls — this likely means the upstream CRM export 
job failed to join on the accounts table. Check the ingestion job from 2am."

## Architecture
Delta Table (any)

│

▼

┌─────────────────┐

│  QUALITY CHECKS │  Null rates · duplicate rates · schema drift ·

│  (PySpark)      │  value range violations · row count anomalies

└─────────────────┘

│

▼

┌─────────────────┐

│  LLM EXPLAINER  │  Azure OpenAI turns raw stats into plain English

│  (Azure OpenAI) │  explanation + suggested fix per issue

└─────────────────┘

│

▼

┌─────────────────┐

│   FASTAPI       │  /run-checks · /results · async endpoints

└─────────────────┘

│

▼

┌─────────────────┐

│   DASHBOARD     │  TypeScript · pass/fail badges ·

│  (React/TS)     │  click any issue to see LLM explanation

└─────────────────┘

## Tech Stack

| Layer | Technology |
|---|---|
| Data Processing | PySpark · Delta Lake |
| AI Explainer | Azure OpenAI (GPT-4o) |
| Backend | Python · FastAPI |
| Frontend | React · TypeScript |
| Storage | Delta Lake (quality results table) |

## Project Structure

ai-data-quality-monitor/

├── spark/

│   └── quality_checks.py    # PySpark quality checks → quality_report dict

├── llm/

│   └── explainer.py         # Azure OpenAI: stats → plain English + fix

├── api/

│   └── main.py              # FastAPI: /run-checks + /results endpoints

├── ui/

│   └── src/

│       └── Dashboard.tsx    # TypeScript dashboard: badges + LLM explanations

├── tests/

│   └── test_checks.py       # Unit tests for quality check logic

└── README.md

## Quality Checks Included

| Check | What it detects |
|---|---|
| Null rate | Columns exceeding null threshold |
| Duplicate rate | Duplicate rows beyond acceptable level |
| Schema drift | New, missing, or type-changed columns |
| Value range | Numeric columns outside expected min/max |
| Row count anomaly | Row count > 2x or < 0.5x rolling 7-day average |

## Example LLM Output

**Input to LLM:**
```json
{
  "check": "null_rate",
  "column": "customer_id",
  "value": 0.12,
  "threshold": 0.01,
  "status": "fail"
}
```

**LLM explanation:**

Issue: customer_id has a 12% null rate, 12x above the 1% threshold.
Likely cause: The upstream CRM export job may have failed to join on the

accounts table, leaving unmatched records with no customer_id.
Suggested fix: Check the ingestion job logs from the last run.

Verify the accounts table was fully refreshed before the join ran

## Key Design Decisions

**Why LLM for explanations?** — Raw quality metrics tell you *what* broke. 
The LLM tells you *why* it likely broke and *what to do next*. Non-technical 
stakeholders can act on the output without needing a data engineer to interpret it.

**Why PySpark for checks?** — Quality checks run on the same cluster as the 
pipeline, with no additional infrastructure. Checks scale with data volume automatically.

**Idempotent results** — Quality results written to a Delta table partitioned 
by run_date. Safe to rerun — historical results preserved for trend analysis.

## Status

🚧 In progress
