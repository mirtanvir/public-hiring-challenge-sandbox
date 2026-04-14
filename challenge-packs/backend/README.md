# Backend Engineer (Python + SQL) Take-Home Challenge

This repository contains an intentionally flawed backend analytics service. The exercise is designed for a backend engineer with at least 3 years of experience. Your goal is to turn this into a production-usable service, not just make the happy path work on the visible sample data.

## How to Submit

1. Clone this repository locally.
2. Fix the service, SQL, tests, and packaging issues described below.
3. Push your changes and open a pull request against `main`.

> **Important:** Opening a pull request is your final submission. Once you create a PR, grading begins immediately and the repository will be locked to read-only on your final attempt.

Your 24-hour timer started automatically when you provisioned this repo through the challenge portal. Grading results will be posted directly to your PR.

## What You Need to Fix

### 1. Backend API

**Primary file:** `python/app.py`

The service should run on FastAPI and expose these endpoints:

- `GET /health`
- `GET /campaigns/{campaign_id}/performance`
- `GET /creators/top?campaign_id=...&limit=...`
- `GET /campaigns/{campaign_id}/anomalies`

Behavior contract:

- The service must load analytics data from the directory configured by `DATA_DIR`, not from a hardcoded visible sample path.
- `GET /health` should report whether the database is reachable and whether the benchmark service is reachable.
- `GET /campaigns/{campaign_id}/performance` should return one aggregated campaign record with stable numeric fields.
- `GET /creators/top` should honor the `limit` parameter and return creators in the expected ranking order.
- `GET /campaigns/{campaign_id}/anomalies` should call the benchmark service, compare daily rollups against benchmark thresholds, and return meaningful alerts.
- Downstream benchmark failures should be surfaced as a backend error response, not silently ignored.

#### API Response Contract

Use these endpoint contracts as the expected public behavior for the visible sample data. The grader also runs hidden datasets, so the exact values below are examples, not the only cases your code must handle.

##### `GET /health`

Expected shape:

```json
{
  "status": "ok",
  "database": "ok",
  "benchmark_service": "ok"
}
```

Rules:

- `status` should reflect overall service health.
- `database` should indicate whether the analytics data source is reachable.
- `benchmark_service` should indicate whether the benchmark dependency is reachable.

##### `GET /campaigns/{campaign_id}/performance`

Expected shape:

```json
{
  "campaign_id": "cmp-001",
  "campaign_name": "Spring Launch",
  "totals": {
    "total_impressions": 5000,
    "total_clicks": 212,
    "total_conversions": 21,
    "total_spend": 425.5,
    "total_revenue": 1230.0,
    "ctr": 0.0424,
    "cvr": 0.0991,
    "roas": 2.8907
  }
}
```

Rules:

- Return a single aggregated record for the requested campaign.
- `ctr` is clicks divided by impressions.
- `cvr` is conversions divided by clicks.
- `roas` is revenue divided by spend.
- Numeric fields should be stable and consistently rounded.
- Return `404` if the campaign does not exist.

##### `GET /creators/top?campaign_id=...&limit=...`

Expected shape:

```json
{
  "campaign_id": "cmp-001",
  "limit": 2,
  "creators": [
    {
      "campaign_id": "cmp-001",
      "creator_id": "crt-001",
      "creator_name": "Avery",
      "total_impressions": 2500,
      "total_clicks": 110,
      "total_conversions": 12,
      "total_spend": 210.0,
      "ctr": 0.044
    },
    {
      "campaign_id": "cmp-001",
      "creator_id": "crt-002",
      "creator_name": "Blair",
      "total_impressions": 2500,
      "total_clicks": 102,
      "total_conversions": 9,
      "total_spend": 215.5,
      "ctr": 0.0408
    }
  ]
}
```

Rules:

- Respect the requested `limit`.
- Order creators by `total_conversions DESC`, then `total_clicks DESC`, then `creator_id ASC`.
- The hidden dataset includes ties, so deterministic tie-breaking matters.

##### `GET /campaigns/{campaign_id}/anomalies`

Expected shape:

```json
{
  "campaign_id": "cmp-002",
  "thresholds": {
    "min_ctr": 0.03,
    "min_roas": 2.5
  },
  "alerts": [
    {
      "metric_date": "2025-01-03",
      "issues": [
        "ctr_below_threshold",
        "roas_below_threshold"
      ],
      "ctr": 0.025,
      "roas": 1.6667
    }
  ]
}
```

Rules:

- Fetch benchmark thresholds before evaluating anomalies.
- `alerts` should only include days that actually violate one or more rules.
- Supported issue types include:
  - `ctr_below_threshold`
  - `roas_below_threshold`
  - `spend_without_conversions`
- A single day may include multiple issue types.
- Include the threshold values used to evaluate the response.
- If the benchmark service is unavailable or returns an invalid downstream response, surface that as `502`.

### 2. SQL Analytics

**Files:** `sql/campaign_performance.sql`, `sql/top_creators.sql`, `sql/daily_anomalies.sql`

These queries are intentionally wrong.

Your fixes should be robust to:

- hidden datasets with ties
- rows with zero impressions or zero spend
- null revenue values
- campaigns that should return no anomalies
- campaigns that should produce multiple anomaly reasons on the same day

Do not hardcode results from the visible sample data. The grader runs your SQL against additional hidden datasets.

### 3. Tests

**File:** `tests/test_api.py`

The provided tests are incomplete. You should make them pass and improve the suite so it exercises meaningful backend behavior.

At minimum, your final tests should cover:

- one happy-path analytics response with the full expected totals
- one ranking/limit case, including deterministic tie-breaking
- at least one anomaly payload case that includes `thresholds` and the expected `issues` values
- at least one non-happy-path behavior such as downstream failure handling or an edge-case dataset condition

### 4. Packaging

**File:** `python/Dockerfile`

The Dockerfile should build and run the service cleanly on port `8080`.

You do not need cloud credentials or external infrastructure to complete this exercise.

### 5. Engineering Notes

**File:** `DECISIONS.md`

Fill in the template with a short explanation of:

- how you approached the SQL fixes
- which edge cases you handled
- what tests you added or improved
- any tradeoffs you made

## Tooling Guidance

You are welcome to use a coding agent or AI assistant during this challenge. We are evaluating the quality of your engineering decisions, correctness, debugging, testing, and final implementation, not whether you avoided modern tools.

If you do use a coding agent, include a short summary in `DECISIONS.md` covering:

- whether you used one
- which parts of the challenge it helped with
- any suggestions you rejected, corrected, or rewrote

Do not paste the full conversation transcript into the repository or PR. A concise summary of how you used the tool is more useful than raw chat logs.

## Local Development

The visible sample data lives in `data/visible/`.

Typical local commands:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r python/requirements.txt
export DATA_DIR="$(pwd)/data/visible"
export BENCHMARK_FIXTURES_FILE="$(pwd)/data/visible/benchmarks.json"
PYTHONPATH=python uvicorn app:app --host 127.0.0.1 --port 8080
```

Run tests:

```bash
export DATA_DIR="$(pwd)/data/visible"
export BENCHMARK_FIXTURES_FILE="$(pwd)/data/visible/benchmarks.json"
PYTHONPATH=python pytest tests/test_api.py -q
```

## Scoring

Your submission is scored on a weighted rubric across:

- SQL correctness and hidden-data robustness
- Python/API behavior
- test quality
- engineering notes
- Docker build/run

The grader uses hidden scenarios in addition to the visible sample, so aim for correctness and robustness rather than sample-specific fixes.
