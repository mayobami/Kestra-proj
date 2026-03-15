# Module 02 – Workflow Orchestration with Kestra
> Data Engineering Zoomcamp · [Original README](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/02-workflow-orchestration/README.md)

---

## Course Structure

| Section | Topic | Flow file |
|---------|-------|-----------|
| 2.1 | What is Workflow Orchestration / What is Kestra? | — |
| 2.2.1 | Installing Kestra (Docker Compose) | — |
| 2.2.2 | Kestra Concepts | `flows/01_hello_world.yaml` |
| 2.2.3 | Orchestrate Python Code | `flows/02_python.yaml` |
| 2.3.1 | Getting Started Pipeline (HTTP → Python → DuckDB) | `flows/03_getting_started_data_pipeline.yaml` |
| 2.3.2 | Load NYC Taxi Data → Postgres (manual) | `flows/04_postgres_taxi.yaml` |
| 2.3.3 | Scheduling & Backfills | `flows/05_postgres_taxi_scheduled.yaml` |
| 2.4.2 | Setup GCP KV Store | `flows/06_gcp_kv.yaml` |
| 2.4.3 | Load Taxi Data → GCS + BigQuery | *(add from course repo)* |
| 2.4.4 | GCP Scheduled Pipeline + Backfills | *(add from course repo)* |
| 2.5 | Using AI (Copilot + RAG) | *(add from course repo)* |

---

## 1 · Start Kestra

```powershell
# From this folder
docker compose up -d

# To stop
docker compose down
```

| Service | URL | Credentials |
|---------|-----|-------------|
| Kestra UI | http://localhost:8080 | admin@kestra.io / Admin1234! |
| pgAdmin | http://localhost:8085 | admin@admin.com / root |
| ny_taxi Postgres | localhost:5432 | root / root / ny_taxi |

> **Port conflict?** If something else already runs on 8080, change Kestra's port
> mapping in `docker-compose.yml` from `"8080:8080"` to e.g. `"18080:8080"`.

---

## 2 · Load Flows into Kestra

Paste any YAML file into the Kestra editor, **or** use the API:

```powershell
# Example: load flow 01
Invoke-RestMethod `
  -Uri "http://localhost:8080/api/v1/flows" `
  -Method POST `
  -Headers @{ "Content-Type" = "application/x-yaml"; "Authorization" = "Basic YWRtaW5Aa2VzdHJhLmlvOkFkbWluMTIzNCE=" } `
  -InFile ".\flows\01_hello_world.yaml"
```

> The Base64 value encodes `admin@kestra.io:Admin1234!`.

---

## 3 · Key Concepts (2.2.2)

| Concept | What it does |
|---------|-------------|
| **Flow** | Container for all tasks + orchestration logic (one YAML file) |
| **Task** | A single unit of work inside a flow |
| **Input** | Dynamic value passed at execution time |
| **Output** | Data a task produces, usable by later tasks |
| **Variable** | Key-value pair reused across tasks via `{{ vars.name }}` |
| **Trigger** | Automatically starts a flow (Schedule, Webhook, File detection…) |
| **Execution** | One run of a flow with a specific state |
| **Plugin Defaults** | Default config applied to every task of a given type |
| **Concurrency** | Max simultaneous executions; extras FAIL or QUEUE |

### Jinja-style templating

```yaml
variables:
  greeting: "Hello, {{ inputs.name }}!"

tasks:
  - id: say_hi
    type: io.kestra.plugin.core.log.Log
    message: "{{ render(vars.greeting) }}"
```

---

## 4 · Flow Walk-Through

### 01_hello_world.yaml
- Shows **all core concepts** in one flow.
- Input `name` (default `Will`) → variable → log → return output → log output.
- Schedule trigger disabled by default – enable to run daily at 10 AM.
- `pluginDefaults` forces ALL log tasks to `ERROR` level.
- `concurrency.limit: 2` → 3rd simultaneous execution fails.

### 02_python.yaml
- Runs Python inside a **Docker container** (`python:slim`).
- Installs `requests` + `kestra` at runtime.
- Uses `Kestra.outputs({"key": value})` to pass data back to the flow.

### 03_getting_started_data_pipeline.yaml
- Full mini-ETL: HTTP Download → Python (filter columns) → DuckDB (aggregate).
- Input allows you to pick which columns to keep.
- Great example of **task outputs flowing into the next task** via `{{ outputs.<id>.uri }}`.

### 04_postgres_taxi.yaml
- **Real pipeline**: downloads NYC taxi CSV from GitHub, loads into Postgres.
- Uses `io.kestra.plugin.core.flow.If` to branch on taxi type (yellow/green).
- Staging table pattern: truncate staging → copy in → merge to final table (deduplication via `md5` hash).
- `pluginDefaults` removes JDBC boilerplate from every query task.

### 05_postgres_taxi_scheduled.yaml
- Same as above but **Schedule-triggered**.
- Date comes from `trigger.date` — no manual year/month input needed.
- `concurrency.limit: 1` prevents overlapping runs.
- To **backfill**: go to Kestra UI → Triggers tab → Backfill executions, pick date range.

### 06_gcp_kv.yaml
- Stores GCP config as **KV Store** values (project ID, location, bucket, dataset).
- Edit the TODOs, then execute once.
- Store `GCP_CREDS` service account JSON via the Kestra UI Secrets page (never in YAML!).

---

## 5 · ETL vs ELT (2.4.1)

```
ETL (local Postgres)          ELT (GCP)
──────────────────            ─────────────────────
Extract  →  CSV from GitHub   Extract  →  CSV from GitHub
Transform → Python cleanup    Load     →  raw CSV into GCS (data lake)
Load     →  Postgres          Transform → BigQuery SQL (data warehouse)
```

ELT is preferred at cloud scale because BigQuery handles large transformations
far faster than local compute.

---

## 6 · AI Copilot (2.5)

To enable it, add to the `kestra` service environment in `docker-compose.yml`:

```yaml
KESTRA_CONFIGURATION: |
  kestra:
    ai:
      type: gemini
      gemini:
        model-name: gemini-2.5-flash
        api-key: ${GEMINI_API_KEY}
```

Then restart passing the key:

```powershell
$env:GEMINI_API_KEY = "your-api-key"
docker compose up -d
```

Get a free Gemini API key at https://aistudio.google.com/app/apikey

---

## 7 · Troubleshooting

| Issue | Fix |
|-------|-----|
| Port 8080 already in use | Change `"8080:8080"` → `"18080:8080"` in docker-compose.yml |
| BigQuery column mismatch error | Re-run the full execution to re-download & re-upload the CSV |
| Flows not found after restart | Flows are stored in Kestra's Postgres — they persist across restarts |
| Wrong Python output | Make sure you call `Kestra.outputs(dict)` inside the script |

---

## 8 · Useful Links

- [YouTube Playlist (all videos)](https://go.kestra.io/de-zoomcamp/yt-playlist)
- [Kestra Docs](https://go.kestra.io/de-zoomcamp/docs)
- [600+ Plugins](https://go.kestra.io/de-zoomcamp/plugins)
- [Blueprints (pre-built flows)](https://go.kestra.io/de-zoomcamp/blueprints)
- [Kestra Community Slack](https://go.kestra.io/de-zoomcamp/slack)
- [2026 Cohort Homework](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/02-workflow-orchestration/homework.md)

---

## Video Links

| # | Title | Link |
|---|-------|-------|
| 2.1.1 | What is Workflow Orchestration? | https://youtu.be/-JLnp-iLins |
| 2.1.2 | What is Kestra? | https://youtu.be/ZvVN_NmB_1s |
| 2.2.1 | Installing Kestra | https://youtu.be/wgPxC4UjoLM |
| 2.2.2 | Kestra Concepts | https://youtu.be/MNOKVx8780E |
| 2.2.3 | Orchestrate Python Code | https://youtu.be/VAHm0R_XjqI |
| 2.3.1 | Getting Started Pipeline | https://youtu.be/-KmwrCqRhic |
| 2.3.2 | Load Taxi Data to Postgres | https://youtu.be/Z9ZmmwtXDcU |
| 2.3.3 | Scheduling and Backfills | https://youtu.be/1pu_C_oOAMA |
| 2.4.1 | ETL vs ELT | https://youtu.be/E04yurp1tSU |
| 2.4.2 | Setup GCP | https://youtu.be/TLGFAOHpOYM |
| 2.4.3 | ETL Pipeline (GCS + BigQuery) | https://youtu.be/52u9X_bfTAo |
| 2.4.4 | GCP Schedule + Backfills | https://youtu.be/b-6KhfWfk2M |
| 2.5.1 | Why AI for Workflows? | https://youtu.be/GHPtRDAv044 |
| 2.5.2 | Context Engineering with ChatGPT | https://youtu.be/LmnfjGKwnVU |
| 2.5.3 | AI Copilot in Kestra | https://youtu.be/3IbjHfC8bMg |
| 2.5.4 | RAG (Bonus) | https://youtu.be/XuPDQ1UcNyI |
