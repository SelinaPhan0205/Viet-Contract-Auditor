---
title: Viet Contract Auditor
emoji: 📄
colorFrom: green
colorTo: blue
sdk: docker
app_port: 7860
pinned: false
license: mit
short_description: Vietnamese contract audit with LightRAG + LangGraph
---

# Viet-Contract Auditor

Viet-Contract Auditor is an automated auditing system for Vietnamese contracts. It combines **LangGraph** for the multi-agent pipeline, **LightRAG** for graph-RAG legal retrieval, and a production storage stack of **Neo4j + Qdrant + PostgreSQL + MinIO/PyIceberg** to review clauses, cite legal grounds, and generate Markdown reports.

The main input is a `.docx` or `.txt` contract, or raw contract text; the output is an audit report containing risk findings, legal grounds, severity levels, and recommended amendments.

## Architecture

![Multi-agent pipeline architecture](MAS_diagram_Eng_ver.png)

### Audit runtime

The audit pipeline runs on `AuditState` and is orchestrated by `src/agents/orchestrator.py`:

| Node | Role | Notes |
|---|---|---|
| Router | Classifies the contract domain and splits clauses | LLM + keyword fallback |
| Preprocessor | Normalizes legal aliases, tokenizes, detects cross-references | `underthesea`, no LLM required |
| Retrieval | Runs LightRAG hybrid queries over Neo4j, Qdrant, PostgreSQL | Optional rerank via config |
| Context Validator | Scores context coverage, relevance, and cross-references | Heuristic |
| Audit | Detects violations and produces structured findings | LLM |
| Critic | Checks for hallucination, negation errors, nitpicking | LLM when needed |
| Generator | Assembles the final Markdown report | LLM + template fallback |

The production runtime does not read the JSON files in `lightrag_index/` directly; the correct serving path goes through the storage layer and `src/core/lightrag_client.py`.

### Data platform

The project is expanding from a one-off ETL into a continuous legal-knowledge update pipeline:

- `config/legal_sources.yml` is the source registry.
- The crawler pulls from official sources first and records provenance for every record.
- The local debug lakehouse lives under `data/lakehouse/`.
- The production-local lakehouse uses PyIceberg with a PostgreSQL catalog and a MinIO warehouse.
- KG updates use idempotent manifests to insert/replace documents in LightRAG.
- The rerank benchmark writes optional traces for retrieval calibration.

## Repository layout

```text
src/
  agents/                    LangGraph audit agents
  core/                      LLM config, LightRAG client, rerank, tracing, shared state
  pipeline/                  Source registry, connectors, lakehouse, versioning, KG update
  ui/                        Streamlit app and components
  run_audit.py               Contract audit CLI
  init_storage.py            Import lightrag_index/ artifacts into production storage
  check_storage.py           Neo4j/Qdrant/PostgreSQL smoke check
  crawl_legal_sources.py     Legal-source crawler
  lakehouse_validate.py      Validate source registry and local/Iceberg lakehouse
  iceberg_validate.py        Validate PyIceberg SQL catalog + MinIO warehouse
  kg_incremental_update.py   Validate/apply KG update manifests
  kg_update_scheduler.py     KG update scheduler
  pipeline_health.py         Aggregated pipeline health check
  e2e_eval.py                End-to-end evaluation against ground truth
  benchmark_*.py             Rerank benchmark, diagnosis, calibration

config/
  legal_sources.yml          Legal-source registry and data policy

tests/
  test_legal_pipeline.py     Unit tests for crawler, lakehouse, KG update, rerank benchmark

lightrag_index/              Prebuilt LightRAG artifacts for bootstrap/demo
result-example/              Sample contracts and ground truth
reports/                     Reports, metrics, benchmark outputs
docker-compose.yml           Neo4j, Qdrant, PostgreSQL, MinIO, Tika, pipeline workers
Dockerfile                   Container for the app/demo
```

## Requirements

- Python 3.11
- `uv`
- Docker for the production storage stack
- `OPENAI_API_KEY` or `CEREBRAS_API_KEY`

Create `.env` from `.env.example` and never commit real keys:

```bash
OPENAI_API_KEY=sk-...
STORAGE_PROFILE=production
POSTGRES_PORT=5433
```

## Quick start

### 1. Install dependencies

```bash
uv sync
```

### 2. Start production storage

```bash
docker compose up -d
docker compose ps
```

The default stack includes:

| Service | Host port | Role |
|---|---:|---|
| Neo4j | 7474, 7687 | Knowledge graph |
| Qdrant | 6333 | Vector store |
| PostgreSQL/pgvector | 5433 | KV, doc status, SQL catalog |
| MinIO | 9000, 9001 | Iceberg object warehouse |

### 3. Import the sample index into storage

```bash
uv run python src/init_storage.py
uv run python src/check_storage.py
```

### 4. Run a contract audit from the CLI

```bash
uv run python src/run_audit.py result-example/HDLD/HDLD_ThucHanh_01.docx --output reports/final_outputs/hdld_report.md
```

### 5. Run the Streamlit UI

```bash
uv run streamlit run src/ui/streamlit_app.py
```

Open `http://localhost:8501`.

Demo profile for a single-container environment:

```bash
STORAGE_PROFILE=demo uv run streamlit run src/ui/streamlit_app.py
```

## Legal data pipeline

### Validate the registry and lakehouse

```bash
uv run python src/lakehouse_validate.py
uv run python src/pipeline_health.py
```

### Validate production-local Iceberg

```bash
uv run python src/iceberg_validate.py --init-tables --counts
```

### Dry-run crawl (no data written)

```bash
uv run python src/crawl_legal_sources.py --since 2026-05-01 --dry-run
```

### Write to the local lakehouse and Iceberg

```bash
uv run python src/crawl_legal_sources.py --source-id congbao --since 2026-05-01 --write-lakehouse --iceberg
```

### Validate and apply KG manifests

```bash
uv run python src/kg_incremental_update.py --dry-run
KG_UPDATE_APPLY=true uv run python src/kg_update_scheduler.py --once
```

The `pipeline` profile runs the schedulers automatically:

```bash
docker compose --profile pipeline up -d
```

This profile additionally starts Apache Tika, the crawler worker, and the KG update worker.

## Evaluation and benchmarks

Run the end-to-end evaluation:

```bash
uv run python src/e2e_eval.py --groundtruth "result-example/HDLD/groundtruth_hdld_01_test copy.json"
```

Run the existing unit tests:

```bash
uv run python -m unittest tests/test_legal_pipeline.py
```

Run the rerank A/B benchmark:

```bash
uv run python src/benchmark_rerank_ab.py --groundtruth "result-example/HDLD/groundtruth_hdld_01_test copy.json"
```

Key retrieval/rerank variables:

```bash
LIGHTRAG_RERANK_ENABLED=true
LIGHTRAG_RERANK_MODEL=cross-encoder/mmarco-mMiniLMv2-L12-H384-v1
LIGHTRAG_QUERY_TOP_K=10
LIGHTRAG_CHUNK_TOP_K=20
LIGHTRAG_CONTEXT_MAX_CHARS=1000
LIGHTRAG_BENCHMARK_TRACE_ENABLED=false
```

## Hugging Face Spaces

The repo keeps the metadata header and `Dockerfile` needed to run on HF Spaces with the Docker SDK.

```bash
docker build -t viet-auditor-demo .
docker run -p 7860:7860 -e OPENAI_API_KEY=$OPENAI_API_KEY viet-auditor-demo
```

The demo profile requires artifacts in `lightrag_index/`.

## Data rules

- Prefer official Tier 0/Tier 1 sources for canonical data.
- Tier 2 commercial sources are for discovery/cross-checking only; do not store their full text in the lakehouse or KG unless a license/API explicitly permits it.
- Every crawled record must carry `source_id`, canonical URL, `fetched_at`, checksum, license note, and a normalized `doc_id`.
- The retrieval corpus and the evaluation corpus must be kept separate.
- KG updates must be idempotent: an unchanged checksum creates no update; a changed checksum creates a new version and a replace manifest.
- Do not commit raw crawl output, lakehouse data, crawler state, or large downloaded legal artifacts.

## Current status

| Area | Status |
|---|---|
| Multi-agent audit with LangGraph | Working |
| LightRAG production storage | Working via Neo4j/Qdrant/PostgreSQL |
| Streamlit UI (production/demo) | Working |
| E2E evaluation | CLI and sample ground truth available |
| Legal-source crawler | Registry, connectors, dry-run/write-lakehouse in place |
| Local + Iceberg lakehouse | Validation and writer in place |
| Incremental KG update | Manifests, dry-run, apply scheduler in place |
| Rerank benchmark | A/B, diagnosis, calibration in place |

*CS431 - University of Information Technology (UIT) - Semester 2, 2025-2026*
