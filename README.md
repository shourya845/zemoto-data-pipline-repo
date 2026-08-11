# 🍽️ Zomato AI Data Engineering Pipeline

> **An End-to-End AI-Powered Data Engineering Project** built with **AWS S3, Snowflake, dbt, Apache Airflow, Streamlit, and OpenAI**.

This project demonstrates how to build a modern, production-inspired data platform for a food delivery application. Starting with raw Zomato-style CSV datasets, the pipeline ingests data into an Amazon S3 data lake, loads it into Snowflake using a secure Storage Integration, transforms it through the **Medallion Architecture (Bronze → Silver → Gold)** using dbt, and orchestrates the complete workflow with Apache Airflow.

Beyond traditional ETL, the project incorporates **Generative AI** to enhance analytics. Customer reviews are enriched using OpenAI Large Language Models (LLMs), a Retrieval-Augmented Generation (RAG) application enables users to chat with restaurant reviews, and a Text-to-SQL interface allows natural language queries against the data warehouse. Interactive dashboards built with Streamlit provide business insights and AI-powered analytics.

---## What gets built

| Layer | Where | What |
|---|---|---|
| **Source** | `data/` (local) | 4 real dimension CSVs (restaurants, users, food, menu) + 3 generated fact files: **10M orders**, **~23M order items**, **300K free-text reviews** |
| **Lake** | Amazon S3 | One bucket, `raw/<table>/` folder per CSV |
| **Bronze** | Snowflake `ZOMATO.RAW` | `COPY INTO` from S3 via a keyless storage integration |
| **Silver** | Snowflake `ZOMATO.STAGING` | dbt staging views — clean, type, rename every source |
| **Gold** | Snowflake `ZOMATO.MARTS` | Dimensions, **incremental** facts (MERGE), business marts + an SCD2 snapshot |
| **AI** | Snowflake `ZOMATO.AI` | LLM-enriched reviews (sentiment/topic), RAG chat, text-to-SQL |
| **Orchestration** | Airflow (Docker) | One daily DAG: load → transform → enrich → AI mart |

## Tech stack

Python · Pandas · Amazon S3 · Snowflake · dbt (dbt-snowflake) · Apache Airflow 3 (Docker) · OpenAI (`gpt-4o-mini`, `text-embedding-3-small`) · Streamlit

## Repository structure

```
├── airflow/                  # Airflow 3 on Docker
│   ├── Dockerfile            #   Snowflake + OpenAI providers, dbt in its own venv
│   ├── docker-compose.yaml   #   postgres + api-server + scheduler; creds via env vars
│   ├── example.env           #   template for SNOWFLAKE_* / OPENAI_API_KEY
│   └── dags/zomato_batch.py  #   the pipeline DAG (4 tasks)
├── zomato/                   # dbt project
│   ├── models/staging/       #   7 staging views (Silver) + sources + tests
│   ├── models/marts/         #   dims, incremental facts, business marts (Gold)
│   └── macros/               #   custom schema-name macro
├── ai/                       # AI layer
│   ├── enrich_reviews.py     #   LLM enrichment → ZOMATO.AI.REVIEW_ENRICHED
│   ├── rag_chat.py           #   RAG — "chat with your reviews" (Streamlit)
│   ├── text_to_sql.py        #   text-to-SQL — "chat with your warehouse" (Streamlit)
│   └── example.env           #   template for the AI credentials
```

## 🚀 End-to-End Pipeline

```text                        ┌────────────────────────────┐
                        │   Zomato CSV Dataset       │
                        │ Restaurants • Orders •     │
                        │ Users • Reviews • Menu     │
                        └─────────────┬──────────────┘
                                      │
                                      ▼
                     ┌─────────────────────────────────┐
                     │        Amazon S3 Data Lake      │
                     │          raw/<table>/           │
                     └─────────────┬───────────────────┘
                                   │
                      Storage Integration + IAM Role
                                   │
                                   ▼
                     ┌─────────────────────────────────┐
                     │        Snowflake RAW            │
                     │      Bronze Layer              │
                     │         COPY INTO              │
                     └─────────────┬───────────────────┘
                                   │
                                   ▼
                     ┌─────────────────────────────────┐
                     │        dbt STAGING             │
                     │       Silver Layer             │
                     │ Cleaning • Casting • Tests     │
                     └─────────────┬───────────────────┘
                                   │
                                   ▼
                     ┌─────────────────────────────────┐
                     │         dbt MARTS              │
                     │        Gold Layer              │
                     │ Facts • Dimensions • Marts     │
                     └─────────────┬───────────────────┘
                                   │
                      Daily Orchestration (Airflow)
                                   │
                ┌──────────────────┴──────────────────┐
                ▼                                     ▼
     ┌─────────────────────┐             ┌─────────────────────┐
     │ OpenAI Enrichment   │             │ dbt AI Models       │
     │ Sentiment           │────────────►│ AI Mart             │
     │ Topic Detection     │             └─────────────────────┘
     └──────────┬──────────┘
                │
        ┌───────┴───────────────────────┐
        ▼                               ▼
 ┌───────────────┐              ┌────────────────┐
 │ RAG Chat      │              │ Text-to-SQL    │
 │ Chat Reviews  │              │ NL → SQL       │
 └───────┬───────┘              └────────┬───────┘
         └──────────────┬────────────────┘
                        ▼
             ┌─────────────────────┐
             │ Streamlit Dashboard │
             │ Analytics + AI Apps │
             └─────────────────────┘
```

---
## How the pipeline works

### 1 · Data lands in S3

The seven CSVs are uploaded to `s3://<BUCKET>/raw/<table>/` — one folder per table (`restaurants/`, `users/`, `food/`, `menu/`, `orders/`, `order_items/`, `reviews/`).

### 2 · S3 → Snowflake: one keyless handshake

Snowflake reads the bucket with **no stored keys**, using a storage integration + an IAM role. The Snowflake side is [`snowflake/02_storage_integration.sql`](snowflake/02_storage_integration.sql); the AWS JSON documents live in [`aws/iam/`](aws/iam/):

| File | Used for |
|---|---|
| [`s3-read-policy.json`](aws/iam/s3-read-policy.json) | IAM **policy** `zomato-s3-read` — read-only access to the bucket |
| [`snowflake-role-trust-policy-initial.json`](aws/iam/snowflake-role-trust-policy-initial.json) | IAM **role** `snowflake-s3-role` — placeholder trust used at creation time |
| [`snowflake-role-trust-policy-final.json`](aws/iam/snowflake-role-trust-policy-final.json) | Final trust — Snowflake's IAM user ARN + external ID from `DESC INTEGRATION` |

The order matters: create the AWS policy + role → create the Snowflake `STORAGE INTEGRATION` pointing at the role ARN → `DESC INTEGRATION` to get `STORAGE_AWS_IAM_USER_ARN` and `STORAGE_AWS_EXTERNAL_ID` → paste both into the role's trust policy. (Two hard-won lessons: the trust `Principal` must be Snowflake's IAM user ARN, not `:root` — and never re-run `CREATE OR REPLACE` on the integration afterward, it regenerates the external ID and breaks the trust.)

### 3 · Load — `COPY INTO`

Table DDL ([`snowflake/04_raw_tables.sql`](snowflake/04_raw_tables.sql)) matches each CSV's column order, then [`snowflake/05_copy_into.sql`](snowflake/05_copy_into.sql) pulls each file from the stage into `ZOMATO.RAW` tables: 10M orders, ~23M order items, 300K reviews.

### 4 · Transform — dbt (medallion)

- **Staging (Silver)** — one view per source: parse the messy restaurant dimension (`--` → null, `₹ 200` → 200), lowercase emails, derive `is_delivered`, etc.
- **Dimensions (Gold)** — `dim_restaurants`, `dim_customer` (with age segments), `dim_food`, a generated `dim_date` calendar.
- **Facts (Gold, incremental)** — `fct_orders` and `fact_order_items` use `materialized='incremental'` with a MERGE strategy, so a re-run processes only new rows instead of rebuilding 10M+.
- **Marts (Gold)** — one table per business question: daily city revenue (GMV/AOV/cancel rate), restaurant performance, delivery SLA (p50/p90 by city & hour), review insights.
- **Tests** — `unique` / `not_null` / `relationships` / `accepted_values` plus a singular reconciliation test; `dbt build` runs models and tests in dependency order.

### 5 · Orchestrate — Airflow

One daily DAG, [`zomato_batch`](airflow/dags/zomato_batch.py), runs the whole thing as a single graph:

```
reload_raw  →  dbt_build_core  →  enrich_reviews  →  dbt_build_ai
(COPY from S3)  (dbt build + tests)  (OpenAI enrichment)   (AI mart)
```

Credentials never touch the code: docker-compose injects `SNOWFLAKE_*` env vars (read by dbt's `profiles.yml` via `env_var()`) and an `AIRFLOW_CONN_SNOWFLAKE_DEFAULT` connection for the COPY task.

### 6 · AI layer — three capabilities

1. **LLM enrichment** (`ai/enrich_reviews.py`) — *LLM as a transformation step.* Reads review text, asks `gpt-4o-mini` for structured JSON (sentiment + topic), writes it back to `ZOMATO.AI.REVIEW_ENRICHED` — which dbt then models into `mart_review_insights` like any other table. Idempotent and sample-capped (`SAMPLE_N`) so you never pay twice for the same review.
2. **RAG** (`ai/rag_chat.py`) — *chat with your reviews.* Embeds reviews, retrieves the most similar ones for a question, and generates an answer grounded in real reviews (with sources).
3. **Text-to-SQL** (`ai/text_to_sql.py`) — *chat with your warehouse.* The LLM gets the marts' schema, writes Snowflake SQL for an English question, and a SELECT-only guard validates it before running as `DBT_ROLE`.

## Running it

```bash
# Snowflake objects (warehouse ZOMATO_WH, database ZOMATO, schemas RAW/STAGING/MARTS/SNAPSHOTS/AI, role DBT_ROLE)
# + the S3 storage integration: run snowflake/01→05 in Snowsight — see aws/iam/ for the AWS side.

# dbt
cd zomato
export SNOWFLAKE_ACCOUNT=... SNOWFLAKE_USER=... SNOWFLAKE_PASSWORD=...
dbt debug && dbt build --exclude tag:ai

# Airflow
cd airflow
cp example.env .env          # fill SNOWFLAKE_* , OPENAI_API_KEY, SAMPLE_N
docker compose build && docker compose up -d
# http://localhost:8080 → un-pause zomato_batch → Trigger

# AI apps
export OPENAI_API_KEY=sk-...
python ai/enrich_reviews.py
streamlit run ai/rag_chat.py      # chat with reviews
streamlit run ai/text_to_sql.py   # chat with the warehouse
```
## ✨ Key Features

- 📦 Ingest millions of food delivery records into Amazon S3
- ❄️ Load data into Snowflake using Storage Integration and `COPY INTO`
- 🥉 Build Bronze (RAW), Silver (STAGING), and Gold (MARTS) layers using dbt
- 🔄 Implement incremental fact tables with MERGE strategies
- ✅ Perform automated data quality testing with dbt
- ⚙️ Orchestrate the complete pipeline using Apache Airflow
- 🤖 Enrich customer reviews with OpenAI LLMs
- 💬 Build a RAG application to chat with restaurant reviews
- 📝 Query the data warehouse using natural language with Text-to-SQL
- 📊 Visualize insights using interactive Streamlit dashboards
